<template>
  <main class="min-h-screen bg-slate-50 text-slate-900">
    <Sidebar />

    <section
      class="relative isolate overflow-hidden bg-gradient-to-br from-slate-950 via-[#173e68] to-[#3178c6] text-white"
    >
      <div
        class="pointer-events-none absolute -right-24 -top-32 h-96 w-96 rounded-full bg-cyan-300/20 blur-3xl"
      ></div>
      <div
        class="pointer-events-none absolute -bottom-40 left-1/3 h-96 w-96 rounded-full bg-blue-400/20 blur-3xl"
      ></div>

      <div
        class="relative mx-auto grid max-w-screen-xl items-center gap-12 px-5 py-14 sm:px-8 md:py-20 lg:grid-cols-2"
      >
        <div data-aos="fade-up">
          <p
            class="mb-5 inline-flex items-center gap-2 rounded-full border border-white/20 bg-white/10 px-4 py-2 text-sm font-semibold text-blue-100 backdrop-blur"
          >
            <i class="fa-solid fa-camera-retro text-amber-300"></i>
            A closer look at your stay
          </p>
          <h1 class="max-w-xl text-4xl font-bold leading-tight sm:text-5xl lg:text-6xl">
            Find your place
            <span class="text-amber-300">to unwind.</span>
          </h1>
          <p class="mt-5 max-w-lg text-base leading-7 text-blue-100 sm:text-lg">
            Explore the rooms, thoughtful details, and cozy corners waiting for
            you at My Holiday Deals.
          </p>
          <a
            href="#photo-gallery"
            class="mt-8 inline-flex items-center gap-3 rounded-full bg-amber-300 px-6 py-3.5 font-bold text-slate-950 shadow-lg shadow-black/20 transition duration-300 hover:-translate-y-1 hover:bg-amber-200 hover:shadow-xl"
          >
            Explore the gallery
            <i class="fa-solid fa-arrow-down" aria-hidden="true"></i>
          </a>
          <div class="mt-10 flex gap-8 border-t border-white/20 pt-6">
            <div>
              <p class="text-2xl font-bold">{{ photoCount }}</p>
              <p class="mt-1 text-sm text-blue-100">photos</p>
            </div>
            <div>
              <p class="text-2xl font-bold">{{ spaces.length }}</p>
              <p class="mt-1 text-sm text-blue-100">spaces to explore</p>
            </div>
          </div>
        </div>

        <div class="relative mx-auto w-full max-w-xl" data-aos="zoom-in">
          <div
            class="absolute -inset-3 rotate-3 rounded-[2rem] bg-white/10"
            aria-hidden="true"
          ></div>
          <figure
            class="relative overflow-hidden rounded-[1.75rem] border border-white/20 bg-white/10 shadow-2xl"
          >
            <img
              :src="heroImage"
              alt="Comfortable living room with a blue sofa"
              class="h-72 w-full object-cover sm:h-96"
            />
            <figcaption
              class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-slate-950/90 via-slate-950/40 to-transparent px-6 pb-6 pt-16"
            >
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-amber-300">
                My Holiday Deals
              </p>
              <p class="mt-2 text-xl font-bold">A comfortable stay starts here.</p>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section id="photo-gallery" class="mx-auto max-w-screen-xl px-5 py-14 sm:px-8 md:py-20">
      <div class="mb-10 flex flex-col justify-between gap-4 sm:flex-row sm:items-end">
        <div>
          <p class="text-sm font-bold uppercase tracking-[0.2em] text-[#3178c6]">
            Take a look around
          </p>
          <h2 class="mt-2 text-3xl font-bold text-slate-900 sm:text-4xl">
            Explore every space
          </h2>
        </div>
        <p class="max-w-md text-sm leading-6 text-slate-600 sm:text-right">
          From slow mornings in the bedroom to evenings in the living room,
          picture yourself right at home.
        </p>
      </div>

      <nav
        aria-label="Photo categories"
        class="mb-12 flex gap-2 overflow-x-auto pb-2"
      >
        <a
          v-for="space in spaces"
          :key="space.id"
          :href="`#${space.id}`"
          class="shrink-0 rounded-full border border-slate-200 bg-white px-4 py-2 text-sm font-semibold text-slate-700 shadow-sm transition hover:border-[#3178c6] hover:text-[#3178c6]"
        >
          {{ space.title }}
        </a>
      </nav>

      <div class="space-y-14 md:space-y-20">
        <section
          v-for="space in spaces"
          :id="space.id"
          :key="space.id"
          class="scroll-mt-24"
          data-aos="fade-up"
        >
          <div class="mb-5 flex items-end justify-between gap-4">
            <div>
              <h3 class="text-2xl font-bold text-slate-900">{{ space.title }}</h3>
              <p class="mt-1 text-sm text-slate-500">{{ space.description }}</p>
            </div>
            <span
              class="shrink-0 rounded-full bg-blue-50 px-3 py-1 text-xs font-bold text-[#3178c6]"
            >
              {{ space.photos.length }}
              {{ space.photos.length === 1 ? "photo" : "photos" }}
            </span>
          </div>

          <div class="grid auto-rows-[10rem] grid-cols-2 gap-3 sm:auto-rows-[13rem] sm:grid-cols-3 md:gap-4 lg:grid-cols-4">
            <figure
              v-for="photo in space.photos"
              :key="photo.src"
              class="group relative isolate overflow-hidden rounded-2xl bg-slate-200 shadow-md ring-1 ring-slate-900/5"
              :class="photo.featured ? 'col-span-2 row-span-2' : ''"
            >
              <img
                :src="photo.src"
                :alt="photo.alt"
                loading="lazy"
                class="h-full w-full object-cover transition duration-700 ease-out group-hover:scale-105"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent opacity-70 transition-opacity duration-300 group-hover:opacity-100"
                aria-hidden="true"
              ></div>
              <figcaption
                class="absolute inset-x-0 bottom-0 translate-y-1 px-4 pb-4 text-sm font-semibold text-white opacity-90 transition duration-300 group-hover:translate-y-0 group-hover:opacity-100 sm:px-5 sm:pb-5"
              >
                {{ photo.caption }}
              </figcaption>
            </figure>
          </div>
        </section>
      </div>
    </section>

    <Footer />
  </main>
