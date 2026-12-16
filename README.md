# Campaign Studio

Campaign Studio is a browser-based workspace for building AI-assisted campaign strategies and social media plans. It turns a campaign brief into positioning, audience hypotheses, content pillars, creative concepts, a multi-day content calendar, prompt guidance, and illustrative analytics.

**Live demo:** https://campaign-studio-ai-assisted-creativ-alpha.vercel.app

## Features

- **Campaign brief builder** - capture brand, campaign, audience, industry, objective, reach, duration, and research notes.
- **Strategy workspace** - generate positioning, audience segments, consumer insight hypotheses, and content pillars.
- **Creative studio** - create structured post concepts for the first days of the campaign.
- **Content calendar** - plan formats, headlines, captions, visual briefs, and status updates across 3-30 days.
- **Prompt lab** - review and copy a structured prompt for use with an external AI tool.
- **Analytics** - enter actual reach and engagement metrics and calculate basic performance rates.
- **Local persistence** - save the current campaign in the browser with `localStorage`.
- **Exports** - download campaign data as JSON or the content calendar as CSV, and print or save as PDF.
- **Responsive interface** - works across desktop and mobile layouts.

## How it works

Campaign Studio is a fully static application. The main experience in `index.html` uses built-in JavaScript profiles and rule-based generation logic; it does not send brief data to a live AI service or an external API.

Industry detection can happen automatically from the campaign name and research notes. You can also select a profile manually for Beauty, Technology, Food, Education, Sustainability, Empowerment, or General campaigns.

The generated insights are planning hypotheses and creative starting points, not verified market research or guaranteed performance forecasts.

## Getting started

No installation or build step is required.

### Open locally

Clone the repository and open `index.html` directly in a browser:

```bash
git clone https://github.com/vedikakhochare/Campaign-Studio-AI-Assisted-Creative-Strategy-Social-Media-Planning-Platform.git
cd Campaign-Studio-AI-Assisted-Creative-Strategy-Social-Media-Planning-Platform
open index.html
```

On Linux, use `xdg-open index.html`; on Windows, use `start index.html`.

For a local web server, either extension-based Live Server or one of these commands can be used:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Using Campaign Studio

1. Complete the campaign brief in the left workspace or open the **Campaign brief** page.
2. Choose the industry manually or use **Auto detect**.
3. Select an objective and enter a target reach and campaign duration.
4. Select **Generate campaign** to populate every module.
5. Edit calendar captions and update status values as work progresses.
6. Enter actual campaign metrics in **Analytics** for local rate calculations.
7. Export JSON or CSV data, or use **Print / PDF** for a printable view.

Campaign data remains in the current browser. Clearing site storage removes the saved campaign.

## Project structure

```text
.
├── index.html  # Complete UI, styles, campaign profiles, and application logic
└── README.md   # Project documentation
```

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- Blob-based JSON and CSV downloads
- No runtime dependencies or backend

## Deployment

The project is deployed as a static site on Vercel. A compatible static host can serve the repository directly without a build command:

- Build command: none
- Output directory: repository root
- Entry file: `index.html`

## Data and privacy

Campaign data is stored only in the browser using `localStorage`. The application does not provide account authentication, cloud storage, live AI requests, or analytics API integrations.

## License

No license file is currently included. All rights remain with the repository owner unless a license is added.
