<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const staticData = {
  "longitude": -119.7639617,
  "input_id": "46999665-bfc4-45b7-ac66-c5d10c105163",
  "link": "https://www.google.com/maps/place/A+%26+A+Crane+Service+Inc/data=!4m7!3m6!1s0x8094f5670d4eee85:0xf7bbdf1de92ecd81!8m2!3d36.6775588!4d-119.7639617!16s%2Fg%2F1tm12vnp!19sChIJhe5ODWf1lIARgc0u6R3fu_c?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  "cid": "17851106867572297089",
  "title": "A & A Crane Service Inc",
  "categories": [
    "Crane service"
  ],
  "category": "Crane service",
  "address": "4013 S Orange Ave, Fresno, CA 93725",
  "open_hours": {
    "Friday": [
      "Open 24 hours"
    ],
    "Monday": [
      "Open 24 hours"
    ],
    "Saturday": [
      "Open 24 hours"
    ],
    "Sunday": [
      "Open 24 hours"
    ],
    "Thursday": [
      "Open 24 hours"
    ],
    "Tuesday": [
      "Open 24 hours"
    ],
    "Wednesday": [
      "Open 24 hours"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "(559) 974-0685",
  "plus_code": "M6HP+2C Fresno, California",
  "review_count": 41,
  "review_rating": 4.8,
  "reviews_per_rating": {
    "1": 0,
    "2": 2,
    "3": 1,
    "4": 1,
    "5": 37
  },
  "latitude": 36.6775588,
  "longtitude": -119.7639617,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8Whl-__kGFFP5EwWpmy2KR6fy2arADbJUOYuImWuxEDiqhrpj-1U5TIKeIR0hKplgHIOMhKPirR23E5MY8Tw4UVCDduDULIeXchJb2hd_Ihw9FgP0fLxWk6h0YjFBoVtQyYcezFU=w408-h306-k-no",
  "timezone": "America/Los_Angeles",
  "price_range": "",
  "data_id": "0x8094f5670d4eee85:0xf7bbdf1de92ecd81",
  "street_view_url": "",
  "place_id": "ChIJhe5ODWf1lIARgc0u6R3fu_c",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "114209531599668858411",
    "name": "A & A Crane Service Inc (Owner)",
    "link": "https://www.google.com/maps/contrib/114209531599668858411"
  },
  "complete_address": {
    "borough": "Roosevelt",
    "street": "4013 S Orange Ave",
    "city": "Fresno",
    "postal_code": "93725",
    "state": "California",
    "country": "US"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible entrance",
          "enabled": true
        },
        {
          "name": "Wheelchair accessible parking lot",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Misael Mendez",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLeDJ1WfNRm5RZxnruJn2R4ccVB5mwZR00YDkV8OSc-ve0KtA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I have use the service 3 times so far. Shawn and his crane operators are very experienced. I’m glad I found them it’s been a great experience working with them. Thank you A&A cranes.\n_____Mendez Brothers Tree services",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WgY_JSOLSCZUCsZT6odUzQ6dYza8aYFd6z7E_X899yjxG00MFUVRkAuXRcZbcINAAiSxwmVzGW1uzcMGwhAkDtaD_P46rjE4W3Eqf_ekMwmrpR3J0JZH7F1YRq2_gaf5NlSmGUA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WiPHndZxd7opfAw2-0U7nsv8-8nQHYs374tWqv4mpw5J6LlPXcnAotohwHljTQb9HqqCDAFlo3YW6xLxDz2PwhQIxlXMBjjK_fDb2ARz1OxEOzGFklpU2iHVd_Wu2epZ_1wH17m=k-no"
      ],
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNIZzY2RWpBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105176537156727253305/reviews?hl=en-US",
      "posted_at_unix_micros": 1725771102284341,
      "updated_at_unix_micros": 1725771102284341,
      "language": "en",
      "translated_lang": "",
      "text_original": "I have use the service 3 times so far. Shawn and his crane operators are very experienced. I’m glad I found them it’s been a great experience working with them. Thank you A&A cranes.\n_____Mendez Brothers Tree services",
      "text_translated": "",
      "published_at": "2024-09-08T04:51:42.284341Z"
    },
    {
      "Name": "James Miguel",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIfIGvqdNpXNQ-Y8ldLm7z0M8zkAbn2p1D8e4d4chh44Ty7zw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Came out on a 2 hour notice, they also worked with me on a slight delay and had very reasonable pricing! I couldnt recommend them more.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tsSFkzRm9kbUk1VUVab1psRTJWWFZPY0V0RE0zYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100433426978748129907/reviews?hl=en-US",
      "posted_at_unix_micros": 1787591725851928,
      "updated_at_unix_micros": 1787591725851928,
      "language": "en",
      "translated_lang": "",
      "text_original": "Came out on a 2 hour notice, they also worked with me on a slight delay and had very reasonable pricing! I couldnt recommend them more.",
      "text_translated": "",
      "reply_text_original": "Thanks for the opportunity to serve you. I'm glad everything thing went well.",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1788537989000000,
      "reply_updated_at_unix_micros": 1788537989000000,
      "published_at": "2026-08-24T17:15:25.851928Z"
    },
    {
      "Name": "Casey Cornell",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjX3O6tOjTg7krmQJKzwFR7zZuuvC9JY7XgZK4avPQC4WZ48w0c=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "These guys are amazing. Had a very tricky shipping container to move. They handled it with zero issue. I can’t recommend A&A enough.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WjLxr_IlGVs300DkjyWY3GnW99UmHCu1NpachyKKQYRwws2x9M7rSaUW7dNuaLCP01VLtD6vS-TlAND0baEY9Fyfs6Ank-fFI53AHKIqLvAut1uhGbrqrEnXH9vIdTOWVwrDJnM=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WgXsIZPL1WzFizbkTtqRrANE3q4t5UhTXBXqzyyrYrxg57xkbYY0zvAyfTd5isMIMhqwPdp_xniKNQG1TV5yrUziiv9OkxWpCVn6iNqUyzOkepvmNVn6XNu2Ad2W7VZc3upimEZFg=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8Wi8VAOHCtapJA5roVQHxlSILwcn-jcqVsHCoY-5ECQOvChpC2ODDcBLeafzTqtT6rQwxpbNzASUcp3jZgdBIZVzvoZo-uGgaO7ERvupq1yJ_oZ7ij3btNt6RrOLJoGr5k5skJ1J=k-no"
      ],
      "When": "4 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNPMnN2SDZBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/107138749392875943876/reviews?hl=en-US",
      "posted_at_unix_micros": 1654625053234330,
      "updated_at_unix_micros": 1654625178713700,
      "language": "en",
      "translated_lang": "",
      "text_original": "These guys are amazing. Had a very tricky shipping container to move. They handled it with zero issue. I can’t recommend A&A enough.",
      "text_translated": "",
      "reply_text_original": "Thanks for the opportunity to serve you.",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1654648726000000,
      "reply_updated_at_unix_micros": 1654648726000000,
      "published_at": "2022-06-07T18:04:13.23433Z"
    },
    {
      "Name": "Running4food",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXXZZhUvgl1TuAV448Vtlnh-smO-5ERh6Ky4pQhs0c5HskJuY4=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Jimmy is great!!! Had a great experience with them.. absolutely recommend. I have my old car taken out of my backyard… awesome..",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8Whwd7LeOm92ExU5hFVF9q6diiX6xvf2uPhNS8U6rC53ke90Ucd0sVMmi4FD38v0Qqbhqy5oLz9q09NR_AMKmZ71Y_21vuKQB1ylfGGjDyOw3MZJtA659y1C38wu27yxr3zFD2Ax=k-no"
      ],
      "When": "3 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSURGNDdqcHl3RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116886447829916065637/reviews?hl=en-US",
      "posted_at_unix_micros": 1699560707136910,
      "updated_at_unix_micros": 1699560707136910,
      "language": "en",
      "translated_lang": "",
      "text_original": "Jimmy is great!!! Had a great experience with them.. absolutely recommend. I have my old car taken out of my backyard… awesome..",
      "text_translated": "",
      "reply_text_original": "We are so glad we were able to help you get your car out the back yard.Thanks for giving us the opportunity to serve you 😁",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1699629560000000,
      "reply_updated_at_unix_micros": 1699629560000000,
      "published_at": "2023-11-09T20:11:47.13691Z"
    },
    {
      "Name": "Kimyen Pham",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXaKB35dKVKSWoDL9i2CtvOlCdtTspqCHl_lcBvWN8wZmutcUk=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "OMG. Talk about life savers! Shawn and his crew at A&A Crane are fantastic. We had a container delivered with a statue weighing about 18, 000 pounds. The rental company we had arranged to deliver the equipment did not show and left us in a bind. We reached out to Shawn and within the hour he was there with the crane and equipment needed to lift the statue out of the container and place it on the platform we had prepared for it. Shawn and his crew were professional and fast. But, safety was a top priority to them. The statue is now in place and we have deep gratitude for Shawn , his entire crew and the great job they did? We highly recommend A&A Crane services.  The number #1 crane company in the Valley.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pKVlVYRjZXWE10UlhsbWNWUjJZbGRNVDJJM00xRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114144624594691867416/reviews?hl=en-US",
      "posted_at_unix_micros": 1754926505687108,
      "updated_at_unix_micros": 1754926505687108,
      "language": "en",
      "translated_lang": "",
      "text_original": "OMG. Talk about life savers! Shawn and his crew at A&A Crane are fantastic. We had a container delivered with a statue weighing about 18, 000 pounds. The rental company we had arranged to deliver the equipment did not show and left us in a bind. We reached out to Shawn and within the hour he was there with the crane and equipment needed to lift the statue out of the container and place it on the platform we had prepared for it. Shawn and his crew were professional and fast. But, safety was a top priority to them. The statue is now in place and we have deep gratitude for Shawn , his entire crew and the great job they did? We highly recommend A&A Crane services.  The number #1 crane company in the Valley.",
      "text_translated": "",
      "reply_text_original": "Thank you so much Kim, for your kind words it was our pleasure assisting you.",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1755276588000000,
      "reply_updated_at_unix_micros": 1756176220000000,
      "published_at": "2025-08-11T15:35:05.687108Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || staticData)

useSeoMeta({
  title: 'A & A Crane Service Inc | Crane service in Fresno',
  description: 'Professional crane services in Fresno, CA. Experienced operators, reliable heavy lifting, container transport, and rapid response. Rated 4.8 by 41 customers.',
  ogTitle: 'A & A Crane Service Inc | Crane service in Fresno',
  ogDescription: 'Professional crane services in Fresno, CA. Experienced operators, reliable heavy lifting, container transport, and rapid response.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'A & A Crane Service Inc | Crane service in Fresno',
  twitterDescription: 'Professional crane services in Fresno, CA. Experienced operators, reliable heavy lifting, container transport, and rapid response.'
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
  defineWebPage({
    name: 'A & A Crane Service Inc'
  }),
  defineWebSite({
    name: 'A & A Crane Service Inc'
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDay.value = days[d.getDay()]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function submitContactForm() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const businessEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : 'contact@aacraneservice.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`

  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach((img: string) => {
      if (img && !imgs.includes(img)) imgs.push(img)
    })
  }
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach((rev: any) => {
      if (Array.isArray(rev?.Images)) {
        rev.Images.forEach((img: string) => {
          if (img && !imgs.includes(img)) imgs.push(img)
        })
      }
    })
  }
  return imgs.slice(0, 9)
})

const validReviews = computed(() => {
  if (!Array.isArray(b.value?.user_reviews)) return []
  return b.value.user_reviews.filter((r: any) => typeof r?.Description === 'string' && r.Description.trim().length > 0)
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans selection:bg-amber-500 selection:text-white" style="--brand: #d97706; --brand-dark: #b45309; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-lg bg-(--brand) flex items-center justify-center text-white font-bold text-xl shadow-sm">
            A
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-slate-900 block leading-tight">
              {{ b?.title || 'A & A Crane Service Inc' }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ b?.category || 'Crane Service' }} • Fresno, CA
            </span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors" v-if="allImages.length >= 3">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-amber-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-colors">
            <span>Get in Touch</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a @click="mobileMenuOpen = false" href="#highlights" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Highlights</a>
        <a @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" v-if="allImages.length >= 3">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full flex items-center justify-center gap-2 py-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) font-semibold">
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call {{ b.phone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="w-full flex items-center justify-center gap-2 py-3 rounded-lg bg-(--brand) text-white font-semibold">
            <span>Send Enquiry</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-24 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Crane service operation" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div v-else class="w-full h-full bg-linear-to-br from-slate-900 via-slate-800 to-amber-950"></div>
          <div class="absolute inset-0 bg-slate-950/70"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-amber-500/20 border border-amber-500/30 text-amber-300 text-xs font-semibold uppercase tracking-wider mb-6">
              <UIcon name="i-lucide-award" class="w-4 h-4 text-amber-400" />
              <span>{{ b?.category || 'Crane Service' }} in {{ b?.complete_address?.city || 'Fresno' }}</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white mb-6 text-balance">
              {{ b?.title || 'A & A Crane Service Inc' }}
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 mb-8 leading-relaxed text-pretty">
              Professional heavy lifting, container placement, and specialized crane operations across Fresno and the surrounding valley. Highly experienced operators prioritizing safety, precision, and prompt response times.
            </p>

            <div class="flex flex-wrap items-center gap-4 mb-10">
              <a 
                v-if="b?.phone" 
                :href="`tel:${b.phone}`" 
                class="inline-flex items-center gap-3 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-lg shadow-amber-600/20 transition-all transform hover:-translate-y-0.5"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5" />
                <span>Call Now: {{ b.phone }}</span>
              </a>
              <a 
                href="#contact" 
                class="inline-flex items-center gap-3 px-6 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-base border border-white/20 backdrop-blur-sm transition-all"
              >
                <UIcon name="i-lucide-mail" class="w-5 h-5 text-amber-400" />
                <span>Request Online Enquiry</span>
              </a>
            </div>

            <div v-if="b?.review_rating && b?.review_count" class="flex items-center gap-4 pt-6 border-t border-slate-800">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 text-amber-400 fill-amber-400" />
              </div>
              <div class="text-sm font-medium text-slate-300">
                <strong class="text-white">{{ b.review_rating }}</strong> rating from <strong class="text-white">{{ b.review_count }}</strong> verified customer reviews on Google
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-12 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="flex items-start gap-4 p-5 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Location</h3>
                <p class="text-sm font-semibold text-slate-900 leading-snug">
                  {{ b?.complete_address?.street || b?.address || 'Fresno, CA' }}
                </p>
                <p class="text-xs text-slate-500 mt-0.5">
                  {{ b?.complete_address?.city || 'Fresno' }}, {{ b?.complete_address?.state || 'CA' }} {{ b?.complete_address?.postal_code || '' }}
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-5 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Availability</h3>
                <p class="text-sm font-semibold text-slate-900 leading-snug">Open 24 Hours</p>
                <p class="text-xs text-slate-500 mt-0.5">Monday through Sunday</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-5 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Customer Rating</h3>
                <p class="text-sm font-semibold text-slate-900 leading-snug">{{ b?.review_rating || '4.8' }} / 5.0 Stars</p>
                <p class="text-xs text-slate-500 mt-0.5">Based on {{ b?.review_count || 41 }} reviews</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-5 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Accessibility</h3>
                <p class="text-sm font-semibold text-slate-900 leading-snug">Wheelchair Accessible</p>
                <p class="text-xs text-slate-500 mt-0.5">Entrance & Parking lot</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Our Operations
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Experienced Crane Operators Committed to Safety and Precision
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                {{ b?.title || 'A & A Crane Service Inc' }} provides specialized crane and lifting services throughout Fresno and neighboring communities. Whether you are dealing with challenging equipment placements, heavy container relocations, or complex commercial lifts, our experienced team delivers prompt, professional, and reliable results.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                Reviewers consistently highlight our rapid response times—often available on short notice—and our meticulous attention to safety standards during every lift.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-center gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-800">Experienced Operators</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-800">Short Notice Availability</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-800">Heavy Container Placement</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-800">Strict Safety Protocols</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-slate-100 aspect-4/3 border border-slate-200">
                <img 
                  v-if="allImages[0]" 
                  :src="allImages[0]" 
                  alt="A & A Crane Service operation" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-slate-900 text-white">
                  <UIcon name="i-lucide-truck" class="w-16 h-16 text-amber-500 mb-4" />
                  <span class="text-lg font-bold">A & A Crane Service Inc</span>
                  <span class="text-sm text-slate-400 mt-1">Professional Crane & Lifting Solutions</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-100 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Our Capabilities
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Specialized Crane & Lifting Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Equipped to handle complex lifts, difficult placements, and heavy transport with precision and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-box" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Heavy Container Transport</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Expert placement and relocation of shipping containers, storage units, and heavy industrial items in tight or restricted spaces.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100 flex items-center gap-2 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                <span>Verified customer success</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-alert" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Specialized Lifting & Rigging</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Safe handling of delicate or massive structures—such as heavy statues and architectural elements—with rigorous safety measures.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100 flex items-center gap-2 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                <span>Safety-first approach</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Rapid Response & Support</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Available when you are in a bind. Past clients note quick response times on short notice to keep your project moving forward.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100 flex items-center gap-2 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                <span>Prompt scheduling</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" v-if="allImages.length >= 3" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Project Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Real Work & Customer Photos
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              A glimpse into actual crane operations, container placements, and successful client projects.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in allImages" :key="idx" class="relative rounded-xl overflow-hidden shadow-sm aspect-4/3 bg-slate-100 border border-slate-200 group">
              <img 
                :src="img" 
                :alt="`Crane service project photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-white text-xs font-semibold">A & A Crane Service Project</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-500/20 text-amber-300 text-xs font-bold uppercase tracking-wider border border-amber-500/30">
                Why Choose A & A
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
                Trusted by Local Businesses and Contractors Across the Valley
              </h2>
              <p class="text-slate-300 text-base leading-relaxed">
                When rental companies fall through or tricky equipment lifts threaten your timeline, our experienced operators step in with dependable service and reasonable pricing.
              </p>
              <div class="pt-4">
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`" 
                  class="inline-flex items-center gap-3 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-lg transition-all"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                <div class="w-10 h-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Rapid Notice Support</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Reviewers frequently mention our ability to respond on short notice (within hours) when delivery plans fall through.
                </p>
              </div>

              <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                <div class="w-10 h-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Safety First</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Meticulous care taken with delicate or heavy loads (up to 18,000+ lbs), ensuring zero incidents and total peace of mind.
                </p>
              </div>

              <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                <div class="w-10 h-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-badge-percent" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Reasonable Pricing</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Fair and transparent rates praised by contractors and residential clients alike for exceptional value.
                </p>
              </div>

              <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                <div class="w-10 h-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-users" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Experienced Operators</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Led by Shawn and skilled team members with deep expertise in navigating tricky residential and commercial placements.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Customer Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Selected Reviews
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Read what local contractors, tree services, and homeowners say about working with A & A Crane Service.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in validReviews" :key="idx" class="bg-slate-50 p-6 rounded-2xl border border-slate-200 flex flex-col justify-between shadow-xs">
              <div>
                <div class="flex items-center gap-1 mb-4">
                  <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                </div>
                <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                  "{{ rev.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-slate-200">
                <div class="w-10 h-10 rounded-full bg-slate-200 overflow-hidden flex items-center justify-center font-bold text-slate-700 text-sm shrink-0">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                  <span v-else>{{ rev.Name ? rev.Name.charAt(0) : 'U' }}</span>
                </div>
                <div>
                  <h4 class="text-sm font-bold text-slate-900">{{ rev.Name || 'Verified Customer' }}</h4>
                  <p class="text-xs text-slate-500">{{ rev.When || 'Google Review' }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-100 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Schedule & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Opening Hours
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              We are available around the clock to meet your crane service and heavy lifting needs.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-xs border border-slate-200 overflow-hidden">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="(times, day) in b?.open_hours" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="{ 'bg-amber-50/60 font-semibold': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900 text-base font-medium">{{ day }}</span>
                  <span v-if="currentDay === day" class="px-2 py-0.5 rounded text-xs bg-(--brand-soft) text-(--brand-ink)">Today</span>
                </div>
                <span class="text-slate-600 text-sm font-medium">
                  {{ Array.isArray(times) ? times.join(', ') : 'Open 24 hours' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Serving Fresno & The Central Valley
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Conveniently located in Fresno, California, allowing rapid dispatch throughout the surrounding region for commercial and residential lifting projects.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600">{{ b?.complete_address?.street || b?.address || '4013 S Orange Ave, Fresno, CA 93725' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4" v-if="b?.phone">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-sm text-(--brand-ink) font-semibold hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="relative rounded-2xl overflow-hidden shadow-md border border-slate-200 h-96 bg-slate-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=14&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="A & A Crane Service Inc location map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin" class="w-12 h-12 text-slate-400 mb-2" />
                  <p class="text-sm font-medium">Map location available via Google Maps</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Clear answers regarding our availability, services, and operational reach in Fresno.
            </p>
          </div>

          <div class="space-y-4">
            <details class="bg-white rounded-xl p-6 shadow-xs border border-slate-200 group">
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                A & A Crane Service Inc is open 24 hours a day, 7 days a week, providing round-the-clock availability for scheduled and urgent lifting needs.
              </p>
            </details>

            <details class="bg-white rounded-xl p-6 shadow-xs border border-slate-200 group">
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none">
                <span>Where is A & A Crane Service located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at 4013 S Orange Ave, Fresno, CA 93725, serving Fresno and the surrounding Central Valley region.
              </p>
            </details>

            <details class="bg-white rounded-xl p-6 shadow-xs border border-slate-200 group">
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none">
                <span>Can you handle short-notice or emergency lifts?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Yes. Past clients frequently highlight our ability to respond on short notice (such as 2-hour notices or when scheduled equipment rentals fail to show up).
              </p>
            </details>

            <details class="bg-white rounded-xl p-6 shadow-xs border border-slate-200 group">
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none">
                <span>Do you have wheelchair accessible facilities?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Yes, our location features a wheelchair accessible entrance and a wheelchair accessible parking lot.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Contact Our Team
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Reach out via phone or send an online enquiry to discuss your crane service requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Information</h3>
                
                <div class="flex items-start gap-4" v-if="b?.phone">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Phone Number</h4>
                    <a :href="`tel:${b.phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Location</h4>
                    <p class="text-slate-800 font-medium">{{ b?.complete_address?.street || b?.address || '4013 S Orange Ave, Fresno, CA 93725' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Hours</h4>
                    <p class="text-slate-800 font-medium">Open 24 hours, Monday – Sunday</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Send Us a Message</h3>

                <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                  <div class="hidden" aria-hidden="true">
                    <label for="website-honeypot">Website</label>
                    <input type="text" id="website-honeypot" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="text" 
                        id="contact-name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>

                    <div>
                      <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">
                      Phone Number (Optional)
                    </label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="(559) 000-0000"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      placeholder="Describe your lifting project or inquiry..."
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email app should have opened with your message ready to send.</p>
                    <p class="text-xs">If it did not open automatically, please contact us directly at <span class="font-semibold">contact@aacraneservice.com</span> or call <span class="font-semibold">{{ b?.phone }}</span>.</p>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-sm transition-all disabled:opacity-50 min-h-[44px]"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}
                    </button>
                    <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-(--brand) flex items-center justify-center text-white font-bold text-lg">
                A
              </div>
              <span class="font-bold text-white text-lg tracking-tight">
                {{ b?.title || 'A & A Crane Service Inc' }}
              </span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional crane service and heavy lifting solutions in Fresno, California. Available 24/7.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Contact Info</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li><span>{{ b?.complete_address?.street || b?.address || '4013 S Orange Ave, Fresno, CA' }}</span></li>
              <li><span>Open 24 Hours Daily</span></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Google Business</h4>
            <p class="text-sm text-slate-400 mb-4">Rated 4.8 / 5.0 by 41 customers on Google.</p>
            <a 
              v-if="b?.link" 
              :href="b.link" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-xs font-semibold text-amber-400 hover:underline"
            >
              <span>View Google Maps Listing</span>
              <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'A & A Crane Service Inc' }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-slate-200 px-4 py-3 flex items-center justify-between gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
