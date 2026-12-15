<script setup>
import { RouterLink } from "vue-router";
import Sidebar from "../components/Sidebar.vue";
import Footer from "../components/Footer.vue";

const destinations = [
  {
    name: "Tsavo East",
    location: "Taita-Taveta County, Kenya",
    kind: "Safari",
    image: new URL("../assets/holiday/elephant.jpg", import.meta.url).href,
    alt: "Elephants walking through the open savannah",
    description:
      "Open landscapes, striking red earth, and the unforgettable wildlife of Tsavo.",
  },
  {
    name: "Masai Mara",
    location: "Narok County, Kenya",
    kind: "Safari",
    image: new URL("../assets/holiday/mara22.jpg", import.meta.url).href,
    alt: "Cheetahs on a safari vehicle in the Masai Mara",
    description:
      "Vast grasslands and an iconic safari experience in Kenya's famous reserve.",
  },
  {
    name: "Serengeti",
    location: "Serengeti, Tanzania",
    kind: "Safari",
    image: new URL("../assets/holiday/seregeti.jpg", import.meta.url).href,
    alt: "Lions resting together in the Serengeti",
    description:
      "Endless horizons and remarkable wildlife across Tanzania's great plains.",
  },
  {
    name: "Diani Beach",
    location: "Kwale County, Kenya",
    kind: "Coast",
    image: new URL("../assets/holiday/diani.jpg", import.meta.url).href,
    alt: "Palm-lined beach and turquoise water at Diani",
    description:
      "Take in soft white sand, warm ocean water, and an easy-going coastal escape.",
  },
  {
    name: "Wasini Island",
    location: "Kwale County, Kenya",
    kind: "Coast",
    image: new URL("../assets/holiday/wasini1.jpg", import.meta.url).href,
    alt: "Aerial view of Wasini Island surrounded by turquoise water",
    description:
      "Discover island scenery, clear water, and the quieter side of the coast.",
  },
  {
    name: "Dolphin View",
    location: "Kwale County, Kenya",
    kind: "Coast",
    image: new URL("../assets/holiday/dolphin.jpg", import.meta.url).href,
    alt: "Dolphins leaping above the Indian Ocean",
    description:
      "Add a little ocean magic to your trip with a coastal dolphin experience.",
  },
];
</script>

