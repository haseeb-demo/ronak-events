<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
} as const

const business = {
  title: 'Ronak Events',
  category: 'Wedding planner',
  categories: ['Wedding planner'],
  address: 'Gate 2 Kashmir Highway, opposite nust, H-13, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'H-13',
    street: 'Gate 2 Kashmir Highway, opposite nust',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 334 4440281',
  review_count: 19,
  review_rating: 4.9,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 1, '5': 18 },
  latitude: 33.6445605,
  longitude: 72.9778946,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfGnBK62usKlsBXZ25Zl8oOkEbm0Zmtu_DSiL6CgS_0Tq7VC07vd1_Ryops6XUzx5FNT6ubrVQePivw9L2VTeBkZE_tFMGwV4Lybg3UXYpv9xh1QhDSHH7qbirJIz0wYKs3ODIXig_7Yg5e=w648-h240-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Ronak+Events/data=!4m7!3m6!1s0x98ad21b31f879af:0x88ca5896338b4059!8m2!3d33.6445605!4d72.9778946!16s%2Fg%2F11vbg1q1t0!19sChIJr3n4MRvSigkRWUCLM5ZYyog?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: ['11 AM–11 PM'],
    Tuesday: ['11 AM–11 PM'],
    Wednesday: ['11 AM–11 PM'],
    Thursday: ['11 AM–11 PM'],
    Friday: ['11 AM–11 PM'],
    Saturday: ['11 AM–11 PM'],
    Sunday: ['11 AM–11 PM']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Assistive hearing loop', enabled: true },
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Osama Waheed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVO3xVdiWrokDUjgxHWGOzwuA2syn4afjNXKGz2Ijr16FotAn7W=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I recently hired Ronak Event Planners to plan my event, and I'm still in awe of how perfectly everything turned out! From the initial consultation to the big day, the team was incredibly professional, responsive, and attentive to every detail.\n\nRonak's creativity and expertise transformed my vision into a stunning reality. They handled everything seamlessly, from venue selection to décor, catering, and entertainment.",
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdYxLtpiir-2pXPNvhSSyHsCrQ4-7ZyisSjONV86kP4vhsa1pe68KdoFdRwJrvK9xiDFxIKyM5Uv_iGmbliKl2-Qg6t9mAFwgr-uQo8jKAcV30o6-O7JxWOFLFdVdsLfYIBhRY=k-no'
      ],
      published_at: '2024-11-01T14:20:22.217841Z'
    },
    {
      Name: 'Dr Shahzad Hanif',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXeQ8eRRc17KsfQz7jpnoARPLmXIHlSK_ImcOki0KzASkcvc6GORg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Recently got the services of Ronak events for my niece wedding at royal executive marquee.It was a wonderful experience. We were able to get perfect decor at very affordable price . Marquee , food and services were marvelous. Whole event was managed by a very professional team . We got the service that was promised . I strongly recommend to avail their services and make your event a memorable experience',
      Images: null,
      published_at: '2025-01-28T15:16:08.326124Z'
    },
    {
      Name: 'Haseeb Shocker',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL-8XUD6v2vehhcUls4ysb8ExX8L7iewA37ToNc984F-Av6AA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'RONAK events are the best Specially miss Farah. I have done walima decor of my brother and the services the quality of decor was topnotch. she provided the best of the best services and guided me about the decor I got it much more then my expectations. I would strongly recommend it for your upcoming events. Thank for everything you people have done to make our event unforgettable.',
      Images: null,
      published_at: '2025-01-28T18:32:43.229398Z'
    },
    {
      Name: 'Haroon Iqbal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUZ9IVaYxTsAH5bXMwUwEQXXxKMVOiHI7kf9RShncx1urnfZl1ubA=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'One of the best decor ever we found in town . Every time we visited find new idea about the decor either it’s barrat, walima or mehndi.\nCooperative groomed and experienced staff\nAlways our family choice is Ronak Events..',
      Images: null,
      published_at: '2024-11-02T19:37:21.741021Z'
    },
    {
      Name: 'Fatima Shahzad',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLl8bTn5g3qTQsl7kA9WoGvXzbLrcQKyeJNUIihbu1Q4CpfHw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Had a great experience with ronak events, the management was impressive, their attention to detail was remarkable and the decor was exactly what we needed.',
      Images: null,
      published_at: '2025-01-28T15:13:15.093953Z'
    }
  ]
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.borough}`,
  description: `Professional wedding planning and event decoration services in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating}/5 by clients.`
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

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.join(', ') || business.address
})

const phoneTel = computed(() => `tel:${business.phone.replace(/[^+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const activeDay = ref<string | null>(null)
const mobileMenuOpen = ref(false)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    })
    activeDay.value = formatter.format(new Date())
  } catch {
    activeDay.value = null
  }
})

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

