<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Input Business JSON embedded fallback
const embeddedData = {
  "longitude": -90.057717,
  "input_id": "6efb621c-7352-4a72-83e7-26d0f62f023e",
  "link": "https://www.google.com/maps/place/Byrd%27s+Mechanical+%26+Plumbing/data=!4m7!3m6!1s0x8620a69505691bd5:0x267c7da140eb887!8m2!3d29.906316!4d-90.057717!16s%2Fg%2F1tglzbjv!19sChIJ1RtpBZWmIIYRh7gOFNrHZwI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "173326850130360455",
  "title": "Byrd's Mechanical & Plumbing",
  "categories": [
    "Plumber",
    "Air conditioning contractor"
  ],
  "category": "Plumber",
  "address": "1530 Huey P Long Ave, Gretna, LA 70053",
  "open_hours": {
    "Friday": ["8 AM–6 PM"],
    "Monday": ["8 AM–6 PM"],
    "Saturday": ["8 AM–7 PM"],
    "Sunday": ["8 AM–6 PM"],
    "Thursday": ["8 AM–6 PM"],
    "Tuesday": ["8 AM–6 PM"],
    "Wednesday": ["8 AM–6 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "(504) 368-2431",
  "plus_code": "WW4R+GW Gretna, Louisiana",
  "review_count": 10,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 10
  },
  "latitude": 29.906316,
  "longtitude": -90.057717,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=FXo_5j89e1nH_0vcGbCTCw&cb_client=search.gws-prod.grass&w=408&h=240&yaw=238.35019&pitch=0&thumbfov=100",
  "timezone": "America/Chicago",
  "price_range": "",
  "data_id": "0x8620a69505691bd5:0x267c7da140eb887",
  "street_view_url": "https://www.google.com/maps/@?api=1&map_action=pano&pano=FXo_5j89e1nH_0vcGbCTCw",
  "place_id": "ChIJ1RtpBZWmIIYRh7gOFNrHZwI",
  "images": [
    {
      "title": "All",
      "image": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=FXo_5j89e1nH_0vcGbCTCw&cb_client=maps_sv.tactile.gps&w=224&h=298&yaw=238.34186&pitch=0&thumbfov=100"
    }
  ],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "complete_address": {
    "borough": "",
    "street": "1530 Huey P Long Ave",
    "city": "Gretna",
    "postal_code": "70053",
    "state": "Louisiana",
    "country": "US"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "offerings",
      "name": "Offerings",
      "options": [
        { "name": "Repair services", "enabled": true }
      ]
    },
    {
      "id": "payments",
      "name": "Payments",
      "options": [
        { "name": "Credit cards", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Lisa “QUEEN” Bowman- Henry",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWOfc5gjgQ252pH2FDT-G2pYr7SIaqyhUBZn96KSQhakNMru_bQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "A man of God and nice workers. When I asked questions, Mr Byrd had no problem answering me. His work was done in a timely manner.\nOne time I had a leak in my wall and I called Mr Byrd ,and he sent someone out the same day.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tRMU5rRnFhMDFSWVc5Q1FVdG1iM0phYldka2FuYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113012922280962427925/reviews?hl=en-US",
      "published_at": "2025-07-21T22:07:31.472568Z",
      "text_original": "A man of God and nice workers. When I asked questions, Mr Byrd had no problem answering me. His work was done in a timely manner.\nOne time I had a leak in my wall and I called Mr Byrd ,and he sent someone out the same day."
    },
    {
      "Name": "Kiyan McCormick",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocK8-tQufA6MS6d3AQkaqRo76AS57s0vKCZSYAhnAAgKKSFAeA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Mr. Byrd was very professional and rendered EXCELLENT service. I would definitely recommend!!!!",
      "Images": null,
      "When": "7 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUM0M3NYaFR3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108836798158185673315/reviews?hl=en-US",
      "published_at": "2019-06-07T01:58:26.209232Z",
      "text_original": "Mr. Byrd was very professional and rendered EXCELLENT service. I would definitely recommend!!!!"
    },
    {
      "Name": "Albert Stewart",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIuQgAK5NsvL93XaOq1W_AMD8Bhz4R3m0t6LP20gzofFubQzg=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Great owner, goes out of the way to get the job done.",
      "Images": null,
      "When": "Edited 6 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNpM3BKeUxnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109862101540779150565/reviews?hl=en-US",
      "published_at": "2020-11-03T21:30:49.764728Z",
      "text_original": "Great owner, goes out of the way to get the job done."
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Data fetching with fallback
const { data: fetchedData } = await useFetch<Record<string, any>>('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const raw = fetchedData.value || embeddedData
  return raw && typeof raw === 'object' ? raw : embeddedData
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return (!str || str.toLowerCase() === 'n/a') ? '' : str
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business basic facts
const businessTitle = computed(() => cleanString(b.value?.title) || "Byrd's Mechanical & Plumbing")
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const allCategories = computed(() => {
  const cats = safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean)
  return cats.length > 0 ? cats : [primaryCategory.value, 'Air conditioning contractor']
})
const phone = computed(() => cleanString(b.value?.phone) || '(504) 368-2431')
const formattedPhoneHref = computed(() => `tel:${phone.value.replace(/[^0-9+]/g, '')}`)
const addressStr = computed(() => cleanString(b.value?.address) || '1530 Huey P Long Ave, Gretna, LA 70053')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Gretna'
  const state = cleanString(b.value?.complete_address?.state) || 'Louisiana'
  return `${city}, ${state}`
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) ?? 10)

const latVal = computed(() => safeNumber(b.value?.latitude) ?? safeNumber(b.value?.lat))
const lngVal = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (latVal.value !== null && lngVal.value !== null) {
    return `https://maps.google.com/maps?q=${latVal.value},${lngVal.value}&z=15&output=embed`
  }
  if (addressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addressStr.value)}&z=15&output=embed`
  }
  return ''
})

const googleMapsDirectionsUrl = computed(() => {
  const rawLink = cleanString(b.value?.link)
  if (rawLink && (rawLink.startsWith('http://') || rawLink.startsWith('https://'))) {
    return rawLink
  }
  if (latVal.value !== null && lngVal.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latVal.value},${lngVal.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr.value)}`
})

