<template>
  <section class="why-us section-padding">
    <div class="container">
      <div class="section-header">
        <span class="section-subtitle">Why Royal Gift Gallery</span>
        <h2 class="section-title">We Make Gifting Special</h2>
        <div class="section-divider">
          <div class="line"></div>
          <div class="diamond"></div>
          <div class="line"></div>
        </div>
      </div>

      <div class="reasons-grid">
        <div v-for="(reason, i) in reasons" :key="i" class="reason-card">
          <div class="reason-icon">
            <component :is="reason.icon" :size="26" />
          </div>
          <h3>{{ reason.title }}</h3>
          <p>{{ reason.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { markRaw } from 'vue'
import { Crown, Heart, Clock, Wallet, Award, HeadphonesIcon } from 'lucide-vue-next'

const reasons = [
  {
    title: 'Premium Quality',
    desc: 'Only the finest products and packaging materials for your special occasions.',
    icon: markRaw(Crown),
  },
  {
    title: 'Made with Love',
    desc: 'Every gift is personally curated and packed with care and attention to detail.',
    icon: markRaw(Heart),
  },
  {
    title: 'Quick Service',
    desc: 'Fast turnaround for gift packaging and quick delivery for online orders.',
    icon: markRaw(Clock),
  },
  {
    title: 'Affordable Prices',
    desc: 'Best value for money without compromising on quality or presentation.',
    icon: markRaw(Wallet),
  },
  {
    title: 'Trusted Brand',
    desc: '5000+ happy customers and 4.9★ rating speak for our commitment.',
    icon: markRaw(Award),
  },
  {
    title: 'Personal Support',
    desc: 'Dedicated WhatsApp support to help you choose the perfect gift.',
    icon: markRaw(HeadphonesIcon),
  },
]
</script>

<style scoped>
.why-us {
  background: linear-gradient(135deg, var(--royal-green-dark), var(--royal-green));
  position: relative;
  overflow: hidden;
}

.why-us::before {
  content: '';
  position: absolute;
  inset: 0;
  background: url("data:image/svg+xml,%3Csvg width='40' height='40' viewBox='0 0 40 40' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23d4a843' fill-opacity='0.03' fill-rule='evenodd'%3E%3Cpath d='M0 40L40 0H20L0 20M40 40V20L20 40'/%3E%3C/g%3E%3C/svg%3E");
}

.why-us .section-subtitle {
  color: var(--royal-gold-light);
}

.why-us .section-title {
  color: var(--royal-white);
}

.why-us .section-divider .line {
  background: linear-gradient(90deg, transparent, var(--royal-gold-light), transparent);
}

.why-us .section-divider .diamond {
  background: var(--royal-gold-light);
}

.reasons-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-xl);
  position: relative;
  z-index: 1;
}

.reason-card {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: var(--radius-lg);
  padding: var(--space-2xl);
  text-align: center;
  transition: all var(--transition-base);
  backdrop-filter: blur(4px);
}

.reason-card:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(212, 168, 67, 0.3);
  transform: translateY(-6px);
}

.reason-icon {
  width: 60px;
  height: 60px;
  margin: 0 auto var(--space-lg);
  border-radius: 50%;
  background: rgba(212, 168, 67, 0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--royal-gold);
  transition: all var(--transition-spring);
}

.reason-card:hover .reason-icon {
  background: var(--royal-gold);
  color: var(--royal-green-dark);
  transform: scale(1.1);
}

.reason-card h3 {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--royal-white);
  margin-bottom: var(--space-sm);
}

.reason-card p {
  font-size: 0.88rem;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.6;
}

@media (max-width: 960px) {
  .reasons-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .reasons-grid {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin: 0 auto;
  }
}
</style>
