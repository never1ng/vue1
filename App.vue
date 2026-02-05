<script setup>
import { ref } from 'vue'
import ProductItem from './components/ProductItem.vue'

const products = ref([
  { id: 1, name: 'Велосипед', price: 1000, count: 1 },
  { id: 2, name: 'Мотоцикл', price: 120000, count: 1 },
  { id: 3, name: 'Скутер', price: 17000, count: 2 },
  { id: 4, name: 'Сноуборд', price: 19000, count: 4 }
])

function addProduct() {
  const result = prompt('Введите: Название Цена\nНапример: Велосипед 1000')
  if (!result) return

  const [name, price] = result.split(' ')
  if (!name || !price) return

  products.value.push({
    id: Date.now(),
    name,
    price: Number(price),
    count: 1
  })
}

function removeProduct(id) {
  products.value = products.value.filter(p => p.id !== id)
}

function increment(id) {
  const item = products.value.find(p => p.id === id)
  if (item && item.count < 25) {
    item.count++
  }
}

function decrement(id) {
  const index = products.value.findIndex(p => p.id === id)
  if (index === -1) return

  products.value[index].count--

  if (products.value[index].count === 0) {
    products.value.splice(index, 1)
  }
}
</script>

<template>
  <div>
    <h2>Список товаров</h2>

    <button @click="addProduct">
      Добавить товар
    </button>

    <ProductItem
      v-for="item in products"
      :key="item.id"
      :product="item"
      @remove="removeProduct"
      @increment="increment"
      @decrement="decrement"
    />
  </div>
</template>

<style>
button {
  margin-bottom: 10px;
}
</style>
