<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Dr. Faiza Dental Surgery Centre",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Korangi no 2, above Faysal Bank, Sector 33 A Korangi, Karachi, 60000, Pakistan",
  complete_address: {
    street: "Korangi no 2, above Faysal Bank",
    borough: "Sector 33 A Korangi",
    city: "Karachi",
    postal_code: "60000",
    country: "PK"
  },
  phone: "+92 310 2306701",
  review_count: 4,
  review_rating: 4.3,
  open_hours: {
    Monday: ["7–10:30 PM"],
    Tuesday: ["7–10:30 PM"],
    Wednesday: ["7–10:30 PM"],
    Thursday: ["7–10:30 PM"],
    Friday: ["7–10:30 PM"],
    Saturday: ["7–10:30 PM"],
    Sunday: ["Closed"]
  },
  timezone: "Asia/Karachi",
  latitude: 24.823546,
  longitude: 67.1397525,
  user_reviews: [
    {
      Name: "Muhammad Babar Mansoor",
      Rating: 5,
      Description: "Very nice clinic qualified doctors under super vision of Dr.Faiza Ahmad and providing quality treatment in Korangi.",
      published_at: "2022-09-23T05:56:27.992714Z"
    }
  ]
})

useSeoMeta({
  title: 'Dr. Faiza Dental Surgery Centre | Dental clinic in Karachi',
  description: 'Professional dental clinic providing quality care and treatments in Korangi, Karachi. Qualified doctors under expert supervision. Call +92 310 2306701.',
  ogTitle: 'Dr. Faiza Dental Surgery Centre | Dental clinic in Karachi',
  ogDescription: 'Professional dental clinic providing quality care and treatments in Korangi, Karachi. Qualified doctors under expert supervision.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dr. Faiza Dental Surgery Centre | Dental clinic in Karachi',
  twitterDescription: 'Professional dental clinic providing quality care and treatments in Korangi, Karachi.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'UTC'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()] || ''
  }
})

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const safeArray = <T = unknown>(val: unknown): T[] => {
  return Array.isArray(val) ? (val as T[]) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Dr. Faiza Dental Surgery Centre')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 310 2306701')
const businessRating = computed(() => Number(b.value?.review_rating) || 4.3)
const businessReviewCount = computed(() => Number(b.value?.review_count) || 4)

const formattedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (addr && typeof addr === 'object') {
    const parts = [
      cleanString(addr.street),
      cleanString(addr.borough),
      cleanString(addr.city),
      cleanString(addr.postal_code),
      cleanString(addr.country)
    ].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return cleanString(b.value?.address) || 'Korangi no 2, above Faysal Bank, Sector 33 A Korangi, Karachi, 60000, Pakistan'
})

const mapEmbedUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude) || Number(b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(formattedAddress.value)
  return `https://www.maps.google.com/maps?q=${addr}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude) || Number(b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const addr = encodeURIComponent(formattedAddress.value)
  return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
})

const reviewsList = computed(() => {
  const raw = safeArray<any>(b.value?.user_reviews)
  return raw.filter(r => cleanString(r?.Description || r?.text_original))
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') {
    return oh as Record<string, string[]>
  }
  return {
    Monday: ["7–10:30 PM"],
    Tuesday: ["7–10:30 PM"],
    Wednesday: ["7–10:30 PM"],
    Thursday: ["7–10:30 PM"],
    Friday: ["7–10:30 PM"],
    Saturday: ["7–10:30 PM"],
    Sunday: ["Closed"]
  }
})

const faqList = [
  {
    q: "What are your operating hours?",
    a: "We are open Monday through Saturday from 7:00 PM to 10:30 PM. We are closed on Sundays."
  },
  {
    q: "How can I book an appointment?",
    a: "You can easily book an appointment or inquire about our services by calling us directly at " + businessPhone.value + " or by using our contact form below."
  },
  {
    q: "Where is the clinic located?",
    a: "Our clinic is conveniently located at " + formattedAddress.value + "."
  },
  {
    q: "What treatments do you offer?",
    a: "We offer professional dental care, consultations, and surgical treatments under the supervision of qualified doctors."
  }
]

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactErrorMsg = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)
  const phone = cleanString(contactForm.value.phone)

  if (!name || name.length > 100) {
    contactStatus.value = 'error'
    contactErrorMsg.value = 'Please provide a valid name (max 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    contactStatus.value = 'error'
    contactErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    contactStatus.value = 'error'
    contactErrorMsg.value = 'Please provide a message (max 2000 characters).'
    return
  }

  contactStatus.value = 'sending'
  contactErrorMsg.value = ''

  const recipient = businessPhone.value ? 'Clinic Enquiry' : 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  // We use standard mailto handling safely on client side
  try {
    const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
    window.location.href = mailtoUrl
    contactStatus.value = 'success'
  } catch {
    contactStatus.value = 'error'
    contactErrorMsg.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            🦷
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-slate-900 text-base sm:text-lg leading-tight tracking-tight">{{ businessTitle }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition-colors px-3 py-2 rounded-lg">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white shadow-xs transition-all active:scale-95">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#highlights" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Highlights</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl border border-slate-200 font-semibold text-slate-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-28 bg-linear-to-b from-teal-50/50 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Qualified Dental Care in Karachi</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing quality dental treatments, surgical care, and expert consultations in Korangi. Your oral health and comfortable smile are our top priorities.
              </p>

              <!-- Rating & Badge -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-amber-50 px-3 py-1.5 rounded-lg border border-amber-200/60">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  <span class="font-bold text-amber-900 text-sm">{{ businessRating }}</span>
                  <span class="text-xs text-amber-700">({{ businessReviewCount }} Google reviews)</span>
                </div>
                <div class="flex items-center gap-1.5 text-slate-600 text-sm font-medium">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>Korangi No. 2, Karachi</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all active:scale-95">
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-slate-300 hover:border-slate-400 bg-white text-slate-700 font-semibold transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>
            </div>

            <!-- Hero Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative bg-white rounded-3xl p-6 sm:p-8 border border-slate-100 shadow-xl shadow-slate-200/50">
                <div class="absolute -top-4 -right-4 size-24 bg-(--brand-soft) rounded-full blur-2xl -z-10" />
                <div class="space-y-6">
                  <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                      <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center text-xl font-bold">
                        🦷
                      </div>
                      <div>
                        <h2 class="font-bold text-slate-900">Clinic Hours</h2>
                        <p class="text-xs text-slate-500">Mon - Sat: 7:00 PM – 10:30 PM</p>
                      </div>
                    </div>
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                      Open Today
                    </span>
                  </div>

                  <div class="space-y-3">
                    <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <p class="text-xs font-bold text-slate-900 uppercase tracking-wider">Location</p>
                        <p class="text-sm text-slate-600 mt-0.5">{{ formattedAddress }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                      <UIcon name="i-lucide-user-check" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <p class="text-xs font-bold text-slate-900 uppercase tracking-wider">Supervision</p>
                        <p class="text-sm text-slate-600 mt-0.5">Under expert supervision of qualified practitioners</p>
                      </div>
                    </div>
                  </div>

                  <div class="pt-2">
                    <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-colors">
                      <span>Get Directions on Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="py-12 bg-slate-50 border-y border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                ⭐
              </div>
              <p class="text-2xl font-bold text-slate-900">{{ businessRating }} / 5</p>
              <p class="text-xs text-slate-500 mt-1">Google Rating ({{ businessReviewCount }} reviews)</p>
            </div>

            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                🕒
              </div>
              <p class="text-lg font-bold text-slate-900">7:00 PM – 10:30 PM</p>
              <p class="text-xs text-slate-500 mt-1">Evening Hours (Mon–Sat)</p>
            </div>

            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                📍
              </div>
              <p class="text-lg font-bold text-slate-900">Korangi No. 2</p>
              <p class="text-xs text-slate-500 mt-1">Above Faysal Bank, Karachi</p>
            </div>

            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                📞
              </div>
              <p class="text-base font-bold text-slate-900 truncate">{{ businessPhone }}</p>
              <p class="text-xs text-slate-500 mt-1">Direct Phone Contact</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Committed to Quality Dental Treatments in Korangi
              </h2>
              <p class="text-slate-600 text-base sm:text-lg text-pretty leading-relaxed">
                Dr. Faiza Dental Surgery Centre provides professional dental care and surgical treatments in Karachi. Located conveniently above Faysal Bank at Korangi No. 2, our practice is dedicated to maintaining high standards of dental hygiene, patient comfort, and reliable clinical outcomes.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm font-medium">Qualified dental professionals providing personalized attention.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm font-medium">Centrally located in Sector 33 A Korangi with convenient evening operating hours.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm font-medium">Patient-first environment focusing on gentle and effective dental surgery.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-900 text-white rounded-3xl p-8 sm:p-10 shadow-xl relative overflow-hidden">
                <div class="absolute -bottom-10 -right-10 size-48 bg-teal-500/20 rounded-full blur-3xl" />
                <h3 class="text-2xl font-bold tracking-tight mb-4">Patient Feedback Highlight</h3>
                <blockquote class="text-slate-300 text-base sm:text-lg italic leading-relaxed mb-6">
                  "Very nice clinic qualified doctors under supervision of Dr. Faiza Ahmad and providing quality treatment in Korangi."
                </blockquote>
                <div class="flex items-center gap-3 border-t border-slate-800 pt-4">
                  <div class="size-10 rounded-full bg-teal-600 text-white font-bold flex items-center justify-center">
                    M
                  </div>
                  <div>
                    <p class="font-semibold text-sm">Muhammad Babar Mansoor</p>
                    <p class="text-xs text-slate-400">Verified Google Reviewer</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Our Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Professional Dental Surgery & Care
            </h2>
            <p class="text-slate-600 text-base">
              Comprehensive dental services delivered with precision and care in Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-slate-200/60 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 text-xl">
                🦷
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">General Dentistry & Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Routine checkups, oral examinations, professional cleaning, and expert diagnostic consultations under qualified supervision.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-slate-200/60 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 text-xl">
                🩺
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Surgery Treatments</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Specialized surgical procedures performed with utmost care, strict sterilization standards, and patient comfort in mind.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-slate-200/60 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 text-xl">
                ✨
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Oral Health & Hygiene Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Guidance on daily oral hygiene, preventive care, and treatments designed to maintain long-lasting dental health.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Why Patients Trust Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Quality Treatments & Qualified Supervision
              </h2>
              <p class="text-slate-600 text-base text-pretty">
                Patients in Korangi and surrounding areas choose Dr. Faiza Dental Surgery Centre for dependable dental care and professional attention.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-all">
                  Get in Touch
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4 font-bold">
                  👩‍⚕️
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Qualified Practitioners</h3>
                <p class="text-sm text-slate-600">Qualified doctors providing professional treatments under expert supervision.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4 font-bold">
                  ⏰
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Evening Timings</h3>
                <p class="text-sm text-slate-600">Convenient evening hours from 7:00 PM to 10:30 PM, Monday through Saturday.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4 font-bold">
                  📍
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Accessible Location</h3>
                <p class="text-sm text-slate-600">Easily reachable at Korangi No. 2, located right above Faysal Bank in Karachi.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4 font-bold">
                  ⭐
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Proven Satisfaction</h3>
                <p class="text-sm text-slate-600">Backed by positive reviews from satisfied patients in the local community.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-teal-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
            Ready for your dental consultation?
          </h2>
          <p class="text-slate-600 max-w-xl mx-auto text-base">
            Contact us today to schedule your visit or inquire about our professional dental services in Karachi.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all">
              Book Appointment Now
            </a>
            <a :href="`tel:${businessPhone}`" class="px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-700 font-semibold border border-slate-200 transition-all">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Selected Reviews
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              What Our Patients Say
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex items-center text-amber-500">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <UIcon name="i-lucide-star-half" class="size-5 fill-amber-500" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ businessRating }} out of 5</span>
              <span class="text-slate-500 text-sm">({{ businessReviewCount }} Google reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(rev, idx) in reviewsList" :key="rev.review_id || idx" class="bg-slate-50 rounded-2xl p-8 border border-slate-200/60 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <template v-for="s in (rev.Rating || 5)" :key="s">
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    </template>
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.When || 'Verified patient' }}</span>
                </div>
                <p class="text-slate-700 text-base leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-6 mt-6 border-t border-slate-200/60">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center">
                  {{ (rev.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <p class="font-bold text-sm text-slate-900">{{ rev.Name || 'Patient' }}</p>
                  <p class="text-xs text-slate-500">Google Reviewer</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Operating Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              When We Are Open
            </h2>
            <p class="text-slate-600 text-base">
              Visit our clinic during our evening operating hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl p-6 sm:p-10 border border-slate-200/60 shadow-xs">
            <div class="space-y-4">
              <div
                v-for="(times, day) in openHoursMap"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-slate-100 last:border-0"
                :class="{ 'bg-teal-50/60 px-4 rounded-xl -mx-4 font-semibold': todayDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900 text-base font-medium">{{ day }}</span>
                  <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </div>
                <div class="text-right">
                  <span
                    v-for="(timeSlot, tIdx) in times"
                    :key="tIdx"
                    class="text-sm font-semibold"
                    :class="timeSlot.toLowerCase().includes('closed') ? 'text-rose-600' : 'text-slate-700'"
                  >
                    {{ timeSlot }}
                  </span>
                </div>
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-slate-100 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-600">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span>Timezone: Asia/Karachi</span>
              </div>
              <a href="#contact" class="font-semibold text-(--brand) hover:underline">
                Schedule a visit →
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Our Location
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Visit Our Clinic in Karachi
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ formattedAddress }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <a :href="`tel:${businessPhone}`" class="hover:text-(--brand)">{{ businessPhone }}</a>
                </div>
                <div class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  <span>Sector 33 A Korangi, Karachi</span>
                </div>
              </div>
              <div class="pt-4">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-all">
                  <span>Get Directions</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200/60 shadow-lg h-[400px] sm:h-[450px]">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Dr. Faiza Dental Surgery Centre Location Map"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find answers to common questions about our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(item, index) in faqList" :key="index" class="group bg-white rounded-2xl p-6 border border-slate-200/60 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg select-none">
                <span>{{ item.q }}</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 group-open:rotate-180 transition-transform">
                  ▼
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Contact Our Clinic
            </h2>
            <p class="text-slate-600 text-base">
              Send us an inquiry or reach us directly using the details below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/60">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Information</h3>
                <p class="text-sm text-slate-600">Reach out directly via phone or visit us during operating hours.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    📞
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-500 uppercase tracking-wider">Phone</p>
                    <a :href="`tel:${businessPhone}`" class="text-base font-bold text-slate-900 hover:text-(--brand) mt-0.5 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    📍
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-500 uppercase tracking-wider">Address</p>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5 leading-snug">
                      {{ formattedAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    🕒
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-500 uppercase tracking-wider">Hours</p>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">
                      Mon – Sat: 7:00 PM – 10:30 PM
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-slate-200/60 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900">Send a Message</h3>
                  <p class="text-sm text-slate-600">Fill out the form below and your email app will open ready to send.</p>
                </div>

                <!-- Honeypot -->
                <div style="display:none;" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-slate-700">Full Name *</label>
                    <input
                      type="text"
                      id="contact-name"
                      v-model="contactForm.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your full name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-slate-700">Email Address *</label>
                    <input
                      type="email"
                      id="contact-email"
                      v-model="contactForm.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input
                    type="tel"
                    id="contact-phone"
                    v-model="contactForm.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-slate-700">Message *</label>
                  <textarea
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm resize-none"
                  />
                </div>

                <div v-if="contactStatus === 'error'" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-sm" aria-live="polite">
                  {{ contactErrorMsg }}
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                  Your email application should have opened with your message. If it did not, please contact us directly at {{ businessPhone }}.
                </div>

                <div>
                  <button
                    type="submit"
                    :disabled="contactStatus === 'sending'"
                    class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all disabled:opacity-50"
                  >
                    {{ contactStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="text-xs text-slate-500 mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 sm:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-slate-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold text-lg">
                🦷
              </div>
              <span class="font-bold text-lg tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Professional dental surgery and quality clinical care in Korangi, Karachi. Dedicated to patient health, comfort, and radiant smiles.
            </p>
          </div>

          <div class="space-y-3">
            <p class="font-bold text-sm text-slate-200 uppercase tracking-wider">Quick Links</p>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="font-bold text-sm text-slate-200 uppercase tracking-wider">Contact</p>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li><span>{{ formattedAddress }}</span></li>
              <li><span>Mon–Sat: 7:00 PM – 10:30 PM</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Dental clinic located in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] shadow-lg flex items-center gap-3">
      <a :href="`tel:${businessPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl border border-slate-300 font-semibold text-slate-700 bg-slate-50 text-sm">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-xs text-sm">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
