<template>
  <main class="min-h-screen overflow-x-hidden bg-[#141726] text-[#eef0f5] pb-14">
    <!-- Top Navigation (Identical to /home) -->
    <div class="fixed top-4 inset-x-0 z-40 px-4 md:px-10">
      <div
        class="mx-auto max-w-[78.75rem] rounded-3xl md:rounded-full bg-white/95 backdrop-blur border border-border shadow-xl shadow-[#123B8F]/10 px-4 md:px-5 lg:px-6 py-2 md:py-0 text-text">
        <div class="hidden md:flex h-16 min-h-16 items-center justify-between gap-3 lg:gap-4">
          <div
            class="flex min-w-0 flex-1 items-center gap-0.5 lg:gap-1 overflow-x-auto [scrollbar-width:none] [&::-webkit-scrollbar]:hidden">
            <button v-for="item in quickNavItems" :key="item.id" type="button"
              class="shrink-0 text-[10px] lg:text-[11px] xl:text-xs font-bold uppercase tracking-wide px-2 lg:px-3 py-2 rounded-md cursor-pointer hover:bg-gray-300 hover:text-primary transition-colors whitespace-nowrap"
              @click="goToHomeSection(item.id)">
              {{ item.label }}
            </button>
          </div>
          <div class="flex shrink-0 items-center gap-1.5 lg:gap-2">
            <router-link :to="authNavLink.to"
              class="shrink-0 text-[10px] lg:text-[11px] xl:text-xs bg-primary text-white font-bold uppercase tracking-wide px-3 lg:px-4 py-2 rounded-md cursor-pointer hover:bg-primary/80 hover:text-white transition-colors whitespace-nowrap">
              {{ authNavLink.label }}
            </router-link>
          </div>
        </div>

        <div class="md:hidden">
          <div class="h-12 relative flex items-center justify-center gap-2">
            <router-link to="/about-us"
              class="text-xs font-bold uppercase tracking-wide px-3 py-2 rounded-md cursor-pointer hover:bg-gray-300 hover:text-primary transition-colors">
              Tentang Kami
            </router-link>
            <button type="button"
              class="absolute right-0 inline-flex h-10 w-10 items-center justify-center rounded-md border border-border text-text hover:bg-gray-300 transition-colors"
              aria-label="Toggle menu" @click="isMobileMenuOpen = !isMobileMenuOpen">
              <span class="text-xl leading-none">{{ isMobileMenuOpen ? 'x' : '=' }}</span>
            </button>
          </div>

          <div v-if="isMobileMenuOpen" class="pb-3 pt-2 border-t border-border">
            <div class="grid gap-1 text-center">
              <router-link to="/selayang-pandang"
                class="text-xs font-bold uppercase tracking-wide px-3 py-2 rounded-md cursor-pointer hover:bg-gray-300 hover:text-primary transition-colors"
                @click="isMobileMenuOpen = false">
                Selayang Pandang
              </router-link>
              <button v-for="item in quickNavItems" :key="`mobile-${item.id}`" type="button"
                class="text-xs font-bold uppercase tracking-wide px-3 py-2 rounded-md cursor-pointer hover:bg-gray-300 hover:text-primary transition-colors"
                @click="goToHomeSection(item.id)">
                {{ item.label }}
              </button>
              <router-link :to="authNavLink.to"
                class="mt-2 px-4 py-2 rounded-md bg-primary text-white text-center text-xs font-bold uppercase tracking-wide hover:bg-secondary transition-colors"
                @click="isMobileMenuOpen = false">
                {{ isAuthenticated ? 'Masuk' : 'Masuk Ke Platform' }}
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="mx-auto max-w-7xl px-4 sm:px-6 md:px-10 pt-24 sm:pt-28 md:pt-32">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-start">
        <!-- Left Portrait Frame -->
        <aside class="lg:col-span-5 lg:sticky lg:top-28">
          <div class="rounded-2xl border border-white/12 bg-[#1c1d2f] p-4 sm:p-5">
            <div class="overflow-hidden rounded-xl border border-white/10 bg-[#23253b]">
              <img
                :src="taruna2"
                alt="Taruna Pratistha Cendekia Prestasi"
                class="w-full h-[320px] sm:h-[400px] lg:h-[460px] object-cover object-top"
              />
            </div>

            <div class="mt-4 pt-4 border-t border-white/10 flex items-center justify-between gap-4">
              <div>
                <p class="text-sm font-semibold text-white">Pratistha Cendekia Prestasi</p>
                <p class="mt-0.5 text-xs text-[#a3a9b8]">Akademik, mental, fisik, dan karakter</p>
              </div>
              <span class="shrink-0 rounded-lg border border-[#c9a84c]/40 bg-[#c9a84c]/12 px-2.5 py-1 text-xs font-medium text-[#facc15]">
                AKPOL &amp; Bintara
              </span>
            </div>
          </div>
        </aside>

        <!-- Right Editorial Content -->
        <section class="lg:col-span-7 space-y-6">
          <div>
            <p class="text-xs sm:text-sm font-medium text-[#facc15]">Selayang Pandang</p>
            <h1 class="mt-2 text-2xl sm:text-3xl md:text-4xl font-semibold tracking-tight text-white leading-tight">
              Fondasi Terarah untuk Seleksi Taruna AKPOL dan Bintara Polisi
            </h1>
            <p class="mt-4 text-sm sm:text-base text-[#cbd5e1] leading-relaxed">
              Selamat datang di <span class="font-semibold text-white">Pratistha Cendekia Prestasi</span>, tempat
              pembinaan calon taruna AKPOL dan calon bintara polisi yang dipersiapkan secara terarah, disiplin, dan
              profesional untuk menghadapi seluruh tahapan seleksi Kepolisian Negara Republik Indonesia.
            </p>
          </div>

          <!-- 4 Pilar Pembinaan -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            <article
              v-for="pillar in pillars"
              :key="pillar.title"
              class="rounded-xl border border-white/10 bg-[#1c1d2f] p-4"
            >
              <div class="flex items-center gap-3">
                <div class="inline-flex h-9 w-9 shrink-0 items-center justify-center rounded-lg border border-[#eab308]/30 bg-[#eab308]/12 text-[#facc15]">
                  <component :is="pillar.icon" class="h-4 w-4" :stroke-width="1.5" />
                </div>
                <h2 class="text-sm sm:text-base font-semibold text-white">{{ pillar.title }}</h2>
              </div>
              <p class="mt-2.5 text-xs sm:text-sm text-[#a3a9b8] leading-relaxed">
                {{ pillar.desc }}
              </p>
            </article>
          </div>

          <!-- Makna Pratistha -->
          <div class="rounded-xl border border-white/12 border-l-2 border-l-[#eab308] bg-[#1c1d2f] p-5 space-y-3">
            <p class="text-sm font-semibold text-[#facc15]">Makna dan Komitmen Pratistha</p>
            <p class="text-sm text-[#cbd5e1] leading-relaxed">
              Dalam persaingan seleksi yang semakin ketat, keberhasilan tidak hanya ditentukan oleh kecerdasan, tetapi
              juga oleh strategi belajar yang tepat, simulasi seleksi yang realistis, dan pendampingan mentor
              berpengalaman secara konsisten.
            </p>
            <p class="text-sm text-[#cbd5e1] leading-relaxed">
              Nama <span class="font-semibold text-white">Pratistha</span> melambangkan kehormatan, keteguhan, dan
              fondasi kuat dalam meraih cita-cita. Kami menanamkan semangat juang, integritas, kedisiplinan, serta
              mental pantang menyerah agar peserta tidak hanya lulus seleksi Taruna AKPOL dan Bintara Polisi, tetapi juga
              siap menjadi generasi pemimpin bangsa.
            </p>
          </div>

          <!-- Actions -->
          <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
            <router-link
              to="/signup"
              class="inline-flex h-11 items-center justify-center rounded-lg bg-[#eab308] hover:bg-[#ca8a04] px-6 text-sm font-semibold text-[#111827] transition-colors"
            >
              Daftar Peserta Kursus
            </router-link>
            <router-link
              to="/"
              class="inline-flex h-11 items-center justify-center gap-2 rounded-lg border border-white/15 bg-white/5 hover:bg-white/10 px-5 text-sm font-medium text-white transition-colors"
            >
              <ArrowLeft class="h-4 w-4" :stroke-width="1.5" />
              <span>Kembali ke Beranda</span>
            </router-link>
          </div>
        </section>
      </div>
    </div>
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAppStore } from '@/stores/app'
import { storeToRefs } from 'pinia'
import { ArrowLeft, Award, BookOpenText, Dumbbell, ShieldCheck } from 'lucide-vue-next'

