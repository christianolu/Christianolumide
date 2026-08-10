<script setup>
import { ref, computed } from 'vue'
import { 
    ArrowUpRight, Code, Terminal, Database, Palette, MapPin, Mail, Phone, 
    Github, ExternalLink, Layers, Sparkles, CheckCircle2, ShieldCheck, Cpu, 
    ArrowRight, X, Eye, Laptop, Globe, Zap, Check, Activity, Layers3, Flame, Image as ImageIcon
} from 'lucide-vue-next'
import { RouterLink } from 'vue-router'

// Filter state for Projects
const activeProjectFilter = ref('All')

// Active selected project for slide drawer
const selectedProject = ref(null)

const projects = [
    { 
        id: 1, 
        title: 'Oyehub', 
        category: 'E-Commerce',
        status: 'Live App & Web',
        image: '/images/oyehub.jpg',
        tags: ['Vue 3', 'Node.js', 'Mobile App', 'Play Store', 'App Store'], 
        desc: 'Online marketplace platform available on web, Google Play Store, and Apple App Store.',
        longDesc: 'Oyehub (oyehub.com) is an online marketplace ecosystem connecting buyers and sellers with cross-platform mobile apps on the Google Play Store and Apple App Store.',
        link: 'https://oyehub.com',
        highlights: ['Play Store & App Store Apps', 'Multi-Vendor Marketplace', 'Secure Checkout & Payments', 'Real-Time Order Tracking']
    },
    { 
        id: 2, 
        title: 'Bigg Landlord', 
        category: 'Web Apps',
        status: 'Live Website',
        image: '/images/bigglandlord.jpg',
        tags: ['Vue 3', 'Node.js', 'Real Estate', 'Property Management'], 
        desc: 'Real estate and property platform for listing properties, managing rentals, and handling tenant inquiries.',
        longDesc: 'Bigg Landlord (bigglandlord.com) is a real estate web application enabling property managers and landlords to showcase rental listings, process tenant inquiries, and manage property portfolios.',
        link: 'https://bigglandlord.com',
        highlights: ['Property Listing Engine', 'Tenant & Landlord Portal', 'Advanced Search & Filters', 'Direct Booking Inquiries']
    },
    { 
        id: 3, 
        title: 'Fixy', 
        category: 'Full Stack',
        status: 'Live App & Web',
        image: '/images/fixy.jpg',
        tags: ['Vue 3', 'Node.js', 'Service Providers', 'On-Demand'], 
        desc: 'On-demand service provider app connecting verified artisans and technicians with clients.',
        longDesc: 'Fixy (joinfixy.com) is an on-demand service provider application that connects verified artisans, mechanics, plumbers, and handymen directly with clients.',
        link: 'https://joinfixy.com',
        highlights: ['Instant Provider Matching', 'Verified Service Profiles', 'In-App Booking & Quotes', 'Customer Rating System']
    },
    { 
        id: 4, 
        title: 'Larrybade Logistics', 
        category: 'Logistics',
        status: 'Live Website',
        image: '/images/larrybadelogistics.jpg',
        tags: ['Vue 3', 'Node.js', 'MySQL', 'Cargo Tracking'], 
        desc: 'International and local cargo shipping platform with real-time shipment tracking and freight quote calculators.',
        longDesc: 'Larrybade Logistics streamlines air and sea cargo operations between continents. Customers can generate instant shipping quotes, track multi-leg shipment statuses, and manage documentation online.',
        link: 'https://larrybadelogistics.com',
        highlights: ['Real-Time Cargo Tracking Engine', 'Instant Quote Calculator', 'Multi-Currency Support', 'Customer Account Portal']
    },
    { 
        id: 5, 
        title: 'LarryBade Express', 
        category: 'E-Commerce',
        status: 'In Progress',
        image: '/images/larrybadeexpress.jpg',
        tags: ['Vue 3', 'Node.js', 'MySQL', 'Marketplace'], 
        desc: 'Next-generation online marketplace connecting vendors and shoppers across West Africa.',
        longDesc: 'LarryBade Express expands local commerce with multi-vendor storefronts, vendor payouts, dispatch workflows, and customer reviews.',
        link: 'https://larrybadeexpress.com',
        highlights: ['Multi-Vendor Architecture', 'Escrow Payment Workflow', 'Integrated Order Dispatch', 'Vendor Management Dashboard']
    },
    { 
        id: 6, 
        title: 'Ikotun Connect', 
        category: 'Community',
        status: 'Live Website',
        image: '/images/ikotunconnect.jpg',
        tags: ['Vue 3', 'CSS3', 'Community Hub'], 
        desc: 'Digital portal and community directory empowering local businesses and civic initiatives in Ikotun, Lagos.',
        longDesc: 'Ikotun Connect serves as a digital bridge for business listings, community announcements, event calendars, and municipal updates in Ikotun, Lagos.',
        link: 'https://ikotunconnect.com/',
        highlights: ['Local Business Directory', 'Community Event Calendar', 'Fast Mobile Experience', 'Civic Announcements']
    },
    { 
        id: 7, 
        title: '5 Point Hotel', 
        category: 'WordPress',
        status: 'Live Website',
        image: '/images/5pointhotel.jpg',
        tags: ['WordPress', 'PHP', 'Booking Engine', 'MySQL'], 
        desc: 'Hospitality website featuring virtual room tours, amenity highlights, and online booking system.',
        longDesc: '5 Point Hotel features an interactive online reservation engine allowing guests to check room availability and book rooms directly.',
        link: 'https://5pointhotel.com/',
        highlights: ['Direct Room Booking System', 'High-Res Photo Galleries', 'Mobile Booking Optimization', 'Customer Feedback Hub']
    },

    // HIDDEN PROJECTS (Easily bring back anytime by setting hidden: false)
    { 
        id: 101, 
        hidden: true,
        title: 'The FFG Store', 
        category: 'E-Commerce',
        status: 'Live Website',
        tags: ['Vue 3', 'Node.js', 'MySQL', 'Payment API'], 
        desc: 'A full-featured e-commerce platform for the FFG fashion brand with custom inventory management and checkout.',
        longDesc: 'The FFG Store is a modern digital storefront built from the ground up to handle fast page loading, stock synchronization, admin order management, and secure online payments.',
        link: 'https://theffgstore.com',
        highlights: ['Custom Cart & Checkout System', 'Real-Time Inventory Management', 'Responsive Mobile-First UI', 'Secure Payment Gateway Integration']
    },
    { 
        id: 102, 
        hidden: true,
        title: 'Commodities Tracker', 
        category: 'Web Apps',
        status: 'Live Website',
        tags: ['Vue 3', 'Node.js', 'PHP', 'Python', 'MySQL'], 
        desc: 'Real-time financial dashboard tracking global commodity prices, market fluctuations, and data trends.',
        longDesc: 'Commodities Tracker aggregates data feeds across global markets to deliver real-time prices on agricultural, energy, and metals commodities with interactive charts.',
        link: 'https://commodities-tracker.com',
        highlights: ['Real-Time Market Price Feeds', 'Interactive Data Charts', 'Automated Price Trend Alerts', 'High Performance Caching']
    },
    { 
        id: 103, 
        hidden: true,
        title: 'Crypto Track Pro', 
        category: 'Web Apps',
        status: 'Live Website',
        tags: ['Vue 3', 'Node.js', 'Python', 'Crypto API'], 
        desc: 'Live cryptocurrency analytics app tracking price shifts, market volume spikes, and token metrics.',
        longDesc: 'Crypto Track Pro is a fast crypto analytics portal that visualizes market capitalization, 24-hour liquidity trends, top gainers, and portfolio tracking tools.',
        link: 'https://cryptotrack.pro',
        highlights: ['Live WebSockets Feed', 'Portfolio Watchlist', 'Market Trend Indicators', 'Interactive Dashboard']
    },
    { 
        id: 104, 
        hidden: true,
        title: 'Abichem Ventures', 
        category: 'WordPress',
        status: 'Live Website',
        tags: ['WordPress', 'PHP', 'WooCommerce', 'MySQL'], 
        desc: 'E-commerce platform and online catalog for fashion and lifestyle merchandise.',
        longDesc: 'Abichem Ventures is a customized WooCommerce implementation built for fast product browsing and mobile checkout.',
        link: 'https://abichemventures.com/',
        highlights: ['Custom WooCommerce Theme', 'Fast Mobile Checkout Flow', 'Inventory Management', 'SEO Optimized']
    }
]

