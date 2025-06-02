<template>
  <div v-if="show" class="modal-overlay">
    <div class="modal">
      <div class="modal-header">
        <img src="C:\Users\Alwaysgame\OneDrive\Desktop\javascript\desert cart\src\assets\images\icon-order-confirmed.svg" alt="Success" class="checkmark-img" />
        <h2 class="order-h2">Order Confirmed</h2>
        <p class="order-p">We hope you enjoy your food!</p>
      </div>

      <ul class="order-items">
        <li v-for="item in cart" :key="item.name">
          <img :src="item.image" alt="" class="item-img" />
          <div class="item-details">
            <span class="item-name">{{ item.name }}</span>
            <span class="item-meta">{{ item.quantity }}x @ ${{ item.price.toFixed(2) }}</span>
          </div>
          <span class="item-price">${{ (item.price * item.quantity).toFixed(2) }}</span>
        </li>
      </ul>

      <p class="total">Order Total <strong>${{ totalPrice }}</strong></p>

      <button class="confirm-btn" @click="$emit('close')">Start New Order</button>
    </div>
  </div>
</template>

<script>
export default {
  props: ["show", "cart", "totalPrice"],
};
</script>

<style scoped>
/* Modal Background */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

/* Modal Box */
.modal {
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0px 5px 15px rgba(0, 0, 0, 0.2);
  max-width: 500px;  /* Increased width */
  text-align: center;
  width: 90%; /* Ensures responsiveness */
}


/* Header */
.modal-header {
  display: flex;
  flex-direction: column;
  align-items: left;
}
.order-h2{
  text-align: left;
  font-size: 24px;

}
.order-p{
  text-align: left;
  font-size: 14px;
}

.checkmark-img {
  width: 40px;
  margin-bottom: 10px;
}

/* Order Items List */
.order-items {
  list-style: none;
  padding: 0;
  margin: 20px 0;
}

.order-items li {
  display: flex;
  align-items: left;
  justify-content: space-between;
  background: #fafafa;
  padding: 10px 12px;
  border-radius: 8px;
  margin-bottom: 10px;
}

.item-img {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  object-fit: cover;
  margin-right: 10px;
  align-items: start;
}

.item-details {
  display: flex;
  flex-direction: column;
  text-align: center;
  flex-grow: 1;
}

.item-name {
  font-weight: bold;
  font-size: 16px;
}

.item-meta {
  font-size: 14px;
  color: gray;
}

.item-price {
  font-weight: bold;
  text-align: end;
}

/* Order Total */
.total {
  font-size: 18px;
  font-weight: bold;
  margin-top: 10px;
  text-align: right;
}

/* Confirm Button */
.confirm-btn {
  background-color: #d40707;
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

.confirm-btn:hover {
  background-color: #db1212;
}
</style>
