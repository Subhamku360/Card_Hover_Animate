# 🎨 Interactive Flex Panels UI

A modern, full-screen **interactive image panel layout** built using **HTML and SCSS**.
Each panel smoothly expands on hover, creating an immersive and elegant user experience.

---

## ✨ Preview

A flexbox-based layout where:
- Panels share equal width by default
- Hovering over a panel expands it smoothly
- High-quality background images enhance visual appeal

Perfect for **landing pages, galleries, portfolios, and UI experiments**.

---

## 🚀 Features

- Full-screen responsive layout
- Smooth hover animations using `cubic-bezier`
- Clean SCSS architecture with mixins
- Flexbox-powered dynamic resizing
- High-resolution background images
- Minimal & modern UI

---

## 🛠️ Tech Stack

- **HTML5**
- **SCSS (Sass)**
- **CSS Flexbox**

---

## 📂 Project Structure

📦 interactive-flex-panels
┣ 📜 index.html
┣ 📜 style.scss
┗ 📜 style.css


---

## 🧠 How It Works

- `.main` is a flex container occupying full viewport height
- Each `section` uses `flex: 1` for equal width
- On hover:
  - `flex-grow: 2` expands the hovered panel
  - Smooth transition applied using `cubic-bezier`
- Background images are applied using `nth-child`

---

## 🧩 SCSS Highlights

```scss
@mixin center(){
    display: flex;
    justify-content: center;
    align-items: center;
}

