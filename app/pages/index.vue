<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {}))

// Helper functions for safety & normalization
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  if (!s || s.toLowerCase() === 'n/a') return ''
  return s
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// SEO & Head Metadata
const businessTitle = computed(() => cleanString(b.value?.title) || 'Midtown Dental Care')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const seoDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `Professional dental care services at ${cleanString(b.value?.address) || city.value}. Contact us for appointments and expert oral health care.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: seoTitle.value
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
})

// Mandatory Open Graph Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: seoTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    image: cleanString(b.value?.thumbnail) || undefined,
    telephone: cleanString(b.value?.phone) || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: cleanString(b.value?.complete_address?.city) || undefined,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.84857,
      longitude: Number(b.value?.longitude || b.value?.longtitude) || 67.0832137
    },
    priceRange: cleanString(b.value?.price_range) || '$$'
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Current day detection for opening hours
const currentDay = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDay.value = formatter.format(new Date())
  } catch {
    currentDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

// Images & Gallery
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const rawImages = computed(() => safeArray<string>(b.value?.images))
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (thumbnail.value) imgs.push(thumbnail.value)
  for (const img of rawImages.value) {
    const cleanImg = cleanString(img)
    if (cleanImg && !imgs.includes(cleanImg)) {
      imgs.push(cleanImg)
    }
  }
  return imgs.slice(0, 9)
})

// Opening hours formatting
const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: { day: string; hours: string[]; isToday: boolean }[] = []
  for (const day of days) {
    const val = (oh as Record<string, unknown>)[day]
    let hoursArr: string[] = []
    if (Array.isArray(val)) {
      hoursArr = val.map(v => cleanString(v)).filter(Boolean)
    } else if (typeof val === 'string') {
      const s = cleanString(val)
      if (s) hoursArr = [s]
    }
    if (hoursArr.length === 0) {
      hoursArr = ['Closed']
    }
    result.push({
      day,
      hours: hoursArr,
      isToday: currentDay.value === day
    })
  }
  return result
})

// Contact Form State & Logic
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid name (max 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (phone && phone.length > 30) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Phone number is too long (max 30 characters).'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a message (max 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipientEmail = cleanString(b.value?.emails?.[0]) || 'info@midtowndentalcare.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email application automatically. Please contact us directly.'
  }
}

// Map coordinates and directions
const lat = computed(() => Number(b.value?.latitude) || 24.84857)
const lng = computed(() => Number(b.value?.longitude || b.value?.longtitude) || 67.0832137)
const addressString = computed(() => cleanString(b.value?.address) || 'Karachi, Pakistan')
const googleMapsEmbedUrl = computed(() => {
  return `https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(addressString.value)}`
})
const directionsUrl = computed(() => {
  const mapLink = cleanString(b.value?.link)
  if (mapLink) return mapLink
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressString.value)}`
})

