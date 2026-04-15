<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top shadow-sm bg-white py-2">
  <nav class="container d-flex justify-content-between align-items-center">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 42px;" class="me-2" />
        <span class="brand-name fw-bold fs-4">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-3 py-2 rounded-pill shadow-sm"
          on:click={toggleDropdown}
        >
          <span class="d-none d-md-inline fw-semibold">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>One Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>Two Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>Three Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
              Own Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" on:click={closeDropdown} class="crypto-link">
              Buy via Crypto (BTC)
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="relative bg-white border-top py-3">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center text-muted small">
    <p class="m-0 fw-medium">© {currentYear} AxelBase Bar to PSI Converter</p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .brand-name {
    color: var(--brand-ochre);
    letter-spacing: -0.5px;
  }

  .nav-link-custom {
    color: #666;
    font-weight: 600;
    text-decoration: none;
    transition: var(--transition-smooth);
    padding: 5px 10px;
    border-radius: 10px;
  }

  .nav-link-custom:hover {
    color: var(--brand-ochre);
    background: var(--brand-ochre-soft);
  }

  .bmac-button {
    background: var(--brand-ochre);
    transition: var(--transition-smooth);
    font-size: 0.9rem;
  }

  .bmac-button:hover {
    background: var(--brand-ochre-light);
    transform: scale(1.05);
  }

  .bmac-dropdown {
    position: absolute;
    top: 100%;
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    border: 1px solid var(--brand-ochre-soft);
    overflow: hidden;
    z-index: 2000;
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--brand-dark);
    text-decoration: none;
    transition: all 0.2s ease;
  }

  .bmac-dropdown a:hover {
    background: var(--brand-ochre-soft);
    color: var(--brand-ochre);
  }

  .amount {
    font-weight: 700;
    color: var(--brand-ochre);
  }

  .custom-amount {
    border-top: 1px solid #eee;
    justify-content: center !important;
    font-weight: 600;
  }

  .crypto-link {
    background: #f8f9fa;
    font-size: 0.8rem;
    justify-content: center !important;
  }

  .footer-link {
    text-decoration: none;
    color: #888;
    transition: color 0.3s;
  }

  .footer-link:hover {
    color: var(--brand-ochre);
  }
</style>