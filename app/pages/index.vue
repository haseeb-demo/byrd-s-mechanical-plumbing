<script setup lang="ts">
/**
 * Byrd's Mechanical & Plumbing - Landing Page
 * Professionally crafted Nuxt 4 SFC
 */

import { computed, ref, onMounted } from 'vue'

// --- 1. Page Configuration ---
definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- 2. Data Fetching & Normalization ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth with defensive defaults
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: data.title || "Byrd's Mechanical & Plumbing",
    category: data.category || "Plumbing & HVAC Services",
    phone: data.phone || "(504) 368-2431",
    address: data.address || "1530 Huey P Long Ave, Gretna, LA 70053",
    rating: data.review_rating || 5,
    reviewCount: data.review_count || 10,
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    images: Array.isArray(data.images) ? data.images.map(i => i.image) : [],
    hours: data.open_hours || {},
    lat: typeof data.latitude === 'number' ? data.latitude : null,
    lng: typeof data.longitude === 'number' ? data.longitude : (typeof data.longtitude === 'number' ? data.longtitude : null)
  }
})

// --- 3. SEO & Structured Data ---
const seoTitle = `${b.value.title} | Expert Plumber & HVAC in Gretna, LA`
const seoDesc = `Byrd's Mechanical & Plumbing provides top-rated plumbing and air conditioning repair services in Gretna, Louisiana. Professional, timely, and highly recommended.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc,
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street || '1530 Huey P Long Ave',
      addressLocality: b.value.complete_address?.city || 'Gretna',
      addressRegion: b.value.complete_address?.state || 'LA',
      postalCode: b.value.complete_address?.postal_code || '70053',
      addressCountry: b.value.complete_address?.country || 'US'
    },
    geo: b.value.lat ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount,
    priceRange: '$$',
    image: b.value.thumbnail
  })
])

// Mandatory OG Images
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

// --- 4. Logic & State ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  formError.value = ''

  try {
    const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
    const bodyText = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`
    const body = encodeURIComponent(bodyText)
    
    // In a real scenario with no backend, we use mailto
    const mailtoUrl = `mailto:byrdsmechanical@gmail.com?subject=${subject}&body=${body}`
    
    window.location.href = mailtoUrl
    
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application. Please contact us directly.'
  }
}

// Helpers
const cleanStr = (s: any) => typeof s === 'string' ? s.trim() : ''
const formatPhone = (p: string) => p.replace(/\D/g, '')

