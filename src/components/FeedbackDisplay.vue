<script setup>
defineProps({
  feedback: {
    type: Object,
    default: null
  }
})
</script>

<template>
  <div v-if="feedback">
    <h2>Submitted Feedback</h2>

    <p>Name: {{ feedback.name }}</p>
    <p>Student ID: {{ feedback.studentId }}</p>
    <p>Email: {{ feedback.email }}</p>
    <p>Course: {{ feedback.course }}</p>
    <p>Rating: {{ feedback.rating }}</p>
    <p>
      Recommendation:
      {{ feedback.recommendation ? 'Yes' : 'No' }}
    </p>
    <p>Feedback: {{ feedback.feedback }}</p>
  </div>
</template>