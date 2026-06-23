<template>
  <section id="home" class="hero">
    <!-- Animated background particles -->
    <div class="hero-particles">
      <div v-for="n in 20" :key="n" class="particle" :style="particleStyle(n)"></div>
    </div>

    <div class="hero-overlay"></div>
    <div class="hero-image-bg" :style="{ backgroundImage: `url('${basePath}images/gift-hamper.png')` }"></div>

    <div class="container hero-content">
      <div class="hero-text" ref="heroText">
        <span class="hero-badge animate-fade-down" style="animation-delay: 0.2s">
          <Sparkles :size="14" />
          Gift For Every Occasion
        </span>

        <h1 class="hero-title animate-fade-up" style="animation-delay: 0.4s">
          <span class="hero-title-main">Royal</span>
          <span class="hero-title-accent">Gift Gallery</span>
        </h1>

        <p class="hero-tagline animate-fade-up" style="animation-delay: 0.6s">
          "Aapke Apno ke liye Khass Tohfa"
        </p>

        <p class="hero-desc animate-fade-up" style="animation-delay: 0.8s">
          Discover premium gift collections, beautiful packaging, and the latest trending products — all under one roof. Make every moment unforgettable.
        </p>

        <div class="hero-actions animate-fade-up" style="animation-delay: 1s">
          <a href="#products" class="btn btn-primary" @click.prevent="scrollTo('#products')">
            <Gift :size="18" />
            Explore Gifts
          </a>
          <a
            href="https://wa.me/918511745115?text=Hi%20Royal%20Gift%20Gallery!"
            target="_blank"
            rel="noopener"
            class="btn btn-whatsapp"
          >
            <MessageCircle :size="18" />
            WhatsApp Us
          </a>
        </div>

        <div class="hero-trust animate-fade-up" style="animation-delay: 1.2s">
          <div class="trust-item">
            <MapPin :size="14" />
            <span>Orchid Complex, Chhapi Highway</span>
          </div>
          <div class="trust-divider"></div>
          <div class="trust-item">
            <Phone :size="14" />
            <span>85117 45115</span>
          </div>
        </div>
      </div>

      <!-- Hero Visual -->
      <div class="hero-visual animate-scale-in" style="animation-delay: 0.8s">
        <div class="hero-image-wrapper">
          <img src="/images/gift-packaging.png" alt="Premium Gift Packaging by Royal Gift Gallery" class="hero-img" />
          <div class="hero-float-badge top">
            <Crown :size="16" />
            <span>Premium Quality</span>
          </div>
          <div class="hero-float-badge bottom">
            <Heart :size="16" />
            <span>Made with Love</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="scroll-indicator">
      <div class="scroll-mouse">
        <div class="scroll-wheel"></div>
      </div>
      <span>Scroll to explore</span>
    </div>
  </section>
</template>

<script setup>
import { Sparkles, Gift, MessageCircle, MapPin, Phone, Crown, Heart } from 'lucide-vue-next'

const basePath = import.meta.env.BASE_URL

function particleStyle(n) {
  const size = Math.random() * 4 + 2
  const left = Math.random() * 100
  const delay = Math.random() * 5
  const duration = Math.random() * 10 + 10
  return {
    width: `${size}px`,
    height: `${size}px`,
    left: `${left}%`,
    animationDelay: `${delay}s`,
    animationDuration: `${duration}s`,
  }
}

function scrollTo(href) {
  const id = href.replace('#', '')
  const el = document.getElementById(id)
  if (el) {
    const top = el.getBoundingClientRect().top + window.scrollY - 80
    window.scrollTo({ top, behavior: 'smooth' })
  }
}
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  background: var(--royal-green-dark);
}

.hero-image-bg {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  opacity: 0.15;
  filter: blur(2px);
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(10, 31, 21, 0.95) 0%,
    rgba(26, 71, 49, 0.85) 50%,
    rgba(10, 31, 21, 0.92) 100%
  );
  z-index: 1;
}

/* Particles */
.hero-particles {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
}

.particle {
  position: absolute;
  bottom: -10px;
  background: var(--royal-gold);
  border-radius: 50%;
  opacity: 0;
  animation: particleRise linear infinite;
}

@keyframes particleRise {
  0% {
    opacity: 0;
    transform: translateY(0) scale(0);
  }
  10% {
    opacity: 0.6;
    transform: scale(1);
  }
  90% {
    opacity: 0.3;
  }
  100% {
    opacity: 0;
    transform: translateY(-100vh) scale(0.5);
  }
}

