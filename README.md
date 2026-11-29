# Marcus Wiggs

**I build custom software and AI-assisted workflows that let small businesses and organizations run on their own tools instead of renting someone else's.**

Founder of [Veteran Webworks](https://goveteranwebworks.com) · U.S. Army veteran, Staff Sergeant · B.S. Computer Science candidate at National University

---

## What I'm building now

**Direct online ordering for a local burger and malt shop**
Customers place pickup orders on the restaurant's own website, so the shop no longer depends on a third-party ordering platform to take them.
Status: feature-complete in a staging environment and in pre-launch testing. The code is private client work; a public case study with the architecture, screenshots, and results will be posted here after launch.

- **Deliberately small:** no framework, no build step, no database, and one runtime dependency. Hand-written HTML, CSS, and JavaScript on the front end; a single Node.js service behind Nginx on the back end.
- **Live order board for staff:** an installable web app for phones and tablets that receives new orders in real time over Server-Sent Events and sounds an alert.
- **Simple, durable storage:** orders are written to disk as JSON with atomic writes, alongside an append-only audit log that supports undo.
- **Role-based staff access:** separate owner and staff roles, with an extra confirmation step for sensitive changes such as prices and hours.
- **Tested before every deploy:** unit and integration tests plus end-to-end browser tests (260+ checks) run in GitHub Actions. Lighthouse CI blocks any change that drops accessibility below 95.
- **Guarded releases:** every push deploys to staging automatically; production requires a passing test run and a manual approval.
- **Locked-down hosting:** runs on Linux on AWS as a restricted, resource-limited system service with automatic HTTPS certificates.

`Node.js` `JavaScript` `HTML/CSS` `PWA` `Server-Sent Events` `Nginx` `Linux` `AWS EC2` `GitHub Actions` `Puppeteer` `Lighthouse CI`

**Online presence and workflow tools for churches**
Early-stage work with several churches on improving how they show up online and on using AI to take routine tasks off staff and volunteers.
Status: discovery and planning.

---

## Selected work

**Foxtail Travel Website**
Multi-page site for a travel business with service pages, a blog, and inquiry forms. Includes documented URL redirects and React Router routes served through Nginx.
`React` `TypeScript` `Tailwind CSS` `Nginx` `Flask`

**[Flask Task Manager](https://github.com/MarcDev357/flask-task-manager)**
Groups tasks into Overdue, Today, and Upcoming, with filters for date, priority, and status.
`Python` `Flask` `SQLite`

**[My Trip Log](https://github.com/MarcDev357/TripLog)**
Travel planner with multi-step forms, using Post-Redirect-Get to prevent duplicate submissions.
`C#` `ASP.NET Core MVC` `Entity Framework Core`

**[System Health Checker](https://github.com/MarcDev357/system-health-checker)**
Bash script that reports on the health of a Linux system.
`Bash` `Linux`

---

## How I work

- I start from the business problem: what is costing the owner time or money, and what is the smallest system that fixes it.
- I build with AI tooling, including Claude Code, as part of my daily workflow, and I own what ships: I review it, test it, and deploy it myself.
- I run what I build. Client sites live on infrastructure I manage, so I see what happens after launch.
- Fifteen years in the Army taught me to plan, document, and finish.

---

## Toolbox

| Area | Tools |
|---|---|
| Web interfaces | HTML, CSS, JavaScript, TypeScript, React, Tailwind CSS |
| Applications and data | Node.js, Python, Flask, PHP, C#, ASP.NET Core, SQL, API integration |
| Testing and deployment | Playwright, Puppeteer, Lighthouse CI, GitHub Actions, Git, Bash, Linux, systemd, Nginx, AWS EC2 |

---

## Get in touch

- LinkedIn: [linkedin.com/in/marcus-wiggs](https://linkedin.com/in/marcus-wiggs)
- Email: info@goveteranwebworks.com
- Website: [Veteran Webworks](https://goveteranwebworks.com)
