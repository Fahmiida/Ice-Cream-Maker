<template>
  <div id="modal">
    <div class="backdrop" @click="hideOrderForm"></div>
    <div class="modalBody">
      <div class="formContainer" id="orderForm">
        <h1>Complete the form below and hit submit</h1>
        <form class="orderForm" @submit.prevent="onSubmit">
          <ul>
            <li>
              <input type="text" v-model="name" class="fieldStyle fieldSplit alignLeft" placeholder="Name" />
              <input type="text" v-model="phone" class="fieldStyle fieldSplit alignRight" placeholder="Phone no." />
            </li>
            <input type="hidden" :value="total" />
            <li>
              <textarea v-model="address" class="fieldStyle" placeholder="Address"></textarea>
            </li>
            <li>
              <input type="submit" value="Submit" />
            </li>
          </ul>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  cart: Array,
  total: Number
});

const emit = defineEmits(['toggle-order-form', 'clear-cart']);

const name = ref('');
const phone = ref('');
const address = ref('');

function hideOrderForm() {
  emit('toggle-order-form');
}

function onSubmit() {
  const orderDetails = {
    name: name.value,
    phone: phone.value,
    address: address.value,
    total: props.total
  };
  console.log(orderDetails);
  hideOrderForm();
  emit('clear-cart');
}
</script>


