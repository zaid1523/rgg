<template>
  <main class="services-page">
    <!-- Page Hero -->
    <section class="page-hero">
      <div class="page-hero-overlay"></div>
      <div class="container page-hero-content">
        <span class="hero-badge"><Sparkles :size="14" /> Our Services</span>
        <h1 class="page-hero-title">What We Offer</h1>
        <p class="page-hero-desc">Premium gift packaging, curated gift collections, and the hottest online trending products — all under one roof.</p>
        <div class="hero-breadcrumb">
          <router-link to="/">Home</router-link>
          <ChevronRight :size="14" />
          <span>Services</span>
        </div>
      </div>
    </section>

    <!-- Service 1: Gift Packaging -->
    <section class="service-detail section-padding">
      <div class="container service-layout">
        <div class="service-image">
          <img src="/images/custom-packaging.png" alt="Premium Gift Packaging Service" loading="lazy" />
          <div class="image-float-tag"><Package :size="16" /> Our Specialty</div>
        </div>
        <div class="service-info">
          <span class="service-label">Service 01</span>
          <h2>Gift Packaging</h2>
          <p class="service-lead">Transform any gift into a showstopper with our professional wrapping and custom packaging solutions.</p>
          <div class="feature-list">
            <div class="feature-row" v-for="f in packagingFeatures" :key="f.title">
              <div class="feature-icon-sm"><component :is="f.icon" :size="18" /></div>
              <div><strong>{{ f.title }}</strong><span>{{ f.desc }}</span></div>
            </div>
          </div>
          <div class="service-price-row">
            <div class="price-tag"><span class="price-from">Starting from</span><span class="price-val">₹199</span></div>
            <a href="https://wa.me/918511745115?text=Hi! I need gift packaging service." target="_blank" rel="noopener" class="btn btn-primary"><MessageCircle :size="16" /> Get Quote</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Service 2: Gift Items -->
    <section class="service-detail section-padding alt-bg">
      <div class="container service-layout reverse">
        <div class="service-image">
          <img src="/images/gift-collection.png" alt="Curated Gift Collections" loading="lazy" />
          <div class="image-float-tag right"><Gift :size="16" /> 200+ Items</div>
        </div>
        <div class="service-info">
          <span class="service-label">Service 02</span>
          <h2>Gift Items & Collections</h2>
          <p class="service-lead">Explore our handpicked gift collections for every occasion — birthdays, weddings, anniversaries, housewarming, and more.</p>
          <div class="occasion-tags">
            <span v-for="tag in occasions" :key="tag" class="occ-tag">{{ tag }}</span>
          </div>
          <div class="feature-list">
            <div class="feature-row" v-for="f in giftFeatures" :key="f.title">
              <div class="feature-icon-sm"><component :is="f.icon" :size="18" /></div>
              <div><strong>{{ f.title }}</strong><span>{{ f.desc }}</span></div>
            </div>
          </div>
          <div class="service-price-row">
            <div class="price-tag"><span class="price-from">Starting from</span><span class="price-val">₹349</span></div>
            <a href="https://wa.me/918511745115?text=Hi! I want to browse gift items." target="_blank" rel="noopener" class="btn btn-primary"><MessageCircle :size="16" /> Browse Gifts</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Service 3: Online Trending -->
    <section class="service-detail section-padding">
      <div class="container service-layout">
        <div class="service-image">
          <img src="/images/trending-gadgets.png" alt="Online Trending Products" loading="lazy" />
          <div class="image-float-tag"><Zap :size="16" /> Hot Items</div>
        </div>
        <div class="service-info">
          <span class="service-label">Service 03</span>
          <h2>Online Trending Products</h2>
          <p class="service-lead">Stay ahead with the latest viral products — tech gadgets, smart accessories, LED lights, and innovative items delivered to your doorstep.</p>
          <div class="feature-list">
            <div class="feature-row" v-for="f in trendingFeatures" :key="f.title">
              <div class="feature-icon-sm"><component :is="f.icon" :size="18" /></div>
              <div><strong>{{ f.title }}</strong><span>{{ f.desc }}</span></div>
            </div>
          </div>
          <div class="service-price-row">
            <div class="price-tag"><span class="price-from">Starting from</span><span class="price-val">₹149</span></div>
            <a href="https://wa.me/918511745115?text=Hi! Show me trending products." target="_blank" rel="noopener" class="btn btn-primary"><MessageCircle :size="16" /> Shop Now</a>
          </div>
        </div>
      </div>
    </section>

    <!-- How It Works -->
    <section class="how-it-works section-padding alt-bg">
      <div class="container">
        <div class="section-header">
          <span class="section-subtitle">Simple Process</span>
          <h2 class="section-title">How It Works</h2>
          <div class="section-divider"><div class="line"></div><div class="diamond"></div><div class="line"></div></div>
        </div>
        <div class="steps-grid">
          <div v-for="(step, i) in steps" :key="i" class="step-card">
            <div class="step-num">{{ i + 1 }}</div>
            <component :is="step.icon" :size="28" class="step-icon" />
            <h3>{{ step.title }}</h3>
            <p>{{ step.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="services-cta section-padding">
      <div class="container text-center">
        <Gift :size="36" class="cta-float-icon" />
        <h2 class="cta-heading">Need a Custom Gift Solution?</h2>
        <p class="cta-sub">Tell us your occasion and budget — we'll curate the perfect gift for you.</p>
        <div class="cta-buttons">
          <a href="https://wa.me/918511745115?text=Hi! I need help choosing a gift." target="_blank" rel="noopener" class="btn btn-whatsapp"><MessageCircle :size="18" /> WhatsApp Us</a>
          <a href="tel:+918511745115" class="btn btn-secondary"><Phone :size="18" /> Call: 85117 45115</a>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
import { markRaw } from 'vue'
import {
  Sparkles, ChevronRight, Package, Gift, Zap, MessageCircle, Phone,
  Ribbon, Box, Palette, Tag, Heart, PartyPopper, Briefcase, Home as HomeIcon,
  Truck, Shield, Clock, IndianRupee, Search, ShoppingCart, CheckCircle
} from 'lucide-vue-next'

const packagingFeatures = [
  { title: 'Custom Wrapping', desc: 'Choose from 50+ premium papers & patterns', icon: markRaw(Palette) },
  { title: 'Gift Boxes', desc: 'Rigid boxes, magnetic closure, window boxes', icon: markRaw(Box) },
  { title: 'Ribbons & Bows', desc: 'Satin, organza, and decorative ribbons', icon: markRaw(Ribbon) },
  { title: 'Affordable Rates', desc: 'Starting from just ₹199 per gift', icon: markRaw(Tag) },
]

const giftFeatures = [
  { title: 'Curated Collections', desc: 'Handpicked gifts for every taste', icon: markRaw(Heart) },
  { title: 'Budget Options', desc: 'Quality gifts in every price range', icon: markRaw(IndianRupee) },
  { title: 'Gift Hampers', desc: 'Custom hampers with premium items', icon: markRaw(Package) },
  { title: 'Bulk Orders', desc: 'Corporate & event orders at special rates', icon: markRaw(Briefcase) },
]

const trendingFeatures = [
  { title: 'Weekly Updates', desc: 'New trending products added every week', icon: markRaw(Zap) },
  { title: 'Fast Delivery', desc: 'Quick delivery across Chhapi & nearby areas', icon: markRaw(Truck) },
  { title: 'Quality Checked', desc: 'Every product inspected before dispatch', icon: markRaw(Shield) },
  { title: 'Best Prices', desc: 'Competitive prices guaranteed', icon: markRaw(IndianRupee) },
]

const occasions = ['Birthday', 'Wedding', 'Anniversary', 'Housewarming', 'Diwali', 'Raksha Bandhan', 'Baby Shower', 'Corporate']

const steps = [
  { title: 'Browse & Choose', desc: 'Explore our collections or tell us your requirements on WhatsApp.', icon: markRaw(Search) },
  { title: 'Customize', desc: 'We personalize your gift with special packaging and message cards.', icon: markRaw(Palette) },
  { title: 'Order & Pay', desc: 'Confirm your order — visit our shop or pay online.', icon: markRaw(ShoppingCart) },
  { title: 'Delivered!', desc: 'Collect from shop or get it delivered to your doorstep.', icon: markRaw(CheckCircle) },
]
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

/* Service Detail Sections */
.alt-bg { background: var(--gray-50); }

.service-layout {
  display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-4xl); align-items: center;
}
.service-layout.reverse { direction: rtl; }
.service-layout.reverse > * { direction: ltr; }

.service-image { position: relative; border-radius: var(--radius-xl); overflow: hidden; box-shadow: var(--shadow-xl); }
.service-image img { width: 100%; display: block; transition: transform var(--transition-slow); }
.service-image:hover img { transform: scale(1.05); }

.image-float-tag {
  position: absolute; top: var(--space-md); left: var(--space-md);
  display: flex; align-items: center; gap: 6px; padding: 0.55rem 1rem;
  background: rgba(255,255,255,0.95); backdrop-filter: blur(10px);
  border-radius: var(--radius-full); font-size: 0.8rem; font-weight: 600;
  color: var(--royal-green-dark); box-shadow: var(--shadow-md); animation: float 3s ease-in-out infinite;
}
.image-float-tag.right { left: auto; right: var(--space-md); }
.image-float-tag svg { color: var(--royal-gold); }

.service-label {
  font-size: 0.75rem; font-weight: 700; color: var(--royal-gold-dark);
  text-transform: uppercase; letter-spacing: 0.15em;
}
.service-info h2 {
  font-family: var(--font-display); font-size: clamp(1.6rem,3vw,2.2rem);
  font-weight: 700; color: var(--royal-green-dark); margin: var(--space-xs) 0 var(--space-md);
}
.service-lead { font-size: 1rem; color: var(--gray-500); line-height: 1.7; margin-bottom: var(--space-xl); }

/* Features */
.feature-list { display: flex; flex-direction: column; gap: var(--space-md); margin-bottom: var(--space-xl); }
.feature-row { display: flex; gap: var(--space-sm); align-items: flex-start; }
.feature-icon-sm {
  width: 38px; height: 38px; border-radius: var(--radius-sm); flex-shrink: 0;
  background: rgba(26,71,49,0.06); display: flex; align-items: center; justify-content: center;
  color: var(--royal-green);
}
.feature-row strong { display: block; font-size: 0.9rem; color: var(--gray-800); }
.feature-row span { font-size: 0.82rem; color: var(--gray-400); }

/* Occasion Tags */
.occasion-tags { display: flex; flex-wrap: wrap; gap: var(--space-xs); margin-bottom: var(--space-lg); }
.occ-tag {
  padding: 0.3rem 0.8rem; font-size: 0.75rem; font-weight: 500;
  color: var(--royal-green); background: rgba(26,71,49,0.06);
  border: 1px solid rgba(26,71,49,0.1); border-radius: var(--radius-full);
}

/* Price Row */
.service-price-row { display: flex; align-items: center; gap: var(--space-lg); flex-wrap: wrap; }
.price-from { display: block; font-size: 0.7rem; color: var(--gray-400); }
.price-val { font-family: var(--font-display); font-size: 1.5rem; font-weight: 700; color: var(--royal-green); }

/* Steps */
.steps-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: var(--space-xl); }
.step-card {
  text-align: center; padding: var(--space-2xl) var(--space-lg);
  background: var(--royal-white); border-radius: var(--radius-lg);
  border: 1px solid var(--gray-100); position: relative; transition: all var(--transition-base);
}
.step-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-lg); }
.step-num {
  position: absolute; top: var(--space-md); right: var(--space-md);
  font-family: var(--font-display); font-size: 2.5rem; font-weight: 800;
  color: rgba(0,0,0,0.03); line-height: 1;
}
.step-icon { color: var(--royal-gold); margin-bottom: var(--space-md); }
.step-card h3 { font-family: var(--font-display); font-size: 1.05rem; font-weight: 600; color: var(--royal-green-dark); margin-bottom: var(--space-xs); }
.step-card p { font-size: 0.85rem; color: var(--gray-500); line-height: 1.6; }

/* CTA */
.services-cta {
  background: linear-gradient(135deg, var(--royal-green-dark), var(--royal-green));
}
.cta-float-icon { color: var(--royal-gold); margin-bottom: var(--space-lg); animation: float 3s ease-in-out infinite; }
.cta-heading { font-family: var(--font-display); font-size: clamp(1.5rem,3vw,2.2rem); font-weight: 700; color: var(--royal-white); margin-bottom: var(--space-sm); }
.cta-sub { font-size: 1rem; color: rgba(255,255,255,0.6); margin-bottom: var(--space-xl); }
.cta-buttons { display: flex; justify-content: center; gap: var(--space-md); flex-wrap: wrap; }

/* Responsive */
@media (max-width: 960px) {
  .service-layout, .service-layout.reverse { grid-template-columns: 1fr; direction: ltr; }
  .steps-grid { grid-template-columns: repeat(2,1fr); }
}
@media (max-width: 640px) {
  .steps-grid { grid-template-columns: 1fr; max-width: 380px; margin: 0 auto; }
  .service-price-row { flex-direction: column; align-items: flex-start; }
  .cta-buttons { flex-direction: column; align-items: center; }
}
</style>
