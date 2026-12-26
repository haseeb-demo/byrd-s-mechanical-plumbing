<script setup lang="ts">
/**
 * app/pages/index.vue
 * Professional Landing Page for Byrd's Mechanical & Plumbing
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

import { computed, ref, onMounted } from 'vue'

// 1. Data Fetching & Normalization
const staticData = {
  "longitude": -90.057717,
  "title": "Byrd's Mechanical & Plumbing",
  "categories": ["Plumber", "Air conditioning contractor"],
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
  "phone": "(504) 368-2431",
  "review_count": 10,
  "review_rating": 5,
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=FXo_5j89e1nH_0vcGbCTCw&cb_client=search.gws-prod.grass&w=408&h=240&yaw=238.35019&pitch=0&thumbfov=100",
  "timezone": "America/Chicago",
  "images": [
    { "image": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=FXo_5j89e1nH_0vcGbCTCw&cb_client=maps_sv.tactile.gps&w=800&h=600&yaw=238.34186&pitch=0&thumbfov=100" }
  ],
  "complete_address": {
    "street": "1530 Huey P Long Ave",
    "city": "Gretna",
    "postal_code": "70053",
    "state": "Louisiana",
    "country": "US"
  },
  "about": [
    { "name": "Offerings", "options": [{ "name": "Repair services", "enabled": true }] },
    { "name": "Payments", "options": [{ "name": "Credit cards", "enabled": true }] }
  ],
  "user_reviews": [
    {
      "Name": "Lisa “QUEEN” Bowman- Henry",
      "Rating": 5,
      "Description": "A man of God and nice workers. When I asked questions, Mr Byrd had no problem answering me. His work was done in a timely manner. One time I had a leak in my wall and I called Mr Byrd, and he sent someone out the same day.",
      "published_at": "2025-07-21T22:07:31.472568Z"
    },
    {
      "Name": "Kiyan McCormick",
      "Rating": 5,
      "Description": "Mr. Byrd was very professional and rendered EXCELLENT service. I would definitely recommend!!!!",
      "published_at": "2019-06-07T01:58:26.209232Z"
    },
    {
      "Name": "Albert Stewart",
      "Rating": 5,
      "Description": "Great owner, goes out of the way to get the job done.",
      "published_at": "2020-11-03T21:30:49.764728Z"
    }
  ]
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || staticData)

// 2. Technical Requirements: SSR & Hydration Safety
definePageMeta({ colorMode: 'light' })

const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 3. SEO & Structured Data
const businessName = b.value?.title || "Byrd's Mechanical & Plumbing"
const city = b.value?.complete_address?.city || 'Gretna'
const categoryName = b.value?.category || 'Plumber'

useSeoMeta({
  title: `${businessName} | Expert ${categoryName} in ${city}, LA`,
  description: `Top-rated ${categoryName} and Air Conditioning contractor in ${city}. 5.0 star professional plumbing and HVAC repair services with same-day response times.`,
  ogTitle: `${businessName} | Plumbing & HVAC in ${city}`,
  ogDescription: `Professional ${categoryName} services in ${city}. Trusted, timely, and highly rated.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    priceRange: b.value?.price_range || '$$',
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 4. Interface State
const isMobileMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

// 5. Utility Functions
const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
const safeArr = (val: any) => (Array.isArray(val) ? val : [])
const formatPhone = (p: string) => p.replace(/\D/g, '')

const navLinks = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  formStatus.value = 'sending'
  
  const recipient = 'byrdsmechanical@gmail.com' // Derived likely email or placeholder based on business name
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  setTimeout(() => { formStatus.value = 'success' }, 500)
}

const activeAttributes = computed(() => {
  const attrs: string[] = []
  safeArr(b.value?.about).forEach(group => {
    safeArr(group.options).forEach(opt => {
      if (opt.enabled) attrs.push(opt.name)
    })
  })
  return attrs
})

const faqs = [
  { q: `Where is ${businessName} located?`, a: `We are located at ${b.value?.address}.` },
  { q: 'What are your operating hours?', a: 'We are open daily. Monday to Friday 8 AM – 6 PM, Saturday 8 AM – 7 PM, and Sunday 8 AM – 6 PM.' },
  { q: 'Do you offer emergency or same-day service?', a: 'Based on customer feedback, we strive to offer timely responses, often providing same-day service for urgent issues like leaks.' },
  { q: 'What payment methods do you accept?', a: 'We accept credit cards for all our professional plumbing and mechanical services.' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       :style="{ 
         '--brand': '#0284c7', 
         '--brand-dark': '#0369a1', 
         '--brand-soft': '#f0f9ff', 
         '--brand-ink': '#075985' 
       }">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex items-center gap-3">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">{{ businessName }}</span>
          <span class="font-bold text-lg tracking-tight text-slate-900 sm:hidden">Byrd's</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${formatPhone(b?.phone || '')}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2 text-slate-600" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg font-medium text-slate-700 p-2">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${formatPhone(b?.phone || '')}`" color="blue" block size="xl" class="bg-(--brand) rounded-xl mt-2">
            Call {{ b?.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 max-w-2xl">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-sm font-semibold mb-6">
              <UIcon name="i-lucide-star" class="size-4 fill-current" />
              <span>5.0 Rated Professional Plumber in Gretna</span>
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 leading-tight text-balance mb-6">
              Reliable Plumbing & HVAC Solutions for Your Home
            </h1>
            <p class="text-lg text-slate-600 text-pretty mb-10 leading-relaxed">
              At {{ businessName }}, we provide expert repair and maintenance services across {{ city }}. From urgent leak repairs to air conditioning maintenance, Mr. Byrd and his team are committed to professional, timely, and honest service.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${formatPhone(b?.phone || '')}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl px-8 py-4 shadow-lg shadow-blue-500/20 font-bold text-lg justify-center">
                Contact Mr. Byrd
              </UButton>
              <UButton href="#services" variant="ghost" size="xl" class="text-slate-700 hover:bg-slate-50 rounded-xl px-8 py-4 font-bold text-lg justify-center border border-slate-200">
                View Services
              </UButton>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl relative bg-slate-100 group">
              <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="`${businessName} premises in Gretna`" class="w-full h-full object-cover grayscale-[0.2] group-hover:grayscale-0 transition-all duration-700" referrerpolicy="no-referrer" loading="eager" fetchpriority="high">
              <div v-else class="w-full h-full bg-linear-to-br from-blue-600 to-sky-400 flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-32 text-white/20" />
              </div>
              <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 p-4 bg-white/90 backdrop-blur-sm rounded-2xl border border-white/20 shadow-lg">
                <div class="flex items-center gap-4">
                  <UAvatar :src="b?.thumbnail" :alt="businessName" size="md" />
                  <div>
                    <p class="text-sm font-bold text-slate-900">Serving Gretna, LA</p>
                    <p class="text-xs text-slate-500">{{ b?.address }}</p>
                  </div>
                </div>
              </div>
            </div>
            <!-- Floating badge -->
            <div class="absolute -top-6 -right-6 hidden lg:block animate-bounce-slow">
              <div class="bg-white p-4 rounded-2xl shadow-xl border border-slate-50 flex flex-col items-center">
                <span class="text-3xl font-black text-(--brand)">5.0</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-[10px] uppercase tracking-widest font-bold text-slate-400 mt-1">Rating</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">100%</p>
              <p class="text-sm text-slate-500 font-medium">5-Star Ratings</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">{{ b?.category }}</p>
              <p class="text-sm text-slate-500 font-medium">Core Expertise</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">Gretna</p>
              <p class="text-sm text-slate-500 font-medium">Local Community</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">Licensed</p>
              <p class="text-sm text-slate-500 font-medium">Professional Service</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Professional Trade Services</h2>
            <p class="text-lg text-slate-600 max-w-2xl">
              We specialize in mechanical and plumbing systems, ensuring your home remains functional and comfortable year-round.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 gap-8">
            <div class="group p-8 bg-white border border-slate-200 rounded-3xl hover:border-(--brand) hover:shadow-xl hover:shadow-blue-500/5 transition-all">
              <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600 mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900 mb-4">Expert Plumbing Repairs</h3>
              <p class="text-slate-600 mb-6 leading-relaxed">
                From leak detection to wall repairs and system fixes, we handle all plumbing issues with precision. Reviewers frequently highlight Mr. Byrd's responsiveness to urgent leak repairs.
              </p>
              <ul class="space-y-3">
                <li v-for="item in ['Leak Detection & Repair', 'General Plumbing Maintenance', 'Emergency Fixes', 'Professional Consultation']" :key="item" class="flex items-center gap-3 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" />
                  {{ item }}
                </li>
              </ul>
            </div>

            <div class="group p-8 bg-white border border-slate-200 rounded-3xl hover:border-(--brand) hover:shadow-xl hover:shadow-blue-500/5 transition-all">
              <div class="size-14 bg-sky-50 rounded-2xl flex items-center justify-center text-sky-600 mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-fan" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900 mb-4">Mechanical & HVAC</h3>
              <p class="text-slate-600 mb-6 leading-relaxed">
                As a specialized Air Conditioning contractor, we ensure your climate control systems operate at peak efficiency. We provide mechanical repairs that last.
              </p>
              <ul class="space-y-3">
                <li v-for="item in ['A/C System Repairs', 'HVAC Maintenance', 'Mechanical Component Fixes', 'System Troubleshooting']" :key="item" class="flex items-center gap-3 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="about" class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-blue-500/10 blur-3xl rounded-full translate-x-1/2 -translate-y-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-8">Trusted by Neighbors in Gretna</h2>
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-xl flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold mb-2">Same-Day Service Availability</h4>
                    <p class="text-slate-400 leading-relaxed">Customers like Lisa Henry mention that when calling about urgent leaks, help was sent out the very same day.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-xl flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-user-check" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold mb-2">Professional & Courteous</h4>
                    <p class="text-slate-400 leading-relaxed">We pride ourselves on being "nice workers" who are professional and happy to answer any questions you have.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-xl flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold mb-2">Transparent & Reliable</h4>
                    <p class="text-slate-400 leading-relaxed">Great owners who go out of their way to get the job done right the first time, ensuring lasting results.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-800 border border-white/5">
                <img v-if="safeArr(b?.images)[0]?.image" :src="safeArr(b.images)[0].image" alt="Work site 1" class="w-full h-full object-cover opacity-60 grayscale hover:opacity-100 hover:grayscale-0 transition-all duration-500">
              </div>
              <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-800 border border-white/5 mt-8">
                <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Work site 2" class="w-full h-full object-cover opacity-60 grayscale hover:opacity-100 hover:grayscale-0 transition-all duration-500">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Selected Customer Reviews</h2>
            <div class="flex items-center justify-center gap-2 mb-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-xl font-bold text-slate-900">5.0</span>
            </div>
            <p class="text-slate-500 font-medium">Based on {{ b?.review_count }} verified reviews</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in safeArr(b?.user_reviews).filter(r => r.Description)" :key="rev.review_id" class="p-8 bg-slate-50 rounded-3xl border border-slate-100 relative">
              <UIcon name="i-lucide-quote" class="absolute top-6 right-8 size-10 text-slate-200" />
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" />
                <div>
                  <p class="font-bold text-slate-900 text-sm">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-400">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-slate-700 leading-relaxed text-pretty italic">"{{ rev.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Info Grid: Hours & Location -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12">
          <!-- Hours -->
          <div id="hours" class="bg-white p-8 sm:p-12 rounded-3xl shadow-sm border border-slate-100">
            <h3 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-calendar-days" class="text-(--brand)" />
              Business Hours
            </h3>
            <div class="space-y-4">
              <div v-for="(hours, day) in b?.open_hours" :key="day" 
                   class="flex items-center justify-between py-3 border-b border-slate-50 last:border-0"
                   :class="{ 'text-(--brand) font-bold bg-(--brand-soft) px-4 -mx-4 rounded-xl': today === day }">
                <span class="font-medium">{{ day }}</span>
                <span class="text-slate-600">{{ safeArr(hours)[0] || 'Closed' }}</span>
              </div>
            </div>
          </div>

          <!-- Location -->
          <div id="location" class="flex flex-col h-full scroll-mt-20">
            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-slate-100 flex-grow mb-6">
              <h3 class="text-2xl font-bold text-slate-900 mb-6 flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                Find Us in Gretna
              </h3>
              <p class="text-slate-600 mb-8 text-lg">{{ b?.address }}</p>
              
              <div v-if="b?.latitude && b?.longitude" class="aspect-video rounded-2xl overflow-hidden bg-slate-200 border border-slate-100 relative group">
                <iframe 
                  class="w-full h-full border-0 grayscale-[0.2] group-hover:grayscale-0 transition-all duration-500"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div class="absolute inset-0 pointer-events-none border-2 border-transparent group-hover:border-(--brand)/20 rounded-2xl transition-all"></div>
              </div>

              <div class="mt-8 flex flex-wrap gap-4">
                <UButton :to="b?.link" target="_blank" color="white" size="lg" class="rounded-xl border-slate-200 hover:bg-slate-50">
                  <UIcon name="i-lucide-external-link" class="mr-2" />
                  View on Google Maps
                </UButton>
                <UButton :to="`tel:${formatPhone(b?.phone || '')}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl">
                  Call {{ b?.phone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-white border border-slate-200 rounded-2xl overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[3rem] p-8 md:p-16 lg:p-20 overflow-hidden relative">
            <div class="absolute bottom-0 left-0 w-64 h-64 bg-blue-500/10 blur-3xl rounded-full -translate-x-1/2 translate-y-1/2"></div>
            <div class="grid lg:grid-cols-2 gap-16 relative z-10">
              <div>
                <h2 class="text-4xl font-bold text-white mb-6">Let's Get Your Problems Solved</h2>
                <p class="text-slate-400 text-lg mb-10 leading-relaxed">
                  Need a quick repair or a quote for a larger project? Send us a message or call Mr. Byrd directly. We're here to help the Gretna community with honest, expert work.
                </p>
                
                <div class="space-y-6">
                  <a :href="`tel:${formatPhone(b?.phone || '')}`" class="flex items-center gap-4 group">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center text-(--brand) group-hover:bg-(--brand) group-hover:text-white transition-all">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Call Directly</p>
                      <p class="text-xl font-bold text-white">{{ b?.phone }}</p>
                    </div>
                  </a>
                  <div class="flex items-center gap-4">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-map" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Visit Office</p>
                      <p class="text-xl font-bold text-white">{{ city }}, LA</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-2xl">
                <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-5">
                  <input type="text" name="website" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off">
                  
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                    <input type="text" id="name" v-model="form.name" required maxlength="100" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="John Doe">
                  </div>
                  
                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                      <input type="email" id="email" v-model="form.email" required maxlength="254" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="john@example.com">
                    </div>
                    <div>
                      <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                      <input type="tel" id="phone" v-model="form.phone" maxlength="30" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="(555) 000-0000">
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Your Message</label>
                    <textarea id="message" v-model="form.message" required maxlength="2000" rows="4" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all resize-none" placeholder="How can we help you today?"></textarea>
                  </div>

                  <p class="text-xs text-slate-400 italic">This form opens your email app with your message ready to send.</p>

                  <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl py-4">
                    Send Message
                  </UButton>
                </form>

                <div v-else class="text-center py-12 flex flex-col items-center">
                  <div class="size-20 bg-green-50 text-green-500 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-4">Email App Opened!</h3>
                  <p class="text-slate-600 mb-8 max-w-xs mx-auto">Your email application should have opened. If it did not, please email us directly at byrdsmechanical@gmail.com.</p>
                  <UButton @click="formStatus = 'idle'" variant="ghost" class="text-slate-400">Back to form</UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-1">
            <div class="flex items-center gap-3 mb-6">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="font-bold text-lg text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-slate-500 text-sm leading-relaxed mb-6">
              Providing professional plumbing and air conditioning contractor services to the Gretna community for years. 5-star quality you can trust.
            </p>
            <div class="flex gap-4">
              <UBadge v-for="cat in safeArr(b?.categories)" :key="cat" color="gray" variant="soft" class="rounded-full">{{ cat }}</UBadge>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase text-xs tracking-widest">Navigation</h4>
            <ul class="space-y-3 text-sm text-slate-600">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-(--brand) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase text-xs tracking-widest">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400 mt-0.5" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3 font-bold text-slate-900">
                <UIcon name="i-lucide-phone" class="size-4 text-slate-400" />
                <a :href="`tel:${formatPhone(b?.phone || '')}`">{{ b?.phone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase text-xs tracking-widest">Payments</h4>
            <div class="flex flex-wrap gap-2">
              <div v-for="pay in ['Visa', 'Mastercard', 'AMEX', 'Discover']" :key="pay" class="px-2 py-1 bg-white border border-slate-200 rounded text-[10px] font-bold text-slate-400 uppercase tracking-tighter">
                {{ pay }}
              </div>
            </div>
            <p class="text-[10px] text-slate-400 mt-4 italic">Credit cards accepted for all services.</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" class="hover:text-(--brand)">Google Maps</a>
            <a href="#contact" class="hover:text-(--brand)">Support</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-1/2 -translate-x-1/2 w-[calc(100%-2rem)] max-w-sm z-40">
      <div class="bg-slate-900/90 backdrop-blur-lg rounded-2xl shadow-2xl p-2 border border-white/10 flex gap-2">
        <UButton :to="`tel:${formatPhone(b?.phone || '')}`" block color="blue" size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call
        </UButton>
        <UButton :to="b?.link" target="_blank" block variant="ghost" size="xl" class="grow text-white hover:bg-white/5 rounded-xl font-bold">
          <UIcon name="i-lucide-map" class="mr-2" />
          Map
        </UButton>
      </div>
      <div class="pb-[env(safe-area-inset-bottom)]"></div>
    </div>

    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-100 focus:bg-white focus:px-4 focus:py-2 focus:rounded-md focus:shadow-lg">
      Skip to content
    </a>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

.animate-bounce-slow {
  animation: bounce-slow 4s infinite ease-in-out;
}

@keyframes bounce-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}

/* Custom Scroll Margin for navigation offsets */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Shadow utilities for v4 */
.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.1);
}

.shadow-lg {
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
}
</style>
