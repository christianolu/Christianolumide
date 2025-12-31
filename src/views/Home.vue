<script setup>
import { ArrowUpRight, Code, Terminal, Database, Palette, MapPin, Mail, Phone, Github, ExternalLink } from 'lucide-vue-next'
import { RouterLink } from 'vue-router'

const projects = [
    { 
        id: 1, 
        title: 'The FFG Store', 
        tags: ['Vue 3', 'Node.js', 'MySQL'], 
        desc: 'An ecommerce store for the FFG brand.',
        link: 'https://theffgstore.com',
        code: ''
    },
    { 
        id: 2, 
        title: 'Larrybade Logistics', 
        tags: ['Vue 3', 'Node.js', 'MySQL'], 
        desc: 'International And Local Cargo Shipping',
        link: 'https://larrybadelogistics.com',
        code: ''
    },
    { 
        id: 3, 
        title: 'Commodities Tracker', 
        tags: ['Vue 3', 'Node.js', 'PHP', 'Python', 'MySQL'], 
        desc: 'Stay Ahead with Real-Time Commodity Prices',
        link: 'https://commodities-tracker.com',
        code: ''
    },
    { 
        id: 5, 
        title: 'Crypto Track', 
        tags: ['Vue 3', 'Node.js', 'Python', 'MySQL'], 
        desc: 'Track Crypto Prices and Trends',
        link: 'https://cryptotrack.pro',
        code: ''
    },
    { 
        id: 4, 
        title: 'LarryBade Express', 
        tags: ['Vue 3', 'Node.js', 'MySQL'], 
        desc: 'An advance marketplace (Coming Soon)',
        link: 'https://larrybadeexpress.com',
        code: ''
    },
    { 
        id: 6, 
        title: 'Ikotun Connect', 
        tags: ['Vue 3'], 
        desc: 'Ikotun Connect landing page', 
        link: 'https://ikotunconnect.com/',
        code: ''
    },
    { 
        id: 7, 
        title: 'Abichem Ventures', 
        tags: ['Wordpress', 'PHP', 'MySQL'], 
        desc: 'Fashion and Lifestyle Store',
        link: 'https://abichemventures.com/',
        code: ''
    },
    { 
        id: 8, 
        title: '5 Point Hotel', 
        tags: ['Wordpress', 'PHP', 'MySQL'], 
        desc: '5 Point Hotel landing page and online booking system',
        link: 'https://5pointhotel.com/',
        code: ''
    }
]
</script>

