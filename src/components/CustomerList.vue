<template>
  <div class="mt-75 layout-column justify-content-center align-items-center">
    <section class="layout-row align-items-center justify-content-center">
      <!-- Input -->
      <input
        type="text"
        class="large"
        placeholder="Name"
        v-model="customerName"
        data-testid="app-input"
      />

      <!-- Add Customer Button -->
      <button
        type="submit"
        class="ml-30"
        data-testid="submit-button"
        @click="addCustomer"
      >
        Add Customer
      </button>
    </section>

    <!-- Customer List -->
    <ul
      v-if="customers.length"
      class="styled mt-50"
      data-testid="customer-list"
    >
      <li
        v-for="(customer, index) in customers"
        :key="'list-item' + index"
        :data-testid="'list-item' + index"
        class="slide-up-fade-in"
      >
        {{ customer }}
      </li>
    </ul>
  </div>
</template>

<script>
import { ref } from "vue";

export default {
  name: "CustomerList",
  setup() {
    const customerName = ref("");
    const customers = ref([]);

    const addCustomer = () => {
      const name = customerName.value.trim();
      if (name) {
        customers.value.push(name);
        customerName.value = ""; // Clear input
      }
    };

    return {
      customerName,
      customers,
      addCustomer,
    };
  },
};
</script>

<style scoped>
.large {
  padding: 8px 12px;
  font-size: 16px;
}
.ml-30 {
  margin-left: 30px;
}
.mt-50 {
  margin-top: 50px;
}
.slide-up-fade-in {
  animation: slideUpFadeIn 0.3s ease forwards;
}
@keyframes slideUpFadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
