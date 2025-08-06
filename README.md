# Zaid Ishaad's Showcase

This is the source code for the personal portfolio website of Zaid Ishaad, a digital creative specializing in UI/UX design, web development, and graphic design. The website is designed to be a dynamic and immersive showcase of his skills and projects, built with modern web technologies and a focus on performance and aesthetics.

---

## Features

-   **Seamless Animated Header:** A fixed header with a dark, blurred background that blends directly into the hero section for a modern, integrated look. It features a smooth, slide-out navigation menu animated with GSAP.

-   **Interactive Parallax Hero Section:** The hero section uses GSAP and ScrollTrigger to create a multi-layered parallax effect on scroll, where the background, headline, and foreground elements move at different speeds, creating a sense of depth.

-   **Dynamic 3D Philosophy Section:** An engaging section featuring a 3D model rendered with **Three.js**. The model rotates gently and is accompanied by scrolling text marquees, creating a highly immersive experience. The rendering is optimized to only run when the section is visible in the viewport.

-   **"Image Reveal on Hover" Feature:** An interactive list of works where hovering over a project title reveals a floating image that follows the cursor, providing a quick and elegant preview of the project.

-   **Scrolling Marquees:** The "Core Competencies" section features a continuously scrolling marquee of skills, creating a dynamic and visually interesting display that is populated from a JavaScript array for easy updates.

-   **Custom Cursor:** A custom-designed cursor that enhances the user experience by changing size and shape when hovering over interactive elements, providing clear visual feedback.

-   **Fully Responsive Design:** The entire website is built with a mobile-first approach using Tailwind CSS, ensuring a seamless and accessible experience across all devices, from small phones to large desktop monitors.

---

## Technologies Used

-   **Frontend:** HTML5, CSS3, JavaScript (ES6 Modules)
-   **CSS Framework:** [Tailwind CSS](https://tailwindcss.com/)
-   **Animations:** [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/) & [ScrollTrigger](https://greensock.com/scrolltrigger/)
-   **3D Graphics:** [Three.js](https://threejs.org/)
-   **Smooth Scrolling:** [Lenis](https://lenis.studiofreight.com/)
-   **Carousel:** [Slick Carousel](https://kenwheeler.github.io/slick/) for the testimonials section.
-   **Form Handling:** Contact form submissions are handled via [Formspree](https://formspree.io/).

---

## System Requirements

This website utilizes modern web technologies, including WebGL for 3D graphics. For the best experience, please refer to the requirements below.

### Minimum Requirements
-   **Browser:** An up-to-date version of Google Chrome, Mozilla Firefox, Safari, or Microsoft Edge with **WebGL 1.0** enabled.
-   **RAM:** 4GB.
-   **GPU:** Integrated graphics (Intel HD Graphics 4000 / AMD Radeon HD 7000 series or newer) with at least **1GB of VRAM**.
-   *Note: On minimum-spec systems, the 3D animations in the "Philosophy" section may run at a lower frame rate.*

### Recommended Requirements (for Optimal Experience)
-   **Browser:** The latest version of Google Chrome or Mozilla Firefox for the best performance and compatibility.
-   **RAM:** 8GB or more.
-   **GPU:** A dedicated graphics card with at least **4GB of VRAM**.
    -   **NVIDIA:** GeForce GTX 1060 or newer.
    -   **AMD:** Radeon RX 580 or newer.
-   *Note: A dedicated GPU will ensure all animations, especially the 3D rendering, run smoothly at 60 frames per second.*

### Expected Resource Usage (Task Manager)
-   **CPU:** Usage will be generally low but may spike briefly during initial page load and when complex animations are triggered by scrolling.
-   **RAM:** The browser tab may consume between **200MB to 700MB** of memory, depending on the browser and other open tabs.
-   **GPU:** The GPU will be actively used for rendering the 3D model and hardware-accelerated CSS animations. Expect to see low but consistent GPU usage, with higher utilization when interacting with the "Philosophy" section.

---

## Styling & Design Philosophy

The design of this portfolio is centered around a dark, modern aesthetic that emphasizes typography, motion, and interactivity.

-   **Color Palette:** A minimalist color scheme of black, white, and gray is used to create a clean and professional look, with vibrant accents of blue and lime green to draw attention to key elements.
-   **Typography:** A combination of bold, sans-serif fonts (`Neue Regrade`, `PowerGrotesk`) for headings and clean, legible fonts (`Work Sans`, `LensGrotesk`) for body text ensures a strong visual hierarchy.
-   **Layout:** The layout is built on a grid system, providing structure and balance to the design. Ample white space is used to create a sense of openness and focus on the content.
-   **Motion:** Animations are used purposefully to guide the user's attention, create a sense of flow, and add a layer of personality to the experience.

---

&copy; 2025 Zaid Ishaad's Showcase. All Rights Reserved.
