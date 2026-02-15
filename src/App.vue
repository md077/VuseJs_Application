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

    <!-- Render customer list only if there is at least one customer -->
    <ul v-if="customers.length" class="styled mt-50" data-testid="customer-list">
      <li
        v-for="(customer, index) in customers"
        :key="'list-item' + index"
        :data-testid="'list-item' + index"
      >
        {{ customer }}
      </li>
    </ul>
  </div>
</template>

<script>
import { ref, defineComponent } from "vue";

export default defineComponent({
  name: "CustomerList",
  setup() {
    const customerName = ref(""); // input value
    const customers = ref([]);    // customer list

    const addCustomer = () => {
      const name = customerName.value.trim();
      if (!name) return;           // ❌ Do nothing if input is empty
      customers.value.push(name);  // ✅ Add customer
      customerName.value = "";     // clear input
    };

    return { customerName, customers, addCustomer };
  },
});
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
</style>
