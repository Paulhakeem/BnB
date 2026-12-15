<template>
  <section class="bg-[#f3f0e8] px-5 py-20 sm:px-8 lg:px-10 lg:py-28">
    <div class="mx-auto grid max-w-7xl items-center gap-10 lg:grid-cols-[1fr_0.9fr]">
      <div class="space-y-6">
        <div class="max-w-xl">
          <p class="mb-3 text-xs font-bold uppercase tracking-[0.2em] text-[#9b6b32]">
            Get in touch
          </p>
          <h2 class="text-3xl font-semibold leading-tight tracking-tight text-[#18372e] sm:text-4xl">
            Let’s help plan your stay.
          </h2>
          <p class="mt-4 leading-7 text-[#66736d]">
            Have a question about the apartment or your dates? Send us a note
            and we’ll be happy to help.
          </p>
        </div>
        <div
          data-aos="fade-up"
          class="overflow-hidden rounded-[1.75rem] border border-[#e5e1d7] bg-white p-2 shadow-lg"
        >
          <iframe
            title="Map showing Dimash Apartments"
            width="500"
            height="350"
            frameborder="0"
            scrolling="no"
            marginheight="0"
            marginwidth="0"
            allowfullscreen
            class="h-[260px] w-full rounded-[1.25rem] border-0 sm:h-[350px]"
            src="https://maps.google.com/maps?width=100%25&amp;height=600&amp;hl=en&amp;q=Dimash%20Apartments+(My%20Holiday%20Deals)&amp;t=&amp;z=14&amp;ie=UTF8&amp;iwloc=B&amp;output=embed"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </div>

      <div class="w-full">
        <form
          ref="form"
          @submit.prevent="sendEmail"
          method="POST"
          class="rounded-[1.75rem] border border-[#e5e1d7] bg-white p-6 shadow-[0_20px_60px_rgba(27,52,43,0.08)] sm:p-8"
        >
          <h3 class="text-xl font-semibold tracking-tight text-[#18372e]">
            Send a message
          </h3>
          <p class="mb-6 mt-2 text-sm leading-6 text-[#718078]">
            We’ll get back to you as soon as we can.
          </p>
          <div>
            <div class="mb-4 flex flex-col">
              <label for="name" class="mb-2 text-sm font-semibold text-[#35463e]"
                >Full Name</label
              >
              <input
                id="name"
                name="name"
                v-model="formDetails.name"
                type="text"
                placeholder="John Doe"
                required
                class="rounded-xl border border-[#d9ded8] px-4 py-3 text-[#253a31] placeholder:text-[#9aa39d] focus:border-[#557c67] focus:outline-none focus:ring-4 focus:ring-[#557c67]/15"
                autocomplete="name"
              />
            </div>
            <div class="mb-4 flex flex-col">
              <label for="email" class="mb-2 text-sm font-semibold text-[#35463e]"
                >Email Address</label
              >
              <input
                id="email"
                name="email"
                v-model="formDetails.email"
                type="email"
                placeholder="your@email.com"
                required
                class="rounded-xl border border-[#d9ded8] px-4 py-3 text-[#253a31] placeholder:text-[#9aa39d] focus:border-[#557c67] focus:outline-none focus:ring-4 focus:ring-[#557c67]/15"
                autocomplete="email"
              />
            </div>
            <div class="mb-6 flex flex-col">
              <label for="message" class="mb-2 text-sm font-semibold text-[#35463e]"
                >Message</label
              >
              <textarea
                id="message"
                name="message"
                v-model="formDetails.message"
                rows="4"
                placeholder="Tell us about your holiday dreams..."
                required
                class="resize-none rounded-xl border border-[#d9ded8] px-4 py-3 text-[#253a31] placeholder:text-[#9aa39d] focus:border-[#557c67] focus:outline-none focus:ring-4 focus:ring-[#557c67]/15"
              ></textarea>
            </div>
          </div>
          <div class="w-full">
            <button
              type="submit"
              :disabled="isSending"
              class="flex min-h-12 w-full items-center justify-center gap-3 rounded-full bg-[#1e4338] px-4 py-3 font-semibold text-white transition hover:-translate-y-0.5 hover:bg-[#2b5a4b] disabled:cursor-not-allowed disabled:opacity-60"
            >
              <i class="fa-solid fa-paper-plane"></i>
              {{ isSending ? "Sending..." : "Send Message" }}
            </button>
          </div>
          <p
            v-if="submissionMessage"
            class="mt-4 text-sm font-medium"
            :class="submissionError ? 'text-red-600' : 'text-green-700'"
            role="status"
            aria-live="polite"
          >
            {{ submissionMessage }}
          </p>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";
import emailjs from "@emailjs/browser";

const { VITE_PUBLIC_KEY, VITE_SERVICE_ID, VITE_TEMPLATE_ID } = import.meta.env;
const { VITE_EMPLATE_ID } = import.meta.env;
const templateId = VITE_TEMPLATE_ID || VITE_EMPLATE_ID;

const formDetails = ref({
  name: "",
  email: "",
  message: "",
});
const submissionMessage = ref("");
const submissionError = ref(false);
const isSending = ref(false);

const sendEmail = async () => {
  submissionMessage.value = "";
  submissionError.value = false;

  if (!VITE_SERVICE_ID || !templateId || !VITE_PUBLIC_KEY) {
    submissionError.value = true;
    submissionMessage.value = "Email service is not configured. Please try again later.";
    return;
  }

  isSending.value = true;
  try {
    await emailjs.send(
      VITE_SERVICE_ID,
      templateId,
      {
        from_name: formDetails.value.name,
        from_email: formDetails.value.email,
        message: formDetails.value.message,
        to_email: "paulnyamawi18@gmail.com",
      },
      VITE_PUBLIC_KEY,
    );

    formDetails.value = {
      name: "",
      email: "",
      message: "",
    };
    submissionMessage.value = "Thanks for your message. We'll be in touch soon.";
  } catch (error) {
    console.error("Failed to send email:", error);
    submissionError.value = true;
    submissionMessage.value = "We couldn't send your message. Please try again.";
  } finally {
    isSending.value = false;
  }
};
</script>

<style scoped></style>
