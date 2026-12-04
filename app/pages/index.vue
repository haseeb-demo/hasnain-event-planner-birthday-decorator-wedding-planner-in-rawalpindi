<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Hasnain Event Planner | Birthday Decorator & wedding planner in Rawalpindi",
  category: "Event planner",
  categories: [
    "Event planner",
    "Balloon artist",
    "Event management company",
    "Event technology service",
    "Event venue",
    "Party planner",
    "Wedding planner"
  ],
  address: "Dhoke Kala Khan, Rawalpindi, 46000, Pakistan",
  phone: "+92 317 9935917",
  latitude: 33.6494375,
  longitude: 73.0928125,
  review_count: 3,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 3 },
  user_reviews: [
    { Name: "Husnain Ali", Rating: 5, published_at: "2026-10-16T09:00:24.976064Z" },
    { Name: "Ahmad Shah", Rating: 5, published_at: "2026-11-11T19:41:25.430674Z" },
    { Name: "Hasnain Event Planner", Rating: 5, published_at: "2026-04-03T06:37:10.129151Z" }
  ],
  accessibility: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot"]
}

const styles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

useSeoMeta({
  title: `${business.title}`,
  description: `Professional event planning and decoration services in Rawalpindi. Specializing in birthdays and weddings. Rated 5.0 stars.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const isOpen = ref(false)
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="styles">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#home" class="text-lg font-semibold truncate">{{ business.title.split('|')[0] }}</a>
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-4 py-2 rounded-sm text-sm hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>
        <button @click="isOpen = !isOpen" class="md:hidden p-2" aria-label="Toggle menu" :aria-expanded="isOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isOpen" class="md:hidden border-t border-stone-100 bg-white p-4 space-y-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isOpen = false" class="block py-2">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <section id="home" class="max-w-7xl mx-auto px-4 sm:px-6 py-16 md:py-24">
        <h1 class="text-4xl md:text-6xl font-bold tracking-tight text-balance">{{ business.title.split('|')[0] }}</h1>
        <p class="mt-6 text-xl text-stone-600 max-w-2xl">Professional birthday decoration and wedding planning services in Rawalpindi. Committed to creating memorable events.</p>
        <div class="mt-10 flex gap-4">
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-8 py-3 rounded-sm font-medium hover:bg-(--brand-dark) transition-colors">Call Now</a>
          <a href="#contact" class="bg-stone-100 px-8 py-3 rounded-sm font-medium hover:bg-stone-200 transition-colors">Get Directions</a>
        </div>
        <div class="mt-8 flex items-center gap-2 text-sm text-stone-500">
          <UIcon name="i-lucide-star" class="text-(--brand) size-5" />
          <span class="font-bold text-stone-900">{{ business.review_rating }}</span>
          <span>({{ business.review_count }} verified Google reviews)</span>
        </div>
      </section>

      <section id="services" class="bg-(--brand-soft) py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold mb-8">Our Specializations</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="cat in business.categories" :key="cat" class="bg-white p-6 rounded-sm border border-stone-100 shadow-xs">
              <h3 class="font-semibold text-lg">{{ cat }}</h3>
            </div>
          </div>
          <div v-if="business.accessibility.length" class="mt-12 bg-white p-6 rounded-sm border border-stone-100">
            <h3 class="font-bold mb-4">Accessibility</h3>
            <ul class="flex flex-wrap gap-3">
              <li v-for="attr in business.accessibility" :key="attr" class="flex items-center gap-2 text-sm">
                <UIcon name="i-lucide-check-circle" class="text-(--brand) size-4" />
                {{ attr }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 max-w-7xl mx-auto px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in business.user_reviews" :key="review.published_at" class="border-b border-stone-200 pb-6">
            <div class="flex items-center justify-between mb-2">
              <span class="font-bold">{{ review.Name }}</span>
              <div class="flex">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 text-(--brand)" />
              </div>
            </div>
            <p class="text-sm text-stone-500">{{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div>
              <p class="text-lg mb-4">{{ business.address }}</p>
              <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="flex items-center gap-2 text-(--brand) font-semibold hover:underline mb-2">
                <UIcon name="i-lucide-phone" /> {{ business.phone }}
              </a>
              <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="inline-block mt-4 bg-stone-900 text-white px-6 py-2 rounded-sm hover:bg-stone-700">Get Directions</a>
            </div>
            <div class="h-64 bg-stone-200 rounded-sm overflow-hidden">
              <iframe :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" width="100%" height="100%" title="Map location" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 py-8 text-center text-sm text-stone-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title.split('|')[0] }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
