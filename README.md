# My Portfolio

Personal portfolio website showcasing my background, skills, experience, and projects. It is a static site, responsive for desktop, tablet, and mobile.

Live site: [portfolio-pitergomes.vercel.app](https://portfolio-pitergomes.vercel.app/)

## Features

- Single-page layout with Home, About, Portfolio, Focus, and Contact sections
- About section with skills, education, and professional experience
- Projects carousel with arrow and keyboard navigation
- Contact form powered by Formspree
- Downloadable CV (PDF)
- Responsive design

## Tech Stack

- HTML5, CSS3, and vanilla JavaScript
- Font Awesome, Simple Icons, and Remix Icon
- Formspree (contact form)
- Vercel (hosting)

## Project Structure

```text
my-portfolio/
├── index.html      # Page markup and content
├── css/style.css   # Styles and responsive rules
├── js/script.js    # Navigation, resume tabs, and carousel
└── images/
    ├── favicon/    # Favicons, app icons, and web manifest
    ├── profile/    # Profile photo
    ├── projects/   # Project screenshots for the carousel
    ├── skills/     # Custom skill icons
    └── piter-gomes-cv.pdf
```

## Running Locally

No build step is required. Clone the repository and serve the folder with any static server:

```bash
git clone https://github.com/pitercoding/my-portfolio.git
cd my-portfolio
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Author

**Piter Gomes** — Computer Science Student (7th Semester) and Full-Stack Developer

[Email](mailto:piterg.bio@gmail.com) | [LinkedIn](https://www.linkedin.com/in/piter-gomes-4a39281a1/) | [GitHub](https://github.com/pitercoding)

## License

Released under the [MIT License](LICENSE).
