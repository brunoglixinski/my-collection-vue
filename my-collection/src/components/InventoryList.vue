<template>
  <div class="card shadow-sm border-0">
    <div class="table-responsive">
      <table class="table table-hover align-middle mb-0">
        <thead class="table-light">
          <tr>
            <th>Item</th>
            <th>Categoria</th>
            <th class="text-center">Qtd.</th>
            <th>Preço</th>
            <th class="text-end px-4">Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in items" :key="item.id">
            <td class="fw-bold">{{ item.name }}</td>
            <td><span class="badge rounded-pill bg-secondary">{{ item.category }}</span></td>
            <td class="text-center">{{ item.quantity }}</td>
            <td>R$ {{ item.price.toFixed(2) }}</td>
            <td class="text-end px-4">
              <button class="btn btn-sm btn-outline-warning me-2" @click="$emit('edit', item)">Editar</button>
              <button class="btn btn-sm btn-outline-danger" @click="$emit('delete', item.id)">Excluir</button>
            </td>
          </tr>
          <tr v-if="items.length === 0">
            <td colspan="5" class="text-center py-5 text-muted">Inventário vazio.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default { props: ['items'] }
</script>