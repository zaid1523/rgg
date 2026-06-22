<template>
  <header class="app-header" :class="{ scrolled: isScrolled, hidden: isHidden }">
    <div class="container header-inner">
      <!-- Logo -->
      <router-link to="/" class="logo" aria-label="Royal Gift Gallery Home">
        <div class="logo-crest">
          <span class="logo-initials">RG</span>
        </div>
        <div class="logo-text">
          <span class="logo-name">Royal</span>
          <span class="logo-tagline">Gift Gallery</span>
        </div>
      </router-link>

      <!-- Desktop Nav -->
      <nav class="desktop-nav" aria-label="Main navigation">
        <template v-for="link in navLinks" :key="link.href">
          <router-link
            v-if="link.route"
            :to="link.route"
            class="nav-link"
            :class="{ active: $route.path === link.route }"
          >
            <component :is="link.icon" :size="16" />
            {{ link.label }}
          </router-link>
          <a
            v-else
            :href="link.href"
            class="nav-link"
            :class="{ active: activeSection === link.section && $route.path === '/' }"
            @click.prevent="scrollToSection(link.href)"
          >
            <component :is="link.icon" :size="16" />
            {{ link.label }}
          </a>
        </template>
      </nav>

      <!-- CTA & Mobile Toggle -->
      <div class="header-actions">
        <a href="tel:+918511745115" class="phone-link">
          <Phone :size="16" />
          <span>85117 45115</span>
        </a>
        <button class="mobile-toggle" @click="mobileOpen = !mobileOpen" :aria-expanded="mobileOpen" aria-label="Toggle menu">
          <span class="toggle-bar" :class="{ open: mobileOpen }"></span>
        </button>
      </div>
    </div>

    <!-- Mobile Nav -->
    <Transition name="slide-down">
      <nav v-if="mobileOpen" class="mobile-nav" aria-label="Mobile navigation">
        <template v-for="link in navLinks" :key="link.href">
          <router-link
            v-if="link.route"
            :to="link.route"
            class="mobile-link"
            @click="mobileOpen = false"
          >
            <component :is="link.icon" :size="18" />
            {{ link.label }}
          </router-link>
          <a
            v-else
            :href="link.href"
            class="mobile-link"
            @click.prevent="scrollToSection(link.href); mobileOpen = false"
          >
            <component :is="link.icon" :size="18" />
            {{ link.label }}
          </a>
        </template>
        <a href="tel:+918511745115" class="mobile-link phone-mobile">
          <Phone :size="18" />
          Call: 85117 45115
        </a>
      </nav>
    </Transition>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted, markRaw } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { Home, Gift, Package, TrendingUp, Star, MapPin, Phone } from 'lucide-vue-next'

const route = useRoute()
const router = useRouter()

const isScrolled = ref(false)
const isHidden = ref(false)
const mobileOpen = ref(false)
const activeSection = ref('home')
let lastScrollY = 0

const navLinks = [
  { label: 'Home', href: '#home', section: 'home', icon: markRaw(Home) },
  { label: 'Services', route: '/services', icon: markRaw(Package) },
  { label: 'Products', route: '/products', icon: markRaw(Gift) },
  { label: 'Trending', href: '#trending', section: 'trending', icon: markRaw(TrendingUp) },
  { label: 'Reviews', href: '#reviews', section: 'reviews', icon: markRaw(Star) },
  { label: 'Contact', href: '#contact', section: 'contact', icon: markRaw(MapPin) },
]

function handleScroll() {
  const y = window.scrollY
  isScrolled.value = y > 50
  isHidden.value = y > 300 && y > lastScrollY
  lastScrollY = y

  // Active section detection
  const sections = navLinks.map(l => l.section)
  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i])
    if (el && el.getBoundingClientRect().top <= 120) {
      activeSection.value = sections[i]
      break
    }
  }
}

function scrollToSection(href) {
  const id = href.replace('#', '')
  if (route.path !== '/') {
    router.push('/' + href)
    return
  }
  const el = document.getElementById(id)
  if (el) {
    const top = el.getBoundingClientRect().top + window.scrollY - 80
    window.scrollTo({ top, behavior: 'smooth' })
  }
}

