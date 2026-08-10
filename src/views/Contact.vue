<script setup>
import { ref } from 'vue'
import { Mail, Phone, MapPin, Send, Github, Twitter, Linkedin, Facebook, Copy, Check, Sparkles, MessageSquare } from 'lucide-vue-next'

const form = ref({
    name: '',
    email: '',
    subject: '',
    message: ''
})

const submitting = ref(false)
const submitStatus = ref(null)
const copiedField = ref(null)

const copyToClipboard = (text, fieldName) => {
    navigator.clipboard.writeText(text)
    copiedField.value = fieldName
    setTimeout(() => {
        copiedField.value = null
    }, 2500)
}

const handleSubmit = () => {
    submitting.value = true
    submitStatus.value = null

    const phoneNumber = '2349046552650'
    const formattedMessage = `*New Contact Message*%0A%0A*Name:* ${encodeURIComponent(form.value.name)}%0A*Email:* ${encodeURIComponent(form.value.email)}%0A*Subject:* ${encodeURIComponent(form.value.subject)}%0A%0A*Message:*%0A${encodeURIComponent(form.value.message)}`

    const whatsappUrl = `https://wa.me/${phoneNumber}?text=${formattedMessage}`

    // Open WhatsApp in new tab
    window.open(whatsappUrl, '_blank')

    submitStatus.value = {
        type: 'success',
        message: 'Redirecting to WhatsApp to send your message directly to 09046552650!'
    }

    submitting.value = false

    setTimeout(() => {
        submitStatus.value = null
    }, 6000)
}
</script>

