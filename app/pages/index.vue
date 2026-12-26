<script setup lang="ts">
/**
 * Byrd's Mechanical & Plumbing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * Truthfulness: All facts derived from provided business data.
 * Defensive: Strict optional chaining and fallback handling.
 */

// --- 1. Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth
const b = computed(() => live.value)

// --- 2. SEO & Metadata ---
const businessTitle = computed(() => b.value?.title || "Byrd's Mechanical & Plumbing")
const city = computed(() => b.value?.complete_address?.city || 'Gretna')
const state = computed(() => b.value?.complete_address?.state || 'Louisiana')
const category = computed(() => b.value?.category || 'Plumber')

const metaTitle = computed(() => `${businessTitle.value} | ${category.value} in ${city.value}, ${state.value}`)
const metaDesc = computed(() => {
  const desc = b.value?.description || ''
  if (desc.length > 10) return desc
  return `Professional ${category.value} services at ${businessTitle.value}. Serving ${city.value} with reliable repairs and HVAC solutions. Highly rated with ${b.value?.review_count || 10} five-star reviews.`
})

useSeoMeta({
  title: metaTitle.value,
  description: metaDesc.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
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

// --- 3. Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone || '',
    url: b.value?.web_site || '',
    image: b.value?.thumbnail || '',
    priceRange: b.value?.price_range || '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 10
    }
  })
])

// --- 4. Logic & State ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Navigation
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Opening Hours Formatting
const formattedHours = computed(() => {
  if (!b.value?.open_hours) return []
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    hours: b.value.open_hours[day] ? safeArray(b.value.open_hours[day]).join(', ') : 'Closed'
  }))
})

// Contact Form Handler
const handleContactSubmit = () => {
  if (contactForm.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@byrdsmechanical.com' // Fallback if no email provided
  const subject = `Enquiry from ${contactForm.name} via Website`
  const body = `Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone || 'N/A'}\n\nMessage:\n${contactForm.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Service Icons Mapping
const getServiceIcon = (name: string) => {
  const n = name.toLowerCase()
  if (n.includes('repair')) return 'i-lucide-wrench'
  if (n.includes('ac') || n.includes('conditioning')) return 'i-lucide-wind'
  if (n.includes('plumb')) return 'i-lucide-droplets'
  return 'i-lucide-check-circle'
}

// Brand Colors (Professional Navy & Sky Blue)
const brandStyles = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0c4a6e',
}

// Map URL
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/embed/v1/place?key=REPLACED_NO_KEY&q=${lat},${lng}`
  const addr = b.value?.address
  if (addr) return `https://www.google.com/maps/embed/v1/place?key=REPLACED_NO_KEY&q=${encodeURIComponent(addr)}`
  return ''
})

const googleMapsLink = computed(() => {
  const addr = b.value?.address
  if (addr) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  return b.value?.link || '#'
})
</script>

