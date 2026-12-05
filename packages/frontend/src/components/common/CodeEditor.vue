<script setup lang="ts">
import { javascript } from "@codemirror/lang-javascript";
import { json } from "@codemirror/lang-json";
import { HighlightStyle, syntaxHighlighting } from "@codemirror/language";
import { EditorState } from "@codemirror/state";
import { lineNumbers } from "@codemirror/view";
import { tags } from "@lezer/highlight";
import { EditorView } from "codemirror";
import { onMounted, onUnmounted, ref, watch } from "vue";

import { graphqlLanguage } from "./graphqlHighlight";

const tokenHighlight = HighlightStyle.define([
  { tag: tags.keyword, color: "var(--color-syntax-js-keyword)" },
  { tag: tags.string, color: "var(--color-syntax-string)" },
  { tag: tags.number, color: "var(--color-syntax-number)" },
  { tag: [tags.bool, tags.null], color: "var(--color-syntax-boolean)" },
  { tag: tags.propertyName, color: "var(--color-syntax-property)" },
  { tag: tags.typeName, color: "var(--color-syntax-js-type)" },
  { tag: tags.variableName, color: "var(--color-syntax-js-variable)" },
  { tag: tags.comment, color: "var(--color-syntax-comment)" },
  { tag: tags.meta, color: "var(--color-syntax-meta)" },
  { tag: tags.punctuation, color: "var(--color-syntax-punctuation)" },
]);

const { content, language, readOnly, fontSize } = defineProps<{
  content: string;
  language?: "json" | "javascript" | "graphql";
  readOnly?: boolean;
  fontSize?: number;
}>();

const emit = defineEmits<{
  "update:content": [content: string];
}>();

const editorRef = ref<HTMLDivElement>();
const editorView = ref<EditorView>();
const isInternalUpdate = ref(false);

const getLanguageExtension = () => {
  switch (language) {
    case "json":
      return json();
    case "graphql":
      return graphqlLanguage;
    case "javascript":
      return javascript();
    default:
      return javascript();
  }
};

const createEditor = () => {
  if (editorRef.value === undefined) return;

  if (editorView.value !== undefined) {
    editorView.value.destroy();
  }

  const extensions = [
    getLanguageExtension(),
    syntaxHighlighting(tokenHighlight),
    lineNumbers(),
    EditorView.theme({
      "&": {
        fontSize: `${fontSize ?? 14}px`,
        height: "100%",
        color: "var(--color-fg-default)",
        backgroundColor: "var(--color-surface-page)",
        fontFamily:
          "'JetBrains Mono', 'Fira Code', 'SF Mono', Consolas, 'Liberation Mono', Menlo, Courier, monospace",
      },
      ".cm-content": {
        padding: "16px",
        minHeight: "100%",
        lineHeight: "1.5",
      },
      ".cm-focused": {
        outline: "none",
      },
      ".cm-cursor": {
        borderLeftColor: "var(--color-fg-strong)",
      },
      "&.cm-focused .cm-selectionBackground, .cm-selectionBackground, .cm-content ::selection":
        {
          backgroundColor: "var(--color-surface-selection-focus)",
        },
      ".cm-activeLine": {
        backgroundColor: "var(--color-surface-hover)",
      },
      ".cm-editor": {
        height: "100%",
      },
      ".cm-scroller": {
        scrollbarWidth: "thin",
      },
      ".cm-scrollbar-hidden": {
        display: "none",
      },
      ".cm-lineNumbers": {
        color: "var(--color-fg-muted)",
        fontSize: "12px",
      },
      ".cm-gutters": {
        backgroundColor: "transparent",
        borderRight: "1px solid var(--color-line-subtle)",
      },
      ".cm-search": {
        backgroundColor: "var(--color-surface-raised)",
        border: "1px solid var(--color-line-subtle)",
        borderRadius: "6px",
        padding: "8px",
      },
      ".cm-search input": {
        backgroundColor: "var(--color-surface-page)",
        border: "1px solid var(--color-line-subtle)",
        borderRadius: "4px",
        color: "var(--color-fg-strong)",
        padding: "4px 8px",
        fontSize: "14px",
      },
      ".cm-search input:focus": {
        outline: "none",
        borderColor: "var(--color-line-focus)",
      },
      ".cm-search button": {
        backgroundColor: "var(--color-fill-neutral-subtle)",
        border: "1px solid var(--color-line-default)",
        borderRadius: "4px",
        color: "var(--color-fg-strong)",
        padding: "4px 8px",
        fontSize: "12px",
        marginLeft: "4px",
      },
      ".cm-search button:hover": {
        backgroundColor: "var(--color-fill-neutral-subtle-hover)",
      },
      ".cm-search label": {
        color: "var(--color-fg-default)",
        fontSize: "12px",
      },
    }),
    EditorView.editable.of(!readOnly),
    EditorView.lineWrapping,
  ];

  if (!readOnly) {
    extensions.push(
      EditorView.updateListener.of((update) => {
        if (update.docChanged && !isInternalUpdate.value) {
          emit("update:content", update.state.doc.toString());
        }
      }),
    );
  }

  const state = EditorState.create({
    doc: content,
    extensions,
  });

  editorView.value = new EditorView({
    state,
    parent: editorRef.value,
  });
};

watch(
  () => language,
  () => {
    createEditor();
  },
);

watch(
  () => content,
  (newContent) => {
    if (editorView.value === undefined) return;

    const currentContent = editorView.value.state.doc.toString();
    if (currentContent !== newContent) {
      isInternalUpdate.value = true;
      try {
        editorView.value.dispatch({
          changes: {
            from: 0,
            to: editorView.value.state.doc.length,
            insert: newContent,
          },
        });
      } catch (error) {
        // eslint-disable-next-line no-console -- this editor also renders in Caido's view mode, outside the plugin app, where no SDK is injected
        console.error("CodeEditor update error:", error);

        createEditor();
      }
      isInternalUpdate.value = false;
    }
  },
);

onMounted(() => {
  createEditor();
});

onUnmounted(() => {
  if (editorView.value !== undefined) {
    editorView.value.destroy();
  }
});
</script>

<template>
  <div
    ref="editorRef"
    class="w-full h-full overflow-hidden border border-line-default rounded"
  />
</template>
