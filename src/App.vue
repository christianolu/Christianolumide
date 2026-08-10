<script setup>
import { RouterLink, RouterView, useRoute } from 'vue-router'
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { 
    Github, Twitter, Linkedin, Facebook, Menu, X, Clock, Sparkles, 
    Home, FileText, Send, ChevronRight, MapPin, ExternalLink
} from 'lucide-vue-next'

const route = useRoute()
const isScrolled = ref(false)
const mobileSidebarOpen = ref(false)
const lagosTime = ref('')
let timeInterval = null

const currentBreadcrumb = computed(() => {
    if (route.path === '/blog') return 'Blog & Articles'
    if (route.path === '/contact') return 'Contact Me'
    return 'Home'
})

const updateLagosTime = () => {
    const options = {
        timeZone: 'Africa/Lagos',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
        hour12: true
    }
    lagosTime.value = new Intl.DateTimeFormat([], options).format(new Date()) + ' WAT'
}

onMounted(() => {
    updateLagosTime()
    timeInterval = setInterval(updateLagosTime, 1000)

    const handleScroll = () => {
        isScrolled.value = window.scrollY > 40
    }
    window.addEventListener('scroll', handleScroll)

    onUnmounted(() => {
        if (timeInterval) clearInterval(timeInterval)
        window.removeEventListener('scroll', handleScroll)
    })
})

const toggleMobileSidebar = () => {
    mobileSidebarOpen.value = !mobileSidebarOpen.value
}
</script>

<template>
    <div id="app" class="light-mode-app">

        <!-- MOBILE BACKDROP OVERLAY (Closes sidebar when clicking outside) -->
        <transition name="fade">
            <div 
                v-if="mobileSidebarOpen" 
                class="sidebar-backdrop" 
                @click="mobileSidebarOpen = false"
                aria-label="Close navigation sidebar"
            ></div>
        </transition>

        <!-- SIDEBAR NAVIGATION (DESKTOP & MOBILE DRAWER) -->
        <aside class="sidebar-workspace" :class="{ 'mobile-open': mobileSidebarOpen }">
            <div class="sidebar-header">
                <RouterLink to="/" class="sidebar-brand" @click="mobileSidebarOpen = false">
                    <div class="brand-avatar">
                        <span>CO</span>
                    </div>
                    <div class="brand-meta">
                        <span class="brand-title">Christian Olumide</span>
                        <span class="brand-subtitle">Full-Stack Developer</span>
                    </div>
                </RouterLink>

                <div class="sidebar-status-chip">
                    <span class="status-dot-active"></span>
                    <span>Available for Work</span>
                </div>
            </div>

            <!-- Navigation Links -->
            <nav class="sidebar-nav">
                <div class="nav-section-label">NAVIGATION</div>
                <RouterLink to="/" class="sidebar-nav-item" @click="mobileSidebarOpen = false">
                    <Home :size="18" />
                    <span>Home</span>
                </RouterLink>
                <RouterLink to="/blog" class="sidebar-nav-item" @click="mobileSidebarOpen = false">
                    <FileText :size="18" />
                    <span>Blog & Articles</span>
                </RouterLink>
                <RouterLink to="/contact" class="sidebar-nav-item" @click="mobileSidebarOpen = false">
                    <Send :size="18" />
                    <span>Contact Me</span>
                </RouterLink>
            </nav>

            <!-- Sidebar Social Networks -->
            <div class="sidebar-footer">
                <div class="location-badge">
                    <MapPin :size="14" class="location-icon" />
                    <span>Ikotun, Lagos, Nigeria</span>
                </div>
                <div class="social-icons">
                    <a href="https://github.com/christianolu" target="_blank" aria-label="GitHub"><Github :size="16" /></a>
                    <a href="https://x.com/christianolu" target="_blank" aria-label="Twitter"><Twitter :size="16" /></a>
                    <a href="https://www.linkedin.com/in/christian-olumide-a9380795/" target="_blank" aria-label="LinkedIn"><Linkedin :size="16" /></a>
                    <a href="https://www.facebook.com/christianolumide" target="_blank" aria-label="Facebook"><Facebook :size="16" /></a>
                </div>
            </div>
        </aside>

        <!-- MAIN CONTENT WRAPPER -->
        <div class="workspace-main-wrapper">
            
            <!-- TOP HEADER BAR (OPTIMIZED FOR MOBILE) -->
            <header class="top-header" :class="{ 'header-scrolled': isScrolled }">
                <div class="top-header-inner">
                    <div class="header-left">
                        <button @click="toggleMobileSidebar" class="mobile-menu-toggle" aria-label="Toggle Navigation">
                            <X v-if="mobileSidebarOpen" :size="20" />
                            <Menu v-else :size="20" />
                        </button>

                        <!-- Mobile Header Brand Identity -->
                        <RouterLink to="/" class="mobile-brand-identity" @click="mobileSidebarOpen = false">
                            <div class="mobile-avatar">CO</div>
                            <span class="mobile-brand-name">Christian Olumide</span>
                        </RouterLink>
                        
                        <!-- Desktop Breadcrumb Path -->
                        <div class="breadcrumb-container">
                            <span class="breadcrumb-root">Portfolio</span>
                            <ChevronRight :size="14" class="breadcrumb-sep" />
                            <span class="breadcrumb-current">{{ currentBreadcrumb }}</span>
                        </div>
                    </div>

                    <div class="header-right">
                        <!-- Lagos Live Clock Widget -->
                        <div class="lagos-clock-widget">
                            <Clock :size="14" class="clock-icon" />
                            <span>{{ lagosTime }}</span>
                        </div>

                        <!-- CTA Button -->
                        <RouterLink to="/contact" class="btn-workstation-primary header-cta">
                            <Sparkles :size="15" />
                            <span>Contact Me</span>
                        </RouterLink>
                    </div>
                </div>
            </header>

            <!-- MAIN VIEW VIEWPORT -->
            <main class="main-content-viewport">
                <RouterView v-slot="{ Component }">
                    <transition name="page" mode="out-in">
                        <component :is="Component" />
                    </transition>
                </RouterView>
            </main>

            <!-- FOOTER -->
            <footer class="footer-dashboard">
                <div class="container">
                    <div class="footer-inner">
                        <div class="footer-left">
                            <span class="footer-brand-name">Christian Olumide</span>
                            <span class="footer-sep">•</span>
                            <span>Full-Stack Developer & Software Architect</span>
                        </div>

                        <div class="footer-right">
                            <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
                            <span class="footer-tech">Built with Vue 3 & Pure CSS</span>
                        </div>
                    </div>
                </div>
            </footer>
        </div>

    </div>
