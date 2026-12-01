<script setup lang="ts">
import Button from "primevue/button";
import Dialog from "primevue/dialog";
import InputNumber from "primevue/inputnumber";
import { computed, ref, watch } from "vue";

import { useSDK } from "@/plugins/sdk";
import { createStorageService } from "@/services/storage";

const { visible } = defineProps<{
  visible: boolean;
}>();

const emit = defineEmits<{
  (e: "update:visible", value: boolean): void;
}>();

const sdk = useSDK();
const storageService = createStorageService(sdk);

const DEFAULT_MAX_DEPTH = 5;

const maxDepth = ref(DEFAULT_MAX_DEPTH);
const isVisible = computed({
  get: () => visible,
  set: (value) => emit("update:visible", value),
});

const loadSettings = () => {
  const stored = storageService.get<number>("graphql-analyzer-max-depth");
  maxDepth.value =
    stored !== undefined && stored > 0 ? stored : DEFAULT_MAX_DEPTH;
};

const saveSettings = async () => {
  if (maxDepth.value < 1 || maxDepth.value > 250) {
    sdk.window.showToast("Max Depth must be between 1 and 250", {
      variant: "error",
    });
    return;
  }
  await storageService.set("graphql-analyzer-max-depth", maxDepth.value);
  sdk.window.showToast("Settings saved successfully", { variant: "success" });
  isVisible.value = false;
};

const resetSettings = () => {
  maxDepth.value = DEFAULT_MAX_DEPTH;
};

watch(
  () => visible,
  (newValue) => {
    if (newValue === true) {
      loadSettings();
    }
  },
);
</script>

<template>
  <Dialog
    v-model:visible="isVisible"
    modal
    class="w-125"
    :pt="{
      root: { class: 'p-0 rounded overflow-hidden' },
      header: {
        class:
          'p-4 border-b border-line-subtle bg-surface-raised flex items-center justify-between',
      },
      content: { class: 'p-4 bg-surface-page' },
      footer: {
        class:
          'p-4 border-t border-line-subtle flex justify-end gap-2 bg-surface-raised',
      },
      closeButton: {
        class:
          'text-fg-subtle hover:text-fg-strong w-8 h-8 flex items-center justify-center',
      },
      closeButtonIcon: { class: 'text-fg-subtle text-heading' },
    }"
  >
    <template #header>
      <div class="flex items-center justify-between w-full">
        <span class="text-heading font-bold text-fg-strong">Settings</span>
      </div>
    </template>
    <div class="p-4 bg-surface-page space-y-4">
      <div>
        <div class="flex items-center gap-2 mb-2">
          <label class="text-caption font-medium text-fg-default"
            >Max Depth</label
          >
          <i
            v-tooltip="
              'Recommended to keep max depth under 10. Increasing this value will generate longer GraphQL queries with more nested fields, which may impact performance and readability.'
            "
            class="fas fa-info-circle text-fg-muted cursor-help hover:text-fg-subtle transition-colors"
          />
        </div>
        <InputNumber
          v-model="maxDepth"
          :min="1"
          :max="250"
          class="w-full"
          :pt="{
            root: { class: 'w-full' },
            input: {
              class:
                'bg-surface-raised border-line-subtle text-fg-strong w-full',
            },
          }"
        />
        <p class="text-caption text-fg-muted mt-2">
          Controls the maximum nesting depth for generated GraphQL queries.
          Lower values produce shorter, more readable queries.
        </p>
      </div>
    </div>
    <template #footer>
      <Button
        label="Reset"
        severity="contrast"
        outlined
        size="small"
        @click="resetSettings"
      />
      <Button
        label="Save"
        severity="primary"
        size="small"
        @click="saveSettings"
      />
    </template>
  </Dialog>
</template>