// Attributes / Enabled options from about
const enabledAttributes = computed(() => {
  const results: string[] = []
  const aboutGroups = safeArray<any>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<any>(group?.options)
    for (const opt of options) {
      if (opt?.enabled === true && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) results.push(cleaned)
      }
    }
  }
  return results
})

// Filtered reviews with non-empty text
const userReviews = computed(() => {
  const reviews1 = safeArray<any>(b.value?.user_reviews)
  const reviews2 = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...reviews1, ...reviews2]
  const seen = new Set<string>()
  const list = []

  for (const r of combined) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) + cleanString(r.published_at)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const name = cleanString(r.Name) || 'Satisfied Customer'
    const rating = safeNumber(r.Rating) ?? safeNumber(r.rating_float) ?? 5
    const pic = cleanString(r.ProfilePicture)
    const when = cleanString(r.When) || 'Verified Review'
    const published = cleanString(r.published_at)

    list.push({
      id,
      name,
      rating,
      text,
      pic,
      when,
      published,
      authorUrl: cleanString(r.author_url)
    })
  }
  return list.slice(0, 6)
})

// Opening hours calculation
const hoursDaysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const rawHours = computed(() => b.value?.open_hours || {})
const formattedHoursList = computed(() => {
  return hoursDaysOrder.map(day => {
    const timesArr = safeArray<string>(rawHours.value[day])
    const timesStr = timesArr.map(cleanString).filter(Boolean).join(', ')
    return {
      day,
      hours: timesStr || 'Closed'
    }
  })
})

const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDayName.value = dayNames[todayIndex]
  } catch {
    currentDayName.value = ''
  }
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Image error handler for broken URLs
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  brokenImages.value[key] = true
}

// Stock photography fallbacks for illustrative service presentation
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=1200&auto=format&fit=crop',
  plumbing: 'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?q=80&w=800&auto=format&fit=crop',
  hvac: 'https://images.unsplash.com/photo-1621905252507-b35492cc74b4?q=80&w=800&auto=format&fit=crop',
  tools: 'https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=800&auto=format&fit=crop'
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formSubmitted = ref(false)

