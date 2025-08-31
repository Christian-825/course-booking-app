<template>
  <div class="container mt-5" style="max-width: 600px;">
    <h2 class="mb-4 text-primary">Edit Course</h2>
    <form @submit.prevent="updateCourse">
      <div class="mb-3">
        <label class="form-label">Name</label>
        <input v-model="name" type="text" class="form-control" required />
      </div>

      <div class="mb-3">
        <label class="form-label">Description</label>
        <textarea v-model="description" class="form-control" rows="3" required></textarea>
      </div>

      <div class="mb-3">
        <label class="form-label">Price</label>
        <input v-model.number="price" type="number" class="form-control" required />
      </div>

      <button
        type="submit"
        class="btn btn-primary w-100"
        :disabled="loading"
      >
        {{ loading ? 'Updating...' : 'Update Course' }}
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api from '../api'
import { Notyf } from 'notyf'
import 'notyf/notyf.min.css'

const route = useRoute()
const router = useRouter()
const courseId = route.params.id
const notyf = new Notyf()

const name = ref('')
const description = ref('')
const price = ref(0)
const loading = ref(false)

// Store original values
const originalName = ref('')
const originalDescription = ref('')
const originalPrice = ref(0)

// Check if any field was changed
const isUnchanged = computed(() => {
  return (
    name.value.trim() === originalName.value.trim() &&
    description.value.trim() === originalDescription.value.trim() &&
    price.value === originalPrice.value
  )
})

onMounted(async () => {
  try {
    const res = await api.get(`/courses/specific/${courseId}`)
    name.value = res.data.name
    description.value = res.data.description
    price.value = res.data.price

    originalName.value = res.data.name
    originalDescription.value = res.data.description
    originalPrice.value = res.data.price
  } catch (err) {
    notyf.error('Failed to load course')
  }
})

const updateCourse = async () => {
  if (isUnchanged.value) {
    notyf.error('No changes detected')
    return
  }

  try {
    loading.value = true
    const token = localStorage.getItem('token')
    await api.patch(
      `/courses/${courseId}`,
      {
        name: name.value,
        description: description.value,
        price: price.value
      },
      {
        headers: {
          Authorization: `Bearer ${token}`
        }
      }
    )
    notyf.success('Course updated successfully')
    router.push('/courses')
  } catch (err) {
    const msg = err.response?.data?.message || 'Update failed'
    notyf.error(msg)
  } finally {
    loading.value = false
  }
}
</script>
