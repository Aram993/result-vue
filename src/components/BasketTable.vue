<template>
  <tr v-for="(item, index) in basket" :key="item.id">
    <BasketTableItem :item="item" :index="index"/>
  </tr>
  <tr v-if="basket.length === 0">
    <td colspan="5">
      <p class="basket-table__empty">No items</p>
    </td>
  </tr>
</template>

<script setup>
import BasketTableItem from './BasketTableItem.vue';

defineProps({
  basket: {
    type: Array,
    required: true
  }
})

</script>

<style>
  .basket-table__empty {
    text-align: center;
    color: #a7a7a7;
  }
</style>