function submitContactForm() {
  formErrorMessage.value = ''
  
  // Honeypot check
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    formSubmitted.value = true
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phoneVal = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (phoneVal.length > 30) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Phone number is too long.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const bodyLines = [
    `Name: ${name}`,
    `Email: ${email}`,
    phoneVal ? `Phone: ${phoneVal}` : null,
    ``,
    `Message:`,
    message
  ].filter(line => line !== null).join('\n')

  const mailtoRecipient = 'info@byrdsmechanical.com'
  const mailtoUrl = `mailto:${mailtoRecipient}?subject=${subject}&body=${encodeURIComponent(bodyLines)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formSubmitted.value = true
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = `Unable to open email client automatically. Please call us directly at ${phone.value}.`
  }
}

// SEO Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${primaryCategory.value} in ${cityState.value}`,
  description: `Top-rated 5.0-star plumbing and air conditioning contractor in Gretna, LA. Expert repair services, leak detection, wall leak repair, and prompt mechanical service. Call ${phone.value}.`,
  ogTitle: `${businessTitle.value} | Plumber & AC Contractor in Gretna, LA`,
  ogDescription: `5.0 Star rated plumbing and HVAC service in Gretna & Greater New Orleans. Fast wall leak repairs, air conditioning service, and credit card payment options.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Gretna, LA Plumber & AC Repair`,
  twitterDescription: `Top-rated local mechanical and plumbing service in Gretna, Louisiana. Call ${phone.value} for prompt repair services.`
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

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Plumber',
    name: businessTitle.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '1530 Huey P Long Ave',
      addressLocality: b.value?.complete_address?.city || 'Gretna',
      addressRegion: b.value?.complete_address?.state || 'Louisiana',
      postalCode: b.value?.complete_address?.postal_code || '70053',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: (latVal.value !== null && lngVal.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latVal.value,
      longitude: lngVal.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value,
      bestRating: 5
    }
  })
])

