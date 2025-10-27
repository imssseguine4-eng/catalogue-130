
# DarkFlow Blog - Static HTML & CSS Supermarket Savings Blog

This project is a fully functional, static blog website built exclusively with HTML and CSS. It is designed to be a companion blog for the main website, `cataloguethisweek.com`, providing articles, tips, and guides on how to save money at supermarkets in various countries.

The design is a sleek, modern dark theme, and it is fully responsive, adhering to a mobile-first approach. All content is written in Brazilian Portuguese.

## Project Details

*   **Theme:** DarkFlow
*   **Font:** Playfair Display (Headings) & Lato (Body)
*   **Tone of Voice:** Friendly & Casual
*   **Language:** Portuguese (Brazil)

## File Structure

The project is organized into a clean and intuitive file structure:

```
/
├── index.html                  # The main homepage (Início)
├── offers.html                 # Sub-page listing supermarket brands (Ofertas)
├── about.html                  # Sub-page with information about the blog (Sobre)
├── contact.html                # Sub-page with contact information (Contato)
│
├── australia-deals.html        # Full article page for Australia
├── canada-deals.html           # Full article page for Canada
├── germany-deals.html          # Full article page for Germany
├── uk-deals.html               # Full article page for the UK
├── us-deals.html               # Full article page for the US
├── za-deals.html               # Full article page for South Africa
│
├── styles.css                  # Single CSS file for all styling
└── README.md                   # This documentation file
```

## Features

*   **Pure HTML & CSS:** No JavaScript, frameworks, or external libraries are used, ensuring maximum performance and simplicity.
*   **Responsive Design:** The layout is built with CSS Grid and Flexbox, providing an optimal viewing experience on all devices, from mobile phones to desktops.
*   **SEO Optimized:**
    *   Semantic HTML tags (`<header>`, `<main>`, `<article>`, `<aside>`, `<footer>`, etc.) are used throughout.
    *   Each page has a unique `<title>`, meta description, and meta keywords, all in Portuguese.
    *   A clear heading hierarchy (`<h1>`, `<h2>`, `<h3>`) is maintained on all pages.
    *   Internal linking structure is implemented to connect related content.
*   **Consistent UI/UX:** A consistent header, navigation, and footer are present on all pages, creating a seamless user experience.
*   **Modern Aesthetics:** The 'DarkFlow' theme provides a professional, dark-mode look with a well-defined color scheme, modern typography, and smooth hover effects.

## How to Use

1.  **Deployment:** To deploy this website, simply upload all the files (`.html`, `.css`) to any static web hosting provider (e.g., GitHub Pages, Netlify, Vercel, or a traditional web server).
2.  **Customization:**
    *   **Colors & Fonts:** Open `styles.css`. The theme's colors, fonts, and other core design elements are defined as CSS variables at the top of the file in the `:root` selector. Changing these variables will update the look and feel across the entire site.
    *   **Content:** Edit the `.html` files directly to change text, images, and links. The content is structured logically, making it easy to update.
3.  **Adding New Articles:**
    *   Create a new HTML file (e.g., `novo-pais-ofertas.html`).
    *   Copy the structure from an existing article page (like `australia-deals.html`) to maintain consistency.
    *   Update the content within the new file: title, meta tags, article header, and body content.
    *   Go to `index.html` and add a new `<article class="article-card">` to the `.articles-grid` section, linking to your new file.
    *   Update the "Related Articles" (`Artigos Relacionados`) sidebars on other article pages to include a link to your new article.
