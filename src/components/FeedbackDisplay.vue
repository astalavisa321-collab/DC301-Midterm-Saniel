<script setup>
import FeedbackForm from './FeedbackForm.vue'

function receiveFeedback(feedback) {
  console.log(feedback.name)
  console.log(feedback.studentId)
  console.log(feedback.email)
  console.log(feedback.course)
  console.log(feedback.rating)
  console.log(feedback.recommendation)
  console.log(feedback.feedback)
}
</script>

<template>
  <FeedbackForm
    @submitFeedback="receiveFeedback"
  />
</template>