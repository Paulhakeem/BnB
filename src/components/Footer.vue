<script setup>
import { RouterLink } from "vue-router";

const currentYear = new Date().getFullYear();

const quickLinks = [
  { label: "Home", to: "/" },
  { label: "Photo tour", to: "/photo-tour" },
  { label: "Tours", to: "/tour" },
  { label: "Book a stay", to: "/book-now" },
];
</script>

<template>
  <footer class="bg-[#152c25] text-white">
    <div class="mx-auto grid max-w-7xl gap-10 px-5 py-14 sm:px-8 md:grid-cols-[1.4fr_0.8fr_1fr] lg:px-10 lg:py-16">
      <div>
        <RouterLink to="/" class="inline-flex items-center gap-3">
          <img
            src="../assets/logo/logo1.jpg"
            alt=""
            class="h-11 w-11 rounded-xl object-cover"
          />
          <span class="text-lg font-semibold tracking-tight">My Holiday Deals</span>
        </RouterLink>
        <p class="mt-4 max-w-sm text-sm leading-6 text-white/65">
          A comfortable place to settle in, slow down, and make the most of
          your time away.
        </p>
      </div>

      <div>
        <h2 class="text-sm font-semibold uppercase tracking-[0.16em] text-[#f1bd76]">
          Explore
        </h2>
        <ul class="mt-4 space-y-3">
          <li v-for="link in quickLinks" :key="link.to">
            <RouterLink
              :to="link.to"
              class="text-sm text-white/70 transition hover:text-white focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#f1bd76]"
            >
              {{ link.label }}
            </RouterLink>
          </li>
        </ul>
      </div>

      <div>
        <h2 class="text-sm font-semibold uppercase tracking-[0.16em] text-[#f1bd76]">
          Talk to us
        </h2>
        <div class="mt-4 space-y-3 text-sm text-white/70">
          <a
            href="mailto:myholidaydeals21@gmail.com"
            class="flex items-center gap-3 transition hover:text-white"
          >
            <i class="fa-regular fa-envelope text-[#f1bd76]" aria-hidden="true"></i>
            myholidaydeals21@gmail.com
          </a>
          <a
            href="tel:+254769716705"
            class="flex items-center gap-3 transition hover:text-white"
          >
            <i class="fa-solid fa-phone text-[#f1bd76]" aria-hidden="true"></i>
            +254 769 716705
          </a>
        </div>
      </div>
    </div>

    <div class="border-t border-white/10">
      <div
        class="mx-auto flex max-w-7xl flex-col gap-2 px-5 py-5 text-xs text-white/50 sm:flex-row sm:items-center sm:justify-between sm:px-8 lg:px-10"
      >
        <p>© {{ currentYear }} My Holiday Deals. All rights reserved.</p>
        <p>Made for slower mornings and better getaways.</p>
      </div>
    </div>
  </footer>
</template>
