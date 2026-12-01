<script setup lang="ts">
import {
  type API,
  type RequestDraft,
  type RequestFull,
} from "@caido/sdk-frontend";
import { Compartment, StateEffect } from "@codemirror/state";
import { EditorView } from "@codemirror/view";
import Button from "primevue/button";
import InputText from "primevue/inputtext";
import SelectButton from "primevue/selectbutton";
import { INTROSPECTION_QUERY } from "shared";
import { computed, onUnmounted, ref, watch } from "vue";

import CodeEditor from "../components/common/CodeEditor.vue";
import { createStorageService } from "../services/storage";
import type { FrontendSDK } from "../types";
import {
  extractGraphQLOperation,
  parseHttpMessage,
  replaceHttpBody,
} from "../utils/graphql";

import { viewModeActiveTab } from "./viewModeState";

const { sdk, request, draft, view } = defineProps<{
  sdk: API;
  request?: RequestFull;
  draft?: RequestDraft;
  view: EditorView;
}>();

const storageService = createStorageService(sdk as unknown as FrontendSDK);

const editableQuery = ref("");
const editableVariables = ref("{}");
const editableOperationName = ref("");
const queryValidationErrors = ref<string[]>([]);
const tabs = ["Query", "Variables"];
const activeTab = viewModeActiveTab;

const lastWrittenRaw = ref("");
const initialized = ref({ query: "", variables: "{}", operationName: "" });

const editorRaw = ref(draft?.raw ?? request?.raw ?? "");
const editorListener = new Compartment();

const followEditor = (target: EditorView) => {
  editorRaw.value = target.state.doc.toString();
  target.dispatch({
    effects: StateEffect.appendConfig.of(
      editorListener.of(
        EditorView.updateListener.of((update) => {
          if (update.docChanged) {
            editorRaw.value = update.state.doc.toString();
          }
        }),
      ),
    ),
  });
};

watch(
  () => view,
  (next, previous) => {
    previous?.dispatch({ effects: editorListener.reconfigure([]) });
    followEditor(next);
  },
  { immediate: true },
);

watch(
  () => draft?.raw ?? request?.raw,
  (raw) => {
    if (raw !== undefined) editorRaw.value = raw;
  },
);

const getRawData = computed(() => editorRaw.value);

const parsedHttp = computed(() => parseHttpMessage(getRawData.value));

const graphqlData = computed(() => {
  const parsed = parsedHttp.value;
  if (parsed === undefined) return undefined;
  return extractGraphQLOperation(parsed.body);
});

const isPersistedQuery = computed(
  () =>
    graphqlData.value?.persistedQueryHash !== undefined &&
    graphqlData.value.query === "",
);

const isEditable = computed(
  () => draft !== undefined && !isPersistedQuery.value,
);

const isActuallyGraphQL = computed(
  () =>
    parsedHttp.value?.method.toUpperCase() === "POST" &&
    graphqlData.value !== undefined,
);

const endpoint = computed(() => {
  const source = draft ?? request;
  return {
    method: parsedHttp.value?.method ?? "POST",
    host: source?.host ?? "unknown",
    path: source?.path ?? "/",
    port: source?.port ?? (source?.isTls === true ? 443 : 80),
  };
});

const formatGraphQLQuery = (query: string): string => {
  if (!query) return "";

  try {
    const strippedQuery = query
      .split("\n")
      .filter((line) => !line.trim().startsWith("#"))
      .join("\n")
      .trim();

    let formatted = strippedQuery
      .replace(/\s+/g, " ")
      .replace(/\{\s*/g, " {\n  ")
      .replace(/\s*\}/g, "\n}")
      .replace(/,\s*/g, ",\n  ")
      .replace(/\(\s*/g, "(")
      .replace(/\s*\)/g, ")")
      .replace(/:\s*/g, ": ")
      .trim();

    const lines = formatted.split("\n");
    let indentLevel = 0;
    const indentedLines = lines.map((line) => {
      const trimmed = line.trim();
      if (trimmed.endsWith("}") && !trimmed.includes("{")) indentLevel--;
      const result = "  ".repeat(Math.max(0, indentLevel)) + trimmed;
      if (trimmed.includes("{") && !trimmed.endsWith("}")) indentLevel++;
      return result;
    });

    return indentedLines.join("\n");
  } catch (error) {
    return query;
  }
};

