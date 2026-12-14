<template>
  <header>
    <nav
      id="nav"
      class="sticky top-0 z-50 bg-gradient-to-r from-[#3178c6] to-[#1e5aa0] px-6 py-3 shadow-lg backdrop-blur-md"
    >
      <div
        class="mx-auto flex max-w-screen-xl flex-wrap items-center justify-between gap-4"
      >
        <RouterLink
          to="/"
          class="flex items-center transition-transform duration-300 hover:scale-105"
        >
          <img
            src="../assets/logo/logo1.jpg"
            class="logo w-12 rounded-full shadow-md transition-shadow hover:shadow-lg"
            alt="My Holiday Deals logo"
          />
          <span class="ml-3 hidden text-xl font-bold text-white sm:inline"
            >My Holiday Deals</span
          >
        </RouterLink>
        <ul class="flex flex-wrap items-center gap-1 font-medium">
          <li v-for="tab in menuText" :key="tab.link">
            <RouterLink
              :to="tab.link"
              class="block rounded-lg px-3 py-2 text-sm text-white transition-colors hover:bg-white/10 hover:text-yellow-300"
              active-class="bg-white/15 text-yellow-200"
            >
              {{ tab.text }}
            </RouterLink>
          </li>
        </ul>
      </div>
    </nav>
  </header>
</template>

<script setup>
const menuText = [
  { text: "Home", link: "/" },
  { text: "Photo Tour", link: "/photo-tour" },
  { text: "Tours", link: "/tour" },
  { text: "Book Now", link: "/book-now" },
];
</script>
