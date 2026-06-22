<template>
  <section id="trending" class="trending section-padding">
    <div class="container">
      <div class="trending-layout">
        <!-- Left: Image -->
        <div class="trending-visual">
          <div class="trending-image-wrap">
            <img src="/images/trending-products.png" alt="Online Trending Products at Royal Gift Gallery" />
            <div class="trending-badge-float">
              <Zap :size="18" />
              <span>Hot & Trending</span>
            </div>
          </div>
        </div>

        <!-- Right: Content -->
        <div class="trending-content">
          <span class="section-subtitle" style="text-align: left;">Online Store</span>
          <h2 class="section-title" style="text-align: left;">Online Trending Products</h2>
          <div class="section-divider" style="justify-content: flex-start;">
            <div class="line"></div>
            <div class="diamond"></div>
            <div class="line"></div>
          </div>

          <p class="trending-desc">
            Discover the latest viral products and tech gadgets that everyone is talking about. We bring trending online items directly to you — from smart accessories to innovative home gadgets.
          </p>

          <div class="trending-features">
            <div v-for="(feature, i) in features" :key="i" class="feature-item">
              <div class="feature-icon">
                <component :is="feature.icon" :size="20" />
              </div>
              <div>
                <h4 class="feature-title">{{ feature.title }}</h4>
                <p class="feature-desc">{{ feature.desc }}</p>
              </div>
            </div>
          </div>

          <div class="trending-actions">
            <a
              href="https://wa.me/918511745115?text=Hi! I want to see trending products."
              target="_blank"
              rel="noopener"
              class="btn btn-primary"
            >
              <ShoppingCart :size="18" />
              Shop Trending
            </a>
            <a
              href="https://www.instagram.com/royal_gift_gallery_2026"
              target="_blank"
              rel="noopener"
              class="btn btn-outline"
            >
              <Instagram :size="18" />
              Follow for Updates
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { markRaw } from 'vue'
import { Zap, ShoppingCart, Instagram, Truck, Shield, Sparkles, IndianRupee } from 'lucide-vue-next'

const features = [
  {
    title: 'Fast Delivery',
    desc: 'Quick delivery across Chhapi & nearby areas.',
    icon: markRaw(Truck),
  },
  {
    title: 'Best Prices',
    desc: 'Competitive prices on all trending products.',
    icon: markRaw(IndianRupee),
  },
  {
    title: 'Quality Assured',
    desc: 'Every product quality-checked before delivery.',
    icon: markRaw(Shield),
  },
  {
    title: 'Latest Trends',
    desc: 'Updated catalog with newest viral items weekly.',
    icon: markRaw(Sparkles),
  },
]
</script>

<style scoped>
.trending {
  background: var(--gray-50);
}

.trending-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4xl);
  align-items: center;
}

/* Visual */
.trending-image-wrap {
  position: relative;
  border-radius: var(--radius-xl);
  overflow: hidden;
  box-shadow: var(--shadow-xl);
}

.trending-image-wrap img {
  width: 100%;
  display: block;
  transition: transform var(--transition-slow);
}

.trending-image-wrap:hover img {
  transform: scale(1.05);
}

.trending-badge-float {
  position: absolute;
  top: var(--space-lg);
  left: var(--space-lg);
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.6rem 1.2rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-full);
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--accent-purple);
  box-shadow: var(--shadow-md);
  animation: float 3s ease-in-out infinite;
}

/* Content */
.trending-desc {
  font-size: 1.05rem;
  color: var(--gray-500);
  line-height: 1.7;
  margin: var(--space-lg) 0 var(--space-2xl);
}

.trending-features {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-lg);
  margin-bottom: var(--space-2xl);
}

.feature-item {
  display: flex;
  gap: var(--space-sm);
}

.feature-icon {
  width: 44px;
  height: 44px;
  border-radius: var(--radius-md);
  background: rgba(26, 71, 49, 0.06);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--royal-green);
  flex-shrink: 0;
}

.feature-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--royal-green-dark);
  margin-bottom: 2px;
}

.feature-desc {
  font-size: 0.82rem;
  color: var(--gray-400);
  line-height: 1.5;
}

.trending-actions {
  display: flex;
  gap: var(--space-md);
  flex-wrap: wrap;
}

/* Responsive */
@media (max-width: 960px) {
  .trending-layout {
    grid-template-columns: 1fr;
    gap: var(--space-2xl);
  }

  .trending-content .section-subtitle,
  .trending-content .section-title {
    text-align: center !important;
  }

  .trending-content .section-divider {
    justify-content: center !important;
  }

  .trending-desc {
    text-align: center;
  }

  .trending-actions {
    justify-content: center;
  }
}

@media (max-width: 640px) {
  .trending-features {
    grid-template-columns: 1fr;
  }

  .trending-actions {
    flex-direction: column;
    align-items: center;
  }
}
</style>
