# ClientSphere — Advanced Client Management System

ClientSphere is a polished, responsive client relationship management (CRM) demonstration featuring two portals in one static web application: a public **Client Portal** and a team-facing **Client Management Portal**. Built with HTML5, CSS3 and Vanilla JavaScript, it is designed for GitHub Pages.

## Live website

After publishing, your website will be available at:

`https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

The public landing page and Client Portal open automatically at the website URL. Select **Team workspace** in the top navigation to open the admin login.

## Demo admin login

| Portal | Username | Password |
|---|---|---|
| Client Management Portal | `admin` | `Sphere@2026` |

**Important:** These are demonstration credentials stored in frontend JavaScript. They are visible in the source and can be bypassed. This is not secure authentication.

## Public Client Portal

- Public landing page with platform overview and feature highlights.
- Enquiry form for new business, consultation, service, partnership and support requests.
- Capture client name, company, email, phone, enquiry type, budget and message.
- Generate a unique enquiry reference ID.
- Check a submitted enquiry's demo status using its reference ID.
- Responsive interface for desktop, tablet and mobile.

## Client Management Portal

- Demo admin login and sign-out.
- Dashboard summary for clients, enquiries, projects and invoices.
- Client directory generated from enquiry submissions, with search.
- Enquiry and lead pipeline: New, Contacted, Qualified, Won and Lost.
- Update enquiry status and remove demo records.
- Create projects with client, deadline and priority.
- Project stages: Planning, In Progress, On Hold and Completed.
- Create tasks and follow-ups, assign an owner, set due dates and mark tasks done.
- Create invoice records, track due dates and mark invoices paid or unpaid.
- Calendar-style combined list of project, task and invoice due dates.
- Support ticket creation, priority and status tracking.
- Internal client notes linked by client email.
- Reports overview with pipeline and workspace totals.
- Search client and enquiry records.
- Export all workspace data to JSON.
- Restore a compatible JSON backup.
- Clear browser demo data.

## Technology stack

| Category | Technology | Purpose |
|---|---|---|
| Structure | HTML5 | Page structure and forms |
| Styling | CSS3 | Responsive design and dashboard layout |
| Programming | Vanilla JavaScript | CRM interactions and data management |
| Browser storage | LocalStorage | Persist demo records in the current browser |
| Session | sessionStorage | Demo login session |
| Backup | JSON | Export and restore workspace data |
| Fonts | Google Fonts | Manrope and DM Sans |
| Hosting | GitHub Pages | Static website publishing |

## Project files

```text
ClientSphere-Client-Management-System/
├── index.html
├── style.css
├── app.js
├── README.md
├── DESCRIPTION.txt
└── .nojekyll
```

## Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html` or open it in a modern browser.
4. The public portal appears first. Select **Team workspace** to access the admin demo.

No PHP, MySQL, Node.js, build command or package manager is required.

## Deploy on GitHub Pages

1. Create a new repository on GitHub.
2. Upload all project files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/(root)` folder.
6. Click **Save**.
7. Wait for GitHub Pages to publish the site.
8. Open the URL shown in the Pages section.

## Data storage and limitations

- Records are stored in the current browser's LocalStorage.
- Data is not shared or synchronized between visitors, browsers or devices.
- A public enquiry submitted on another person's device will not automatically appear in your admin dashboard.
- GitHub Pages hosts static files; it does not run a backend or provide a shared database.
- Clearing browser data may erase records. Export JSON backups regularly.
- The enquiry lookup only works for records saved in the same browser.
- No real email/SMS messages, payment processing, invoice delivery or external calendar synchronization is connected.
- Use fictional demonstration information only.

## Security notice

The admin credentials and application logic are client-side. Anyone can inspect the source or bypass the login. LocalStorage is not a secure database. Do not store real client personal information, confidential contracts, financial records or sensitive business data. A production CRM requires secure server-side authentication, role-based authorization, a centralized database, encrypted transport, audit logging, access controls and reliable backups.

## Future improvements

- Secure backend authentication, multi-user accounts and role-based permissions.
- Central database with real-time synchronization across devices.
- Individual client login and private client dashboard.
- Email/SMS notifications and automated follow-up reminders.
- Client communication timeline and file/document attachments.
- Advanced sales forecasting, lead scoring and conversion analytics.
- Kanban project boards, milestones, time tracking and team collaboration.
- Full calendar with meeting scheduling and calendar integrations.
- PDF quotations, contracts and invoices.
- Payment gateway and accounting software integration.
- Advanced support ticketing, SLA tracking and knowledge base.
- Client satisfaction surveys, feedback and relationship health scoring.
- CSV import/export and third-party CRM integrations.
- Multi-language support, accessibility enhancements and automated tests.

## Developer

- Developer: [Add your name]
- GitHub: [Add your GitHub profile]
- Email: [Add your email address]

## License

This project is provided for educational and demonstration purposes. No specific open-source license has been assigned.

---

Built with care using HTML, CSS and JavaScript.
