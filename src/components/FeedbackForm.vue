<script setup>
import { ref } from 'vue'

const emit = defineEmits(['feedback-submitted'])

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const rating = ref('')
const recommendation = ref(false)
const feedback = ref('')

const submitForm = () => {
  emit('feedback-submitted', {
    name: studentName.value,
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
  <form @submit.prevent="submitForm">

    <div>
      <label>Student Name:</label>
      <input v-model="studentName" type="text" required>
    </div>

    <div>
      <label>Student ID:</label>
      <input v-model="studentId" type="text" required>
    </div>

    <div>
      <label>Email:</label>
      <input v-model="email" type="email" required>
    </div>

    <div>
      <label>Course:</label>
      <select v-model="course" required>
        <option value="">Select Course</option>
        <option value="BSIT">BSIT</option>
        <option value="BCS">BCS</option>
        <option value="BSIS">BSIS</option>
      </select>
    </div>

    <div>
      <label>Rating:</label>

      <label>
        <input v-model="rating" type="radio" value="1" required>
        1
      </label>

      <label>
        <input v-model="rating" type="radio" value="2">
        2
      </label>

      <label>
        <input v-model="rating" type="radio" value="3">
        3
      </label>

      <label>
        <input v-model="rating" type="radio" value="4">
        4
      </label>

      <label>
        <input v-model="rating" type="radio" value="5">
        5
      </label>
    </div>

    <div>
      <label>
        <input v-model="recommendation" type="checkbox">
        I recommend this course to other students.
      </label>
    </div>

    <div>
      <label>Feedback:</label>
      <textarea v-model="feedback" required></textarea>
    </div>

    <button type="submit">Submit</button>

  </form>
</template>