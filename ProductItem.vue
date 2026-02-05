<script>
export default {
  props: ['product'],
  emits: ['remove', 'increment', 'decrement']
}
</script>

<template>
  <div
    class="item"
    @dblclick="$emit('remove', product.id)"
  >
    <strong>{{ product.name }}</strong>
    — {{ product.price * product.count}} ₽

    <div>
      <button @click="$emit('decrement', product.id)">
        -
      </button>

      {{ product.count }}

      <button @click="$emit('increment', product.id)">
        +
      </button>
    </div>
  </div>
</template>

<style>


.item {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 8px;
}
button {
  margin: 0 4px;
}
</style>
