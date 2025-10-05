<template>
  <div id="app">
    <header>
      <div class="container" id="header">
        <div>
          <img class="logo" :src="logo" alt="Logo" />
        </div>
        <div class="textRight">
          <img class="vueLogo" :src="vueLogo" alt="Vue.js" />
          <strong>Vue.js</strong>
        </div>
      </div>
    </header>

    <div class="mainBody" id="body">
      <div class="container" id="iceCreamBuilder">
        <IceCream :cart="cart" />

        <div id="builder">
          <div class="builder">
            <h3>
              Build your cool Ice Cream
              <span :style="cart.length === 0 ? { color: 'red' } : {}" class="quantity">
                {{ cart.length }}
              </span>
            </h3>

            <div id="items">
              <ul>
                <li class="item" v-for="variant in variants" :key="variant.id">
                  <span>{{ variant.name }}</span>
                  <div class="right">
                    <button class="plus rounded" @click="addToCart(variant.id)">+</button>
                    <button class="minus rounded" @click="removeFromCart(variant.id)">-</button>
                  </div>
                </li>
              </ul>
            </div>

            <div class="total" id="total">
              <div>Total Price</div>
              <div>{{ total }} Tk</div>
            </div>

            <button class="order rounded" @click="toggleModal">Proceed</button>
          </div>

          <OrderForm
            v-if="showModal"
            :cart="cart"
            :total="total"
            @toggle-order-form="toggleModal"
            @clear-cart="clearCart"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import IceCream from './components/IceCream.vue';
import OrderForm from './components/OrderForm.vue';

import logo from './assets/logo.svg';
import vueLogo from './assets/vue.svg';


const variants = ref([
  { id: 1, name: 'Vanilla', price: 130 },
  { id: 2, name: 'Chocolate', price: 120 },
  { id: 3, name: 'Strawberry', price: 90 },
  { id: 4, name: 'Orange', price: 70 },
  { id: 5, name: 'Lemon', price: 30 },
]);

const cart = ref([]);
const showModal = ref(false);

function addToCart(variantId) {
  const item = variants.value.find((v) => v.id === variantId);
  if (item) cart.value.push(item);
}

function removeFromCart(variantId) {
  const index = cart.value.findIndex(v => v.id === variantId);
  if (index !== -1) cart.value.splice(index, 1);
}

function toggleModal() {
  showModal.value = !showModal.value;
}

function clearCart() {
  cart.value = [];
}

const total = computed(() => cart.value.reduce((sum, v) => sum + v.price, 0));
</script>