const projectCategories = ['All', 'Full Stack', 'E-Commerce', 'Logistics', 'Web Apps', 'WordPress']

const filteredProjects = computed(() => {
    const visibleProjects = projects.filter(p => !p.hidden)
    if (activeProjectFilter.value === 'All') return visibleProjects
    if (activeProjectFilter.value === 'Full Stack') {
        return visibleProjects.filter(p => p.tags.includes('Vue 3') || p.category === 'Full Stack')
    }
    return visibleProjects.filter(p => p.category === activeProjectFilter.value)
})

// Tech Stack Filter
const activeTechTab = ref('All')

const techSkills = [
    { name: 'Vue.js 3 / Composition API', category: 'Frontend', level: '95%', icon: Code, desc: 'Reactive state architecture, Pinia, Vue Router.' },
    { name: 'JavaScript (ES6+) / HTML5 / CSS3', category: 'Frontend', level: '98%', icon: Laptop, desc: 'Modern web standards, responsive flex/grid layouts.' },
    { name: 'Node.js / Express.js', category: 'Backend', level: '90%', icon: Terminal, desc: 'REST APIs, authentication middleware, microservices.' },
    { name: 'Python', category: 'Backend', level: '85%', icon: Cpu, desc: 'Data processing scripts, web scraping, backend utilities.' },
    { name: 'PHP', category: 'Backend', level: '85%', icon: Layers, desc: 'Server-side logic, custom WooCommerce plugins, CMS integrations.' },
    { name: 'MySQL & Database Modeling', category: 'Databases', level: '92%', icon: Database, desc: 'Relational data schemas, query optimization, indexing.' },
    { name: 'MongoDB / NoSQL', category: 'Databases', level: '88%', icon: Database, desc: 'Document databases, aggregation pipelines, scalable stores.' },
    { name: 'WordPress & WooCommerce', category: 'CMS', level: '90%', icon: Globe, desc: 'Custom themes, payment gateway extensions, speed optimization.' },
    { name: 'Photoshop & Corel Draw', category: 'Design', level: '90%', icon: Palette, desc: 'UI prototyping, graphics design, digital branding assets.' }
]

