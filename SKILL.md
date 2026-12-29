---
name: google-translate-web-js
description: Add a free, no-API-key language switcher to any HTML screen with Google's Website Translator script (translate_a/element.js). Covers the dropdown, custom language buttons/flags, hiding Google's banner, React/Next.js, WordPress, and HTML apps packaged as Electron/Tauri/WebView2 .exe, Android WebView/Capacitor .apk and iOS web views. Use when the user wants a free Google Translate widget, a language dropdown or toggle, or a quick translation of a site or app into Burmese, Thai or other languages without paying for an API.
---

# Google Translate Web JS (free widget)

## What it is and its limits
Google's free Website Translator script translates the visible text of an HTML page in the browser. No API key, account or billing is needed.

Before using it, make sure the user accepts these limits:
- **Unsupported.** Google stopped offering the widget to new sites (2019) but the script still works (tested 2026-12-29). It can break or change without warning. Do not use it where translation must be reliable.
- **No SEO.** It creates no translated URLs, `hreflang` or sitemap entries. For SEO or production localisation, use real i18n (`next-intl`, `i18next`, WordPress multilingual plugins) or a paid translation API.
- **Needs internet.** It does nothing offline.
- **Privacy.** The page text is sent to Google. Never load it on admin, login, payment or account pages, or on pages that show personal, medical or customer data.
- **Quality.** Machine translation. Burmese (`my`) and Thai (`th`) work but can read unnaturally. Have a native speaker check key pages.
- **HTML only.** It works only where the screen is HTML in a browser or web view (see "Apps" below). Native screens (Kotlin/Compose, Swift UI, Flutter widgets, WinForms/WPF controls, Qt) cannot use it: they need a translation API or proper i18n resource files.

## Step 1: Pick the setup
| Where the screen runs | Use |
|---|---|
| Static HTML / plain site | Section A (dropdown) or B (custom buttons) |
| WordPress | Section B in a child theme or snippet plugin (D) |
| React / Next.js / SPA | Section C |
| Electron, Tauri, WebView2 `.exe` | Section B + E |
| Android WebView, Capacitor/Cordova `.apk`, iOS web view | Section B + E |
| Native, non-HTML screens | Not possible: use i18n or a translation API |

Prefer **Section B** (own buttons) for apps and polished designs: it hides Google's look, fits a flag or language toggle in your own style, and remembers the choice.

## A. Basic dropdown (tested 2026-12-29)
```html
<div id="google_translate_element"></div>
<script>
  function googleTranslateElementInit() {
    new google.translate.TranslateElement(
      {
        pageLanguage: "en",            // language the page is written in
        includedLanguages: "en,th,my", // optional; omit to offer all languages
        autoDisplay: false             // don't pop the banner on its own
      },
      "google_translate_element"
    );
  }
</script>
<script src="https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```
Notes:
- The dropdown never lists `pageLanguage` itself. Its first option ("Select language") means "original".
- `layout: google.translate.TranslateElement.InlineLayout.SIMPLE` gives a compact button. `HORIZONTAL` is also accepted. Default is vertical.
- The dropdown's own labels appear in the visitor's browser language, not the page's.
- After a language is chosen, Google adds a toolbar at the top of the page and sets `body { top: 40px }`. Hide it with section B's CSS if needed.

## B. Own language buttons, Google UI hidden (recommended; tested 2026-12-29)
Complete working page (same code as `examples/translate-buttons.html` next to this file). Copy the `<style>`, the `<nav>` and the `<script>` into the target page. Change `PAGE_LANG`, `LANGS` and the buttons. Buttons can show a flag icon (SVG/`<img>`) plus the language name. Use icons, not emoji flags (emoji flags do not render on Windows).

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Translate buttons</title>
<style>
  /* Hide Google's own UI (selectors checked 2026-12-29; they can change: re-check in DevTools) */
  #google_translate_element { display: none; }                         /* Google dropdown */
  body > .skiptranslate, iframe.skiptranslate { display: none !important; } /* top toolbar + popups */
  body { top: 0 !important; }                                           /* undo the 40px push */
  #goog-gt-tt { display: none !important; }                             /* "original text" tooltip */
  .lang-switch[hidden] { display: none; }
  .lang-switch button { font: inherit; padding: 6px 12px; cursor: pointer; }
  .lang-switch button[aria-pressed="true"] { font-weight: 700; outline: 2px solid currentColor; }
