# Cat-a-lot Local Development Setup

This guide explains how to set up a local development environment for the **Cat-a-lot** gadget using **Tampermonkey**. This allows you to override the production gadget files on Wikimedia projects with your own development versions, making testing and iteration fast and simple.

-----

## Prerequisites

Before you begin, ensure you have the following:

  - The [Tampermonkey](https://www.tampermonkey.net/) browser extension installed.
  - A personal fork of the Cat-a-lot repository on GitHub.
  - A local clone of your forked repository on your computer.

The core files you will be working with are:

  - `Cat-a-lot.js`
  - `Cat-a-lot.css`
  - `libAPI.js`
  - `SettingsManager.js`
  - `SettingsUI.js`

-----

## Step 1: Create a Tampermonkey Script

First, you need to create a userscript that will intercept the gadget loading process and inject your local files instead.

1.  Open the Tampermonkey extension menu and navigate to the **Dashboard**.
2.  Click the **+** tab to create a new script.
3.  Delete the boilerplate content and paste the following code:

<!-- end list -->

```javascript
// ==UserScript==
// @name         Cat-a-lot Dev Loader (GitHub + mw.loader)
// @namespace    adiba.dev
// @version      0.1
// @description  Load Cat-a-lot from GitHub, SettingsManager/UI via mw.loader
// @match        https://commons.wikimedia.org/*
// @match        https://commons.wikimedia.beta.wmflabs.org/*
// @grant        GM_xmlhttpRequest
// @grant        GM_addStyle
// @connect      raw.githubusercontent.com
// @run-at       document-end
// @noframes
// ==/UserScript==

(function() {
  'use strict';

  // ---- GitHub raw URLs (replace <user>/<repo> with yours) ----
  const BASE = 'https://raw.githubusercontent.com/ad-an-26/cat-a-lot-dev/main';
  const FILES = [
    `${BASE}/libAPI.js`,
    `${BASE}/cat-a-lot.dev.js`
  ];
  const CSS_URL = `${BASE}/cat-a-lot.dev.css`; // or null if unused

  // MediaWiki gadgets to load (from-wiki, not GitHub)
  const MW_MODULES = [
    'ext.gadget.SettingsManager',
    'ext.gadget.SettingsUI'
  ];

  // --- utilities ---
  function getCspNonce() {
    try {
      if (window.mw && mw.config && typeof mw.config.get === 'function') {
        const n = mw.config.get('wgCSPNonce');
        if (n) return n;
      }
    } catch {}
    const s = document.querySelector('script[nonce]');
    return s ? s.getAttribute('nonce') : null;
  }

  function injectInlineScript(code, sourceName) {
    const el = document.createElement('script');
    const nonce = getCspNonce();
    if (nonce) el.setAttribute('nonce', nonce);
    el.textContent = `${code}\n//# sourceURL=${sourceName}`;
    document.head.appendChild(el);
  }

  function injectInlineStyle(css) {
    const el = document.createElement('style');
    const nonce = getCspNonce();
    if (nonce) el.setAttribute('nonce', nonce);
    el.textContent = css;
    document.head.appendChild(el);
  }

  function gmGet(url) {
    return new Promise((resolve, reject) => {
      GM_xmlhttpRequest({
        method: 'GET',
        url,
        headers: { 'Cache-Control': 'no-cache' }, // ⚡ avoid GitHub caching
        onload: res => (res.status >= 200 && res.status < 300)
          ? resolve(res.responseText)
          : reject(new Error(`GET ${url} failed: ${res.status}`)),
        onerror: err => reject(err)
      });
    });
  }

  async function loadAll() {
    try {
      if (CSS_URL) {
        try { injectInlineStyle(await gmGet(CSS_URL)); }
        catch (e) { console.warn('[Cat-a-lot Dev] CSS load failed:', e); }
      }

      function whenMwReady(cb, tries = 120) {
        if (window.mw && mw.loader && typeof mw.loader.using === 'function') return cb();
        if (tries <= 0) return cb();
        setTimeout(() => whenMwReady(cb, tries - 1), 50);
      }

      whenMwReady(async () => {
        // First load SettingsManager + SettingsUI from-wiki
        mw.loader.using(MW_MODULES).then(async () => {
          console.log('[Cat-a-lot Dev] MW modules loaded:', MW_MODULES.join(', '));

          // Then load custom GitHub JS
          for (const file of FILES) {
            const code = await gmGet(file + `?${Date.now()}`); // cache-buster
            injectInlineScript(code, file);
            console.log('[Cat-a-lot Dev] Loaded', file);
          }
        });
      });
    } catch (e) {
      console.error('[Cat-a-lot Dev] JS load failed:', e);
    }
  }

  loadAll();
})();
```

4.  Replace the base URL with your GitHub details.

5.  Save the script (File → Save).

-----

## Step 2: Test Your Setup

1.  Navigate to any Wikimedia project page where Cat-a-lot is enabled (e.g., [Beta Commons](https://www.google.com/search?q=https://commons.wikimedia.beta.wmflabs.org/wiki/Category:Images)).
2.  Open your browser's Developer Tools (usually `F12` or `Ctrl+Shift+I`) and switch to the **Console** tab.
3.  You should see log messages confirming that the script is loading files from your GitHub repository (e.g., `[Cat-a-lot Dev] Loading: https://raw.githubusercontent.com/...`).
4.  To test a change, simply edit your local files, commit, and push them to your GitHub branch. Reload the Wikimedia page, and your new code will be executed instantly.

-----

## Notes

  - **Wikimedia's CSP:** Normally, Wikimedia's Content Security Policy (CSP) blocks scripts from external domains like GitHub. Tampermonkey scripts are injected into the page before the CSP is applied, effectively bypassing this restriction for development purposes.
  - **Alternative Hosting:** While this guide uses `raw.githubusercontent.com` for simplicity, you could also use **GitHub Pages** for cleaner URLs. To do this, enable GitHub Pages in your repository settings and update the `baseUrl` in your script to point to your `github.io` domain.
