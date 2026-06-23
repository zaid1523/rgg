<template>
  <section id="products" class="products section-padding">
    <div class="container">
      <div class="section-header">
        <span class="section-subtitle">Our Collections</span>
        <h2 class="section-title">Gifts For Every Occasion</h2>
        <div class="section-divider">
          <div class="line"></div>
          <div class="diamond"></div>
          <div class="line"></div>
        </div>
        <p class="section-description">
          Browse our handpicked gift categories. From heartfelt birthday surprises to elegant corporate gifts — find the perfect present for everyone.
        </p>
      </div>

      <!-- Category Filter -->
      <div class="category-filter">
        <button
          v-for="cat in categories"
          :key="cat"
          class="filter-btn"
          :class="{ active: activeCategory === cat }"
          @click="activeCategory = cat"
        >
          {{ cat }}
        </button>
      </div>

      <!-- Products Grid -->
      <TransitionGroup name="product-grid" tag="div" class="products-grid">
        <div
          v-for="product in filteredProducts"
          :key="product.id"
          class="product-card"
        >
          <div class="product-image">
            <img :src="product.image" :alt="product.name" loading="lazy" />
            <div class="product-overlay">
              <a
                :href="`https://wa.me/918511745115?text=Hi! I'm interested in: ${product.name}`"
                target="_blank"
                rel="noopener"
                class="product-action"
              >
                <MessageCircle :size="18" />
                Enquire Now
              </a>
            </div>
            <span v-if="product.badge" class="product-badge" :class="product.badgeType">
              {{ product.badge }}
            </span>
          </div>
          <div class="product-info">
            <span class="product-category">{{ product.category }}</span>
            <h3 class="product-name">{{ product.name }}</h3>
            <p class="product-desc">{{ product.desc }}</p>
            <div class="product-footer">
              <div class="product-price" v-if="product.price">
                <span class="price-label">Starting from</span>
                <span class="price-value">₹{{ product.price }}</span>
              </div>
              <a
                :href="`https://wa.me/918511745115?text=Hi! I want to know about ${product.name}`"
                target="_blank"
                rel="noopener"
                class="product-enquire"
              >
                <ArrowRight :size="16" />
              </a>
            </div>
          </div>
        </div>
      </TransitionGroup>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { MessageCircle, ArrowRight } from 'lucide-vue-next'

const activeCategory = ref('All')
const categories = ['All', 'Birthday', 'Wedding', 'Corporate', 'Decorative', 'Hampers']
const basePath = import.meta.env.BASE_URL

const products = [
  {
    id: 1,
    name: 'Birthday Surprise Box',
    category: 'Birthday',
    desc: 'Colorful gift boxes with chocolates, balloons, and a personalized message card.',
    image: `${basePath}images/birthday-gifts.png`,
    price: '499',
    badge: 'Popular',
    badgeType: 'popular',
  },
  {
    id: 2,
    name: 'Wedding Elegance Set',
    category: 'Wedding',
    desc: 'Premium crystal vase, silver photo frame, and candle holder — a perfect wedding gift.',
    image: `${basePath}images/wedding-gifts.png`,
    price: '1,299',
    badge: 'Premium',
    badgeType: 'premium',
  },
  {
    id: 3,
    name: 'Corporate Executive Kit',
    category: 'Corporate',
    desc: 'Leather diary, executive pen set, and personalized mug in an elegant gift box.',
    image: `${basePath}images/corporate-gifts.png`,
    price: '899',
    badge: null,
    badgeType: '',
  },
  {
    id: 4,
    name: 'Home Decor Showcase',
    category: 'Decorative',
    desc: 'Ceramic vase, golden figurines, crystal showpiece, and vintage wall clock.',
    image: `${basePath}images/decorative-items.png`,
    price: '349',
    badge: 'New',
    badgeType: 'new',
  },
  {
    id: 5,
    name: 'Premium Gift Hamper',
    category: 'Hampers',
    desc: 'Luxury basket with gourmet chocolates, dry fruits, and fine delicacies.',
    image: `${basePath}images/gift-hamper.png`,
    price: '1,599',
    badge: 'Best Seller',
    badgeType: 'popular',
  },
  {
    id: 6,
    name: 'Royal Gift Packaging',
    category: 'Birthday',
    desc: 'Our premium green & gold gift wrapping service with custom ribbons and bows.',
    image: `${basePath}images/gift-packaging.png`,
    price: '199',
    badge: null,
    badgeType: '',
  },
]

