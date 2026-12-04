<script setup lang="ts">
import { onMounted, ref } from "vue";

import type { D3Node } from "./types";

const { minimapViewBox, minimapViewport, cachedD3Data } = defineProps<{
  minimapViewBox: { x: number; y: number; width: number; height: number };
  minimapViewport: { x: number; y: number; width: number; height: number };
  cachedD3Data: { nodes: D3Node[]; links: unknown[] } | undefined;
}>();

const emit = defineEmits<{
  "minimap-svg-ready": [svg: SVGSVGElement];
}>();

const minimapSvgRef = ref<SVGSVGElement | undefined>(undefined);

onMounted(() => {
  if (minimapSvgRef.value !== undefined) {
    emit("minimap-svg-ready", minimapSvgRef.value);
  }
});
</script>

<template>
  <div
    v-if="cachedD3Data !== undefined"
    class="absolute bottom-4 right-4 w-48 h-32 border border-line-strong rounded overflow-hidden bg-surface-page"
  >
    <svg
      ref="minimapSvgRef"
      class="w-full h-full bg-surface-raised"
      :viewBox="`${minimapViewBox.x} ${minimapViewBox.y} ${minimapViewBox.width} ${minimapViewBox.height}`"
    >
      <defs>
        <mask id="minimap-mask">
          <rect
            :x="minimapViewBox.x"
            :y="minimapViewBox.y"
            :width="minimapViewBox.width"
            :height="minimapViewBox.height"
            fill="white"
          />
          <rect
            :x="minimapViewport.x"
            :y="minimapViewport.y"
            :width="minimapViewport.width"
            :height="minimapViewport.height"
            fill="black"
          />
        </mask>
      </defs>

      <g v-memo="[cachedD3Data]">
        <rect
          v-for="node in cachedD3Data.nodes"
          :key="node.id"
          :x="node.x"
          :y="node.y"
          :width="node.width"
          :height="node.height"
          :fill="node.color"
          opacity="0.6"
          stroke="none"
        />
      </g>

      <g>
        <rect
          :x="minimapViewBox.x"
          :y="minimapViewBox.y"
          :width="minimapViewBox.width"
          :height="minimapViewBox.height"
          fill="black"
          opacity="0.25"
          mask="url(#minimap-mask)"
          pointer-events="none"
        />

        <rect
          class="minimap-viewport fill-fg-strong/5 stroke-line-primary cursor-move"
          :x="minimapViewport.x"
          :y="minimapViewport.y"
          :width="minimapViewport.width"
          :height="minimapViewport.height"
          stroke-width="35"
          opacity="0.95"
        />
      </g>
    </svg>
    <div
      class="absolute top-1 left-1 text-caption text-fg-muted px-2 py-1 rounded bg-surface-page/60"
    >
      Minimap
    </div>
  </div>
</template>