/* Content */
.hero-content {
  position: relative;
  z-index: 3;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-3xl);
  align-items: center;
  padding-top: calc(var(--header-height) + var(--space-2xl));
  padding-bottom: var(--space-3xl);
}

/* Text */
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 0.45rem 1.2rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--royal-gold);
  background: rgba(212, 168, 67, 0.1);
  border: 1px solid rgba(212, 168, 67, 0.2);
  border-radius: var(--radius-full);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.hero-title {
  margin: var(--space-lg) 0;
  line-height: 1;
}

.hero-title-main {
  display: block;
  font-family: var(--font-display);
  font-size: clamp(3rem, 7vw, 5.5rem);
  font-weight: 800;
  color: var(--royal-white);
  letter-spacing: -0.02em;
}

.hero-title-accent {
  display: block;
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 4vw, 3.2rem);
  font-weight: 600;
  color: transparent;
  background: linear-gradient(135deg, var(--royal-gold), var(--royal-gold-light), var(--royal-gold));
  background-size: 200% auto;
  -webkit-background-clip: text;
  background-clip: text;
  animation: shimmer 3s linear infinite;
  margin-top: var(--space-xs);
}

.hero-tagline {
  font-family: var(--font-script);
  font-size: clamp(1.4rem, 3vw, 2rem);
  color: var(--royal-gold-light);
  margin-bottom: var(--space-md);
}

.hero-desc {
  font-size: 1.05rem;
  color: rgba(255, 255, 255, 0.7);
  line-height: 1.7;
  max-width: 520px;
  margin-bottom: var(--space-xl);
}

.hero-actions {
  display: flex;
  gap: var(--space-md);
  flex-wrap: wrap;
}

/* Trust bar */
.hero-trust {
  display: flex;
  align-items: center;
  gap: var(--space-md);
  margin-top: var(--space-2xl);
  padding-top: var(--space-lg);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.trust-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.5);
}

.trust-item svg {
  color: var(--royal-gold);
}

.trust-divider {
  width: 1px;
  height: 20px;
  background: rgba(255, 255, 255, 0.15);
}

/* Hero Visual */
.hero-visual {
  display: flex;
  justify-content: center;
  align-items: center;
}

.hero-image-wrapper {
  position: relative;
  width: 100%;
  max-width: 460px;
}

.hero-img {
  width: 100%;
  border-radius: var(--radius-xl);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
  border: 2px solid rgba(212, 168, 67, 0.2);
}

.hero-float-badge {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.6rem 1rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--royal-green-dark);
  animation: float 3s ease-in-out infinite;
}

.hero-float-badge.top {
  top: -10px;
  right: -20px;
}

.hero-float-badge.bottom {
  bottom: 30px;
  left: -20px;
  animation-delay: 1.5s;
}

.hero-float-badge svg {
  color: var(--royal-gold);
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  z-index: 3;
  animation: fadeInUp 1s ease 2s forwards;
  opacity: 0;
}

.scroll-mouse {
  width: 24px;
  height: 38px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
  display: flex;
  justify-content: center;
  padding-top: 6px;
}

.scroll-wheel {
  width: 3px;
  height: 8px;
  background: var(--royal-gold);
  border-radius: 2px;
  animation: scrollBounce 2s ease-in-out infinite;
}

@keyframes scrollBounce {
  0%, 100% { opacity: 1; transform: translateY(0); }
  50% { opacity: 0.3; transform: translateY(10px); }
}

.scroll-indicator span {
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.3);
  text-transform: uppercase;
  letter-spacing: 0.15em;
}

/* Responsive */
@media (max-width: 960px) {
  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .hero-desc {
    margin-left: auto;
    margin-right: auto;
  }

  .hero-actions {
    justify-content: center;
  }

  .hero-trust {
    justify-content: center;
  }

  .hero-visual {
    display: none;
  }
}

@media (max-width: 640px) {
  .hero {
    min-height: auto;
    padding: calc(var(--header-height) + var(--space-2xl)) 0 var(--space-4xl);
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
  }

  .hero-trust {
    flex-direction: column;
    gap: var(--space-sm);
  }

  .trust-divider {
    display: none;
  }

  .scroll-indicator {
    display: none;
  }
}
</style>
