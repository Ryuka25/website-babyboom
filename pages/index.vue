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
      <NuxtImg src="/assets/bg.webp" alt="Example Image" class="h-full object-cover w-full brightness-75 " />
      <div class="absolute bottom-0 mx-auto w-full animate-bounce text-white text-xl flex flex-col items-center">
        Scroll down
        <Icon name="material-symbols:keyboard-double-arrow-down size-12" />
      </div>
    </div>
    <div class="w-full min-h-screen flex justify-center items-center antialiased">
      <div class="max-w-5xl w-full h-ful mx-auto flex">
        <div class="w-1/2 flex flex-col justify-center gap-7">
          <div class="text-7xl text-pretty font-serif">
            Joyful parenting made simple
          </div>
          <div class="w-3/5">
            Shop trusted baby essentials and discover smart parenting tips — all in one cozy place with BabyBoom.
          </div>
          <div>
            <button class="bg-black hover:bg-black/80 text-white px-8 py-2 rounded-lg">
              Learn More
            </button>
          </div>
        </div>
        <div class="w-1/2 flex justify-end items-center">
          <img src="/assets/hero-image.webp" alt="hero" class="w-3/4 rounded-lg" />
        </div>
      </div>
    </div>
  </div>
</template>