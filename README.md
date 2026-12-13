# Database Access Governance System

A browser-based prototype for exploring database access governance workflows.

## Features

- Demo sign-in for Administrator, Employee, and Auditor roles
- Dashboard with access, request, and risk summaries
- User management and permission inspection
- Database explorer for sample MySQL, PostgreSQL, MongoDB, SQL Server, and Oracle environments
- Access requests and approval workflow
- Time-limited (JIT) access and emergency-access simulations
- Risk monitoring, audit logs, CSV exports, and rule-based assistant

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

The page loads React, Tailwind CSS, and Chart.js from public CDNs, so an internet connection is needed for those libraries.

## Important prototype limitations

- Sign-in is a role-selection demo, not real authentication.
- The database records and permissions are sample data stored in the browser's LocalStorage.
- No real database is connected and no actual permissions are granted or revoked.
- The "AI Assistant" uses simple rules over sample data; it is not a live AI security scanner.

## Suggested GitHub Pages deployment

In the GitHub repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save. After GitHub Pages finishes deploying, the public site URL will appear in that Pages section.