</template>

<style scoped>
.light-mode-app {
    display: flex;
    min-height: 100vh;
    background: var(--bg-workspace);
    position: relative;
}

/* MOBILE BACKDROP OVERLAY */
.sidebar-backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: rgba(15, 23, 42, 0.45);
    backdrop-filter: blur(4px);
    -webkit-backdrop-filter: blur(4px);
    z-index: 995;
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}

/* SIDEBAR (LIGHT MODE) */
.sidebar-workspace {
    width: 280px;
    background: #ffffff;
    border-right: 1px solid var(--border-card);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 1.75rem 1.25rem;
    position: fixed;
    top: 0;
    bottom: 0;
    left: 0;
    z-index: 1000;
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    box-shadow: 2px 0 10px rgba(0, 0, 0, 0.02);
}

.sidebar-header {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
}

.sidebar-brand {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
}

.brand-avatar {
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: linear-gradient(135deg, #d97706, #ea580c);
    color: white;
    font-family: var(--font-heading);
    font-weight: 800;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 15px rgba(217, 119, 6, 0.25);
}

.brand-meta {
    display: flex;
    flex-direction: column;
}

.brand-title {
    color: var(--text-main);
    font-family: var(--font-heading);
    font-weight: 800;
    font-size: 1.05rem;
    line-height: 1.2;
}

.brand-subtitle {
    color: #d97706;
    font-size: 0.775rem;
    font-family: var(--font-mono);
    font-weight: 600;
}

.sidebar-status-chip {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 12px;
    /* background: rgba(217, 119, 6, 0.08); */
    border: 1px solid rgba(217, 119, 6, 0.25);
    border-radius: 8px;
    font-size: 0.75rem;
    color: #d97706;
    font-weight: 600;
}

.sidebar-nav {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    margin: 2.5rem 0;
}

.nav-section-label {
    font-size: 0.725rem;
    color: var(--text-muted);
    font-family: var(--font-heading);
    font-weight: 700;
    letter-spacing: 1px;
    padding: 0 0.75rem 0.5rem;
}

.sidebar-nav-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 14px;
    border-radius: 10px;
    color: var(--text-secondary);
    text-decoration: none;
    font-weight: 600;
    font-size: 0.925rem;
    transition: all 0.25s ease;
}

.sidebar-nav-item:hover {
    color: var(--text-main);
    background: #f8fafc;
}

