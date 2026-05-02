<script setup>
import { ref } from "vue";

const email = ref("");
const submitted = ref(false);

function handleSubmit() {
  if (!email.value) return;
  submitted.value = true;
  email.value = "";
}
</script>

<template>
  <main class="hero">
    <div class="hero-content">
      <h1 class="title animate-fade-in" style="animation-delay: 0.1s">
        sbox<span class="dot">.</span>blue
      </h1>
      <p class="tagline animate-fade-in" style="animation-delay: 0.3s">
        Coming soon.
      </p>

      <!-- <form
        class="signup animate-fade-in"
        style="animation-delay: 0.5s"
        @submit.prevent="handleSubmit"
      >
        <input
          v-model="email"
          type="email"
          placeholder="your@email.com"
          required
          aria-label="Email address"
        />
        <button type="submit">Notify me</button>
      </form>

      <p
        v-if="submitted"
        class="confirmation animate-fade-in"
        style="animation-delay: 0s"
      >
        Thanks — we'll be in touch.
      </p> -->
    </div>

    <footer class="footer animate-fade-in" style="animation-delay: 0.7s">
      &copy; 2026 sbox.blue
    </footer>
  </main>
</template>
