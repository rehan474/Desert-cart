<template>
  <div class="dessert-card">
    <img :src="dessert.image" :alt="dessert.name" />
    <h4><span class="extra-word">{{ dessert.category }}</span></h4>
    <h3>{{ dessert.name }}</h3>
    <p>${{ dessert.price }}</p>

    <!-- Dynamic Add to Cart Button / Quantity Selector -->
    <button 
      class="btn" 
      :class="{ 'selected': quantity > 0 }" 
      @click="handleCartAction"
    >
      <template v-if="quantity === 0">
        <img src="@/assets/images/icon-add-to-cart.svg" alt="Cart Icon" class="icon" />
        Add to Cart
      </template>
      <template v-else>
        <img src="@/assets/images/icon-decrement-quantity.svg" @click.stop="decrementQuantity" alt="Minus Icon" />
        <span>{{ quantity }}</span>
        <img src="@/assets/images/icon-increment-quantity.svg" @click.stop="incrementQuantity" alt="Plus Icon" />
      </template>
    </button>
  </div>
</template>

<script>
export default {
  props: ['dessert', 'cart'],
  data() {
    return {
      quantity: 0
    };
  },
  watch: {
    cart: {
      handler(newCart) {
        const item = newCart.find(i => i.name === this.dessert.name);
        this.quantity = item ? item.quantity : 0;
      },
      deep: true
    }
  },
  methods: {
    handleCartAction() {
      if (this.quantity === 0) {
        this.quantity = 1;
        this.$emit('add-to-cart', this.dessert);
      }
    },
    incrementQuantity() {
      this.quantity++;
      this.$emit('update-quantity', this.dessert, this.quantity);
    },
    decrementQuantity() {
      if (this.quantity > 1) {
        this.quantity--;
        this.$emit('update-quantity', this.dessert, this.quantity);
      } else {
        this.quantity = 0;
        this.$emit('remove-from-cart', this.dessert);
      }
    }
  }
};
</script>

<style scoped>

</style>
