# 🚀 OneCompiler Ultra - Hybrid Cloud Engine

A high-performance, single-file HTML online code editor, compiler, and web app runner. Engineered with a mobile-first philosophy, this IDE empowers developers to write, test, and deploy HTML, CSS, and JavaScript structures instantly from any smartphone web browser or Android WebView environment (like AppsGeyser) without needing a PC.

## 🔗 Live Production Site
👉 **[Click Here to Launch the IDE](https://your-github-username.github.io/your-repository-name/)**

---

## ✨ Features

* **Multi-Tab Layout Core:** Switch seamlessly between tracking panels for `index.html`, `styles.css`, and `script.js` with active state retention.
* **Smart Hybrid Deployment:** Completely bypasses CORS restrictions and token limits. Automatically attempts a true public cloud server database push; if blocked by an app container or offline environment, it instantly fails over to a robust Base64 client-side URL-hash compilation engine.
* **Dual-Engine Routing:** The single `index.html` file acts as both the developer creator workspace and the end-user rendering screen. If a query string is present (`?site=site_id`), the interface completely collapses to serve the compiled deployment page full-screen.
* **Developer Utilities:** Includes an optimized lines-gutter numbering module, a master layout reset trigger, and click-to-copy target automation.

---

## 🛠️ Step-by-Step GitHub Pages Setup (Fixing 404 Errors)

To ensure GitHub hosts this single-file app globally without dropping connection routes or rendering 404 screens, configure your files exactly like this:

### 1. File Naming Rules
Your repository root must contain your core application file named **exactly** `index.html` in all lowercase letters. If it is capitalized (`Index.html`) or named anything else, GitHub Pages will throw a 404 error.

### 2. Enable the Pages Pipeline
1. Go to your project repository page on GitHub.
2. Click the **Settings** gear icon in the top horizontal menu bar.
3. Scroll down the left navigation panel to the **Code and automation** section and click **Pages**.
4. Under **Build and deployment -> Source**, select `Deploy from a branch`.
5. Under **Branch**, change the dropdown layout tracking option from `None` to **`main`** (or `master`). Leave the directory folder path option as `/(root)`.
6. Click the **Save** button.

### 3. Verification Tracking
Click the **Actions** tab at the top of your repository. Once the active background workflow script displays a green checkmark next to `pages-build-deployment`, your application link is live!
