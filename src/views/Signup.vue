<template>
  <div
    class="min-h-screen bg-gray-50 flex items-center justify-center px-4 py-12"
  >
    <Toast v-if="toast" v-bind="toast" @close="toast = null" />

    <div class="max-w-md w-full">
      <div class="bg-white rounded-lg shadow-lg p-8">
        <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">
          Create Account
        </h2>

        <form @submit.prevent="handleSubmit" class="space-y-6">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Name
            </label>
            <input
              type="text"
              v-model="formData.name"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="Enter your name"
            />
            <p v-if="errors.name" class="text-red-500 text-sm mt-1">
              {{ errors.name }}
            </p>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Email
            </label>
            <input
              type="email"
              v-model="formData.email"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="Enter your email"
            />
            <p v-if="errors.email" class="text-red-500 text-sm mt-1">
              {{ errors.email }}
            </p>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Password
            </label>
            <input
              type="password"
              v-model="formData.password"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="Enter your password"
            />
            <p v-if="errors.password" class="text-red-500 text-sm mt-1">
              {{ errors.password }}
            </p>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Confirm Password
            </label>
            <input
              type="password"
              v-model="formData.confirmPassword"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="Confirm your password"
            />
            <p v-if="errors.confirmPassword" class="text-red-500 text-sm mt-1">
              {{ errors.confirmPassword }}
            </p>
          </div>

          <button
            type="submit"
            class="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700 transition"
          >
            Sign Up
          </button>
        </form>

        <p class="text-center mt-6 text-gray-600">
          Already have an account?
          <router-link
            to="/auth/login"
            class="text-blue-600 hover:underline font-semibold"
          >
            Login
          </router-link>
        </p>

        <router-link
          to="/"
          class="block text-center mt-4 text-gray-600 hover:text-gray-800"
        >
          ← Back to Home
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { auth } from "../utils/auth";
import Toast from "../components/Toast.vue";

const router = useRouter();
const formData = ref({
  name: "",
  email: "",
  password: "",
  confirmPassword: "",
});
const errors = ref({});
const toast = ref(null);

const validate = () => {
  const newErrors = {};
  if (!formData.value.name) newErrors.name = "Name is required";
  if (!formData.value.email) {
    newErrors.email = "Email is required";
  } else if (!/\S+@\S+\.\S+/.test(formData.value.email)) {
    newErrors.email = "Email is invalid";
  }
  if (!formData.value.password) {
    newErrors.password = "Password is required";
  } else if (formData.value.password.length < 6) {
    newErrors.password = "Password must be at least 6 characters";
  }
  if (formData.value.password !== formData.value.confirmPassword) {
    newErrors.confirmPassword = "Passwords do not match";
  }
  return newErrors;
};

const handleSubmit = () => {
  const newErrors = validate();

  if (Object.keys(newErrors).length > 0) {
    errors.value = newErrors;
    return;
  }

  const result = auth.signup(
    formData.value.email,
    formData.value.password,
    formData.value.name
  );
  if (result.success) {
    toast.value = { message: "Account created successfully!", type: "success" };
    setTimeout(() => router.push("/dashboard"), 1000);
  } else {
    toast.value = { message: result.error, type: "error" };
  }
};
</script>