onMounted(() => window.addEventListener('scroll', handleScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.app-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  height: var(--header-height);
  display: flex;
  flex-direction: column;
  transition: all var(--transition-base);
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(2px);
}

.app-header.scrolled {
  background: rgba(10, 31, 21, 0.95);
  backdrop-filter: blur(20px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.3);
}

.app-header.hidden {
  transform: translateY(-100%);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: var(--header-height);
}

/* Logo */
.logo {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  text-decoration: none;
}

.logo-crest {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--royal-gold), var(--royal-gold-dark));
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 10px rgba(212, 168, 67, 0.3);
  position: relative;
}

.logo-crest::before {
  content: '';
  position: absolute;
  inset: -2px;
  border-radius: 50%;
  border: 2px solid var(--royal-gold-light);
  opacity: 0.5;
}

.logo-initials {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 800;
  color: var(--royal-green-dark);
  letter-spacing: -0.02em;
}

.logo-text {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
}

.logo-name {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--royal-gold);
}

.logo-tagline {
  font-size: 0.65rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.7);
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

/* Desktop Nav */
.desktop-nav {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.5rem 0.9rem;
  font-size: 0.85rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.75);
  border-radius: var(--radius-full);
  transition: all var(--transition-fast);
  white-space: nowrap;
}

.nav-link:hover {
  color: var(--royal-gold-light);
  background: rgba(212, 168, 67, 0.08);
}

.nav-link.active {
  color: var(--royal-gold);
  background: rgba(212, 168, 67, 0.12);
}

/* Header Actions */
.header-actions {
  display: flex;
  align-items: center;
  gap: var(--space-md);
}

.phone-link {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.5rem 1.2rem;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--royal-green-dark);
  background: linear-gradient(135deg, var(--royal-gold), var(--royal-gold-dark));
  border-radius: var(--radius-full);
  transition: all var(--transition-fast);
  box-shadow: var(--shadow-gold);
}

.phone-link:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(212, 168, 67, 0.4);
}

/* Mobile Toggle */
.mobile-toggle {
  display: none;
  width: 36px;
  height: 36px;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-sm);
}

.toggle-bar,
.toggle-bar::before,
.toggle-bar::after {
  display: block;
  width: 22px;
  height: 2px;
  background: var(--royal-gold);
  border-radius: 2px;
  transition: all var(--transition-fast);
  position: relative;
}

.toggle-bar::before,
.toggle-bar::after {
  content: '';
  position: absolute;
  left: 0;
}

.toggle-bar::before { top: -7px; }
.toggle-bar::after { top: 7px; }

.toggle-bar.open {
  background: transparent;
}

.toggle-bar.open::before {
  transform: rotate(45deg);
  top: 0;
}

.toggle-bar.open::after {
  transform: rotate(-45deg);
  top: 0;
}

/* Mobile Nav */
.mobile-nav {
  background: rgba(10, 31, 21, 0.98);
  backdrop-filter: blur(20px);
  padding: var(--space-lg);
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
  border-top: 1px solid rgba(212, 168, 67, 0.15);
}

.mobile-link {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  padding: 0.85rem var(--space-md);
  font-size: 0.95rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.8);
  border-radius: var(--radius-md);
  transition: all var(--transition-fast);
}

.mobile-link:hover {
  background: rgba(212, 168, 67, 0.1);
  color: var(--royal-gold);
}

.phone-mobile {
  margin-top: var(--space-sm);
  background: rgba(212, 168, 67, 0.1);
  color: var(--royal-gold);
}

/* Transitions */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
}

.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Responsive */
@media (max-width: 960px) {
  .desktop-nav {
    display: none;
  }

  .phone-link span {
    display: none;
  }

  .mobile-toggle {
    display: flex;
  }
}

@media (max-width: 480px) {
  .phone-link {
    padding: 0.45rem 0.7rem;
  }
}
</style>
