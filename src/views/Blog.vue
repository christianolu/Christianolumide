<script setup>
import { ref, computed } from 'vue'
import { FileText, Search, Clock, Calendar, ArrowRight, Tag, X, User } from 'lucide-vue-next'

const searchQuery = ref('')
const activeCategory = ref('All')
const selectedPost = ref(null)

const posts = [
    {
        id: 1,
        title: 'Custom Web Apps vs Off-The-Shelf Templates: What Business Owners Must Know',
        category: 'Development & Tech',
        date: 'Aug 2026',
        readTime: '5 min read',
        summary: 'Discover why scaling enterprises switch from generic off-the-shelf templates to custom web applications that eliminate monthly SaaS fees and unlock unlimited scalability.',
        content: `
            <p>Every business reaches a point where generic website builders (like Wix or basic Shopify themes) slow down growth. When your business processes require custom workflows, specialized pricing tiers, or unique customer portals, off-the-shelf solutions turn into expensive bottlenecks.</p>
            <h3>1. Complete Intellectual Property & Zero Monthly Dependency</h3>
            <p>With custom software development using Vue 3 and Node.js, your company owns 100% of the code and digital asset. You eliminate recurring third-party plugin subscriptions that eat into gross margins.</p>
            <h3>2. Sub-Second Speed & Concurrency Handling</h3>
            <p>Off-the-shelf templates come bloated with unnecessary CSS and JavaScript plugins. A tailor-made application loads in under 500ms and handles thousands of simultaneous buyers without crashing during promotional sales campaigns.</p>
            <h3>3. Seamless Third-Party System Integration</h3>
            <p>Custom software seamlessly connects your website directly to your inventory management system, accounting software, dispatch logistics, and payment gateways without manual data entry.</p>
        `,
        tags: ['Custom Software', 'Web Development', 'Business Strategy', 'Vue 3']
    },
    {
        id: 2,
        title: 'How Modern UI/UX Design Increases Online Checkout Conversions by Over 40%',
        category: 'UI/UX Design',
        date: 'Aug 2026',
        readTime: '6 min read',
        summary: 'Key user experience principles for digital storefronts—from friction-free checkout channels to thumb-friendly mobile layouts that stop cart abandonment.',
        content: `
            <p>A beautiful website that doesn't convert visitors into paying clients is just an expensive digital business card. Modern UI/UX engineering focuses on reducing cognitive friction at every stage of the user journey.</p>
            <h3>1. The One-Page Frictionless Checkout</h3>
            <p>Studies show that every extra step in a checkout flow reduces conversion rates by 10%. By consolidating cart review, address entry, and payment selection into a single reactive interface, checkout drop-offs decrease dramatically.</p>
            <h3>2. Mobile Thumb-Zone Navigation</h3>
            <p>Over 80% of digital transactions occur on smartphone screens. Positioning critical Call-To-Action (CTA) buttons within the natural thumb sweep zone ensures effortless mobile browsing and buying.</p>
            <h3>3. Visual Hierarchy & Micro-Interactions</h3>
            <p>Subtle micro-animations provide immediate visual feedback when an item is added to the cart, reassuring shoppers and guiding them smoothly toward completing payment.</p>
        `,
        tags: ['UI/UX Design', 'Conversion Optimization', 'E-Commerce', 'Mobile UX']
    },
    {
        id: 3,
        title: 'Automating Business Operations: Save 20+ Hours Every Week with Custom Workflows',
        category: 'Business Automation',
        date: 'Jul 2026',
        readTime: '7 min read',
        summary: 'How automated order routing, real-time inventory sync, and custom admin dashboards eliminate repetitive manual tasks and expensive human errors.',
        content: `
            <p>If your team spends hours manually copying order details into spreadsheets or emailing invoices to clients, your operational workflows are hemorrhaging profit.</p>
            <h3>1. Real-Time Multi-Channel Inventory Sync</h3>
            <p>Automated backend webhooks immediately update stock counts across your website, physical store, and partner marketplaces whenever a purchase occurs—eliminating overselling and refunds.</p>
            <h3>2. Instant PDF Invoice & Receipt Generation</h3>
            <p>Automating customer transaction receipts and PDF invoice generation saves administrative staff hours every week while ensuring tax compliance and accurate bookkeeping.</p>
            <h3>3. Automated Courier Dispatch Triggering</h3>
            <p>Connecting your website directly to courier APIs (such as Larrybade Logistics) automatically generates shipping labels and sends real-time tracking SMS alerts to buyers.</p>
        `,
        tags: ['Business Automation', 'Workflow Optimization', 'Node.js', 'APIs']
    },
    {
        id: 4,
        title: 'Integrating Paystack, Flutterwave & Stripe: A Masterclass in Frictionless Payments',
        category: 'Payment Systems',
        date: 'Jul 2026',
        readTime: '8 min read',
        summary: 'How to build secure, multi-currency payment checkout channels with instant transaction verification, escrow holds, and automated vendor payouts.',
        content: `
            <p>Payment processing is the engine of any digital business. Implementing fallback gateway routing and idempotent webhooks guarantees that every customer payment is verified securely.</p>
            <h3>1. Multi-Currency & Local Payment Support</h3>
            <p>Allowing clients to pay in local currencies (NGN, USD, GBP, EUR) via Cards, Bank Transfers, USSD, or Apple Pay dramatically boosts international sales conversion rates.</p>
            <h3>2. Webhook Resilience & Duplicate Event Protection</h3>
            <p>Network interruptions during payment redirects can cause lost order updates. Implementing cryptographic signature verification and idempotent event logs guarantees 100% transaction recording accuracy.</p>
            <h3>3. Automated Escrow & Multi-Vendor Payout Splits</h3>
            <p>For online marketplace platforms (like Oyehub), automated split-payment logic instantly routes vendor payouts to sellers while retaining platform commission fees securely.</p>
        `,
        tags: ['Payment Gateways', 'Paystack', 'Stripe', 'Fintech Architecture']
    },
    {
        id: 5,
        title: 'Converting Ad Clicks into Customers: High-Speed Landing Page Architecture',
        category: 'Marketing & Ads',
        date: 'Jul 2026',
        readTime: '5 min read',
        summary: 'Stop wasting Google and Meta ad budgets. Learn how high-speed, conversion-driven landing pages double your lead capture rate and lower customer acquisition costs.',
        content: `
            <p>Running expensive Facebook, Instagram, or Google Ads campaigns to a slow landing page is like pouring money down the drain. Every 1-second delay in page load time reduces ad conversion rates by up to 20%.</p>
            <h3>1. Lightning-Fast Page Performance (Under 1 Second)</h3>
            <p>By optimizing graphics, leveraging browser caching, and building dedicated static landing pages, visitors see your value proposition instantly before bouncing back to social media.</p>
            <h3>2. Clear Value Proposition & Social Proof</h3>
            <p>High-converting landing pages place headline benefits, video demonstrations, and verified customer testimonials above the fold—immediately building trust.</p>
            <h3>3. Meta Pixel & Server-Side Conversions API (CAPI) Integration</h3>
            <p>Bypass ad-blockers and iOS privacy restrictions by setting up Meta Conversions API server-side, giving your ad campaigns 100% accurate conversion data for smart bidding algorithms.</p>
        `,
        tags: ['Digital Marketing', 'Google Ads', 'Meta CAPI', 'Landing Pages']
    },
    {
        id: 6,
        title: 'The E-Commerce Scale Playbook: Handling 10,000+ Concurrency Checkout Spikes',
        category: 'Development & Tech',
        date: 'Jun 2026',
        readTime: '6 min read',
        summary: 'Technical architectural strategies for handling sudden traffic spikes, high concurrency checkout, and database optimization during flash sales campaigns.',
        content: `
            <p>Flash sales and black friday promotions bring enormous revenue opportunities, but also server crash risks. Here is how modern cloud architecture handles high-concurrency spikes without dropping transactions.</p>
            <h3>1. Database Indexing & Query Caching</h3>
            <p>Optimizing relational MySQL database indexes and using Redis memory caching reduces database workload by up to 80% during heavy browsing hours.</p>
            <h3>2. Micro-Service Decoupling</h3>
            <p>Separating heavy background tasks (like sending order confirmation emails or PDF generation) from the main payment loop ensures checkout requests stay blazing fast.</p>
        `,
        tags: ['Scalability', 'Performance', 'High Concurrency', 'Database']
    },
    {
        id: 7,
        title: 'Mobile-First UX Strategy: Capturing Over 80% of Mobile Shopping Traffic',
        category: 'UI/UX Design',
        date: 'Jun 2026',
        readTime: '6 min read',
        summary: 'Design strategies for creating mobile web apps that feel native, fluid, and responsive on all mobile smartphones.',
        content: `
            <p>Mobile web traffic dominates digital commerce. Delivering a mobile experience that feels like a native iOS or Android app builds user confidence and drives repeat sales.</p>
            <h3>1. Touch-Friendly UI Controls</h3>
            <p>Replacing small drop-downs with large, touchable selection pills and swipeable image carousels creates an intuitive shopping flow on mobile devices.</p>
            <h3>2. Low-Bandwidth Network Resilience</h3>
            <p>Optimizing image formats to next-gen WebP/AVIF ensures quick page loading even on 3G or variable cellular connections.</p>
        `,
        tags: ['Mobile First', 'Responsive Design', 'WebP Optimization', 'UX Strategy']
    },
    {
        id: 8,
        title: 'Automating Lead Generation & CRM Routing to Close Business Deals Faster',
        category: 'Business Automation',
        date: 'May 2026',
        readTime: '6 min read',
        summary: 'How to instantly connect website contact forms with automated WhatsApp, email sequences, and CRM notifications to convert incoming leads in real-time.',
        content: `
            <p>The speed at which you respond to an inbound business lead dictates whether you win the client or lose them to a competitor. Responding within 5 minutes increases conversion odds by 9x.</p>
            <h3>1. Instant WhatsApp & SMS Lead Alerts</h3>
            <p>Automated web hooks push new website inquiry details directly to your sales team's WhatsApp or phone numbers the second a prospect submits a form.</p>
            <h3>2. Automated Email Nurture Sequences</h3>
            <p>Sending an immediate personalized confirmation email with portfolio case studies and booking links engages potential clients instantly.</p>
        `,
        tags: ['CRM Automation', 'Lead Generation', 'WhatsApp API', 'Sales Growth']
    },
    {
        id: 9,
        title: 'Data-Driven Digital Marketing: Tracking True ROI Across Ads & Channels',
        category: 'Marketing & Ads',
        date: 'May 2026',
        readTime: '7 min read',
        summary: 'How server-side event tracking and custom analytics dashboards give business executives 100% accurate ad spend attribution and ROAS metrics.',
        content: `
            <p>Without accurate data tracking, digital marketing ad campaigns turn into guesswork. Server-side tracking gives decision-makers real clarity on which campaigns produce revenue.</p>
            <h3>1. Multi-Touch Attribution Modeling</h3>
            <p>Track the complete customer journey from the first TikTok or Instagram ad impression to final website purchase checkout.</p>
            <h3>2. Custom Executive Dashboards</h3>
            <p>Centralizing campaign spend, Cost-Per-Acquisition (CPA), and Return-On-Ad-Spend (ROAS) into a single visual dashboard simplifies growth marketing decisions.</p>
        `,
        tags: ['Ad Analytics', 'ROAS Tracking', 'Digital Marketing', 'Data Visualization']
    },
    {
        id: 10,
        title: 'Multi-Vendor Marketplace Infrastructure: Building Seller Trust & Escrow Systems',
        category: 'Payment Systems',
        date: 'Apr 2026',
        readTime: '8 min read',
        summary: 'How multi-vendor online marketplace platforms (like Fixy & Oyehub) manage vendor onboarding, automated commission splits, and secure escrow payouts.',
        content: `
            <p>Building a multi-vendor marketplace requires balancing buyer protection with vendor satisfaction. Automated payment infrastructure handles the complexity seamlessly.</p>
            <h3>1. Escrow Payment Hold Workflows</h3>
            <p>Retaining buyer payments in escrow until physical delivery or service completion is confirmed creates total buyer trust and eliminates fraud risks.</p>
            <h3>2. Automated Bank Payout Triggers</h3>
            <p>Once delivery is verified, backend cron scripts trigger instant direct bank transfers to vendor accounts while automatically deducting platform commissions.</p>
        `,
        tags: ['Marketplace Tech', 'Escrow Systems', 'Fintech Integration', 'Vendor Portals']
    }
]