const getInitials = (name: string) => {
  return name
    .split(' ')
    .map((n) => n[0])
    .join('')
    .substring(0, 2)
    .toUpperCase()
}

const formatDate = (dateStr: string) => {
  try {
    const d = new Date(dateStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

const accessibleOptions = computed(() => {
  const group = business.about.find((g) => g.id === 'accessibility')
  return group ? group.options.filter((o) => o.enabled) : []
})

const reviewPhotos = computed(() => {
  const photos: { url: string; author: string }[] = []
  for (const r of business.user_reviews) {
    if (r.Images && Array.isArray(r.Images)) {
      for (const img of r.Images) {
        if (img) photos.push({ url: img, author: r.Name })
      }
    }
  }
  return photos
})
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-gray-900 focus:shadow-md focus:ring-2 focus:ring-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-2xl font-bold tracking-tight text-gray-900 flex items-center gap-2">
          <span>{{ business.title }}</span>
          <UBadge color="neutral" variant="subtle" size="sm" class="font-sans font-normal text-xs">
            {{ business.category }}
          </UBadge>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#services" class="hover:text-gray-900 transition-colors">Services</a>
          <a v-if="reviewPhotos.length > 0" href="#gallery" class="hover:text-gray-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-gray-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            :href="phoneTel"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          @click="toggleMobileMenu"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">Services</a>
        <a v-if="reviewPhotos.length > 0" href="#gallery" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">Hours</a>
        <a href="#contact" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" @click="closeMobileMenu">Contact</a>
        <div class="pt-2">
          <a
            :href="phoneTel"
            class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-gray-50 py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                {{ business.review_rating }} out of 5 · {{ business.review_count }} Google Reviews
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 text-balance">
                Exceptional Wedding Planning & Decor in {{ business.complete_address.borough }}, {{ business.complete_address.city }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 text-pretty max-w-2xl">
                Turning your vision into stunning reality with bespoke event coordination, exquisite decor, and meticulous attention to detail for barats, walimas, and mehndi ceremonies.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="phoneTel"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-full text-gray-700 bg-white border border-gray-300 hover:bg-gray-50 transition-colors shadow-xs motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-400" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-gray-100 aspect-4/3 sm:aspect-16/10 lg:aspect-4/3">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="648"
                  height="240"
                  class="w-full h-full object-cover object-center"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => { const target = e.target as HTMLElement; if (target) target.style.display = 'none' }"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider text-gray-400 uppercase">Rating</p>
              <p class="text-2xl font-bold font-serif text-gray-900 flex items-center justify-center gap-1">
                <span>{{ business.review_rating }}</span>
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-400 fill-amber-400" />
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider text-gray-400 uppercase">Reviews</p>
              <p class="text-2xl font-bold font-serif text-gray-900">{{ business.review_count }} Verified</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider text-gray-400 uppercase">Location</p>
              <p class="text-lg font-semibold text-gray-900 truncate px-2">{{ business.complete_address.borough }}, {{ business.complete_address.city }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider text-gray-400 uppercase">Specialty</p>
              <p class="text-lg font-semibold text-gray-900">{{ business.category }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wide uppercase text-(--brand-ink)">
                About The Practice
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900 text-balance">
                Creating unforgettable celebrations with meticulous attention to detail
              </h2>
              <p class="text-base sm:text-lg text-gray-600 leading-relaxed text-pretty">
                Ronak Events is a premier wedding planning and event decoration service located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Known for top-notch decor and professional management, our dedicated team handles everything from venue selection to customized stage design, catering coordination, and entertainment.
              </p>

              <div v-if="accessibleOptions.length > 0" class="pt-4 border-t border-gray-100">
                <p class="text-xs font-semibold tracking-wider text-gray-400 uppercase mb-3">Accessibility Features</p>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-gray-700">
                  <li v-for="opt in accessibleOptions" :key="opt.name" class="flex items-center gap-2">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-(--brand) shrink-0" />
                    <span>{{ opt.name }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 space-y-6">
                <h3 class="font-serif text-xl font-bold text-gray-900">Why Couples Choose Ronak Events</h3>
                <ul class="space-y-4 text-gray-600 text-sm sm:text-base">
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-semibold text-xs">✓</div>
                    <div><strong class="text-gray-900">Customized Décor:</strong> Fresh and unique design ideas for every event, whether it's a barat, walima, or mehndi.</div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-semibold text-xs">✓</div>
                    <div><strong class="text-gray-900">Professional Management:</strong> Experienced and cooperative staff that guide you from consultation to the big day.</div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-semibold text-xs">✓</div>
                    <div><strong class="text-gray-900">End-to-End Coordination:</strong> Seamless handling of marquee setups, catering, and entertainment.</div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Our Wedding & Event Services
            </h2>
            <p class="text-gray-600 text-base sm:text-lg">
              Tailored event planning packages designed to bring your vision to life.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-gray-200/60 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900">Wedding Planning & Coordination</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Comprehensive planning from initial consultation to the big day, ensuring every detail is managed seamlessly.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200/60 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900">Bespoke Décor & Themes</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Top-notch stage design, floral arrangements, and thematic settings for barats, walimas, and mehndi ceremonies.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200/60 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900">Catering & Marquee Services</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Coordination with marquee venues and exceptional food services to delight your guests and create memorable experiences.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="reviewPhotos.length > 0" id="gallery" class="py-20 sm:py-28 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Photos Shared by Guests on Google
            </h2>
            <p class="text-gray-600 text-base sm:text-lg">
              A glimpse into actual celebrations crafted by our team.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(photo, idx) in reviewPhotos.slice(0, 6)"
              :key="idx"
              class="relative rounded-2xl overflow-hidden aspect-4/3 bg-gray-100 border border-gray-200/60 shadow-xs"
            >
              <img
                :src="photo.url"
                :alt="`Photo shared by ${photo.author} in a Google review`"
                width="600"
                height="450"
                class="w-full h-full object-cover object-center hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: Event) => { const target = e.target as HTMLElement; if (target) target.style.display = 'none' }"
              />
              <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-black/60 to-transparent p-4 text-white text-xs font-medium">
                Shared by {{ photo.author }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Client Experiences
            </h2>
            <p class="text-gray-600 text-base sm:text-lg">
              Here is what families and couples say about working with Ronak Events.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-gray-200/60 shadow-xs space-y-4">
              <p class="text-gray-700 italic text-base leading-relaxed">
                "Ronak's creativity and expertise transformed my vision into a stunning reality. They handled everything seamlessly, from venue selection to décor, catering, and entertainment."
              </p>
              <div class="text-sm font-semibold text-gray-900">— Osama Waheed</div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200/60 shadow-xs space-y-4">
              <p class="text-gray-700 italic text-base leading-relaxed">
                "We were able to get perfect decor at very affordable price . Marquee , food and services were marvelous. Whole event was managed by a very professional team."
              </p>
              <div class="text-sm font-semibold text-gray-900">— Dr Shahzad Hanif</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 sm:py-28 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Selected Reviews
              </h2>
              <p class="text-gray-600 text-base">
                Read what our clients have experienced when trusting us with their special milestones.
              </p>
              <div class="bg-gray-50 p-6 rounded-2xl border border-gray-200/60 space-y-4">
                <div class="flex items-center gap-4">
                  <div class="text-4xl font-serif font-bold text-gray-900">{{ business.review_rating }}</div>
                  <div>
                    <div class="flex items-center gap-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 text-amber-400 fill-amber-400" />
                    </div>
                    <p class="text-sm text-gray-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-gray-200/60">
                  <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-sm">
                    <span class="w-3 text-gray-600">{{ stars }}</span>
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-400 fill-amber-400" />
                    <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div
                        class="h-full bg-amber-400 rounded-full"
                        :style="{ width: business.review_count ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                      ></div>
                    </div>
                    <span class="w-8 text-right text-gray-500 text-xs">{{ count }}</span>
                  </div>
                </div>
              </div>

              <div v-if="business.link">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-sm font-semibold text-(--brand) hover:text-(--brand-dark)"
                >
                  Read all reviews on Google
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="bg-gray-50 p-6 sm:p-8 rounded-2xl border border-gray-200/60 space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      class="w-10 h-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="(e: Event) => { const target = e.target as HTMLElement; if (target) target.style.display = 'none' }"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold flex items-center justify-center text-sm">
                      {{ getInitials(review.Name) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm sm:text-base">{{ review.Name }}</h3>
                      <p class="text-xs text-gray-500" v-if="review.published_at">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 text-amber-400 fill-amber-400" />
                  </div>
                </div>
                <p class="text-gray-700 text-sm sm:text-base whitespace-pre-line leading-relaxed">
                  {{ review.Description }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 sm:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Opening Hours
            </h2>
            <p class="text-gray-600 text-base">
              Visit our office or get in touch during our operating hours.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-gray-200/60 shadow-xs overflow-hidden">
            <div class="divide-y divide-gray-100">
              <div
                v-for="(times, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm sm:text-base"
                :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': activeDay === day }"
              >
                <span class="flex items-center gap-2 text-gray-900">
                  {{ day }}
                  <UBadge v-if="activeDay === day" color="error" variant="subtle" size="sm">Today</UBadge>
                </span>
                <span class="text-gray-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-8">
              <div class="space-y-4">
                <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                  Visit Us & Get in Touch
                </h2>
                <p class="text-gray-600 text-base">
                  Ready to plan your unforgettable celebration? Reach out to our team or visit our office location.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Location</h3>
                    <p class="text-gray-600 text-sm mt-0.5">{{ cleanAddress }}</p>
                    <a
                      :href="directionsUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="inline-flex items-center text-xs font-semibold text-(--brand) hover:text-(--brand-dark) mt-2"
                    >
                      Get Directions on Google Maps
                      <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5 ml-1" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Phone</h3>
                    <p class="text-gray-600 text-sm mt-0.5">{{ business.phone }}</p>
                    <a
                      :href="phoneTel"
                      class="inline-flex items-center text-xs font-semibold text-(--brand) hover:text-(--brand-dark) mt-2"
                    >
                      Call Now
                      <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5 ml-1" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-2xl overflow-hidden border border-gray-200/60 shadow-md aspect-4/3">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4 md:col-span-2">
            <span class="font-serif text-2xl font-bold text-white">{{ business.title }}</span>
            <p class="text-sm text-gray-400 max-w-sm">
              Professional wedding planning and event decoration services in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xs font-semibold tracking-wider text-gray-200 uppercase">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-xs font-semibold tracking-wider text-gray-200 uppercase">Location & Contact</h3>
            <p class="text-sm">{{ cleanAddress }}</p>
            <p class="text-sm">{{ business.phone }}</p>
            <p v-if="business.link" class="pt-2">
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs text-white underline hover:text-gray-300 transition-colors"
              >
                View on Google Maps
              </a>
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by Google Places data.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
