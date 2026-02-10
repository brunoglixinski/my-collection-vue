<template>
  <div class="modal fade" id="itemModal" tabindex="-1" ref="modalElement">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header bg-dark text-white">
          <h5 class="modal-title">{{ isEditing ? 'Editar Item' : 'Novo Item' }}</h5>
          <button type="button" class="btn-close btn-close-white" @click="hide"></button>
        </div>
        <form @submit.prevent="submitForm">
          <div class="modal-body">
            <div class="mb-3">
              <label class="form-label">Nome</label>
              <input v-model="formData.name" type="text" class="form-control" required>
            </div>
            <div class="mb-3">
              <label class="form-label">Categoria</label>
              <select v-model="formData.category" class="form-select" required>
                <option value="Eletrônicos">Eletrônicos</option>
                <option value="Livros">Livros</option>
                <option value="Outros">Outros</option>
              </select>
            </div>
            <div class="row">
              <div class="col-6 mb-3">
                <label class="form-label">Qtd</label>
                <input v-model.number="formData.quantity" type="number" class="form-control" min="1" required>
              </div>
              <div class="col-6 mb-3">
                <label class="form-label">Preço (R$)</label>
                <input v-model.number="formData.price" type="number" step="0.01" class="form-control" required>
              </div>
            </div>
          </div>
          <div class="modal-footer">
            <button type="button" class="btn btn-secondary" @click="hide">Cancelar</button>
            <button type="submit" class="btn btn-primary">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { Modal } from 'bootstrap';
export default {
  data() {
    return {
      modalInstance: null,
      isEditing: false,
      formData: { id: null, name: '', category: 'Outros', quantity: 1, price: 0 }
    }
  },
  mounted() { this.modalInstance = new Modal(this.$refs.modalElement); },
  methods: {
    show(item = null) {
      this.isEditing = !!item;
      this.formData = item ? { ...item } : { id: null, name: '', category: 'Outros', quantity: 1, price: 0 };
      this.modalInstance.show();
    },
    hide() { this.modalInstance.hide(); },
    submitForm() { this.$emit('save', { ...this.formData }); this.hide(); }
  }
}
</script>