const categories = ['All', 'Development & Tech', 'UI/UX Design', 'Business Automation', 'Marketing & Ads', 'Payment Systems']

const filteredPosts = computed(() => {
    return posts.filter(post => {
        const matchesCategory = activeCategory.value === 'All' || post.category === activeCategory.value
        const query = searchQuery.value.toLowerCase()
        const matchesSearch = post.title.toLowerCase().includes(query) || 
                              post.summary.toLowerCase().includes(query) ||
                              post.tags.some(t => t.toLowerCase().includes(query))
        return matchesCategory && matchesSearch
    })
})

const openPost = (post) => {
    selectedPost.value = post
}

const closePost = () => {
    selectedPost.value = null
}
</script>

<template>
    <div class="blog-dashboard-page">
        <div class="container">
            <!-- PAGE HEADER -->
            <header class="page-header-bar">
                <span class="section-tag">// CLIENT INSIGHTS & ARTICLES</span>
                <h1 class="page-title">Blog & <span class="gradient-text">Articles</span></h1>
                <p class="page-subtitle">
                    Strategic insights on custom web development, UI/UX optimization, business automation, digital ads, and payment infrastructure.
                </p>
            </header>

            <!-- SEARCH & CATEGORIES CONTROLS -->
            <div class="controls-card dashboard-card">
                <div class="search-box">
                    <Search :size="18" class="search-icon" />
                    <input 
                        type="text" 
                        v-model="searchQuery" 
                        placeholder="Search articles by title, topic, or tag..."
                    />
                    <button v-if="searchQuery" @click="searchQuery = ''" class="clear-btn">
                        <X :size="14" />
                    </button>
                </div>

                <div class="category-pills">
                    <button 
                        v-for="cat in categories" 
                        :key="cat" 
                        @click="activeCategory = cat" 
                        :class="['cat-pill', { active: activeCategory === cat }]"
                    >
                        {{ cat }}
                    </button>
                </div>
            </div>

            <!-- POSTS LIST -->
            <div v-if="filteredPosts.length > 0" class="posts-list">
                <article v-for="post in filteredPosts" :key="post.id" class="post-card dashboard-card">
                    <div class="post-meta-top">
                        <span class="cat-badge">{{ post.category }}</span>
                        <div class="meta-right">
                            <span><Calendar :size="14" /> {{ post.date }}</span>
                            <span><Clock :size="14" /> {{ post.readTime }}</span>
                        </div>
                    </div>

                    <h2 class="post-title" @click="openPost(post)" title="Click to read article">{{ post.title }}</h2>
                    <p class="post-summary">{{ post.summary }}</p>

                    <div class="post-footer">
                        <div class="post-tags">
                            <span v-for="tag in post.tags" :key="tag" class="tag-chip">#{{ tag }}</span>
                        </div>
                        <button @click="openPost(post)" class="read-btn">
                            <span>Read Article</span>
                            <ArrowRight :size="15" />
                        </button>
                    </div>
                </article>
            </div>

            <!-- EMPTY STATE -->
            <div v-else class="empty-state dashboard-card">
                <FileText :size="48" class="empty-icon" />
                <h3>No articles matched your search</h3>
                <p>Try searching for terms like "Vue 3", "Node.js", "Logistics", or "E-Commerce".</p>
                <button @click="searchQuery = ''; activeCategory = 'All'" class="btn-workstation-primary">
                    Reset Search Filter
                </button>
            </div>
        </div>

        <!-- POST READER SLIDE DRAWER -->
        <transition name="modal">
            <div v-if="selectedPost" class="modal-overlay" @click.self="closePost">
                <div class="reader-drawer dashboard-card">
                    <div class="reader-header">
                        <div>
                            <span class="cat-badge">{{ selectedPost.category }}</span>
                            <div class="reader-meta">
                                <span><Calendar :size="14" /> {{ selectedPost.date }}</span>
                                <span><Clock :size="14" /> {{ selectedPost.readTime }}</span>
                            </div>
                            <h2>{{ selectedPost.title }}</h2>
                        </div>
                        <button class="drawer-close-btn" @click="closePost" aria-label="Close article">
                            <X :size="20" />
                        </button>
                    </div>

                    <div class="reader-author">
                        <div class="author-avatar"><User :size="15" /></div>
                        <span>Written by Christian Olumide</span>
                    </div>

                    <div class="reader-content" v-html="selectedPost.content"></div>

                    <div class="reader-footer">
                        <div class="post-tags">
                            <span v-for="t in selectedPost.tags" :key="t" class="tag-chip">#{{ t }}</span>
                        </div>
                        <button @click="closePost" class="btn-workstation-secondary">Close Article</button>
                    </div>
                </div>
            </div>
        </transition>
    </div>
