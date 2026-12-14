<template>
  <section class="sticky top-0 z-50" @keydown.esc.window="closeMenu">
    <div
      class="relative flex items-center justify-between bg-gradient-to-r from-[#3178c6] to-[#1e5aa0] px-4 py-3 shadow-lg lg:hidden"
    >
      <RouterLink to="/" class="flex items-center gap-3">
        <img
          src="../assets/logo/logo1.jpg"
          alt="My Holiday Deals logo"
          class="h-10 w-10 rounded-full shadow"
        />
        <span class="font-bold text-white">My Holiday Deals</span>
      </RouterLink>
      <button
        type="button"
        @click="menu = !menu"
        class="relative z-[1000] rounded-xl p-3 text-white transition-colors hover:bg-white/15 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
        aria-controls="mobile-menu"
        :aria-expanded="menu"
        :aria-label="menu ? 'Close navigation menu' : 'Open navigation menu'"
      >
        <i :class="menu ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'" aria-hidden="true"></i>
      </button>

      <Transition name="menu-backdrop">
        <button
          v-if="menu"
          type="button"
          aria-label="Close navigation menu"
          class="fixed inset-0 z-[998] cursor-default bg-slate-950/40 backdrop-blur-sm"
          @click="closeMenu"
        ></button>
      </Transition>

      <Transition name="mobile-menu">
        <nav
          v-if="menu"
          id="mobile-menu"
          aria-label="Main navigation"
          class="absolute right-4 top-full z-[999] mt-2 w-72 overflow-hidden rounded-2xl border border-white/20 bg-gradient-to-br from-slate-900 via-[#1e5aa0] to-[#3178c6] p-3 text-start shadow-2xl"
        >
          <p class="px-3 pb-2 pt-1 text-xs font-semibold uppercase tracking-[0.2em] text-blue-100/70">
            Explore
          </p>
          <ul class="space-y-1">
            <li v-for="tab in menuText" :key="tab.link">
              <RouterLink
                :to="tab.link"
                class="flex items-center gap-3 rounded-xl px-4 py-3 font-semibold text-white transition-colors hover:bg-white/15 hover:text-yellow-200"
                active-class="bg-white/15 text-yellow-200"
                @click="closeMenu"
              >
                <i :class="tab.icon" class="w-5 text-center text-yellow-300" aria-hidden="true"></i>
                {{ tab.text }}
              </RouterLink>
            </li>
          </ul>
        </nav>
      </Transition>
    </div>
    <div class="hidden lg:block">
      <Header />
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";
import Header from "./Header.vue";

const menu = ref(false);
const closeMenu = () => {
  menu.value = false;
};

const menuText = [
  { text: "Home", link: "/", icon: "fa-solid fa-house" },
  { text: "Photo Tour", link: "/photo-tour", icon: "fa-solid fa-images" },
  { text: "Tours", link: "/tour", icon: "fa-solid fa-compass" },
  { text: "Book Now", link: "/book-now", icon: "fa-solid fa-calendar-check" },
];
</script>

<style scoped>
.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transform-origin: top right;
  transition:
    opacity 180ms ease,
    transform 180ms ease;
}

.mobile-menu-enter-from,
.mobile-menu-leave-to {
  opacity: 0;
  transform: translateY(-0.5rem) scale(0.97);
}

.menu-backdrop-enter-active,
.menu-backdrop-leave-active {
  transition: opacity 180ms ease;
}

.menu-backdrop-enter-from,
.menu-backdrop-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .mobile-menu-enter-active,
  .mobile-menu-leave-active,
  .menu-backdrop-enter-active,
  .menu-backdrop-leave-active {
    transition-duration: 1ms;
  }
}
</style>
