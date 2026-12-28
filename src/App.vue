<script setup>
import { reactive } from 'vue';
import Navbar from './components/Navbar.vue';
import AppCanvas from './components/AppCanvas.vue';
import NewForm from './components/NewForm.vue';
import ImportForm from './components/ImportForm.vue';
import ExportForm from './components/ExportForm.vue';
import Modal from './components/Modal.vue';

const state = reactive({
  exportModal: false,
  importModal: false,
  newModal: false,
});
</script>

<template>
  <Navbar :state="state" />
  <AppCanvas />
  <p class="small-screen-note">Weave Designer works best on a computer with a mouse.</p>

  <Modal
    id="new"
    title="New Project"
    v-if="state.newModal"
    @close-modal="() => (state.newModal = false)"
  >
    <NewForm />
  </Modal>
  <Modal
    id="import"
    title="Open Project"
    v-if="state.importModal"
    @close-modal="() => (state.importModal = false)"
  >
    <ImportForm />
  </Modal>
  <Modal
    id="export"
    title="Export Project"
    v-if="state.exportModal"
    @close-modal="() => (state.exportModal = false)"
  >
    <ExportForm />
  </Modal>
</template>

<style scoped>
.small-screen-note {
  display: none;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  box-sizing: border-box;
  height: 44px;
  margin: 0;
  padding: 0 8px;
  background-color: #333;
  font-size: 13px;
  line-height: 44px;
  white-space: nowrap;
  text-align: center;
}

@media (max-width: 700px), (hover: none) {
  .small-screen-note {
    display: block;
  }
}
</style>
