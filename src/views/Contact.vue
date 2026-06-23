<template>
  <main class="contact-page">
    <!-- Page Hero -->
    <section class="page-hero">
      <div class="page-hero-overlay"></div>
      <div class="container page-hero-content">
        <span class="hero-badge"><MapPin :size="14" /> Contact Us</span>
        <h1 class="page-hero-title">Get in Touch</h1>
        <p class="page-hero-desc">Have a question or need a custom gift? Reach out to us — we're here to help make your occasions special.</p>
        <div class="hero-breadcrumb">
          <router-link to="/">Home</router-link>
          <ChevronRight :size="14" />
          <span>Contact</span>
        </div>
      </div>
    </section>

    <section class="contact-section section-padding">
      <div class="container contact-grid">
        <!-- Contact Information -->
        <div class="contact-info-container">
          <div class="section-header align-left">
            <span class="section-subtitle">Reach Out</span>
            <h2 class="section-title">Our Contact Details</h2>
            <div class="section-divider"><div class="line"></div><div class="diamond"></div></div>
            <p class="section-description">We'd love to hear from you. Visit our shop or contact us via phone or social media.</p>
          </div>

          <div class="info-cards">
            <div class="info-card">
              <div class="info-icon"><MapPin :size="24" /></div>
              <div class="info-content">
                <h3>Visit Us</h3>
                <p>Shop No. C2, Orchid Complex,<br>Pirojpura Road, Chhapi Highway</p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon"><Phone :size="24" /></div>
              <div class="info-content">
                <h3>Call Us</h3>
                <p>
                  <a href="tel:+918511745115">+91 85117 45115</a><br>
                  <a href="tel:+919510046612">+91 95100 46612</a>
                </p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon"><Clock :size="24" /></div>
              <div class="info-content">
                <h3>Opening Hours</h3>
                <p>Monday - Saturday<br>10:00 AM - 9:00 PM</p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon"><Instagram :size="24" /></div>
              <div class="info-content">
                <h3>Follow Us</h3>
                <p><a href="https://www.instagram.com/royalgiftgallery2026" target="_blank" rel="noopener">@royalgiftgallery2026</a></p>
              </div>
            </div>
          </div>
        </div>

        <!-- Contact Form / CTA Box -->
        <div class="contact-form-container">
          <div class="form-card">
            <h3>Send us a Message</h3>
            <p class="form-desc">Fill out the form below or message us directly on WhatsApp for an instant reply.</p>
            
            <form @submit.prevent="sendMessage" class="contact-form">
              <div class="form-group">
                <label for="name">Your Name</label>
                <input type="text" id="name" v-model="form.name" placeholder="John Doe" required>
              </div>
              
              <div class="form-group">
                <label for="interest">Interested In</label>
                <select id="interest" v-model="form.interest">
                  <option value="General Inquiry">General Inquiry</option>
                  <option value="Gift Packaging">Gift Packaging</option>
                  <option value="Custom Gift Order">Custom Gift Order</option>
                  <option value="Bulk/Corporate Order">Bulk/Corporate Order</option>
                </select>
              </div>
              
              <div class="form-group">
                <label for="message">Message</label>
                <textarea id="message" v-model="form.message" rows="4" placeholder="How can we help you?" required></textarea>
              </div>
              
              <button type="submit" class="btn btn-primary submit-btn">
                <Send :size="18" /> Send Message
              </button>
            </form>

            <div class="form-divider"><span>OR</span></div>
            
            <a href="https://wa.me/918511745115?text=Hi! I want to inquire about your products." target="_blank" rel="noopener" class="btn btn-whatsapp full-width">
              <MessageCircle :size="18" /> Chat on WhatsApp
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Map Section -->
    <section class="map-section">
      <!-- A placeholder for a map or a generic background image -->
      <div class="map-placeholder">
        <Map :size="48" />
        <p>Find us at Orchid Complex, Chhapi Highway</p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref } from 'vue'
import { MapPin, ChevronRight, Phone, Clock, Instagram, Send, MessageCircle, Map } from 'lucide-vue-next'

const form = ref({
  name: '',
  interest: 'General Inquiry',
  message: ''
})

