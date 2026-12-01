<script setup lang="ts">
import Button from "primevue/button";
import Dialog from "primevue/dialog";
import { computed, ref } from "vue";

import { useSDK } from "@/plugins/sdk";

defineOptions({ name: "ImportSchemaDialog" });

const { visible, importFile } = defineProps<{
  visible: boolean;
  importFile: (file: File) => Promise<boolean>;
}>();

const emit = defineEmits<{
  (e: "update:visible", value: boolean): void;
}>();

const sdk = useSDK();

const selectedFile = ref<File | undefined>(undefined);
const isDraggingOver = ref(false);
const isImporting = ref(false);
const fileInputRef = ref<HTMLInputElement | undefined>(undefined);

const triggerFileInput = () => {
  if (isImporting.value) return;
  fileInputRef.value?.click();
};

const isVisible = computed({
  get: () => visible,
  set: (value) => emit("update:visible", value),
});

const acceptedExtensions = ".json";

const handleFileSelect = (event: Event) => {
  if (isImporting.value) return;
  const input = event.target as HTMLInputElement;
  if (input.files !== null && input.files.length > 0) {
    const file = input.files[0];
    if (file !== undefined) {
      selectedFile.value = file;
    }
  }
};

const handleDrop = (event: DragEvent) => {
  event.preventDefault();
  if (isImporting.value) return;
  isDraggingOver.value = false;

  if (
    event.dataTransfer?.files !== undefined &&
    event.dataTransfer.files.length > 0
  ) {
    const file = event.dataTransfer.files[0];
    if (file !== undefined) {
      selectedFile.value = file;
    }
  }
};

const handleDragOver = (event: DragEvent) => {
  event.preventDefault();
  if (isImporting.value) return;
  isDraggingOver.value = true;
};

const handleDragLeave = () => {
  isDraggingOver.value = false;
};

const clearFile = () => {
  if (isImporting.value) return;
  selectedFile.value = undefined;
  if (fileInputRef.value !== undefined) fileInputRef.value.value = "";
};

const formatFileSize = (bytes: number): string => {
  if (bytes < 1024) return `${bytes} B`;
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
  return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
};

const handleImport = async () => {
  if (selectedFile.value === undefined) {
    sdk.window.showToast("Please select a file first", { variant: "warning" });
    return;
  }

  isImporting.value = true;
  try {
    if (await importFile(selectedFile.value)) isVisible.value = false;
  } catch (error) {
    const message = error instanceof Error ? error.message : "Unknown error";
    sdk.window.showToast(`Import failed: ${message}`, { variant: "error" });
  } finally {
    isImporting.value = false;
  }
};

const resetAndClose = () => {
  selectedFile.value = undefined;
  if (fileInputRef.value !== undefined) fileInputRef.value.value = "";
  isImporting.value = false;
  isVisible.value = false;
};
</script>

<template>
  <Dialog
    v-model:visible="isVisible"
    modal
    class="w-130"
    :closable="!isImporting"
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
    @hide="resetAndClose"
  >
    <template #header>
      <div class="flex items-center gap-2">
        <i class="fas fa-file-import text-fg-link"></i>
        <span class="text-heading font-bold text-fg-strong">Import Schema</span>
      </div>
    </template>

    <div class="space-y-4">
      <p class="text-caption text-fg-subtle">
        Import a GraphQL introspection JSON file to explore the schema in
        Explorer and Voyager.
      </p>

      <div
        :class="{
          'border-2 border-dashed rounded p-6 text-center transition-all duration-200': true,
          'cursor-pointer': !isImporting,
          'cursor-not-allowed opacity-60': isImporting,
          'border-line-primary bg-surface-primary': isDraggingOver,
          'border-line-success bg-surface-success':
            !isDraggingOver && selectedFile !== undefined,
          'border-line-default hover:border-line-strong bg-surface-raised':
            !isDraggingOver && selectedFile === undefined,
        }"
        :aria-disabled="isImporting"
        @drop="handleDrop"
        @dragover="handleDragOver"
        @dragleave="handleDragLeave"
        @click="triggerFileInput"
      >
        <input
          ref="fileInputRef"
          type="file"
          :accept="acceptedExtensions"
          :disabled="isImporting"
          class="hidden"
          @change="handleFileSelect"
        />

        <div v-if="selectedFile === undefined">
          <i
            class="fas fa-cloud-upload-alt icon-message text-fg-muted mb-3"
          ></i>
          <div class="text-caption font-medium text-fg-default mb-1">
            Drop a JSON file here or click to browse
          </div>
          <div class="text-caption text-fg-muted">
            Supports introspection query results (.json)
          </div>
        </div>

        <div v-else>
          <div class="flex items-center justify-center gap-3">
            <i class="fas fa-file-code text-title text-fg-success"></i>
            <div class="text-left">
              <div class="text-caption font-medium text-fg-strong">
                {{ selectedFile.name }}
              </div>
              <div class="text-caption text-fg-muted">
                {{ formatFileSize(selectedFile.size) }}
              </div>
            </div>
            <Button
              v-tooltip="'Remove file'"
              icon="fas fa-times"
              severity="danger"
              size="small"
              text
              :disabled="isImporting"
              @click.stop="clearFile"
            />
          </div>
        </div>
      </div>

      <div
        class="text-caption text-fg-muted border border-line-subtle rounded p-3 bg-surface-raised"
      >
        <div class="flex items-center gap-2 mb-2 text-fg-subtle font-medium">
          <i class="fas fa-info-circle"></i>
          <span>Supported format</span>
        </div>
        <div class="space-y-1">
          <div>
            <strong>JSON Introspection</strong> - the result of running an
            introspection query against a GraphQL endpoint.
          </div>
        </div>
      </div>
    </div>

    <template #footer>
      <Button
        label="Cancel"
        severity="contrast"
        outlined
        size="small"
        :disabled="isImporting"
        @click="resetAndClose"
      />
      <Button
        label="Import"
        icon="fas fa-file-import"
        size="small"
        :loading="isImporting"
        :disabled="isImporting || selectedFile === undefined"
        @click="handleImport"
      />
    </template>
  </Dialog>
</template>
