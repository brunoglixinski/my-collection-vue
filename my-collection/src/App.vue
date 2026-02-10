<template>
  <div class="bg-light min-vh-100">
    <Navbar />
    <main class="container mt-4 pb-5">
      <div class="d-flex justify-content-between align-items-end mb-4">
        <div>
          <h1 class="h3 mb-0">Meu Inventário</h1>
          <p class="text-muted small">Gerencie suas coleções pessoais</p>
        </div>
        <button class="btn btn-primary shadow-sm fw-bold" @click="openModal()">
          + Adicionar Item
        </button>
      </div>

      <Dashboard :items="inventory" />

      <InventoryList 
        :items="inventory" 
        @edit="openModal" 
        @delete="removeItem" 
      />
    </main>
    <ItemModal ref="theModal" @save="handleSave" />
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue';
import Dashboard from './components/Dashboard.vue';
import InventoryList from './components/InventoryList.vue';
import ItemModal from './components/ItemModal.vue';

export default {
  name: 'App',
  components: { Navbar, Dashboard, InventoryList, ItemModal },
  data() {
    return { inventory: [] }
  },
  mounted() {
    const data = localStorage.getItem('ap04_inventory');
    if (data) this.inventory = JSON.parse(data);
  },
  methods: {
    openModal(item = null) {
      this.$refs.theModal.show(item);
    },
    handleSave(itemData) {
      if (itemData.id) {
        const index = this.inventory.findIndex(i => i.id === itemData.id);
        this.inventory[index] = itemData;
      } else {
        itemData.id = Date.now();
        this.inventory.push(itemData);
      }
      this.saveToStorage();
    },
    removeItem(id) {
      if (confirm('Deseja excluir este item?')) {
        this.inventory = this.inventory.filter(i => i.id !== id);
        this.saveToStorage();
      }
    },
    saveToStorage() {
      localStorage.setItem('ap04_inventory', JSON.stringify(this.inventory));
    }
  }
}
</script>