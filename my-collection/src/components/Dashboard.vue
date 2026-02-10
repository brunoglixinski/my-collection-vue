<template>
  <div class="row g-4 mb-4">
    <div class="col-md-6">
      <div class="card bg-primary text-white shadow-sm h-100">
        <div class="card-body text-center">
          <h5 class="card-title opacity-75">Itens Registrados</h5>
          <h2 class="display-4 fw-bold">{{ items.length }}</h2>
        </div>
      </div>
    </div>
    <div class="col-md-6">
      <div class="card bg-success text-white shadow-sm h-100">
        <div class="card-body text-center">
          <h5 class="card-title opacity-75">Valor Total</h5>
          <h2 class="display-4 fw-bold">R$ {{ totalValue.toFixed(2) }}</h2>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: ['items'],
  computed: {
    totalValue() {
      return this.items.reduce((acc, item) => acc + (item.price * item.quantity), 0);
    }
  }
}
</script>