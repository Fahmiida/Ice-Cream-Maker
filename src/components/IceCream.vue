<template>
  <div class="icecream" id="icecream">
    <p class="cone"></p>

    <div
      v-for="(cartItem, index) in cart"
      :key="index"
      :class="['scoop', cartItem.name.toLowerCase()]"
    ></div>

    <img v-if="cart.length > 0" class="cherry" :src="cherry" alt="Cherry" />
    <img v-else class="question" :src="question" alt="Question Mark" />
  </div>
</template>

<script setup>
import { defineProps } from 'vue';
import cherry from '../assets/cherry.png';
import question from '../assets/question.png';

defineProps({
  cart: {
    type: Array,
    required: true
  }
});
</script>