<template>
    <div class="home">
        <!-- HERO SECTION -->
        <section class="hero-section">
            <div class="container">
                <div class="hero-content">
                    <div class="badge">Available for projects</div>
                    <h1 class="hero-title">
                        Christian <span class="gradient-text">Olumide</span>
                    </h1>
                    <p class="hero-subtitle">
                        Crafting digital experiences at the intersection of <br class="hidden-mobile" />
                        <span>Design</span> & <span>Advanced Engineering</span>.
                    </p>
                    <div class="hero-actions">
                        <a href="#projects" class="btn-main">View Projects</a>
                        <RouterLink to="/contact" class="btn-outline">Let's Talk</RouterLink>
                    </div>
                    <div class="hero-meta">
                        <div class="meta-item">
                            <MapPin :size="16" />
                            <span>Ikotun, Lagos</span>
                        </div>
                        <div class="meta-item">
                            <div class="status-dot"></div>
                            <span>Status: Active</span>
                        </div>
                    </div>
                </div>
            </div>
            <div class="hero-glow"></div>
        </section>

        <!-- EXPERTISE SECTION -->
        <section class="section">
            <div class="container">
                <h2 class="section-label">01 // Expertise</h2>
                <div class="expertise-grid">
                    <div class="expertise-card glass-card">
                        <div class="card-icon"><Code :size="32" /></div>
                        <h3>Frontend.</h3>
                        <p>HTML, Vue.js, advanced CSS animations and scalable layout architecture.</p>
                    </div>
                    <div class="expertise-card glass-card">
                        <div class="card-icon">
                            <Terminal :size="32" />
                        </div>
                        <h3>Backend.</h3>
                        <p>Node.js, Python, building secure and fast distributed API architectures.</p>
                    </div>
                    <div class="expertise-card glass-card">
                        <div class="card-icon">
                            <Database :size="32" />
                        </div>
                        <h3>Systems.</h3>
                        <p>MySQL, MongoDB, and efficient data modeling for high-traffic modern apps.</p>
                    </div>
                    <div class="expertise-card glass-card">
                        <div class="card-icon">
                            <Palette :size="32" />
                        </div>
                        <h3>Design.</h3>
                        <p>Photoshop, Corel Draw, and UI/UX prototyping.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- PROJECTS SECTION -->
        <section class="section" id="projects">
            <div class="container">
                <h2 class="section-label">02 // Selected Works</h2>
                <div class="project-grid">
                    <div v-for="p in projects" :key="p.id" class="project-card glass-card">
                        <div class="p-header">
                            <span class="p-num">{{ String(p.id).padStart(2, '0') }}</span>

                            <a :href="p.link" class="p-link" target="_blank">
                                <ArrowUpRight :size="20" class="p-arrow" />
                            </a>
                        </div>
                        <div class="p-content">
                            <a :href="p.link" target="_blank">
                                <h3>{{ p.title }}</h3>
                            </a>
                            <p>{{ p.desc }}</p>
                            <div class="p-tags">
                                <span v-for="t in p.tags" :key="t">{{ t }}</span>
                            </div>
                        </div>
                        <div class="p-links">
                            <a :href="p.link" class="p-link" target="_blank">
                                <ExternalLink :size="16" /><span>View Website</span>
                            </a>
                            <a v-if="p.code" :href="p.code" class="p-link" target="_blank">
                                <Github :size="16" /><span>Code</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ABOUT SECTION -->
        <section class="section">
            <div class="container">
                <h2 class="section-label">03 // The Developer</h2>
                <div class="about-grid">
                    <div class="about-text">
                        <p class="lead">
                            I’m Christian Olumide, a full-stack developer and community builder based in Lagos, Nigeria.
                        </p>
                        <p>
                            I specialize in building scalable web applications, managing online communities, and turning
                            complex ideas
                            into elegant, user-focused digital solutions. Beyond coding, I leverage technology to
                            empower businesses
                            and local communities.
                        </p>
                        <div class="contact-strip">
                            <a href="mailto:christianolumide04@gmail.com" class="contact-item">
                                <Mail :size="20" />
                                <span>christianolumide04@gmail.com</span>
                            </a>
                            <a href="tel:09046552650" class="contact-item">
                                <Phone :size="20" />
                                <span>09046552650</span>
                            </a>
                        </div>
                    </div>
                    <div class="about-stats glass-card">
                        <div class="stat-item">
                            <span class="stat-num">Advanced</span>
                            <span class="stat-label">Proficiency Level</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-num">10+</span>
                            <span class="stat-label">Active Projects</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-num">5+</span>
                            <span class="stat-label">Core Tech Stack</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
</template>

<style scoped>
.hero-section {
    padding-top: 15rem;
    padding-bottom: 10rem;
    position: relative;
    overflow: hidden;
}

.hero-glow {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 100%;
    height: 100%;
    background: radial-gradient(circle, rgba(59, 130, 246, 0.1) 0%, transparent 70%);
    z-index: -1;
    pointer-events: none;
}

.badge {
    display: inline-block;
    padding: 6px 16px;
    background: rgba(59, 130, 246, 0.1);
    color: var(--accent-cyan);
    border-radius: 100px;
    border: 1px solid rgba(59, 130, 246, 0.2);
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    letter-spacing: 1px;
}

.hero-title {
    font-size: clamp(3.5rem, 10vw, 7rem);
    line-height: 1.2;
    letter-spacing: -4px;
    margin-bottom: 2rem;
    font-weight: 700;
}

.gradient-text {
    background: linear-gradient(to right, #3b82f6, #06b6d4, #8b5cf6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    display: inline-block;
}

.hero-subtitle {
    font-size: 1.5rem;
    color: var(--text-secondary);
    max-width: 700px;
    margin-bottom: 3.5rem;
    line-height: 1.4;
}

.hero-subtitle span {
    color: white;
    font-weight: 600;
}

.hero-actions {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 4rem;
}

.btn-main {
    padding: 1.1rem 2.5rem;
    background: white;
    color: black;
    border-radius: 12px;
    font-weight: 700;
    text-decoration: none;
    transition: all 0.3s cubic-bezier(0.23, 1, 0.32, 1);
    display: inline-block;
}

.btn-main:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px rgba(255, 255, 255, 0.2);
}

.btn-outline {
    padding: 1.1rem 2.5rem;
    background: transparent;
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    font-weight: 700;
    text-decoration: none;
    transition: all 0.3s cubic-bezier(0.23, 1, 0.32, 1);
    display: inline-block;
}

.btn-outline:hover {
    background: rgba(255, 255, 255, 0.05);
    border-color: white;
}

.hero-meta {
    display: flex;
    gap: 2.5rem;
    color: var(--text-secondary);
}

