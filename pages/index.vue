<script setup lang="ts">
import NavBar from "./nav-bar.vue";

const navbarVariant = ref<"transparent" | "light">("transparent");

onMounted(() => {
  document.addEventListener("scroll", () => {
    if (window.scrollY > 5) {
      navbarVariant.value = "light";
    } else {
      navbarVariant.value = "transparent";
    }
  });
});

useSeoMeta({
  title: "BabyBoom | Lovanirina R. — React, Vue & Python Developer in Antananarivo",
  description: "Experienced developer Lovanirina R. from Antananarivo, Madagascar, specializing in Python, React, and Vue. Creating modern, scalable web solutions for the BabyBoom project."
});

</script>

<template>
  <div class="relative">
    <div id="navbar" class="fixed t-0 l-0 w-full z-10">
      <NavBar :variant="navbarVariant" />
      <!-- <NavBar variant="transparent" /> -->
    </div>
    <div class="h-screen relative flex">
      <NuxtImg src="/assets/bg.webp" alt="Example Image" class="h-full object-cover w-full brightness-75"
        loading="eager" fetchpriority="high" />
      <div class="absolute bottom-0 mx-auto w-full animate-bounce text-white text-xl flex flex-col items-center">
        Scroll down
        <Icon name="material-symbols:keyboard-double-arrow-down" class="size-12" />
      </div>
    </div>
    <div class="w-full min-h-screen flex justify-center items-center antialiased px-5 mt-16">
      <div class="max-w-5xl w-full h-full mx-auto flex flex-col lg:flex-row gap-8">
        <div class="w-full lg:w-1/2 flex flex-col justify-center gap-7">
          <div class="text-6xl lg:text-7xl font-serif text-center lg:text-left text-balance">
            Joyful parenting made simple
          </div>
          <div class="w-full lg:w-3/5">
            Shop trusted baby essentials and discover smart parenting tips — all in one cozy place with BabyBoom.
          </div>
          <div>
            <button class="bg-black hover:bg-black/80 text-white px-8 py-2 rounded-lg w-full lg:max-w-max">
              Learn More
            </button>
          </div>
        </div>
        <div class="w-full lg:w-1/2 flex justify-end items-center">
          <img src="/assets/hero-image.webp" alt="hero" class="w-full rounded-lg">
        </div>
      </div>
    </div>
    <footer class="flex flex-col items-center justify-between gap-4 p-6 lg:p-10 lg:px-20 mt-16">
      <ul class="flex items-center gap-4">
        <li>
          <NuxtLink to="https://www.linkedin.com/in/lovanirina-r" target="_blank" class="group h-12 w-12 p-2"
            aria-label="Linkedin Contact">
            <Icon name="ph:linkedin-logo-duotone"
              class="size-8 group-hover:text-black/80 transform duration-200 group-hover:scale-110" />
          </NuxtLink>
        </li>
        <li>
          <NuxtLink to="https://x.com/lovanirina_r" target="_blank" class="group h-12 w-12 p-2" aria-label="X Contact">
            <Icon name="ph:x-logo-duotone"
              class="size-8 group-hover:text-black/80 transform duration-200 group-hover:scale-110" />
          </NuxtLink>
        </li>
        <li>
          <NuxtLink to="mailto:contact.lovanirina@gmail.com" target="_blank" class="group h-12 w-12 p-2"
            aria-label="Mail Contact">
            <Icon name="ph:envelope-simple-duotone"
              class="size-8 group-hover:text-black/80 transform duration-200 group-hover:scale-110" />
          </NuxtLink>
        </li>
        <li>
          <NuxtLink to="https://wa.me/+261388107179" target="_blank" class="group h-12 w-12 p-2"
            aria-label="Whatsapp Contact">
            <Icon name="ph:whatsapp-logo-duotone"
              class="size-8 group-hover:text-black/80 transform duration-200 group-hover:scale-110" />
          </NuxtLink>
        </li>
        <li>
          <NuxtLink to="https://github.com/Ryuka25/" target="_blank" class="group h-12 w-12 p-2"
            aria-label="Github Contact">
            <Icon name="ph:github-logo-duotone"
              class="size-8 group-hover:text-black/80 transform duration-200 group-hover:scale-110" />
          </NuxtLink>
        </li>
      </ul>
      <div class="flex flex-col items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <div class="text-black text-xs">
            Crafted with ❤️ by
            <span class="text-black-accent font-semibold">
              Lovanirina R.
            </span>
          </div>
        </div>
        <div class="text-black text-center text-xs">
          © Copyright 2025 Antananarivo. All rights reserved.
        </div>
      </div>
    </footer>
  </div>
</template>