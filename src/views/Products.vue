<template>
  <main class="products-page">
    <!-- Page Hero -->
    <section class="page-hero">
      <div class="page-hero-overlay"></div>
      <div class="container page-hero-content">
        <span class="hero-badge"><Gift :size="14" /> Our Products</span>
        <h1 class="page-hero-title">Shop Our Collection</h1>
        <p class="page-hero-desc">Discover the perfect gift for every occasion, carefully curated for quality and elegance.</p>
        <div class="hero-breadcrumb">
          <router-link to="/">Home</router-link>
          <ChevronRight :size="14" />
          <span>Products</span>
        </div>
      </div>
    </section>

    <ProductsSection />

    <!-- CTA -->
    <section class="products-cta section-padding">
      <div class="container text-center">
        <Package :size="36" class="cta-float-icon" />
        <h2 class="cta-heading">Looking for Something Specific?</h2>
        <p class="cta-sub">We also take custom orders. Send us a message and we'll help you find it.</p>
        <div class="cta-buttons">
          <a href="https://wa.me/918511745115?text=Hi! I am looking for a specific gift." target="_blank" rel="noopener" class="btn btn-whatsapp"><MessageCircle :size="18" /> WhatsApp Us</a>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
import { Gift, ChevronRight, Package, MessageCircle } from 'lucide-vue-next'
import ProductsSection from '../components/ProductsSection.vue'
</script>

<style scoped>
/* Page Hero */
.page-hero {
  position: relative;
  padding: calc(var(--header-height) + var(--space-3xl)) 0 var(--space-3xl);
  background: var(--royal-green-dark);
  text-align: center;
  overflow: hidden;
}
.page-hero-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(10,31,21,0.95), rgba(26,71,49,0.85), rgba(10,31,21,0.92));
}
.page-hero-content { position: relative; z-index: 2; }
.hero-badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 0.4rem 1.1rem; font-size: 0.78rem; font-weight: 600;
  color: var(--royal-gold); background: rgba(212,168,67,0.1);
  border: 1px solid rgba(212,168,67,0.2); border-radius: var(--radius-full);
  text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: var(--space-lg);
}
.page-hero-title {
  font-family: var(--font-display); font-size: clamp(2.2rem,5vw,3.5rem);
  font-weight: 800; color: var(--royal-white); margin-bottom: var(--space-sm);
}
.page-hero-desc {
  font-size: 1.05rem; color: rgba(255,255,255,0.65); max-width: 560px; margin: 0 auto var(--space-lg); line-height: 1.7;
}
.hero-breadcrumb {
  display: flex; align-items: center; justify-content: center; gap: 6px;
  font-size: 0.85rem; color: rgba(255,255,255,0.4);
}
.hero-breadcrumb a { color: var(--royal-gold-light); transition: color var(--transition-fast); }
.hero-breadcrumb a:hover { color: var(--royal-gold); }

/* CTA */
.products-cta {
  background: linear-gradient(135deg, var(--royal-green-dark), var(--royal-green));
}
.cta-float-icon { color: var(--royal-gold); margin-bottom: var(--space-lg); animation: float 3s ease-in-out infinite; }
.cta-heading { font-family: var(--font-display); font-size: clamp(1.5rem,3vw,2.2rem); font-weight: 700; color: var(--royal-white); margin-bottom: var(--space-sm); }
.cta-sub { font-size: 1rem; color: rgba(255,255,255,0.6); margin-bottom: var(--space-xl); }
.cta-buttons { display: flex; justify-content: center; gap: var(--space-md); flex-wrap: wrap; }
</style>
