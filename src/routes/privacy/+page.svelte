<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Bar to PSI Converter</title>
  <meta name="description" content="Our Bar to PSI Converter is a fully client-side tool that collects no personal data and protects your privacy completely." />
  <meta property="og:title" content="Privacy Policy | Bar to PSI Converter" />
  <meta property="og:description" content="Our Bar to PSI Converter is a fully client-side tool that collects no personal data and protects your privacy completely." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: April 15, 2026</p>

    <p>Welcome to the <strong>Bar to PSI Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our commitment to protecting your privacy. Because the tool runs entirely in your browser, we follow a strict <strong>no-data-collection policy</strong>. We do not collect, store, or process any personal information from users.</p>

    <h2>Information We Do Not Collect</h2>
    <p>The Bar to PSI Converter is designed to be completely private. We do not collect any of the following:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> such as names, email addresses, or any contact details.</li>
      <li><strong>Usage or Technical Data</strong> including IP addresses, browser type, device information, or location.</li>
      <li><strong>Input Data</strong> — any Bar or PSI values you enter are processed locally in your browser and are never transmitted to our servers or any third party.</li>
      <li><strong>Analytics or Tracking Data</strong> — we do not use cookies, Google Analytics, pixels, or any tracking technologies.</li>
    </ul>
    <p>All calculations happen instantly on your device. Your pressure values never leave your browser, ensuring complete data isolation and privacy.</p>

    <h2>How the Tool Works</h2>
    <p>When you use the converter:</p>
    <ul>
      <li>You type values into the Bar or PSI fields.</li>
      <li>The conversion is performed using JavaScript directly in your browser.</li>
      <li>Results are displayed instantly with your chosen precision (2 or 15 decimal places).</li>
      <li>Copying values to clipboard happens locally using your browser’s built-in functions.</li>
    </ul>
    <p>No data is sent over the internet. The tool is fully <strong>stateless</strong> and works even offline after the initial page load.</p>

    <h2>Third-Party Services and CDNs</h2>
    <p>We only use Bootstrap via a public CDN for styling. This CDN does not track individual users or collect personal data when serving static CSS files. No other third-party services or scripts are used.</p>

    <h2>Cookies and Tracking</h2>
    <p>The Bar to PSI Converter <strong>does not use any cookies</strong> or tracking technologies. Your session remains completely private and stateless.</p>

    <h2>Data Security</h2>
    <p>Since we collect no data, there is nothing for us to secure on our end. We recommend that you follow standard security practices on your own device, such as using updated browsers and avoiding public Wi-Fi when handling sensitive technical data.</p>

    <h2>Children’s Privacy</h2>
    <p>This tool is intended for general users and is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

    <h2>International Users</h2>
    <p>Because no personal data is collected, the tool naturally complies with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

    <h2>Changes to This Privacy Policy</h2>
    <p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with an updated effective date. Continued use of the tool after changes constitutes acceptance of the new policy.</p>

    <h2>Contact Us</h2>
    <p>If you have any questions about this Privacy Policy, please feel free to reach out via the GitHub repository linked on the homepage.</p>

    <p class="italic-note">By using the Bar to PSI Converter, you acknowledge and agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--brand-green);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--brand-green);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p, .prose li {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>