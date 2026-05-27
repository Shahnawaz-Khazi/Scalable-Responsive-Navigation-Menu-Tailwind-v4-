# Scalable Responsive Navigation Menu (Tailwind v4)

A highly optimized, fully responsive, and heavily scalable navigation menu component built with the latest **Tailwind CSS v4** and vanilla JavaScript. 

Designed to be dropped straight into any web project, this menu handles the complex transitions and state-management of multi-level navigation elegantly, without relying on heavy external UI frameworks like React or Vue.

## ✨ Features

* **Tailwind CSS v4 Standard:** Utilizes modern v4 syntax (e.g., `size-6`) and the new browser-native build process.
* **Fully Responsive:** Flawlessly transitions from a robust desktop dropdown layout to a mobile-friendly hamburger menu.
* **Smooth CSS Grid Animations:** Uses advanced `grid-template-rows` transitions for buttery-smooth mobile accordion slide-downs—pushing page content naturally instead of overlaying it.
* **Scalable Architecture:** Want to add more dropdowns? Just duplicate the HTML block. The event-delegated vanilla JavaScript handles new elements automatically without code changes.
* **Dynamic Active States:** Automatically detects the current page URL and smartly highlights both the active sub-menu item and its parent folder.
* **Accessibility Minded:** Implements proper `aria-expanded` toggling and state management for screen readers.

---

## 🚀 Live Demo
*(Note: Replace this link with your GitHub Pages or live deployment URL)*
[View Live Demo](#)

---

## 🛠️ Usage & Installation

Because this component uses Tailwind v4's browser script, it works completely zero-build out of the box for static sites.

1.  **Clone or Download:** Clone this repository or copy the code from `index.html`.
2.  **Paste into your project:** Insert the `<header>` block into your site.
3.  **Ensure Tailwind is running:** If you are using a build tool, ensure your Tailwind v4 config is set up. If you are using static HTML, keep the CDN link in the `<head>`:
    ```html
    <script src="[https://unpkg.com/@tailwindcss/browser@4](https://unpkg.com/@tailwindcss/browser@4)"></script>
    ```
4.  **Include the JavaScript:** Copy the `<script>` tag at the bottom of the file to enable dropdowns, mobile sliding, and active-link tracking.

---

## 🔗 Active Link Routing & Testing Locally

The vanilla JavaScript in this component automatically matches the browser's current URL to the `href` attribute of your links. When it finds a match, it applies the active styling to that specific menu item and highlights its parent dropdown folder so users know exactly where they are.

### Important Developer Notes for Styling:
* Top-level links (like Home) must have the `top-level-link` class to receive the correct text-only highlight.
* Sub-menu links just need the `nav-link` class to receive the full background-block highlight.

### To Test This Feature Locally:

Since the links point to actual HTML pages (e.g., web-development.html, seo.html), you will need to create those physical files to see the active state in action without hitting a "File Not Found" (404) error.

* Create your main `index.html` file and paste the complete navigation code inside.
* Duplicate that file and rename the copies to match the links in the navigation (e.g., `web-development.html`, `blog.html`, `contact.html`).
* Open any of them in your browser and click around the navigation. You will seamlessly jump between pages, and the script will automatically highlight the correct active tab based on the file you are currently viewing!
---

## 🏗️ How to Customize

### Adding a new Dropdown Menu
This menu is built on a class-based JavaScript query system. To add a new dropdown to the desktop or mobile view, you do not need to touch the JavaScript. 

Simply copy an existing `dropdown-parent` block and change the links:

```html
<div class="relative flex items-center h-full dropdown-parent">
  <button type="button" class="desktop-dropdown-btn flex items-center gap-1 text-gray-600...">
    New Category
    </button>
  <div class="desktop-dropdown-menu hidden absolute left-0 top-full mt-1...">
    </div>
</div>
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.
