<template>
  <ul class="review-tiles">
    <li v-for="(review, index) in filteredReviews" :key="review.id" class="review-tiles__item">
      <ReviewListItem
      :review="review"
      :index="index" />
    </li>

    <li
      v-if="filteredReviews.length === 0"
      class="reviews-tiles__item reviews-tiles__item--empty">
    <p>Нет отзывов по выбранному фильтру.</p>
    </li>
  </ul>
</template>
<script setup>
import ReviewListItem from './ReviewListItem.vue';

  defineProps({
    filteredReviews: {
      type: Array,
      required: true
    }
  })

</script>
<style scoped>
  .review-tiles {
    display: flex;
    flex-wrap: wrap;
    list-style: none;
    gap: 1rem;
    padding: 0;
  }

  .review-tiles__item {
    flex-basis: calc(100% / 3 - 5rem);
    border: 1px solid #bebcbd;
    border-radius: 10px;
    padding: 1rem 2rem;
  }

  .reviews-tiles__item--empty {
    text-align: center;
    padding: 1rem;
    font-style: italic;
    color: #777;
  }

  @media screen and (max-width: 850px) {
    .review-tiles__item {
      flex-basis: calc(100% - 2rem);
    }
  }
</style>