</style>
</head>
<body>
<nav class="lang-switch notranslate" translate="no" hidden aria-label="Language">
  <button type="button" data-lang="en">English</button>
  <button type="button" data-lang="th">ไทย</button>
  <button type="button" data-lang="my">မြန်မာ</button>
</nav>
<h1>Welcome to our website</h1>
<p>We help you find what you need, quickly and simply.</p>
<div id="google_translate_element"></div>
<script>
(function () {
  var PAGE_LANG = "en";       // language the page is written in
  var LANGS = "en,th,my";     // languages offered (must match the buttons)
  var STORE = "gt-lang";      // localStorage key: backup for web views that drop cookies

  function cookieLang() {
    var m = document.cookie.match(/(?:^|;\s*)googtrans=\/[^/]*\/([^;]+)/);
    return m ? decodeURIComponent(m[1]) : null;
  }
  function savedLang() { try { return localStorage.getItem(STORE); } catch (e) { return null; } }
  function saveLang(l) {
    try { l === PAGE_LANG ? localStorage.removeItem(STORE) : localStorage.setItem(STORE, l); } catch (e) {}
  }
  function currentLang() { return cookieLang() || savedLang() || PAGE_LANG; }
  function clearCookie() {
    var host = location.hostname, past = "=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/";
    document.cookie = "googtrans" + past;
    if (host) {
      document.cookie = "googtrans" + past + "; domain=" + host;
      document.cookie = "googtrans" + past + "; domain=." + host.replace(/^www\./, "");
    }
  }
  function markActive(lang) {
    document.querySelectorAll(".lang-switch [data-lang]").forEach(function (b) {
      b.setAttribute("aria-pressed", String(b.dataset.lang === lang));
    });
  }
  function applyWhenReady(lang, tries) {   // drive Google's hidden <select>
    var combo = document.querySelector("select.goog-te-combo");
    if (combo && combo.options.length > 1) {
      combo.value = lang;
      combo.dispatchEvent(new Event("change"));
    } else if ((tries || 0) < 50) {
      setTimeout(function () { applyWhenReady(lang, (tries || 0) + 1); }, 100);
    }
  }
  function setLang(lang) {
    if (lang === currentLang()) return;
    saveLang(lang);
    markActive(lang);
    if (lang === PAGE_LANG) { clearCookie(); location.reload(); return; } // back to original
    applyWhenReady(lang);                                                 // no reload needed
  }

  window.googleTranslateElementInit = function () {
    new google.translate.TranslateElement(
      { pageLanguage: PAGE_LANG, includedLanguages: LANGS, autoDisplay: false },
      "google_translate_element"
    );
    var want = currentLang();
    if (want !== PAGE_LANG && !cookieLang()) applyWhenReady(want); // cookie lost: re-apply from storage
    var nav = document.querySelector(".lang-switch");
    nav.hidden = false;           // buttons appear only when the widget really loaded
    markActive(want);
    nav.addEventListener("click", function (e) {
      var b = e.target.closest("[data-lang]");
      if (b) setLang(b.dataset.lang);
    });
  };

  if (!document.querySelector('script[src*="translate_a/element.js"]')) {
    var s = document.createElement("script");
    s.src = "https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit";
    s.async = true;
    s.onerror = function () { /* offline or blocked: buttons stay hidden, page stays usable */ };
    document.body.appendChild(s);
  }
})();
</script>
</body>
</html>
```
How it works:
- Choosing a language sets Google's `googtrans` cookie (`/en/my`), so the choice survives reloads and other pages of the same site.
- `localStorage` keeps a copy for web views where cookies are lost (some app shells, custom URL schemes).
- Choosing the page language clears the cookie (path, host and parent domain) and reloads. That is the only clean way back to the original text.
- If the script cannot load, the buttons stay hidden. Nothing broken shows.

## Protect text that must not change
Add both the standard attribute and Google's class:
```html
<span class="notranslate" translate="no">Example Brand Ltd.</span>
```
Use it on brand names, logos, people's names, addresses, phone numbers, emails, prices, codes, code blocks, and the language buttons themselves.

## C. React / Next.js (not yet tested)
Mount the widget **once** in the root layout, so route changes do not create it again.
```tsx
"use client";
import { useEffect } from "react";

declare global {
  interface Window { googleTranslateElementInit?: () => void; google?: any }
}

