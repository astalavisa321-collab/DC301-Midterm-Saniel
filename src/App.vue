<script setup>
import { ref } from 'vue'
import FeedbackForm from './components/FeedbackForm.vue'
import FeedbackDisplay from './components/FeedbackDisplay.vue'

const feedback = ref(null)

const handleFeedbackSubmitted = (data) => {
  feedback.value = data
}
</script>

<template>
  <h1>Student Feedback System</h1>

  <FeedbackForm @feedback-submitted="handleFeedbackSubmitted" />

  <FeedbackDisplay :feedback="feedback" />
</template>