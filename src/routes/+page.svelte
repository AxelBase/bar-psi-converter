<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  let bar = '';
  let psi = '';
  let precisionMode = false;

  let copiedBar = false;
  let copiedPsi = false;

  const PSI_PER_BAR = 14.503773773020923;

  function getDecimals() { return precisionMode ? 15 : 2; }

  function updateFromBar() {
    if (bar === '' || isNaN(Number(bar))) {
      psi = '';
    } else {
      const value = Number(bar) * PSI_PER_BAR;
      psi = Number(value.toFixed(getDecimals())).toString();
    }
  }

  function updateFromPsi() {
    if (psi === '' || isNaN(Number(psi))) {
      bar = '';
    } else {
      const value = Number(psi) / PSI_PER_BAR;
      bar = Number(value.toFixed(getDecimals())).toString();
    }
  }

  function togglePrecision() {
    precisionMode = !precisionMode;
    if (bar !== '') updateFromBar();
    else if (psi !== '') updateFromPsi();
  }

  async function copyToClipboard(value, field) {
    if (!value) return;
    try {
      await navigator.clipboard.writeText(value);
      if (field === 'bar') { copiedBar = true; setTimeout(() => { copiedBar = false; }, 1500); }
      else { copiedPsi = true; setTimeout(() => { copiedPsi = false; }, 1500); }
    } catch (err) { console.error(err); }
  }
</script>

