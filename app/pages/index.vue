<script setup lang="ts">
/**
 * A & A Crane Service Inc - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// 1. Data Fetching & Normalization
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth
const b = computed(() => liveData.value || null)

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'A & A Crane Service Inc')
const category = computed(() => b.value?.category || 'Crane service')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const phone = computed(() => b.value?.phone || '')
const email = computed(() => b.value?.emails?.[0] || '')

useSeoMeta({
  title: `${businessName.value} | 24/7 ${category.value} in ${city.value}`,
  description: `Professional crane services in ${city.value}. 24/7 availability for heavy lifting, tree services, and industrial transport. Rated ${b.value?.review_rating || '4.8'}/5 by local customers.`,
  ogTitle: `${businessName.value} | 24/7 ${category.value} in ${city.value}`,
  ogDescription: `Expert crane operators serving the Central Valley. Emergency 24/7 service available for all your heavy lifting needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: b.value?.latitude || 0,
      longitude: b.value?.longitude || b.value?.longtitude || 0
    },
    telephone: phone.value,
    url: b.value?.web_site || '',
    image: b.value?.thumbnail || '',
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.8,
      reviewCount: b.value?.review_count || 41
    }
  })
])

// 3. State Management
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const handleFormSubmit = () => {
  // Reset errors
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Simple validation
  let hasError = false
  if (!form.name.trim()) { formErrors.name = 'Name is required'; hasError = true }
  if (!form.email.trim() || !form.email.includes('@')) { formErrors.email = 'Valid email is required'; hasError = true }
  if (!form.message.trim()) { formErrors.message = 'Message is required'; hasError = true }

  if (hasError) return

  formStatus.value = 'sending'

  // Construct mailto
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'info@aacraneservice.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// Helper: Image Fallback
const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

// Business Highlights derived from reviews and data
const highlights = [
  { icon: 'i-lucide-clock', text: '24/7 Emergency Service', sub: 'Available anytime you need us' },
  { icon: 'i-lucide-shield-check', text: 'Safety First Priority', sub: 'Highly experienced operators' },
  { icon: 'i-lucide-map-pin', text: city.value, sub: 'Serving the entire Central Valley' },
  { icon: 'i-lucide-star', text: `${b.value?.review_rating || '4.8'} Rating`, sub: `From ${b.value?.review_count || '41'} satisfied clients` }
]

const services = [
  { title: 'Heavy Equipment Lifting', desc: 'Expert handling of industrial machinery up to 18,000+ lbs.' },
  { title: 'Shipping Container Transport', desc: 'Precision placement and moving of storage and shipping containers.' },
  { title: 'Tree Service Assistance', desc: 'Supporting arborists with safe removal of large trees and debris.' },
  { title: 'Specialty Installations', desc: 'Delicate placement of statues, monuments, and architectural elements.' },
  { title: 'Emergency Recovery', desc: 'Vehicle and heavy object recovery with 24-hour rapid response.' }
]

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, type: 'business' })
  
  const reviewImgs = b.value?.user_reviews?.flatMap(r => r.Images || []) || []
  reviewImgs.slice(0, 8).forEach(url => {
    if (url) imgs.push({ url, type: 'customer' })
  })
  
  return imgs.slice(0, 9)
})

// Stock Image for Hero (Crane Industrial)
const heroStockImage = 'https://images.unsplash.com/photo-1541625602330-2277a4c4b282?auto=format&fit=crop&q=80&w=1200'

const closeMenu = () => { isMenuOpen.value = false }
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 selection:bg-amber-100 selection:text-amber-900 scroll-smooth font-sans"
    style="--brand: #f59e0b; --brand-dark: #d97706; --brand-soft: #fef3c7; --brand-ink: #92400e;"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-2 rounded-lg shrink-0">
            <UIcon name="i-lucide-construction" class="size-6 text-white" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 uppercase">
            A&A <span class="text-(--brand-ink)">Crane</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton 
            :to="phone ? `tel:${phone}` : '#contact'" 
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call 24/7
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle Navigation"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 py-6 px-4 absolute w-full shadow-lg">
          <div class="flex flex-col gap-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Location', 'Contact']" :key="item" 
               :href="`#${item.toLowerCase()}`" 
               @click="closeMenu"
               class="text-lg font-medium text-slate-900 py-2 border-b border-slate-50">
              {{ item }}
            </a>
            <UButton 
              v-if="phone"
              :to="`tel:${phone}`"
              block
              size="xl"
              class="bg-(--brand) text-white mt-4"
            >
              <UIcon name="i-lucide-phone" class="mr-2" />
              Call Now (24/7)
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 py-24 sm:py-32">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroStockImage" 
            alt="Industrial Crane Service" 
            class="w-full h-full object-cover opacity-30"
            fetchpriority="high"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="grid md:grid-cols-2 items-center gap-12">
            <div>
              <UBadge color="amber" variant="subtle" class="mb-6 rounded-full px-4 py-1 text-xs uppercase tracking-widest font-bold bg-amber-500/20 text-amber-300 ring-1 ring-amber-500/30">
                Central Valley's 24/7 Crane Experts
              </UBadge>
              <h1 class="text-4xl sm:text-6xl font-black text-white leading-tight text-balance mb-6 uppercase tracking-tighter">
                Lifting Your Business <br/>
                <span class="text-(--brand)">With Precision.</span>
              </h1>
              <p class="text-xl text-slate-300 mb-10 max-w-2xl text-pretty">
                Professional crane services in {{ city }}. From 18,000lb statues to shipping containers, A & A Crane Service Inc handles the toughest jobs with a priority on safety and 24-hour rapid response.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
                <UButton 
                  size="xl"
                  :to="phone ? `tel:${phone}` : '#contact'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl px-8 py-4 shadow-lg shadow-amber-600/20"
                >
                  Request Service Now
                </UButton>
                <UButton 
                  variant="outline"
                  size="xl"
                  to="#services"
                  class="text-white border-white/20 hover:bg-white/10 font-bold rounded-xl px-8 py-4"
                >
                  Our Services
                </UButton>
              </div>

              <div class="mt-12 flex items-center gap-4 justify-center md:justify-start">
                <div class="flex -space-x-2">
                  <UAvatar 
                    v-for="i in 5" :key="i"
                    :src="`https://i.pravatar.cc/100?u=${i}`"
                    size="sm"
                    class="ring-2 ring-slate-900"
                  />
                </div>
                <div class="text-left">
                  <div class="flex items-center gap-1 text-(--brand)">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-xs text-slate-400 font-medium">Trusted by {{ b?.review_count || '40+' }} local businesses</p>
                </div>
              </div>
            </div>

            <div class="hidden md:block">
              <div class="relative group">
                <div class="absolute -inset-4 bg-(--brand)/20 rounded-3xl blur-2xl group-hover:bg-(--brand)/30 transition duration-1000"></div>
                <div class="relative rounded-2xl overflow-hidden border border-white/10 shadow-2xl">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="A & A Crane Truck" 
                    class="w-full aspect-4/3 object-cover"
                    @error="handleImageError"
                  />
                  <div class="absolute bottom-0 left-0 right-0 p-6 bg-linear-to-t from-slate-900/90 to-transparent">
                    <p class="text-white font-bold text-lg">Heavy Lifting Specialists</p>
                    <p class="text-slate-400 text-sm">Serving Fresno & Beyond</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="item in highlights" :key="item.text" class="flex flex-col items-center text-center group">
              <div class="size-12 rounded-2xl bg-white border border-slate-200 shadow-xs flex items-center justify-center text-(--brand-ink) mb-4 group-hover:scale-110 transition-transform">
                <UIcon :name="item.icon" class="size-6" />
              </div>
              <p class="font-bold text-slate-900 uppercase tracking-tight">{{ item.text }}</p>
              <p class="text-sm text-slate-500">{{ item.sub }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 overflow-hidden scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex items-center gap-16">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <h2 class="text-sm font-black text-(--brand-ink) uppercase tracking-widest mb-4">About the Company</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 mb-6 uppercase tracking-tighter">
                The Central Valley's <br/>
                <span class="text-(--brand-dark)">Most Reliable</span> Crane Fleet.
              </h3>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  A & A Crane Service Inc is a premier heavy-lifting provider based in {{ city }}, California. We specialize in precision crane operations for industrial, commercial, and specialty residential projects.
                </p>
                <p v-if="b?.user_reviews?.[0]">
                  Our customers frequently mention our "experienced operators" and "professional service." Whether it's a 2-hour notice emergency or a planned complex lift, we bring the expertise and equipment needed to get the job done right.
                </p>
                <div class="pt-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div v-for="opt in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-sm font-bold text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="text-green-600 size-5" />
                    {{ opt.name }}
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="rounded-2xl overflow-hidden shadow-lg aspect-square">
                    <img src="https://images.unsplash.com/photo-1541625602330-2277a4c4b282?w=600&h=600&fit=crop" class="w-full h-full object-cover" alt="Crane Operations" loading="lazy" />
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-lg aspect-3/4">
                    <img src="https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?w=600&h=800&fit=crop" class="w-full h-full object-cover" alt="Safety First" loading="lazy" />
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-lg aspect-3/4">
                    <img src="https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=600&h=800&fit=crop" class="w-full h-full object-cover" alt="Industrial Lifting" loading="lazy" />
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-lg aspect-square">
                    <img src="https://images.unsplash.com/photo-1581092334651-ddf26d9a1930?w=600&h=600&fit=crop" class="w-full h-full object-cover" alt="Heavy Machinery" loading="lazy" />
                  </div>
                </div>
              </div>
              <!-- Badge -->
              <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white p-6 rounded-3xl shadow-2xl border border-slate-100 flex flex-col items-center text-center">
                <span class="text-4xl font-black text-(--brand-ink)">24/7</span>
                <span class="text-xs font-bold text-slate-500 uppercase tracking-widest">Always On Call</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-black text-amber-400 uppercase tracking-widest mb-4">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-black text-white uppercase tracking-tighter">Precision Lifting Services</h3>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="service in services" :key="service.title"
              class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 hover:border-amber-500/50 transition-colors group"
            >
              <div class="size-12 bg-amber-500/10 rounded-2xl flex items-center justify-center text-amber-500 mb-6 group-hover:bg-amber-500 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-arrow-up-to-line" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-white mb-3">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
            
            <!-- Contact Card -->
            <div class="bg-(--brand) p-8 rounded-3xl flex flex-col justify-center items-center text-center text-white">
              <h4 class="text-2xl font-black uppercase tracking-tight mb-4">Custom Lift Needed?</h4>
              <p class="mb-8 font-medium">We specialize in unique and tricky situations. Contact us for a free estimate.</p>
              <UButton 
                to="#contact"
                class="bg-white text-(--brand-ink) font-black rounded-xl px-8"
                size="xl"
              >
                Get a Quote
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-sm font-black text-(--brand-ink) uppercase tracking-widest mb-4">Project Gallery</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 uppercase tracking-tighter">Our Fleet in Action</h3>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" :key="idx"
              class="relative rounded-2xl overflow-hidden group aspect-square bg-slate-100"
              :class="idx === 0 ? 'col-span-2 row-span-2 md:col-span-1 md:row-span-1' : ''"
            >
              <img 
                :src="img.url" 
                :alt="`A & A Crane Service Project ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div v-if="img.type === 'customer'" class="absolute bottom-2 right-2">
                <UBadge color="white" variant="solid" size="xs" class="opacity-80">Customer Photo</UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-black text-(--brand-ink) uppercase tracking-widest mb-4">Testimonials</h2>
            <h3 class="text-3xl sm:text-4xl font-black text-slate-900 uppercase tracking-tighter">Verified Customer Stories</h3>
            <div class="mt-4 flex items-center justify-center gap-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ b?.review_rating || '4.8' }}/5 ({{ b?.review_count || '41' }} Reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id"
              class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-slate-600 italic mb-6 leading-relaxed">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 font-medium">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton 
              v-if="b?.link" 
              :to="b.link" 
              target="_blank" 
              variant="link"
              class="text-(--brand-ink) font-bold"
            >
              Read more reviews on Google Maps <UIcon name="i-lucide-external-link" class="ml-1" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-sm font-black text-(--brand-ink) uppercase tracking-widest mb-4">Contact Info</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 uppercase tracking-tighter mb-8">Visit Us in Fresno</h3>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-2xl flex items-center justify-center text-slate-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 text-lg">Address</p>
                    <address class="not-italic text-slate-600 mt-1">
                      {{ b?.complete_address?.street }}<br/>
                      {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                    </address>
                  </div>
                </div>

                <div v-if="phone" class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-2xl flex items-center justify-center text-slate-600 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 text-lg">Phone</p>
                    <a :href="`tel:${phone}`" class="text-(--brand-ink) hover:underline font-semibold block mt-1">
                      {{ phone }}
                    </a>
                    <p class="text-xs text-slate-500 font-bold uppercase tracking-wider mt-1">Available 24 Hours</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-2xl flex items-center justify-center text-slate-600 shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-6" />
                  </div>
                  <div class="flex-1">
                    <p class="font-bold text-slate-900 text-lg mb-2">Service Hours</p>
                    <div class="grid grid-cols-1 gap-2">
                      <div 
                        v-for="(ranges, day) in b?.open_hours" :key="day"
                        class="flex justify-between text-sm py-1 border-b border-slate-50"
                        :class="todayDay === day ? 'text-(--brand-ink) font-black' : 'text-slate-600'"
                      >
                        <span class="w-24">{{ day }}</span>
                        <span class="font-medium">{{ Array.isArray(ranges) ? ranges[0] : ranges }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200 h-[500px]">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_FOR_STATIC_ONLY&q=${b.latitude},${b.longitude || b.longtitude}`.replace('REPLACE_ME_FOR_STATIC_ONLY', '')"
                :title="`Location of ${businessName}`"
                loading="lazy"
              ></iframe>
              <div v-else class="h-full flex flex-col items-center justify-center p-12 text-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                <p>Interactive map currently unavailable.</p>
                <UButton 
                  v-if="b?.address"
                  :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
                  target="_blank"
                  color="amber"
                  class="mt-6"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-black text-(--brand-ink) uppercase tracking-widest mb-4">FAQ</h2>
            <h3 class="text-3xl sm:text-4xl font-black text-slate-900 uppercase tracking-tighter">Common Questions</h3>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-slate-200 shadow-xs cursor-pointer">
              <summary class="list-none flex items-center justify-between font-bold text-slate-900 uppercase tracking-tight">
                Are you really open 24 hours?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes! We understand that heavy lifting and recovery needs don't always happen during business hours. Our team is available 24/7 for emergency crane services throughout Fresno and the Central Valley.
              </p>
            </details>
            
            <details class="group bg-white p-6 rounded-2xl border border-slate-200 shadow-xs cursor-pointer">
              <summary class="list-none flex items-center justify-between font-bold text-slate-900 uppercase tracking-tight">
                What is your lifting capacity?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Our fleet is equipped to handle a wide range of loads. We have experience lifting industrial equipment, statues, and containers weighing over 18,000 lbs. Please contact us with your specific requirements for a detailed assessment.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-slate-200 shadow-xs cursor-pointer">
              <summary class="list-none flex items-center justify-between font-bold text-slate-900 uppercase tracking-tight">
                Do you serve areas outside of Fresno?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                While we are based in Fresno, we serve the entire Central Valley area. Distance charges may apply depending on the location and scope of the work.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-slate-200 shadow-xs cursor-pointer">
              <summary class="list-none flex items-center justify-between font-bold text-slate-900 uppercase tracking-tight">
                What forms of payment do you accept?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We accept most major credit cards and professional payment methods. Please contact us directly for specific billing questions.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[3rem] overflow-hidden shadow-2xl relative">
            <!-- Background Decoration -->
            <div class="absolute top-0 right-0 w-1/3 h-full bg-amber-500/10 -skew-x-12 translate-x-1/2"></div>
            
            <div class="relative z-10 grid lg:grid-cols-2">
              <div class="p-12 lg:p-20 flex flex-col justify-center">
                <h2 class="text-sm font-black text-amber-400 uppercase tracking-widest mb-4">Request a Quote</h2>
                <h3 class="text-3xl sm:text-5xl font-black text-white uppercase tracking-tighter mb-8">Let's Get <br/>To Work.</h3>
                <p class="text-slate-400 text-lg mb-12">
                  Need an estimate for your next lift? Fill out the form or give us a call for immediate assistance. We are available 24/7.
                </p>
                
                <div class="space-y-6">
                  <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-4 text-white hover:text-amber-400 transition-colors group">
                    <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center group-hover:bg-amber-500 transition-colors">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <span class="text-xl font-bold">{{ phone }}</span>
                  </a>
                  <div class="flex items-center gap-4 text-white">
                    <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <span class="text-xl font-bold">Open 24/7 Service</span>
                  </div>
                </div>
              </div>

              <div class="bg-white/5 backdrop-blur-md p-12 lg:p-20 border-l border-white/10">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center p-8 bg-green-500/10 rounded-3xl border border-green-500/20">
                  <UIcon name="i-lucide-check-circle-2" class="size-16 text-green-400 mb-4" />
                  <h4 class="text-2xl font-bold text-white mb-2">Form Ready!</h4>
                  <p class="text-slate-300">
                    Your email application should have opened. If it didn't, please contact us directly at {{ email || phone }}.
                  </p>
                  <UButton variant="link" class="text-white mt-4" @click="formStatus = 'idle'">Back to Form</UButton>
                </div>

                <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-slate-300 uppercase tracking-widest">Your Name</label>
                      <input 
                        v-model="form.name" 
                        type="text" id="name" required maxlength="100"
                        class="w-full bg-white/10 border border-white/20 rounded-xl px-4 py-3 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-amber-500 transition-all"
                        placeholder="John Doe"
                      />
                      <p v-if="formErrors.name" class="text-rose-400 text-xs font-bold">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-slate-300 uppercase tracking-widest">Email Address</label>
                      <input 
                        v-model="form.email" 
                        type="email" id="email" required maxlength="254"
                        class="w-full bg-white/10 border border-white/20 rounded-xl px-4 py-3 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-amber-500 transition-all"
                        placeholder="john@example.com"
                      />
                      <p v-if="formErrors.email" class="text-rose-400 text-xs font-bold">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-300 uppercase tracking-widest">Phone (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      type="tel" id="phone" maxlength="30"
                      class="w-full bg-white/10 border border-white/20 rounded-xl px-4 py-3 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-amber-500 transition-all"
                      placeholder="(555) 000-0000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-slate-300 uppercase tracking-widest">Project Details</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" required rows="4" maxlength="2000"
                      class="w-full bg-white/10 border border-white/20 rounded-xl px-4 py-3 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-amber-500 transition-all resize-none"
                      placeholder="What are you lifting? When and where?"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-rose-400 text-xs font-bold">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <p class="text-[10px] text-slate-500 mb-4 uppercase tracking-widest font-bold">
                      Note: This will open your email application to send.
                    </p>
                    <UButton 
                      type="submit" 
                      block size="xl"
                      :loading="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-black rounded-xl uppercase tracking-widest"
                    >
                      Prepare Email Enquiry
                    </UButton>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 py-16 pb-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded-md">
                <UIcon name="i-lucide-construction" class="size-4 text-white" />
              </div>
              <span class="font-bold text-lg uppercase tracking-tight text-slate-900">
                A&A <span class="text-(--brand-ink)">Crane</span>
              </span>
            </div>
            <p class="text-slate-500 max-w-sm text-sm leading-relaxed">
              Family-owned crane service company providing expert heavy-lifting solutions in Fresno and the surrounding Central Valley. Safety and 24/7 reliability are our core values.
            </p>
          </div>

          <div>
            <h4 class="font-black text-slate-900 uppercase tracking-widest text-xs mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm font-bold text-slate-600">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Lifting Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#location" class="hover:text-(--brand-ink)">Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-slate-900 uppercase tracking-widest text-xs mb-6">Connect</h4>
            <div class="space-y-4">
              <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-3 text-sm font-bold text-slate-600 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-phone" class="size-4" /> {{ phone }}
              </a>
              <a v-if="b?.link" :href="b.link" target="_blank" class="flex items-center gap-3 text-sm font-bold text-slate-600 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-4" /> Google Maps Profile
              </a>
            </div>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6 text-xs font-black text-slate-400 uppercase tracking-widest">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield" class="size-3" /> Fully Insured</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-award" class="size-3" /> Expert Operators</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="grid grid-cols-2 gap-4 max-w-lg mx-auto">
        <UButton 
          v-if="phone"
          :to="`tel:${phone}`"
          size="xl"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-black uppercase tracking-tighter"
        >
          <UIcon name="i-lucide-phone-call" />
          Call Now
        </UButton>
        <UButton 
          v-if="b?.address"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
          target="_blank"
          variant="outline"
          size="xl"
          class="text-slate-900 border-slate-200 font-black uppercase tracking-tighter"
        >
          <UIcon name="i-lucide-navigation" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #f59e0b;
  --brand-dark: #d97706;
  --brand-soft: #fef3c7;
  --brand-ink: #92400e;
}

/* Ensure smooth scrolling even if browser doesn't support the class */
html {
  scroll-behavior: smooth;
}

/* Typography refinements */
h1, h2, h3, h4 {
  text-rendering: optimizeLegibility;
}

/* Hide scrollbar for aesthetics in certain components if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Form focus state */
input:focus, textarea:focus {
  border-color: var(--brand);
}

/* Section anchor offset */
section[id] {
  scroll-margin-top: 5rem;
}
</style>
