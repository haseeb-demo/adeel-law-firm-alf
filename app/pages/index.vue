<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- Helpers ---
const cleanString = (val: unknown): string => 
  typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const businessName = computed(() => cleanString(b.value?.title) || 'Adeel Law Firm')
const category = computed(() => cleanString(b.value?.category) || 'Legal Services')
const fullAddress = computed(() => b.value?.address || 'Lahore, Pakistan')
const phone = computed(() => cleanString(b.value?.phone))

// --- SEO ---
useSeoMeta({
  title: `${businessName.value} | ${category.value} in Lahore`,
  description: `Professional legal services provided by ${businessName.value} in Lahore. Contact us for expert legal consultation and support.`,
  ogTitle: `${businessName.value} | ${category.value} in Lahore`,
  ogDescription: `Professional legal services provided by ${businessName.value} in Lahore.`,
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- Form State ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${encodeURIComponent('contact@adeellawfirm.com')}` + 
                 `?subject=${encodeURIComponent(`Enquiry from ${form.value.name}`)}` +
                 `&body=${encodeURIComponent(`Name: ${form.value.name}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-ink: #1e3a8a; --brand-soft: #eff6ff;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ businessName }}</a>
        <nav class="hidden md:flex space-x-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Contact</a>
        </nav>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6 text-balance">Trusted Legal Expertise in Lahore</h1>
          <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional legal counsel and representation tailored to your unique requirements.</p>
          <div class="flex gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-lg font-semibold hover:bg-(--brand-dark)">Contact Us</a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-16 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Firm</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <p class="text-gray-700 leading-relaxed">Adeel Law Firm (ALF) is a dedicated legal service provider based in the heart of Lahore. We pride ourselves on offering clear, actionable legal advice to our clients, ensuring that every case is handled with the professionalism and integrity it deserves.</p>
          <p class="text-gray-700 leading-relaxed">Our firm focuses on delivering client-centered solutions. Whether you are seeking advice or formal representation, our team is committed to guiding you through the complexities of legal processes with transparency and care.</p>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 bg-gray-50">
        <div class="max-w-5xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-4">Our team is ready to assist you. Contact us directly or use the form to send an enquiry.</p>
            <div class="space-y-4">
              <p><strong>Phone:</strong> {{ phone || 'Not Available' }}</p>
              <p><strong>Address:</strong> {{ fullAddress }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
            <div class="mb-4 hidden" aria-hidden="true"><input v-model="form.website" tabindex="-1" autocomplete="off"></div>
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full border rounded-md p-2 h-32"></textarea>
              </div>
              <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-2 rounded-md hover:bg-(--brand-dark)">Send Enquiry</button>
            </div>
            <p v-if="status === 'success'" class="mt-4 text-sm text-green-600">Your email app should have opened with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-8 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