const filteredTechSkills = computed(() => {
    if (activeTechTab.value === 'All') return techSkills
    return techSkills.filter(s => s.category === activeTechTab.value)
})

const openProjectModal = (project) => {
    selectedProject.value = project
}

const closeProjectModal = () => {
    selectedProject.value = null
}
</script>

<template>
    <div class="home-dashboard-page">
        <div class="container">

            <!-- 1ST: HERO SECTION -->
            <section class="hero-workstation dashboard-card">
                <div class="hero-content-inner">
                    <div class="hero-availability-pill">
                        <span class="status-dot-active"></span>
                        <span>Available for Projects & Engineering Roles</span>
                    </div>

                    <h1 class="hero-title">
                        Christian <span class="gradient-text">Olumide</span>
                    </h1>

                    <h2 class="hero-role-title">
                        Full-Stack Developer & Software Architect
                    </h2>

                    <p class="hero-description">
                        Building scalable web applications, freight logistics platforms, and custom e-commerce systems 
                        with Vue 3, Node.js, Python, and modern database architecture.
                    </p>

                    <div class="hero-actions-row">
                        <a href="#projects" class="btn-workstation-primary">
                            <span>Explore Selected Works</span>
                            <ArrowRight :size="16" />
                        </a>
                        <RouterLink to="/contact" class="btn-workstation-secondary">
                            <span>Contact Me</span>
                        </RouterLink>
                    </div>
                </div>
            </section>

            <!-- 2ND: KPI METRICS GRID (MOVED UNDER HERO) -->
            <div class="kpi-metrics-grid">
                <div class="kpi-card dashboard-card">
                    <div class="kpi-icon-box blue"><Layers3 :size="20" /></div>
                    <div class="kpi-content">
                        <span class="kpi-value">10+</span>
                        <span class="kpi-label">Live Projects Delivered</span>
                    </div>
                </div>
                <div class="kpi-card dashboard-card">
                    <div class="kpi-icon-box cyan"><Cpu :size="20" /></div>
                    <div class="kpi-content">
                        <span class="kpi-value">5+</span>
                        <span class="kpi-label">Tech Stack Domains</span>
                    </div>
                </div>
                <div class="kpi-card dashboard-card">
                    <div class="kpi-icon-box emerald"><Flame :size="20" /></div>
                    <div class="kpi-content">
                        <span class="kpi-value">100%</span>
                        <span class="kpi-label">Client Satisfaction</span>
                    </div>
                </div>
                <div class="kpi-card dashboard-card">
                    <div class="kpi-icon-box violet"><MapPin :size="20" /></div>
                    <div class="kpi-content">
                        <span class="kpi-value">Ikotun, Lagos</span>
                        <span class="kpi-label">Nigeria (WAT / GMT+1)</span>
                    </div>
                </div>
            </div>

            <!-- 3RD: FEATURED PROJECTS SECTION -->
            <section class="section-workspace" id="projects">
                <div class="section-header-bar">
                    <div>
                        <span class="section-tag">// SELECTED WORKS</span>
                        <h2 class="section-title">Featured <span class="gradient-text">Projects & Applications</span></h2>
                    </div>

                    <!-- Category Filter Tabs -->
                    <div class="filter-pills-row">
                        <button 
                            v-for="cat in projectCategories" 
                            :key="cat" 
                            @click="activeProjectFilter = cat" 
                            :class="['filter-pill-btn', { active: activeProjectFilter === cat }]"
                        >
                            {{ cat }}
                        </button>
                    </div>
                </div>

                <!-- Projects Grid -->
                <div class="projects-grid">
                    <div v-for="p in filteredProjects" :key="p.id" class="project-workstation-card dashboard-card">
                        <div class="card-top-bar">
                            <span class="p-status-chip">{{ p.status }}</span>
                            <span class="p-id-badge">Project #0{{ p.id }}</span>
                        </div>

                        <!-- Screenshot Image Space -->
                        <div class="project-image-space" @click="openProjectModal(p)" title="Click to view details & screenshot">
                            <img v-if="p.image" :src="p.image" :alt="p.title + ' Screenshot'" class="project-screenshot-img" />
                            <div v-else class="image-placeholder-box">
                                <div class="placeholder-icon"><ImageIcon :size="22" /></div>
                                <span>Screenshot Image Space</span>
                            </div>
                            <div class="image-overlay-badge">
                                <Eye :size="13" />
                                <span>Preview</span>
                            </div>
                        </div>

                        <div class="card-body-content">
                            <span class="p-cat-label">{{ p.category }}</span>
                            <h3 class="p-title">{{ p.title }}</h3>
                            <p class="p-summary">{{ p.desc }}</p>

                            <div class="p-tags-row">
                                <span v-for="t in p.tags" :key="t" class="p-tag-chip">{{ t }}</span>
                            </div>
                        </div>

                        <div class="card-actions-row">
                            <a :href="p.link" target="_blank" class="card-action-btn primary" title="Visit Live Site">
                                <span>Visit Site</span>
                                <ArrowUpRight :size="15" />
                            </a>
                            <button @click="openProjectModal(p)" class="card-action-btn secondary" title="View Project Details">
                                <Eye :size="15" />
                                <span>View Details</span>
                            </button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SLIDE-OVER PROJECT DETAILS DRAWER -->
            <transition name="modal">
                <div v-if="selectedProject" class="modal-overlay" @click.self="closeProjectModal">
                    <div class="drawer-modal dashboard-card">
                        <div class="drawer-header">
                            <div>
                                <span class="drawer-cat-badge">{{ selectedProject.category }}</span>
                                <h2>{{ selectedProject.title }}</h2>
                            </div>
                            <button class="drawer-close-btn" @click="closeProjectModal" aria-label="Close details">
                                <X :size="20" />
                            </button>
                        </div>

                        <!-- Drawer Project Screenshot Space -->
                        <div class="drawer-image-space" v-if="selectedProject.image">
                            <a :href="selectedProject.image" target="_blank" title="Click to view image">
                                <img :src="selectedProject.image" :alt="selectedProject.title + ' Screenshot'" class="drawer-screenshot-img" />
                            </a>
                        </div>
                        <div v-else class="drawer-image-space placeholder">
                            <div class="image-placeholder-box">
                                <div class="placeholder-icon"><ImageIcon :size="24" /></div>
                                <span>No Screenshot Available</span>
                            </div>
                        </div>

                        <p class="drawer-long-desc">{{ selectedProject.longDesc }}</p>

                        <div class="drawer-section">
                            <h4>Key Features & Highlights</h4>
                            <ul class="highlights-list">
                                <li v-for="h in selectedProject.highlights" :key="h">
                                    <CheckCircle2 :size="16" class="check-icon" />
                                    <span>{{ h }}</span>
                                </li>
                            </ul>
                        </div>

                        <div class="drawer-section">
                            <h4>Technologies Used</h4>
                            <div class="drawer-tags-row">
                                <span v-for="t in selectedProject.tags" :key="t" class="drawer-tag">{{ t }}</span>
                            </div>
                        </div>

                        <div class="drawer-footer">
                            <a :href="selectedProject.link" target="_blank" class="btn-workstation-primary">
                                <span>Visit Live Website</span>
                                <ExternalLink :size="16" />
                            </a>
                            <button @click="closeProjectModal" class="btn-workstation-secondary">Close Details</button>
                        </div>
                    </div>
                </div>
            </transition>

            <!-- 4TH: TECHNICAL CAPABILITIES SECTION -->
            <section class="section-workspace" id="skills">
                <div class="section-header-bar">
                    <div>
                        <span class="section-tag">// EXPERTISE</span>
                        <h2 class="section-title">Skills & <span class="gradient-text">Technical Capabilities</span></h2>
                    </div>

                    <div class="filter-pills-row">
                        <button 
                            v-for="cat in ['All', 'Frontend', 'Backend', 'Databases', 'CMS', 'Design']" 
                            :key="cat" 
                            @click="activeTechTab = cat" 
                            :class="['filter-pill-btn', { active: activeTechTab === cat }]"
                        >
                            {{ cat }}
                        </button>
                    </div>
                </div>

                <div class="tech-stack-grid">
                    <div v-for="skill in filteredTechSkills" :key="skill.name" class="tech-card dashboard-card">
                        <div class="tech-card-header">
                            <div class="tech-icon-wrapper">
                                <component :is="skill.icon" :size="22" />
                            </div>
                            <span class="tech-level-pill">{{ skill.level }}</span>
                        </div>
                        <h3 class="tech-name">{{ skill.name }}</h3>
                        <p class="tech-desc">{{ skill.desc }}</p>
                        <div class="skill-progress-bar">
                            <div class="progress-fill" :style="{ width: skill.level }"></div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 5TH: ABOUT ME & MILESTONES -->
            <section class="section-workspace">
                <div class="activity-grid">
                    <div class="activity-info">
                        <span class="section-tag">// ABOUT THE DEVELOPER</span>
                        <h2 class="section-title">Engineering in <span class="gradient-text">Lagos, Nigeria</span></h2>
                        <p class="activity-lead">
                            Dedicated to building fast, scalable web systems while supporting local business growth.
                        </p>
                        <p class="activity-body">
                            My work focuses on full-stack web development with real-world impact. Whether building secure e-commerce systems for merchants, real-time market data platforms, or freight logistics software, I design software that delivers speed, security, and exceptional user experiences.
                        </p>
                        <div class="activity-badges-row">
                            <div class="act-badge">
                                <ShieldCheck :size="20" class="act-icon" />
                                <div>
                                    <strong>Clean Code Quality</strong>
                                    <p>Maintainable, modular & secure</p>
                                </div>
                            </div>
                            <div class="act-badge">
                                <Zap :size="20" class="act-icon" />
                                <div>
                                    <strong>Fast Execution</strong>
                                    <p>Focused on real business results</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="activity-card-container dashboard-card">
                        <h3 class="activity-card-title">Core Milestones</h3>
                        <div class="activity-list">
                            <div class="activity-item">
                                <div class="act-dot blue"></div>
                                <div>
                                    <h4>Full-Stack Web Engineering</h4>
                                    <p>Developing responsive single-page web applications using Vue 3 and Node.js REST API services.</p>
                                </div>
                            </div>
                            <div class="activity-item">
                                <div class="act-dot cyan"></div>
                                <div>
                                    <h4>Database & Systems Architecture</h4>
                                    <p>Designing optimized relational schemas (MySQL) and freight cargo tracking engines.</p>
                                </div>
                            </div>
                            <div class="activity-item">
                                <div class="act-dot emerald"></div>
                                <div>
                                    <h4>Community & Digital Leadership</h4>
                                    <p>Empowering local business owners in Ikotun and Lagos with modern digital platforms.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 6TH: CALL TO ACTION BANNER -->
            <section class="cta-section">
                <div class="cta-banner-card dashboard-card">
                    <div class="cta-text-content">
                        <h2>Have a project you'd like to bring to life?</h2>
                        <p>Let's collaborate to build a fast, scalable, and beautifully designed digital solution.</p>
                    </div>
                    <RouterLink to="/contact" class="btn-workstation-primary">
                        <span>Get In Touch</span>
                        <ArrowRight :size="16" />
                    </RouterLink>
                </div>
            </section>

        </div>
    </div>
