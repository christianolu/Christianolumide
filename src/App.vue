<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { ref, onMounted } from 'vue'
import { Github, Twitter, Menu, X } from 'lucide-vue-next'

const isScrolled = ref(false)
const mobileMenuOpen = ref(false)

onMounted(() => {
    window.addEventListener('scroll', () => {
        isScrolled.value = window.scrollY > 50
    })
})

const toggleMobileMenu = () => {
    mobileMenuOpen.value = !mobileMenuOpen.value
}
</script>

<template>
    <div id="app">
        <header :class="{ 'nav-scrolled': isScrolled }">
            <nav class="nav-container">
                <RouterLink to="/" class="brand">
                    <span class="logo-box">CO</span>
                    <span class="brand-name">Olumide.</span>
                </RouterLink>

                <div class="nav-links" :class="{ 'mobile-active': mobileMenuOpen }">
                    <RouterLink to="/" @click="mobileMenuOpen = false">Home</RouterLink>
                    <RouterLink to="/blog" @click="mobileMenuOpen = false">Blog</RouterLink>
                    <RouterLink to="/contact" @click="mobileMenuOpen = false">Contact</RouterLink>
                </div>

                <div class="nav-actions">
                    <div class="social-links">
                        <a href="https://github.com/christianolu" target="_blank" class="social-icon">
                            <Github :size="20" />
                        </a>
                        <a href="https://x.com/christianolu" target="_blank" class="social-icon">
                            <Twitter :size="20" />
                        </a>
                    </div>

                    <button @click="toggleMobileMenu" class="mobile-toggle" aria-label="Toggle menu">
                        <X v-if="mobileMenuOpen" :size="24" />
                        <Menu v-else :size="24" />
                    </button>
                </div>
            </nav>
        </header>

        <main>
            <RouterView v-slot="{ Component }">
                <transition name="page" mode="out-in">
                    <component :is="Component" />
                </transition>
            </RouterView>
        </main>

        <footer class="footer">
            <div class="container footer-grid">
                <div class="footer-brand">
                    <h3>Christian Olumide</h3>
                    <p>Building the future, one line at a time.</p>
                </div>
                <div class="footer-info">
                    <p>&copy; {{ new Date().getFullYear() }} • Ikotun, Lagos, Nigeria</p>
                </div>
            </div>
        </footer>
    </div>
</template>

<style scoped>
header {
    position: fixed;
    top: 0;
    width: 100%;
    z-index: 1000;
    padding: 1.5rem 0;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.nav-scrolled {
    padding: 1rem 0;
    background: rgba(3, 7, 18, 0.8);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
}

.logo-box {
    background: linear-gradient(135deg, #3b82f6, #06b6d4);
    color: white;
    padding: 8px 12px;
    border-radius: 12px;
    font-weight: 700;
    font-family: var(--font-heading);
    box-shadow: 0 0 20px rgba(59, 130, 246, 0.4);
}

.brand-name {
    color: white;
    font-weight: 700;
    font-size: 1.4rem;
    letter-spacing: -1px;
}

.nav-links {
    display: flex;
    gap: 2.5rem;
    background: rgba(255, 255, 255, 0.03);
    padding: 8px 24px;
    border-radius: 100px;
    border: 1px solid rgba(255, 255, 255, 0.05);
    transition: all 0.3s ease;
}

.nav-links a {
    color: var(--text-secondary);
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 500;
    transition: color 0.3s;
}

.nav-links a:hover,
.nav-links a.router-link-active {
    color: white;
    text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
}

.nav-actions {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.social-links {
    display: flex;
    gap: 1rem;
}

@media (max-width: 768px) {
    .social-links {
        display: none;
    }
}

.social-icon {
    color: var(--text-secondary);
    transition: all 0.3s;
}

.social-icon:hover {
    color: var(--accent-cyan);
    transform: translateY(-2px);
}

.mobile-toggle {
    display: none;
    background: transparent;
    color: white;
    border: none;
}

@media (max-width: 768px) {
    .mobile-toggle {
        display: block;
    }

    .nav-links {
        position: fixed;
        top: 80px;
        left: 2rem;
        right: 2rem;
        flex-direction: column;
        padding: 2rem;
        border-radius: 24px;
        background: rgba(15, 23, 42, 0.95);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(255, 255, 255, 0.1);
        transform: translateY(-20px);
        opacity: 0;
        pointer-events: none;
    }

    .nav-links.mobile-active {
        transform: translateY(0);
        opacity: 1;
        pointer-events: all;
    }
}

main {
    flex: 1;
}

.page-enter-active,
.page-leave-active {
    transition: opacity 0.3s, transform 0.3s;
}

.page-enter-from {
    opacity: 0;
    transform: translateY(10px);
}

.page-leave-to {
    opacity: 0;
    transform: translateY(-10px);
}

.footer {
    padding: 4rem 0;
    margin-top: 4rem;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.footer-grid {
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: var(--text-secondary);
}

.footer-brand h3 {
    color: white;
    margin-bottom: 0.5rem;
}

@media (max-width: 768px) {
    .footer-grid {
        flex-direction: column;
        text-align: center;
        gap: 2rem;
    }
}
</style>