</template>

<script setup>
import { computed } from "vue";
import Footer from "../components/Footer.vue";
import Sidebar from "../components/Sidebar.vue";

const heroImage = new URL("../assets/images/sofa.jpg", import.meta.url).href;
const spaces = [
  {
    id: "living-room",
    title: "Living room",
    description: "A welcoming spot to relax and spend time together.",
    photos: [
      {
        src: heroImage,
        alt: "Blue sofa in the apartment living room",
        caption: "Settle in and make yourself at home",
        featured: true,
      },
      {
        src: new URL("../assets/images/seatroom.jpg", import.meta.url).href,
        alt: "Seating area in the living room",
        caption: "Room to unwind",
      },
      {
        src: new URL("../assets/images/dispencer.jpg", import.meta.url).href,
        alt: "Water dispenser in the living room",
        caption: "Everyday comforts",
      },
    ],
  },
  {
    id: "bedroom",
    title: "Bedroom",
    description: "A calm, restful space to recharge.",
    photos: [
      {
        src: new URL("../assets/images/bed.jpg", import.meta.url).href,
        alt: "Double bed in the bedroom",
        caption: "Rest easy",
        featured: true,
      },
      {
        src: new URL("../assets/images/bedroom.jpg", import.meta.url).href,
        alt: "Bedroom with a neatly made bed",
        caption: "A quiet place to reset",
      },
    ],
  },
  {
    id: "kitchenette",
    title: "Kitchenette",
    description: "Handy kitchen essentials for a comfortable stay.",
    photos: [
      {
        src: new URL("../assets/images/kitchen.jpg", import.meta.url).href,
        alt: "Kitchenette in the apartment",
        caption: "A little space to prepare a meal",
        featured: true,
      },
      {
        src: new URL("../assets/images/jikoni.jpg", import.meta.url).href,
        alt: "Kitchen area and cabinets",
        caption: "Kitchen details",
      },
    ],
  },
  {
    id: "full-kitchen",
    title: "Full kitchen",
    description: "A closer look at the kitchen space.",
    photos: [
      {
        src: new URL("../assets/images/kitchenview.jpg", import.meta.url).href,
        alt: "View across the full kitchen",
        caption: "A practical, bright kitchen",
        featured: true,
      },
    ],
  },
  {
    id: "bathroom",
    title: "Bathroom",
    description: "Simple comforts to freshen up and feel at home.",
    photos: [
      {
        src: new URL("../assets/images/bathrom.jpg", import.meta.url).href,
        alt: "Bathroom with shower",
        caption: "Freshen up after a day out",
        featured: true,
      },
    ],
  },
  {
    id: "exterior",
    title: "Exterior",
    description: "A glimpse of the apartment and its surroundings.",
    photos: [
      {
        src: new URL("../assets/images/balcon.jpg", import.meta.url).href,
        alt: "Balcony outside the apartment",
        caption: "Step outside for a little fresh air",
        featured: true,
      },
      {
        src: new URL("../assets/images/outside.jpg", import.meta.url).href,
        alt: "Exterior view of the apartment building",
        caption: "The building exterior",
      },
    ],
  },
  {
    id: "details",
    title: "The details",
    description: "Finishing touches that make the space feel welcoming.",
    photos: [
      {
        src: new URL("../assets/images/lights.jpg", import.meta.url).href,
        alt: "Decorative lighting in the apartment",
        caption: "A warm glow in the evening",
        featured: true,
      },
      {
        src: new URL("../assets/images/tv.jpg", import.meta.url).href,
        alt: "Television in the apartment",
        caption: "Settle in for a quiet night",
      },
    ],
  },
];

const photoCount = computed(() =>
  spaces.reduce((total, space) => total + space.photos.length, 0),
);
</script>
