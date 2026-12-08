<script setup lang="ts">
import { ref, computed, reactive, onMounted, onUnmounted } from 'vue'
import {
  useFetch,
  useHead,
  useSeoMeta,
  useSchemaOrg,
  defineOgImage,
  definePageMeta,
  defineLocalBusiness
} from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const fallbackData = {
  longitude: -112.034922,
  latitude: 33.614982,
  longtitude: -112.034922,
  input_id: "1e6938c9-8d32-4c65-9018-2cf1e5207dad",
  link: "https://www.google.com/maps/place/Thomas+W+Dean+Esq.+Plc./data=!4m7!3m6!1s0x872b6ea8fa21bad5:0xd601b9644e326d0c!8m2!3d33.614982!4d-112.034922!16s%2Fg%2F11bx1y9j32!19sChIJ1boh-qhuK4cRDG0yTmS5AdY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "15420810439553084684",
  title: "Thomas W Dean Esq. Plc.",
  categories: [
    "Law firm",
    "Criminal justice attorney",
    "Immigration attorney",
    "Attorney"
  ],
  category: "Law firm",
  address: "14040 N Cave Creek Rd #307, Phoenix, AZ 85022",
  open_hours: {
    Friday: ["9 AM–5 PM"],
    Monday: ["9 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–5 PM"],
    Tuesday: ["9 AM–5 PM"],
    Wednesday: ["9 AM–5 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "(602) 635-4990",
  plus_code: "JX78+X2 Phoenix, Arizona",
  review_count: 14,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 13
  },
  timezone: "America/Phoenix",
  place_id: "ChIJ1boh-qhuK4cRDG0yTmS5AdY",
  images: [],
  order_online: [
    {
      link: "https://attorneyforcannabis.com/contact/",
      source: "attorneyforcannabis.com"
    }
  ],
  complete_address: {
    borough: "Paradise Valley Village",
    street: "14040 N Cave Creek Rd #307",
    city: "Phoenix",
    postal_code: "85022",
    state: "Arizona",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Chris Shahin",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIW1VbINBQ1ggboxT_pOsUbe4zQyc7gnUO9OXut4ZvC7BN8Lw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I can’t find the words to express how much this lawyer helped me. I didn’t know what to do when I was pulled over in a gap when my medical card had expired, I called Tom Dean and he came to my rescue. From the paralegal Pam to Mr. Tom Dean himself this is a great group of people to hire. They were always there for me when I had questions and handled my case very professionally and thanks to Tom my two class 6 felonies were dropped down to a misdemeanor with unsupervised probation keep in mind I had a prior felony and have had two previous marijuana strikes. This lawyer will not back down, if you hire him you will definitely get your money’s worth. Great marijuana attorney. Highly recommend Tom Dean!",
      When: "7 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUMwa3BfSHRRRRAB",
      rating_float: 5,
      published_at: "2019-09-20T19:58:03.905849Z",
      text_original: "I can’t find the words to express how much this lawyer helped me. I didn’t know what to do when I was pulled over in a gap when my medical card had expired, I called Tom Dean and he came to my rescue. From the paralegal Pam to Mr. Tom Dean himself this is a great group of people to hire. They were always there for me when I had questions and handled my case very professionally and thanks to Tom my two class 6 felonies were dropped down to a misdemeanor with unsupervised probation keep in mind I had a prior felony and have had two previous marijuana strikes. This lawyer will not back down, if you hire him you will definitely get your money’s worth. Great marijuana attorney. Highly recommend Tom Dean!"
    },
    {
      Name: "Nick Feezel",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVrZnYJTOI9WN7R4mr0xzP-Nf9qaVYUX5jSRMP-zkprlpa-twRG=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Attorney Thomas Dean helped dismiss a court case for me that Apache County Superior Court was determined to see me a criminal for possession of medical marijuana. I was well within the statute of the AMMA, however the PA for Apache county tried to criminalize me. I had a Public Defender who was not familiar with the AMMA, and Mr Dismissal Dean acted on my behalf as co counsel,  and without even placing foot in Apache County,  was able to aid my Public Defender in the complete dismissal of my case! Thank you so much for your assistance Attorney Thomas Dean! Without your knowledge and dedication, I would have had to be seen a criminal for possession of marijuana even while protected by Arizona law! Highly recommend to anyone facing charges for marijuana,  especially medical marijuana cases!",
      When: "6 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUQ4amJ6TmxBRRAB",
      rating_float: 5,
      published_at: "2020-07-24T15:47:05.350835Z",
      text_original: "Attorney Thomas Dean helped dismiss a court case for me that Apache County Superior Court was determined to see me a criminal for possession of medical marijuana. I was well within the statute of the AMMA, however the PA for Apache county tried to criminalize me. I had a Public Defender who was not familiar with the AMMA, and Mr Dismissal Dean acted on my behalf as co counsel,  and without even placing foot in Apache County,  was able to aid my Public Defender in the complete dismissal of my case! Thank you so much for your assistance Attorney Thomas Dean! Without your knowledge and dedication, I would have had to be seen a criminal for possession of marijuana even while protected by Arizona law! Highly recommend to anyone facing charges for marijuana,  especially medical marijuana cases!"
    },
    {
      Name: "Larrisa Ybarra",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLB2kVGQZslU5EJMIPUn8A3ToadnfSe_Pvb6qV7DsljTqO43_wg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Tom is very helpful. Called him very last minute & he’s willing to help me out seems very knowledgeable, will leave a update on my cases when they are settled",
      When: "6 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURNOF9YeG9RRRAB",
      rating_float: 5,
      published_at: "2020-01-11T19:32:48.171374Z",
      text_original: "Tom is very helpful. Called him very last minute & he’s willing to help me out seems very knowledgeable, will leave a update on my cases when they are settled"
    },
    {
      Name: "Jana Stolins",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV3gD04rcn24oKL95wP6Q1Cuv5KD3MF0YodFxx3M0g2hbfERoCl=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "VERY helpful people.  Great Staff!  Thank you, folks.  I am so happy you are serving the community with real & smart information.",
      When: "7 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNNcGZtZEJ3EAE",
      rating_float: 5,
      published_at: "2019-11-28T04:45:52.890413Z",
      text_original: "VERY helpful people.  Great Staff!  Thank you, folks.  I am so happy you are serving the community with real & smart information."
    },
    {
      Name: "Christopher McKay",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV1cgBirrqPNQT2jAybC9m9Rki8HPk_WFT80aEaZfom7RAgmTY=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Quick and Expedient response.  I especially liked how nice and patient  the conversation  was.",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUCC6ZaEaBEAE",
      rating_float: 5,
      published_at: "2020-08-28T03:14:54.656409Z",
      text_original: "Quick and Expedient response.  I especially liked how nice and patient  the conversation  was."
    }
  ]
}

