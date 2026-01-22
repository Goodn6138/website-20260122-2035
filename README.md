# Simple Flask Website

This repository contains a minimal Flask web application that demonstrates basic routing, template rendering, and a contact form.

## Files
- **app.py** – The Flask backend with routes for home, about, contact (GET/POST), and a thank‑you page.
- **templates/index.html** – Home page with navigation links.
- **templates/about.html** – Simple "About" page.
- **templates/contact.html** – Contact form that posts to `/contact`.
- **templates/thank_you.html** – Confirmation page shown after form submission.
- **requirements.txt** – Lists the Python dependency (`Flask`).
- **README.md** – This documentation.

## How to Run
1. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Start the application:
   ```bash
   python app.py
   ```
3. Open your browser and navigate to `http://127.0.0.1:5000/`.

The site includes:
- A home page (`/`)
- An About page (`/about`)
- A Contact page (`/contact`) with a form that redirects to a thank‑you page upon submission.

Feel free to extend the templates or add database/email functionality as needed.