</template>

<style scoped>
.blog-dashboard-page {
    padding: 2.5rem 0 6rem;
}

.page-header-bar {
    max-width: 800px;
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

/* CONTROLS CARD */
.controls-card {
    padding: 1.25rem 1.75rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1.5rem;
    margin-bottom: 2.5rem;
}

.search-box {
    position: relative;
    flex: 1;
    display: flex;
    align-items: center;
}

.search-icon {
    position: absolute;
    left: 1rem;
    color: var(--text-muted);
}

.search-box input {
    width: 100%;
    background: #f8fafc;
    border: 1px solid var(--border-card);
    border-radius: 10px;
    padding: 0.75rem 2.75rem;
    color: var(--text-main);
    font-family: inherit;
    font-size: 0.925rem;
    transition: all 0.25s ease;
}

.search-box input:focus {
    outline: none;
    border-color: var(--accent-blue);
    background: #ffffff;
}

.clear-btn {
    position: absolute;
    right: 1rem;
    background: transparent;
    border: none;
    color: var(--text-muted);
    cursor: pointer;
}

.category-pills {
    display: flex;
    gap: 0.5rem;
}

.cat-pill {
    padding: 6px 16px;
    background: transparent;
    border: 1px solid var(--border-card);
    color: var(--text-secondary);
    border-radius: 100px;
    font-size: 0.825rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.25s ease;
    font-family: var(--font-heading);
}

.cat-pill:hover,
.cat-pill.active {
    color: white;
    background: #d97706;
    border-color: #d97706;
}

/* POSTS LIST */
.posts-list {
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
}

.post-card {
    padding: 2.25rem;
    display: flex;
    flex-direction: column;
}

.post-meta-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
}

