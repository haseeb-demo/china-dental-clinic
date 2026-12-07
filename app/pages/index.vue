<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care services in Karachi. Providing high-quality treatments and compassionate dental care for your smile.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental care services in Karachi. Providing high-quality treatments and compassionate dental care for your smile.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  twitterDescription: 'Professional dental care services in Karachi. Providing high-quality treatments and compassionate dental care for your smile.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      addressLocality: b.value?.complete_address?.city,
      streetAddress: b.value?.complete_address?.street,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: b.value?.phone,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

const isMobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

function submitContact() {
  if (contactForm.value.website) return
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const reviews = computed(() => (b.value?.user_reviews || []).filter(r => r.Rating >= 3).slice(0, 6))
const starVisual = (rating: number) => Array.from({ length: 5 }).map((_, i) => i < rating ? '★' : '☆').join('')
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <nav class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <a href="#hero" class="text-2xl font-bold text-(--brand-ink)">{{ b?.title || 'Dental Clinic' }}</a>
          <div class="hidden md:flex space-x-8">
            <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
            <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
            <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          </div>
          <UButton to="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
          <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2"><UIcon name="i-lucide-menu" /></button>
        </div>
      </div>
    </nav>

    <div v-if="isMobileMenuOpen" class="md:hidden bg-white p-4 space-y-4 border-b">
      <a href="#about" class="block" @click="isMobileMenuOpen = false">About</a>
      <a href="#reviews" class="block" @click="isMobileMenuOpen = false">Reviews</a>
      <a href="#contact" class="block" @click="isMobileMenuOpen = false">Contact</a>
    </div>

    <main>
      <section id="hero" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing high-quality dental care in Karachi. Dedicated to your oral health and beautiful smile.</p>
          <div class="flex justify-center gap-4">
            <UButton to="#contact" size="xl" class="bg-(--brand)">Book Now</UButton>
            <UButton to="#location" size="xl" variant="outline">Get Directions</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
        <p class="text-lg text-gray-700 leading-relaxed">Located in Saddar Town, Karachi, {{ b?.title }} provides comprehensive dental care. We focus on patient comfort and quality treatments, ensuring every visit is professional and efficient.</p>
      </section>

      <section id="reviews" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-10 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-(--brand-ink)">{{ starVisual(rev.Rating) }}</p>
                </div>
              </div>
              <p class="text-gray-600">{{ rev.text_original || rev.Description || 'Excellent experience.' }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
          <p class="mb-4"><strong>Phone:</strong> {{ b?.phone }}</p>
          <p class="mb-4"><strong>Address:</strong> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
        </div>
        <form @submit.prevent="submitContact" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
          <div class="space-y-4">
            <input v-model="contactForm.name" placeholder="Full Name" class="w-full p-3 border rounded-md" required />
            <input v-model="contactForm.email" type="email" placeholder="Email" class="w-full p-3 border rounded-md" required />
            <textarea v-model="contactForm.message" placeholder="How can we help you?" class="w-full p-3 border rounded-md" required></textarea>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md hover:bg-(--brand-dark)">Open Email App to Send</button>
            <p v-if="formStatus === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
          </div>
        </form>
      </section>
    </main>

    <footer class="py-10 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>
<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
