<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Bar to PSI Converter</title>
  <meta name="description" content="Terms and Conditions for using the Bar to PSI Converter web utility." />
  <meta property="og:title" content="Terms and Conditions | Bar to PSI Converter" />
  <meta property="og:description" content="Terms and Conditions for using the Bar to PSI Converter web utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: April 15, 2026</p>

    <p>Welcome to the <strong>Bar to PSI Converter</strong>. These Terms and Conditions govern your use of this free, client-side web utility. By accessing or using the tool, you agree to be bound by these terms. If you do not agree, please do not use the converter.</p>

    <h2>1. Description of Service</h2>
    <p>The Bar to PSI Converter is a lightweight, static web application that provides <strong>real-time, bidirectional conversion</strong> between Bar and PSI pressure units with selectable precision (2 or 15 decimal places). The tool runs entirely in your browser and requires no account, registration, or data submission.</p>

    <h2>2. Acceptable Use</h2>
    <p>You may use the converter for personal, educational, or professional purposes. You agree not to:</p>
    <ul>
      <li>Attempt to reverse engineer, modify, or redistribute the tool without permission.</li>
      <li>Use the tool for any illegal or unauthorized purpose.</li>
      <li>Remove or alter any copyright or attribution notices.</li>
    </ul>

    <h2>3. Accuracy and Limitations</h2>
    <p>We strive to provide <strong>highly accurate conversions</strong> using a precise mathematical constant. However, the tool is provided <strong>as is</strong> without any warranties. Results should be verified against official specifications for critical applications. We are not responsible for any damages or losses resulting from the use or misuse of converted values.</p>

    <h2>4. Privacy</h2>
    <p>Your privacy is important to us. As detailed in our <strong>Privacy Policy</strong>, the converter collects <strong>no personal data</strong> because all processing occurs locally in your browser. Please refer to the Privacy Policy for full details.</p>

    <h2>5. Intellectual Property</h2>
    <p>The design, code, and content of the Bar to PSI Converter are protected by copyright. You may not copy, modify, or create derivative works without explicit permission, except for personal, non-commercial use of the tool itself.</p>

    <h2>6. Disclaimer of Warranties</h2>
    <p>The tool is provided on an <strong>“as is” and “as available”</strong> basis. We make no warranties regarding accuracy, reliability, or fitness for any particular purpose. Use of the converter is at your own risk.</p>

    <h2>7. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the tool.</p>

    <h2>8. Changes to Terms</h2>
    <p>We may update these Terms and Conditions from time to time. Continued use of the converter after changes are posted constitutes your acceptance of the updated terms.</p>

    <h2>9. Governing Law</h2>
    <p>These terms are governed by the laws of the jurisdiction in which the project is maintained. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

    <h2>10. Contact</h2>
    <p>If you have questions about these Terms and Conditions, please refer to the GitHub repository linked on the main page.</p>

    <p class="italic-note">Thank you for using the Bar to PSI Converter. We hope it serves as a reliable and private tool for all your pressure conversion needs.</p>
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