</template>

<style scoped>
.home-dashboard-page {
    padding: 2.5rem 0 6rem;
}

/* HERO WORKSTATION (DARK BACKGROUND) */
.hero-workstation {
    padding: 4rem 3.5rem;
    margin-bottom: 2.5rem;
    background: #0f172a;
    border: 1px solid rgba(255, 255, 255, 0.1);
    color: #ffffff;
}

.hero-content-inner {
    max-width: 850px;
}

.hero-availability-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 16px;
    background: rgba(16, 185, 129, 0.15);
    border: 1px solid rgba(52, 211, 153, 0.3);
    border-radius: 100px;
    font-size: 0.8rem;
    font-weight: 600;
    color: #34d399;
    font-family: var(--font-body);
    margin-bottom: 1.5rem;
}

.hero-title {
    font-size: clamp(3.2rem, 6vw, 4.8rem);
    font-weight: 900;
    line-height: 1.05;
    margin-bottom: 0.75rem;
    letter-spacing: -0.03em;
    color: #ffffff;
}

.hero-role-title {
    font-size: clamp(1.25rem, 2.5vw, 1.75rem);
    color: #e2e8f0;
    font-weight: 700;
    margin-bottom: 1.25rem;
}

.hero-description {
    font-size: 1.1rem;
    color: #94a3b8;
    line-height: 1.7;
    margin-bottom: 2.5rem;
}

