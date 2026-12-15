<template>
  <section
    aria-labelledby="tour-heading"
    class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:p-7"
  >
    <div class="mb-6">
      <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#3178c6]">
        Make it memorable
      </p>
      <h2 id="tour-heading" class="mt-1 text-2xl font-bold text-slate-900">
        Add a tour
        <span class="text-sm font-normal text-slate-500">(optional)</span>
      </h2>
      <p class="mt-2 text-sm text-slate-600">
        Select a destination to include it in your booking request.
      </p>
    </div>

    <label for="tour-destination" class="mb-2 block text-sm font-semibold text-slate-700">
      Destination
    </label>
    <select
      id="tour-destination"
      name="tourDestination"
      :value="modelValue.destination"
      @change="updateField('destination', $event.target.value)"
      class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
    >
      <option value="">No tour this time</option>
      <option v-for="tour in tours" :key="tour.name" :value="tour.name">
        {{ tour.name }}
      </option>
    </select>

    <template v-if="selectedTour">
      <p class="mt-3 rounded-xl bg-blue-50 p-4 text-sm leading-6 text-slate-700">
        {{ selectedTour.description }}
        <span class="mt-1 block font-medium text-[#245f9f]">
          Tour prices are confirmed after we receive your request.
        </span>
      </p>

      <div class="mt-5 grid gap-5 sm:grid-cols-2">
        <div>
          <label for="tour-date" class="mb-2 block text-sm font-semibold text-slate-700">
            Preferred tour date
          </label>
          <input
            id="tour-date"
            name="tourDate"
            type="date"
            :required="Boolean(modelValue.destination)"
            :min="todayString"
            :value="modelValue.date"
            @input="updateField('date', $event.target.value)"
            class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
          />
        </div>
        <div>
          <label for="tour-pickup-time" class="mb-2 block text-sm font-semibold text-slate-700">
            Pickup time <span class="font-normal text-slate-400">(optional)</span>
          </label>
          <input
            id="tour-pickup-time"
            name="tourPickupTime"
            type="time"
            :value="modelValue.pickupTime"
            @input="updateField('pickupTime', $event.target.value)"
            class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
          />
        </div>
        <div>
          <label for="tour-pickup" class="mb-2 block text-sm font-semibold text-slate-700">
            Pickup location <span class="font-normal text-slate-400">(optional)</span>
          </label>
          <input
            id="tour-pickup"
            name="tourPickup"
            type="text"
            autocomplete="street-address"
            placeholder="Where should we pick you up?"
            :value="modelValue.pickup"
            @input="updateField('pickup', $event.target.value)"
            class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
          />
        </div>
        <div>
          <label for="tour-dropoff" class="mb-2 block text-sm font-semibold text-slate-700">
            Drop-off location <span class="font-normal text-slate-400">(optional)</span>
          </label>
          <input
            id="tour-dropoff"
            name="tourDropoff"
            type="text"
            :value="modelValue.dropoff"
            @input="updateField('dropoff', $event.target.value)"
            class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
          />
        </div>
      </div>
    </template>
  </section>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  modelValue: {
    type: Object,
    required: true,
  },
});
const emit = defineEmits(["update:modelValue"]);

const tours = [
  {
    name: "Tsavo East",
    description:
      "Explore open savannah, striking landscapes, and the wildlife of Tsavo East National Park.",
  },
  {
    name: "Wasini Island",
    description:
      "Discover the coastal scenery and marine life around Wasini Island.",
  },
  {
    name: "Diani Beach",
    description:
      "Enjoy a day around Diani Beach, with its white sand, ocean views, and local culture.",
  },
  {
    name: "Masai Mara",
    description:
      "Experience the wide-open landscapes and wildlife of the Masai Mara.",
  },
  {
    name: "Serengeti",
    description:
      "Explore open plains and remarkable wildlife across Tanzania's Serengeti.",
  },
  {
    name: "Dolphin View",
    description:
      "Ask about a coastal dolphin experience around Kenya's southern coast.",
  },
];

const selectedTour = computed(() =>
  tours.find((tour) => tour.name === props.modelValue.destination),
);

const today = new Date();
today.setMinutes(today.getMinutes() - today.getTimezoneOffset());
const todayString = today.toISOString().slice(0, 10);

function updateField(field, value) {
  emit("update:modelValue", { ...props.modelValue, [field]: value });
}
</script>
