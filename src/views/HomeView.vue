<script setup>
import { RouterLink } from "vue-router";
import Sidebar from "../components/Sidebar.vue";
import HomePage from "../components/HomePage.vue";
import priceVue from "../components/PriceVue.vue";
import ThePlace from "../components/ThePlace.vue";
import Footer from "../components/Footer.vue";
import Contact from "../components/Contact.vue";
</script>

<template>
  <main class="bg-[#faf8f3] text-[#21322c]">
    <Sidebar />
    <HomePage />

    <section id="stay" class="mx-auto max-w-7xl px-5 py-20 sm:px-8 lg:px-10 lg:py-28">
      <div class="mb-9 flex flex-col gap-5 sm:flex-row sm:items-end sm:justify-between">
        <div class="max-w-2xl">
          <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#9b6b32]">
            Take a look around
          </p>
          <h2 class="text-3xl font-semibold leading-tight tracking-tight text-[#18372e] sm:text-4xl lg:text-5xl">
            Comfort, with room to breathe.
          </h2>
          <p class="mt-4 max-w-xl leading-7 text-[#66736d]">
            A welcoming living space, a restful bedroom, and a balcony to slow
            down and enjoy the view.
          </p>
        </div>
        <RouterLink
          to="/photo-tour"
          class="inline-flex w-fit items-center gap-2 rounded-full border border-[#d8ded8] px-5 py-3 text-sm font-semibold text-[#29483e] transition hover:border-[#29483e] hover:bg-white focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#29483e]"
        >
          View all photos
          <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
        </RouterLink>
      </div>

      <div class="grid grid-cols-2 gap-3 md:grid-cols-4 md:grid-rows-2">
        <RouterLink
          to="/photo-tour"
          class="photo-tile group relative col-span-2 min-h-[300px] overflow-hidden rounded-[1.75rem] md:row-span-2 md:min-h-[520px]"
          aria-label="View all photos, featuring the living room"
        >
          <img
            src="../assets/images/seatroom.jpg"
            alt="Living room with a blue sofa and bright balcony windows"
            class="h-full w-full object-cover"
            loading="lazy"
          />
          <span class="photo-tile__caption">
            <span class="text-lg font-semibold">A place to unwind</span>
            <span class="text-sm text-white/75">Living room</span>
          </span>
        </RouterLink>

        <RouterLink
          to="/photo-tour"
          class="photo-tile group relative min-h-[190px] overflow-hidden rounded-[1.5rem] md:min-h-0"
          aria-label="View all photos, featuring the bedroom"
        >
          <img
            src="../assets/images/bedroom.jpg"
            alt="Bedroom with a comfortable double bed"
            class="h-full w-full object-cover"
            loading="lazy"
          />
          <span class="photo-tile__caption">
            <span class="font-semibold">Rest easy</span>
            <span class="text-sm text-white/75">Bedroom</span>
          </span>
        </RouterLink>

        <RouterLink
          to="/photo-tour"
          class="photo-tile group relative min-h-[190px] overflow-hidden rounded-[1.5rem] md:min-h-0"
          aria-label="View all photos, featuring the private balcony"
        >
          <img
            src="../assets/images/balcon.jpg"
            alt="Private balcony with a neighborhood view"
            class="h-full w-full object-cover"
            loading="lazy"
          />
          <span class="photo-tile__caption">
            <span class="font-semibold">Catch the breeze</span>
            <span class="text-sm text-white/75">Private balcony</span>
          </span>
        </RouterLink>

        <RouterLink
          to="/photo-tour"
          class="photo-tile group relative min-h-[190px] overflow-hidden rounded-[1.5rem] md:min-h-0"
          aria-label="View all photos, featuring the kitchen"
        >
          <img
            src="../assets/images/kitchenview.jpg"
            alt="Kitchen and dining area"
            class="h-full w-full object-cover"
            loading="lazy"
          />
          <span class="photo-tile__caption">
            <span class="font-semibold">Make it your own</span>
            <span class="text-sm text-white/75">Kitchen</span>
          </span>
        </RouterLink>

        <RouterLink
          to="/photo-tour"
          class="photo-tile group relative min-h-[190px] overflow-hidden rounded-[1.5rem] md:min-h-0"
          aria-label="View all apartment photos"
        >
          <img
            src="../assets/images/outside.jpg"
            alt="View from the apartment"
            class="h-full w-full object-cover"
            loading="lazy"
          />
          <span class="photo-tile__caption">
            <span class="font-semibold">See every detail</span>
            <span class="inline-flex items-center gap-2 text-sm text-white/75">
              Photo tour
              <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
            </span>
          </span>
        </RouterLink>
      </div>
    </section>

    <priceVue />
    <ThePlace />

    <section class="border-y border-[#e7e4dc] bg-white/70">
      <div class="mx-auto grid max-w-7xl gap-4 px-5 py-8 sm:grid-cols-2 sm:px-8 lg:grid-cols-2 lg:px-10">
        <a
          href="mailto:myholidaydeals21@gmail.com"
          class="contact-link"
        >
          <span class="contact-link__icon">
            <i class="fa-regular fa-envelope" aria-hidden="true"></i>
          </span>
          <span>
            <span class="block text-xs font-semibold uppercase tracking-[0.15em] text-[#77827c]">Email</span>
            <span class="mt-1 block font-medium text-[#213b32]">myholidaydeals21@gmail.com</span>
          </span>
        </a>
        <a href="tel:+254769716705" class="contact-link">
          <span class="contact-link__icon">
            <i class="fa-solid fa-phone" aria-hidden="true"></i>
          </span>
          <span>
            <span class="block text-xs font-semibold uppercase tracking-[0.15em] text-[#77827c]">Call</span>
            <span class="mt-1 block font-medium text-[#213b32]">+254 769 716705</span>
          </span>
        </a>
      </div>
    </section>

    <Contact />
    <Footer />
  </main>
</template>

<style scoped>
.photo-tile::after {
  position: absolute;
  inset: 30% 0 0;
  background: linear-gradient(transparent, rgb(15 31 26 / 78%));
  content: "";
  transition: opacity 240ms ease;
}

.photo-tile img {
  transition: transform 650ms cubic-bezier(0.2, 0.7, 0.2, 1);
}

.photo-tile:hover img,
.photo-tile:focus-visible img {
  transform: scale(1.045);
}

.photo-tile__caption {
  position: absolute;
  z-index: 1;
  right: 1.25rem;
  bottom: 1.25rem;
  left: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  color: white;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 1rem;
  border-radius: 1rem;
  padding: 1rem;
  transition: background-color 180ms ease;
}

.contact-link:hover {
  background: #f5f3ed;
}

.contact-link__icon {
  display: grid;
  height: 2.75rem;
  width: 2.75rem;
  flex: none;
  place-items: center;
  border-radius: 9999px;
  background: #e7eee8;
  color: #315d4d;
}

@media (prefers-reduced-motion: reduce) {
  .photo-tile img {
    transition-duration: 1ms;
  }
}
</style>
