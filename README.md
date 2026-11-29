# MarketingFlow – Marketing Automation System

MarketingFlow is a responsive, frontend-only marketing automation dashboard built with HTML5, CSS3 and vanilla JavaScript. It demonstrates how a business can organize campaigns, manage subscribers, reuse email templates and review engagement data in one workspace.

## Features

- Dashboard with campaign statistics, engagement charts and quick actions
- Campaign CRUD: create, view, edit and delete campaigns
- Campaign search and filters by status and type
- Email template management with preview
- Subscriber management, segmentation, search, CSV import and export
- Campaign analytics with open and click-rate calculations
- Automation workflow creation, activation and pause controls
- Landing-page listing, preview and management
- Reports with CSV exports and an ROI calculator
- Simulated user profile controls
- Responsive sidebar and mobile layout
- Dark mode
- LocalStorage persistence so changes remain after refreshing the browser

## Tech stack

- HTML5
- CSS3 (responsive layouts and media queries)
- Vanilla JavaScript (DOM manipulation, events, forms and LocalStorage)
- HTML Canvas API for lightweight charts
- Browser File API and Blob API for CSV import/export

## Run locally

1. Download or clone this repository.
2. Open the `index.html` file in a modern browser.
3. For a local development server, open the folder in VS Code and use the Live Server extension.

No database, build process or package installation is required.

## Project structure

```text
MarketingAutomationSystem/
├── index.html
├── style.css
├── app.js
├── README.md
├── project-report.md
├── video-demonstration-script.md
└── assets/
    └── (reserved for future images)
```

## Demo data and limitations

The project starts with sample campaign, subscriber, template, workflow and landing-page records. User changes are stored in the current browser's LocalStorage. This is a learning/demo application: it does not send real emails, connect to an email service provider, authenticate users securely, or publish real landing pages. Login/registration and automation execution are represented as frontend simulations.

## Deploy

### GitHub Pages
1. Push all project files to a public GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for the published URL to appear in the Pages section.

### Netlify
Drag the project folder (or a ZIP containing its files) into Netlify's manual deploy area, or connect the GitHub repository.

## Screenshots to capture

- Dashboard at desktop width
- Campaign list with search/filter visible
- Create campaign modal
- Email templates page
- Subscribers page
- Analytics page
- Automation workflows page
- Mobile view with the navigation menu

## License

Created for educational and internship demonstration purposes.
