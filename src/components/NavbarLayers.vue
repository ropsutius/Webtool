<script setup>
import { ref } from 'vue';
import {
  MAX_LAYERS,
  canUseLayers,
  getMatrix,
  setLayers,
} from '../webtool/Matrix';

const options = ref([]);

// The weave isn't reactive, so check it each time the menu opens
function updateOptions() {
  const { layers } = getMatrix();
  options.value = Array.from({ length: MAX_LAYERS }, (_, i) => ({
    layers: i + 1,
    isCurrent: i + 1 === layers,
    isUsable: canUseLayers(i + 1),
  }));
}

function select(layers) {
  setLayers(layers);
  updateOptions();
}
</script>

<template>
  <div class="layers" @mouseenter="updateOptions">
    <span class="label">Layers <span class="arrow">&#9656;</span></span>
    <div class="submenu">
      <button
        v-for="option in options"
        :key="option.layers"
        type="button"
        :disabled="!option.isUsable"
        :aria-pressed="option.isCurrent"
        :title="option.isUsable ? undefined : 'Doesn\'t fit this weave'"
        @click="select(option.layers)"
      >
        <span class="check">{{ option.isCurrent ? '✓' : '' }}</span>
        {{ option.layers }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.layers {
  position: relative;
  color: black;
  font-size: 12px;
  user-select: none;
}

.label {
  display: flex;
  justify-content: space-between;
  padding: 6px 16px;
}

.layers:hover .label {
  background-color: #ddd;
}

.submenu {
  display: none;
  position: absolute;
  top: 0;
  left: 100%;
  min-width: 80px;
  background-color: #f9f9f9;
  box-shadow: 0px 8px 16px 0px rgba(0, 0, 0, 0.2);
}

.layers:hover .submenu {
  display: block;
}

.submenu button {
  display: block;
  width: 100%;
  padding: 6px 16px 6px 8px;
  border: none;
  background: none;
  color: black;
  font: inherit;
  text-align: left;
  cursor: pointer;
}

.submenu button:hover:enabled {
  background-color: #ddd;
}

.submenu button:disabled {
  color: #aaa;
  cursor: not-allowed;
}

.check {
  display: inline-block;
  width: 14px;
}
</style>