.hero-actions-row {
    display: flex;
    gap: 1.25rem;
}

.hero-actions-row .btn-workstation-secondary {
    background: rgba(255, 255, 255, 0.08);
    color: #ffffff;
    border: 1px solid rgba(255, 255, 255, 0.2);
}

.hero-actions-row .btn-workstation-secondary:hover {
    background: rgba(255, 255, 255, 0.16);
    border-color: rgba(255, 255, 255, 0.4);
}

/* KPI METRICS GRID (SECOND: MOVED UNDER HERO) */
.kpi-metrics-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.25rem;
    margin-bottom: 4rem;
}

.kpi-card {
    padding: 1.5rem;
    display: flex;
    align-items: center;
    gap: 1.25rem;
}

.kpi-icon-box {
    width: 46px;
    height: 46px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.kpi-icon-box.blue {
    background: rgba(217, 119, 6, 0.1);
    color: #d97706;
    border: 1px solid rgba(217, 119, 6, 0.25);
}

.kpi-icon-box.cyan {
    background: rgba(234, 88, 12, 0.1);
    color: #ea580c;
    border: 1px solid rgba(234, 88, 12, 0.25);
}

.kpi-icon-box.emerald {
    background: rgba(5, 150, 105, 0.1);
    color: var(--accent-emerald);
    border: 1px solid rgba(5, 150, 105, 0.25);
}

.kpi-icon-box.violet {
    background: rgba(124, 58, 237, 0.1);
    color: var(--accent-violet);
    border: 1px solid rgba(124, 58, 237, 0.25);
}

.kpi-content {
    display: flex;
    flex-direction: column;
}

.kpi-value {
    font-size: 1.65rem;
    font-weight: 800;
    color: var(--text-main);
    font-family: var(--font-heading);
    line-height: 1.1;
}

.kpi-label {
    font-size: 0.775rem;
    color: var(--text-secondary);
    margin-top: 2px;
}

/* SECTION WORKSTATION */
.section-workspace {
    padding: 3rem 0;
}

.section-header-bar {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 2.5rem;
    flex-wrap: wrap;
    gap: 1.5rem;
}

.section-tag {
    font-family: var(--font-heading);
    font-weight: 700;
    font-size: 0.8rem;
    color: var(--accent-blue);
    letter-spacing: 1px;
    margin-bottom: 0.5rem;
    display: block;
}

.section-title {
    font-size: 2.2rem;
    font-weight: 800;
    color: var(--text-main);
}

.filter-pills-row {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.filter-pill-btn {
    padding: 6px 16px;
    background: #ffffff;
    border: 1px solid var(--border-card);
    color: var(--text-secondary);
    border-radius: 100px;
    font-size: 0.825rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.25s ease;
    font-family: var(--font-heading);
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
}

.filter-pill-btn:hover,
.filter-pill-btn.active {
    color: white;
    background: var(--accent-blue);
    border-color: var(--accent-blue);
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
}

/* PROJECTS GRID */
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 1.75rem;
}

.project-workstation-card {
    padding: 2rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 320px;
}

.card-top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1.25rem;
}

