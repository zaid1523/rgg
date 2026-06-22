<template>
  <section class="contact-cta section-padding">
    <div class="container">
      <div class="cta-card">
        <div class="cta-bg-pattern"></div>
        <div class="cta-content">
          <Gift :size="40" class="cta-icon" />
          <h2 class="cta-title">Ready to Make Someone Smile?</h2>
          <p class="cta-subtitle">Visit our shop or reach us on WhatsApp for personalized gifting solutions</p>

          <div class="cta-info-row">
            <div class="cta-info-item">
              <MapPin :size="20" />
              <div>
                <strong>Visit Us</strong>
                <span>Shop No. C2, Orchid Complex, Pirojpura Road, Chhapi Highway</span>
              </div>
            </div>
            <div class="cta-info-item">
              <Clock :size="20" />
              <div>
                <strong>Open Hours</strong>
                <span>Mon - Sat: 10:00 AM - 9:00 PM</span>
              </div>
            </div>
          </div>

          <div class="cta-actions">
            <a
              href="https://wa.me/918511745115?text=Hi! I want to order a gift."
              target="_blank"
              rel="noopener"
              class="btn btn-whatsapp"
            >
              <MessageCircle :size="18" />
              Chat on WhatsApp
            </a>
            <a href="tel:+918511745115" class="btn btn-secondary">
              <Phone :size="18" />
              Call Now
            </a>
            <a href="tel:+919510046612" class="btn btn-secondary">
              <Phone :size="18" />
              95100 46612
            </a>
          </div>

          <p class="cta-instagram">
            <span>Follow us:</span>
            <a href="https://www.instagram.com/royal_gift_gallery_2026" target="_blank" rel="noopener">
              @ROYAL_GIFT_GALLERY_2026
            </a>
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Gift, MapPin, Clock, MessageCircle, Phone } from 'lucide-vue-next'
</script>

<style scoped>
.contact-cta {
  background: var(--royal-white);
}

.cta-card {
  position: relative;
  background: linear-gradient(135deg, var(--royal-green-dark), var(--royal-green), var(--royal-green-dark));
  border-radius: var(--radius-xl);
  padding: var(--space-4xl) var(--space-3xl);
  text-align: center;
  overflow: hidden;
  box-shadow: var(--shadow-xl);
}

.cta-bg-pattern {
  position: absolute;
  inset: 0;
  background: url("data:image/svg+xml,%3Csvg width='80' height='80' viewBox='0 0 80 80' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23d4a843' fill-opacity='0.04'%3E%3Cpath fill-rule='evenodd' d='M0 0h40v40H0V0zm40 40h40v40H40V40zm0-40h2l-2 2V0zm0 4l4-4h2l-6 6V4zm0 4l8-8h2L40 10V8zm0 4L52 0h2L40 14v-2zm0 4L56 0h2L40 18v-2zm0 4L60 0h2L40 22v-2zm0 4L64 0h2L40 26v-2zm0 4L68 0h2L40 30v-2zm0 4L72 0h2L40 34v-2zm0 4L76 0h2L40 38v-2zm0 4L80 0v2L42 40h-2zm4 0L80 4v2L46 40h-2zm4 0L80 8v2L50 40h-2zm4 0l28-28v2L54 40h-2zm4 0l24-24v2L58 40h-2zm4 0l20-20v2L62 40h-2zm4 0l16-16v2L66 40h-2zm4 0l12-12v2L70 40h-2zm4 0l8-8v2l-6 6h-2zm4 0l4-4v2l-2 2h-2z'/%3E%3C/g%3E%3C/svg%3E");
  pointer-events: none;
}

.cta-content {
  position: relative;
  z-index: 1;
}

.cta-icon {
  color: var(--royal-gold);
  margin-bottom: var(--space-lg);
  animation: float 3s ease-in-out infinite;
}

.cta-title {
  font-family: var(--font-display);
  font-size: clamp(1.6rem, 3.5vw, 2.4rem);
  font-weight: 700;
  color: var(--royal-white);
  margin-bottom: var(--space-sm);
}

.cta-subtitle {
  font-size: 1.05rem;
  color: rgba(255, 255, 255, 0.65);
  margin-bottom: var(--space-2xl);
}

.cta-info-row {
  display: flex;
  justify-content: center;
  gap: var(--space-2xl);
  margin-bottom: var(--space-2xl);
  flex-wrap: wrap;
}

.cta-info-item {
  display: flex;
  align-items: flex-start;
  gap: var(--space-sm);
  text-align: left;
}

.cta-info-item svg {
  color: var(--royal-gold);
  flex-shrink: 0;
  margin-top: 2px;
}

.cta-info-item strong {
  display: block;
  font-size: 0.9rem;
  color: var(--royal-gold-light);
  margin-bottom: 2px;
}

.cta-info-item span {
  font-size: 0.88rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.5;
}

.cta-actions {
  display: flex;
  justify-content: center;
  gap: var(--space-md);
  flex-wrap: wrap;
  margin-bottom: var(--space-xl);
}

.cta-instagram {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.5);
}

.cta-instagram a {
  color: var(--royal-gold-light);
  font-weight: 600;
  transition: color var(--transition-fast);
}

.cta-instagram a:hover {
  color: var(--royal-gold);
}

@media (max-width: 768px) {
  .cta-card {
    padding: var(--space-3xl) var(--space-xl);
  }

  .cta-info-row {
    flex-direction: column;
    align-items: center;
    gap: var(--space-lg);
  }

  .cta-info-item {
    text-align: center;
    flex-direction: column;
    align-items: center;
  }

  .cta-actions {
    flex-direction: column;
    align-items: center;
  }
}
</style>
