<template>
  <div>
    <h1>Desserts</h1>
    <div class="container">
      <div class="desserts">
        <DessertCard 
          v-for="dessert in desserts" 
          :key="dessert.name" 
          :dessert="dessert" 
          :cart="cart"
          @add-to-cart="addToCart" 
          @update-quantity="updateQuantity"
          @remove-from-cart="removeFromCart"
        />
      </div>
      <Cart 
        :cart="cart" 
        @update-quantity="updateQuantity"
        @remove-from-cart="removeFromCart" 
        @confirm-order="showOrderPopup = true" 
      />
    </div>
    <OrderConfirmation 
      v-if="showOrderPopup" 
      :show="showOrderPopup" 
      @confirm="placeOrder" 
      @close="showOrderPopup = false" 
    />
  </div>
</template>

<script>
import DessertCard from './components/DessertCard.vue';
import Cart from './components/Cart.vue';
import OrderConfirmation from './components/OrderConfirmation.vue';

export default {
  components: {
    DessertCard,
    Cart,
    OrderConfirmation
  },
  data() {
    return {
      desserts: [
        { name: 'Waffle with Berries', category: 'Waffle', price: 6.5, image: './src/assets/images/image-waffle-desktop.jpg' },
        { name: 'Vanilla Bean Crème Brûlée', category: 'Vanilla', price: 7.0, image: './src/assets/images/image-creme-brulee-desktop.jpg' },
        { name: 'Macaron Mix of Five', category: 'Macaron', price: 8.0, image: './src/assets/images/image-macaron-desktop.jpg' },
        { name: 'Classic Tiramisu', category: 'Tiramisu', price: 5.5, image: './src/assets/images/image-tiramisu-desktop.jpg' },
        { name: 'Pistachio Baklava', category: 'Baklava', price: 4.0, image: './src/assets/images/image-baklava-desktop.jpg' },
        { name: 'Lemon Meringue Pie', category: 'Pie', price: 5.0, image: './src/assets/images/image-meringue-desktop.jpg' },
        { name: 'Red Velvet Cake', category: 'Cake', price: 4.5, image: './src/assets/images/image-cake-desktop.jpg' },
        { name: 'Salted Caramel Brownie', category: 'Brownie', price: 5.5, image: './src/assets/images/image-brownie-desktop.jpg' },
        { name: 'Vanilla Panna Cotta', category: 'Panna Cotta', price: 6.5, image: './src/assets/images/image-panna-cotta-desktop.jpg' }
      ],
      
      cart: [],
      showOrderPopup: false
    };
  },
  mounted() {
    const savedCart = sessionStorage.getItem('cart');
    if (savedCart) {
      this.cart = JSON.parse(savedCart);
    }
  },
  methods: {
    addToCart(dessert) {
      const existingItem = this.cart.find(item => item.name === dessert.name);
      if (existingItem) {
        this.updateQuantity(existingItem, existingItem.quantity + 1);
      } else {
        this.cart.push({ ...dessert, quantity: 1 });
      }
      this.syncCart();
    },
    updateQuantity(item, quantity) {
      const cartItem = this.cart.find(i => i.name === item.name);
      if (cartItem) {
        cartItem.quantity = quantity;
      }
      if (quantity <= 0) {
        this.removeFromCart(item);
      }
      this.syncCart();
    },
    removeFromCart(item) {
      this.cart = this.cart.filter(i => i.name !== item.name);
      this.syncCart();
    },
    syncCart() {
      this.cart = [...this.cart]; 
      sessionStorage.setItem('cart', JSON.stringify(this.cart));
    },
    placeOrder() {
      alert('Your order has been placed successfully!');
      this.cart = [];
      sessionStorage.removeItem('cart');
      this.showOrderPopup = false;
    }
  }
};
</script>
