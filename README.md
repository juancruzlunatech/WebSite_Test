# WebSite Test API Calls

A small static website built with HTML, CSS, and JavaScript to explore live public APIs from a GitHub Pages deployment. The site includes a home page, an about page, a contact page, and an API explorer page that fetches JSON data from multiple external endpoints.

## Live demo

Open the deployed site here:

https://juancruzlunatech.github.io/WebSite_Test_Api_Calls/

## Features

- Clean and responsive layout
- Navigation across multiple pages
- Centered design for a strong visual balance
- API explorer for multiple public endpoints
- Contact form using browser localStorage
- GitHub Pages compatible static hosting

## Project structure

- `index.html` — landing page
- `about.html` — project information page
- `contact.html` — contact form and saved messages
- `api.html` — interactive API exploration page
- `style.css` — shared styles and layout improvements
- `README.md` — project documentation

## Local development

You can run the site locally with any static file server.

### Option 1: Python

```bash
cd /workspaces/WebSite_Test_Api_Calls
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### Option 2: VS Code Live Server

Open the project in VS Code and use the Live Server extension if available.

## API behavior

The API page uses public endpoints that are CORS-friendly and work from a browser-based static site. Each card fetches live data and displays it in a panel with loading and error handling.

The current endpoints are:

- Random quote: `https://dummyjson.com/quotes/random`
- Random user: `https://randomuser.me/api/`
- Cat fact: `https://catfact.ninja/fact`
- Random Pokémon: `https://pokeapi.co/api/v2/pokemon/{id}`
- Random advice: `https://api.adviceslip.com/advice`
- Random country: `https://restcountries.com/v3.1/all?fields=name,capital,region,flags`

## Notes about browser restrictions

Because this project is hosted as a static site on GitHub Pages, the browser is limited to client-side fetch calls. That means:

- APIs must support CORS
- Some endpoints that require authentication or are blocked by CORS cannot be used directly
- Calls should fail gracefully and display a clear message to the user

## Customization

You can adapt the project by:

- updating the color palette in `style.css`
- adding more cards to `api.html`
- modifying the contact form and message storage behavior in `contact.html`
- changing the navigation links and page titles as needed

## Deployment

This project is already set up for GitHub Pages. To deploy from the repository:

1. Push the project to GitHub.
2. Open the repository settings.
3. Go to Pages.
4. Select the main branch and root folder.
5. Save the settings.

GitHub Pages will publish the site automatically.

## License

This project is provided as-is for learning and demonstration purposes.

## Author

Juan Cruz
