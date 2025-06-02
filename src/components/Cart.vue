<template>
  <div class="cart">
    <div class="cart-header">
      <h2>Your Cart <span v-if="cart.length">({{ totalQuantity }})</span></h2>
    </div>

    <img v-if="cart.length === 0" src="@/assets/images/illustration-empty-cart.svg" alt="Empty Cart" />
    <p v-if="cart.length === 0">Your added items will appear here</p>

    <ul v-else>
      <li v-for="item in cart" :key="item.name" class="cart-item">
        <div class="cart-item-header">
          <span>{{ item.name }}</span>
          <button class="remove-btn" @click="$emit('remove-from-cart', item)">×</button>
        </div>
        <div class="cart-item-details">
          <span class="cart-item-quantity">{{ item.quantity }}x</span>
          <span>${{ item.price.toFixed(2) }}</span>
          <span>= ${{ (item.price * item.quantity).toFixed(2) }}</span>
        </div>
      </li>
    </ul>

    <div class="total" v-if="cart.length">
      <p class="p-cart">Order Total: <strong>${{ totalPrice }}</strong></p>
    </div>

    <div class="order-summary" v-if="cart.length">
      <div class="delivery-info"><img src="C:\Users\Alwaysgame\OneDrive\Desktop\javascript\desert cart\src\assets\images\icon-carbon-neutral.svg">This is a <strong>carbon-neutral</strong> delivery</div>
      <button class="order-btn" @click="confirmOrder">Confirm Order</button>
    </div>

  
    <OrderConfirmation 
      :show="showPopup" 
      :cart="cart" 
      :totalPrice="totalPrice"
      @close="showPopup = false"
    />
  </div>
</template>

<script>
import OrderConfirmation from "./OrderConfirmation.vue";

export default {
  components: { OrderConfirmation },
  props: ["cart"],
  data() {
    return {
      showPopup: false,
    };
  },
  computed: {
    totalQuantity() {
      return this.cart.reduce((sum, item) => sum + item.quantity, 0);
    },
    totalPrice() {
      return this.cart.reduce((total, item) => total + item.price * item.quantity, 0).toFixed(2);
    },
  },
  methods: {
    confirmOrder() {
      this.showPopup = true;
    },
  },
};
</script>

<style scoped>
.order-btn {
  background-color: #ce0101c8;
  color: white;
  padding: 12px 16px;
  font-size: 16px;
  font-weight: bold;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  width: 100%;
  transition: background 0.3s;
}
.order-btn:hover {
  background-color: #d80e00;
}
/* .p-cart{
  text-align: left;
  justify-content: space-between;
}
 strong{
  text-align: right;
} */

</style>
