<template>
  <section id="reviews" class="reviews section-padding">
    <div class="container">
      <div class="section-header">
        <span class="section-subtitle">Customer Love</span>
        <h2 class="section-title">What Our Customers Say</h2>
        <div class="section-divider">
          <div class="line"></div>
          <div class="diamond"></div>
          <div class="line"></div>
        </div>
        <p class="section-description">
          Real stories from our happy customers. We pride ourselves on creating memorable gifting experiences.
        </p>
      </div>

      <div class="reviews-grid">
        <div v-for="(review, i) in reviews" :key="i" class="review-card">
          <div class="review-stars">
            <Star v-for="s in 5" :key="s" :size="16" class="star-icon" :class="{ filled: s <= review.rating }" />
          </div>
          <p class="review-text">"{{ review.text }}"</p>
          <div class="review-author">
            <div class="author-avatar" :style="{ background: review.color }">
              {{ review.name.charAt(0) }}
            </div>
            <div>
              <div class="author-name">{{ review.name }}</div>
              <div class="author-occasion">{{ review.occasion }}</div>
            </div>
          </div>
          <Quote :size="36" class="review-quote-icon" />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Star, Quote } from 'lucide-vue-next'

const reviews = [
  {
    name: 'Priya Patel',
    text: 'Amazing gift packaging! My friend loved the presentation even before opening the gift. Will definitely come back for all occasions.',
    rating: 5,
    occasion: 'Birthday Gift',
    color: 'linear-gradient(135deg, #e74c6f, #c2185b)',
  },
  {
    name: 'Rajesh Shah',
    text: 'Ordered corporate gifts for 50 employees. Excellent quality, great prices, and they delivered everything on time. Highly recommended!',
    rating: 5,
    occasion: 'Corporate Gifting',
    color: 'linear-gradient(135deg, #3b82f6, #1d4ed8)',
  },
  {
    name: 'Meena Joshi',
    text: 'The wedding gift hamper was absolutely gorgeous. Premium quality items with beautiful packaging. Everyone at the wedding was impressed!',
    rating: 5,
    occasion: 'Wedding Gift',
    color: 'linear-gradient(135deg, #8b5cf6, #6d28d9)',
  },
  {
    name: 'Amit Kumar',
    text: 'Great collection of trending products. Got wireless earbuds and LED strip lights at unbeatable prices. Fast delivery too!',
    rating: 4,
    occasion: 'Online Shopping',
    color: 'linear-gradient(135deg, #10b981, #059669)',
  },
  {
    name: 'Sunita Devi',
    text: 'Beautiful decorative items for my new home. The crystal showpiece and wall clock are stunning. Great customer service on WhatsApp!',
    rating: 5,
    occasion: 'Home Decor',
    color: 'linear-gradient(135deg, #f59e0b, #d97706)',
  },
  {
    name: 'Karan Mehta',
    text: 'Last-minute anniversary gift needed — they prepared a beautiful hamper within 2 hours! Lifesavers. Thank you Royal Gift Gallery!',
    rating: 5,
    occasion: 'Anniversary Gift',
    color: 'linear-gradient(135deg, #ec4899, #db2777)',
  },
]
</script>

<style scoped>
.reviews {
  background: var(--royal-cream);
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-xl);
}

.review-card {
  position: relative;
  background: var(--royal-white);
  padding: var(--space-2xl);
  border-radius: var(--radius-lg);
  border: 1px solid var(--gray-100);
  transition: all var(--transition-base);
  overflow: hidden;
}

.review-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.review-stars {
  display: flex;
  gap: 2px;
  margin-bottom: var(--space-md);
}

.star-icon {
  color: var(--gray-200);
}

.star-icon.filled {
  color: #f59e0b;
  fill: #f59e0b;
}

.review-text {
  font-size: 0.95rem;
  color: var(--gray-600);
  line-height: 1.7;
  margin-bottom: var(--space-lg);
  font-style: italic;
}

.review-author {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
}

.author-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1rem;
  font-weight: 700;
  flex-shrink: 0;
}

.author-name {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--gray-800);
}

.author-occasion {
  font-size: 0.78rem;
  color: var(--gray-400);
}

.review-quote-icon {
  position: absolute;
  top: var(--space-lg);
  right: var(--space-lg);
  color: rgba(0, 0, 0, 0.03);
}

@media (max-width: 960px) {
  .reviews-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .reviews-grid {
    grid-template-columns: 1fr;
    max-width: 450px;
    margin: 0 auto;
  }
}
</style>
