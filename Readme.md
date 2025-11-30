# 🚀 Advanced CSS Anchor Positioning - Interactive Hover Effect

This project demonstrates the **new CSS Anchor Positioning API**, allowing elements to position themselves relative to another element without JavaScript.
The effect highlights boxes on hover and moves a floating panel (`.anchor`) dynamically based on the hovered element’s anchor points.

---

## 🌐 Live Demo

👉 **Live Link:** [https://dileep-kumawat.github.io/Advanced-CSS-Anchor-Positioning/](https://dileep-kumawat.github.io/Advanced-CSS-Anchor-Positioning/)

---

## 🎥 Preview

Add your GIF here:

![Preview GIF](./preview.gif)

---

## ✨ Features

* ⚡ Pure **CSS-only** interactive effect
* 🎯 Uses **CSS Anchor Positioning API**
* 🖱️ Smooth hover effects for each box
* 🎨 Clean UI with a dark theme
* 🧱 Works without any JavaScript

---

## 📁 Project Structure

```
index.html
```

---

## 🧠 How It Works

### ✔ Anchor Name

Each `.box` uses:

```css
anchor-name: --myanchor;
```

The `.anchor` element then positions itself relative to whichever box is active.

### ✔ Positioning via Anchor API

```css
position-anchor: --myanchor;
top: anchor(top);
right: anchor(right);
left: anchor(left);
bottom: anchor(bottom);
```

This allows the `.anchor` panel to **follow the hovered box** dynamically.

---

## 🖼️ Code Snippet (HTML)

```html
<main>
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
    <div class="box">Box 4</div>
    <div class="box">Box 5</div>
    <div class="anchor"></div>
</main>
```

---

## 🎨 Code Snippet (CSS)

```css
.anchor {
    position: absolute;
    position-anchor: --myanchor;
    top: anchor(top);
    right: anchor(right);
    left: anchor(left);
    bottom: anchor(bottom);
    background-color: #181A1B;
    pointer-events: none;
    border-radius: 10px;
    transition: all .3s linear;
}
```

---

## 🚀 Getting Started

1. Clone the repo

   ```bash
   git clone https://github.com/Dileep-kumawat/Advanced-CSS-Anchor-Positioning.git
   ```
2. Open `index.html` in your browser
3. Hover over the boxes and enjoy the effect!

---

## 🧑‍💻 Author

**Dileep**
Made with 💖 & JavaScript.
- 📧 [dileepkumawat525@gmail.com](mailto:dileepkumawat525@gmail.com)
- 🔗 [LinkedIn](https://www.linkedin.com/in/dileep-kumawat/)

---

## 📄 License

This project is open-source and free to use.