<script setup>
import { ref } from 'vue'

const page = ref('onboarding')

const goal = ref('')
const time = ref('')
const energy = ref('')

const goHome = () => {
  if (goal.value && time.value && energy.value) {
    page.value = 'home'
  } else {
    alert('Please answer all questions.')
  }
}

const workoutName = () => {
  if (energy.value === 'Exhausted') return 'Gentle Recovery Flow'
  if (energy.value === 'Normal') return 'Full Body Reset'
  return 'Energy Boost Circuit'
}

const exerciseName = () => {
  if (energy.value === 'Exhausted') return 'Neck & Shoulder Release'
  if (energy.value === 'Normal') return 'Bodyweight Squat'
  return 'Jumping Jacks'
}

const exerciseTip = () => {
  if (energy.value === 'Exhausted') return 'Relax your shoulders and breathe slowly.'
  if (energy.value === 'Normal') return 'Keep your chest lifted and move at your own pace.'
  return 'Stay light on your feet and keep a steady rhythm.'
}

const firstExercise = () => {
  if (energy.value === 'Exhausted') return 'Neck & Shoulder Release'
  if (energy.value === 'Normal') return 'Bodyweight Squat'
  return 'Jumping Jacks'
}


</script>

<template>
  <!-- ONBOARDING PAGE -->
  <div v-if="page === 'onboarding'" class="container">
    <h1>Move with Ease 👋</h1>
    <p class="subtitle">
      Answer 3 quick questions to get today's workout.
    </p>

    <!-- Question 1 -->
    <div class="section">
      <h2>What is your goal?</h2>

      <button
        :class="{ selected: goal === 'Stay Active' }"
        @click="goal = 'Stay Active'"
      >
        Stay Active
      </button>

      <button
        :class="{ selected: goal === 'Lose Weight' }"
        @click="goal = 'Lose Weight'"
      >
        Lose Weight
      </button>

      <button
        :class="{ selected: goal === 'Reduce Back Pain' }"
        @click="goal = 'Reduce Back Pain'"
      >
        Reduce Back Pain
      </button>
    </div>

    <!-- Question 2 -->
    <div class="section">
      <h2>How much time do you usually have?</h2>

      <button
        :class="{ selected: time === '10 min' }"
        @click="time = '10 min'"
      >
        10 min
      </button>

      <button
        :class="{ selected: time === '15 min' }"
        @click="time = '15 min'"
      >
        15 min
      </button>

      <button
        :class="{ selected: time === '20 min' }"
        @click="time = '20 min'"
      >
        20 min
      </button>
    </div>

    <!-- Question 3 -->
    <div class="section">
      <h2>How are you feeling today?</h2>

      <button
        :class="{ selected: energy === 'Energized' }"
        @click="energy = 'Energized'"
      >
        😊 Energized
      </button>

      <button
        :class="{ selected: energy === 'Normal' }"
        @click="energy = 'Normal'"
      >
        😐 Normal
      </button>

      <button
        :class="{ selected: energy === 'Exhausted' }"
        @click="energy = 'Exhausted'"
      >
        😫 Exhausted
      </button>
    </div>

    <button class="continue-btn" @click="goHome">
      Continue
    </button>
  </div>

<!-- HOME PAGE -->
<div v-if="page === 'home'" class="container">

  <p class="tag">AI Recommendation</p>

  <h1>Move with Ease 👋</h1>

  <p class="subtitle">
    Your AI coach picked the best workout for today.
  </p>

  <div class="card">

    <p class="small-title">
      Today's Workout
    </p>

    <h2>{{ time }} {{workoutName()}}</h2>

    <p class="desc">
      AI picked this session so you can start moving without making another decision.
    </p>

    <div class="reason-box">
      <p><strong>Why this workout?</strong></p>
      <p>Goal: {{ goal }}</p>
      <p>Time available: {{ time }}</p>
      <p>Energy level: {{ energy }}</p>
    </div>

    <p class="micro-copy">
      No equipment needed · Apartment friendly
    </p>

    <button
      class="continue-btn"
      @click="page = 'workout'"
    >
      Start Workout
    </button>

  </div>

</div>

<!-- WORKOUT PAGE -->
<div v-if="page === 'workout'" class="container">
  <p class="tag">Workout in Progress</p>

  <h1>{{ exerciseName() }}</h1>

  <p class="subtitle">
    Exercise 1 of 8 · 30 seconds
  </p>

  <div class="card exercise-card">
    <div class="timer">30</div>

    <p class="desc">
      {{ exerciseTip() }}
    </p>

    <div class="progress-bar">
      <div class="progress-fill"></div>
    </div>

    <button class="continue-btn" @click="page = 'complete'">
      Finish Workout
    </button>
  </div>
</div>

<!-- COMPLETE PAGE -->
<div v-if="page === 'complete'" class="container">

  <h1>🎉 Workout Complete!</h1>

  <div class="card">

    <h2>Great job showing up today.</h2>

    <p>{{ time }} completed</p>

    <p>🔥 3 Day Streak</p>

    <div class="reason-box">
      <p><strong>AI Insight</strong></p>

      <p>
        You are more likely to stay consistent when workouts match your daily energy level.
      </p>

      <p>
        Tomorrow, we will recommend a lighter recovery session if your energy drops.
      </p>
    </div>

    <p class="suggestion-title">
      Tomorrow's suggestion
    </p>

    <h2>A lighter recovery session</h2>

    <button class="continue-btn" @click="page = 'home'">
      Back to Home
    </button>

  </div>

</div>
</template>

<style>
body {
  margin: 0;
  font-family: Inter, system-ui, sans-serif;
  background: #FAF7F2;
}

.container {
  max-width: 420px;
  min-height: 100vh;
  margin: auto;
  padding: 40px 28px;
}

.subtitle {
  color: #666;
  margin-bottom: 30px;
}

.section {
  margin-bottom: 30px;
}

.section h2 {
  font-size: 18px;
  margin-bottom: 12px;
}

button {
  display: block;
  width: 100%;
  padding: 14px;
  margin-bottom: 10px;
  border: none;
  border-radius: 12px;
  background: white;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #eeeeee;
}

.selected {
  background: #CFA18D;
  color: white;
}

.continue-btn {
  background: #2F4858;
  color: white;
  font-weight: bold;
  border-radius: 16px;
}


.tag {
  display: inline-block;
  background: #e8f5e9;
  color: #8B5E4A;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: bold;
}

.card {
  background: white;
  padding: 24px;
  border-radius: 24px;
  margin-top: 20px;
  box-shadow: 0 80px 24px rgba(0,0,0,0.06);
}

.small-title {
  color: #666;
  font-size: 14px;
}

.desc {
  color: #555;
  line-height: 1.5;
}

.reason-box {
  background: #F8F2ED;
  padding: 14px;
  border-radius: 12px;
  margin-top: 20px;
}

.exercise-card {
  text-align: center;
}

.timer {
  font-size: 72px;
  font-weight: bold;
  margin: 30px 0;
}

.progress-bar {
  width: 100%;
  height: 10px;
  background: #eeeeee;
  border-radius: 999px;
  margin: 24px 0;
  overflow: hidden;
}

.progress-fill {
  width: 35%;
  height: 100%;
  background: #2F4858;
}

.micro-copy {
  color: #8B5E4A;
  font-size: 13px;
  text-align: center;
  margin: 16px 0;
}

.suggestion-title {
  margin-top: 20px;
  color: #8B5E4A;
  font-size: 14px;
}
</style>