.cat-badge {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    font-weight: 600;
    color: #d97706;
    background: rgba(217, 119, 6, 0.08);
    border: 1px solid rgba(217, 119, 6, 0.25);
    padding: 4px 12px;
    border-radius: 100px;
    text-transform: uppercase;
}

.meta-right {
    display: flex;
    gap: 1.25rem;
    font-size: 0.825rem;
    color: var(--text-muted);
    font-family: var(--font-mono);
}

.meta-right span {
    display: flex;
    align-items: center;
    gap: 6px;
}

.post-title {
    font-size: 1.75rem;
    color: var(--text-main);
    margin-bottom: 0.75rem;
    font-weight: 800;
    cursor: pointer;
    transition: color 0.25s ease;
}

.post-title:hover {
    color: #d97706;
}

.post-summary {
    color: var(--text-secondary);
    font-size: 1rem;
    line-height: 1.6;
    margin-bottom: 1.75rem;
}

.post-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 1.25rem;
    border-top: 1px solid var(--border-card);
}

.post-tags {
    display: flex;
    gap: 8px;
}

.tag-chip {
    font-family: var(--font-mono);
    font-size: 0.775rem;
    color: #d97706;
    font-weight: 600;
}

.read-btn {
    display: flex;
    align-items: center;
    gap: 8px;
    background: transparent;
    border: none;
    color: var(--text-main);
    font-weight: 700;
    font-family: var(--font-heading);
    font-size: 0.9rem;
    cursor: pointer;
    transition: all 0.25s ease;
}

