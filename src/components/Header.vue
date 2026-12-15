<template>
  <header>
    <nav
      id="nav"
      class="border-b border-[#e7e4dc] bg-[#faf8f3]/95 px-6 py-3 backdrop-blur-xl"
    >
      <div
        class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-4"
      >
        <RouterLink
          to="/"
          class="flex items-center gap-3 rounded-full focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#315d4d]"
        >
          <img
            src="../assets/logo/logo1.jpg"
            class="logo h-11 w-11 rounded-xl object-cover shadow-sm"
            alt="My Holiday Deals logo"
          />
          <span class="hidden text-lg font-semibold tracking-tight text-[#18372e] sm:inline"
            >My Holiday Deals</span
          >
        </RouterLink>
        <ul class="flex flex-wrap items-center gap-1 font-medium">
          <li v-for="tab in menuText" :key="tab.link">
            <RouterLink
              :to="tab.link"
              class="block rounded-full px-4 py-2 text-sm transition-colors focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#315d4d]"
              :class="
                tab.link === '/book-now'
                  ? 'bg-[#1e4338] font-semibold text-white hover:bg-[#2b5a4b]'
                  : 'text-[#49564f] hover:bg-[#e9eee8] hover:text-[#203b31]'
              "
              active-class="bg-[#e3ebe3] text-[#213b32]"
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