const phoneClean = computed(() => cleanString(b.value?.phone))
const phoneTelUrl = computed(() => {
  if (!phoneClean.value) return '#'
  return `tel:${phoneClean.value.replace(/[^\+\d]/g, '')}`
})

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-neutral-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight block text-neutral-900 leading-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium tracking-wide uppercase">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <template v-if="galleryImages.length > 0">
            <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          </template>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-3">
          <template v-if="phoneClean">
            <UButton :to="phoneTelUrl" color="neutral" variant="outline" icon="i-lucide-phone" size="md" class="rounded-xl">
              {{ phoneClean }}
            </UButton>
          </template>
          <UButton to="#contact" color="primary" size="md" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden items-center gap-2">
          <template v-if="phoneClean">
            <UButton :to="phoneTelUrl" color="neutral" variant="ghost" icon="i-lucide-phone" size="sm" aria-label="Call clinic" />
          </template>
          <button
            type="button"
            class="p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Nav Drawer -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <template v-if="galleryImages.length > 0">
          <a
            href="#gallery"
            class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Gallery
          </a>
        </template>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <UButton to="#contact" color="primary" block size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content" class="flex-grow">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-20 lg:pb-32 overflow-hidden bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Oral Healthcare in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance leading-[1.1]">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated dental clinic offering expert care, routine checkups, and advanced dental treatments to keep your smile healthy and bright.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton to="#contact" color="primary" size="xl" class="rounded-xl w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-lg shadow-teal-900/10 px-8 py-4">
                  Schedule an Appointment
                </UButton>
                <template v-if="phoneClean">
                  <UButton :to="phoneTelUrl" color="neutral" variant="outline" size="xl" icon="i-lucide-phone" class="rounded-xl w-full sm:w-auto px-6 py-4">
                    Call {{ phoneClean }}
                  </UButton>
                </template>
              </div>
              <div class="pt-6 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-neutral-500 border-t border-neutral-200/60">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ addressString }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand)" />
                  <span>Open Mon - Sat (3 PM - 10 PM)</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl transform -rotate-1 opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-neutral-100 bg-neutral-100 aspect-4/3">
                  <template v-if="thumbnail">
                    <img
                      :src="thumbnail"
                      :alt="businessTitle"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      decoding="async"
                    />
                  </template>
                  <template v-else>
                    <div class="w-full h-full flex flex-col items-center justify-center p-8 text-neutral-400 bg-neutral-50">
                      <UIcon name="i-lucide-activity" class="size-16 text-(--brand) opacity-60 mb-2" />
                      <span class="text-sm font-medium">{{ businessTitle }}</span>
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts Bar -->
      <section class="border-y border-neutral-200/80 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Specialty</div>
              <div class="text-base sm:text-lg font-bold text-neutral-900">{{ businessCategory }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Location</div>
              <div class="text-base sm:text-lg font-bold text-neutral-900">{{ city }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Operating Hours</div>
              <div class="text-base sm:text-lg font-bold text-neutral-900">3:00 PM – 10:00 PM</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Direct Contact</div>
              <div class="text-base sm:text-lg font-bold text-neutral-900">{{ phoneClean || 'Available' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>About Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-neutral-600 leading-relaxed text-pretty">
                Welcome to {{ businessTitle }}, your dependable destination for professional dental care in {{ city }}. We provide a comfortable, welcoming environment equipped to handle your oral health requirements with precision and care.
              </p>
              <p class="text-neutral-600 leading-relaxed text-pretty">
                Located conveniently at {{ addressString }}, our practice is structured around patient comfort, transparent care, and maintaining high hygiene standards. Whether you need a routine dental examination or specialized treatment, we are here to support your dental well-being.
              </p>
              <div class="pt-4 flex items-center gap-4">
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <div class="font-bold text-neutral-900">Expert Care</div>
                    <div class="text-xs text-neutral-500">Professional dental services</div>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="font-bold text-neutral-900">Accessible Location</div>
                    <div class="text-xs text-neutral-500">{{ city }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-(--brand-soft) p-8 sm:p-12 rounded-3xl border border-teal-100 space-y-6">
                <h3 class="text-2xl font-bold text-neutral-900">Clinic Information</h3>
                <ul class="space-y-4 text-neutral-700">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-building-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-neutral-900">Address</strong>
                      <span class="text-sm text-neutral-600">{{ addressString }}</span>
                    </div>
                  </li>
                  <template v-if="phoneClean">
                    <li class="flex items-start gap-3">
                      <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <strong class="block text-neutral-900">Phone</strong>
                        <a :href="phoneTelUrl" class="text-sm text-(--brand) hover:underline">{{ phoneClean }}</a>
                      </div>
                    </li>
                  </template>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-neutral-900">Working Hours</strong>
                      <span class="text-sm text-neutral-600">Monday – Saturday: 3:00 PM – 10:00 PM</span>
                    </div>
                  </li>
                </ul>
                <div class="pt-4">
                  <UButton to="#contact" color="primary" block size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Get in Touch
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              Our Expertise
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Professional Dental Services
            </h2>
            <p class="text-neutral-600 text-pretty">
              Comprehensive dental clinic care tailored to maintain your oral health, prevent complications, and give you a confident smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Routine Checkups & Exams</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Regular dental examinations to assess your oral health, identify early issues, and maintain optimal hygiene standards.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Preventive & Restorative Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Treatments designed to protect teeth, restore function, and preserve your natural smile through modern dental techniques.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Personalized consultations to discuss your symptoms, review treatment options, and answer any oral health questions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <template v-if="galleryImages.length > 0">
        <section id="gallery" class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
                Clinic Gallery
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Inside Our Facility
              </h2>
              <p class="text-neutral-600 text-pretty">
                Take a look at our clean and well-maintained dental care facility in {{ city }}.
              </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
              <div
                v-for="(img, index) in galleryImages"
                :key="index"
                class="rounded-2xl overflow-hidden shadow-sm border border-neutral-200/80 aspect-4/3 bg-neutral-100 group"
              >
                <img
                  :src="img"
                  :alt="`${businessTitle} photo ${index + 1}`"
                  class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
              </div>
            </div>
          </div>
        </section>
      </template>

      <!-- Why Choose Us Section -->
      <section class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              Why Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Dedicated to Your Comfort and Health
            </h2>
            <p class="text-neutral-600 text-pretty">
              We focus on delivering dependable dental care with professional attention to detail.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Hygiene & Safety Standards</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Strict adherence to cleanliness and sterilization protocols to ensure a safe environment for every patient.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Convenient Evening Hours</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Open six days a week from 3:00 PM to 10:00 PM to fit your busy schedule easily.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Central Location</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Conveniently located at {{ addressString }}, easy to reach from across {{ city }}.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-neutral-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Clinic Opening Hours
            </h2>
            <p class="text-neutral-600 text-pretty">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div class="bg-neutral-50 rounded-3xl border border-neutral-200/80 p-6 sm:p-8 shadow-xs">
            <div v-if="openHours" class="divide-y divide-neutral-200">
              <div
                v-for="item in openHours"
                :key="item.day"
                class="py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-bold text-(--brand)': item.isToday }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.isToday" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                </div>
                <div class="text-right">
                  <span
                    v-for="(h, i) in item.hours"
                    :key="i"
                    class="block"
                    :class="{ 'text-neutral-400': h === 'Closed', 'text-neutral-900 font-medium': h !== 'Closed' }"
                  >
                    {{ h }}
                  </span>
                </div>
              </div>
            </div>
            <div v-else class="text-center py-8 text-neutral-500">
              Hours information is currently unavailable. Please contact us directly.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Our Location & Directions
            </h2>
            <p class="text-neutral-600 text-pretty">
              Visit our clinic in {{ city }}. We look forward to welcoming you.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs">
              <div class="space-y-2">
                <span class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Address</span>
                <p class="text-lg font-bold text-neutral-900">{{ addressString }}</p>
              </div>
              <template v-if="phoneClean">
                <div class="space-y-2">
                  <span class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Phone</span>
                  <p class="text-lg font-bold text-neutral-900">
                    <a :href="phoneTelUrl" class="text-(--brand) hover:underline">{{ phoneClean }}</a>
                  </p>
                </div>
              </template>
              <div class="space-y-2">
                <span class="text-xs uppercase tracking-wider text-neutral-400 font-semibold">Hours</span>
                <p class="text-sm text-neutral-700">Monday – Saturday: 3:00 PM – 10:00 PM</p>
              </div>
              <div class="pt-4">
                <UButton :to="directionsUrl" target="_blank" rel="noopener noreferrer" color="primary" block size="lg" icon="i-lucide-navigation" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-neutral-200/80 shadow-xs h-96 bg-neutral-200 relative">
              <iframe
                :src="googleMapsEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Maps Location"
                class="w-full h-full"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-t border-neutral-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-pretty">
              Find answers to common questions about our dental clinic, working hours, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200/80 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-neutral-900">
                <span>What are your opening hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 3:00 PM to 10:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200/80 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-neutral-900">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at {{ addressString }}. You can easily find directions using our interactive map or by contacting us directly.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200/80 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-neutral-900">
                <span>How can I schedule an appointment?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can schedule an appointment by calling us directly at {{ phoneClean || 'our phone number' }} or by filling out the contact form below.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200/80 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-neutral-900">
                <span>What services do you provide?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We offer professional dental care services including routine checkups, preventive treatments, examinations, and patient consultations.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold px-3 py-1 rounded-full bg-(--brand-soft)">
              Contact Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Get in Touch With Our Team
            </h2>
            <p class="text-neutral-600 text-pretty">
              Reach out for appointments, inquiries, or clinic information. We are here to help.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs space-y-6">
                <h3 class="text-2xl font-bold text-neutral-900">Contact Information</h3>
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <strong class="block text-neutral-900">Location</strong>
                      <span class="text-sm text-neutral-600">{{ addressString }}</span>
                    </div>
                  </div>

                  <template v-if="phoneClean">
                    <div class="flex items-start gap-4">
                      <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                        <UIcon name="i-lucide-phone" class="size-6" />
                      </div>
                      <div>
                        <strong class="block text-neutral-900">Phone</strong>
                        <a :href="phoneTelUrl" class="text-sm text-(--brand) hover:underline block font-medium">{{ phoneClean }}</a>
                      </div>
                    </div>
                  </template>

                  <div class="flex items-start gap-4">
                    <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <strong class="block text-neutral-900">Working Hours</strong>
                      <span class="text-sm text-neutral-600 block">Mon – Sat: 3:00 PM – 10:00 PM</span>
                      <span class="text-sm text-neutral-500 block">Sunday: Closed</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200/80 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-neutral-900">
                        Full Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="text"
                        id="name"
                        v-model="contactForm.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-neutral-900">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="email"
                        id="email"
                        v-model="contactForm.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-medium text-neutral-900">
                      Phone Number (Optional)
                    </label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="contactForm.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-neutral-900">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-bold">Email application opened successfully.</p>
                    <p>Your email app should have opened with your message ready to send. If it did not, contact us directly at <span class="font-semibold">info@midtowndentalcare.example</span>.</p>
                  </div>

                  <div>
                    <button
                      type="submit"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-colors flex items-center justify-center gap-2 cursor-pointer min-h-[44px]"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Send Message</span>
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-neutral-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-900/50 flex items-center justify-center text-teal-400 font-bold text-xl">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <span class="font-bold text-xl text-white tracking-tight">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental clinic in {{ city }} dedicated to providing dependable oral healthcare services in a clean and comfortable environment.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact</h4>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li>{{ addressString }}</li>
              <template v-if="phoneClean">
                <li><a :href="phoneTelUrl" class="text-teal-400 hover:underline">{{ phoneClean }}</a></li>
              </template>
              <li>Mon – Sat: 3:00 PM – 10:00 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-neutral-500">
          <p>&copy; {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ businessCategory }} in {{ city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <template v-if="phoneClean">
        <UButton :to="phoneTelUrl" color="neutral" variant="outline" icon="i-lucide-phone" size="lg" block class="rounded-xl flex-1">
          Call Now
        </UButton>
      </template>
      <UButton to="#contact" color="primary" size="lg" block class="rounded-xl flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
        Book Visit
      </UButton>
    </div>
  </div>
</template>