.p-status-chip {
    font-size: 0.75rem;
    font-family: var(--font-body);
    font-weight: 600;
    color: var(--accent-emerald);
    background: rgba(5, 150, 105, 0.08);
    padding: 4px 10px;
    border-radius: 6px;
    border: 1px solid rgba(5, 150, 105, 0.2);
}

.p-id-badge {
    font-size: 0.775rem;
    font-family: var(--font-mono);
    color: var(--text-muted);
}

.p-cat-label {
    font-size: 0.775rem;
    color: var(--accent-blue);
    font-weight: 700;
    text-transform: uppercase;
    display: block;
    margin-bottom: 4px;
}

.p-title {
    font-size: 1.5rem;
    color: var(--text-main);
    margin-bottom: 0.6rem;
    font-weight: 700;
}

.p-summary {
    color: var(--text-secondary);
    font-size: 0.925rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
}

.p-tags-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 2rem;
}

.p-tag-chip {
    font-size: 0.75rem;
    font-family: var(--font-body);
    font-weight: 500;
    color: var(--text-secondary);
    background: #f1f5f9;
    border: 1px solid #e2e8f0;
    padding: 3px 10px;
    border-radius: 100px;
}

.card-actions-row {
    display: flex;
    gap: 0.75rem;
}

.card-action-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 8px 14px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 0.85rem;
    text-decoration: none;
    cursor: pointer;
    font-family: var(--font-heading);
    transition: all 0.25s ease;
}

.card-action-btn.primary {
    background: rgba(37, 99, 235, 0.08);
    color: var(--accent-blue);
    border: 1px solid rgba(37, 99, 235, 0.25);
    flex: 1;
}

.card-action-btn.primary:hover {
    background: var(--accent-blue);
    color: white;
}

.card-action-btn.secondary {
    background: #f8fafc;
    color: var(--text-secondary);
    border: 1px solid var(--border-card);
}

.card-action-btn.secondary:hover {
    background: #f1f5f9;
    color: var(--text-main);
}

/* PROJECT SCREENSHOT IMAGE SPACE CONTAINER */
.project-image-space {
    width: 100%;
    height: 180px;
    background: #f8fafc;
    border: 1px dashed rgba(217, 119, 6, 0.3);
    border-radius: 10px;
    margin: 1rem 0 1.25rem;
    overflow: hidden;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.3s ease;
}

