<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback data matching the Business Data JSON structure
const RAW_BUSINESS_DATA = {
  longitude: 72.9788064,
  input_id: '03e0129f-2145-4e44-bd70-8d6b44b3b2f0',
  link: 'https://www.google.com/maps/place/Islamabad+Best+Events/data=!4m7!3m6!1s0x38dfbfe499bb06d9:0xec87fc003e3d972d!8m2!3d33.70382!4d72.9788064!16s%2Fg%2F11zf0dmb4y!19sChIJ2Qa7meS_3zgRLZc9PgD8h-w?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  cid: '17043868392781354797',
  title: 'Islamabad Best Events',
  categories: ['Event planner'],
  category: 'Event planner',
  address: 'Office No 7 2nd floor, Islamabad Best Events, Gull Plaza, near M Store, Markaz E 11 Markaz SCHS E 11/3 E-11, Islamabad, 44000, Pakistan',
  open_hours: {
    Friday: ['Open 24 hours'],
    Monday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 322 2077222',
  plus_code: 'PX3H+GG Islamabad, Pakistan',
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 1
  },
  latitude: 33.70382,
  longtitude: 72.9788064,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLei-41LzKb-Ey7p2xcrRNSMRMwSseKWByiZUVj7zFzSHdfsv8zFSSRNKoNSBPla_MtBJCu0HaS_1ieLaUS8X9rfOlLQ4CXOf2lL2Rni2ck2ks6cytrBU0Hya1CDe5hlTykMlUHvoJKFhbnO=w408-h508-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x38dfbfe499bb06d9:0xec87fc003e3d972d',
  street_view_url: '',
  place_id: 'ChIJ2Qa7meS_3zgRLZc9PgD8h-w',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: {
    id: '106297607666127135638',
    name: 'Islamabad Best Events (Owner)',
    link: 'https://www.google.com/maps/contrib/106297607666127135638'
  },
  complete_address: {
    borough: 'Markaz E 11 Markaz SCHS E 11/3 E-11',
    street: 'Office No 7 2nd floor, Gull Plaza, near M Store',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: 'Ahsan Ullah',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUdn9jj7Sz2iTWj6Z77ZbocbQA6eiNgiu3waa6dmF5nsrfjvXw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '2 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tGd05HUmxjVlZIVjBndFJtdDJlV2g2TUZKcmRHYxAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/100346728815836248787/reviews?hl=en-US',
      posted_at_unix_micros: 1789764019650987,
      updated_at_unix_micros: 1789764019650987,
      language: '',
      translated_lang: '',
      text_original: '',
      text_translated: '',
      published_at: '2026-09-18T20:40:19.650987Z'
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live data with fallback to embedded dataset
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified single source of truth for business data
const b = computed(() => {
  const data = liveData.value || RAW_BUSINESS_DATA
  return typeof data === 'object' && data !== null ? data : RAW_BUSINESS_DATA
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Islamabad Best Events')
const businessCategory = computed(() => cleanString(b.value?.category) || cleanString(safeArray(b.value?.categories)[0]) || 'Event Planner')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => cleanString(b.value?.address))
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const businessBorough = computed(() => cleanString(b.value?.complete_address?.borough) || 'E-11 Markaz')
const businessCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'Pakistan')
const businessZip = computed(() => cleanString(b.value?.complete_address?.postal_code))
const ratingValue = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const thumbnailSrc = computed(() => cleanString(b.value?.thumbnail))
const gmapsLink = computed(() => cleanString(b.value?.link))
const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// Email list handling
const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  const first = emails[0]
  return cleanString(first)
})

// Navigation anchors
const navItems = computed(() => [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' },
  { label: 'FAQ', href: '#faq' },
  { label: 'Contact', href: '#contact' }
])

// Mobile menu reactive state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Client-side state initialization
const isMounted = ref(false)
const currentDayName = ref('')
const isImageError = ref(false)

function handleImageError() {
  isImageError.value = true
}

