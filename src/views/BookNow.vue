<template>
  <main class="min-h-screen bg-slate-50">
    <Sidebar />
    <div class="items-start lg:flex">
      <BookingMenu />

      <div class="mx-auto w-full max-w-screen-xl px-4 py-8 sm:px-6 lg:px-8">
        <div class="mb-8">
          <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#3178c6]">
            Plan your getaway
          </p>
          <h1 class="mt-2 text-3xl font-bold text-slate-900 sm:text-4xl">
            Request a booking
          </h1>
          <p class="mt-3 max-w-2xl text-slate-600">
            Choose your stay, add an optional tour, and send us your request.
            We’ll confirm availability and tour pricing by email.
          </p>
        </div>

        <form
          class="grid items-start gap-6 lg:grid-cols-[minmax(0,1fr)_21rem]"
          @submit.prevent="submitBooking"
        >
          <div class="space-y-6">
            <BnB v-model="stay" />
            <Tabs v-model="tourRequest" />

            <section
              aria-labelledby="contact-heading"
              class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:p-7"
            >
              <div class="mb-6">
                <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#3178c6]">
                  One last thing
                </p>
                <h2 id="contact-heading" class="mt-1 text-2xl font-bold text-slate-900">
                  Your contact details
                </h2>
              </div>
              <div class="grid gap-5 sm:grid-cols-2">
                <div>
                  <label for="guest-name" class="mb-2 block text-sm font-semibold text-slate-700">
                    Full name
                  </label>
                  <input
                    id="guest-name"
                    v-model.trim="guest.name"
                    name="guestName"
                    type="text"
                    autocomplete="name"
                    required
                    class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
                  />
                </div>
                <div>
                  <label for="guest-email" class="mb-2 block text-sm font-semibold text-slate-700">
                    Email address
                  </label>
                  <input
                    id="guest-email"
                    v-model.trim="guest.email"
                    name="guestEmail"
                    type="email"
                    autocomplete="email"
                    required
                    class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
                  />
                </div>
              </div>
            </section>

            <div>
              <button
                type="submit"
                class="inline-flex w-full items-center justify-center gap-3 rounded-xl bg-gradient-to-r from-[#3178c6] to-[#1e5aa0] px-6 py-4 font-bold text-white shadow-lg shadow-blue-900/15 transition hover:-translate-y-0.5 hover:shadow-xl focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#3178c6] sm:w-auto"
              >
                Email booking request
                <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
              </button>
              <p
                v-if="requestStatus"
                role="status"
                aria-live="polite"
                class="mt-3 text-sm font-medium text-emerald-700"
              >
                {{ requestStatus }}
              </p>
            </div>
          </div>

          <aside class="rounded-2xl bg-slate-900 p-6 text-white shadow-xl lg:sticky lg:top-24">
            <p class="text-sm font-semibold uppercase tracking-[0.18em] text-blue-200">
              Your request
            </p>
            <h2 class="mt-2 text-2xl font-bold">Booking summary</h2>

            <div class="mt-6 space-y-4 border-b border-white/15 pb-6 text-sm">
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Check-in</span>
                <span class="text-right font-medium">{{ stay.checkIn || "Choose a date" }}</span>
              </div>
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Check-out</span>
                <span class="text-right font-medium">{{ stay.checkOut || "Choose a date" }}</span>
              </div>
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Nights</span>
                <span class="font-medium">{{ nightCount }}</span>
              </div>
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Guests</span>
                <span class="font-medium">{{ stay.guests }}</span>
              </div>
              <div v-if="stay.arrivalTime" class="flex justify-between gap-4">
                <span class="text-slate-300">Arrival</span>
                <span class="font-medium">{{ stay.arrivalTime }}</span>
              </div>
            </div>

            <div class="space-y-3 border-b border-white/15 py-5 text-sm">
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Accommodation</span>
                <span class="font-medium">{{ accommodationEstimate }}</span>
              </div>
              <div class="flex justify-between gap-4">
                <span class="text-slate-300">Tour</span>
                <span class="text-right font-medium">
                  {{ tourRequest.destination || "Not selected" }}
                </span>
              </div>
              <p v-if="tourRequest.destination" class="text-xs leading-5 text-slate-300">
                Tour price will be confirmed by email.
              </p>
            </div>

            <p class="mt-5 text-xs leading-5 text-slate-300">
              Accommodation estimate uses the listed rate of $25 per night.
              This request is not a confirmed booking; we’ll confirm availability
              and the final total with you.
            </p>
          </aside>
        </form>
      </div>
    </div>
  </main>
</template>

<script setup>
import { computed, reactive, ref } from "vue";
import Sidebar from "../components/Sidebar.vue";
import BookingMenu from "../components/Booking/BookingMenu.vue";
import BnB from "../components/BnB.vue";
import Tabs from "../components/Tours/tabs.vue";

const nightlyRate = 25;
const guest = reactive({
  name: "",
  email: "",
});
const stay = ref({
  checkIn: "",
  checkOut: "",
  guests: 1,
  arrivalTime: "",
});
const tourRequest = ref({
  destination: "",
  date: "",
  pickup: "",
  pickupTime: "",
  dropoff: "",
});
const requestStatus = ref("");

const nightCount = computed(() => {
  const { checkIn, checkOut } = stay.value;
  if (!checkIn || !checkOut) return 0;

  const toUtcDate = (date) => {
    const [year, month, day] = date.split("-").map(Number);
    return Date.UTC(year, month - 1, day);
  };
  return Math.max(0, (toUtcDate(checkOut) - toUtcDate(checkIn)) / 86_400_000);
});

const accommodationEstimate = computed(
  () => `$${(nightCount.value * nightlyRate).toFixed(2)}`,
);

function submitBooking() {
  const lines = [
    "Hello My Holiday Deals, I would like to request a booking.",
    "",
    `Name: ${guest.name}`,
    `Email: ${guest.email}`,
    "",
    `Check-in: ${stay.value.checkIn}`,
    `Check-out: ${stay.value.checkOut}`,
    `Nights: ${nightCount.value}`,
    `Guests: ${stay.value.guests}`,
    `Arrival time: ${stay.value.arrivalTime || "Not specified"}`,
    `Accommodation estimate: ${accommodationEstimate.value} ($${nightlyRate} per night)`,
  ];

  if (tourRequest.value.destination) {
    lines.push(
      "",
      `Tour: ${tourRequest.value.destination}`,
      `Preferred tour date: ${tourRequest.value.date}`,
      `Pickup location: ${tourRequest.value.pickup || "Not specified"}`,
      `Pickup time: ${tourRequest.value.pickupTime || "Not specified"}`,
      `Drop-off location: ${tourRequest.value.dropoff || "Not specified"}`,
      "Tour price: Please confirm by email",
    );
  }

  const subject = encodeURIComponent(`Booking request from ${guest.name}`);
  const body = encodeURIComponent(lines.join("\n"));
  window.location.href = `mailto:myholidaydeals21@gmail.com?subject=${subject}&body=${body}`;
  requestStatus.value =
    "Your email app should open with this request. Send the email to complete your inquiry.";
}
</script>