// Data Fetching with graceful fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || fallbackData
  return data || fallbackData
})

// Defensive Helper Functions
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T = any>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Facts Derived
const businessTitle = computed(() => cleanStr(b.value?.title) || 'Thomas W Dean Esq. Plc.')
const primaryCategory = computed(() => cleanStr(b.value?.category) || 'Law firm')
const categoriesList = computed(() => {
  const cats = safeArr<string>(b.value?.categories).map(cleanStr).filter(Boolean)
  return cats.length > 0 ? cats : [primaryCategory.value]
})

const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Phoenix')
const state = computed(() => cleanStr(b.value?.complete_address?.state) || 'Arizona')
const borough = computed(() => cleanStr(b.value?.complete_address?.borough) || 'Paradise Valley Village')
const fullAddress = computed(() => cleanStr(b.value?.address) || '14040 N Cave Creek Rd #307, Phoenix, AZ 85022')
const phoneNum = computed(() => cleanStr(b.value?.phone))
const phoneHref = computed(() => phoneNum.value ? `tel:${phoneNum.value.replace(/[^0-9+]/g, '')}` : '')

const ratingScore = computed(() => safeNum(b.value?.review_rating) || 4.9)
const ratingCount = computed(() => safeNum(b.value?.review_count) || 14)

const externalContactUrl = computed(() => {
  const onlineArr = safeArr<{ link?: string }>(b.value?.order_online)
  const firstLink = cleanStr(onlineArr[0]?.link)
  if (firstLink && (firstLink.startsWith('http://') || firstLink.startsWith('https://'))) {
    return firstLink
  }
  return ''
})