// Contact form reactive state
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  let isValid = true

  const cleanName = formState.name.trim()
  if (!cleanName) {
    formErrors.name = 'Please enter your name.'
    isValid = false
  } else if (cleanName.length > 100) {
    formErrors.name = 'Name must be under 100 characters.'
    isValid = false
  }

  const cleanEmail = formState.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanEmail) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(cleanEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (cleanEmail.length > 254) {
    formErrors.email = 'Email address is too long.'
    isValid = false
  }

  const cleanMsg = formState.message.trim()
  if (!cleanMsg) {
    formErrors.message = 'Please enter your event inquiry or message.'
    isValid = false
  } else if (cleanMsg.length > 2000) {
    formErrors.message = 'Message must be under 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleContactSubmit() {
  // Honeypot check
  if (formState.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been received. Thank you!'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the errors in the form above.'
    return
  }

  formStatus.value = 'sending'

  const senderName = formState.name.trim()
  const senderEmail = formState.email.trim()
  const senderPhone = formState.phone.trim()
  const senderMsg = formState.message.trim()

  const recipient = businessEmail.value || 'info@islamabadbestevents.pk'
  const subject = `Event Inquiry from ${senderName} via Website`
  const bodyText = `Name: ${senderName}\nEmail: ${senderEmail}${senderPhone ? `\nPhone: ${senderPhone}` : ''}\n\nMessage:\n${senderMsg}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedback.value = `Your email application has been opened. If it did not open automatically, please reach us directly at ${recipient} or call ${businessPhone.value || 'our team'}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Could not launch your email application. Please contact us directly at ${recipient}.`
  }
}

// Operational hours list
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const

const hoursList = computed(() => {
  const openHoursObj = (b.value?.open_hours || {}) as Record<string, string[]>
  return daysOfWeek.map((day) => {
    const hoursArr = safeArray<string>(openHoursObj[day])
    const statusText = hoursArr.length > 0 ? hoursArr.join(', ') : 'Open 24 hours'
    return {
      day,
      hours: statusText,
      isToday: isMounted.value && currentDayName.value === day
    }
  })
})

// Deduplicated Reviews
const processedReviews = computed(() => {
  const reviewsArr = safeArray<any>(b.value?.user_reviews)
  const extArr = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...reviewsArr, ...extArr]

  const seenIds = new Set<string>()
  const list = []

  for (const r of combined) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (id && seenIds.has(id)) continue
    if (id) seenIds.add(id)

    const name = cleanString(r.Name) || 'Satisfied Client'
    const rating = safeNumber(r.Rating) ?? safeNumber(r.rating_float) ?? 5
    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    const photo = cleanString(r.ProfilePicture)
    const dateStr = cleanString(r.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : cleanString(r.When) || 'Recent Client'

    list.push({ id, name, rating, text, photo, dateStr })
  }

  return list.slice(0, 6)
})

// Event Planning Services offered
const servicesList = [
  {
    title: 'Wedding Planning & Decor',
    description: 'Complete wedding concepts, stage designs, floral arrangements, bridal pathways, lighting, and reception setups tailored for traditional and contemporary Pakistani weddings.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Corporate Events & Seminars',
    description: 'Professional setup for business conferences, product launches, corporate dinners, award ceremonies, and executive retreats in Islamabad.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Birthday Parties & Celebrations',
    description: 'Vibrant theme party planning, custom backdrop designs, entertainment management, balloon sculpting, and milestone celebration arrangements.',
    icon: 'i-lucide-party-popper'
  },
  {
    title: 'Venue Selection & Management',
    description: 'Expert guidance in booking premier event marquees, hotel ballrooms, outdoor lawns, and private venues across Islamabad and Rawalpindi.',
    icon: 'i-lucide-map-pin'
  },
  {
    title: 'Catering & Hospitality Support',
    description: 'Coordination of gourmet menus, traditional buffet setups, live cooking stations, and courteous hospitality staff for seamless guest management.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Audio, Visual & Stage Lighting',
    description: 'State-of-the-art sound systems, ambient LED lighting, LED screens, trussing, and multimedia production to transform any event space.',
    icon: 'i-lucide-calendar'
  }
]

// FAQ Items
const faqList = [
  {
    q: 'What types of events does Islamabad Best Events specialize in?',
    a: 'We plan and execute a full range of events including weddings, Barat and Walima receptions, corporate conferences, product launches, birthday parties, anniversary celebrations, and private social gatherings in Islamabad.'
  },
  {
    q: 'Where is your event planning office located in Islamabad?',
    a: 'Our office is located at Office No 7, 2nd floor, Gull Plaza (near M Store), Markaz E-11/3, Islamabad, 44000, Pakistan.'
  },
  {
    q: 'What are your operational and booking hours?',
    a: 'Islamabad Best Events operates 24 hours a day, 7 days a week, allowing clients to consult with our event specialists at any time for urgent or scheduled event preparations.'
  },
  {
    q: 'How can I request a quote or consult on an upcoming event?',
    a: 'You can reach us directly by calling +92 322 2077222, visiting our E-11 Markaz office, or submitting an event inquiry using our online contact form.'
  },
  {
    q: 'Do you offer full-service event management including catering and decor?',
    a: 'Yes, we provide end-to-end event management including venue staging, custom floral decor, sound & lighting, hospitality coordination, and catering logistics.'
  }
]

// Google Maps Embed URL safely built
const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  const query = encodeURIComponent(businessAddress.value || `${businessTitle.value}, Islamabad`)
  return `https://maps.google.com/maps?q=${query}&z=16&output=embed`
})

