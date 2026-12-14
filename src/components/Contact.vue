<template>
  <section
    class="bg-gradient-to-r from-[#667eea] via-[#764ba2] to-[#f093fb] bg-cover bg-center mb-10 h-auto py-12 relative overflow-hidden"
  >
    <!-- Animated background overlay -->
    <div class="absolute inset-0 bg-black opacity-20"></div>

    <div class="flex flex-wrap gap-8 justify-evenly items-center relative z-10">
      <div data-aos="fade-up" class="hidden lg:block">
        <div
          class="rounded-lg overflow-hidden shadow-2xl hover:shadow-3xl transition-shadow duration-300 border-4 border-white hover:scale-105 transform transition-transform"
        >
          <iframe
            width="500"
            height="400"
            frameborder="0"
            scrolling="no"
            marginheight="0"
            marginwidth="0"
            allowfullscreen
            src="https://maps.google.com/maps?width=100%25&amp;height=600&amp;hl=en&amp;q=Dimash%20Apartments+(My%20Holiday%20Deals)&amp;t=&amp;z=14&amp;ie=UTF8&amp;iwloc=B&amp;output=embed"
            ><a href="https://www.gps.ie/">gps tracker sport</a></iframe
          >
        </div>
      </div>

      <div class="w-full md:w-96 px-4 md:px-0">
        <form
          ref="form"
          @submit.prevent="sendEmail"
          method="POST"
          class="w-[100%] bg-white shadow-2xl rounded-2xl p-8 border-0 backdrop-blur-md bg-opacity-95 hover:shadow-3xl transition-shadow duration-300"
        >
          <h2
            data-aos="zoom-in"
            class="text-3xl pb-2 font-bold bg-gradient-to-r from-[#667eea] to-[#764ba2] bg-clip-text text-transparent mb-6"
          >
            <i class="fa-solid fa-envelope-circle-check"></i> Get in Touch
          </h2>
          <p class="text-gray-600 text-sm mb-6">
            Have questions? We'd love to hear from you!
          </p>
          <div>
            <div data-aos="fade-up" class="flex flex-col mb-4">
              <label for="name" class="text-gray-700 font-semibold mb-2"
                >Full Name</label
              >
              <input
                id="name"
                name="name"
                v-model="formDetails.name"
                type="text"
                placeholder="John Doe"
                required
                class="px-4 py-3 text-gray-700 border-2 border-gray-300 rounded-lg focus:border-[#667eea] focus:outline-none focus:ring-2 focus:ring-purple-200 transition-all duration-300 placeholder-gray-400"
                autocomplete="off"
              />
            </div>
            <div data-aos="fade-up" class="flex flex-col mb-4">
              <label for="email" class="text-gray-700 font-semibold mb-2"
                >Email Address</label
              >
              <input
                id="email"
                name="email"
                v-model="formDetails.email"
                type="email"
                placeholder="your@email.com"
                required
                class="px-4 py-3 text-gray-700 border-2 border-gray-300 rounded-lg focus:border-[#667eea] focus:outline-none focus:ring-2 focus:ring-purple-200 transition-all duration-300 placeholder-gray-400"
                autocomplete="off"
              />
            </div>
            <div data-aos="fade-up" class="flex flex-col mb-6">
              <label for="message" class="text-gray-700 font-semibold mb-2"
                >Message</label
              >
              <textarea
                id="message"
                name="message"
                v-model="formDetails.message"
                rows="4"
                placeholder="Tell us about your holiday dreams..."
                required
                class="px-4 py-3 text-gray-700 border-2 border-gray-300 rounded-lg focus:border-[#667eea] focus:outline-none focus:ring-2 focus:ring-purple-200 transition-all duration-300 placeholder-gray-400 resize-none"
              ></textarea>
            </div>
          </div>
          <div data-aos="zoom-in" class="w-full">
            <button
              type="submit"
              :disabled="isSending"
              class="w-full bg-gradient-to-r from-[#ff6b6b] via-[#ee5a6f] to-[#c44569] text-white px-4 py-3 rounded-lg font-bold text-lg cursor-pointer hover:shadow-lg hover:-translate-y-1 transform transition-all duration-300 flex items-center justify-center gap-2"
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

<style scoped>
@media only screen and (max-width: 768px) {
  iframe {
    width: 100%;
    padding-top: 2em;
  }
}
@media only screen and (min-width: 600px) {
  iframe {
    padding-top: 1.5em;
  }
}
</style>