.meta-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.9rem;
}

.status-dot {
    width: 8px;
    height: 8px;
    background: #22c55e;
    border-radius: 50%;
    box-shadow: 0 0 10px #22c55e;
}

/* SECTION COMMON */
.section {
    padding: 10rem 0;
}

.section-label {
    font-size: 0.9rem;
    color: var(--accent-cyan);
    text-transform: uppercase;
    letter-spacing: 4px;
    margin-bottom: 4rem;
    font-weight: 600;
}

/* EXPERTISE */
.expertise-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
}

.expertise-card {
    padding: 3.5rem 2.5rem;
    transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
}

.expertise-card:hover {
    transform: translateY(-10px);
    background: rgba(59, 130, 246, 0.05);
    border-color: rgba(59, 130, 246, 0.3);
}

.card-icon {
    margin-bottom: 2rem;
    color: var(--primary-glow);
}

.expertise-card h3 {
    font-size: 1.75rem;
    margin-bottom: 1rem;
    color: white;
}

.expertise-card p {
    color: var(--text-secondary);
    font-size: 1.05rem;
}

/* PROJECTS */
.project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 2.5rem;
}

.project-card {
    height: 420px;
    padding: 3rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    transition: all 0.5s cubic-bezier(0.23, 1, 0.32, 1);
    position: relative;
    overflow: hidden;
}

.project-card::after {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, transparent, rgba(59, 130, 246, 0.05));
    opacity: 0;
    transition: opacity 0.5s;
}

.project-card:hover {
    transform: scale(1.02);
    border-color: var(--primary-glow);
}

.project-card:hover::after {
    opacity: 1;
}

.p-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 1;
}

.p-num {
    font-family: var(--font-heading);
    font-size: 0.9rem;
    color: var(--text-secondary);
}

.p-arrow {
    color: var(--text-secondary);
    transition: transform 0.3s;
}

.project-card:hover .p-arrow {
    transform: translate(4px, -4px);
    color: white;
}

.p-content {
    z-index: 1;
}

.p-content a {
    text-decoration: none;
    color: white;
}

.p-content h3 {
    font-size: 2.2rem;
    margin-bottom: 1.2rem;
    font-weight: 700;
    letter-spacing: -1px;
    line-height: 1.2;
}

.p-content p {
    color: var(--text-secondary);
    font-size: 1rem;
    line-height: 1.5;
}

.p-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 1.5rem;
}

.p-tags span {
    font-size: 0.75rem;
    padding: 4px 12px;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 100px;
    color: var(--text-secondary);
    border: 1px solid rgba(255, 255, 255, 0.05);
}

.p-links {
    display: flex;
    gap: 1.5rem;
    margin-top: 2rem;
    z-index: 1;
}

.p-link {
    display: flex;
    align-items: center;
    gap: 6px;
    color: var(--accent-cyan);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 600;
    opacity: 0.7;
    transition: opacity 0.3s;
}

.p-link:hover {
    opacity: 1;
}

/* ABOUT */
.about-grid {
    display: grid;
    grid-template-columns: 1.5fr 1fr;
    gap: 4rem;
    align-items: center;
}

.about-text .lead {
    font-size: 1.75rem;
    color: white;
    line-height: 1.4;
    margin-bottom: 2rem;
    font-weight: 600;
}

.about-text p:not(.lead) {
    font-size: 1.1rem;
    color: var(--text-secondary);
    line-height: 1.8;
    margin-bottom: 2.5rem;
}

.contact-strip {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
}

.contact-item {
    display: flex;
    align-items: center;
    gap: 12px;
    color: white;
    text-decoration: none;
    font-size: 1rem;
    transition: color 0.3s;
}

.contact-item:hover {
    color: var(--accent-cyan);
}

.about-stats {
    padding: 3rem;
    display: grid;
    gap: 2.5rem;
}

.stat-item {
    display: flex;
    flex-direction: column;
}

.stat-num {
    font-family: var(--font-heading);
    font-size: 2.5rem;
    font-weight: 700;
    color: white;
    line-height: 1;
}

.stat-label {
    font-size: 0.9rem;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-top: 0.5rem;
}

/* MOBILE RESPONSIVENESS */
@media (max-width: 768px) {
    .hero-section {
        padding-top: 10rem;
        padding-bottom: 6rem;
    }

    .hero-actions {
        flex-direction: column;
    }

    .hero-meta {
        flex-direction: column;
        gap: 1.2rem;
    }

    .about-grid {
        grid-template-columns: 1fr;
        gap: 3rem;
    }

    .hidden-mobile {
        display: none;
    }
}
</style>
