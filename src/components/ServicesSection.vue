<template>
  <section id="services" class="services section-padding">
    <div class="container">
      <div class="section-header">
        <span class="section-subtitle">What We Offer</span>
        <h2 class="section-title">Our Premium Services</h2>
        <div class="section-divider">
          <div class="line"></div>
          <div class="diamond"></div>
          <div class="line"></div>
        </div>
        <p class="section-description">
          From stunning gift packaging to curated gift collections and the hottest trending products — we make every gifting experience extraordinary.
        </p>
      </div>

      <div class="services-grid">
        <div
          v-for="(service, i) in services"
          :key="i"
          class="service-card"
          :style="{ '--delay': `${i * 0.15}s` }"
        >
          <div class="service-icon-wrap" :style="{ background: service.gradient }">
            <component :is="service.icon" :size="28" />
          </div>
          <h3 class="service-title">{{ service.title }}</h3>
          <p class="service-desc">{{ service.desc }}</p>
          <div class="service-features">
            <span v-for="(feat, j) in service.features" :key="j" class="feature-tag">
              {{ feat }}
            </span>
          </div>
          <div class="service-number">0{{ i + 1 }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { markRaw } from 'vue'
import { Package, Gift, TrendingUp } from 'lucide-vue-next'

const services = [
  {
    title: 'Gift Packaging',
    desc: 'Transform any gift into a showstopper with our premium wrapping, ribbons, and custom packaging solutions.',
    icon: markRaw(Package),
    gradient: 'linear-gradient(135deg, #1a4731, #2d6b4a)',
    features: ['Custom Wrapping', 'Gift Boxes', 'Ribbons & Bows', 'Premium Paper'],
  },
  {
    title: 'Gift Items',
    desc: 'Explore our curated collection of gifts for every occasion — birthdays, weddings, anniversaries, and more.',
    icon: markRaw(Gift),
    gradient: 'linear-gradient(135deg, #b08a2e, #d4a843)',
    features: ['Birthday Gifts', 'Wedding Gifts', 'Decorative Items', 'Hampers'],
  },
  {
    title: 'Online Trending',
    desc: 'Stay ahead with the latest trending products — gadgets, accessories, and viral items shipped to your doorstep.',
    icon: markRaw(TrendingUp),
    gradient: 'linear-gradient(135deg, #8b5cf6, #6d28d9)',
    features: ['Tech Gadgets', 'Accessories', 'LED Lights', 'Smart Devices'],
  },
]
</script>

<style scoped>
.services {
  background: var(--gray-50);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-xl);
}

.service-card {
  position: relative;
  background: var(--royal-white);
  padding: var(--space-2xl);
  border-radius: var(--radius-lg);
  border: 1px solid var(--gray-100);
  transition: all var(--transition-base);
  overflow: hidden;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: var(--royal-gold);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform var(--transition-slow);
}

.service-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
  border-color: transparent;
}

.service-card:hover::before {
  transform: scaleX(1);
}

.service-icon-wrap {
  width: 64px;
  height: 64px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  margin-bottom: var(--space-lg);
  transition: transform var(--transition-spring);
}

.service-card:hover .service-icon-wrap {
  transform: scale(1.1) rotate(-5deg);
}

.service-title {
  font-family: var(--font-display);
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--royal-green-dark);
  margin-bottom: var(--space-sm);
}

.service-desc {
  font-size: 0.95rem;
  color: var(--gray-500);
  line-height: 1.7;
  margin-bottom: var(--space-lg);
}

.service-features {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
}

.feature-tag {
  display: inline-flex;
  padding: 0.3rem 0.75rem;
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--royal-green);
  background: rgba(26, 71, 49, 0.06);
  border-radius: var(--radius-full);
  border: 1px solid rgba(26, 71, 49, 0.1);
}

.service-number {
  position: absolute;
  top: var(--space-lg);
  right: var(--space-lg);
  font-family: var(--font-display);
  font-size: 3rem;
  font-weight: 800;
  color: rgba(0, 0, 0, 0.03);
  line-height: 1;
}

@media (max-width: 960px) {
  .services-grid {
    grid-template-columns: 1fr;
    max-width: 500px;
    margin: 0 auto;
  }
}
</style>
