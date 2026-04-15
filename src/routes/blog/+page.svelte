<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Understanding Bar and PSI Pressure Units', 
      description: 'Learn the fundamental differences between Bar and PSI, their definitions, and why accurate conversion matters.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'The Mathematics Behind Precise Conversion', 
      description: 'Explore the exact conversion constant and how our tool achieves high-precision results with live updates.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Using the Live Converter: Real-Time Calculations', 
      description: 'Step-by-step guide to performing instant conversions as you type, including switching between modes.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Default 2-Decimal vs 15-Decimal Explained', 
      description: 'Discover when to use rounded values for practicality and when full 15-decimal precision is essential.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Practical Applications of Bar to PSI', 
      description: 'Real-world examples in automotive tires, compressed air systems, hydraulics, and industrial equipment.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Copying Results and Workflow Efficiency Tips', 
      description: 'How to quickly copy converted values and integrate the tool into your daily engineering routines.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Common Pressure Conversion Mistakes', 
      description: 'Learn about floating-point issues, rounding errors, and best practices when working with pressure units.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Technical guides and practical explanations on pressure unit conversion." />
</svelte:head>

<div class="container py-5 blog-index" in:fly={{ y: 20, duration: 600 }}>
  <header class="blog-header text-center mb-5">
    <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-ochre)">
      AxelBase Blog
    </h1>
    <p class="subtitle lead text-muted mx-auto">
      Technical guides and practical explanations on pressure unit conversion. 
      Understand the science, precision, and real-world applications of our tools.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="post-card h-100 text-decoration-none">
          <div class="card-body d-flex flex-column h-100">
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description flex-grow-1">{post.description}</p>
            <div class="read-more-wrapper">
              <span class="read-more fw-bold">Read Article</span>
              <span class="arrow">→</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 3rem;
    padding-bottom: 6rem;
  }

  .subtitle {
    max-width: 720px;
    line-height: 1.6;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    display: block;
    background: white;
    padding: 2rem;
    border-radius: 25px;
    border: 2px solid var(--brand-ochre-soft);
    box-shadow: var(--bubble-shadow);
    transition: var(--transition-smooth);
    height: 100%;
  }

  .post-card:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: 0 15px 40px rgba(149, 95, 32, 0.15);
    border-color: var(--brand-ochre-light);
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--brand-ochre);
    margin-bottom: 1rem;
    line-height: 1.3;
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more-wrapper {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: var(--brand-ochre);
    margin-top: auto;
  }

  .read-more {
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .arrow {
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(8px);
  }

  @media (max-width: 768px) {
    .blog-header h1 {
      font-size: 2.5rem;
    }
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>