.sidebar-nav-item.router-link-exact-active {
    color: #d97706;
    background: rgba(217, 119, 6, 0.08);
    border: 1px solid rgba(217, 119, 6, 0.25);

    color: #ffffff;
    background: linear-gradient(to left, #d97706, #0f172a);
    background: linear-gradient(135deg, #d97706 0%, #ea580c 100%);
    border: 1px solid rgba(217, 119, 6, 0.25);

    font-weight: 700;
}

.sidebar-footer {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    padding-top: 1.25rem;
    border-top: 1px solid var(--border-card);
}

.location-badge {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 0.8rem;
    color: var(--text-muted);
    font-weight: 500;
}

.location-icon {
    color: #d97706;
}

.social-icons {
    display: flex;
    gap: 0.6rem;
}

.social-icons a {
    width: 34px;
    height: 34px;
    border-radius: 8px;
    background: #f8fafc;
    border: 1px solid var(--border-card);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-secondary);
    transition: all 0.25s ease;
}

.social-icons a:hover {
    color: white;
    background: #d97706;
    border-color: #d97706;
    transform: translateY(-2px);
}

/* MAIN WRAPPER */
.workspace-main-wrapper {
    flex: 1;
    margin-left: 280px;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

/* TOP HEADER (LIGHT MODE) */
.top-header {
    position: sticky;
    top: 0;
    z-index: 900;
    background: rgba(255, 255, 255, 0.92);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border-card);
    padding: 1rem 2rem;
    transition: all 0.3s ease;
}

.header-scrolled {
    padding: 0.75rem 2rem;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.top-header-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.header-left {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.mobile-menu-toggle {
    display: none;
    background: #f1f5f9;
    border: 1px solid var(--border-card);
    color: var(--text-main);
    width: 40px;
    height: 40px;
    border-radius: 10px;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background 0.2s ease;
}

.mobile-menu-toggle:hover {
    background: #e2e8f0;
}

.mobile-brand-identity {
    display: none;
    align-items: center;
    gap: 8px;
    text-decoration: none;
}

.mobile-avatar {
    width: 32px;
    height: 32px;
    border-radius: 8px;
    background: linear-gradient(135deg, #d97706, #ea580c);
    color: white;
    font-weight: 800;
    font-size: 0.85rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-heading);
}

.mobile-brand-name {
    color: var(--text-main);
    font-weight: 800;
    font-size: 0.95rem;
    font-family: var(--font-heading);
}

.breadcrumb-container {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.875rem;
    font-family: var(--font-heading);
}

.breadcrumb-root {
    color: var(--text-muted);
}

.breadcrumb-sep {
    color: var(--text-muted);
}

.breadcrumb-current {
    color: var(--text-main);
    font-weight: 700;
}

.header-right {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.lagos-clock-widget {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 6px 14px;
    background: #ffffff;
    border: 1px solid var(--border-card);
    border-radius: 100px;
    font-size: 0.775rem;
    font-family: var(--font-mono);
    color: var(--text-secondary);
    font-weight: 500;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
}

.clock-icon {
    color: #d97706;
}

.header-cta {
    padding: 0.5rem 1.25rem;
    font-size: 0.85rem;
}

/* MAIN VIEWPORT */
.main-content-viewport {
    flex: 1;
}

.page-enter-active,
.page-leave-active {
    transition: opacity 0.3s ease, transform 0.3s ease;
}

.page-enter-from {
    opacity: 0;
    transform: translateY(8px);
}

.page-leave-to {
    opacity: 0;
    transform: translateY(-8px);
}

/* FOOTER */
.footer-dashboard {
    margin-top: 4rem;
    padding: 2rem 0;
    background: #ffffff;
    border-top: 1px solid var(--border-card);
}

.footer-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.875rem;
    color: var(--text-secondary);
}

.footer-left {
    display: flex;
    align-items: center;
    gap: 8px;
}

.footer-brand-name {
    color: var(--text-main);
    font-weight: 700;
}

.footer-sep {
    color: var(--text-muted);
}

.footer-right {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.footer-tech {
    font-family: var(--font-mono);
    font-size: 0.775rem;
    color: #d97706;
    font-weight: 600;
}

/* MOBILE MEDIA QUERIES (OPTIMIZED FOR MOBILE) */
@media (max-width: 992px) {
    .sidebar-workspace {
        transform: translateX(-100%);
    }

    .sidebar-workspace.mobile-open {
        transform: translateX(0);
        box-shadow: 10px 0 40px rgba(0, 0, 0, 0.15);
    }

    .workspace-main-wrapper {
        margin-left: 0;
    }

    .mobile-menu-toggle {
        display: flex;
    }

    .mobile-brand-identity {
        display: flex;
    }

    .breadcrumb-container {
        display: none;
    }

    .top-header {
        padding: 0.75rem 1.25rem;
    }

    .header-scrolled {
        padding: 0.6rem 1.25rem;
    }

    .footer-inner {
        flex-direction: column;
        gap: 1rem;
        text-align: center;
    }
}

@media (max-width: 768px) {
    .footer-dashboard {
        margin-top: 3rem;
        padding: 2rem 1.25rem;
    }

    .footer-inner {
        flex-direction: column;
        align-items: center;
        gap: 1.25rem;
        text-align: center;
    }

    .footer-left {
        flex-direction: column;
        gap: 4px;
        align-items: center;
    }

    .footer-sep {
        display: none;
    }

    .footer-right {
        flex-direction: column;
        gap: 6px;
        align-items: center;
    }
}

@media (max-width: 640px) {
    .lagos-clock-widget {
        display: none;
    }

    .header-cta {
        padding: 0.45rem 0.9rem;
        font-size: 0.8rem;
    }

    .header-cta span {
        display: inline-block;
    }
}
</style>