<template>
  <main class="bg-[#faf8f3] text-[#21322c]">
    <Sidebar />

    <section
      aria-labelledby="tour-hero-title"
      class="relative isolate flex min-h-[min(680px,calc(100svh-4rem))] items-end overflow-hidden bg-[#12231f] text-white"
    >
      <img
        src="../assets/holiday/buffalo.jpg"
        alt="Buffalo standing in the African savannah"
        class="absolute inset-0 h-full w-full object-cover object-center"
        fetchpriority="high"
      />
      <div
        class="absolute inset-0 bg-gradient-to-r from-[#10231f]/90 via-[#10231f]/55 to-[#10231f]/10"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-t from-[#10231f]/70 via-transparent to-[#10231f]/10"
      ></div>

      <div class="relative mx-auto w-full max-w-7xl px-5 pb-20 pt-24 sm:px-8 lg:px-10 lg:pb-24">
        <p class="mb-5 inline-flex items-center gap-2 rounded-full border border-white/25 bg-white/10 px-4 py-2 text-xs font-semibold uppercase tracking-[0.18em] text-white/90 backdrop-blur-md">
          <span class="h-2 w-2 rounded-full bg-[#f1bd76]"></span>
          Safari days &amp; coastal escapes
        </p>
        <h1
          id="tour-hero-title"
          class="max-w-3xl text-5xl font-semibold leading-[0.98] tracking-[-0.045em] sm:text-6xl lg:text-7xl"
        >
          Follow the feeling
          <span class="mt-2 block font-light italic text-[#f1bd76]">
            of somewhere new.
          </span>
        </h1>
        <p class="mt-6 max-w-2xl text-base leading-7 text-white/80 sm:text-lg">
          From wide-open savannah to the turquoise Indian Ocean, find a trip
          that gives you a little more to remember.
        </p>
        <div class="mt-9 flex flex-wrap gap-3">
          <a
            href="#destinations"
            class="inline-flex min-h-14 items-center justify-center gap-3 rounded-full bg-[#e6a957] px-7 font-semibold text-[#172722] shadow-lg transition hover:-translate-y-0.5 hover:bg-[#f0bd76] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white"
          >
            Explore destinations
            <i class="fa-solid fa-arrow-down text-sm" aria-hidden="true"></i>
          </a>
          <RouterLink
            to="/book-now"
            class="inline-flex min-h-14 items-center justify-center gap-3 rounded-full border border-white/45 bg-white/10 px-7 font-semibold text-white backdrop-blur-md transition hover:bg-white/20 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white"
          >
            Ask about a trip
            <i class="fa-solid fa-arrow-right text-sm" aria-hidden="true"></i>
          </RouterLink>
        </div>
      </div>

    </section>

    <section
      id="destinations"
      aria-labelledby="destinations-heading"
      class="mx-auto max-w-7xl px-5 py-20 sm:px-8 lg:px-10 lg:py-28"
    >
      <div class="mb-10 flex flex-col gap-5 sm:flex-row sm:items-end sm:justify-between">
        <div class="max-w-2xl">
          <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#9b6b32]">
            Choose your kind of escape
          </p>
          <h2
            id="destinations-heading"
            class="text-3xl font-semibold leading-tight tracking-tight text-[#18372e] sm:text-4xl lg:text-5xl"
          >
            Big skies or blue water?
          </h2>
          <p class="mt-4 max-w-xl leading-7 text-[#66736d]">
            Explore our safari and coastal destinations, then send us an
            enquiry. We’ll help you plan the details.
          </p>
        </div>
        <p class="inline-flex w-fit items-center gap-2 rounded-full border border-[#d8ded8] px-4 py-2.5 text-sm font-medium text-[#52655b]">
          <i class="fa-solid fa-location-dot text-[#a8722d]" aria-hidden="true"></i>
          6 places to explore
        </p>
      </div>

      <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="destination in destinations"
          :key="destination.name"
          class="group overflow-hidden rounded-[1.65rem] border border-[#e8e5dd] bg-white shadow-[0_12px_35px_rgba(27,52,43,0.06)] transition duration-300 hover:-translate-y-1 hover:shadow-[0_24px_50px_rgba(27,52,43,0.13)]"
        >
          <div class="relative aspect-[4/3] overflow-hidden bg-[#e8e5dd]">
            <img
              :src="destination.image"
              :alt="destination.alt"
              class="h-full w-full object-cover transition duration-700 ease-out group-hover:scale-105"
              loading="lazy"
            />
            <span class="absolute left-4 top-4 rounded-full border border-white/30 bg-[#172722]/65 px-3 py-1.5 text-xs font-semibold uppercase tracking-[0.14em] text-white backdrop-blur-md">
              <i
                :class="
                  destination.kind === 'Safari'
                    ? 'fa-solid fa-binoculars'
                    : 'fa-solid fa-water'
                "
                class="mr-1.5"
                aria-hidden="true"
              ></i>
              {{ destination.kind }}
            </span>
          </div>

          <div class="p-5 sm:p-6">
            <p class="flex items-center gap-2 text-xs font-medium uppercase tracking-[0.12em] text-[#78837c]">
              <i class="fa-solid fa-location-dot text-[#b77d39]" aria-hidden="true"></i>
              {{ destination.location }}
            </p>
            <h3 class="mt-3 text-2xl font-semibold tracking-tight text-[#203b31]">
              {{ destination.name }}
            </h3>
            <p class="mt-2 min-h-12 text-sm leading-6 text-[#68756e]">
              {{ destination.description }}
            </p>
            <RouterLink
              to="/book-now"
              class="mt-5 inline-flex min-h-11 w-full items-center justify-center gap-2 rounded-full border border-[#d7e1d8] bg-[#f7f8f3] px-5 text-sm font-semibold text-[#29483e] transition hover:border-[#1e4338] hover:bg-[#1e4338] hover:text-white focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#315d4d]"
            >
              Enquire about this destination
              <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
            </RouterLink>
          </div>
        </article>
      </div>
    </section>

    <section class="px-5 pb-20 sm:px-8 lg:px-10 lg:pb-28">
      <div class="relative mx-auto max-w-7xl overflow-hidden rounded-[2rem] bg-[#19392f] px-6 py-9 text-white sm:px-10 sm:py-12 lg:flex lg:items-center lg:justify-between lg:px-14">
        <div class="pointer-events-none absolute -right-20 -top-32 h-80 w-80 rounded-full border border-white/10" aria-hidden="true"></div>
        <div class="relative max-w-2xl">
          <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#f1bd76]">
            Your next story starts here
          </p>
          <h2 class="text-2xl font-semibold tracking-tight sm:text-3xl">
            Not sure where to begin?
          </h2>
          <p class="mt-3 leading-7 text-white/70">
            Tell us what kind of getaway you have in mind and we’ll help you
            find a destination that fits.
          </p>
        </div>
        <RouterLink
          to="/book-now"
          class="relative mt-7 inline-flex min-h-12 items-center justify-center gap-3 rounded-full bg-[#f1bd76] px-6 font-semibold text-[#18372e] transition hover:-translate-y-0.5 hover:bg-[#ffce8b] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white lg:ml-10 lg:mt-0 lg:flex-none"
        >
          Let’s plan a trip
          <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
        </RouterLink>
      </div>
    </section>

    <Footer />
  </main>
</template>
