# 🚁 Neon Drone Delivery Button

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

> A high-fidelity UI micro-interaction concept featuring a drone delivery sequence with neon aesthetics.

![Drone Delivery Demo](./demo.gif)
*(Note: If you haven't added the GIF yet, this image won't load. Record your screen and save the file as demo.gif in this folder)*

## ✨ Features

* **Neon Glow Effects:** "Option A" styling utilizing multi-layered CSS `drop-shadow` filters for a cyberpunk aesthetic.
* **Complex SVG Animation:** Custom SVG pathing for the drone arms, body, and package.
* **4-Stage State Management:**
    1.  **Checkout:** Idle state.
    2.  **Processing:** Drone takeoff and neon activation.
    3.  **Delivering:** Horizontal flight simulation.
    4.  **Delivered:** Package drop and return to base.
* **Pure CSS/JS:** No external animation libraries (like GSAP) used. Lightweight and performance-focused.

## 🛠️ Installation & Usage

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/drone-delivery-button.git](https://github.com/yourusername/drone-delivery-button.git)
    ```

2.  **Open the project**
    Simply navigate to the folder and open `index.html` in your preferred browser.

## 📂 Project Structure

```text
├── index.html   # Structure and SVG definitions
├── style.css    # Animations, Keyframes, and Neon Effects
└── script.js    # Event listeners and state class toggling
