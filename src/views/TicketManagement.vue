<template>
  <Layout>
    <Toast v-if="toast" v-bind="toast" @close="toast = null" />

    <div class="bg-gray-50 min-h-screen">
      <div class="max-w-container mx-auto px-4 py-8">
        <!-- Header -->
        <div class="flex justify-between items-center mb-8 flex-wrap gap-4">
          <h1 class="text-4xl font-bold text-gray-800">Ticket Management</h1>
          <div class="flex gap-3">
            <button
              @click="router.push('/dashboard')"
              class="px-6 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition"
            >
              Dashboard
            </button>
            <button
              @click="handleLogout"
              class="px-6 py-2 bg-red-500 text-white rounded-lg hover:bg-red-600 transition"
            >
              Logout
            </button>
          </div>
        </div>

        <!-- Create/Edit Form -->
        <div v-if="showForm" class="bg-white rounded-lg shadow-lg p-8 mb-8">
          <h2 class="text-2xl font-bold mb-6 text-gray-800">
            {{ editingTicket ? "Edit Ticket" : "Create New Ticket" }}
          </h2>

          <form @submit.prevent="handleSubmit" class="space-y-6">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Title <span class="text-red-500">*</span>
              </label>
              <input
                type="text"
                v-model="formData.title"
                class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                placeholder="Enter ticket title"
              />
              <p v-if="errors.title" class="text-red-500 text-sm mt-1">
                {{ errors.title }}
              </p>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Description
              </label>
              <textarea
                v-model="formData.description"
                class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                rows="4"
                placeholder="Enter ticket description"
              />
              <p v-if="errors.description" class="text-red-500 text-sm mt-1">
                {{ errors.description }}
              </p>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Status <span class="text-red-500">*</span>
              </label>
              <select
                v-model="formData.status"
                class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              >
                <option value="open">Open</option>
                <option value="in_progress">In Progress</option>
                <option value="closed">Closed</option>
              </select>
              <p v-if="errors.status" class="text-red-500 text-sm mt-1">
                {{ errors.status }}
              </p>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Priority
              </label>
              <select
                v-model="formData.priority"
                class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              >
                <option value="">Select priority</option>
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
              </select>
            </div>

            <div class="flex gap-3">
              <button
                type="submit"
                class="px-6 py-3 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700 transition"
              >
                {{ editingTicket ? "Update Ticket" : "Create Ticket" }}
              </button>
              <button
                type="button"
                @click="resetForm"
                class="px-6 py-3 bg-gray-300 text-gray-700 rounded-lg font-semibold hover:bg-gray-400 transition"
              >
                Cancel
              </button>
            </div>
          </form>
        </div>

        <button
          v-else
          @click="showForm = true"
          class="mb-8 px-8 py-3 bg-green-600 text-white rounded-lg font-semibold hover:bg-green-700 transition"
        >
          + Create New Ticket
        </button>

        <!-- Tickets List -->
        <div>
          <h2 class="text-2xl font-bold mb-6 text-gray-800">All Tickets</h2>

          <div
            v-if="tickets.length === 0"
            class="bg-white rounded-lg shadow-md p-12 text-center"
          >
            <p class="text-gray-500 text-lg">
              No tickets yet. Create your first ticket to get started!
            </p>
          </div>

          <div v-else class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <TicketCard
              v-for="ticket in tickets"
              :key="ticket.id"
              :ticket="ticket"
              @edit="handleEdit"
              @delete="handleDelete"
            />
          </div>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import { auth } from "../utils/auth";
import { storage } from "../utils/storage";
import Layout from "../components/Layout.vue";
import TicketCard from "../components/TicketCard.vue";
import Toast from "../components/Toast.vue";

const router = useRouter();
const tickets = ref([]);
const showForm = ref(false);
const editingTicket = ref(null);
const formData = ref({
  title: "",
  description: "",
  status: "open",
  priority: "",
});
const errors = ref({});
const toast = ref(null);

onMounted(() => {
  loadTickets();
});

const loadTickets = () => {
  tickets.value = storage.getTickets();
};

const validate = () => {
  const newErrors = {};
  if (!formData.value.title || formData.value.title.trim() === "") {
    newErrors.title = "Title is required";
  }
  if (!formData.value.status) {
    newErrors.status = "Status is required";
  }
  if (!["open", "in_progress", "closed"].includes(formData.value.status)) {
    newErrors.status = 'Status must be "open", "in_progress", or "closed"';
  }
  if (formData.value.description && formData.value.description.length > 500) {
    newErrors.description = "Description must be less than 500 characters";
  }
  return newErrors;
};

const handleSubmit = () => {
  const newErrors = validate();

  if (Object.keys(newErrors).length > 0) {
    errors.value = newErrors;
    return;
  }

  try {
    if (editingTicket.value) {
      storage.updateTicket(editingTicket.value.id, formData.value);
      toast.value = {
        message: "Ticket updated successfully!",
        type: "success",
      };
    } else {
      storage.addTicket(formData.value);
      toast.value = {
        message: "Ticket created successfully!",
        type: "success",
      };
    }

    resetForm();
    loadTickets();
  } catch (error) {
    toast.value = {
      message: "Failed to save ticket. Please try again.",
      type: "error",
    };
  }
};

const handleEdit = (ticket) => {
  editingTicket.value = ticket;
  formData.value = {
    title: ticket.title,
    description: ticket.description || "",
    status: ticket.status,
    priority: ticket.priority || "",
  };
  showForm.value = true;
  errors.value = {};
};

const handleDelete = (id) => {
  if (window.confirm("Are you sure you want to delete this ticket?")) {
    try {
      storage.deleteTicket(id);
      toast.value = {
        message: "Ticket deleted successfully!",
        type: "success",
      };
      loadTickets();
    } catch (error) {
      toast.value = {
        message: "Failed to delete ticket. Please try again.",
        type: "error",
      };
    }
  }
};

const resetForm = () => {
  formData.value = { title: "", description: "", status: "open", priority: "" };
  editingTicket.value = null;
  showForm.value = false;
  errors.value = {};
};

const handleLogout = () => {
  auth.logout();
  router.push("/");
};
</script>
