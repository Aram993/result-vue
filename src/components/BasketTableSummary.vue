<template>
  <td colspan="5">
    <div class="basket-table__summary">
      <p class="basket-table__total">Total <b>$ {{ totalPrice.toFixed(2) }}</b></p>
      <p>Tax $ {{ totalTax.toFixed(2) }} </p>
    </div>
  </td>
</template>
<script setup>
  defineProps({
    totalPrice: {
      type: Number,
      required: true
    },

    totalTax: {
      type: Number,
      required: true
    }
  })
</script>
<style>
  .basket-table__summary {
    text-align: right;
  }

  .basket-table__total {
    font-size: 1.4rem;
  }
</style>
