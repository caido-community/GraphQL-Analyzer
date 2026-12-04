<script setup lang="ts">
import { useDebounceFn, whenever } from "@vueuse/core";
import Button from "primevue/button";
import ContextMenu from "primevue/contextmenu";
import { nextTick, ref } from "vue";

const isEditable = defineModel<boolean>("isEditable", { default: false });

const { isSelected, label, status } = defineProps<{
  isSelected: boolean;
  label: string;
  status?: string;
}>();

const emit = defineEmits<{
  (e: "select", event: MouseEvent): void;
  (e: "rename", newName: string): void;
  (e: "delete"): void;
}>();

const newValue = ref("");
const inputRef = ref<HTMLInputElement>();
const contextMenuRef = ref<InstanceType<typeof ContextMenu>>();

const contextMenuItems = [
  {
    label: "Rename",
    icon: "fas fa-pencil",
    command: () => {
      isEditable.value = true;
    },
  },
  {
    label: "Delete",
    icon: "fas fa-trash",
    command: () => {
      emit("delete");
    },
  },
];

const getStatusColor = (status?: string) => {
  switch (status) {
    case "success":
      return "bg-fill-success";
    case "error":
      return "bg-fill-danger";
    case "warning":
      return "bg-fill-secondary";
    default:
      return "bg-fill-neutral";
  }
};

const onDoubleClick = () => {
  isEditable.value = true;
};

const onRightClick = (event: MouseEvent) => {
  contextMenuRef.value?.show(event);
};

whenever(isEditable, async () => {
  newValue.value = label;
  await nextTick();

  const input = inputRef.value;
  if (input !== undefined) {
    input.focus();
    input.select();
  }
});

const onSubmit = useDebounceFn(() => {
  if (newValue.value !== label) {
    emit("rename", newValue.value);
  }

  isEditable.value = false;
}, 10);

const onSelect = (event: MouseEvent) => {
  emit("select", event);
};
</script>

<template>
  <div
    :data-is-selected="isSelected"
    :data-is-editable="isEditable"
    @dblclick="onDoubleClick"
    @contextmenu.prevent="onRightClick"
  >
    <Button
      :class="[
        isSelected ? '!border-line-selected' : '!border-line-subtle',
        '!bg-surface-page border rounded !ring-0 flex-1',
      ]"
      severity="contrast"
      size="small"
      outlined
      @mousedown="onSelect"
    >
      <div class="flex items-center gap-2">
        <div
          v-if="status"
          :class="['w-1.5 h-1.5 rounded-full', getStatusColor(status)]"
        ></div>

        <template v-if="isEditable">
          <div class="relative">
            <span class="invisible px-1 whitespace-nowrap">{{ newValue }}</span>
            <input
              ref="inputRef"
              v-model="newValue"
              autocomplete="off"
              name="label"
              class="absolute top-0 left-0 w-full h-full px-1 text-caption focus:outline outline-1 outline-line-focus rounded bg-surface-page overflow-hidden text-ellipsis"
              @focusout.prevent="onSubmit"
              @keydown.enter.prevent="onSubmit"
            />
          </div>
        </template>
        <span v-else class="px-1 whitespace-nowrap">{{ label }}</span>
      </div>
    </Button>

    <ContextMenu ref="contextMenuRef" :model="contextMenuItems" />
  </div>
</template>