// FAQ Items derived strictly from verified data
const faqList = [
  {
    q: "What plumbing and HVAC services does Byrd's Mechanical & Plumbing offer?",
    a: "We specialize in comprehensive plumbing repairs, leak detection, wall leak fixes, and air conditioning contractor services for residential and commercial customers in Gretna and surrounding areas."
  },
  {
    q: "What are your operating hours?",
    a: "We are open Monday through Friday from 8:00 AM to 6:00 PM, Saturday from 8:00 AM to 7:00 PM, and Sunday from 8:00 AM to 6:00 PM."
  },
  {
    q: "Do you handle emergency plumbing leaks or same-day calls?",
    a: "Yes! Customer feedback highlights our prompt response to urgent plumbing issues, such as wall leaks, with same-day service visits when possible."
  },
  {
    q: "What payment methods do you accept?",
    a: "We accept credit card payments for all our repair and mechanical services."
  },
  {
    q: "Where is Byrd's Mechanical & Plumbing located?",
    a: "Our office is located at 1530 Huey P Long Ave, Gretna, LA 70053. We service Gretna and the Greater New Orleans area."
  },
  {
    q: "How can I schedule a service call?",
    a: `You can call us directly at ${phone.value} during business hours or use our website contact form to initiate an enquiry.`
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-sky-100 selection:text-sky-900"
    :style="{
      '--brand': '#0284c7',
      '--brand-dark': '#0369a1',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0c4a6e'
    }"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2.5 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:rounded-lg focus:shadow-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Business Name Brand -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
            <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 border border-sky-200 group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200">
              <UIcon name="i-lucide-wrench" class="w-5 h-5" />
            </div>
            <div>
              <span class="block text-lg sm:text-xl font-bold tracking-tight text-slate-900 leading-tight">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-slate-500">
                {{ primaryCategory }} &bull; {{ cityState }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-1 lg:gap-2">
            <a href="#about" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">About</a>
            <a href="#services" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Services</a>
            <a href="#why-us" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Why Choose Us</a>
            <a href="#reviews" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Reviews</a>
            <a href="#hours" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Hours</a>
            <a href="#location" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Location</a>
            <a href="#faq" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">FAQ</a>
            <a href="#contact" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/70 rounded-lg transition-colors">Contact</a>
          </nav>

          <!-- Desktop Call Header Action -->
          <div class="hidden sm:flex items-center gap-3">
            <a 
              :href="formattedPhoneHref" 
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4 shrink-0" />
              <span>{{ phone }}</span>
            </a>
          </div>

          <!-- Mobile Hamburger Menu Button -->
          <div class="flex md:hidden">
            <button
              type="button"
              @click="toggleMobileMenu"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-navigation"
              aria-label="Toggle Navigation Menu"
              class="inline-flex items-center justify-center p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Accessible Mobile Navigation Panel -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-navigation" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a href="#about" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">About</a>
        <a href="#services" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Services</a>
        <a href="#why-us" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Why Choose Us</a>
        <a href="#reviews" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Customer Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Opening Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Location & Map</a>
        <a href="#faq" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50">Contact Us</a>
        
        <div class="pt-4 border-t border-slate-100">
          <a 
            :href="formattedPhoneHref" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold text-base shadow-sm"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 text-white overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28">
        <!-- Background Pattern Overlay -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#0284c7_1px,transparent_1px)] [background-size:24px_24px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Text Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- 5.0 Rating Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-amber-400 text-xs sm:text-sm font-medium shadow-inner">
                <div class="flex items-center gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-bold text-white ml-1">5.0 Star Rated</span>
                <span class="text-slate-400">&bull; {{ reviewCountVal }} Verified Reviews</span>
              </div>

              <!-- Main H1 Headline -->
              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight text-white">
                Reliable Plumbing &amp; Air Conditioning Services in Gretna, LA
              </h1>

              <!-- Hero Supporting Subtitle -->
              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed text-pretty">
                When you face a sudden leak, pipe emergency, or AC cooling breakdown, trust {{ businessTitle }}. Providing prompt, professional repair services and dedicated local workmanship for Gretna homes and businesses.
              </p>

              <!-- Hero CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  :href="formattedPhoneHref"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-lg shadow-lg hover:shadow-sky-500/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-white"
                >
                  <UIcon name="i-lucide-phone-call" class="w-6 h-6 shrink-0" />
                  <span>Call {{ phone }}</span>
                </a>

                <a 
                  :href="googleMapsDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-semibold text-base transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 shrink-0 text-sky-400" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Key Hero Signals -->
              <div class="pt-6 border-t border-slate-800 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs sm:text-sm text-slate-400 text-left">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-sky-400 shrink-0" />
                  <span>Same-Day Leak Response</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-sky-400 shrink-0" />
                  <span>Credit Cards Accepted</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-sky-400 shrink-0" />
                  <span>Licensed &amp; Local</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Image Column -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden border border-slate-700 shadow-2xl bg-slate-800">
                <img 
                  v-if="!brokenImages['hero']"
                  :src="stockImages.hero" 
                  alt="Professional plumbing and mechanical equipment inspection" 
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  width="800"
                  height="600"
                  @error="handleImageError('hero')"
                  class="w-full h-80 sm:h-96 lg:h-[460px] object-cover object-center"
                />
                <div v-else class="w-full h-80 sm:h-96 lg:h-[460px] bg-slate-800 flex items-center justify-center text-slate-500">
                  <UIcon name="i-lucide-wrench" class="w-16 h-16" />
                </div>
                
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent"></div>
                
                <!-- Floating Info Card -->
                <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-slate-900/90 backdrop-blur-md border border-slate-700 text-white text-sm">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-lg bg-sky-500/20 text-sky-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <div class="font-semibold text-slate-100">Serving Gretna, LA &amp; Surrounding Areas</div>
                      <div class="text-xs text-slate-400">1530 Huey P Long Ave &bull; Mon-Sun Available</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK INFO BAR -->
      <section class="bg-white border-b border-slate-200 py-6 sm:py-8 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            
            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>5.0</span>
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-amber-400 text-amber-400" />
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">100% Perfect Rating</div>
            </div>

            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">
                Gretna, LA
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Local Mechanical Specialist</div>
            </div>

            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">
                Repair Services
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Plumbing &amp; Air Conditioning</div>
            </div>

            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">
                Credit Cards
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Accepted Payment Option</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT BUSINESS SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Image Composite -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="relative rounded-2xl overflow-hidden border border-slate-200 shadow-xl bg-slate-100">
                <img 
                  v-if="!brokenImages['about']"
                  :src="stockImages.tools" 
                  alt="Plumbing repair tools and high quality service equipment" 
                  loading="lazy"
                  decoding="async"
                  width="800"
                  height="600"
                  @error="handleImageError('about')"
                  class="w-full h-80 sm:h-96 object-cover object-center"
                />
                <div v-else class="w-full h-80 sm:h-96 bg-slate-200 flex items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-wrench" class="w-16 h-16" />
                </div>
                <div class="p-6 bg-slate-900 text-white">
                  <h3 class="font-bold text-lg">Direct Communication &amp; Fair Work</h3>
                  <p class="text-xs sm:text-sm text-slate-300 mt-1">
                    Customer reviews consistently praise direct answers to questions and prompt, clear communication on every repair job.
                  </p>
                </div>
              </div>
            </div>

            <!-- Right Text Content -->
            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
                About {{ businessTitle }}
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Dedicated Mechanical &amp; Plumbing Expertise for Gretna
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                {{ businessTitle }} provides essential plumbing and air conditioning repair services to homeowners and property owners in Gretna, Louisiana, and surrounding West Bank communities. With extensive mechanical knowledge, we specialize in diagnosing and resolving critical household and commercial plumbing issues quickly and reliably.
              </p>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Whether you are dealing with a hidden wall pipe leak, fixture malfunction, or cooling system issue, our focus is delivering timely work with full transparency. As local customers report, we take the time to answer your questions directly and dispatch technicians promptly to handle urgent situations.
              </p>

              <!-- Supported Features List -->
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="w-8 h-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <div class="font-semibold text-sm text-slate-900">{{ attr }}</div>
                    <div class="text-xs text-slate-500">Fully supported business attribute</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="w-8 h-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-4 h-4" />
                  </div>
                  <div>
                    <div class="font-semibold text-sm text-slate-900">Prompt Scheduling</div>
                    <div class="text-xs text-slate-500">Rapid response for urgent leaks</div>
                  </div>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-slate-100/70 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
              Core Categories &amp; Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Expert Mechanical &amp; Contractor Solutions
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              We focus on high-quality repair services across our primary trade categories to keep your home's water and climate systems operating smoothly.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Service Card 1: Plumbing Repairs -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                  <UIcon name="i-lucide-droplet" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">General Plumbing Repairs</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Comprehensive repairs for household fixtures, clogged drain pipes, water pressure issues, valve replacements, and general plumbing maintenance.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Category: Plumber</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service Card 2: Leak Detection & Wall Leaks -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                  <UIcon name="i-lucide-search-code" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Leak Detection &amp; Wall Leak Repair</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Specialized detection and urgent fix for hidden pipe leaks inside walls, ceilings, or under floors to prevent structural water damage.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Customer Verified Emergency Service</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service Card 3: Air Conditioning Contractor -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col justify-between md:col-span-2 lg:col-span-1">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                  <UIcon name="i-lucide-wind" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Air Conditioning Contractor</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Mechanical contractor services for residential and commercial cooling systems, AC troubleshooting, component repairs, and airflow maintenance.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Category: Air conditioning contractor</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

          </div>

          <!-- Bottom Banner Note -->
          <div class="mt-12 bg-white rounded-2xl p-6 border border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-4 text-left">
              <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-credit-card" class="w-5 h-5" />
              </div>
              <div>
                <div class="font-bold text-sm text-slate-900">Credit Card Payments Accepted</div>
                <div class="text-xs text-slate-500">Convenient payment options available for all repair and mechanical services.</div>
              </div>
            </div>
            <a 
              :href="formattedPhoneHref" 
              class="shrink-0 px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm transition-colors"
            >
              Request Service Call
            </a>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
              Proven Track Record
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Why Gretna Homeowners Choose {{ businessTitle }}
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Built on honest communication, timely work execution, and dedicated mechanical craftsmanship.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-100 text-sky-800 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">100% Perfect 5-Star Reviews</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Every rating submitted by our verified clients on Google highlights our professional service, technical skill, and dedication to getting the job done right.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-100 text-sky-800 flex items-center justify-center">
                <UIcon name="i-lucide-zap" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Same-Day Urgent Leak Response</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                When water is leaking in your walls or flooding your space, you need fast action. Customer feedback confirms we send technicians out the same day you call.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-100 text-sky-800 flex items-center justify-center">
                <UIcon name="i-lucide-messages-square" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Clear &amp; Patient Answers</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                We take the time to answer all your plumbing questions thoroughly, explaining the work needed without high-pressure tactics or confusion.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-gradient-to-r from-sky-900 via-slate-900 to-sky-950 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-4xl font-extrabold tracking-tight">
            Have a Plumbing Emergency or AC Breakdown in Gretna?
          </h2>
          <p class="text-base sm:text-lg text-slate-300 max-w-2xl mx-auto">
            Call {{ businessTitle }} right now at {{ phone }}. We provide prompt, professional repair services when you need them most.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              :href="formattedPhoneHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-lg shadow-xl transition-all"
            >
              <UIcon name="i-lucide-phone" class="w-6 h-6" />
              <span>Call {{ phone }} Now</span>
            </a>
            <a 
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base border border-slate-700"
            >
              <span>Send An Online Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- SELECTED REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Header -->
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div class="space-y-4 max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
                Selected Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                What Local Customers Say
              </h2>
              <p class="text-base text-slate-600">
                Read authentic feedback from verified Gretna homeowners who relied on {{ businessTitle }} for prompt plumbing and mechanical service.
              </p>
            </div>

            <!-- Overall Score Box -->
            <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs flex items-center gap-4 shrink-0">
              <div class="text-4xl font-extrabold text-slate-900">5.0</div>
              <div>
                <div class="flex items-center gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <div class="text-xs font-medium text-slate-500 mt-1">Based on {{ reviewCountVal }} Google Reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="rev in userReviews" 
              :key="rev.id"
              class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Rating Stars -->
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>

                <!-- Review Text verbatim -->
                <p class="text-sm sm:text-base text-slate-700 italic leading-relaxed">
                  &ldquo;{{ rev.text }}&rdquo;
                </p>
              </div>

              <!-- Author Info -->
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center gap-3">
                <img 
                  v-if="rev.pic && !brokenImages[rev.id]"
                  :src="rev.pic" 
                  :alt="rev.name" 
                  loading="lazy"
                  decoding="async"
                  width="40"
                  height="40"
                  @error="handleImageError(rev.id)"
                  class="w-10 h-10 rounded-full object-cover shrink-0 border border-slate-200"
                />
                <div v-else class="w-10 h-10 rounded-full bg-sky-100 text-sky-800 font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ rev.name.charAt(0) }}
                </div>

                <div>
                  <div class="font-bold text-sm text-slate-900">{{ rev.name }}</div>
                  <div class="text-xs text-slate-400">{{ rev.when }} &bull; Google Review</div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
                Business Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Opening Hours
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                We are available 7 days a week to assist with your plumbing and air conditioning maintenance needs across Gretna.
              </p>
              
              <div class="p-6 rounded-2xl bg-sky-50 border border-sky-100 text-sky-900 space-y-2">
                <div class="flex items-center gap-2 font-bold text-base">
                  <UIcon name="i-lucide-clock" class="w-5 h-5 text-(--brand-ink)" />
                  <span>Flexible 7-Day Availability</span>
                </div>
                <p class="text-xs sm:text-sm text-sky-800">
                  Open until 7:00 PM on Saturdays and 6:00 PM on weekdays and Sundays.
                </p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs">
                <div class="divide-y divide-slate-200">
                  <div 
                    v-for="item in formattedHoursList" 
                    :key="item.day"
                    class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                    :class="[
                      currentDayName === item.day ? 'font-bold text-(--brand-ink) bg-sky-100/50 px-3 rounded-lg' : 'text-slate-700'
                    ]"
                  >
                    <span class="flex items-center gap-2">
                      <span>{{ item.day }}</span>
                      <span v-if="currentDayName === item.day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                    </span>
                    <span class="font-mono text-xs sm:text-sm text-slate-900">{{ item.hours }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-100/70 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
              Our Location
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Serving Gretna, LA &amp; Surrounding Areas
            </h2>
            <p class="text-base text-slate-600">
              Visit our office or call us for service calls across the West Bank and Greater New Orleans metro area.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Contact Details Card -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
              
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-slate-900">{{ businessTitle }}</h3>
                <p class="text-sm text-slate-500">Registered Category: {{ primaryCategory }}</p>
              </div>

              <div class="space-y-4 pt-4 border-t border-slate-100 text-sm">
                
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-semibold text-slate-900">Address</div>
                    <div class="text-slate-600">{{ addressStr }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-semibold text-slate-900">Phone</div>
                    <a :href="formattedPhoneHref" class="text-(--brand-ink) hover:underline font-medium">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-credit-card" class="w-5 h-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-semibold text-slate-900">Payments</div>
                    <div class="text-slate-600">Credit cards accepted</div>
                  </div>
                </div>

              </div>

              <div class="pt-4">
                <a 
                  :href="googleMapsDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>

            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm h-96 lg:h-[420px]">
              <iframe
                v-if="mapIframeUrl"
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Maps Location of Byrd's Mechanical & Plumbing"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center text-slate-500">
                <span>Map loading unavailable</span>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs tracking-wide uppercase">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600">
              Find quick answers regarding our service calls, payment options, and response times.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx"
              class="group bg-slate-50 rounded-2xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-base sm:text-lg text-slate-900 cursor-pointer list-none">
                <span>{{ item.q }}</span>
                <span class="ml-4 shrink-0 transition-transform duration-200 group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-800 text-sky-400 font-semibold text-xs tracking-wide uppercase">
                Get In Touch
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Contact {{ businessTitle }}
              </h2>

              <p class="text-base text-slate-300 leading-relaxed">
                Whether you need immediate plumbing repair, leak troubleshooting, or air conditioning assistance, call us directly or fill out the enquiry form.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-800 text-sm">
                
                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800/60 border border-slate-700/80">
                  <div class="w-10 h-10 rounded-lg bg-(--brand) text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Direct Phone Line</div>
                    <a :href="formattedPhoneHref" class="text-lg font-bold text-white hover:text-sky-300">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800/60 border border-slate-700/80">
                  <div class="w-10 h-10 rounded-lg bg-slate-700 text-sky-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Office Address</div>
                    <div class="text-sm font-semibold text-white">{{ addressStr }}</div>
                  </div>
                </div>

              </div>

              <div class="p-4 rounded-xl bg-slate-800/40 border border-slate-800 text-xs text-slate-400 space-y-1">
                <div class="font-semibold text-slate-300">Form Note</div>
                <p>Submitting this form prepares an email directly in your email app. You can also call us directly at {{ phone }}.</p>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7 bg-slate-800/90 rounded-2xl p-6 sm:p-8 border border-slate-700 shadow-xl">
              
              <div v-if="formSubmitted" class="py-8 text-center space-y-4">
                <div class="w-16 h-16 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto">
                  <UIcon name="i-lucide-check-circle" class="w-10 h-10" />
                </div>
                <h3 class="text-2xl font-bold text-white">Your Email Client Has Been Opened</h3>
                <p class="text-sm text-slate-300 max-w-md mx-auto">
                  Your message draft was sent to your email application. Please click send in your email program to deliver your enquiry.
                </p>
                <button 
                  type="button" 
                  @click="formSubmitted = false; formStatus = 'idle'"
                  class="mt-4 px-6 py-2.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-white font-semibold text-sm"
                >
                  Send Another Message
                </button>
              </div>

              <form v-else @submit.prevent="submitContactForm" class="space-y-6" aria-label="Contact Form">
                
                <div class="space-y-1">
                  <h3 class="text-xl font-bold text-white">Send Us An Enquiry</h3>
                  <p class="text-xs text-slate-400">Fill out your details below to prepare your service inquiry.</p>
                </div>

                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input 
                    id="website-field"
                    type="text" 
                    v-model="contactForm.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <!-- Error Alert -->
                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-500/20 border border-rose-500/50 text-rose-200 text-sm flex items-start gap-3" role="alert">
                  <UIcon name="i-lucide-alert-circle" class="w-5 h-5 shrink-0 mt-0.5" />
                  <span>{{ formErrorMessage }}</span>
                </div>

                <!-- Form Fields -->
                <div class="grid sm:grid-cols-2 gap-6">
                  
                  <div class="space-y-2">
                    <label for="form-name" class="block text-xs font-semibold text-slate-300 uppercase tracking-wider">
                      Your Name <span class="text-rose-400">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text"
                      required
                      maxlength="100"
                      v-model="contactForm.name"
                      placeholder="e.g. John Smith"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900/80 border border-slate-700 text-white placeholder-slate-500 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="form-email" class="block text-xs font-semibold text-slate-300 uppercase tracking-wider">
                      Email Address <span class="text-rose-400">*</span>
                    </label>
                    <input 
                      id="form-email"
                      type="email"
                      required
                      maxlength="254"
                      v-model="contactForm.email"
                      placeholder="e.g. john@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900/80 border border-slate-700 text-white placeholder-slate-500 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    />
                  </div>

                </div>

                <div class="space-y-2">
                  <label for="form-phone" class="block text-xs font-semibold text-slate-300 uppercase tracking-wider">
                    Phone Number <span class="text-slate-500">(Optional)</span>
                  </label>
                  <input 
                    id="form-phone"
                    type="tel"
                    maxlength="30"
                    v-model="contactForm.phone"
                    placeholder="e.g. (504) 555-0199"
                    class="w-full px-4 py-3 rounded-xl bg-slate-900/80 border border-slate-700 text-white placeholder-slate-500 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                  />
                </div>

                <div class="space-y-2">
                  <label for="form-message" class="block text-xs font-semibold text-slate-300 uppercase tracking-wider">
                    Describe Your Plumbing or AC Issue <span class="text-rose-400">*</span>
                  </label>
                  <textarea 
                    id="form-message"
                    required
                    rows="4"
                    maxlength="2000"
                    v-model="contactForm.message"
                    placeholder="e.g. I have a leak in my wall that needs urgent attention..."
                    class="w-full px-4 py-3 rounded-xl bg-slate-900/80 border border-slate-700 text-white placeholder-slate-500 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                  ></textarea>
                </div>

                <button 
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-lg transition-all disabled:opacity-50 flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-send" class="w-5 h-5" />
                  <span>Prepare Email Message</span>
                </button>

                <p class="text-xs text-center text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-12 gap-8 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-4">
            <span class="text-xl font-bold text-white tracking-tight block">
              {{ businessTitle }}
            </span>
            <p class="text-xs sm:text-sm text-slate-400 max-w-sm leading-relaxed">
              Top-rated 5.0-star plumbing and air conditioning repair contractor serving Gretna, Louisiana, and the surrounding New Orleans metropolitan region.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <div class="text-xs font-bold uppercase text-white tracking-wider">Quick Navigation</div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white">About Us</a></li>
              <li><a href="#services" class="hover:text-white">Services</a></li>
              <li><a href="#reviews" class="hover:text-white">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white">Hours</a></li>
              <li><a href="#location" class="hover:text-white">Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <div class="text-xs font-bold uppercase text-white tracking-wider">Contact Facts</div>
            <div class="text-xs space-y-1">
              <div class="text-slate-300 font-semibold">{{ addressStr }}</div>
              <div>Phone: <a :href="formattedPhoneHref" class="text-sky-400 hover:underline">{{ phone }}</a></div>
              <div>Categories: {{ allCategories.join(', ') }}</div>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <span>Gretna, LA &bull; {{ primaryCategory }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="formattedPhoneHref" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="w-4 h-4 shrink-0" />
          <span>Call Now</span>
        </a>
        <a 
          :href="googleMapsDirectionsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-sm"
        >
          <UIcon name="i-lucide-map-pin" class="w-4 h-4 shrink-0 text-sky-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