<template>
    <div class="contact-dashboard-page">
        <div class="container">
            <!-- PAGE HEADER -->
            <header class="page-header-bar">
                <span class="section-tag">// GET IN TOUCH</span>
                <h1 class="page-title">Contact <span class="gradient-text">Me</span></h1>
                <p class="page-subtitle">
                    Available for full-stack engineering roles, software consultations, e-commerce & logistics web platforms, or custom software projects.
                </p>
            </header>

            <div class="contact-grid">
                <!-- LEFT COLUMN: DIRECT LINES & SOCIAL PROFILES -->
                <div class="contact-left-col">
                    <div class="info-group">
                        <h3 class="group-title">Direct Contact Info</h3>
                        <div class="info-cards-list">
                            <!-- Email Card -->
                            <div class="info-card dashboard-card">
                                <div class="card-icon-wrapper blue">
                                    <Mail :size="18" />
                                </div>
                                <div class="card-details">
                                    <span class="detail-label">Email Address</span>
                                    <a href="mailto:christianolumide04@gmail.com" class="detail-value">christianolumide04@gmail.com</a>
                                </div>
                                <button 
                                    @click="copyToClipboard('christianolumide04@gmail.com', 'email')" 
                                    class="copy-btn" 
                                    title="Copy Email"
                                >
                                    <Check v-if="copiedField === 'email'" :size="15" class="check-icon" />
                                    <Copy v-else :size="15" />
                                </button>
                            </div>

                            <!-- Phone Card -->
                            <div class="info-card dashboard-card">
                                <div class="card-icon-wrapper cyan">
                                    <Phone :size="18" />
                                </div>
                                <div class="card-details">
                                    <span class="detail-label">Phone & WhatsApp</span>
                                    <a href="tel:09046552650" class="detail-value">09046552650</a>
                                </div>
                                <button 
                                    @click="copyToClipboard('09046552650', 'phone')" 
                                    class="copy-btn" 
                                    title="Copy Phone Number"
                                >
                                    <Check v-if="copiedField === 'phone'" :size="15" class="check-icon" />
                                    <Copy v-else :size="15" />
                                </button>
                            </div>

                            <!-- Location Card -->
                            <div class="info-card dashboard-card">
                                <div class="card-icon-wrapper emerald">
                                    <MapPin :size="18" />
                                </div>
                                <div class="card-details">
                                    <span class="detail-label">Location</span>
                                    <p class="detail-value">Ikotun, Lagos, Nigeria</p>
                                </div>
                                <span class="tz-badge">WAT / GMT+1</span>
                            </div>
                        </div>
                    </div>

                    <!-- Social Networks -->
                    <div class="info-group">
                        <h3 class="group-title">Social Profiles</h3>
                        <div class="social-cards-grid">
                            <a href="https://github.com/christianolu" target="_blank" class="social-card dashboard-card">
                                <Github :size="22" />
                                <div class="social-meta">
                                    <strong>GitHub</strong>
                                    <span>@christianolu</span>
                                </div>
                            </a>
                            <a href="https://x.com/christianolu" target="_blank" class="social-card dashboard-card">
                                <Twitter :size="22" />
                                <div class="social-meta">
                                    <strong>Twitter / X</strong>
                                    <span>@christianolu</span>
                                </div>
                            </a>
                            <a href="https://www.linkedin.com/in/christian-olumide-a9380795/" target="_blank" class="social-card dashboard-card">
                                <Linkedin :size="22" />
                                <div class="social-meta">
                                    <strong>LinkedIn</strong>
                                    <span>Christian Olumide</span>
                                </div>
                            </a>
                            <a href="https://www.facebook.com/christianolumide" target="_blank" class="social-card dashboard-card">
                                <Facebook :size="22" />
                                <div class="social-meta">
                                    <strong>Facebook</strong>
                                    <span>Christian Olumide</span>
                                </div>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- RIGHT COLUMN: INTERACTIVE FORM -->
                <div class="contact-right-col">
                    <form @submit.prevent="handleSubmit" class="contact-form-card dashboard-card">
                        <div class="form-header-box">
                            <div class="form-badge-pill">
                                <MessageSquare :size="15" />
                                <span>Get In Touch</span>
                            </div>
                            <h2>Send a Message</h2>
                            <p>Fill out the form below to send a message directly to my inbox.</p>
                        </div>

                        <div class="form-row">
                            <div class="form-group">
                                <label for="name">Your Full Name</label>
                                <input 
                                    id="name" 
                                    type="text" 
                                    v-model="form.name" 
                                    required 
                                    placeholder="e.g. Alex Morgan" 
                                />
                            </div>
                            <div class="form-group">
                                <label for="email">Your Email Address</label>
                                <input 
                                    id="email" 
                                    type="email" 
                                    v-model="form.email" 
                                    required 
                                    placeholder="alex@company.com" 
                                />
                            </div>
                        </div>

                        <div class="form-group">
                            <label for="subject">Subject</label>
                            <input 
                                id="subject" 
                                type="text" 
                                v-model="form.subject" 
                                required 
                                placeholder="e.g. E-Commerce / Full-Stack Project Inquiry" 
                            />
                        </div>

                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea 
                                id="message" 
                                v-model="form.message" 
                                required 
                                rows="5" 
                                placeholder="Tell me about your project, timelines, or scope..."
                            ></textarea>
                        </div>

                        <button type="submit" class="btn-workstation-primary submit-btn" :disabled="submitting">
                            <span v-if="!submitting">Send Message</span>
                            <span v-else>Sending...</span>
                            <Send v-if="!submitting" :size="16" />
                            <Sparkles v-else :size="16" />
                        </button>

                        <transition name="status">
                            <div v-if="submitStatus" class="status-msg" :class="submitStatus.type">
                                {{ submitStatus.message }}
                            </div>
                        </transition>
                    </form>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.contact-dashboard-page {
    padding: 2.5rem 0 6rem;
}

.page-header-bar {
    max-width: 750px;
    margin-bottom: 3rem;
}

.section-tag {
    font-family: var(--font-heading);
    font-size: 0.8rem;
    font-weight: 700;
    color: var(--accent-blue);
    letter-spacing: 1px;
    margin-bottom: 0.5rem;
    display: block;
}

.page-title {
    font-size: 3rem;
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 0.75rem;
    color: var(--text-main);
}

.page-subtitle {
    color: var(--text-secondary);
    font-size: 1.1rem;
    line-height: 1.6;
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.3fr;
    gap: 3rem;
}

.group-title {
    font-size: 1.1rem;
    color: var(--text-main);
    margin-bottom: 1.25rem;
    font-family: var(--font-heading);
}

.info-cards-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2.5rem;
}

.info-card {
    padding: 1.25rem 1.5rem;
    display: flex;
    align-items: center;
    gap: 1.25rem;
    position: relative;
}