.read-btn:hover {
    color: var(--accent-blue);
    transform: translateX(4px);
}

/* EMPTY STATE */
.empty-state {
    padding: 4rem 2rem;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
}

.empty-icon {
    color: var(--accent-blue);
    opacity: 0.6;
}

.empty-state h3 {
    font-size: 1.6rem;
    color: var(--text-main);
}

.empty-state p {
    color: var(--text-secondary);
    margin-bottom: 1rem;
}

/* READER DRAWER (DARK MODE) */
.reader-drawer {
    background: #0f172a;
    width: 100%;
    max-width: 700px;
    height: 100vh;
    overflow-y: auto;
    padding: 3rem;
    border-left: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 0;
    color: #ffffff;
    box-shadow: -10px 0 40px rgba(0, 0, 0, 0.4);
}

.reader-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 1.5rem;
}

.reader-meta {
    display: flex;
    gap: 1rem;
    font-size: 0.825rem;
    color: #94a3b8;
    font-family: var(--font-mono);
    margin: 8px 0;
}

.reader-header h2 {
    font-size: 2rem;
    color: #ffffff;
    line-height: 1.25;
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

.reader-author {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #f59e0b;
    font-size: 0.875rem;
    font-weight: 600;
    margin-bottom: 2rem;
    padding-bottom: 1.25rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.author-avatar {
    width: 26px;
    height: 26px;
    border-radius: 50%;
    background: rgba(217, 119, 6, 0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fbbf24;
}

.reader-content {
    color: #cbd5e1;
    font-size: 1rem;
    line-height: 1.8;
    overflow-wrap: break-word;
    word-break: break-word;
}

.reader-content :deep(h3) {
    color: #ffffff;
    font-size: 1.3rem;
    margin: 1.75rem 0 0.75rem;
    overflow-wrap: break-word;
    word-break: break-word;
}

.reader-content :deep(p) {
    margin-bottom: 1.25rem;
    overflow-wrap: break-word;
    word-break: break-word;
}

.reader-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 3rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
}

@media (max-width: 768px) {
    .blog-dashboard-page {
        padding: 1.25rem 0 4rem;
        max-width: 100vw;
        overflow-x: hidden;
    }
    .page-title {
        font-size: 2rem;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .page-subtitle {
        font-size: 0.95rem;
    }
    .controls-card {
        flex-direction: column;
        align-items: stretch;
        padding: 1.25rem 1rem;
        gap: 1.25rem;
        max-width: 100%;
        box-sizing: border-box;
        overflow: hidden;
    }
    .search-box {
        width: 100%;
        max-width: 100%;
        box-sizing: border-box;
    }
    .search-box input {
        box-sizing: border-box;
        max-width: 100%;
        font-size: 0.85rem;
        padding: 0.75rem 2.25rem 0.75rem 2.5rem;
    }
    .category-pills {
        width: 100%;
        max-width: 100%;
        display: flex;
        gap: 0.5rem;
        overflow-x: auto;
        padding-bottom: 6px;
        box-sizing: border-box;
        -webkit-overflow-scrolling: touch;
        scrollbar-width: none;
    }
    .category-pills::-webkit-scrollbar {
        display: none;
    }
    .cat-pill {
        white-space: nowrap;
        flex-shrink: 0;
        padding: 6px 14px;
        font-size: 0.8rem;
    }
    .post-card {
        padding: 1.5rem 1.25rem;
        max-width: 100%;
        box-sizing: border-box;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .post-meta-top {
        flex-direction: column;
        align-items: flex-start;
        gap: 0.5rem;
    }
    .post-title {
        font-size: 1.35rem;
        line-height: 1.35;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .post-summary {
        font-size: 0.925rem;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .post-footer {
        flex-direction: column;
        align-items: flex-start;
        gap: 1rem;
        width: 100%;
        box-sizing: border-box;
    }
    .post-tags {
        flex-wrap: wrap;
        max-width: 100%;
    }
    .reader-drawer {
        padding: 1.5rem 1.25rem 3rem;
        max-width: 100vw;
        width: 100vw;
        box-sizing: border-box;
        overflow-x: hidden;
    }
    .reader-meta {
        flex-wrap: wrap;
        gap: 0.75rem;
    }
    .reader-header h2 {
        font-size: 1.35rem;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .reader-content {
        overflow-wrap: break-word;
        word-break: break-word;
        font-size: 0.95rem;
    }
    .reader-content :deep(h3) {
        font-size: 1.15rem;
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .reader-content :deep(p) {
        overflow-wrap: break-word;
        word-break: break-word;
    }
    .reader-footer {
        flex-direction: column;
        align-items: stretch;
        gap: 1.25rem;
        margin-top: 2rem;
        padding-top: 1.25rem;
        box-sizing: border-box;
        width: 100%;
    }
    .reader-footer .post-tags {
        flex-wrap: wrap;
    }
    .reader-footer button {
        width: 100%;
    }
}
</style>
