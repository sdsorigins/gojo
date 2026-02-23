## Description
SAT0RU is a cursed technique visualizer based on the popular anime series, Jujutsu Kaisen 呪術廻戦. It combines the mediapipe library with three.js to recreate cursed techniques from Jujutsu Kaisen. Powered by Gemini 3.

![Demo GIF](https://github.com/user-attachments/assets/8ad2b871-02c0-4b97-95f3-34682e745be0)

## Features

This project utilizes particles to render volume-based cursed techniques:

* **Secret Technique: Hollow Purple**
    * **Visuals:** A chaotic singularity combining attraction and repulsion.
    * **Trigger:** "Pinch" gesture (Thumb + Index touching).
* **Domain Expansion: Infinite Void**
    * **Visuals:** A multi-layered celestial domain featuring a bright event horizon ring, a vertical stream of infinite information, and a deep cosmos background.
    * **Trigger:** "Cross" gesture (Index + Middle fingers crossed).
* **Cursed Technique Reversal: Red**
    * **Visuals:** A blinding white-hot core generating a violent, jagged sphere of repulsive force.
    * **Trigger:** Index finger pointing up.
* **Domain Expansion: Malevolent Shrine**
    * **Visuals:** A dark, ominous aura representing the King of Curses.
    * **Trigger:** Flat hand / Prayer gesture.

## Getting Started

### Prerequisites
You need a modern web browser (Chrome, Edge, Firefox) and a webcam.

### Installation
1.  **Clone the repo**
    ```bash
    git clone [https://github.com/reinesana/SAT0RU.git](https://github.com/reinesana/SAT0RU.git)
    cd SAT0RU
    ```

2.  **Run the project**
    **VS Code:** Install the "Live Server" extension, right-click `index.html`, and select "Open with Live Server".

### Deploying to GitHub Pages

1. Push your repository to GitHub (create the remote and push to `main`).
2. This repository includes a GitHub Actions workflow that will publish the site to GitHub Pages when you push to `main`.

- Ensure the repository default branch is `main` (or edit `.github/workflows/gh-pages.yml` to match your branch).
- After pushing, go to your repository Settings → Pages and point the source to the `gh-pages` branch (the action will create it automatically).

Manual local server (alternative):

```bash
# serve current folder on port 8000
python -m http.server 8000
# then open http://localhost:8000/index.html
```

## Note 

This project was built and powered by **Google Gemini 3**.
