<script setup>
import { FileText, Search } from 'lucide-vue-next'
</script>

<template>
    <div class="blog">
        <div class="container">
            <header class="page-header">
                <h2 class="section-label">01 // Insights</h2>
                <h1 class="page-title">Digital <span class="gradient-text">Log.</span></h1>
                <p class="page-subtitle">Thoughts on engineering, design architecture, and community scaling.</p>
            </header>

            <div class="blog-content">
                <div class="empty-state glass-card">
                    <div class="empty-icon">
                        <FileText :size="48" />
                    </div>
                    <h3>Initializing content...</h3>
                    <p>The neural log is being compiled. Check back soon for the first transmission.</p>
                    <div class="search-box">
                        <Search :size="18" />
                        <input type="text" placeholder="Search archives..." disabled />
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.blog {
    padding-top: 12rem;
    padding-bottom: 8rem;
    min-height: 80vh;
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

.blog-content {
    max-width: 800px;
}

.empty-state {
    padding: 5rem 3rem;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.empty-icon {
    color: var(--primary-glow);
    margin-bottom: 2rem;
    opacity: 0.5;
}

.empty-state h3 {
    font-size: 1.75rem;
    margin-bottom: 1rem;
    color: white;
}

.empty-state p {
    color: var(--text-secondary);
    margin-bottom: 3rem;
    max-width: 400px;
}

.search-box {
    display: flex;
    align-items: center;
    gap: 12px;
    background: rgba(255, 255, 255, 0.05);
    padding: 12px 24px;
    border-radius: 100px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    width: 100%;
    max-width: 400px;
}

.search-box input {
    background: transparent;
    border: none;
    color: white;
    width: 100%;
    font-family: inherit;
    font-size: 0.95rem;
}

.search-box input:focus {
    outline: none;
}

.search-box svg {
    color: var(--text-secondary);
}
</style>
