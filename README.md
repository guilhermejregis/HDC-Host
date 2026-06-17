HDC Host

A fully responsive landing page for a web hosting company, built with pure HTML and CSS. The project showcases a modern, clean design with smooth navigation, pricing plans, a domain search section, and a contact form.
Overview

HDC Host is a static marketing website designed to present hosting services to potential customers. It follows a classic SaaS/landing page structure: hero banner, feature highlights, pricing table, a domain availability checker, and a contact form, all wrapped in a consistent dark-and-green color scheme.

Features


Fixed navigation bar with logo and menu links (Home, Pricing, Contact, Login)
Hero section with a full-width background image, title, and subtitle
Feature highlights section with icons for Security, Performance, and 24/7 Support
Pricing table with four plans (Basic, Dedicated, Dedicated Plus, Cloud), each listing storage, email accounts, subdomains, control panel, and support details
Domain search section where users can check the availability of a desired domain
Contact form with name, email, and message fields
Fully responsive layout, adapted for desktops, tablets, and mobile devices


Tech Stack


HTML5 — semantic page structure
CSS3 — styling, layout, and responsiveness (Flexbox/Grid, media queries)


No frameworks or external libraries were used; the entire interface was built from scratch.

Responsiveness

The layout was built with a mobile-first mindset and tested across the following breakpoints:

DeviceBehaviorDesktopFull multi-column layout (pricing cards and feature icons side by side)TabletAdjusted spacing and stacked sections where neededMobileSingle-column layout, stacked navigation and form fields for easier touch interaction

Project Structure

hdc-host/
├── index.html
├── css/
│   └── style.css
├── images/
│   └── (background and icon assets)
└── README.md


Note: adjust this structure to match your actual folder organization.



Getting Started

To run this project locally:


Clone the repository


bash   git clone https://github.com/your-username/hdc-host.git


Navigate into the project folder


bash   cd hdc-host


Open index.html directly in your browser, or use a live server extension (e.g., VS Code's "Live Server") for automatic reloading.


Sections Breakdown

Header — fixed dark navbar with the brand logo and primary navigation links.

Hero — full-width banner image with the company name and tagline, introducing the brand's value proposition.

Why Choose Us — three-column feature block emphasizing security, performance, and customer support.

Plans and Pricing — four pricing cards with monthly rates, plan names, included resources, and a call-to-action button.

Domain Checker — a dedicated dark-themed section prompting users to search for an available domain name.

Contact — a simple form for visitors to send messages, with a stated response time of up to 4 hours.

Footer — copyright information.

Future Improvements


Add JavaScript to validate the contact form and connect it to a backend or email service
Implement real domain availability checking via an API
Add smooth scroll and active link highlighting for navigation
Introduce a dark/light theme toggle


License

This project is open source and available for personal or educational use.


Made with HTML & CSS.
