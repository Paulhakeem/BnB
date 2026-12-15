<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";
import { RouterLink } from "vue-router";

const slides = [
  {
    src: new URL("../assets/images/seatroom.jpg", import.meta.url).href,
    alt: "Bright apartment living room with a blue sofa and balcony windows",
  },
  {
    src: new URL("../assets/images/balcon.jpg", import.meta.url).href,
    alt: "Private apartment balcony overlooking the neighborhood",
  },
  {
    src: new URL("../assets/images/bedroom.jpg", import.meta.url).href,
    alt: "Comfortable bedroom in the one-bedroom apartment",
  },
];

const activeSlide = ref(0);
let slideshowInterval: ReturnType<typeof setInterval> | undefined;

onMounted(() => {
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;

  slideshowInterval = setInterval(() => {
    activeSlide.value = (activeSlide.value + 1) % slides.length;
  }, 6500);
});

onUnmounted(() => {
  if (slideshowInterval) clearInterval(slideshowInterval);
});
</script>

<template>
  <section
    aria-labelledby="hero-title"
    class="relative isolate overflow-hidden bg-[#12231f] text-white"
  >
    <Transition name="hero-photo">
      <img
        :key="activeSlide"
        :src="slides[activeSlide].src"
        :alt="slides[activeSlide].alt"
        class="absolute inset-0 h-full w-full object-cover object-[center_64%]"
      />
    </Transition>
    <div
      class="absolute inset-0 bg-gradient-to-r from-[#10231f]/90 via-[#10231f]/65 to-[#10231f]/10"
    ></div>
    <div
      class="absolute inset-0 bg-gradient-to-t from-[#10231f]/75 via-transparent to-[#10231f]/15"
    ></div>

    <div
      class="relative mx-auto flex min-h-[min(760px,calc(100svh-4rem))] max-w-7xl flex-col justify-end px-5 pb-20 pt-24 sm:px-8 lg:grid lg:min-h-[680px] lg:grid-cols-[minmax(0,1fr)_300px] lg:items-end lg:gap-16 lg:px-10 lg:pb-24"
    >
      <div class="max-w-3xl pb-8 lg:pb-10">
        <p
          class="mb-6 inline-flex items-center gap-2 rounded-full border border-white/25 bg-white/10 px-4 py-2 text-xs font-semibold uppercase tracking-[0.18em] text-white/90 backdrop-blur-md"
        >
          <span class="h-2 w-2 rounded-full bg-[#f1bd76]"></span>
          Your home away from home
        </p>
        <h1
          id="hero-title"
          class="max-w-3xl text-5xl font-semibold leading-[0.98] tracking-[-0.045em] sm:text-6xl lg:text-7xl"
        >
          Make room for
          <span class="mt-2 block font-light italic text-[#f1bd76]">
            the good days.
          </span>
        </h1>
        <p class="mt-6 max-w-xl text-base leading-7 text-white/80 sm:text-lg">
          Settle into a bright one-bedroom apartment with a private balcony,
          comfortable spaces, and the freedom to enjoy your stay at your own
          pace.
        </p>

        <div class="mt-9 flex flex-wrap gap-3">
          <RouterLink
            to="/book-now"
            class="inline-flex min-h-14 items-center justify-center gap-3 rounded-full bg-[#e6a957] px-7 font-semibold text-[#172722] shadow-[0_12px_35px_rgba(0,0,0,0.2)] transition hover:-translate-y-0.5 hover:bg-[#f0bd76] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white"
          >
            Book your stay
            <i class="fa-solid fa-arrow-right text-sm" aria-hidden="true"></i>
          </RouterLink>
          <RouterLink
            to="/photo-tour"
            class="inline-flex min-h-14 items-center justify-center gap-3 rounded-full border border-white/45 bg-white/10 px-7 font-semibold text-white backdrop-blur-md transition hover:bg-white/20 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white"
          >
            <i class="fa-regular fa-images text-sm" aria-hidden="true"></i>
            Explore the apartment
          </RouterLink>
        </div>

        <div class="mt-10 flex flex-wrap gap-x-7 gap-y-3 text-sm text-white/85">
          <span class="inline-flex items-center gap-2">
            <i class="fa-solid fa-bed text-[#f1bd76]" aria-hidden="true"></i>
            One bedroom
          </span>
          <span class="inline-flex items-center gap-2">
            <i class="fa-solid fa-cloud-sun text-[#f1bd76]" aria-hidden="true"></i>
            Private balcony
          </span>
          <span class="inline-flex items-center gap-2">
            <i class="fa-solid fa-utensils text-[#f1bd76]" aria-hidden="true"></i>
            In-apartment kitchen
          </span>
        </div>
      </div>

      <aside
        class="mb-2 rounded-3xl border border-white/20 bg-[#12231f]/55 p-6 shadow-2xl backdrop-blur-xl lg:mb-10"
        aria-label="Nightly rate"
      >
        <p class="text-sm font-medium text-white/70">A relaxed stay from</p>
        <p class="mt-2 flex items-baseline gap-2">
          <span class="text-5xl font-semibold tracking-tight">$25</span>
          <span class="text-sm text-white/70">/ night</span>
        </p>
        <div class="my-5 h-px bg-white/20"></div>
        <p class="text-sm leading-6 text-white/75">
          Make yourself at home. We’ll help you plan the rest.
        </p>
        <RouterLink
          to="/book-now"
          class="mt-5 inline-flex w-full items-center justify-center rounded-full bg-white px-5 py-3 text-sm font-semibold text-[#18372e] transition hover:bg-[#f1bd76] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
        >
          Check your dates
        </RouterLink>
      </aside>
    </div>

    <div
      class="absolute bottom-5 right-5 z-10 flex gap-2 sm:bottom-7 sm:right-8"
      role="group"
      aria-label="Choose a featured apartment photo"
    >
      <button
        v-for="(slide, index) in slides"
        :key="slide.src"
        type="button"
        class="h-2.5 rounded-full bg-white/55 transition-all focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
        :class="activeSlide === index ? 'w-8 bg-[#f1bd76]' : 'w-2.5 hover:bg-white'"
        :aria-label="`Show apartment photo ${index + 1}`"
        :aria-pressed="activeSlide === index"
        @click="activeSlide = index"
      ></button>
    </div>
  </section>
</template>

<style scoped>
.hero-photo-enter-active,
.hero-photo-leave-active {
  transition: opacity 900ms ease;
}

.hero-photo-enter-from,
.hero-photo-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .hero-photo-enter-active,
  .hero-photo-leave-active {
    transition-duration: 1ms;
  }
}
</style>
