<template>
  <section id="amenities" class="bg-white py-20 lg:py-28">
    <div class="mx-auto grid max-w-7xl gap-12 px-5 sm:px-8 lg:grid-cols-[0.8fr_1.2fr] lg:gap-16 lg:px-10">
      <div class="max-w-md">
        <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#9b6b32]">
          The thoughtful extras
        </p>
        <h2 class="text-3xl font-semibold leading-tight tracking-tight text-[#18372e] sm:text-4xl">
          The little things make a stay.
        </h2>
        <p class="mt-4 leading-7 text-[#66736d]">
          Settle in with the comforts that make it easy to feel at home, whether
          you're here for a weekend or a little longer.
        </p>
        <button
          type="button"
          @click="toggleModal"
          :aria-expanded="modalActive"
          aria-haspopup="dialog"
          class="mt-7 inline-flex min-h-12 items-center gap-3 rounded-full bg-[#1e4338] px-6 font-semibold text-white transition hover:-translate-y-0.5 hover:bg-[#2b5a4b] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#315d4d]"
        >
          View all amenities
          <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
        </button>
      </div>

      <div class="grid gap-3 sm:grid-cols-2">
        <article
          v-for="feature in highlights"
          :key="feature.label"
          class="flex min-h-[92px] items-center gap-4 rounded-2xl border border-[#e9ebe5] bg-[#fbfaf6] px-5 py-4 transition hover:-translate-y-0.5 hover:border-[#d8e2d9] hover:bg-[#f4f7f1]"
        >
          <span class="grid h-11 w-11 flex-none place-items-center rounded-xl bg-[#e8efe7] text-[#315d4d]">
            <i :class="feature.icon" class="text-lg" aria-hidden="true"></i>
          </span>
          <span class="font-medium text-[#35463e]">{{ feature.label }}</span>
        </article>
      </div>
    </div>

    <AmenitiesModal :modalActive="modalActive" @close-modal="toggleModal">
      <ScrollArea class="h-[600px] rounded-md border p-4">
        <div class="">
          <div class="text-start">
            <p class="text-black text-xl font-semibold">
              What this place offers
            </p>
          </div>

          <h6 class="text-lg font-semibold text-black py-6">Bathroom</h6>

          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 scroll-my-6 text-dark-gray"
          >
            <i class="fa-brands fa-product-hunt text-xl"></i>
            <p>Cleaning products</p>
          </div>

          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 scroll-my-6 text-dark-gray"
          >
            <i class="fa-solid fa-pump-soap text-xl"></i>
            <p>Shampoo</p>
          </div>

          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 scroll-my-6 text-dark-gray"
          >
            <i class="fa-solid fa-soap text-xl"></i>
            <p>Body soap</p>
          </div>

          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-water text-xl"></i>
            <p>Hot water</p>
          </div>

          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-jug-detergent text-xl"></i>
            <p>Shower gel</p>
          </div>

          <h6 class="text-lg font-semibold text-black py-6">
            Bedroom and laundry
          </h6>
          <div
            class="flex gap-3 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-toilet-paper-slash text-xl"></i>
            <div>
              <p>Essentials</p>
              <span class="text-gray text-sm"
                >Towels, bed sheets, soap, and toilet paper</span
              >
            </div>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-shirt text-xl"></i>
            <p>Hangers</p>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-bed text-xl"></i>
            <p>Bed linens</p>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-mattress-pillow text-xl"></i>
            <p>Extra pillows and blankets</p>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-jug-detergent text-xl"></i>
            <p>Iron</p>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-shirt text-xl"></i>
            <p>Drying rack for clothing</p>
          </div>
          <div
            class="flex gap-4 items-center border-b-2 border-b-black border-opacity-20 py-6 text-dark-gray"
          >
            <i class="fa-solid fa-jug-detergent text-xl"></i>
            <p>Clothing storage: wardrobe</p>
          </div>
        </div>
      </ScrollArea>
    </AmenitiesModal>
  </section>
</template>

<script setup>
import { ref } from "vue";
import AmenitiesModal from "../components/AmenitiesModal.vue";
import { ScrollArea } from "@/components/ui/scroll-area";

const modalActive = ref(false);
const highlights = [
  { label: "City skyline view", icon: "fa-solid fa-binoculars" },
  { label: "Shared beach access", icon: "fa-solid fa-umbrella-beach" },
  { label: "Dedicated workspace", icon: "fa-solid fa-briefcase" },
  { label: "Free parking", icon: "fa-solid fa-car" },
  { label: "Garden view", icon: "fa-solid fa-leaf" },
  { label: "In-apartment kitchen", icon: "fa-solid fa-kitchen-set" },
  { label: "High-speed Wi-Fi", icon: "fa-solid fa-wifi" },
  { label: "Pets allowed", icon: "fa-solid fa-paw" },
];

const toggleModal = () => {
  modalActive.value = !modalActive.value;
};
</script>

<style lang="scss" scoped></style>