.project-image-space:hover {
    border-color: #d97706;
    border-style: solid;
    background: #f1f5f9;
    box-shadow: 0 4px 16px rgba(217, 119, 6, 0.1);
}

.project-image-space:hover .image-overlay-badge {
    opacity: 1;
}

.project-screenshot-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
}

.project-image-space:hover .project-screenshot-img {
    transform: scale(1.04);
}

.image-placeholder-box {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    color: var(--text-muted);
    text-align: center;
    padding: 1rem;
}

.placeholder-icon {
    width: 44px;
    height: 44px;
    border-radius: 10px;
    background: rgba(217, 119, 6, 0.08);
    border: 1px solid rgba(217, 119, 6, 0.2);
    color: #d97706;
    display: flex;
    align-items: center;
    justify-content: center;
}

.image-placeholder-box span {
    font-size: 0.8rem;
    font-family: var(--font-mono);
    font-weight: 600;
    color: var(--text-secondary);
}

.image-overlay-badge {
    position: absolute;
    bottom: 10px;
    right: 10px;
    background: rgba(15, 23, 42, 0.85);
    color: #ffffff;
    font-family: var(--font-mono);
    font-size: 0.725rem;
    padding: 4px 10px;
    border-radius: 100px;
    display: flex;
    align-items: center;
    gap: 4px;
    opacity: 0;
    transition: opacity 0.25s ease;
    backdrop-filter: blur(4px);
}

/* DRAWER SCREENSHOT IMAGE SPACE */
.drawer-image-space {
    width: 100%;
    height: auto;
    flex-shrink: 0;
    background: #020617;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    margin-bottom: 1.75rem;
    overflow: hidden;
    position: relative;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}

.drawer-image-space.placeholder {
    height: 200px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-style: dashed;
    background: rgba(255, 255, 255, 0.03);
}

.drawer-image-space a {
    display: block;
    width: 100%;
    height: auto;
    position: relative;
}

.drawer-screenshot-img {
    width: 100%;
    height: auto;
    display: block;
    object-fit: contain;
    transition: transform 0.4s ease;
}

.drawer-image-space a:hover .drawer-screenshot-img {
    transform: scale(1.03);
}

/* DRAWER MODAL (DARK MODE) */
.drawer-modal {
    background: #0f172a;
    width: 100%;
    max-width: 580px;
    height: 100vh;
    overflow-y: auto;
    padding: 3rem;
    border-left: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 0;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    color: #ffffff;
    box-shadow: -10px 0 40px rgba(0, 0, 0, 0.4);
}

.drawer-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 1.5rem;
}

.drawer-cat-badge {
    font-size: 0.8rem;
    color: #f59e0b;
    font-weight: 700;
    text-transform: uppercase;
    font-family: var(--font-mono);
}

.drawer-header h2 {
    font-size: 2rem;
    color: #ffffff;
    margin-top: 4px;
}

.drawer-close-btn {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    color: #e2e8f0;
    width: 36px;
    height: 36px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.25s ease;
}

.drawer-close-btn:hover {
    color: #ffffff;
    background: rgba(255, 255, 255, 0.18);
    border-color: rgba(255, 255, 255, 0.3);
}

.drawer-long-desc {
    color: #94a3b8;
    line-height: 1.7;
    font-size: 1rem;
    margin-bottom: 2rem;
}

.drawer-section {
    margin-bottom: 1.75rem;
}

.drawer-section h4 {
    color: #ffffff;
    font-size: 1rem;
    margin-bottom: 0.75rem;
}

.highlights-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
}

.highlights-list li {
    display: flex;
    align-items: center;
    gap: 10px;
    color: #cbd5e1;
    font-size: 0.925rem;
}

.check-icon {
    color: #d97706;
}

.drawer-tags-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.drawer-tag {
    padding: 4px 12px;
    background: rgba(217, 119, 6, 0.12);
    border: 1px solid rgba(217, 119, 6, 0.3);
    color: #fbbf24;
    border-radius: 100px;
    font-size: 0.8rem;
    font-weight: 600;
}

.drawer-footer {
    display: flex;
    gap: 1rem;
    margin-top: 2rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
}

/* TECH STACK GRID */
.tech-stack-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
}

.tech-card {
    padding: 1.75rem;
}

.tech-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
}

.tech-icon-wrapper {
    width: 42px;
    height: 42px;
    border-radius: 10px;
    /* background: rgba(37, 99, 235, 0.08); */
    border: 1px solid rgba(37, 99, 235, 0.2);
    color: var(--accent-blue);
    display: flex;
    align-items: center;
    justify-content: center;
}

.tech-level-pill {
    font-family: var(--font-mono);
    font-size: 0.8rem;
    font-weight: 700;
    color: var(--accent-blue);
}