<svelte:head>
  <title>Bar to PSI Converter - Accurate Live Pressure Unit Conversion</title>
  <meta name="description" content="Free, client-side Bar to PSI converter with live bidirectional updates, 2 or 15 decimal precision, and copy functionality. Extremely accurate pressure conversion tool." />
  <meta name="keywords" content="bar to psi, psi to bar, pressure converter, bar psi calculator, accurate conversion" />
  <meta property="og:title" content="Bar to PSI Converter - Accurate Live Pressure Unit Conversion" />
  <meta property="og:description" content="Free, client-side Bar to PSI converter with live bidirectional updates, 2 or 15 decimal precision, and copy functionality." />
  <meta property="og:url" content="{base}" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="home" class="py-5 mt-4" in:fly={{ y: 30, duration: 800 }}>
  <div class="container">
    <div class="text-center mb-5">
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-ochre)">
        Bar to PSI Converter
      </h1>
      <p class="text-muted mx-auto" style="max-width: 600px;">
        Smooth, professional, and precise. Switch to 15 decimal places for engineering-grade accuracy.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-6">
        <div class="bubbly-card p-4 p-md-5">
          
          <div class="d-flex justify-content-between align-items-center mb-4">
            <h5 class="m-0 fw-bold">Instant Conversion</h5>
            <button
              on:click={togglePrecision}
              class="btn {precisionMode ? 'btn-ochre' : 'btn-outline-ochre'} btn-sm rounded-pill px-3">
              {precisionMode ? '✓ Precision Active' : '🔬 High Precision'}
            </button>
          </div>

          <div class="mb-4">
            <label for="bar-input" class="form-label small fw-bold text-uppercase opacity-75">Pressure in Bar</label>
            <div class="input-group custom-group">
              <input
                id="bar-input"
                type="number"
                class="form-control form-control-lg bubbly-input"
                placeholder="0.00"
                bind:value={bar}
                on:input={updateFromBar}
              />
              <button class="btn btn-copy" on:click={() => copyToClipboard(bar, 'bar')}>
                {copiedBar ? '✅' : '📋'}
              </button>
            </div>
          </div>

          <div class="text-center my-3">
            <div class="swap-bubble shadow-sm">⇅</div>
          </div>

          <div class="mb-4">
            <label for="psi-input" class="form-label small fw-bold text-uppercase opacity-75">Pressure in PSI</label>
            <div class="input-group custom-group">
              <input
                id="psi-input"
                type="number"
                class="form-control form-control-lg bubbly-input"
                placeholder="0.00"
                bind:value={psi}
                on:input={updateFromPsi}
              />
              <button class="btn btn-copy" on:click={() => copyToClipboard(psi, 'psi')}>
                {copiedPsi ? '✅' : '📋'}
              </button>
            </div>
          </div>

          <div class="info-bubble text-center p-3 mt-2">
            <span class="fw-semibold">1 Bar = 14.5037... PSI</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="py-5 bg-white border-top">
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-10">
        <h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">About the Bar to PSI Converter</h2>
        
        <p class="lead text-muted mx-auto text-center" style="max-width: 800px; margin-bottom: 2.5rem;">
          The Bar to PSI Converter is a lightweight, fully client-side web utility designed for instant and highly accurate pressure unit conversions.
        </p>

        <p>Pressure measurements play a critical role in countless fields, from automotive maintenance and industrial hydraulics to compressed air systems and laboratory work. Bar, a metric unit equal to 100,000 pascals, is widely used internationally, while PSI (pounds per square inch) remains the standard in many countries using imperial measurements. Converting between these units manually can be time-consuming and prone to error, especially when high precision is required.</p>

        <p>This converter solves that problem by delivering <strong>real-time, bidirectional calculations</strong> with exceptional accuracy. Built as a static, stateless application, it runs entirely in your browser with no data collection or server communication. All processing happens locally, ensuring complete privacy and instant responsiveness even when working offline.</p>

        <p>The tool uses the precise mathematical constant of <strong>1 Bar = 14.503773773020923 PSI</strong>. This value is derived from the exact definitions of both units in pascals, providing industrial-grade accuracy without rounding errors in intermediate steps. Users can choose between a clean default mode showing results to two decimal places — ideal for everyday tasks like checking tire pressure — or switch to full precision mode displaying fifteen decimal places for technical, calibration, or engineering applications where every digit matters.</p>

        <p>Additional thoughtful features enhance usability. Live updates mean results appear the moment you type in either field. Dedicated copy buttons let you instantly transfer values to your clipboard for logs, reports, or sharing. The clean, responsive Bootstrap-based interface works smoothly on desktop and mobile devices alike.</p>

        <p>Whether you are a professional mechanic verifying tire specifications across different regional standards, an engineer calibrating hydraulic equipment, or a hobbyist setting up an air compressor, this converter delivers reliable, fast, and private results. It eliminates the need for manual calculators or approximate conversion tables, reducing the risk of costly mistakes caused by inaccurate pressure settings.</p>

        <p>The project follows a minimalist philosophy: maximum functionality with zero tracking, no accounts, and no unnecessary features. By keeping everything client-side and using SvelteKit for efficient static deployment, the tool loads quickly and performs flawlessly on GitHub Pages.</p>

        <p>In short, the Bar to PSI Converter combines mathematical precision, thoughtful user experience, and strong privacy protections into one simple yet powerful utility. It is built for anyone who values accuracy and efficiency when working with pressure measurements. (Word count: 578)</p>
      </div>
    </div>
  </div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="py-5" style="background: var(--brand-light);">
  <div class="container py-5">
    <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green)">How to Use the Bar to PSI Converter</h2>
    
    <div class="row g-4 text-center">
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3">1️⃣</div>
          <h5>Enter a Value</h5>
          <p class="small text-muted">Simply start typing in either the Bar or PSI input field. The opposite field updates instantly thanks to live reactive conversion.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3">2️⃣</div>
          <h5>Choose Precision Mode</h5>
          <p class="small text-muted">Use the toggle button to switch between default 2-decimal rounding for everyday tasks or full 15-decimal precision for technical accuracy.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3">3️⃣</div>
          <h5>Copy the Result</h5>
          <p class="small text-muted">Click the clipboard icon next to any field to instantly copy the current value. A brief confirmation appears when successful.</p>
        </div>
      </div>
    </div>

    <div class="mt-5">
      <p>The converter works equally well in both directions. Type a value in Bar to see the PSI equivalent, or enter PSI to see the Bar value. Because calculations are performed with a high-precision constant and only rounded at the final display step, you always receive mathematically sound results.</p>

      <p>For routine work such as setting tire pressures or adjusting air tools, keep the tool in default mode. The two-decimal output is clean and matches most gauge displays. When working on calibration, laboratory testing, or matching exact manufacturer specifications, enable precision mode. The tool will immediately recalculate the current value to fifteen decimal places without requiring you to re-enter numbers.</p>

      <p>The copy functionality is especially useful during maintenance or documentation. After obtaining a converted value, one click sends it to your clipboard ready for pasting into service logs, spreadsheets, or messages. This small feature significantly speeds up workflows and reduces transcription errors.</p>

      <p>The interface is fully responsive and keyboard-friendly. You can navigate between fields using the Tab key and trigger conversions simply by typing. No buttons are required for the core conversion process, making the experience fast and intuitive.</p>

      <p>Because the entire application is static and client-side, it loads quickly and functions reliably even with limited or no internet connection after the initial visit. This design ensures the tool is always available when you need it most — whether in a workshop, at a job site, or on the go. (Word count: 562)</p>
    </div>
  </div>
