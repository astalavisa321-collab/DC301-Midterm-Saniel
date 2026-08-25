<script setup>
import { ref } from 'vue'

const props = defineProps(['submitFeedback'])

const name = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const rating = ref('')
const recommendation = ref(false)
const feedback = ref('')

function submitFeedback() {
  props('submitFeedback', {
    name: name.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    rating: rating.value,
    recommendation: recommendation.value,
    feedback: feedback.value
  })
}
</script>

<template>
  <form @submit.prevent="submitFeedback">

    <input
      v-model="name"
      type="text"
      placeholder="Enter student name"
      required
    />
    <br>

    <input
      v-model="studentId"
      type="text"
      placeholder="Enter student ID"
      required
    />
    <br>

    <input
      v-model="email"
      type="email"
      placeholder="Enter email"
      required
    />
    <br>

    <label for="course">Course:</label>

    <select v-model="course">
      <option>BSIT</option>
      <option>BSCS</option>
      <option>BSIS</option>
    </select>

    <br>

    <label>Rating:</label>

    <input
      v-model="rating"
      type="radio"
      value="1"
    /> 1

    <input
      v-model="rating"
      type="radio"
      value="2"
    /> 2

    <input
      v-model="rating"
      type="radio"
      value="3"
    /> 3

    <input
      v-model="rating"
      type="radio"
      value="4"
    /> 4

    <input
      v-model="rating"
      type="radio"
      value="5"
    /> 5

    <br><br>

    <input
      v-model="recommendation"
      type="checkbox"
    />

    Would you recommend this course?

    <br>

    <textarea
      v-model="feedback"
      placeholder="Enter your feedback"
    ></textarea>

    <br><br>

    <button type="submit">
      Submit Feedback
    </button>

  </form>
</template>