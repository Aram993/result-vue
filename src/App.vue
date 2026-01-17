<script setup>
import { reactive, computed, provide } from 'vue';
import BasketTable from './components/BasketTable.vue';
import BasketTableSummary from './components/BasketTableSummary.vue';

const basket = reactive([
    {
      id: 1,
      name: 'Blue Flower Print Crop Top',
      color: 'Yellow',
      size: 'M',
      price: 29.0,
      quantity: 1,
      imageUrl: './assets/crop-top.png',
    },
    {
      id: 2,
      name: 'Levender Hoodie',
      color: 'Levender',
      size: 'XXL',
      price: 119.0,
      quantity: 1,
      imageUrl: './assets/hoodie.png',
    },
    {
      id: 3,
      name: 'Black Sweatshirt',
      color: 'Black',
      size: 'XXL',
      price: 123.0,
      quantity: 1,
      imageUrl: './assets/sweatshirt.png',
    },
]);

const descreaseItemQuantity = (item) => {
  if (item.quantity > 1) {
    item.quantity--;
  }
};

const increaseItemQuantity = (item) => {
  item.quantity++;
};

const removeItem = (index) => {
  basket.splice(index, 1);
};

const totalPrice = computed(() => {
  return basket.reduce((acc, item) => acc + item.price * item.quantity, 0);
});

const totalTax = computed(() => {
  return (totalPrice.value * 0.1);
});

provide("descreaseQuantity", descreaseItemQuantity)
provide("increaseQuantity", increaseItemQuantity)
provide("deleteItem", removeItem)
</script>

<template>
  <div class="container basket">
    <table class="basket-table">
      <thead class="basket-table__header">
        <tr>
          <th>Product Details</th>
          <th>Price</th>
          <th>Quantity</th>
          <th>Subtotal</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody class="basket-table__body">
        <BasketTable :basket="basket"/>

        <tr v-if="basket.length > 0">
          <BasketTableSummary  :total-price="totalPrice" :total-tax="totalTax"/>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style>

  body {
    background-color: #f0f0f0;
    font-family:
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    'Segoe UI',
    Roboto,
    Oxygen,
    Ubuntu,
    Cantarell,
    'Open Sans',
    'Helvetica Neue',
    sans-serif,
    sans-serif;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    background-color: #fff;
  }

  .basket-table {
    width: 100%;
    border-collapse: collapse;
  }

  .basket-table__header {
    background-color: #3c4242;
    color: #fff;
    font-weight: 400;
    text-transform: uppercase;
  }

  .basket-table__header th {
    padding: 2rem 1rem;
    font-weight: 400;
    text-align: center;
    border: 0;
  }

.basket-table__header th:first-child {
  text-align: left;
  padding-left: 5rem;
}

.basket-table__header th:last-child {
  padding-right: 5rem;
}

.basket-table__body td {
  padding: 3rem 2rem;
  text-align: center;
}

.basket-table__body td:first-child {
  text-align: left;
  padding-left: 5rem;
}

.basket-table__body td:last-child {
  padding-right: 5rem;
}
</style>

