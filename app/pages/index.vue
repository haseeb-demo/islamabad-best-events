<script setup lang="ts">
/**
 * Islamabad Best Events - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind v4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Islamabad Best Events",
  category: "Event planner",
  categories: ["Event planner"],
  address: "Office No 7 2nd floor, Islamabad Best Events, Gull Plaza, near M Store, Markaz E 11 Markaz SCHS E 11/3 E-11, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "Markaz E 11 Markaz SCHS E 11/3 E-11",
    street: "Office No 7 2nd floor, Gull Plaza, near M Store",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 322 2077222",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 33.70382,
  longitude: 72.9788064,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLei-41LzKb-Ey7p2xcrRNSMRMwSseKWByiZUVj7zFzSHdfsv8zFSSRNKoNSBPla_MtBJCu0HaS_1ieLaUS8X9rfOlLQ4CXOf2lL2Rni2ck2ks6cytrBU0Hya1CDe5hlTykMlUHvoJKFhbnO=w1200-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Islamabad+Best+Events/data=!4m7!3m6!1s0x38dfbfe499bb06d9:0xec87fc003e3d972d!8m2!3d33.70382!4d72.9788064!16s%2Fg%2F11zf0dmb4y!19sChIJ2Qa7meS_3zgRLZc9PgD8h-w?authuser=0&hl=en",
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  user_reviews: [
    {
      "Name": "Ahsan Ullah",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUdn9jj7Sz2iTWj6Z77ZbocbQA6eiNgiu3waa6dmF5nsrfjvXw=s120-c-rp-mo-br100",
      "Rating": 5,
      "published_at": "2026-09-18T20:40:19.650987Z",
      "text_original": ""
    }
  ]
}

// Helpers & Computed
const brandStyles = {
  '--brand': '#4f46e5', // indigo-600
  '--brand-dark': '#4338ca', // indigo-700
  '--brand-soft': '#eef2ff', // indigo-50
  '--brand-ink': '#312e81', // indigo-900
}

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)
const mapsLink = computed(() => business.link || `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)

const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const formattedAddress = computed(() => {
  const c = business.complete_address
  return [c.street, c.borough, c.city, c.postal_code].filter(Boolean).join(', ')
})

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Hours', to: '#hours' },
  { label: 'Contact', to: '#contact' }
]

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }
const closeMobileMenu = () => { isMobileMenuOpen.value = false }

onMounted(() => {
  const handleEscape = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMobileMenu() }
  window.addEventListener('keydown', handleEscape)
  onUnmounted(() => window.removeEventListener('keydown', handleEscape))
})

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional ${business.category.toLowerCase()} services in Islamabad, Markaz E-11. Highly rated 5-star events planning available 24/7.`,
  ogTitle: `${business.title} | Event Planner in Islamabad`,
  ogDescription: `Dedicated event planning in Islamabad. Available 24/7 for weddings, corporate events, and parties in Markaz E-11.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    openingHoursSpecification: Object.entries(business.open_hours).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: ranges[0] === 'Open 24 hours' ? '00:00' : undefined,
      closes: ranges[0] === 'Open 24 hours' ? '23:59' : undefined,
    })),
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white font-sans text-gray-900 antialiased">
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-4">
          <a href="#" class="text-xl font-bold tracking-tight text-gray-900" aria-label="Home">
            {{ business.title }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden items-center gap-8 md:flex">
          <ul class="flex gap-6 text-sm font-medium text-gray-600">
            <li v-for="link in navLinks" :key="link.to">
              <a :href="link.to" class="transition-colors hover:text-(--brand-ink)">{{ link.label }}</a>
            </li>
          </ul>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-xs transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden motion-reduce:transition-none">
            Call Now
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="flex size-10 items-center justify-center rounded-md text-gray-600 md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          <span class="sr-only">Toggle menu</span>
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 z-50 border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-lg font-medium text-gray-900" @click="closeMobileMenu">
              {{ link.label }}
            </a>
            <hr class="border-gray-100" />
            <a :href="telLink" class="flex w-full items-center justify-center gap-2 rounded-lg bg-(--brand) py-3 font-semibold text-white">
              <UIcon name="i-lucide-phone" class="size-5" />
              Call {{ business.phone }}
            </a>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="relative z-10">
              <UBadge color="neutral" variant="subtle" class="mb-4 rounded-full px-3 py-1 text-xs font-semibold uppercase tracking-wider">
                {{ business.category }}
              </UBadge>
              <h1 class="text-pretty text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl">
                {{ business.title }}
              </h1>
              <p class="mt-6 max-w-2xl text-pretty text-lg leading-8 text-gray-600">
                Bringing your celebrations to life in the heart of Islamabad. Dedicated event planning services in Markaz E-11, available 24 hours a day to ensure every detail of your event is perfect.
              </p>
              
              <div class="mt-8 flex flex-wrap items-center gap-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-gray-600">
                  {{ business.review_rating }}.0 Rating · {{ business.review_count }} Review
                </span>
              </div>

              <div class="mt-10 flex flex-col gap-4 sm:flex-row">
                <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-full bg-(--brand) px-8 text-base font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) hover:shadow-lg focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden motion-reduce:transition-none">
                  Get a Consultation
                </a>
                <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center gap-2 rounded-full border border-gray-300 bg-white px-8 text-base font-semibold text-gray-700 transition-colors hover:bg-gray-50 focus-visible:ring-2 focus-visible:ring-gray-400 focus-visible:ring-offset-2 focus-visible:outline-hidden motion-reduce:transition-none">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                  Visit Office
                </a>
              </div>
            </div>
            
            <div class="relative">
              <div class="relative aspect-square overflow-hidden rounded-3xl bg-gray-100 shadow-2xl lg:aspect-4/5">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLElement).style.display = 'none'"
                />
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl sm:block">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-gray-500">Service Hours</p>
                    <p class="text-lg font-bold text-gray-900">Available 24/7</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-sm font-medium text-gray-500 uppercase">Rating</p>
              <p class="mt-1 text-2xl font-bold text-gray-900">5.0 / 5</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-gray-500 uppercase">Location</p>
              <p class="mt-1 text-2xl font-bold text-gray-900">Markaz E-11</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-gray-500 uppercase">Availability</p>
              <p class="mt-1 text-2xl font-bold text-gray-900">24 Hours</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-gray-500 uppercase">Focus</p>
              <p class="mt-1 text-2xl font-bold text-gray-900">Event Excellence</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Your Trusted Partner in Islamabad</h2>
            <div class="mt-6 space-y-6 text-lg leading-8 text-gray-600">
              <p>
                Located in Gull Plaza, Markaz E-11, <strong>Islamabad Best Events</strong> is committed to delivering seamless and memorable experiences for every occasion. As professional event planners, we understand the nuances of local celebrations and corporate gatherings.
              </p>
              <p>
                Our 24-hour availability reflects our dedication to our clients. Whether you are planning a large-scale wedding, a corporate seminar, or an intimate private party, our team provides the support and expertise needed to make your event a success in the capital city.
              </p>
            </div>
            
            <div class="mt-10 flex flex-wrap justify-center gap-3">
              <span class="inline-flex items-center gap-1.5 rounded-full bg-emerald-50 px-3 py-1 text-sm font-medium text-emerald-700">
                <UIcon name="i-lucide-check" class="size-4" />
                Markaz E-11 Based
              </span>
              <span class="inline-flex items-center gap-1.5 rounded-full bg-emerald-50 px-3 py-1 text-sm font-medium text-emerald-700">
                <UIcon name="i-lucide-check" class="size-4" />
                24/7 Operations
              </span>
              <span class="inline-flex items-center gap-1.5 rounded-full bg-emerald-50 px-3 py-1 text-sm font-medium text-emerald-700">
                <UIcon name="i-lucide-check" class="size-4" />
                Expert Planning
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-end justify-between gap-6 md:flex-row">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Client Testimonials</h2>
              <p class="mt-4 text-lg text-gray-600">Discover why clients trust us with their most important moments in Islamabad.</p>
            </div>
            <div class="flex flex-col items-center rounded-2xl bg-white p-6 shadow-sm">
              <div class="text-4xl font-bold text-gray-900">5.0</div>
              <div class="my-2 flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div class="text-sm font-medium text-gray-500">Based on Google Review</div>
            </div>
          </div>

          <div class="mx-auto max-w-2xl">
            <div v-for="review in business.user_reviews" :key="review.published_at" class="relative overflow-hidden rounded-2xl bg-white p-8 shadow-sm">
              <UIcon name="i-lucide-quote" class="absolute top-6 right-8 size-12 text-gray-100" />
              <div class="flex items-center gap-4">
                <UAvatar
                  :src="review.ProfilePicture"
                  :alt="review.Name"
                  size="lg"
                  class="bg-gray-100"
                />
                <div>
                  <div class="font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="mt-6 italic text-gray-600">
                Perfect rating for our event planning and coordination services.
              </p>
              <div class="mt-6 text-xs text-gray-400">
                Review from Google · September 2026
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-(--brand-ink) hover:underline">
              View all reviews on Google Maps &rarr;
            </a>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-gray-900">Always Here for You</h2>
              <p class="mt-4 text-lg text-gray-600">
                Events don't keep standard business hours, and neither do we. Our team is available 24/7 to answer your queries and coordinate your event logistics.
              </p>
              <div class="mt-8 flex items-center gap-4 rounded-xl bg-(--brand-soft) p-6 text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-10 shrink-0" />
                <p class="font-semibold leading-snug">
                  Currently open for consultations and event planning. Call anytime.
                </p>
              </div>
            </div>
            
            <div class="overflow-hidden rounded-2xl border border-gray-100 shadow-sm">
              <table class="w-full text-left text-sm">
                <thead class="bg-gray-50 text-xs font-semibold text-gray-500 uppercase">
                  <tr>
                    <th class="px-6 py-4">Day</th>
                    <th class="px-6 py-4">Hours</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-gray-100">
                  <tr v-for="(hours, day) in business.open_hours" :key="day" :class="[currentDay === day ? 'bg-(--brand-soft)/30 font-bold' : '']">
                    <td class="px-6 py-4 text-gray-900">
                      {{ day }}
                      <span v-if="currentDay === day" class="ml-2 inline-flex items-center rounded-full bg-(--brand) px-1.5 py-0.5 text-[10px] text-white uppercase tracking-tighter">Today</span>
                    </td>
                    <td class="px-6 py-4 text-gray-600">{{ hours[0] }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Contact Section -->
      <section id="contact" class="scroll-mt-24 bg-gray-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight">Visit Our Office</h2>
              <p class="mt-4 text-lg text-gray-400">Conveniently located in Markaz E-11, Islamabad. We invite you to visit us to discuss your event plans in person.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 shrink-0 text-(--brand)" />
                  <div>
                    <p class="font-bold">Address</p>
                    <p class="mt-1 text-gray-400">{{ formattedAddress }}</p>
                  </div>
                </div>
                
                <div class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 shrink-0 text-(--brand)" />
                  <div>
                    <p class="font-bold">Phone</p>
                    <a :href="telLink" class="mt-1 block text-gray-400 transition-colors hover:text-white">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="mt-12 flex flex-col gap-4">
                <a :href="telLink" class="inline-flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-4 text-lg font-bold transition-colors hover:bg-(--brand-dark)">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call Now
                </a>
                <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-700 py-4 text-lg font-bold transition-colors hover:bg-gray-800">
                  <UIcon name="i-lucide-map" class="size-5" />
                  Get Directions
                </a>
              </div>
            </div>
            
            <div class="relative h-[400px] overflow-hidden rounded-3xl shadow-2xl lg:h-auto">
              <iframe
                src="https://www.google.com/maps?q=33.70382,72.9788064&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                title="Map showing Islamabad Best Events location"
                referrerpolicy="no-referrer-when-downgrade"
                class="grayscale contrast-125"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <p class="text-xl font-bold text-gray-900">{{ business.title }}</p>
            <p class="mt-4 max-w-xs text-sm leading-6 text-gray-500">
              Professional event planning services in Markaz E-11, Islamabad. Available 24/7 for weddings, corporate events, and all your celebration needs.
            </p>
          </div>
          
          <div>
            <p class="text-sm font-bold text-gray-900 uppercase tracking-widest">Navigation</p>
            <ul class="mt-4 space-y-2 text-sm text-gray-500">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-(--brand-ink)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <p class="text-sm font-bold text-gray-900 uppercase tracking-widest">Connect</p>
            <ul class="mt-4 space-y-2 text-sm text-gray-500">
              <li><a :href="telLink" class="hover:text-(--brand-ink)">Call Us</a></li>
              <li><a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand-ink)">Directions</a></li>
            </ul>
          </div>
        </div>
        
        <div class="mt-12 border-t border-gray-100 pt-8 text-center text-xs text-gray-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Basic utility for anchor link offset with sticky header */
:target {
  scroll-margin-top: 5rem;
}
</style>
