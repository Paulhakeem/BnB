<template>
  <section
    aria-labelledby="stay-heading"
    class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:p-7"
  >
    <div class="mb-6">
      <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#3178c6]">
        Accommodation
      </p>
      <h2 id="stay-heading" class="mt-1 text-2xl font-bold text-slate-900">
        Your stay
      </h2>
      <p class="mt-2 text-sm text-slate-600">
        Choose your dates and let us know who is coming.
      </p>
    </div>

    <div class="grid gap-5 sm:grid-cols-2">
      <div>
        <label for="check-in" class="mb-2 block text-sm font-semibold text-slate-700">
          Check-in
        </label>
        <input
          id="check-in"
          name="checkIn"
          type="date"
          required
          :min="todayString"
          :value="modelValue.checkIn"
          @input="updateField('checkIn', $event.target.value)"
          class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
        />
      </div>

      <div>
        <label for="check-out" class="mb-2 block text-sm font-semibold text-slate-700">
          Check-out
        </label>
        <input
          id="check-out"
          name="checkOut"
          type="date"
          required
          :min="minimumCheckOut"
          :value="modelValue.checkOut"
          @input="updateField('checkOut', $event.target.value)"
          class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
        />
      </div>

      <div>
        <label for="stay-guests" class="mb-2 block text-sm font-semibold text-slate-700">
          Guests
        </label>
        <input
          id="stay-guests"
          name="guests"
          type="number"
          min="1"
          max="10"
          required
          :value="modelValue.guests"
          @input="updateField('guests', Number($event.target.value))"
          class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
        />
      </div>

      <div>
        <label for="arrival-time" class="mb-2 block text-sm font-semibold text-slate-700">
          Arrival time <span class="font-normal text-slate-400">(optional)</span>
        </label>
        <input
          id="arrival-time"
          name="arrivalTime"
          type="time"
          :value="modelValue.arrivalTime"
          @input="updateField('arrivalTime', $event.target.value)"
          class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-slate-800 outline-none transition focus:border-[#3178c6] focus:ring-4 focus:ring-blue-100"
        />
      </div>
    </div>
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

const today = new Date();
today.setMinutes(today.getMinutes() - today.getTimezoneOffset());
const todayString = today.toISOString().slice(0, 10);
const minimumCheckOut = computed(() => {
  const [year, month, day] = (props.modelValue.checkIn || todayString)
    .split("-")
    .map(Number);
  return new Date(Date.UTC(year, month - 1, day + 1)).toISOString().slice(0, 10);
});

function updateField(field, value) {
  emit("update:modelValue", { ...props.modelValue, [field]: value });
}
</script>