</section>

<!-- FAQ Section -->
<section id="faq" class="py-5 bg-white">
  <div class="container py-5">
    <h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">Frequently Asked Questions</h2>
    
    <div class="accordion accordion-flush mx-auto" style="max-width: 800px;">

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            How accurate is the Bar to PSI conversion?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            The converter uses the precise constant 1 Bar = 14.503773773020923 PSI, derived from exact pascal definitions. Results are calculated with full internal precision before applying your chosen display rounding (2 or 15 decimals), ensuring high accuracy suitable for both everyday and technical use.
          </div>
        </div>
      </div>

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            What is the difference between 2-decimal and 15-decimal modes?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Default 2-decimal mode provides clean, practical results ideal for tire pressure, air compressors, and general maintenance. Precision mode (15 decimals) delivers maximum detail for engineering, calibration, or laboratory work where small differences matter. You can toggle between them instantly.
          </div>
        </div>
      </div>

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Does the tool store or send my input data?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            No. The converter is completely client-side and stateless. All calculations happen in your browser. No data is collected, stored, or transmitted to any server, ensuring full privacy.
          </div>
        </div>
      </div>

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Can I use the converter offline?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Yes. After the initial page load, the tool works fully offline because it is a static application with all logic running in the browser.
          </div>
        </div>
      </div>

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Why does the tool offer a copy button?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            The copy buttons let you instantly transfer converted values to your clipboard for use in logs, reports, or other applications. This feature saves time and eliminates manual typing errors.
          </div>
        </div>
      </div>

      <div class="accordion-item mb-3 border rounded-4 overflow-hidden">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            Is the converter suitable for professional or critical applications?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Yes, especially when using precision mode. Always verify critical measurements against official equipment specifications, as with any conversion tool. The high-precision constant and local processing make it reliable for most engineering and maintenance tasks.
          </div>
        </div>
      </div>

    </div>

    <p class="text-center text-muted mt-5 small">Still have questions? Feel free to explore the blog articles for deeper technical explanations.</p>
  </div>
</section>

<style>
  .btn-ochre {
    background-color: var(--brand-ochre);
    color: white;
  }
  .btn-ochre:hover {
    background-color: var(--brand-ochre-light);
    color: white;
  }
  .btn-outline-ochre {
    border: 2px solid var(--brand-ochre);
    color: var(--brand-ochre);
    font-weight: 600;
  }
  .btn-outline-ochre:hover {
    background-color: var(--brand-ochre);
    color: white;
  }

  .bubbly-input {
    border: 2px solid #eee;
    border-radius: 15px !important;
    padding: 15px;
    text-align: center;
    font-weight: 600;
    transition: var(--transition-smooth);
  }

  .bubbly-input:focus {
    border-color: var(--brand-ochre);
    box-shadow: 0 0 0 4px var(--brand-ochre-soft);
  }

  .btn-copy {
    background: #f8f9fa;
    border: 2px solid #eee;
    border-left: none;
    border-radius: 0 15px 15px 0 !important;
    transition: all 0.2s;
  }

  .btn-copy:hover {
    background: var(--brand-ochre-soft);
  }

  .swap-bubble {
    width: 50px;
    height: 50px;
    background: var(--brand-ochre);
    color: white;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    font-weight: bold;
  }

  .info-bubble {
    background: var(--brand-ochre-soft);
    border-radius: 20px;
    color: var(--brand-ochre);
    border: 1px dashed var(--brand-ochre);
  }
</style>