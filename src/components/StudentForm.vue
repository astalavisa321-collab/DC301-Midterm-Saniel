<script setup>
import { ref } from 'vue'

const emit = defineEmits(['student-submitted'])

const name = ref('')
const studID = ref('')
const email = ref('')
const course = ref('')
const yrLvl = ref('')

function submitStudent() {
  emit('student-submitted', {
    name: name.value,
    studID: studID.value,
    email: email.value,
    course: course.value,
    yrLvl: yrLvl.value
  })
}
</script>

<template>
  <div>
    <h2>Student Information Form</h2>

    <form @submit.prevent="submitStudent">

      <label>Student Name:</label>
      <input
        v-model="name"
        type="text"
        placeholder="Enter student name"
        required
      />
      <br /><br />

      <label>Student ID:</label>
      <input
        v-model="studID"
        type="text"
        placeholder="Enter student ID"
        required
      />
      <br /><br />

      <label>Course:</label>
      <select v-model="course" required>
        <option value="">Select Course</option>
        <option value="BSIT">BSIT</option>
        <option value="BSCS">BSCS</option>
        <option value="BSIS">BSIS</option>
      </select>
      <br /><br />

      <label>Year Level:</label>

      <label>
        <input
          type="radio"
          v-model="yrLvl"
          value="1st Year"
          name="yrLvl"
          required
        />
        1st Year
      </label>

      <label>
        <input
          type="radio"
          v-model="yrLvl"
          value="2nd Year"
          name="yrLvl"
        />
        2nd Year
      </label>

      <label>
        <input
          type="radio"
          v-model="yrLvl"
          value="3rd Year"
          name="yrLvl"
        />
        3rd Year
      </label>

      <label>
        <input
          type="radio"
          v-model="yrLvl"
          value="4th Year"
          name="yrLvl"
        />
        4th Year
      </label>

      <br /><br />

      <label>Email:</label>
      <input
        v-model="email"
        type="email"
        placeholder="Enter email"
        required
      />
      <br /><br />

      <button type="submit">Submit Student</button>

    </form>
  </div>
</template>