const mapsUrl = computed(() => {
  const rawLink = cleanStr(b.value?.link)
  if (rawLink && (rawLink.startsWith('http://') || rawLink.startsWith('https://'))) {
    return rawLink
  }
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=15&output=embed`
  }
  return ''
})

// Enabled Attributes
const enabledAttributes = computed(() => {
  const groups = safeArr<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const result: string[] = []
  for (const g of groups) {
    for (const opt of safeArr(g.options)) {
      if (opt?.enabled && opt?.name) {
        const cleanName = cleanStr(opt.name)
        if (cleanName) result.push(cleanName)
      }
    }
  }
  return result
})

// Client Reviews
interface ReviewItem {
  id: string
  name: string
  rating: number
  text: string
  date: string
  avatar: string
}

const reviewsList = computed<ReviewItem[]>(() => {
  const raw1 = safeArr(b.value?.user_reviews)
  const raw2 = safeArr(b.value?.user_reviews_extended)
  const combined = [...raw1, ...raw2]
  const seen = new Set<string>()
  const list: ReviewItem[] = []

  for (const item of combined) {
    if (!item) continue
    const id = cleanStr(item.review_id) || cleanStr(item.Name) || Math.random().toString()
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanStr(item.text_original) || cleanStr(item.text_translated) || cleanStr(item.Description)
    if (!text) continue

    const name = cleanStr(item.Name) || 'Verified Client'
    const rating = safeNum(item.Rating ?? item.rating_float) || 5
    const dateStr = cleanStr(item.published_at) ? new Date(item.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : cleanStr(item.When)
    const avatar = cleanStr(item.ProfilePicture)

    list.push({ id, name, rating, text, date: dateStr, avatar })
    if (list.length >= 6) break
  }
  return list
})

// Opening Hours and Today's Highlight
const hoursMap = computed(() => {
  const raw = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: Record<string, string> = {}
  for (const d of days) {
    const val = raw[d] || raw[d.toLowerCase()]
    if (Array.isArray(val) && val.length > 0) {
      result[d] = val.map(cleanStr).filter(Boolean).join(', ')
    } else if (typeof val === 'string' && val.trim()) {
      result[d] = cleanStr(val)
    } else {
      result[d] = 'Closed'
    }
  }
  return result
})

const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanStr(b.value?.timezone) || 'America/Phoenix'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// FAQ Items (Data Backed)
const faqItems = computed(() => {
  const items = [
    {
      q: 'What types of legal cases does Thomas W Dean Esq. Plc. handle?',
      a: `Thomas W Dean Esq. Plc. specializes in ${categoriesList.value.join(', ')}. Practice areas include criminal defense, medical marijuana law (AMMA), felony and misdemeanor charges, and legal consultation in Arizona.`
    },
    {
      q: 'Where is your law office located in Phoenix?',
      a: `Our office is located at ${fullAddress.value} in ${borough.value}, Phoenix, Arizona.`
    },
    {
      q: 'What are your regular office hours?',
      a: 'Our office is open Monday through Friday from 9:00 AM to 5:00 PM. We are closed on Saturday and Sunday.'
    },
    {
      q: 'How can I schedule a legal consultation or contact the firm?',
      a: phoneNum.value
        ? `You can call our office directly at ${phoneNum.value} or send us an inquiry through the online contact form on this page.`
        : 'You can reach out to us using the contact form on this page to discuss your case.'
    }
  ]

  if (enabledAttributes.value.length > 0) {
    items.push({
      q: 'Is the office wheelchair accessible?',
      a: `Yes, our office features ${enabledAttributes.value.join(' and ')}.`
    })
  }

  return items
})

// SEO Metadata
const seoTitle = computed(() => `${businessTitle.value} | ${primaryCategory.value} in ${city.value}, ${state.value}`)
const seoDesc = computed(() => `${businessTitle.value} provides expert criminal defense, medical marijuana law (AMMA), and attorney services in ${city.value}, ${state.value}. Rated ${ratingScore.value}★ by clients.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDesc.value
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanStr(b.value?.complete_address?.street) || '14040 N Cave Creek Rd #307',
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: cleanStr(b.value?.complete_address?.postal_code) || '85022',
      addressCountry: 'US'
    },
    telephone: phoneNum.value || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingScore.value,
      reviewCount: ratingCount.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNum(b.value?.latitude) ?? 33.614982,
      longitude: safeNum(b.value?.longitude ?? b.value?.longtitude) ?? -112.034922
    }
  })
])

// Mobile Menu Navigation State & Accessibility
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

// Contact Form Reactive State & Logic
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
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const trimmedName = formState.name.trim()
  if (!trimmedName) {
    formErrors.name = 'Please enter your name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be under 100 characters.'
    isValid = false
  }

  const trimmedEmail = formState.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMsg = formState.message.trim()
  if (!trimmedMsg) {
    formErrors.message = 'Please enter your message.'
    isValid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.message = 'Message must be under 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  formStatus.value = 'sending'
  formFeedbackMessage.value = ''

  // Honeypot check for spam bots
  if (formState.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly at our phone number.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors in the form before submitting.'
    return
  }

  const name = formState.name.trim()
  const email = formState.email.trim()
  const phone = formState.phone.trim()
  const msg = formState.message.trim()

  const recipient = 'info@attorneyforcannabis.com'
  const subject = `Legal Inquiry from ${name} via Website`
  const bodyText = `Name: ${name}\nEmail: ${email}${phone ? `\nPhone: ${phone}` : ''}\n\nMessage:\n${msg}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been opened. Please hit send to deliver your message. If it did not open, call us at ${phoneNum.value || '(602) 635-4990'}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to automatically open your email app. Please call us directly at ${phoneNum.value || '(602) 635-4990'}.`
  }
}

// Avatar Error Fallback Handler
const failedAvatars = reactive<Record<string, boolean>>({})
function onAvatarError(id: string) {
  failedAvatars[id] = true
}

