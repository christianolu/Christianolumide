<script setup>
import { ref } from 'vue'
import { Mail, Phone, MapPin, Send, Github, Twitter, Linkedin, Facebook } from 'lucide-vue-next'

const form = ref({
    name: '',
    email: '',
    subject: '',
    message: ''
})

const submitting = ref(false)
const submitStatus = ref(null)

const handleSubmit = async () => {
    submitting.value = true
    submitStatus.value = null

    setTimeout(() => {
        submitting.value = false
        submitStatus.value = {
            type: 'success',
            message: 'Transmission received. I will respond shortly.'
        }

        form.value = { name: '', email: '', subject: '', message: '' }

        setTimeout(() => { submitStatus.value = null }, 5000)
    }, 1500)
}
</script>

<template>
    <div class="contact">
        <div class="container">
            <header class="page-header">
                <h2 class="section-label">01 // Connection</h2>
                <h1 class="page-title">Let's <span class="gradient-text">Sync.</span></h1>
                <p class="page-subtitle">Available for collaborations, engineering roles, or community architecture.</p>
            </header>

            <div class="contact-grid">
                <div class="contact-info">
                    <div class="info-group">
                        <h3 class="group-label">Direct Lines</h3>
                        <div class="info-cards">
                            <div class="info-card glass-card">
                                <Mail :size="20" />
                                <div class="card-text">
                                    <span>Email</span>
                                    <a href="mailto:christianolumide04@gmail.com">christianolumide04@gmail.com</a>
                                </div>
                            </div>
                            <div class="info-card glass-card">
                                <Phone :size="20" />
                                <div class="card-text">
                                    <span>Phone/WhatsApp</span>
                                    <a href="tel:09046552650">09046552650</a>
                                </div>
                            </div>
                            <div class="info-card glass-card">
                                <MapPin :size="20" />
                                <div class="card-text">
                                    <span>Location</span>
                                    <p>Ikotun, Lagos, NG</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="info-group">
                        <h3 class="group-label">Social Nodes</h3>
                        <div class="social-grid">
                            <a href="https://github.com/christianolu" target="_blank" class="social-node glass-card">
                                <Github />
                            </a>
                            <a href="https://x.com/christianolu" target="_blank" class="social-node glass-card">
                                <Twitter />
                            </a>
                            <a href="https://www.linkedin.com/in/christian-olumide-a9380795/" 
                                target="_blank" class="social-node glass-card">
                                <Linkedin />
                            </a>
                            <a href="https://www.facebook.com/christianolumide" 
                                target="_blank" class="social-node glass-card">
                                <Facebook />
                            </a>
                        </div>
                    </div>
                </div>

                <div class="contact-form-container">
                    <form @submit.prevent="handleSubmit" class="contact-form glass-card">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Name</label>
                                <input type="text" v-model="form.name" required placeholder="User-01" />
                            </div>
                            <div class="form-group">
                                <label>Email</label>
                                <input type="email" v-model="form.email" required placeholder="user@domain.com" />
                            </div>
                        </div>

                        <div class="form-group">
                            <label>Subject</label>
                            <input type="text" v-model="form.subject" required
                                placeholder="Project architecture / Hello" />
                        </div>

                        <div class="form-group">
                            <label>Message</label>
                            <textarea v-model="form.message" required rows="6"
                                placeholder="Transmission content..."></textarea>
                        </div>

                        <button type="submit" class="submit-btn" :disabled="submitting">
                            <span v-if="!submitting">Send Transmission</span>
                            <span v-else>Processing...</span>
                            <Send v-if="!submitting" :size="18" />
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
.contact {
    padding-top: 12rem;
    padding-bottom: 8rem;
    min-height: 100vh;
}

.page-header {
    margin-bottom: 6rem;
}

.section-label {
    font-size: 0.9rem;
    color: var(--accent-cyan);
    text-transform: uppercase;
    letter-spacing: 4px;
    margin-bottom: 1.5rem;
    font-weight: 600;
}

.page-title {
    font-size: clamp(3rem, 8vw, 5rem);
    font-weight: 700;
    letter-spacing: -3px;
    margin-bottom: 1.5rem;
    line-height: 1;
}

.gradient-text {
    background: linear-gradient(to right, #3b82f6, #06b6d4);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.page-subtitle {
    font-size: 1.25rem;
    color: var(--text-secondary);
    max-width: 500px;
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 5rem;
}

.info-group {
    margin-bottom: 4rem;
}

.group-label {
    font-size: 0.8rem;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-bottom: 1.5rem;
}

.info-cards {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
}

.info-card {
    padding: 1.5rem 2rem;
    display: flex;
    align-items: center;
    gap: 1.5rem;
    transition: all 0.3s;
}

.info-card:hover {
    border-color: var(--primary-glow);
    background: rgba(59, 130, 246, 0.05);
}

.info-card svg {
    color: var(--primary-glow);
}

.card-text span {
    display: block;
    font-size: 0.75rem;
    color: var(--text-secondary);
    margin-bottom: 2px;
}

.card-text a,
.card-text p {
    color: white;
    text-decoration: none;
    font-weight: 500;
    font-size: 1.1rem;
}

.social-grid {
    display: flex;
    gap: 1rem;
}

.social-node {
    width: 60px;
    height: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    transition: all 0.3s;
}

.social-node:hover {
    color: var(--accent-cyan);
    border-color: var(--accent-cyan);
    transform: translateY(-4px);
}

.contact-form {
    padding: 3rem;
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
}

.form-group {
    margin-bottom: 2rem;
}

.form-group label {
    display: block;
    font-size: 0.8rem;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 0.75rem;
}

.form-group input,
.form-group textarea {
    width: 100%;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    padding: 1rem 1.5rem;
    color: white;
    font-family: inherit;
    font-size: 1rem;
    transition: all 0.3s;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary-glow);
    background: rgba(59, 130, 246, 0.05);
}

.submit-btn {
    width: 100%;
    padding: 1.25rem;
    background: white;
    color: black;
    border: none;
    border-radius: 12px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    transition: all 0.3s;
}

.submit-btn:hover:not(:disabled) {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px rgba(255, 255, 255, 0.2);
}

.submit-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.status-msg {
    margin-top: 1.5rem;
    padding: 1rem;
    border-radius: 12px;
    text-align: center;
    font-weight: 600;
    font-size: 0.9rem;
}

.status-msg.success {
    background: rgba(34, 197, 94, 0.1);
    color: #22c55e;
    border: 1px solid rgba(34, 197, 94, 0.2);
}

.status-enter-active,
.status-leave-active {
    transition: all 0.3s;
}

.status-enter-from,
.status-leave-to {
    opacity: 0;
    transform: translateY(-10px);
}

@media (max-width: 992px) {
    .contact-grid {
        grid-template-columns: 1fr;
        gap: 4rem;
    }
}

@media (max-width: 768px) {
    .form-row {
        grid-template-columns: 1fr;
    }

    .contact-form {
        padding: 2rem;
    }
}
</style>
