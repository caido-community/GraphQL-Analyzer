<script setup lang="ts">
import Button from "primevue/button";
import Card from "primevue/card";

defineOptions({ name: "DashboardHeader" });

defineEmits<{
  (e: "import-schema"): void;
}>();
</script>

<template>
  <Card
    class="h-fit"
    :pt="{
      body: { class: 'h-fit p-0' },
      content: { class: 'h-fit flex flex-col' },
    }"
  >
    <template #content>
      <div class="flex justify-between items-center p-4">
        <div>
          <h3 class="text-heading font-bold">GraphQL Schema Scanner</h3>
          <p class="text-caption text-fg-subtle">
            Discover and analyze GraphQL endpoints to identify schema
            information and security insights.
          </p>
        </div>
        <Button
          label="Import Schema"
          icon="fas fa-file-import"
          severity="contrast"
          outlined
          size="small"
          @click="$emit('import-schema')"
        />
      </div>
    </template>
  </Card>
</template>
