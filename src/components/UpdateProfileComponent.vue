<template>
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-md-6">
        <div class="card shadow-sm">
          <div class="card-body">
            <h3 class="mb-3 text-black">Update Profile</h3>

            <form @submit.prevent="updateProfile">
              <div class="mb-3">
                <label for="firstName" class="form-label">First Name</label>
                <input
                  v-model="firstName"
                  type="text"
                  class="form-control"
                  id="firstName"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="lastName" class="form-label">Last Name</label>
                <input
                  v-model="lastName"
                  type="text"
                  class="form-control"
                  id="lastName"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="mobileNo" class="form-label">Mobile Number</label>
                <input
                  v-model="mobileNo"
                  type="tel"
                  class="form-control"
                  id="mobileNo"
                  required
                />
              </div>

              <button
                type="submit"
                class="btn btn-primary w-100"
              >
                Update Profile
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { Notyf } from 'notyf'
import 'notyf/notyf.min.css'
import { useGlobalStore } from '../stores/global'
import api from '../api.js'

const { user } = useGlobalStore()

const firstName = ref('')
const lastName = ref('')
const mobileNo = ref('')

// Store original values
const originalFirstName = ref('')
const originalLastName = ref('')
const originalMobileNo = ref('')

const notyf = new Notyf()

onMounted(() => {
  firstName.value = user.firstName || ''
  lastName.value = user.lastName || ''
  mobileNo.value = user.mobileNo || ''

  originalFirstName.value = firstName.value
  originalLastName.value = lastName.value
  originalMobileNo.value = mobileNo.value
})

// Detect if any changes were made
const isUnchanged = computed(() => {
  return (
    firstName.value.trim() === originalFirstName.value.trim() &&
    lastName.value.trim() === originalLastName.value.trim() &&
    mobileNo.value.trim() === originalMobileNo.value.trim()
  )
})

const updateProfile = async () => {
  if (isUnchanged.value) {
    notyf.error('No changes detected')
    return
  }

  try {
    const token = localStorage.getItem('token')
    if (!token) {
      notyf.error('No token found. Please log in again.')
      return
    }

    const payload = {
      firstName: firstName.value,
      lastName: lastName.value,
      mobileNo: mobileNo.value
    }

    await api.put('/users/profile', payload, {
      headers: {
        Authorization: `Bearer ${token}`
      }
    })

    // Update global user store
    user.firstName = firstName.value
    user.lastName = lastName.value
    user.mobileNo = mobileNo.value

    // Update original values to match new saved ones
    originalFirstName.value = firstName.value
    originalLastName.value = lastName.value
    originalMobileNo.value = mobileNo.value

    notyf.success('Profile updated successfully!')
  } catch (error) {
    console.error(error)
    notyf.error('Failed to update profile.')
  }
}
</script>