export default function GoogleTranslate({ pageLanguage = "en", languages = "en,th,my" }) {
  useEffect(() => {
    window.googleTranslateElementInit = () => {
      const el = document.getElementById("google_translate_element");
      if (el && el.childElementCount === 0) {
        new window.google.translate.TranslateElement(
          { pageLanguage, includedLanguages: languages, autoDisplay: false },
          "google_translate_element"
        );
      }
    };
    if (window.google?.translate) { window.googleTranslateElementInit(); return; }
    if (!document.querySelector('script[src*="translate_a/element.js"]')) {
      const s = document.createElement("script");
      s.src = "https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit";
      s.async = true;
      document.body.appendChild(s);
    }
  }, [pageLanguage, languages]);

  return <div id="google_translate_element" />;
}
```
For own buttons, port section B's `setLang` / `applyWhenReady` into the component.

**Known React crash:** Google replaces text nodes with `<font>` elements. When React later updates that text, it can throw `Failed to execute 'removeChild' on 'Node'` or `insertBefore` and blank the page. Fixes, in order:
1. Wrap text that changes at runtime (counters, conditional strings) in its own element: `<span>{count} items</span>`, not bare text next to other text.
2. Mark live data areas `translate="no"`.
3. Last resort, before React starts (hides the error; it may leave stale text on screen):
```js
if (typeof Node === "function" && Node.prototype) {
  const rm = Node.prototype.removeChild;
  Node.prototype.removeChild = function (child) {
    if (child.parentNode !== this) return child;
    return rm.apply(this, arguments);
  };
  const ins = Node.prototype.insertBefore;
  Node.prototype.insertBefore = function (node, ref) {
    if (ref && ref.parentNode !== this) return node;
    return ins.apply(this, arguments);
  };
}
```
After client-side route changes, new content is translated as it appears, but test that it really is.

## D. WordPress
- Put section A or B in a **child theme** via a `wp_footer` hook, or in a code-snippets plugin. Never edit the parent theme or core files.
- Skip it on `wp-admin`, login, checkout and account pages (`is_admin()`, `is_checkout()`, `is_account_page()`).
- Caching or optimisation plugins may defer or combine the script: exclude `translate_a/element.js` and the inline init script.

## E. Apps: Electron, .exe, .apk, iOS
The widget runs inside any web view that has internet, JavaScript and cookies. Status (2026-12-29): the widget was reported working by the author in an **Electron** app and an **Android APK** web view. Tauri/WebView2, Capacitor/Cordova and iOS are **not yet tested**. Test each new wrapper before relying on it.

General rules for every app shell:
- Serve the HTML from an `http(s)` origin or a registered secure custom scheme, **not `file://`**. Cookies usually do not work on `file://`, so the language choice is lost (section B's `localStorage` copy helps, but a real origin is safer).
- Allow these hosts in the CSP (section F).
- Open Google's "Powered by" link and other external links in the system browser, not inside the app.
- Without internet, hide the switcher (section B does this) and show the original language.

### Electron (Windows .exe, macOS, Linux)
```js
// main.js
const { app, BrowserWindow, protocol, shell } = require("electron");
protocol.registerSchemesAsPrivileged([
  { scheme: "app", privileges: { standard: true, secure: true, supportFetchAPI: true } }
]); // call before app is ready, then serve your files on app:// with protocol.handle
app.whenReady().then(() => {
  const win = new BrowserWindow({
    webPreferences: { contextIsolation: true, nodeIntegration: false, sandbox: true }
  });
  win.webContents.setWindowOpenHandler(({ url }) => {
    if (url.startsWith("https://")) shell.openExternal(url);
    return { action: "deny" };
  });
  win.loadURL("app://local/index.html"); // or your http(s) URL
});
```
- **Security (must):** keep `nodeIntegration: false`, `contextIsolation: true` and `sandbox: true` on any window that loads this remote script. Otherwise a remote script gets full access to the user's PC.
- The default session keeps cookies between runs. If you use `partition`, give it the `persist:` prefix.

### Tauri and other WebView2 .exe apps
- Tauri: add the section F hosts to `app.security.csp` in `tauri.conf.json`. Tauri adds its own CSP, so the hosts must be listed there and not only in a `<meta>` tag.
- WinForms/WPF with WebView2: JavaScript and cookies are on by default. Give it a user-data folder that persists so the choice is remembered.
- The machine needs the WebView2 runtime (built into Windows 10/11).