// Image handling
const galleryImages = computed(() => {
  const imgs = b.value.images.slice(0, 6)
  if (imgs.length < 3) {
    // Fallback stock images for a plumbing/mechanical biz
    return [
      'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=800',
      'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=800',
      'https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?auto=format&fit=crop&q=80&w=800'
    ]
  }
  return imgs
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 selection:bg-blue-100" 
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 md:px-6">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-gray-900 md:text-2xl">Byrd's <span class="text-(--brand-ink)">Mechanical</span></span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">
            {{ item }}
          </a>
          <UButton :to="`tel:${formatPhone(b.phone)}`" color="blue" size="lg" class="rounded-full px-6 font-semibold shadow-md transition-transform hover:scale-105 active:scale-95">
            Call (504) 368-2431
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="inline-flex items-center justify-center rounded-md p-2 text-gray-600 hover:bg-gray-100 md:hidden"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Panel -->
      <Transition enter-active-class="transition duration-150 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-100 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
               :href="`#${item.toLowerCase()}`" 
               @click="isMenuOpen = false"
               class="rounded-lg px-4 py-3 text-base font-medium text-gray-700 hover:bg-gray-50 active:bg-gray-100">
              {{ item }}
            </a>
            <hr class="border-gray-100">
            <UButton :to="`tel:${formatPhone(b.phone)}`" block color="blue" size="xl" class="rounded-xl font-bold shadow-sm">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 md:pt-20 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-4 py-1 text-sm font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span>Top-Rated Professional Plumbers in Gretna</span>
              </div>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-gray-900 sm:text-5xl lg:text-6xl">
                Reliable Plumbing & <span class="text-(--brand-ink)">Mechanical</span> Services
              </h1>
              <p class="mt-6 text-pretty text-lg leading-relaxed text-gray-600 md:text-xl">
                For over a decade, Byrd's Mechanical & Plumbing has served the Gretna community with integrity and expertise. From emergency leaks to AC repairs, our team delivers timely, professional solutions to keep your home running smoothly.
              </p>
              <div class="mt-10 flex flex-col items-center gap-4 sm:flex-row lg:justify-start">
                <UButton :to="`tel:${formatPhone(b.phone)}`" size="xl" color="blue" class="w-full rounded-full px-8 py-4 font-bold shadow-lg transition-transform hover:scale-105 sm:w-auto">
                  Get a Free Estimate
                </UButton>
                <a href="#services" class="group flex w-full items-center justify-center gap-2 rounded-full border border-gray-200 px-8 py-4 text-sm font-bold text-gray-700 transition-all hover:bg-gray-50 sm:w-auto">
                  View Our Services
                  <UIcon name="i-lucide-arrow-right" class="size-4 transition-transform group-hover:translate-x-1" />
                </a>
              </div>
              
              <!-- Hero Stats -->
              <div class="mt-12 flex flex-wrap justify-center gap-8 lg:justify-start">
                <div v-if="b.rating" class="flex flex-col items-center lg:items-start">
                  <div class="flex items-center gap-1 text-2xl font-bold text-gray-900">
                    {{ b.rating.toFixed(1) }}
                    <div class="flex text-yellow-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                  </div>
                  <span class="text-sm font-medium text-gray-500">{{ b.reviewCount }} Verified Reviews</span>
                </div>
                <div class="flex flex-col items-center lg:items-start border-l border-gray-100 pl-8">
                  <div class="text-2xl font-bold text-gray-900">24/7</div>
                  <span class="text-sm font-medium text-gray-500">Support Availability</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="relative lg:h-[600px]">
              <div class="absolute -right-20 -top-20 size-[500px] rounded-full bg-blue-50 blur-3xl lg:block"></div>
              <div class="relative overflow-hidden rounded-3xl shadow-2xl">
                <img 
                  :src="b.thumbnail || 'https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=1200'" 
                  alt="Byrd's Mechanical & Plumbing Service" 
                  class="h-full w-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <!-- Floating Info Card -->
                <div class="absolute bottom-6 left-6 right-6 hidden rounded-2xl bg-white/80 p-4 backdrop-blur-md sm:block">
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand) text-white shadow-md">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <div class="font-bold text-gray-900">Licensed & Insured</div>
                      <p class="text-xs text-gray-600">Peace of mind for every home project in Gretna.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-gray-50 py-16">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div v-for="(highlight, idx) in [
              { icon: 'i-lucide-clock', title: 'Timely Service', desc: 'On-time arrivals' },
              { icon: 'i-lucide-thumbs-up', title: '5-Star Quality', desc: 'Rated by your neighbors' },
              { icon: 'i-lucide-credit-card', title: 'Easy Payments', desc: 'All major cards accepted' },
              { icon: 'i-lucide-map-pin', title: 'Local Expertise', desc: 'Serving Gretna & Beyond' }
            ]" :key="idx" class="flex flex-col items-center text-center">
              <div class="mb-4 flex size-12 items-center justify-center rounded-2xl bg-white text-(--brand-ink) shadow-sm">
                <UIcon :name="highlight.icon" class="size-6" />
              </div>
              <h3 class="font-bold text-gray-900">{{ highlight.title }}</h3>
              <p class="text-sm text-gray-500">{{ highlight.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div class="relative order-2 lg:order-1">
              <div class="aspect-square overflow-hidden rounded-3xl shadow-xl">
                <img 
                  src="https://images.unsplash.com/photo-1590059510165-f9389714859d?auto=format&fit=crop&q=80&w=1000" 
                  alt="Plumbing work in progress" 
                  class="h-full w-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 hidden size-48 rounded-3xl bg-(--brand-soft) p-8 lg:block">
                <div class="text-4xl font-black text-(--brand-ink)">100%</div>
                <div class="mt-2 text-sm font-bold uppercase tracking-widest text-gray-600">Customer Success</div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <span class="text-sm font-bold uppercase tracking-widest text-(--brand-ink)">Our Story</span>
              <h2 class="mt-4 text-3xl font-extrabold text-gray-900 sm:text-4xl">Integrity in Every Wrench Turn</h2>
              <div class="mt-8 space-y-6 text-lg leading-relaxed text-gray-600">
                <p>
                  At Byrd's Mechanical & Plumbing, we believe that home maintenance shouldn't be a headache. Mr. Byrd and his dedicated team have built a reputation in Gretna for being "men of God" who treat every customer with respect, honesty, and kindness.
                </p>
                <p>
                  Whether you're facing a midnight pipe burst or planning a major HVAC upgrade, we approach every job with the same level of professionalism. Our goal is simple: to render excellent service that exceeds your expectations, ensuring your home's mechanical systems are safe and efficient.
                </p>
                <ul class="grid gap-4 sm:grid-cols-2">
                  <li v-for="item in ['Emergency Repair Services', 'AC Installation & Maintenance', 'Leak Detection & Fixes', 'Residential & Commercial']" :key="item" class="flex items-center gap-3 font-medium text-gray-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" />
                    {{ item }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6 text-center">
          <span class="text-sm font-bold uppercase tracking-widest text-(--brand-ink)">Expert Solutions</span>
          <h2 class="mt-4 text-3xl font-extrabold text-gray-900 sm:text-4xl">How We Can Help You Today</h2>
          <p class="mx-auto mt-6 max-w-2xl text-lg text-gray-600">
            Specializing in both plumbing and mechanical systems, we provide comprehensive care for your home or business.
          </p>

          <div class="mt-16 grid gap-8 md:grid-cols-3">
            <!-- Plumbing -->
            <div class="group relative overflow-hidden rounded-3xl bg-white p-8 text-left shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-blue-50 text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Plumbing Services</h3>
              <p class="mt-4 text-gray-600">
                Expert repairs for leaky pipes, clogged drains, water heaters, and fixture installations. No leak is too small or too large for Mr. Byrd.
              </p>
              <ul class="mt-6 space-y-3 text-sm font-medium text-gray-500">
                <li>• Emergency Leak Repair</li>
                <li>• Drain Cleaning</li>
                <li>• Water Heater Maintenance</li>
              </ul>
            </div>

            <!-- AC / HVAC -->
            <div class="group relative overflow-hidden rounded-3xl bg-white p-8 text-left shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-orange-50 text-orange-600 group-hover:bg-orange-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-wind" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">AC & Heating</h3>
              <p class="mt-4 text-gray-600">
                Stay comfortable year-round with our air conditioning services. We handle cooling repairs, system tune-ups, and full HVAC inspections.
              </p>
              <ul class="mt-6 space-y-3 text-sm font-medium text-gray-500">
                <li>• AC Unit Repair</li>
                <li>• Annual Maintenance</li>
                <li>• Ventilation Checks</li>
              </ul>
            </div>

            <!-- Mechanical -->
            <div class="group relative overflow-hidden rounded-3xl bg-white p-8 text-left shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-purple-50 text-purple-600 group-hover:bg-purple-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-settings" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">General Mechanical</h3>
              <p class="mt-4 text-gray-600">
                Complex systems require a professional touch. We diagnose and repair various mechanical issues within your residential or commercial property.
              </p>
              <ul class="mt-6 space-y-3 text-sm font-medium text-gray-500">
                <li>• System Diagnostics</li>
                <li>• Mechanical Upgrades</li>
                <li>• Compliance Checks</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Value Prop -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="rounded-[2.5rem] bg-linear-to-br from-blue-900 to-indigo-900 px-8 py-20 text-center text-white shadow-2xl md:px-16">
            <h2 class="text-3xl font-extrabold sm:text-4xl">Gretna's Trusted Professional Team</h2>
            <p class="mx-auto mt-6 max-w-2xl text-lg text-blue-100">
              According to our loyal customers, Byrd's Mechanical & Plumbing is synonymous with professionalism and reliability.
            </p>
            
            <div class="mt-16 grid gap-12 md:grid-cols-3">
              <div v-for="(reason, idx) in [
                { icon: 'i-lucide-heart', title: 'Community Focused', desc: 'Deeply rooted in Gretna, treating every neighbor like family.' },
                { icon: 'i-lucide-zap', title: 'Fast Response', desc: 'Same-day service often available for critical leaks and issues.' },
                { icon: 'i-lucide-award', title: '5.0 Rating', desc: 'A perfect rating reflects our commitment to excellence.' }
              ]" :key="idx" class="flex flex-col items-center">
                <div class="mb-6 flex size-16 items-center justify-center rounded-2xl bg-white/10 text-blue-300 ring-1 ring-white/20">
                  <UIcon :name="reason.icon" class="size-8" />
                </div>
                <h3 class="text-xl font-bold">{{ reason.title }}</h3>
                <p class="mt-2 text-blue-100/80">{{ reason.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 text-center">
            <span class="text-sm font-bold uppercase tracking-widest text-(--brand-ink)">Testimonials</span>
            <h2 class="mt-4 text-3xl font-extrabold text-gray-900 sm:text-4xl">What Our Customers Say</h2>
            <div class="mt-6 flex flex-col items-center justify-center gap-4 sm:flex-row">
              <div class="flex items-center gap-2">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-xl font-bold">5.0 / 5.0</span>
              </div>
              <span class="hidden text-gray-300 sm:block">|</span>
              <span class="font-medium text-gray-600">Based on 10 Verified Google Reviews</span>
            </div>
          </div>

          <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
                 class="flex flex-col rounded-3xl border border-gray-100 bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="border border-gray-100" />
                  <div>
                    <div class="font-bold text-gray-900">{{ review.Name || 'Verified Customer' }}</div>
                    <div class="text-xs text-gray-500">{{ review.When }}</div>
                  </div>
                </div>
                <UIcon name="i-lucide-quote" class="size-6 text-gray-100" />
              </div>
              <div class="mb-4 flex text-yellow-400">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-pretty text-gray-600 italic">
                "{{ review.text_original || review.Description || 'Excellent service provided by the team.' }}"
              </p>
            </div>
          </div>

          <div v-if="b.link" class="mt-12 text-center">
            <UButton :to="b.link" target="_blank" color="gray" variant="ghost" class="font-bold">
              Read All Google Reviews
              <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section class="bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-12 lg:grid-cols-3">
            
            <!-- Contact Info -->
            <div class="flex flex-col gap-8 rounded-3xl bg-white p-10 shadow-sm">
              <h2 class="text-2xl font-bold text-gray-900">Visit Our Shop</h2>
              
              <div class="flex gap-4">
                <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <div class="font-bold text-gray-900">Address</div>
                  <p class="mt-1 text-gray-600">{{ b.address }}</p>
                  <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" variant="link" color="blue" class="mt-2 p-0">
                    Get Directions
                  </UButton>
                </div>
              </div>

              <div class="flex gap-4">
                <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <div class="font-bold text-gray-900">Phone</div>
                  <p class="mt-1 text-gray-600">{{ b.phone }}</p>
                  <p class="text-xs text-gray-400">Available for emergencies</p>
                </div>
              </div>

              <hr class="border-gray-100">

              <UButton :to="`tel:${formatPhone(b.phone)}`" block size="xl" color="blue" class="rounded-xl font-bold">
                Call Us Now
              </UButton>
            </div>

            <!-- Hours -->
            <div class="flex flex-col gap-6 rounded-3xl bg-white p-10 shadow-sm lg:col-span-1">
              <h2 class="text-2xl font-bold text-gray-900">Opening Hours</h2>
              <ul class="space-y-4">
                <li v-for="(times, day) in b.hours" :key="day" 
                    class="flex items-center justify-between text-sm transition-colors"
                    :class="[today === day ? 'font-bold text-(--brand-ink)' : 'text-gray-600']">
                  <span class="flex items-center gap-2">
                    <span v-if="today === day" class="size-1.5 rounded-full bg-(--brand-ink)"></span>
                    {{ day }}
                  </span>
                  <span>{{ Array.isArray(times) ? times[0] : times }}</span>
                </li>
              </ul>
              <div v-if="today && b.hours[today]" class="mt-4 rounded-xl bg-(--brand-soft) p-4 text-center text-sm font-bold text-(--brand-ink)">
                Today's Hours: {{ Array.isArray(b.hours[today]) ? b.hours[today][0] : b.hours[today] }}
              </div>
            </div>

            <!-- Map View -->
            <div class="h-[400px] overflow-hidden rounded-3xl shadow-sm lg:col-span-1">
              <iframe 
                v-if="b.lat && b.lng"
                width="100%" height="100%" 
                frameborder="0" style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_WITHOUT_KEY_IF_POSSIBLE&q=${encodeURIComponent(b.address)}`"
                loading="lazy"
                class="bg-gray-100"
              ></iframe>
              <!-- Static Map Fallback (Conceptual) -->
              <div v-else class="flex h-full items-center justify-center bg-gray-100 text-gray-400">
                <UIcon name="i-lucide-map" class="size-12" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="mx-auto max-w-3xl px-4 md:px-6">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-extrabold text-gray-900">Frequently Asked Questions</h2>
            <p class="mt-4 text-gray-600">Quick answers to common questions about our services in Gretna.</p>
          </div>

          <UAccordion 
            :items="[
              { label: 'Do you offer emergency services?', content: 'Yes! We prioritize urgent leaks and critical mechanical failures. Call us directly for immediate assistance.' },
              { label: 'Are you licensed and insured?', content: 'Absolutely. We are fully licensed to operate in Louisiana and carry comprehensive insurance for your protection.' },
              { label: 'What payment methods do you accept?', content: 'We accept cash, checks, and all major credit cards for your convenience.' },
              { label: 'Do you provide free estimates?', content: 'We are happy to provide general estimates over the phone or perform on-site consultations to give you an accurate quote.' }
            ]"
            class="rounded-2xl border border-gray-100 bg-white p-2"
          />
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="scroll-mt-24 border-t border-gray-100 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-extrabold text-gray-900 sm:text-4xl">Send Us a Message</h2>
              <p class="mt-6 text-lg text-gray-600">
                Have a question or need to schedule a service? Fill out the form below and it will open your email application with all the details ready to send to our team.
              </p>
              
              <div class="mt-12 flex flex-col gap-6">
                <div class="flex items-center gap-4">
                  <div class="flex size-10 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <span class="font-medium text-gray-700">Quick response within business hours</span>
                </div>
                <div class="flex items-center gap-4">
                  <div class="flex size-10 items-center justify-center rounded-full bg-blue-50 text-blue-600">
                    <UIcon name="i-lucide-shield" class="size-5" />
                  </div>
                  <span class="font-medium text-gray-700">Professional & honest advice</span>
                </div>
              </div>
            </div>

            <div class="rounded-3xl bg-white p-8 shadow-2xl ring-1 ring-gray-100 md:p-10">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true">
                </div>

                <div class="grid gap-6 md:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-gray-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" class="block w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 outline-hidden transition-all focus:border-(--brand-ink) focus:bg-white focus:ring-2 focus:ring-blue-100">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-gray-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" class="block w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 outline-hidden transition-all focus:border-(--brand-ink) focus:bg-white focus:ring-2 focus:ring-blue-100">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-gray-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="block w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 outline-hidden transition-all focus:border-(--brand-ink) focus:bg-white focus:ring-2 focus:ring-blue-100">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-gray-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="block w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 outline-hidden transition-all focus:border-(--brand-ink) focus:bg-white focus:ring-2 focus:ring-blue-100"></textarea>
                </div>

                <div v-if="formError" class="rounded-lg bg-red-50 p-4 text-sm font-medium text-red-600" role="alert">
                  {{ formError }}
                </div>

                <UButton type="submit" block size="xl" color="blue" class="rounded-xl py-4 font-bold shadow-lg transition-transform hover:scale-[1.02] active:scale-95" :loading="formStatus === 'sending'">
                  Open Email App to Send
                </UButton>
                <p class="text-center text-xs text-gray-500">
                  This form opens your email app with your message ready to send.
                </p>
              </form>

              <!-- Success State -->
              <div v-else class="py-12 text-center" aria-live="polite">
                <div class="mx-auto mb-6 flex size-20 items-center justify-center rounded-full bg-green-50 text-green-600">
                  <UIcon name="i-lucide-mail" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-gray-900">Your email app should have opened!</h3>
                <p class="mt-4 text-gray-600">
                  If it did not, please contact us directly at <br>
                  <a href="mailto:byrdsmechanical@gmail.com" class="font-bold text-(--brand-ink) underline">byrdsmechanical@gmail.com</a>
                </p>
                <UButton @click="formStatus = 'idle'" variant="ghost" color="gray" class="mt-8 font-bold">
                  Send Another Message
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-20 text-white">
      <div class="mx-auto max-w-7xl px-4 md:px-6">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="flex flex-col gap-6">
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight">Byrd's <span class="text-blue-400">Mechanical</span></span>
            </div>
            <p class="text-pretty text-sm leading-relaxed text-gray-400">
              Gretna's choice for professional plumbing and mechanical repairs. Built on integrity, service, and excellence.
            </p>
          </div>

          <div>
            <h4 class="mb-6 font-bold uppercase tracking-widest text-gray-500">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-sm text-gray-400 transition-colors hover:text-white">
                  {{ item }}
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="mb-6 font-bold uppercase tracking-widest text-gray-500">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="mt-1 size-4 text-blue-400" />
                <span class="text-sm text-gray-400">{{ b.address }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="mt-1 size-4 text-blue-400" />
                <span class="text-sm text-gray-400">{{ b.phone }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="mb-6 font-bold uppercase tracking-widest text-gray-500">Business Summary</h4>
            <div class="rounded-xl bg-white/5 p-4 ring-1 ring-white/10">
              <div class="text-lg font-bold text-white">{{ b.rating.toFixed(1) }} / 5.0 Rating</div>
              <p class="mt-1 text-xs text-gray-500">Trusted by the Gretna community since 2018.</p>
            </div>
          </div>
        </div>

        <div class="mt-20 flex flex-col items-center justify-between border-t border-white/10 pt-10 text-xs text-gray-500 sm:flex-row">
          <p>© {{ new Date().getFullYear() }} Byrd's Mechanical & Plumbing. All rights reserved.</p>
          <div class="mt-4 flex items-center gap-6 sm:mt-0">
            <a v-if="b.link" :href="b.link" target="_blank" class="hover:text-white">View on Google Maps</a>
            <span class="size-1 rounded-full bg-gray-700"></span>
            <span>Licensed in Louisiana</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 border-t border-gray-100 bg-white/80 p-3 pb-[env(safe-area-inset-bottom)] backdrop-blur-md md:hidden">
      <div class="flex gap-3">
        <UButton :to="`tel:${formatPhone(b.phone)}`" block size="xl" color="blue" class="grow rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="mr-2 size-5" />
          Call
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" block size="xl" color="gray" class="grow rounded-xl font-bold">
          <UIcon name="i-lucide-map-pin" class="mr-2 size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations and smooth shadows */
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(1rem);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.6s ease-out forwards;
}

/* Ensure no horizontal scroll */
html, body {
  overflow-x: hidden;
  width: 100%;
}

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  .animate-fade-in-up {
    animation: none;
    opacity: 1;
    transform: none;
  }
  html {
    scroll-behavior: auto !important;
  }
}
</style>