const validateQuery = (query: string): string[] => {
  const errors: string[] = [];

  if (!query.trim()) {
    errors.push("Query cannot be empty");
    return errors;
  }

  const strippedQuery = query
    .split("\n")
    .filter((line) => !line.trim().startsWith("#"))
    .join("\n")
    .trim();

  if (!strippedQuery) {
    return errors;
  }

  const openBraces = (strippedQuery.match(/\{/g) || []).length;
  const closeBraces = (strippedQuery.match(/\}/g) || []).length;

  if (openBraces !== closeBraces) {
    errors.push("Mismatched braces in query");
  }

  const hasValidOperation =
    /^\s*(query|mutation|subscription)\s+/i.test(strippedQuery) ||
    /^\s*\{/.test(strippedQuery);

  if (!hasValidOperation) {
    errors.push("Query must start with query, mutation, subscription, or {");
  }

  return errors;
};

const initializeData = () => {
  const data = graphqlData.value;

  editableQuery.value =
    data?.query !== undefined ? formatGraphQLQuery(data.query) : "";

  if (data?.variables === undefined) {
    editableVariables.value = "{}";
  } else if (data.variables === null) {
    editableVariables.value = "null";
  } else {
    editableVariables.value = JSON.stringify(data.variables, null, 2);
  }

  editableOperationName.value = data?.operationName ?? "";

  queryValidationErrors.value =
    editableQuery.value === "" ? [] : validateQuery(editableQuery.value);

  initialized.value = {
    query: editableQuery.value,
    variables: editableVariables.value,
    operationName: editableOperationName.value,
  };
};

let writeTimer: number | undefined;

watch(
  getRawData,
  () => {
    if (getRawData.value === lastWrittenRaw.value) {
      lastWrittenRaw.value = "";
      return;
    }
    if (writeTimer !== undefined) {
      clearTimeout(writeTimer);
      writeTimer = undefined;
    }
    initializeData();
  },
  { immediate: true },
);

watch(editableQuery, () => {
  queryValidationErrors.value =
    editableQuery.value === "" ? [] : validateQuery(editableQuery.value);
});

const parseQueryFields = (query: string) => {
  const fields: Array<{ name: string; type: string; description?: string }> =
    [];

  if (!query) return fields;

  try {
    const lines = query.split("\n");
    const fieldPattern = /^\s*(\w+)(?:\s*\([^)]*\))?\s*(?:\{|$)/;

    lines.forEach((line) => {
      const match = line.match(fieldPattern);
      if (match) {
        const fieldName = match[1];
        if (
          fieldName !== undefined &&
          fieldName !== "" &&
          !["query", "mutation", "subscription", "fragment"].includes(
            fieldName.toLowerCase(),
          )
        ) {
          let type = "String";
          if (fieldName.toLowerCase().includes("id")) type = "ID";
          else if (
            fieldName.toLowerCase().includes("count") ||
            fieldName.toLowerCase().includes("total")
          )
            type = "Int";
          else if (
            fieldName.toLowerCase().includes("is") ||
            fieldName.toLowerCase().includes("has")
          )
            type = "Boolean";
          else if (
            fieldName.toLowerCase().includes("date") ||
            fieldName.toLowerCase().includes("time")
          )
            type = "DateTime";
          else if (fieldName.endsWith("s") && !fieldName.endsWith("us"))
            type = "[Object]";

          fields.push({
            name: fieldName,
            type: type,
          });
        }
      }
    });

    return fields;
  } catch {
    return fields;
  }
};

const queryFields = computed(() => parseQueryFields(editableQuery.value));

const copyQuery = async () => {
  try {
    if (!editableQuery.value || editableQuery.value.trim() === "") {
      sdk.window.showToast("No query to copy", { variant: "warning" });
      return;
    }

    await navigator.clipboard.writeText(editableQuery.value);
    sdk.window.showToast(
      `Copied ${editableQuery.value.length} characters to clipboard`,
      {
        variant: "success",
      },
    );
  } catch (error) {
    sdk.window.showToast("Failed to copy query", { variant: "error" });
  }
};

const saveToScanner = async () => {
  if (request === undefined || request === null) {
    sdk.window.showToast("No request available", { variant: "error" });
    return;
  }
  const requestId = request.id?.toString();
  if (requestId === undefined) {
    sdk.window.showToast("No request ID available", { variant: "error" });
    return;
  }

  window.location.hash = "/graphql-analyzer";

  await storageService.setMultiple({
    "graphql-analyzer-navigate-to": "Dashboard",
    "graphql-analyzer-navigate-timestamp": Date.now().toString(),
    "graphql-analyzer-context-scan-request-id": requestId,
  });

  window.dispatchEvent(
    new CustomEvent("graphql-analyzer-navigate", {
      detail: { page: "Dashboard" },
    }),
  );

  window.dispatchEvent(
    new CustomEvent("graphql-analyzer-context-scan", {
      detail: { requestId },
    }),
  );

  sdk.window.showToast("Scanning GraphQL endpoint...", {
    variant: "info",
  });
};

const saveToAttacker = async () => {
  if (request === undefined || request === null) {
    sdk.window.showToast("No request available", { variant: "error" });
    return;
  }
  const requestId = request.id?.toString();
  if (requestId === undefined) {
    sdk.window.showToast("No request ID available", { variant: "error" });
    return;
  }

  window.location.hash = "/graphql-analyzer";

  await storageService.setMultiple({
    "graphql-analyzer-navigate-to": "Attacks",
    "graphql-analyzer-navigate-timestamp": Date.now().toString(),
    "graphql-analyzer-context-attack-request-id": requestId,
  });

  window.dispatchEvent(
    new CustomEvent("graphql-analyzer-navigate", {
      detail: { page: "Attacks" },
    }),
  );

  window.dispatchEvent(
    new CustomEvent("graphql-analyzer-context-attack", {
      detail: { requestId },
    }),
  );

  sdk.window.showToast("Sending to attack page...", {
    variant: "info",
  });
};

const reconstructGraphQLBody = (): string | undefined => {
  const body: {
    query: string;
    variables?: unknown;
    operationName?: string;
  } = {
    query: editableQuery.value.trim(),
  };

  if (
    editableVariables.value.trim() !== "" &&
    editableVariables.value !== "null"
  ) {
    try {
      const parsedVars = JSON.parse(editableVariables.value);
      if (parsedVars !== null && typeof parsedVars === "object") {
        body.variables = parsedVars;
      }
    } catch {
      return undefined;
    }
  }

  if (editableOperationName.value.trim() !== "") {
    body.operationName = editableOperationName.value.trim();
  }

  return JSON.stringify(body);
};

const reconstructRawHttpRequest = (newBody: string): string | undefined => {
  const raw = getRawData.value;
  if (raw.trim() === "") return undefined;

  return replaceHttpBody(raw, newBody);
};

const applyEdit = () => {
  if (!isEditable.value) return;
  if (editableQuery.value.trim() === "") return;
  if (queryValidationErrors.value.length > 0) return;

  if (
    editableQuery.value === initialized.value.query &&
    editableVariables.value === initialized.value.variables &&
    editableOperationName.value === initialized.value.operationName
  ) {
    return;
  }

  const newBody = reconstructGraphQLBody();
  if (newBody === undefined) return;

  const newRaw = reconstructRawHttpRequest(newBody);
  if (newRaw === undefined) return;
  if (newRaw === view.state.doc.toString()) return;

  lastWrittenRaw.value = newRaw;
  view.dispatch({
    changes: { from: 0, to: view.state.doc.length, insert: newRaw },
  });
};

const scheduleApplyEdit = () => {
  if (writeTimer !== undefined) clearTimeout(writeTimer);
  writeTimer = window.setTimeout(() => {
    writeTimer = undefined;
    applyEdit();
  }, 400);
};

watch(
  [editableQuery, editableVariables, editableOperationName],
  scheduleApplyEdit,
);

onUnmounted(() => {
  view.dispatch({ effects: editorListener.reconfigure([]) });
  if (writeTimer !== undefined) clearTimeout(writeTimer);
});

const addIntrospectionQuery = () => {
  activeTab.value = "Query";
  editableOperationName.value = "IntrospectionQuery";
  editableVariables.value = "{}";
  editableQuery.value = formatGraphQLQuery(INTROSPECTION_QUERY);
};
</script>

<template>
  <div class="h-full flex flex-col bg-surface-raised">
    <div v-if="isActuallyGraphQL" class="flex-1 min-h-0 flex flex-col">
      <div
        class="flex items-center justify-between p-2 border-b border-line-default flex-shrink-0"
      >
        <div class="flex items-center gap-2">
          <SelectButton
            v-model="activeTab"
            :options="tabs"
            :allow-empty="false"
          />
        </div>

        <div class="flex gap-1">
          <Button
            v-if="isEditable"
            v-tooltip="'Add introspection query'"
            icon="fas fa-magic"
            size="small"
            severity="contrast"
            text
            @click="addIntrospectionQuery"
          />
          <Button
            v-tooltip="'Copy Query'"
            icon="fas fa-copy"
            size="small"
            severity="contrast"
            text
            @click="copyQuery"
          />
          <Button
            v-tooltip="'Send to Attacker'"
            icon="fas fa-shield-alt"
            size="small"
            severity="danger"
            text
            @click="saveToAttacker"
          />
          <Button
            v-tooltip="'Send to Scanner'"
            icon="fas fa-external-link-alt"
            size="small"
            severity="info"
            text
            @click="saveToScanner"
          />
        </div>
      </div>

      <div class="flex-1 min-h-0 flex flex-col">
        <div class="flex-1 min-h-0 overflow-hidden">
          <div v-show="activeTab === 'Query'" class="h-full">
            <div class="h-full flex flex-col p-2">
              <div
                v-if="isEditable || graphqlData?.operationName"
                class="mb-2 flex-shrink-0"
              >
                <label
                  class="block text-caption font-medium text-fg-default mb-1"
                >
                  Operation Name
                </label>
                <InputText
                  v-if="isEditable"
                  v-model="editableOperationName"
                  class="w-full"
                  placeholder="Enter operation name (optional)"
                />
                <div v-else class="text-caption font-mono text-fg-subtle">
                  {{ graphqlData?.operationName || "None" }}
                </div>
              </div>

              <div
                v-if="queryValidationErrors.length > 0"
                class="border border-line-danger rounded p-2 mb-2 flex-shrink-0"
              >
                <div
                  class="flex items-center gap-2 text-fg-danger text-caption font-medium mb-1"
                >
                  <i class="fas fa-exclamation-triangle"></i>
                  <span>Validation Issues:</span>
                </div>
                <ul class="text-caption text-fg-danger space-y-1">
                  <li
                    v-for="error in queryValidationErrors"
                    :key="error"
                    class="flex items-center gap-2"
                  >
                    <i class="fas fa-dot-circle text-caption"></i>
                    {{ error }}
                  </li>
                </ul>
              </div>

              <div
                v-if="isPersistedQuery"
                class="flex-1 min-h-0 border border-line-default rounded bg-surface-page p-4 flex flex-col items-center justify-center text-center"
              >
                <i class="fas fa-fingerprint text-title text-fg-info mb-2"></i>
                <div class="text-caption text-fg-default">
                  Persisted query. The query text is not sent inline.
                </div>
                <div
                  class="text-caption text-fg-muted mt-1 font-mono break-all max-w-full"
                >
                  SHA-256: {{ graphqlData?.persistedQueryHash }}
                </div>
              </div>
              <div
                v-else
                class="flex-1 min-h-0 border border-line-default rounded overflow-hidden bg-surface-page"
              >
                <CodeEditor
                  :content="editableQuery"
                  language="graphql"
                  :read-only="!isEditable"
                  :font-size="12"
                  class="h-full w-full"
                  @update:content="editableQuery = $event"
                />
              </div>
            </div>
          </div>

          <div v-show="activeTab === 'Variables'" class="h-full">
            <div class="h-full flex gap-2 p-2">
              <div class="flex-1 min-w-0 flex flex-col">
                <div class="mb-2 flex-shrink-0">
                  <h4 class="text-caption font-medium text-fg-default">
                    Variables JSON
                  </h4>
                  <p class="text-caption text-fg-muted">
                    Variable values sent with the GraphQL query
                  </p>
                </div>
                <div
                  class="flex-1 min-h-0 border border-line-default rounded overflow-hidden"
                >
                  <CodeEditor
                    :content="editableVariables"
                    language="json"
                    :read-only="!isEditable"
                    :font-size="12"
                    class="h-full w-full"
                    @update:content="editableVariables = $event"
                  />
                </div>
              </div>

              <div class="w-80 flex-shrink-0 flex flex-col">
                <div class="mb-2 flex-shrink-0">
                  <h4 class="text-caption font-medium text-fg-default">
                    Query Fields ({{ queryFields.length }})
                  </h4>
                  <p class="text-caption text-fg-muted">
                    All fields detected in the GraphQL query
                  </p>
                </div>
                <div
                  class="flex-1 min-h-0 border border-line-default rounded overflow-hidden"
                >
                  <div
                    v-if="queryFields.length === 0"
                    class="flex items-center justify-center h-full text-fg-muted"
                  >
                    <div class="text-center">
                      <i class="fas fa-search text-title mb-2"></i>
                      <div class="text-caption">No fields detected</div>
                    </div>
                  </div>
                  <div v-else class="h-full overflow-auto p-2">
                    <div class="space-y-1">
                      <div
                        v-for="field in queryFields"
                        :key="field.name"
                        class="flex items-center gap-2 p-2 border border-line-subtle rounded"
                      >
                        <i class="fas fa-code text-fg-link text-caption"></i>
                        <div class="flex-1 min-w-0">
                          <div
                            class="text-caption font-mono text-fg-strong truncate"
                          >
                            {{ field.name }}
                          </div>
                          <div class="text-caption text-fg-muted">
                            {{ field.type }}
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div
        class="flex items-center justify-between px-3 py-1 border-t border-line-default bg-surface-raised text-caption flex-shrink-0"
      >
        <div class="flex items-center gap-3 text-fg-muted">
          <span class="flex items-center gap-1">
            <i class="fas fa-server"></i>
            {{ endpoint.host }}
          </span>
          <span v-if="editableQuery" class="flex items-center gap-1">
            <i class="fas fa-code"></i>
            {{ editableQuery.split("\n").length }} lines
          </span>
        </div>
        <div class="text-fg-success font-medium">GraphQL</div>
      </div>
    </div>

    <div v-else class="flex-1 flex items-center justify-center">
      <div class="text-center text-fg-muted">
        <i class="fas fa-exclamation-circle icon-message mb-4"></i>
        <div class="text-heading font-bold mb-2">Not a GraphQL Request</div>
        <div class="text-caption">
          This request does not contain GraphQL query data
        </div>
      </div>
    </div>
  </div>
</template>
