<template>
  <section class="mx-auto max-w-7xl px-5 pb-16 sm:px-8 lg:px-10 lg:pb-24">
    <div
      class="relative overflow-hidden rounded-[2rem] bg-[#19392f] px-6 py-8 text-white shadow-[0_24px_70px_rgba(27,52,43,0.16)] sm:px-10 sm:py-10 lg:flex lg:items-center lg:justify-between lg:px-14"
    >
      <div
        class="pointer-events-none absolute -right-20 -top-32 h-80 w-80 rounded-full border border-white/10"
        aria-hidden="true"
      ></div>
      <div
        class="pointer-events-none absolute -right-8 -top-20 h-56 w-56 rounded-full border border-white/10"
        aria-hidden="true"
      ></div>

      <div class="relative max-w-2xl">
        <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#f1bd76]">
          Make yourself at home
        </p>
        <h2 class="text-2xl font-semibold tracking-tight sm:text-3xl">
          A calm, comfortable stay—without the resort price.
        </h2>
        <p class="mt-3 max-w-xl leading-7 text-white/70">
          Unpack, settle in, and enjoy your own space. Your next easy getaway
          starts here.
        </p>
      </div>

      <div
        class="relative mt-8 flex flex-col gap-5 border-t border-white/15 pt-6 sm:flex-row sm:items-center sm:justify-between lg:mt-0 lg:ml-10 lg:min-w-[280px] lg:flex-col lg:items-start lg:border-l lg:border-t-0 lg:pl-10 lg:pt-0"
      >
        <div>
          <p class="text-sm text-white/65">One-bedroom apartment</p>
          <p class="mt-1 flex items-baseline gap-2">
            <span class="text-4xl font-semibold tracking-tight">$25</span>
            <span class="text-sm text-white/65">per night</span>
          </p>
        </div>
        <RouterLink
          to="/book-now"
          class="inline-flex min-h-12 items-center justify-center gap-3 rounded-full bg-[#f1bd76] px-6 font-semibold text-[#18372e] transition hover:-translate-y-0.5 hover:bg-[#ffce8b] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-white"
        >
          Check availability
          <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
        </RouterLink>
      </div>
    </div>
  </section>
</template>