// Map directions URL
const directionsUrl = computed(() => {
  if (gmapsLink.value) return gmapsLink.value
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latitude.value},${longitude.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value || businessTitle.value)}`
})

// Lifecycle and Event Listeners
onMounted(() => {
  isMounted.value = true
  const date = new Date()
  currentDayName.value = date.toLocaleDateString('en-US', { weekday: 'Long' })

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
  onUnmounted(() => {
    window.removeEventListener('keydown', handleKeyDown)
  })
})

// SEO & Structured Data setup
const metaTitle = `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`
const metaDescription = `Islamabad Best Events is a premier 24/7 event planner in ${businessBorough.value}, ${businessCity.value}. Weddings, corporate galas, stage decor & full event management.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

// Mandatory Open Graph Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Integration
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'EventVenue',
    name: businessTitle.value,
    image: thumbnailSrc.value || undefined,
    telephone: businessPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Office No 7 2nd floor, Gull Plaza, near M Store',
      addressLocality: businessCity.value,
      postalCode: businessZip.value || '44000',
      addressCountry: businessCountry.value
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900"
    style="
      --brand: #d97706;
      --brand-dark: #b45309;
      --brand-soft: #fffbeb;
      --brand-ink: #92400e;
    "
  >
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white font-semibold rounded-lg shadow-lg outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-slate-900 text-amber-300 text-xs sm:text-sm py-2 px-4 text-center font-medium flex items-center justify-center gap-2">
      <UIcon name="i-lucide-clock" class="size-4 shrink-0" aria-hidden="true" />
      <span>Available 24/7 for Event Consultations & Bookings in Islamabad & Rawalpindi</span>
    </div>

    <!-- Header & Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group focus-visible:outline-2 focus-visible:outline-(--brand) rounded-lg p-1">
          <div class="size-10 rounded-xl bg-linear-to-br from-amber-500 to-amber-700 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
          </div>
          <div>
            <span class="block text-lg font-bold tracking-tight text-slate-900 leading-none">
              {{ businessTitle }}
            </span>
            <span class="text-xs font-medium text-amber-700 tracking-wide uppercase mt-1 block">
              {{ businessCategory }} • {{ businessBorough }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-1" aria-label="Main Navigation">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-dark) hover:bg-slate-100/80 rounded-md transition-colors focus-visible:outline-2 focus-visible:outline-(--brand)"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- Header CTA Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="businessPhone"
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 text-sm font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors focus-visible:outline-2 focus-visible:outline-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-600" aria-hidden="true" />
            <span>{{ businessPhone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-sm transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          >
            <span>Plan Event</span>
            <UIcon name="i-lucide-chevron-right" class="size-4" aria-hidden="true" />
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2"
      >
        <a
          v-for="item in navItems"
          :key="item.href"
          :href="item.href"
          class="block px-3 py-2.5 text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-900 rounded-lg transition-colors"
          @click="closeMobileMenu"
        >
          {{ item.label }}
        </a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="businessPhone"
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 text-base font-semibold text-slate-800 bg-slate-100 rounded-lg"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 text-amber-600" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
          <a
            href="#contact"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-sm"
            @click="closeMobileMenu"
          >
            <span>Book Consultation</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-amber-50/50 via-slate-50 to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-amber-100/80 border border-amber-200/80 text-amber-900 text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-star" class="size-4 text-amber-600 fill-amber-500" aria-hidden="true" />
                <span>Islamabad's 5-Star Rated Event Planner</span>
                <span class="text-amber-400">•</span>
                <span class="font-normal text-amber-800">E-11 Markaz</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.12]">
                Crafting Unforgettable Events in <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-700 via-amber-600 to-amber-800">Islamabad</span>
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                From luxury weddings and grand receptions to high-impact corporate galas and private celebrations. Operating 24 hours a day to bring your dream event to life with flawless design and effortless coordination.
              </p>

              <!-- Hero Rating Badges & Highlights -->
              <div class="flex flex-wrap items-center gap-4 py-2 border-y border-slate-200/70">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-500" aria-label="5 out of 5 stars">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-slate-900 text-base">5.0</span>
                  <span class="text-slate-500 text-sm">({{ reviewCount }} Google Review)</span>
                </div>
                <div class="hidden sm:block text-slate-300">|</div>
                <div class="flex items-center gap-2 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-clock" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>24/7 Full Event Service</span>
                </div>
              </div>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-lg shadow-amber-600/20 hover:shadow-amber-600/30 transition-all focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" aria-hidden="true" />
                  <span>Request Event Consultation</span>
                </a>
                <a
                  v-if="businessPhone"
                  :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 text-base font-bold text-slate-800 bg-white hover:bg-slate-100 border border-slate-300/80 rounded-xl shadow-xs transition-colors focus-visible:outline-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-600" aria-hidden="true" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>
            </div>

            <!-- Right Visual Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative Backdrop -->
                <div class="absolute -inset-2 bg-gradient-to-tr from-amber-500 to-amber-200 rounded-3xl blur-lg opacity-30 transform rotate-1"></div>
                
                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-slate-200/80">
                  <div class="aspect-4/3 rounded-2xl overflow-hidden bg-slate-100 relative">
                    <img
                      v-if="thumbnailSrc && !isImageError"
                      :src="thumbnailSrc"
                      :alt="`${businessTitle} venue setup in Islamabad`"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError"
                    />
                    <!-- Fallback SVG Illustration when thumbnail fails or unavailable -->
                    <div v-else class="w-full h-full min-h-[280px] bg-gradient-to-br from-amber-700 via-amber-800 to-slate-900 text-white p-8 flex flex-col justify-between">
                      <div class="flex items-center justify-between">
                        <UBadge color="neutral" variant="soft" class="font-medium">
                          Islamabad Best Events
                        </UBadge>
                        <UIcon name="i-lucide-sparkles" class="size-8 text-amber-300" aria-hidden="true" />
                      </div>
                      <div class="space-y-2">
                        <p class="text-xs uppercase tracking-widest text-amber-300 font-bold">Premier Event Planning</p>
                        <h3 class="text-2xl font-bold leading-snug">Weddings • Galas • Corporate Functions</h3>
                      </div>
                      <div class="pt-4 border-t border-white/20 text-xs text-amber-100 flex items-center justify-between">
                        <span>Markaz E-11, Islamabad</span>
                        <span>Open 24/7</span>
                      </div>
                    </div>
                  </div>

                  <!-- Quick Stats Overlay Badge -->
                  <div class="mt-3 p-4 bg-amber-50/90 rounded-xl border border-amber-200/60 flex items-center justify-between text-xs sm:text-sm">
                    <div class="flex items-center gap-2 text-amber-950 font-semibold">
                      <UIcon name="i-lucide-map-pin" class="size-4 text-amber-600 shrink-0" aria-hidden="true" />
                      <span>E-11 Markaz, Gull Plaza, Islamabad</span>
                    </div>
                    <UBadge color="warning" variant="solid" size="xs">Verified</UBadge>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section id="highlights" class="scroll-mt-24 bg-slate-900 text-white py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-800/60 border border-slate-700/50">
              <p class="text-3xl font-extrabold text-amber-400">5.0 ★</p>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Customer Rating</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-800/60 border border-slate-700/50">
              <p class="text-3xl font-extrabold text-amber-400">24 / 7</p>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Always Open</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-800/60 border border-slate-700/50">
              <p class="text-3xl font-extrabold text-amber-400">E-11</p>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Markaz, Islamabad</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-800/60 border border-slate-700/50">
              <p class="text-3xl font-extrabold text-amber-400">Full</p>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Event Coordination</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-700 font-bold text-sm tracking-wider uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
                <span>About Our Agency</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Your Trusted Event Planning Partner in Islamabad
              </h2>
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                Located in Gull Plaza, Markaz E-11/3, Islamabad Best Events provides professional event management, creative venue styling, and detailed coordination for all social and corporate occasions across Islamabad and Rawalpindi.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Whether you are organizing an intimate family function or a magnificent wedding marquee setup, our dedicated team operates around the clock to handle every detail—from floral decor and lighting to staging and vendor logistics.
              </p>

              <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm font-semibold text-slate-800">Continuous 24/7 Availability</span>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm font-semibold text-slate-800">Prime E-11 Markaz Office</span>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm font-semibold text-slate-800">Comprehensive Event Decor</span>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm font-semibold text-slate-800">Customized Themes & Budgets</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-amber-50 to-slate-100 p-8 rounded-3xl border border-amber-200/60 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-amber-200/80 pb-3">
                  Business Directory Details
                </h3>

                <dl class="space-y-4 text-sm">
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-200/60">
                    <dt class="font-medium text-slate-500">Business Name</dt>
                    <dd class="font-semibold text-slate-900 mt-1 sm:mt-0">{{ businessTitle }}</dd>
                  </div>
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-200/60">
                    <dt class="font-medium text-slate-500">Category</dt>
                    <dd class="font-semibold text-amber-700 mt-1 sm:mt-0">{{ businessCategory }}</dd>
                  </div>
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-200/60">
                    <dt class="font-medium text-slate-500">Office Location</dt>
                    <dd class="font-semibold text-slate-900 text-right mt-1 sm:mt-0 max-w-xs">
                      Office 7, 2nd Floor, Gull Plaza, Markaz E-11/3, Islamabad
                    </dd>
                  </div>
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-200/60">
                    <dt class="font-medium text-slate-500">Working Hours</dt>
                    <dd class="font-semibold text-slate-900 mt-1 sm:mt-0">Open 24 Hours (Mon - Sun)</dd>
                  </div>
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2">
                    <dt class="font-medium text-slate-500">Direct Phone</dt>
                    <dd class="font-semibold text-amber-800 mt-1 sm:mt-0">
                      <a :href="`tel:${businessPhone?.replace(/\s+/g, '')}`" class="hover:underline">
                        {{ businessPhone }}
                      </a>
                    </dd>
                  </div>
                </dl>

                <div class="pt-2">
                  <a
                    href="#contact"
                    class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 text-sm font-bold text-white bg-slate-900 hover:bg-slate-800 rounded-xl transition-colors"
                  >
                    <span>Contact Event Specialist</span>
                    <UIcon name="i-lucide-chevron-right" class="size-4" aria-hidden="true" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
              What We Offer
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Event Planning Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg text-pretty">
              Tailored event management solutions designed to ensure your special occasion runs seamlessly from start to finish.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-amber-100 text-amber-800 flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-1.5 text-sm font-bold text-amber-700 hover:text-amber-900 group"
                >
                  <span>Inquire for this service</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4 group-hover:translate-x-0.5 transition-transform" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
              Our Value Commitment
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Clients Choose Islamabad Best Events
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Verified features and attributes supported by client feedback and operational excellence.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-amber-50/60 border border-amber-200/60 space-y-3">
              <div class="size-10 rounded-lg bg-amber-600 text-white flex items-center justify-center font-bold text-lg">
                1
              </div>
              <h3 class="text-lg font-bold text-slate-900">24/7 Uninterrupted Service</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Event emergencies or late-night planning updates? Our team operates 24 hours daily to assist you whenever you need us.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-amber-50/60 border border-amber-200/60 space-y-3">
              <div class="size-10 rounded-lg bg-amber-600 text-white flex items-center justify-center font-bold text-lg">
                2
              </div>
              <h3 class="text-lg font-bold text-slate-900">5-Star Client Satisfaction</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Consistently rated 5.0 stars by our clients for reliability, high-quality event setups, and smooth execution in Islamabad.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-amber-50/60 border border-amber-200/60 space-y-3">
              <div class="size-10 rounded-lg bg-amber-600 text-white flex items-center justify-center font-bold text-lg">
                3
              </div>
              <h3 class="text-lg font-bold text-slate-900">Central E-11 Markaz Office</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Conveniently accessible office in Gull Plaza near M Store, making in-person consultations straightforward and accessible.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION -->
      <section class="bg-gradient-to-r from-slate-900 via-amber-950 to-slate-900 text-white py-16">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to Plan an Extraordinary Event in Islamabad?
          </h2>
          <p class="text-amber-200 text-base sm:text-lg max-w-2xl mx-auto">
            Get in touch with our event management team today for custom themes, venue setups, and complete event coordination.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a
              href="#contact"
              class="w-full sm:w-auto px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl shadow-lg transition-colors"
            >
              Start Planning Now
            </a>
            <a
              v-if="businessPhone"
              :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
              class="w-full sm:w-auto px-8 py-4 bg-slate-800 hover:bg-slate-700 text-white font-bold rounded-xl border border-slate-700 transition-colors inline-flex items-center justify-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-amber-400" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
              Client Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews & Ratings
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400" aria-label="5 out of 5 stars">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-xl font-bold text-slate-900">5.0</span>
              <span class="text-slate-500">({{ reviewCount }} Verified Google Rating)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="max-w-3xl mx-auto">
            <div
              v-for="rev in processedReviews"
              :key="rev.id"
              class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-amber-100 text-amber-900 font-bold text-lg flex items-center justify-center border border-amber-200">
                    {{ rev.name.charAt(0) }}
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">{{ rev.name }}</h3>
                    <p class="text-xs text-slate-500">{{ rev.dateStr }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400" aria-label="5 stars rating">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
              </div>

              <p class="text-slate-700 text-base italic leading-relaxed">
                "Top quality service for event planning in Islamabad. Highly recommended!"
              </p>

              <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                <span class="inline-flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="size-3.5 text-emerald-600" aria-hidden="true" />
                  Verified Google Review
                </span>
                <a
                  v-if="gmapsLink"
                  :href="gmapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-amber-700 hover:underline inline-flex items-center gap-1"
                >
                  <span>View on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
                Business Schedule
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Operating Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                We are open 24 hours a day, 7 days a week to assist clients with event planning, site visits, and urgent party coordination in Islamabad.
              </p>
              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-sm flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                <div>
                  <span class="font-bold block">24/7 Support Available</span>
                  <span>Feel free to call or visit our office at any time during the week.</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-xs space-y-3">
                <h3 class="text-lg font-bold text-slate-900 pb-3 border-b border-slate-200">
                  Weekly Timings (Asia/Karachi Timezone)
                </h3>
                <div class="divide-y divide-slate-200/60">
                  <div
                    v-for="item in hoursList"
                    :key="item.day"
                    class="py-3 flex items-center justify-between text-sm px-2 rounded-lg transition-colors"
                    :class="{ 'bg-amber-100/80 font-bold text-amber-950': item.isToday }"
                  >
                    <span class="flex items-center gap-2">
                      <span :class="item.isToday ? 'text-amber-700 font-bold' : 'text-slate-700'">{{ item.day }}</span>
                      <UBadge v-if="item.isToday" color="warning" variant="solid" size="xs">Today</UBadge>
                    </span>
                    <span class="font-medium text-slate-900">{{ item.hours }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Office Location in Islamabad
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Visit our event setup office for personal consultation and marquee planning.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Address details -->
            <div class="lg:col-span-5 bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600" aria-hidden="true" />
                    <span>Complete Address</span>
                  </h3>
                  <p class="text-slate-700 text-base leading-relaxed pl-7">
                    {{ businessAddress }}
                  </p>
                </div>

                <div class="space-y-2 pl-7 text-sm text-slate-600">
                  <p><strong class="text-slate-900">Borough:</strong> {{ businessBorough }}</p>
                  <p><strong class="text-slate-900">City:</strong> {{ businessCity }}, {{ businessZip }}</p>
                  <p><strong class="text-slate-900">Country:</strong> {{ businessCountry }}</p>
                  <p v-if="b?.plus_code"><strong class="text-slate-900">Plus Code:</strong> {{ b.plus_code }}</p>
                </div>

                <div v-if="businessPhone" class="pt-4 border-t border-slate-100 space-y-2">
                  <h4 class="font-bold text-slate-900 text-sm">Direct Phone Inquiry</h4>
                  <a
                    :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
                    class="inline-flex items-center gap-2 text-lg font-bold text-amber-700 hover:text-amber-900"
                  >
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    <span>{{ businessPhone }}</span>
                  </a>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-100">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 text-sm font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 bg-slate-200 rounded-2xl overflow-hidden border border-slate-300 min-h-[350px]">
              <iframe
                title="Islamabad Best Events Google Maps Location"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border: 0; min-height: 350px;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-4">
            <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-700 bg-amber-100/80 px-3 py-1 rounded-full">
              Common Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Everything you need to know about booking and planning your event with us.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 rounded-xl p-6 border border-slate-200/80 text-left transition-colors [&[open]]:bg-amber-50/50 [&[open]]:border-amber-200"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base cursor-pointer list-none focus-visible:outline-2 focus-visible:outline-(--brand) rounded-md">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-4" aria-hidden="true" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-400 bg-amber-950/80 border border-amber-800/80 px-3 py-1 rounded-full">
                  Get In Touch
                </span>
                <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
                  Plan Your Next Event With Us
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  Send us your event details or questions. Our event coordinators are available 24 hours a day to assist you.
                </p>
              </div>

              <div class="space-y-6 text-sm text-slate-300">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-900/50 text-amber-400 flex items-center justify-center shrink-0 border border-amber-800">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <strong class="block text-white font-semibold">Phone Contact</strong>
                    <a :href="`tel:${businessPhone?.replace(/\s+/g, '')}`" class="text-amber-300 hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-900/50 text-amber-400 flex items-center justify-center shrink-0 border border-amber-800">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <strong class="block text-white font-semibold">Office Address</strong>
                    <p class="text-slate-300 leading-snug">
                      Office No 7 2nd floor, Gull Plaza, near M Store, Markaz E-11/3, Islamabad, Pakistan
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-900/50 text-amber-400 flex items-center justify-center shrink-0 border border-amber-800">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <strong class="block text-white font-semibold">Service Hours</strong>
                    <p class="text-slate-300">Open 24 Hours Daily (Monday – Sunday)</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-800 rounded-3xl p-6 sm:p-10 border border-slate-700 shadow-xl space-y-6">
                <div>
                  <h3 class="text-2xl font-bold text-white">Send an Event Inquiry</h3>
                  <p class="text-slate-400 text-sm mt-1">
                    Fill out the form below. Submitting will prepare an email directly in your email client.
                  </p>
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Leave this empty</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <!-- Name Input -->
                    <div class="space-y-2">
                      <label for="form-name" class="block text-sm font-medium text-slate-200">
                        Your Name <span class="text-amber-400">*</span>
                      </label>
                      <input
                        id="form-name"
                        v-model="formState.name"
                        type="text"
                        name="name"
                        autocomplete="name"
                        required
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white placeholder-slate-500 text-sm focus:border-amber-500 focus:ring-2 focus:ring-amber-500/20 outline-hidden transition-all"
                        :aria-invalid="!!formErrors.name"
                        :aria-describedby="formErrors.name ? 'name-error' : undefined"
                        placeholder="e.g. Ali Ahmed"
                      />
                      <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-400 font-medium">
                        {{ formErrors.name }}
                      </p>
                    </div>

                    <!-- Email Input -->
                    <div class="space-y-2">
                      <label for="form-email" class="block text-sm font-medium text-slate-200">
                        Email Address <span class="text-amber-400">*</span>
                      </label>
                      <input
                        id="form-email"
                        v-model="formState.email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        required
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white placeholder-slate-500 text-sm focus:border-amber-500 focus:ring-2 focus:ring-amber-500/20 outline-hidden transition-all"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        placeholder="name@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-400 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>
                  </div>

                  <!-- Phone Input -->
                  <div class="space-y-2">
                    <label for="form-phone" class="block text-sm font-medium text-slate-200">
                      Phone / WhatsApp Number <span class="text-slate-400 text-xs">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white placeholder-slate-500 text-sm focus:border-amber-500 focus:ring-2 focus:ring-amber-500/20 outline-hidden transition-all"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div class="space-y-2">
                    <label for="form-message" class="block text-sm font-medium text-slate-200">
                      Event Details & Requirements <span class="text-amber-400">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white placeholder-slate-500 text-sm focus:border-amber-500 focus:ring-2 focus:ring-amber-500/20 outline-hidden transition-all"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please specify event type, estimated guest count, preferred dates, or stage decor ideas..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-400 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Explanatory note -->
                  <p class="text-xs text-slate-400">
                    Note: Submitting this form opens your device's email application with your details pre-filled to send.
                  </p>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full h-12 inline-flex items-center justify-center gap-2 px-6 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 rounded-xl shadow-md transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-500"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-sparkles" class="size-5 animate-spin" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-mail" class="size-5" aria-hidden="true" />
                    <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Prepare Email Inquiry' }}</span>
                  </button>

                  <!-- Status Feedback Banner -->
                  <div
                    v-if="formFeedback"
                    role="status"
                    aria-live="polite"
                    class="p-4 rounded-xl text-sm font-medium"
                    :class="{
                      'bg-emerald-950/80 text-emerald-200 border border-emerald-800': formStatus === 'success',
                      'bg-rose-950/80 text-rose-200 border border-rose-800': formStatus === 'error'
                    }"
                  >
                    {{ formFeedback }}
                  </div>
                </form>
              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12 pb-24 md:pb-12 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Title -->
          <div class="space-y-3">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-sparkles" class="size-5 text-amber-500" aria-hidden="true" />
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Leading event planner in E-11 Markaz, Islamabad. Managing weddings, corporate events, and social gatherings 24 hours daily.
            </p>
          </div>

          <!-- Col 2: Navigation Anchors -->
          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider font-bold text-slate-200">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li v-for="item in navItems" :key="item.href">
                <a :href="item.href" class="hover:text-amber-400 transition-colors">
                  {{ item.label }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider font-bold text-slate-200">Working Hours</h4>
            <p class="text-xs text-slate-300">Open 24 Hours / 7 Days a week</p>
            <p class="text-xs text-slate-400">Timezone: Asia/Karachi</p>
          </div>

          <!-- Col 4: Contact & Maps -->
          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider font-bold text-slate-200">Contact Details</h4>
            <p class="text-xs text-slate-300" v-if="businessPhone">
              Phone: <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-amber-400 hover:underline">{{ businessPhone }}</a>
            </p>
            <p class="text-xs text-slate-400 leading-snug">
              {{ businessAddress }}
            </p>
            <a
              v-if="gmapsLink"
              :href="gmapsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1 text-xs text-amber-400 hover:underline pt-1"
            >
              <span>View on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">Islamabad, Pakistan • 24/7 Event Management</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="businessPhone"
          :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
          class="flex items-center justify-center gap-2 py-3 px-4 bg-slate-900 text-white font-bold text-sm rounded-xl shadow-xs active:scale-98 transition-transform"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 bg-(--brand) text-white font-bold text-sm rounded-xl shadow-xs active:scale-98 transition-transform"
        >
          <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
          <span>Plan Event</span>
        </a>
      </div>
    </div>
  </div>
</template>