// Accordion open states for FAQ
const openFaqIndex = ref<number | null>(0)
function toggleFaq(index: number) {
  openFaqIndex.value = openFaqIndex.value === index ? null : index
}
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="
      --brand: #1e3a8a;
      --brand-dark: #1e293b;
      --brand-soft: #eff6ff;
      --brand-ink: #1e3a8a;
    "
  >
    <!-- Skip to Main Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-slate-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Logo / Title -->
        <a href="#" class="flex items-center gap-3 text-slate-900 hover:text-slate-800 transition-colors">
          <div class="size-10 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center font-serif text-xl font-bold shadow-xs shrink-0">
            D
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-lg leading-tight tracking-tight text-slate-900">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              {{ primaryCategory }} &bull; Phoenix, AZ
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors py-2">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors py-2">Practice Areas</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors py-2">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-2">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-2">Hours</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors py-2">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-2">Contact</a>
        </nav>

        <!-- Header Action Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="phoneHref"
            :href="phoneHref"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400 shrink-0" aria-hidden="true" />
            <span>{{ phoneNum }}</span>
          </a>
          <a
            v-else-if="externalContactUrl"
            :href="externalContactUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition-colors shadow-xs"
          >
            <span>Consultation</span>
            <UIcon name="i-lucide-external-link" class="size-4 shrink-0" aria-hidden="true" />
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 transition-colors"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a
          href="#why-us"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Contact
        </a>

        <div class="pt-2 flex flex-col gap-2">
          <a
            v-if="phoneHref"
            :href="phoneHref"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-slate-900 text-white font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
            <span>Call {{ phoneNum }}</span>
          </a>
          <a
            v-if="externalContactUrl"
            :href="externalContactUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-amber-500 text-slate-950 font-semibold text-center"
            @click="closeMobileMenu"
          >
            <span>Online Legal Consultation</span>
            <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white py-16 md:py-24 border-b border-slate-800 overflow-hidden">
        <!-- Subtle Grid Pattern Background -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]" aria-hidden="true"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Hero Left Column Text -->
            <div class="lg:col-span-7 space-y-6 text-balance">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-xs font-semibold text-amber-400">
                <UIcon name="i-lucide-shield-check" class="size-4 shrink-0" aria-hidden="true" />
                <span>Arizona Criminal Defense & Medical Marijuana Law</span>
              </div>

              <h1 class="text-3xl sm:text-4xl md:text-5xl font-serif font-bold text-white tracking-tight leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-lg md:text-xl text-slate-300 font-normal leading-relaxed text-pretty">
                Dedicated criminal defense attorney providing firm legal representation in Phoenix, Paradise Valley Village, and across Arizona. Specializing in AMMA medical marijuana protection, felony reductions, and complete case dismissals.
              </p>

              <!-- Hero Rating & Attribute Badges -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-2 bg-slate-800/80 px-3.5 py-2 rounded-lg border border-slate-700/60">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-white text-sm">{{ ratingScore }}</span>
                  <span class="text-slate-400 text-xs">({{ ratingCount }} verified reviews)</span>
                </div>

                <div v-if="enabledAttributes.length > 0" class="flex items-center gap-1.5 bg-slate-800/80 px-3.5 py-2 rounded-lg border border-slate-700/60 text-xs text-slate-300">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-sky-400" aria-hidden="true" />
                  <span>Wheelchair Accessible Office</span>
                </div>
              </div>

              <!-- Hero Call to Action Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a
                  v-if="phoneHref"
                  :href="phoneHref"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-base transition-colors shadow-md"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call (602) 635-4990</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base transition-colors border border-slate-700"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-300" aria-hidden="true" />
                  <span>Send Legal Inquiry</span>
                </a>
                <a
                  v-if="externalContactUrl"
                  :href="externalContactUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-transparent hover:bg-slate-800/50 text-slate-300 hover:text-white font-medium text-base transition-colors border border-slate-700/80"
                >
                  <span>attorneyforcannabis.com</span>
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Hero Right Column Highlight Card -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/90 border border-slate-700/80 rounded-2xl p-6 sm:p-8 shadow-xl space-y-6">
                <div class="flex items-center justify-between border-b border-slate-700 pb-4">
                  <span class="text-xs uppercase tracking-wider text-slate-400 font-semibold">Legal Office Summary</span>
                  <span class="inline-flex items-center gap-1 text-xs text-emerald-400 font-medium">
                    <span class="size-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span>Active Practice</span>
                  </span>
                </div>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <p class="font-semibold text-white">Location</p>
                      <p class="text-slate-300">{{ fullAddress }}</p>
                      <p class="text-xs text-slate-400 mt-0.5">{{ borough }}, Phoenix</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <p class="font-semibold text-white">Office Hours</p>
                      <p class="text-slate-300">Monday &ndash; Friday: 9:00 AM &ndash; 5:00 PM</p>
                      <p class="text-xs text-slate-400 mt-0.5">Saturday &amp; Sunday: Closed</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-scale" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <p class="font-semibold text-white">Core Practice Areas</p>
                      <p class="text-slate-300">Criminal Defense, AMMA Medical Marijuana Defense, Felony Reductions</p>
                    </div>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-700">
                  <a
                    href="#contact"
                    class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-sm transition-colors"
                  >
                    <span>Request Confidential Consultation</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-100">
            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">4.9 / 5.0</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider mt-1">Client Satisfaction</div>
            </div>
            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">14</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider mt-1">Verified Client Reviews</div>
            </div>
            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">Phoenix, AZ</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider mt-1">Paradise Valley Village</div>
            </div>
            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">AMMA Legal</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider mt-1">Cannabis Defense Focus</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Info Block -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
                <UIcon name="i-lucide-building-2" class="size-4 shrink-0" aria-hidden="true" />
                <span>About Attorney Thomas W Dean</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                Focused Legal Defense When You Need It Most
              </h2>

              <p class="text-slate-700 text-base sm:text-lg leading-relaxed">
                Thomas W Dean Esq. Plc. is a specialized criminal justice law practice based in Phoenix, Arizona. Attorney Tom Dean provides dedicated legal advocacy for individuals facing complex criminal charges, medical marijuana prosecutions under the Arizona Medical Marijuana Act (AMMA), and felony allegations.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Client feedback highlights Attorney Tom Dean’s willingness to act aggressively on behalf of clients, assisting both directly and as co-counsel to achieve complete case dismissals, charge reductions from felony to misdemeanor, and unsupervised probation outcomes.
              </p>

              <!-- Attributes Grid -->
              <div class="pt-4 border-t border-slate-200">
                <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider mb-3">Office Facilities &amp; Accessibility</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-slate-700">
                  <li v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center gap-2 bg-white p-3 rounded-lg border border-slate-200 shadow-2xs">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 shrink-0" aria-hidden="true" />
                    <span>{{ attr }}</span>
                  </li>
                  <li class="flex items-center gap-2 bg-white p-3 rounded-lg border border-slate-200 shadow-2xs">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600 shrink-0" aria-hidden="true" />
                    <span>Located in Paradise Valley Village</span>
                  </li>
                  <li class="flex items-center gap-2 bg-white p-3 rounded-lg border border-slate-200 shadow-2xs">
                    <UIcon name="i-lucide-phone-call" class="size-5 text-slate-600 shrink-0" aria-hidden="true" />
                    <span>Direct Attorney &amp; Paralegal Support</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Right Visual Block -->
            <div class="lg:col-span-5">
              <div class="bg-white rounded-2xl border border-slate-200 shadow-md p-6 sm:p-8 space-y-6">
                <div class="flex items-center gap-4 border-b border-slate-100 pb-4">
                  <div class="size-12 rounded-xl bg-slate-900 text-amber-400 flex items-center justify-center font-serif text-2xl font-bold">
                    T
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-lg text-slate-900">Thomas W Dean, Esq.</h3>
                    <p class="text-xs text-slate-500 font-medium">Licensed Attorney in Arizona</p>
                  </div>
                </div>

                <div class="space-y-3">
                  <div class="bg-slate-50 p-4 rounded-xl border border-slate-200/80">
                    <span class="text-xs font-bold text-amber-700 uppercase tracking-wider">Client Feedback Spotlight</span>
                    <blockquote class="text-sm italic text-slate-700 mt-1">
                      &ldquo;This lawyer will not back down... Attorney Thomas Dean helped dismiss a court case for me... Highly recommend Tom Dean!&rdquo;
                    </blockquote>
                    <p class="text-xs text-slate-500 text-right mt-2 font-medium">&mdash; Verified Client Feedback</p>
                  </div>

                  <div class="p-4 bg-amber-50/60 rounded-xl border border-amber-200/70 text-xs text-amber-900 leading-relaxed">
                    <strong>Notice:</strong> Confidential legal matters should be discussed directly over phone or via encrypted communication. Contacting the firm does not automatically establish an attorney-client relationship.
                  </div>
                </div>

                <a
                  href="#contact"
                  class="w-full inline-flex justify-center items-center gap-2 px-4 py-3 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors"
                >
                  <span>Contact Attorney Office</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS SECTION -->
      <section id="services" class="py-16 md:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-scale" class="size-4 shrink-0" aria-hidden="true" />
              <span>Legal Offerings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Legal Services &amp; Practice Areas
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Providing defense and consultation across criminal justice, medical marijuana statute compliance, and felony representation in Arizona courts.
            </p>
          </div>

          <!-- Practice Areas Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Card 1 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-shield-alert" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Criminal Defense</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Defense representation for criminal charges in Arizona superior and municipal courts. Dedicated advocacy focused on protecting rights, challenging evidence, and pursuing charge dismissals or reductions.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                Category: Criminal Justice Attorney
              </div>
            </div>

            <!-- Card 2 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-file-text" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Medical Marijuana Defense (AMMA)</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Specialized legal defense regarding Arizona Medical Marijuana Act compliance, expired card issues, possession allegations, and defense against improper criminalization of medical patients.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                Specialized Focus: AMMA Defense
              </div>
            </div>

            <!-- Card 3 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-gavel" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Felony &amp; Misdemeanor Representation</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Legal assistance aimed at negotiating felony charge reductions down to misdemeanors or unsupervised probation, minimizing long-term record impacts for clients with prior records.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                Court Defense &amp; Negotiations
              </div>
            </div>

            <!-- Card 4 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Co-Counsel Legal Assistance</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Acting on behalf of clients alongside appointed Public Defenders or local counsel to provide technical expertise on Arizona statutes and assist in complete case dismissal motions.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                County &amp; Superior Court Collaboration
              </div>
            </div>

            <!-- Card 5 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-compass" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Immigration Law Consultation</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Consultation regarding immigration matters and legal representation for non-citizens facing legal complexity or statutory compliance issues in Arizona.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                Category: Immigration Attorney
              </div>
            </div>

            <!-- Card 6 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 hover:border-slate-300 transition-colors shadow-2xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone-incoming" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Urgent Case Consultations</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Providing responsive initial telephone consultations and assistance for urgent legal situations, traffic stops, and sudden court proceedings.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-700">
                Direct Contact &amp; Inquiry
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-16 md:py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-400 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-award" class="size-4 shrink-0" aria-hidden="true" />
              <span>Attributed Strengths</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
              Why Clients Choose Attorney Tom Dean
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              Based directly on verified client feedback and recorded case achievements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-6 space-y-3">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                1
              </div>
              <h3 class="text-lg font-serif font-bold text-white">Proven Case Dismissals</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Reviewers specifically note Attorney Dean&rsquo;s capability in securing full case dismissals and negotiating felony reductions down to misdemeanors with unsupervised probation.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-6 space-y-3">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                2
              </div>
              <h3 class="text-lg font-serif font-bold text-white">Deep Knowledge of Arizona Law</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Clients highlight his technical understanding of the Arizona Medical Marijuana Act (AMMA), enabling effective legal defense even across different county jurisdictions.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-6 space-y-3">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                3
              </div>
              <h3 class="text-lg font-serif font-bold text-white">Responsive &amp; Patient Staff</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Feedback commends both Tom Dean and paralegal Pam for being patient, quick to respond, and willing to take urgent calls to assist clients in stressful situations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-12 bg-amber-500 text-slate-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
          <div class="space-y-1">
            <h3 class="text-2xl font-serif font-bold tracking-tight">Need Legal Representation in Phoenix?</h3>
            <p class="text-slate-900 text-sm sm:text-base font-medium">
              Call Attorney Thomas W Dean for confidential legal inquiries.
            </p>
          </div>
          <div class="flex flex-wrap gap-4 justify-center">
            <a
              v-if="phoneHref"
              :href="phoneHref"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-slate-950 hover:bg-slate-800 text-white font-bold text-sm transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
              <span>Call (602) 635-4990</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-white hover:bg-slate-100 text-slate-950 font-bold text-sm transition-colors shadow-xs"
            >
              <span>Send Online Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-4 shrink-0" aria-hidden="true" />
              <span>Client Testimonials</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Selected Client Reviews
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Read authentic feedback from individuals who received legal assistance from Attorney Thomas W Dean.
            </p>
          </div>

          <!-- Rating Overview Box -->
          <div class="bg-white rounded-2xl border border-slate-200 p-6 md:p-8 shadow-xs mb-12 max-w-xl mx-auto">
            <div class="flex flex-col sm:flex-row items-center gap-6 justify-center text-center sm:text-left">
              <div class="text-center">
                <div class="text-5xl font-serif font-bold text-slate-900">{{ ratingScore }}</div>
                <div class="flex text-amber-400 justify-center my-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <div class="text-xs text-slate-500 font-medium">Overall Rating ({{ ratingCount }} Reviews)</div>
              </div>

              <!-- Star Rating Breakdown -->
              <div class="w-full sm:w-64 space-y-1.5 text-xs">
                <div class="flex items-center gap-2">
                  <span class="w-8 font-semibold text-slate-700 text-right">5 ★</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 93%;"></div>
                  </div>
                  <span class="w-6 text-slate-500">13</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-8 font-semibold text-slate-700 text-right">4 ★</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 7%;"></div>
                  </div>
                  <span class="w-6 text-slate-500">1</span>
                </div>
                <div class="flex items-center gap-2 text-slate-400">
                  <span class="w-8 text-right">3 ★</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                  </div>
                  <span class="w-6">0</span>
                </div>
                <div class="flex items-center gap-2 text-slate-400">
                  <span class="w-8 text-right">2 ★</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                  </div>
                  <span class="w-6">0</span>
                </div>
                <div class="flex items-center gap-2 text-slate-400">
                  <span class="w-8 text-right">1 ★</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                  </div>
                  <span class="w-6">0</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <article
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-white rounded-xl p-6 border border-slate-200 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Review Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.avatar && !failedAvatars[rev.id]"
                      :src="rev.avatar"
                      :alt="rev.name"
                      class="size-10 rounded-full object-cover border border-slate-200 shrink-0"
                      referrerpolicy="no-referrer"
                      decoding="async"
                      loading="lazy"
                      @error="onAvatarError(rev.id)"
                    />
                    <div
                      v-else
                      class="size-10 rounded-full bg-slate-900 text-amber-400 font-bold text-sm flex items-center justify-center shrink-0"
                    >
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm leading-tight">{{ rev.name }}</h3>
                      <p class="text-xs text-slate-500 font-medium">{{ rev.date }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <!-- Review Content -->
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  &ldquo;{{ rev.text }}&rdquo;
                </p>
              </div>

              <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Client Feedback</span>
                <span class="text-slate-500">Google Review</span>
              </div>
            </article>
          </div>

          <!-- Review Link Disclaimer -->
          <div class="mt-12 text-center text-xs text-slate-500">
            Selected reviews representing client experiences. Outcomes depend on individual case facts and Arizona statutory provisions.
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0" aria-hidden="true" />
                <span>Schedule &amp; Availability</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                Office Hours
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Our Phoenix law office operates on regular business weekdays to handle client inquiries, case filings, and legal strategy sessions.
              </p>

              <div class="p-4 bg-slate-50 rounded-xl border border-slate-200 text-xs text-slate-600 space-y-1">
                <p class="font-bold text-slate-900">Timezone Context:</p>
                <p>America/Phoenix (Mountain Standard Time &bull; MST)</p>
              </div>
            </div>

            <!-- Right Schedule List -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-xs">
                <h3 class="text-lg font-serif font-bold text-slate-900 mb-6 border-b border-slate-200 pb-3">
                  Weekly Schedule
                </h3>

                <ul class="space-y-3">
                  <li
                    v-for="(h, day) in hoursMap"
                    :key="day"
                    class="flex items-center justify-between p-3.5 rounded-lg text-sm transition-colors"
                    :class="[
                      todayName === day
                        ? 'bg-amber-100/80 border border-amber-300 font-semibold text-slate-900'
                        : 'bg-white border border-slate-200 text-slate-700'
                    ]"
                  >
                    <span class="flex items-center gap-2">
                      <span class="font-bold text-slate-900">{{ day }}</span>
                      <span
                        v-if="todayName === day"
                        class="text-xs px-2 py-0.5 rounded-full bg-amber-500 text-slate-950 font-bold uppercase tracking-wider"
                      >
                        Today
                      </span>
                    </span>

                    <span :class="h === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-800'">
                      {{ h }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 md:py-24 bg-slate-50 scroll-mt-20 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" aria-hidden="true" />
              <span>Office Location</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Visit Our Phoenix Office
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Located at 14040 N Cave Creek Rd #307 in Paradise Valley Village, Phoenix, AZ.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Location Details Box -->
            <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-xs space-y-6">
              <h3 class="text-xl font-serif font-bold text-slate-900 border-b border-slate-100 pb-4">
                Address &amp; Contact Details
              </h3>

              <div class="space-y-4 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Physical Address</p>
                    <p>{{ fullAddress }}</p>
                    <p class="text-xs text-slate-500 mt-0.5">Borough: {{ borough }}</p>
                  </div>
                </div>

                <div v-if="phoneNum" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Telephone</p>
                    <a :href="phoneHref" class="text-slate-900 hover:underline font-semibold">
                      {{ phoneNum }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Building Features</p>
                    <p>Wheelchair accessible entrance &amp; parking lot</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex justify-center items-center gap-2 px-4 py-3 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Box -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs h-[400px]">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Office Location Map"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 text-sm">
                Map location data available via Google Maps link above.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-700 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4 shrink-0" aria-hidden="true" />
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Clear answers regarding our law practice, office location, and legal services.
            </p>
          </div>

          <!-- Native Accessible Accordions -->
          <div class="space-y-4">
            <div
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="border border-slate-200 rounded-xl overflow-hidden transition-colors"
              :class="openFaqIndex === idx ? 'bg-slate-50/80 border-slate-300' : 'bg-white'"
            >
              <button
                type="button"
                class="w-full px-6 py-4 text-left font-serif font-bold text-slate-900 flex justify-between items-center gap-4 text-base sm:text-lg"
                :aria-expanded="openFaqIndex === idx"
                @click="toggleFaq(idx)"
              >
                <span>{{ item.q }}</span>
                <UIcon
                  :name="openFaqIndex === idx ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'"
                  class="size-5 text-amber-600 shrink-0"
                  aria-hidden="true"
                />
              </button>
              <div
                v-show="openFaqIndex === idx"
                class="px-6 pb-5 text-slate-700 text-sm leading-relaxed border-t border-slate-100 pt-3"
              >
                {{ item.a }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 md:py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-amber-400 font-semibold text-xs uppercase tracking-wider">
              <UIcon name="i-lucide-mail" class="size-4 shrink-0" aria-hidden="true" />
              <span>Get In Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
              Contact Thomas W Dean Esq. Plc.
            </h2>
            <p class="text-slate-300 text-base sm:text-lg">
              Reach out to discuss your legal defense inquiry or schedule a consultation.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-slate-800/80 p-8 rounded-2xl border border-slate-700">
              <h3 class="text-xl font-serif font-bold text-white border-b border-slate-700 pb-4">
                Direct Contact Methods
              </h3>

              <div class="space-y-6 text-sm text-slate-300">
                <div v-if="phoneNum" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white text-base">Call Office</h4>
                    <a :href="phoneHref" class="text-amber-400 hover:underline text-base font-semibold">
                      {{ phoneNum }}
                    </a>
                    <p class="text-xs text-slate-400 mt-1">Mon &ndash; Fri: 9:00 AM &ndash; 5:00 PM MST</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white text-base">Office Address</h4>
                    <p class="text-slate-200">{{ fullAddress }}</p>
                    <p class="text-xs text-slate-400 mt-1">Phoenix, AZ 85022 &bull; Paradise Valley Village</p>
                  </div>
                </div>

                <div v-if="externalContactUrl" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-globe" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white text-base">Online Contact Page</h4>
                    <a
                      :href="externalContactUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-amber-400 hover:underline text-sm flex items-center gap-1 mt-0.5"
                    >
                      <span>attorneyforcannabis.com/contact</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                    </a>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-slate-900/90 rounded-xl border border-slate-700 text-xs text-slate-400 leading-relaxed">
                <p class="font-semibold text-slate-300 mb-1">Privacy Notice:</p>
                Submitting a message does not create an attorney-client relationship. Please do not submit confidential or sensitive case details through this initial form.
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7 bg-white text-slate-900 p-8 rounded-2xl border border-slate-200 shadow-xl">
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">
                Send a Message
              </h3>
              <p class="text-sm text-slate-600 mb-6">
                This form prepares a direct email message to our law office using your default email application.
              </p>

              <!-- Feedback Messages -->
              <div
                v-if="formFeedbackMessage"
                class="mb-6 p-4 rounded-lg text-sm"
                :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                aria-live="polite"
              >
                {{ formFeedbackMessage }}
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Field for Spam Prevention -->
                <div class="sr-only" aria-hidden="true">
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

                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                    Your Name <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="form-name"
                    v-model="formState.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 bg-white focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900 transition-colors"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    placeholder="John Doe"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                    Your Email Address <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="form-email"
                    v-model="formState.email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    required
                    maxlength="254"
                    class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 bg-white focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900 transition-colors"
                    :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    placeholder="john@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="form-phone"
                    v-model="formState.phone"
                    type="tel"
                    name="tel"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 bg-white focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900 transition-colors"
                    placeholder="(602) 000-0000"
                  />
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1">
                    Inquiry Message <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="formState.message"
                    name="message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 bg-white focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900 transition-colors resize-y"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'msg-error' : undefined"
                    placeholder="Briefly describe your legal inquiry..."
                  ></textarea>
                  <p v-if="formErrors.message" id="msg-error" class="text-xs text-rose-600 mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Form Submit Button -->
                <div class="pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-slate-900 hover:bg-slate-800 disabled:opacity-50 text-white font-bold text-base transition-colors min-h-[44px]"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-send" class="size-5 text-amber-400" aria-hidden="true" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Message Email' }}</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand Info -->
          <div class="space-y-3 md:col-span-2">
            <div class="flex items-center gap-3 text-white font-serif font-bold text-lg">
              <div class="size-8 rounded-md bg-amber-500 text-slate-950 flex items-center justify-center font-serif text-base font-bold">
                D
              </div>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 max-w-sm leading-relaxed">
              Criminal defense attorney legal practice serving Phoenix, Paradise Valley Village, and clients statewide across Arizona courts. Specializing in AMMA compliance and criminal defense.
            </p>
            <p class="text-xs text-slate-500">
              Address: {{ fullAddress }}
            </p>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="space-y-2">
            <h4 class="text-xs uppercase font-bold text-slate-200 tracking-wider">Navigation</h4>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Practice Areas</a></li>
              <li><a href="#why-us" class="hover:text-amber-400 transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">Office Hours</a></li>
              <li><a href="#faq" class="hover:text-amber-400 transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Col 3: Legal Contact Summary -->
          <div class="space-y-2">
            <h4 class="text-xs uppercase font-bold text-slate-200 tracking-wider">Office Hours Summary</h4>
            <p class="text-xs text-slate-400">Monday &ndash; Friday: 9 AM &ndash; 5 PM</p>
            <p class="text-xs text-slate-400">Saturday &amp; Sunday: Closed</p>
            <div v-if="phoneNum" class="pt-2">
              <a :href="phoneHref" class="text-xs font-bold text-amber-400 hover:underline">
                Call {{ phoneNum }}
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Phoenix, Arizona &bull; Criminal Defense Legal Services</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div
      class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg"
    >
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="phoneHref"
          :href="phoneHref"
          class="flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-amber-500 text-slate-950 font-bold text-sm text-center min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Office</span>
        </a>
        <a
          v-else
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-amber-500 text-slate-950 font-bold text-sm text-center min-h-[44px]"
        >
          <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>

        <a
          href="#contact"
          class="flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-slate-800 text-white font-semibold text-sm text-center border border-slate-700 min-h-[44px]"
        >
          <UIcon name="i-lucide-mail" class="size-4 text-amber-400" aria-hidden="true" />
          <span>Send Message</span>
        </a>
      </div>
    </div>
  </div>
</template>