const router = useRouter()
const store = useAppStore()
const { isAuthenticated } = storeToRefs(store)
const isMobileMenuOpen = ref(false)

const authNavLink = computed(() => (
  isAuthenticated.value
    ? { to: '/dashboard', label: 'Dashboard' }
    : { to: '/login', label: 'Login' }
))

const taruna2 = new URL('../../assets/anggota/taruna2.png', import.meta.url).href

const quickNavItems = [
  { id: 'leaders', label: 'Dewan Pimpinan' },
  { id: 'programs', label: 'Program Layanan' },
  { id: 'choices', label: 'Pilihan Kursus' },
  { id: 'comparison', label: 'Perbandingan Kelas' },
  { id: 'gallery', label: 'Galeri Kegiatan' },
  { id: 'selayang-pandang', label: 'Selayang Pandang' },
  { id: 'about-us', label: 'Tentang Kami' },
]

const pillars = [
  {
    icon: BookOpenText,
    title: 'Pembinaan Akademik',
    desc: 'Metode kursus terstruktur dengan bank soal prediktif dan evaluasi berkala sesuai standar seleksi.',
  },
  {
    icon: ShieldCheck,
    title: 'Mental dan Integritas',
    desc: 'Pendampingan intensif untuk membangun ketahanan mental, kedisiplinan, dan integritas diri.',
  },
  {
    icon: Dumbbell,
    title: 'Kesiapan Jasmani',
    desc: 'Program latihan fisik terukur untuk memenuhi target kebugaran di setiap tahapan tes.',
  },
  {
    icon: Award,
    title: 'Karakter Kepemimpinan',
    desc: 'Membentuk sikap tangguh, tanggung jawab, dan kesiapan menjadi calon pemimpin bangsa.',
  },
]

const goToHomeSection = (id) => {
  isMobileMenuOpen.value = false
  if (id === 'selayang-pandang') {
    router.push('/selayang-pandang')
    return
  }
  if (id === 'about-us') {
    router.push('/about-us')
    return
  }
  router.push({ path: '/', hash: `#${id}` })
}
</script>
