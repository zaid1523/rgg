<template>
  <footer class="app-footer" id="contact">
    <div class="footer-wave">
      <svg viewBox="0 0 1440 120" preserveAspectRatio="none">
        <path d="M0,40 C360,100 720,0 1080,60 C1260,90 1380,50 1440,40 L1440,120 L0,120 Z" fill="currentColor"/>
      </svg>
    </div>

    <div class="footer-content">
      <div class="container">
        <div class="footer-grid">
          <!-- Brand Column -->
          <div class="footer-brand">
            <div class="footer-logo">
              <div class="logo-crest">
                <span>RG</span>
              </div>
              <div>
                <h3 class="brand-name">Royal Gift Gallery</h3>
                <p class="brand-motto">Gift For Every Occasion</p>
              </div>
            </div>
            <p class="brand-tagline-hindi">"Aapke Apno ke liye Khass Tohfa"</p>
            <p class="brand-desc">
              All types of gift items, premium gift packaging, and trending online products. Making your celebrations special since 2020.
            </p>
            <div class="social-links">
              <a href="https://www.facebook.com" target="_blank" rel="noopener" aria-label="Facebook" class="social-link">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
              </a>
              <a href="https://www.instagram.com/royal_gift_gallery_2026" target="_blank" rel="noopener" aria-label="Instagram" class="social-link">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
              </a>
              <a href="https://wa.me/918511745115" target="_blank" rel="noopener" aria-label="WhatsApp" class="social-link whatsapp">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
              </a>
            </div>
          </div>

          <!-- Quick Links -->
          <div class="footer-col">
            <h4 class="footer-heading">Quick Links</h4>
            <ul class="footer-links">
              <li><a href="#home" @click.prevent="scrollTo('#home')">Home</a></li>
              <li><a href="#services" @click.prevent="scrollTo('#services')">Our Services</a></li>
              <li><a href="#products" @click.prevent="scrollTo('#products')">Gift Collections</a></li>
              <li><a href="#trending" @click.prevent="scrollTo('#trending')">Trending Products</a></li>
              <li><a href="#reviews" @click.prevent="scrollTo('#reviews')">Customer Reviews</a></li>
            </ul>
          </div>

          <!-- Gift Categories -->
          <div class="footer-col">
            <h4 class="footer-heading">Gift Categories</h4>
            <ul class="footer-links">
              <li><a href="#products">Birthday Gifts</a></li>
              <li><a href="#products">Wedding Gifts</a></li>
              <li><a href="#products">Corporate Gifts</a></li>
              <li><a href="#products">Decorative Items</a></li>
              <li><a href="#products">Gift Hampers</a></li>
              <li><a href="#trending">Online Trending</a></li>
            </ul>
          </div>

          <!-- Contact Info -->
          <div class="footer-col">
            <h4 class="footer-heading">Visit Us</h4>
            <div class="contact-info">
              <div class="contact-item">
                <MapPin :size="18" class="contact-icon" />
                <p>Shop No. C2, Orchid Complex,<br>Pirojpura Road, Chhapi Highway</p>
              </div>
              <div class="contact-item">
                <Phone :size="18" class="contact-icon" />
                <div>
                  <a href="tel:+918511745115">85117 45115</a><br>
                  <a href="tel:+919510046612">95100 46612</a>
                </div>
              </div>
              <div class="contact-item">
                <AtSign :size="18" class="contact-icon" />
                <a href="https://www.instagram.com/royal_gift_gallery_2026" target="_blank" rel="noopener">@ROYAL_GIFT_GALLERY_2026</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Bottom Bar -->
        <div class="footer-bottom">
          <p>&copy; {{ new Date().getFullYear() }} Royal Gift Gallery. All rights reserved.</p>
          <p class="footer-credit">Thank You For Your Visit! 🎁</p>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { MapPin, Phone, AtSign } from 'lucide-vue-next'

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
.app-footer {
  position: relative;
  margin-top: auto;
}

.footer-wave {
  position: relative;
  color: var(--royal-green-dark);
  margin-bottom: -2px;
}

.footer-wave svg {
  display: block;
  width: 100%;
  height: 80px;
}

.footer-content {
  background: var(--royal-green-dark);
  padding: var(--space-3xl) 0 0;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr 1.2fr;
  gap: var(--space-3xl);
}

/* Brand */
.footer-logo {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
}

.footer-logo .logo-crest {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--royal-gold), var(--royal-gold-dark));
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.footer-logo .logo-crest span {
  font-family: var(--font-display);
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--royal-green-dark);
}

.brand-name {
  font-family: var(--font-display);
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--royal-gold);
}

.brand-motto {
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.5);
  text-transform: uppercase;
  letter-spacing: 0.15em;
}

.brand-tagline-hindi {
  font-family: var(--font-script);
  font-size: 1.3rem;
  color: var(--royal-gold-light);
  margin-bottom: var(--space-sm);
}

.brand-desc {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.7;
  margin-bottom: var(--space-lg);
}

/* Social */
.social-links {
  display: flex;
  gap: var(--space-sm);
}

.social-link {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.08);
  color: rgba(255, 255, 255, 0.7);
  transition: all var(--transition-fast);
}

.social-link:hover {
  background: var(--royal-gold);
  color: var(--royal-green-dark);
  transform: translateY(-2px);
}

.social-link.whatsapp:hover {
  background: #25d366;
  color: white;
}

/* Footer Columns */
.footer-heading {
  font-family: var(--font-display);
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--royal-gold);
  margin-bottom: var(--space-lg);
  position: relative;
  padding-bottom: var(--space-sm);
}

.footer-heading::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 30px;
  height: 2px;
  background: var(--royal-gold);
  border-radius: 1px;
}

.footer-links li {
  margin-bottom: var(--space-sm);
}

.footer-links a {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  transition: all var(--transition-fast);
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.footer-links a::before {
  content: '';
  width: 0;
  height: 1px;
  background: var(--royal-gold);
  transition: width var(--transition-fast);
}

.footer-links a:hover {
  color: var(--royal-gold-light);
}

.footer-links a:hover::before {
  width: 12px;
}

/* Contact Info */
.contact-info {
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

.contact-item {
  display: flex;
  gap: var(--space-sm);
  align-items: flex-start;
}

.contact-icon {
  color: var(--royal-gold);
  flex-shrink: 0;
  margin-top: 2px;
}

.contact-item p,
.contact-item a {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.6;
}

.contact-item a:hover {
  color: var(--royal-gold-light);
}

/* Bottom Bar */
.footer-bottom {
  margin-top: var(--space-3xl);
  padding: var(--space-lg) 0;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--space-md);
}

.footer-bottom p {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.4);
}

.footer-credit {
  font-family: var(--font-script);
  font-size: 1.1rem !important;
  color: var(--royal-gold) !important;
}

/* Responsive */
@media (max-width: 960px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 640px) {
  .footer-grid {
    grid-template-columns: 1fr;
    gap: var(--space-2xl);
  }

  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>