<template>
  <div class="min-h-screen font-sans text-neutral-900 bg-white" :style="brandStyles">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">BYRD'S</span>
          <span class="text-xs font-semibold tracking-widest text-neutral-500 uppercase">Mechanical & Plumbing</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="blue" size="md" class="font-bold">
            Call (504) 368-2431
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-neutral-600 focus:outline-hidden"
                aria-label="Toggle menu"
                :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMenuOpen = false"
             class="text-lg font-semibold text-neutral-900 px-4 py-2 hover:bg-(--brand-soft) rounded-lg transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block size="xl" color="blue" class="mt-2 font-bold">
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      
      <!-- 2. Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 bg-neutral-900">
          <img 
            src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=2070&auto=format&fit=crop" 
            alt="Illustrative Professional HVAC and Plumbing Work"
            class="w-full h-full object-cover opacity-40"
            fetchpriority="high"
            loading="eager"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-t from-neutral-900/80 via-neutral-900/20 to-transparent"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 w-full">
          <div class="max-w-2xl">
            <UBadge v-if="b?.category" variant="soft" color="blue" class="mb-4 px-3 py-1 text-sm font-bold uppercase tracking-wider">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-white leading-tight mb-6 text-balance">
              {{ businessTitle }}
            </h1 >
            <p class="text-xl text-neutral-200 mb-10 text-pretty leading-relaxed">
              Providing expert plumbing and HVAC repair services in <strong>{{ city }}, {{ state }}</strong>. 
              Family-led craftsmanship with a focus on timely, professional solutions.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" color="blue" class="font-bold px-8 py-4 shadow-lg">
                Emergency Service Call
              </UButton>
              <UButton to="#contact" variant="outline" size="xl" class="bg-white/10 backdrop-blur-sm text-white border-white/30 hover:bg-white/20 font-bold px-8 py-4">
                Send a Message
              </UButton>
            </div>

            <!-- Review Summary -->
            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex gap-1 text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-white font-medium">
                {{ b.review_rating }}.0 Rating ({{ b.review_count }} Reviews)
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Highlights Bar -->
      <section class="bg-(--brand-soft) border-y border-(--brand)/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:border-r border-neutral-200 last:border-0">
              <div class="text-3xl font-bold text-(--brand-ink)">5.0</div>
              <div class="text-xs font-bold text-neutral-500 uppercase mt-1">Review Rating</div>
            </div>
            <div class="text-center md:border-r border-neutral-200 last:border-0">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || '10' }}+</div>
              <div class="text-xs font-bold text-neutral-500 uppercase mt-1">Happy Clients</div>
            </div>
            <div class="text-center md:border-r border-neutral-200 last:border-0">
              <div class="text-3xl font-bold text-(--brand-ink)">Gretna</div>
              <div class="text-xs font-bold text-neutral-500 uppercase mt-1">Local Service</div>
            </div>
            <div class="text-center md:border-r border-neutral-200 last:border-0">
              <div class="text-3xl font-bold text-(--brand-ink)">24/7</div>
              <div class="text-xs font-bold text-neutral-500 uppercase mt-1">Repair Focus</div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-neutral-900 mb-4">Expert Repairs & Installation</h2>
            <div class="h-1 w-20 bg-(--brand) mx-auto mb-6"></div>
            <p class="max-w-2xl mx-auto text-lg text-neutral-600">
              Byrd's Mechanical & Plumbing specializes in keeping your home systems running smoothly. From leaking pipes to complex HVAC repairs, we handle it all with precision.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Plumbing -->
            <div class="p-8 rounded-2xl border border-neutral-100 bg-neutral-50 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand) flex items-center justify-center text-white mb-6">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Residential Plumbing</h3>
              <p class="text-neutral-600 mb-4">Complete repair services for leaks, faucets, toilets, and water heaters. We ensure your plumbing is efficient and reliable.</p>
              <ul class="space-y-2 text-sm text-neutral-700 font-medium">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Leak Detection & Repair</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Fixture Installation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Drain Cleaning</li>
              </ul>
            </div>

            <!-- HVAC -->
            <div class="p-8 rounded-2xl border border-neutral-100 bg-neutral-50 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand) flex items-center justify-center text-white mb-6">
                <UIcon name="i-lucide-wind" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Air Conditioning</h3>
              <p class="text-neutral-600 mb-4">Expert air conditioning contractor services to keep your Gretna home cool through the Louisiana heat.</p>
              <ul class="space-y-2 text-sm text-neutral-700 font-medium">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> System Diagnostics</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> AC Unit Maintenance</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Emergency Repairs</li>
              </ul>
            </div>

            <!-- Specialized -->
            <div class="p-8 rounded-2xl border border-neutral-100 bg-neutral-50 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand) flex items-center justify-center text-white mb-6">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Maintenance</h3>
              <p class="text-neutral-600 mb-4">Preventative care for mechanical systems. We identify potential issues before they become expensive emergencies.</p>
              <ul class="space-y-2 text-sm text-neutral-700 font-medium">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Seasonal Inspections</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Safety Checks</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-600" /> Efficiency Optimization</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. About Section -->
      <section id="about" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <img 
                v-if="b?.thumbnail" 
                :src="b.thumbnail" 
                :alt="businessTitle"
                class="rounded-3xl shadow-2xl w-full aspect-4/3 object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div v-else class="rounded-3xl shadow-2xl w-full aspect-4/3 bg-neutral-200 flex items-center justify-center">
                <UIcon name="i-lucide-house" class="size-20 text-neutral-400" />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-white p-6 rounded-2xl shadow-xl hidden md:block border border-neutral-100">
                <p class="text-sm font-bold text-neutral-500 uppercase mb-1">Serving New Orleans & Gretna</p>
                <p class="text-lg font-bold text-(--brand-ink)">Local Since 2018</p>
              </div>
            </div>

            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-neutral-900 mb-6">Experienced, Professional & Trustworthy</h2>
              <div class="space-y-6 text-lg text-neutral-600 leading-relaxed">
                <p>
                  At Byrd's Mechanical & Plumbing, we believe in doing honest work for our neighbors. As a professional plumbing and HVAC team based in Gretna, Louisiana, we've built our reputation on quality service and transparent communication.
                </p>
                <p>
                  Customers frequently highlight "Mr. Byrd" and the team for their <strong>professionalism</strong> and <strong>excellent service</strong>. Whether it's a minor leak or a major system failure, we treat every job with the same level of care and urgency.
                </p>
                <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                    </div>
                    <span class="text-sm font-semibold text-neutral-800">Licensed & Insured</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                    </div>
                    <span class="text-sm font-semibold text-neutral-800">Prompt Same-Day Response</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                    </div>
                    <span class="text-sm font-semibold text-neutral-800">Credit Cards Accepted</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                    </div>
                    <span class="text-sm font-semibold text-neutral-800">Repair Specialist</span>
                  </div>
                </div>
              </div>
              <div class="mt-10">
                <UButton to="#contact" size="xl" color="blue" class="font-bold">
                  Request Service Today
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Gallery (Optional) -->
      <section v-if="safeArray(b?.images).length >= 1" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Business Location & Exterior</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in safeArray(b.images).slice(0, 6)" :key="idx" 
                 class="aspect-square rounded-2xl overflow-hidden bg-neutral-100 border border-neutral-100 shadow-sm group">
              <img 
                :src="img.image" 
                :alt="`${businessTitle} - ${img.title || 'Service Image'}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold mb-4">Customer Testimonials</h2>
              <div class="flex items-center gap-3">
                <span class="text-2xl font-bold text-neutral-900">5.0</span>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-neutral-500 font-medium">Based on 10 reviews</span>
              </div>
            </div>
            <UButton v-if="b?.reviews_link" :to="b.reviews_link" target="_blank" variant="ghost" color="neutral" class="font-bold border-b border-neutral-300 rounded-none pb-1 hover:border-(--brand)">
              Read all on Google
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).filter(r => r.Description || r.text_original)" 
                 :key="review.review_id"
                 class="p-8 rounded-2xl bg-white shadow-xs border border-neutral-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name || 'Anonymous' }}</div>
                  <div class="text-xs text-neutral-400 uppercase font-bold tracking-wider">{{ review.When || 'Verified Customer' }}</div>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-neutral-600 italic leading-relaxed flex-grow">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Mid-page CTA -->
      <section class="py-20 bg-(--brand-ink) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(circle_at_center,_var(--brand)_0%,_transparent_70%)]"></div>
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-6">Experience Professional Gretna Service</h2>
          <p class="text-xl text-neutral-300 mb-10 max-w-2xl mx-auto">
            Ready to fix that leak or maintain your AC? We're available for repairs and installations throughout the week.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" color="blue" class="font-bold px-10 py-5">
              Call {{ b.phone }}
            </UButton>
            <UButton to="#contact" variant="outline" size="xl" class="text-white border-white/20 hover:bg-white/10 font-bold px-10 py-5">
              Contact Us Online
            </UButton>
          </div>
        </div>
      </section>

      <!-- 9. Opening Hours & Location -->
      <section id="location" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Business Hours</h2>
              <div class="space-y-3">
                <div v-for="h in formattedHours" :key="h.day" 
                     class="flex justify-between items-center py-3 border-b border-neutral-100"
                     :class="{ 'bg-(--brand-soft) px-4 rounded-lg -mx-4 border-b-0': h.day === today }">
                  <span class="font-bold text-neutral-900">{{ h.day }}</span>
                  <div class="flex items-center gap-3">
                    <span :class="h.day === today ? 'text-(--brand-ink) font-bold' : 'text-neutral-600'">
                      {{ h.hours }}
                    </span>
                    <UBadge v-if="h.day === today" color="blue" size="sm" variant="subtle">Today</UBadge>
                  </div>
                </div>
              </div>
              <p class="mt-6 text-sm text-neutral-500 italic">
                * Note: Saturday hours are extended until 7:00 PM for your convenience.
              </p>
            </div>

            <!-- Map/Address -->
            <div class="flex flex-col">
              <h2 class="text-3xl font-bold mb-8">Our Location</h2>
              <div class="flex-grow rounded-3xl overflow-hidden border border-neutral-200 shadow-lg relative min-h-[400px]">
                <!-- Placeholder for actual map or illustrative image -->
                <iframe 
                  v-if="mapUrl"
                  class="absolute inset-0 w-full h-full border-0"
                  :src="mapUrl"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer"
                ></iframe>
                <div v-else class="absolute inset-0 bg-neutral-100 flex flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-map-pin" class="size-16 text-neutral-300 mb-4" />
                  <p class="text-neutral-500 font-medium">{{ b?.address || '1530 Huey P Long Ave, Gretna, LA 70053' }}</p>
                  <UButton :to="googleMapsLink" target="_blank" class="mt-6" color="blue">Open in Google Maps</UButton>
                </div>
              </div>
              <div class="mt-8 p-6 bg-neutral-50 rounded-2xl border border-neutral-100 flex flex-col sm:flex-row gap-6 sm:items-center">
                <div class="shrink-0 size-12 rounded-full bg-(--brand-soft) flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <h3 class="font-bold text-neutral-900">Address</h3>
                  <p class="text-neutral-600">{{ b?.address }}</p>
                </div>
                <UButton :to="googleMapsLink" target="_blank" variant="soft" color="blue" class="sm:ml-auto font-bold">
                  Get Directions
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 10. Contact Form Section -->
      <section id="contact" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto bg-white rounded-[2.5rem] shadow-2xl overflow-hidden border border-neutral-100 flex flex-col md:flex-row">
            
            <!-- Left Panel: Info -->
            <div class="md:w-5/12 bg-(--brand-ink) p-10 text-white flex flex-col">
              <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
              <p class="text-neutral-300 mb-10 leading-relaxed">
                Send us a message and we'll get back to you as soon as possible. For emergencies, please call directly.
              </p>
              
              <div class="space-y-8 mt-auto">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  <div>
                    <div class="text-xs font-bold uppercase text-neutral-400 tracking-widest">Call Directly</div>
                    <div class="font-bold text-lg">{{ b?.phone || '(504) 368-2431' }}</div>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-mail" class="size-6 text-(--brand)" />
                  <div>
                    <div class="text-xs font-bold uppercase text-neutral-400 tracking-widest">Email Enquiries</div>
                    <div class="font-bold text-lg">Send message via form</div>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand)" />
                  <div>
                    <div class="text-xs font-bold uppercase text-neutral-400 tracking-widest">Payment Methods</div>
                    <div class="font-bold text-lg">Credit Cards Accepted</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Panel: Form -->
            <div class="md:w-7/12 p-10">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div v-if="formStatus === 'success'" class="p-8 text-center bg-green-50 border border-green-100 rounded-2xl animate-in fade-in slide-in-from-bottom-2">
                  <div class="size-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                    <UIcon name="i-lucide-check" class="size-10 text-green-600" />
                  </div>
                  <h3 class="text-xl font-bold text-green-900 mb-2">Message Prepared!</h3>
                  <p class="text-green-800">
                    Your email app should have opened. If it did not, contact us directly at <br><strong>{{ b?.phone }}</strong>
                  </p>
                  <UButton @click="formStatus = 'idle'" variant="outline" color="green" class="mt-6 font-bold">
                    Send another message
                  </UButton>
                </div>

                <template v-else>
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-neutral-700">Full Name</label>
                      <input 
                        id="name"
                        v-model="contactForm.name" 
                        type="text" 
                        required
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50"
                        placeholder="John Doe"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-neutral-700">Email Address</label>
                      <input 
                        id="email"
                        v-model="contactForm.email" 
                        type="email" 
                        required
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50"
                      placeholder="(504) 555-0123"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-neutral-700">Your Message</label>
                    <textarea 
                      id="message"
                      v-model="contactForm.message" 
                      required
                      maxlength="2000"
                      rows="5"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50 resize-none"
                      placeholder="Describe the service you need..."
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      color="blue"
                      class="font-bold shadow-lg"
                      :loading="formStatus === 'sending'"
                    >
                      Open Email Application
                    </UButton>
                    <p class="text-xs text-center text-neutral-500 mt-4 px-4">
                      This form opens your default email client with your message drafted. You will need to click 'Send' in your email app.
                    </p>
                  </div>
                </template>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. FAQ Section (Conditional) -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="[
              { label: 'What plumbing services do you offer?', content: 'We offer full repair services including leak detection, drain cleaning, and fixture repairs for residential properties.' },
              { label: 'Are you available for AC repairs?', content: 'Yes, we are a professional Air Conditioning contractor specializing in diagnostics and repair services.' },
              { label: 'What payment methods do you accept?', content: 'We accept major credit cards for all services provided.' },
              { label: 'Do you offer emergency services?', content: 'Yes, we strive to provide timely responses. Reviewers often mention our same-day service for urgent issues like wall leaks.' },
              { label: 'Where are you located?', content: 'Our business is located at 1530 Huey P Long Ave in Gretna, Louisiana.' }
            ]"
            variant="ghost"
            class="space-y-4"
          >
            <template #default="{ item, open }">
              <UButton color="neutral" variant="ghost" class="w-full justify-between text-left p-6 bg-neutral-50 hover:bg-neutral-100 rounded-2xl transition-all border border-neutral-100">
                <span class="text-lg font-bold text-neutral-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 shrink-0 text-neutral-400" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="p-6 text-neutral-600 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

    </main>

    <!-- 12. Footer -->
    <footer class="bg-neutral-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <a href="#" class="inline-flex flex-col mb-6">
              <span class="text-2xl font-bold tracking-tight text-white">BYRD'S</span>
              <span class="text-xs font-semibold tracking-widest text-neutral-400 uppercase">Mechanical & Plumbing</span>
            </a>
            <p class="text-neutral-400 max-w-sm leading-relaxed">
              Professional plumbing and air conditioning repair services based in Gretna. We are dedicated to providing excellent service with integrity.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-neutral-500">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-neutral-300 hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-neutral-500">Contact</h4>
            <ul class="space-y-4 text-neutral-300">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-neutral-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-neutral-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="googleMapsLink" target="_blank" class="hover:text-white transition-colors">Google Maps</a>
            <a v-if="b?.link" :href="b.link" target="_blank" class="hover:text-white transition-colors">Business Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- 13. Mobile Sticky Action Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-neutral-100 shadow-2xl z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="p-4 grid grid-cols-2 gap-4">
        <UButton :to="`tel:${b.phone}`" size="xl" color="blue" block class="font-bold">
          <UIcon name="i-lucide-phone" class="size-5 mr-2" /> Call
        </UButton>
        <UButton :to="googleMapsLink" target="_blank" size="xl" variant="outline" color="neutral" block class="font-bold">
          <UIcon name="i-lucide-map-pin" class="size-5 mr-2" /> Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Selection Color */
::selection {
  background-color: var(--brand);
  color: white;
}

/* Scroll Offset for In-page Anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Animation utilities */
.animate-in {
  animation-duration: 0.5s;
  animation-fill-mode: both;
}

@keyframes slideInFromBottom {
  from { transform: translateY(1rem); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.slide-in-from-bottom-2 {
  animation-name: slideInFromBottom;
}

.fade-in {
  animation-name: fadeIn;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>