const sendMessage = () => {
  // Construct a WhatsApp message with the form data
  const text = `Hi Royal Gift Gallery!%0A%0A*Name:* ${form.value.name}%0A*Interest:* ${form.value.interest}%0A*Message:* ${form.value.message}`
  const whatsappUrl = `https://wa.me/918511745115?text=${text}`
  window.open(whatsappUrl, '_blank')
}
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

/* Contact Section */
.contact-section { background: var(--royal-white); }
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-4xl); }

.align-left { text-align: left; align-items: flex-start; }
.align-left .section-divider { margin-left: 0; }
.align-left .section-description { margin-left: 0; max-width: 90%; }

/* Info Cards */
.info-cards { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-xl); margin-top: var(--space-2xl); }
.info-card { display: flex; gap: var(--space-md); }
.info-icon {
  width: 50px; height: 50px; flex-shrink: 0;
  background: rgba(212, 168, 67, 0.1); color: var(--royal-gold-dark);
  display: flex; align-items: center; justify-content: center;
  border-radius: var(--radius-lg);
}
.info-content h3 { font-family: var(--font-display); font-size: 1.1rem; color: var(--royal-green-dark); margin-bottom: 4px; }
.info-content p, .info-content a { font-size: 0.9rem; color: var(--gray-600); line-height: 1.6; }
.info-content a { color: var(--royal-gold-dark); font-weight: 500; transition: color var(--transition-fast); }
.info-content a:hover { color: var(--royal-green); }

/* Form Card */
.form-card {
  background: var(--royal-white); padding: var(--space-3xl);
  border-radius: var(--radius-xl); box-shadow: var(--shadow-xl);
  border: 1px solid var(--gray-100);
}
.form-card h3 { font-family: var(--font-display); font-size: 1.8rem; color: var(--royal-green-dark); margin-bottom: var(--space-xs); }
.form-desc { font-size: 0.95rem; color: var(--gray-500); margin-bottom: var(--space-xl); line-height: 1.6; }

.contact-form { display: flex; flex-direction: column; gap: var(--space-lg); }
.form-group { display: flex; flex-direction: column; gap: 8px; }
.form-group label { font-size: 0.85rem; font-weight: 600; color: var(--royal-green-dark); }
.form-group input, .form-group select, .form-group textarea {
  padding: 0.8rem 1rem; border: 1px solid var(--gray-200); border-radius: var(--radius-md);
  font-family: inherit; font-size: 0.95rem; color: var(--gray-800); background: var(--gray-50);
  transition: all var(--transition-fast);
}
.form-group input:focus, .form-group select:focus, .form-group textarea:focus {
  outline: none; border-color: var(--royal-gold); background: var(--royal-white); box-shadow: 0 0 0 3px rgba(212, 168, 67, 0.1);
}
.submit-btn { width: 100%; justify-content: center; padding: 1rem; }
.full-width { width: 100%; justify-content: center; }

.form-divider {
  position: relative; text-align: center; margin: var(--space-xl) 0;
}
.form-divider::before {
  content: ''; position: absolute; top: 50%; left: 0; right: 0; height: 1px; background: var(--gray-200);
}
.form-divider span {
  position: relative; background: var(--royal-white); padding: 0 var(--space-md);
  font-size: 0.8rem; font-weight: 600; color: var(--gray-400);
}

/* Map Section */
.map-section { background: var(--gray-50); height: 300px; position: relative; }
.map-placeholder {
  position: absolute; inset: 0; display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: var(--space-sm);
  background: rgba(26, 71, 49, 0.03); color: var(--royal-green);
}
.map-placeholder p { font-family: var(--font-display); font-size: 1.2rem; font-weight: 600; color: var(--royal-green-dark); }

/* Responsive */
@media (max-width: 960px) {
  .contact-grid { grid-template-columns: 1fr; }
  .align-left { text-align: center; align-items: center; }
  .align-left .section-description { margin-left: auto; margin-right: auto; }
}
@media (max-width: 640px) {
  .info-cards { grid-template-columns: 1fr; }
  .form-card { padding: var(--space-xl); }
}
</style>