.tech-name {
    font-size: 1.15rem;
    color: var(--text-main);
    margin-bottom: 0.4rem;
}

.tech-desc {
    color: var(--text-secondary);
    font-size: 0.875rem;
    margin-bottom: 1.25rem;
    line-height: 1.5;
}

.skill-progress-bar {
    width: 100%;
    height: 5px;
    background: #e2e8f0;
    border-radius: 100px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    /* background: linear-gradient(90deg, #d97706, #ea580c); */
    background-color: #1c2a4b;
    
    background: linear-gradient(to left, #d97706, #0f172a);
}

/* ACTIVITY FEED */
.activity-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3.5rem;
    align-items: center;
}

.activity-lead {
    font-size: 1.25rem;
    color: var(--text-main);
    font-weight: 700;
    margin-bottom: 1rem;
}

.activity-body {
    color: var(--text-secondary);
    font-size: 1rem;
    line-height: 1.7;
    margin-bottom: 2rem;
}

.activity-badges-row {
    display: flex;
    gap: 2rem;
}

.act-badge {
    display: flex;
    gap: 10px;
}

.act-icon {
    color: var(--accent-blue);
    margin-top: 2px;
}

.act-badge strong {
    color: var(--text-main);
    font-size: 0.9rem;
    display: block;
}

.act-badge p {
    color: var(--text-muted);
    font-size: 0.8rem;
}

.activity-card-container {
    padding: 2.5rem;
}

.activity-card-title {
    font-size: 1.35rem;
    color: var(--text-main);
    margin-bottom: 1.75rem;
}

.activity-list {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.activity-item {
    display: flex;
    gap: 1rem;
}

.act-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    margin-top: 6px;
    flex-shrink: 0;
}

.act-dot.blue { background: var(--accent-blue); box-shadow: 0 0 8px var(--accent-blue); }
.act-dot.cyan { background: var(--accent-cyan); box-shadow: 0 0 8px var(--accent-cyan); }
.act-dot.emerald { background: var(--accent-emerald); box-shadow: 0 0 8px var(--accent-emerald); }

.activity-item h4 {
    color: var(--text-main);
    font-size: 1.05rem;
    margin-bottom: 0.25rem;
}

.activity-item p {
    color: var(--text-secondary);
    font-size: 0.875rem;
}

/* CTA BANNER (DARK MODE) */
.cta-section {
    padding: 3rem 0;
}

.cta-banner-card {
    padding: 3.5rem 3rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #0f172a;
    border: 1px solid rgba(255, 255, 255, 0.1);
    color: #ffffff;
}

.cta-text-content h2 {
    font-size: 2rem;
    color: #ffffff;
    margin-bottom: 0.5rem;
}

.cta-text-content p {
    color: #94a3b8;
    font-size: 1.05rem;
}

/* RESPONSIVE MEDIA QUERIES (OPTIMIZED FOR MOBILE) */
@media (max-width: 1100px) {
    .kpi-metrics-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    .activity-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 768px) {
    .home-dashboard-page {
        padding: 1.25rem 0 4rem;
    }
    .kpi-metrics-grid {
        grid-template-columns: 1fr;
        gap: 1rem;
        margin-bottom: 2.5rem;
    }
    .hero-workstation {
        padding: 3.5rem 2rem;
        margin-bottom: 2rem;
    }
    .hero-availability-pill {
        font-size: 0.6rem;
    }
    .hero-title {
        font-size: clamp(2.2rem, 8vw, 3.2rem);
    }
    .hero-role-title {
        font-size: 1.15rem;
    }
    .hero-description {
        font-size: 0.975rem;
        margin-bottom: 1.75rem;
    }
    .hero-actions-row {
        flex-direction: column;
        width: 100%;
    }
    .hero-actions-row a {
        width: 100%;
    }
    .section-title {
        font-size: 1.75rem;
    }
    .projects-grid {
        grid-template-columns: 1fr;
    }
    .project-workstation-card {
        padding: 1.5rem 1.25rem;
    }
    .cta-banner-card {
        padding: 2rem 1.25rem;
        flex-direction: column;
        text-align: center;
        gap: 1.5rem;
    }
    .drawer-modal {
        padding: 1.75rem 1.25rem 3rem;
        max-width: 100%;
        box-sizing: border-box;
    }
    .drawer-footer {
        flex-direction: column;
        align-items: stretch;
        gap: 0.85rem;
        width: 100%;
        box-sizing: border-box;
    }
    .drawer-footer a,
    .drawer-footer button {
        width: 100%;
        justify-content: center;
        text-align: center;
        box-sizing: border-box;
    }
    .activity-badges-row {
        flex-direction: column;
        gap: 1rem;
    }
    .activity-card-container {
        padding: 1.75rem 1.25rem;
    }
}
</style>