### Android WebView (.apk)
```kotlin
// AndroidManifest.xml: <uses-permission android:name="android.permission.INTERNET" />
webView.settings.javaScriptEnabled = true
webView.settings.domStorageEnabled = true            // needed for localStorage
CookieManager.getInstance().setAcceptCookie(true)
// Serve bundled HTML from an https origin, not file:///android_asset:
val loader = WebViewAssetLoader.Builder()
    .addPathHandler("/assets/", WebViewAssetLoader.AssetsPathHandler(this))
    .build()
webView.webViewClient = object : WebViewClientCompat() {
    override fun shouldInterceptRequest(v: WebView, r: WebResourceRequest) =
        loader.shouldInterceptRequest(r.url)
}
webView.loadUrl("https://appassets.androidplatform.net/assets/index.html")
// in onPause(): CookieManager.getInstance().flush()  // keep the choice after the app closes
```
Open external links in the browser (`shouldOverrideUrlLoading` → `Intent.ACTION_VIEW`).

### Capacitor / Cordova (.apk, iOS)
- Capacitor serves from `https://localhost` on Android (keep `androidScheme: "https"`) and `capacitor://localhost` on iOS. Cookies on the iOS custom scheme can be unreliable: section B's `localStorage` copy re-applies the language.
- Cordova: add the section F hosts to `<allow-navigation>` / `<access>` and to the CSP `<meta>`.

### iOS WKWebView (native wrapper)
Load from an https origin where possible. JavaScript is on by default. Keep the default persistent data store so the choice is remembered.

## F. Content-Security-Policy
If the site or app sends a CSP, allow these hosts (seen in the network log on 2026-12-29; check the Network tab for more if anything is blocked):
```
script-src  'self' 'unsafe-inline' https://translate.google.com https://translate.googleapis.com https://translate-pa.googleapis.com;
style-src   'self' 'unsafe-inline' https://www.gstatic.com https://translate.googleapis.com;
img-src     'self' data: https://www.gstatic.com https://www.google.com https://translate.google.com https://translate.googleapis.com;
connect-src 'self' https://translate.googleapis.com https://translate-pa.googleapis.com;
frame-src   'self' https://translate.google.com https://translate.googleapis.com;
```
`'unsafe-inline'` is needed for the inline init script. To avoid it, move the init code to a `.js` file, or use a nonce.

## Burmese (`my`) notes
- The page must use Unicode Burmese text and a Unicode Burmese font (not Zawgyi). Google reads and writes Unicode only.
- Burmese lines are taller and wrap more: check buttons, menus and headings for overflow after translating.
- Translating *from* Burmese: set `pageLanguage: "my"` and offer `en,th`.

## Verification (do all; report results)
1. Serve the page locally (`python -m http.server 8765` in a local test folder), not from `file://`.
2. The switcher or dropdown appears; the console shows no errors (no missing `googleTranslateElementInit`, no duplicate script, no CSP blocks).
3. Switch to each offered language (at least `th` and `my`): headings and paragraphs change; `notranslate` / `translate="no"` text does not.
4. Switch directly from one translated language to another (e.g. `th` → `my`).
5. Reload: the chosen language stays. Choose the original language: the original text returns and the `googtrans` cookie is gone.
6. With section B's CSS: no Google toolbar, and no 40px gap at the top.
7. Desktop and phone widths (375 px): nothing overflows. Take screenshots with no private data visible.
8. Apps: also test inside the real wrapper (Electron window, APK on a phone or emulator), including closing and reopening the app.

## Tested facts (2026-12-29, Chromium, localhost)
- `element.js` loads `translate.googleapis.com/.../m=el_main` and a `www.gstatic.com` stylesheet.
- The dropdown is `select.goog-te-combo`. Setting its `value` and dispatching `change` translates, and sets `googtrans=/en/<lang>` (path `/`).
- The toolbar is `body > div.skiptranslate > iframe[id$=".container"]` (40 px high), and Google sets `body { top: 40px }`. The tooltip is `#goog-gt-tt`. Google adds `class="translated-ltr"` and `lang="<target>"` to `<html>`, wraps translated text in `<font>`, and translates `<title>` too.
- `class="notranslate"` and `translate="no"` both kept text unchanged.
- Section A (code copied from this file) passed: dropdown offers th/my, switching translates, toolbar pushes body 40px.
- Section B (code copied from this file) passed: th, th → my, reload keeps my, cookie deleted + reload re-applies my from `localStorage`, en resets and clears cookie and storage, phone width OK, unreachable script URL leaves the buttons hidden and the page usable.
- Electron app and Android APK web view: reported working by the author (2026-12-29; exact wrapper settings not recorded).
- Not tested yet: section C (React), D (WordPress), Tauri/WebView2, Capacitor/Cordova and iOS in section E, F (full CSP). Test before relying on them, then add the result here.