const filteredProducts = computed(() => {
  if (activeCategory.value === 'All') return products
  return products.filter(p => p.category === activeCategory.value)
})
</script>

<style scoped>
.products {
  background: var(--royal-white);
}

/* Category Filter */
.category-filter {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: var(--space-sm);
  margin-bottom: var(--space-2xl);
}

.filter-btn {
  padding: 0.55rem 1.3rem;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--gray-500);
  background: var(--gray-50);
  border: 1px solid var(--gray-200);
  border-radius: var(--radius-full);
  transition: all var(--transition-fast);
}

.filter-btn:hover {
  color: var(--royal-green);
  border-color: var(--royal-green);
}

.filter-btn.active {
  background: var(--royal-green);
  color: var(--royal-white);
  border-color: var(--royal-green);
  box-shadow: var(--shadow-green);
}

/* Products Grid */
.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-xl);
}

.product-card {
  background: var(--royal-white);
  border-radius: var(--radius-lg);
  border: 1px solid var(--gray-100);
  overflow: hidden;
  transition: all var(--transition-base);
}

.product-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-xl);
  border-color: transparent;
}

/* Image */
.product-image {
  position: relative;
  aspect-ratio: 4/3;
  overflow: hidden;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition-slow);
}

.product-card:hover .product-image img {
  transform: scale(1.08);
}

.product-overlay {
  position: absolute;
  inset: 0;
  background: rgba(10, 31, 21, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity var(--transition-base);
}

.product-card:hover .product-overlay {
  opacity: 1;
}

.product-action {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  padding: 0.7rem 1.5rem;
  background: var(--royal-gold);
  color: var(--royal-green-dark);
  font-weight: 600;
  font-size: 0.9rem;
  border-radius: var(--radius-full);
  transform: translateY(10px);
  transition: all var(--transition-base);
}

.product-card:hover .product-action {
  transform: translateY(0);
}

.product-badge {
  position: absolute;
  top: var(--space-md);
  left: var(--space-md);
  padding: 0.3rem 0.9rem;
  font-size: 0.7rem;
  font-weight: 700;
  border-radius: var(--radius-full);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.product-badge.popular {
  background: var(--royal-gold);
  color: var(--royal-green-dark);
}

.product-badge.premium {
  background: linear-gradient(135deg, #8b5cf6, #6d28d9);
  color: white;
}

.product-badge.new {
  background: linear-gradient(135deg, #10b981, #059669);
  color: white;
}

/* Info */
.product-info {
  padding: var(--space-lg);
}

.product-category {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--royal-gold-dark);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.product-name {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--royal-green-dark);
  margin: var(--space-xs) 0 var(--space-sm);
}

.product-desc {
  font-size: 0.88rem;
  color: var(--gray-500);
  line-height: 1.6;
  margin-bottom: var(--space-md);
}

.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: var(--space-md);
  border-top: 1px solid var(--gray-100);
}

.price-label {
  display: block;
  font-size: 0.7rem;
  color: var(--gray-400);
}

.price-value {
  font-family: var(--font-display);
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--royal-green);
}

.product-enquire {
  width: 38px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(26, 71, 49, 0.06);
  color: var(--royal-green);
  transition: all var(--transition-fast);
}

.product-enquire:hover {
  background: var(--royal-green);
  color: white;
}

/* Transition */
.product-grid-enter-active {
  transition: all 0.4s ease;
}

.product-grid-leave-active {
  transition: all 0.3s ease;
  position: absolute;
}

.product-grid-enter-from {
  opacity: 0;
  transform: translateY(20px) scale(0.95);
}

.product-grid-leave-to {
  opacity: 0;
  transform: scale(0.9);
}

.product-grid-move {
  transition: transform 0.4s ease;
}

/* Responsive */
@media (max-width: 960px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: 1fr;
    max-width: 420px;
    margin: 0 auto;
  }
}
</style>