.card-icon-wrapper {
    width: 42px;
    height: 42px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.card-icon-wrapper.blue {
    background: rgba(217, 119, 6, 0.08);
    color: #d97706;
    border: 1px solid rgba(217, 119, 6, 0.25);
}

.card-icon-wrapper.cyan {
    background: rgba(234, 88, 12, 0.08);
    color: #ea580c;
    border: 1px solid rgba(234, 88, 12, 0.25);
}

.card-icon-wrapper.emerald {
    background: rgba(217, 119, 6, 0.08);
    color: #d97706;
    border: 1px solid rgba(217, 119, 6, 0.25);
}

.card-details {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
}

.detail-label {
    font-size: 0.75rem;
    color: var(--text-muted);
}

.detail-value {
    color: var(--text-main);
    font-weight: 600;
    font-size: 0.95rem;
    text-decoration: none;
    overflow-wrap: break-word;
    word-break: break-all;
}

.detail-value:hover {
    color: var(--accent-blue);
}

.copy-btn {
    background: #f8fafc;
    border: 1px solid var(--border-card);
    color: var(--text-secondary);
    width: 34px;
    height: 34px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.25s ease;
}

.copy-btn:hover {
    background: rgba(37, 99, 235, 0.1);
    color: var(--accent-blue);
    border-color: var(--accent-blue);
}

.check-icon {
    color: var(--accent-emerald);
}

.tz-badge {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    color: var(--accent-blue);
    background: rgba(37, 99, 235, 0.08);
    padding: 3px 10px;
    border-radius: 100px;
    border: 1px solid rgba(37, 99, 235, 0.2);
    font-weight: 600;
}

.social-cards-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
}

.social-card {
    padding: 1.25rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    text-decoration: none;
    color: var(--text-main);
    transition: all 0.25s ease;
}

.social-card:hover {
    border-color: var(--accent-blue);
    transform: translateY(-2px);
}

.social-card svg {
    color: var(--accent-blue);
}

.social-meta {
    display: flex;
    flex-direction: column;
}

.social-meta strong {
    font-size: 0.9rem;
}

.social-meta span {
    font-size: 0.75rem;
    color: var(--text-muted);
}

/* FORM CARD */
.contact-form-card {
    padding: 2.75rem;
}

.form-header-box {
    margin-bottom: 2rem;
}

.form-badge-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-family: var(--font-mono);
    font-size: 0.775rem;
    color: var(--accent-blue);
    font-weight: 600;
    margin-bottom: 0.75rem;
}

.form-header-box h2 {
    font-size: 2rem;
    color: var(--text-main);
    margin-bottom: 0.5rem;
}

.form-header-box p {
    color: var(--text-secondary);
    font-size: 0.95rem;
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.25rem;
}

.form-group {
    margin-bottom: 1.5rem;
}

.form-group label {
    display: block;
    font-size: 0.775rem;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 0.5rem;
    font-family: var(--font-heading);
    font-weight: 600;
}

.form-group input,
.form-group textarea {
    width: 100%;
    background: #f8fafc;
    border: 1px solid var(--border-card);
    border-radius: 10px;
    padding: 0.85rem 1.15rem;
    color: var(--text-main);
    font-family: inherit;
    font-size: 0.95rem;
    transition: all 0.25s ease;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--accent-blue);
    background: #ffffff;
}

.submit-btn {
    width: 100%;
}

.status-msg {
    margin-top: 1.5rem;
    padding: 1rem;
    border-radius: 10px;
    text-align: center;
    font-weight: 600;
    font-size: 0.9rem;
}

.status-msg.success {
    background: rgba(217, 119, 6, 0.1);
    color: #d97706;
    border: 1px solid rgba(217, 119, 6, 0.25);
}

@media (max-width: 1024px) {
    .contact-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 768px) {
    .contact-dashboard-page {
        padding: 1.25rem 0 4rem;
        max-width: 100vw;
        overflow-x: hidden;
    }
    .page-title {
        font-size: 2.2rem;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .page-subtitle {
        font-size: 0.95rem;
    }
    .contact-grid {
        gap: 2rem;
    }
    .info-card {
        padding: 1rem 1.15rem;
        gap: 0.75rem;
        max-width: 100%;
        box-sizing: border-box;
    }
    .social-card {
        padding: 1rem;
        max-width: 100%;
        box-sizing: border-box;
    }
    .form-row, .social-cards-grid {
        grid-template-columns: 1fr;
    }
    .contact-form-card {
        padding: 1.5rem 1.25rem;
        max-width: 100%;
        box-sizing: border-box;
    }
    .form-group input,
    .form-group textarea {
        font-size: 0.9rem;
        box-sizing: border-box;
        max-width: 100%;
    }
}
</style>
