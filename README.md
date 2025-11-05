# Project: Meme App (Emotion-Based Meme Picker)

## Description
This project was created as part of the *Frontend Developer Career Path* on Scrimba.  
It is a web application that allows the user to select an emotion and display a meme that matches it.  
The memes are sourced from a data file and filtered based on the selected emotion, with an optional filter to show animated GIFs only.

---

## Features
- Scrollable list of emotion radio options
- Optional toggle for “GIFs only”
- Displays a meme image based on the selected emotion
- Results shown inside a modal window
- Responsive and accessible UI layout

---

## Technologies Used
- HTML5
- CSS3 (Flexbox, layout styling)
- JavaScript (DOM manipulation, event listeners, array filtering)
- ES6 Modules (`type="module"` import style)

---

## Project Structure
project-meme-app/
├── index.html
├── index.css
├── index.js
├── data.js
└── images/     # cat images + GIFs + pumpkin icon



---

## Screenshot
![Meme App Preview](./images/preview.png)


---

## How It Works
1. The emotion options are generated dynamically from `data.js`.
2. The user selects an emotion, optionally enabling the “GIFs only” filter.
3. Clicking **Get Image** filters the meme list and selects one entry to display.
4. The selected meme opens in a modal that can be closed via an overlay button.

---

## What I Learned
- How to separate data from logic using a dedicated data module
- How to dynamically create and update form controls based on data
- How to filter arrays based on multiple conditions
- How to style and control modal windows with JavaScript and CSS

---

## Demo
GitHub Pages: https://caterinada.github.io/project-meme-app/

---

## Author
Caterina De Ambrosis  
Frontend Developer Student – Aulab & Scrimba  
GitHub: https://github.com/CaterinaDA
