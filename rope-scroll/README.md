# 🎯 Rope Scroll Interaction — Hang On

![Preview](./rope-scroll.gif)

> A scroll-driven UI experiment where a character hangs from a rope and reacts to your scroll in real-time.

---

## 🚀 What is this?

This is not a typical landing page.

It’s an **interaction-first experience** where:

* Motion drives the UI
* Scroll controls the narrative
* The interface responds intelligently

As you scroll, a character:

* hangs from a rope
* animates using procedural motion
* dynamically avoids content

👉 The result: a **playful, physics-inspired scroll experience**

---

## ✨ Highlights

* 🎬 Scroll-driven animation engine
* 🧠 Smart collision detection (character dodges content)
* 🪢 Dynamic rope rendering using canvas curves
* 👤 Procedural character animation (no assets, pure code)
* ⚡ Smooth animation loop with requestAnimationFrame
* 🎯 Minimal UI with strong visual focus

---

## 🧱 Tech Stack

![HTML](https://img.shields.io/badge/HTML-5-orange)
![CSS](https://img.shields.io/badge/CSS-3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Canvas](https://img.shields.io/badge/Canvas-API-black)

* Vanilla JavaScript
* Canvas API
* CSS layout + minimal design system

---

## 🧠 Core Concepts

### 🔄 Scroll → Animation Mapping

Scroll position is normalized into a progress value (0 → 1), which drives:

* motion
* transitions
* UI state

---

### 🎯 Collision Detection (Dodge Logic)

The character:

* detects overlap with content
* calculates available space
* moves just enough to avoid collision

---

### 🪢 Rope Physics (Visual Simulation)

* Rope drawn using quadratic curves
* Dynamically bends toward character
* Dimmed when passing behind content

---

### 👤 Procedural Animation

The character is built using:

* arcs (head)
* lines (body, limbs)
* sine functions (natural movement)

👉 No images, no SVG — pure math + canvas

---

## 🎮 How to Run

```bash
git clone <your-repo-url>
cd rope-scroll
open index.html
```

No dependencies. Just open and scroll.

---

## 📌 Roadmap

* [ ] Add vertical descent (true falling effect)
* [ ] Add rope swing physics (inertia + damping)
* [ ] Add depth (scale + perspective)
* [ ] Improve easing (cinematic motion)
* [ ] Convert to React + Framer Motion / GSAP

---

## 💡 Why this exists

Modern UI is no longer static.

The future of frontend is:

* motion-driven
* interaction-first
* storytelling-focused

This project is an experiment in that direction.

---

## 🧪 Part of

**UI Motion Lab**
A collection of creative frontend interaction experiments.

---

## ⭐ If you like this

Give it a star ⭐ and follow for more UI experiments.
