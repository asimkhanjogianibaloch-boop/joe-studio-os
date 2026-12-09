# Joe — Creative Studio OS

A lightweight, single-page creative operations workspace for freelancers and small creative studios.

## Open Joe

**[Launch Joe — public web preview](https://rawcdn.githack.com/asimkhanjogianibaloch-boop/joe-studio-os/f5fdb7858f5b43ab9e010b23657368e64f8e2d18/index.html)**

The preview is delivered through raw.githack's CDN from this exact Git commit. The service may show a confirmation screen before opening HTML and is an independent third-party host.

## Features

- Command Center dashboard
- Client CRM and project tracking
- Timed storyboard builder with voiceover word count, estimated WPM, and CSV export
- Structured AI video prompt laboratory
- Task workflow and deadlines
- Income, expenses, and unpaid balance tracking
- Asset reference and usage-rights catalogue
- Final delivery quality-control checklist
- Creative playbook and JSON backup/restore

## Run locally

Open `index.html` in a modern browser. No build step or package installation is needed.

## Data, privacy, and limitations

- Each visitor's records are stored in that visitor's own browser using `localStorage`.
- This is a local-first tool: it does **not** send records to a shared server or synchronize between devices.
- Avoid storing sensitive personal, financial, or client-confidential information on shared/public computers.
- Export JSON backups regularly. Clearing browser data can remove saved records.
- The prompt laboratory drafts prompts; it does not call an AI video generator.
- It does not connect to Premiere Pro, email, payment processors, or external client accounts.

## Public hosting

The repository is public. GitHub Pages deployment is not enabled yet because the GitHub integration currently receives a permissions error when trying to create the Pages site. The public preview link above is an interim static-hosting route.

## License

Released under the MIT License. See `LICENSE`.
