---
title: RENT-KEL
kind: Vehicle rental and booking platform
summary: A booking site where customers rent vans, SUVs and sedans online, and a staff portal that runs the fleet, bookings, payments and live GPS tracking.
client: Renkel Transport Services, Legazpi City
role: UI/UX designer and front-end developer
team: Team of 4
year: 2026
ongoing: true
order: 2
stack: [React, Vite, Tailwind CSS, Node.js, Express, MySQL, Leaflet, Recharts, PayMongo, Figma]
areas: [frontend, design, backend, database]
links:
  demo: https://rent-kel.vercel.app/
figures:
  - value: '2'
    label: apps, a booking site and a staff portal
  - value: '4'
    label: staff roles, each with its own access
  - value: Live
    label: GPS map of the fleet
contribution:
  - Designed the user flows, wireframes, prototypes and screens in Figma, for customers and staff.
  - Built the landing page, the vehicle catalogue and the booking flow in React and Tailwind CSS.
  - Redesigned the GPS tracking, booking management and fleet screens after client reviews.
  - Helped on the back end, syncing bookings from the website into the staff system.
screenshots:
  - src: ./images/rentkel/home.jpg
    alt: Renkel home page with the line of company vans, the headline "Your trip. Our vehicle. Ready when you are." and the pick-up and return date picker
  - src: ./images/rentkel/fleet.jpg
    alt: Fleet spotlight on the home page with the Van tab open, a photo of the Nissan van, its daily rate, the driver fee and its seats, transmission, fuel and doors
  - src: ./images/rentkel/how-it-works.jpg
    alt: How it works, four steps from booking online and paying through GCash to collecting the key and returning the vehicle
---

Renkel rented its vehicles through phone calls, logbooks and spreadsheets. RENT-KEL moves that online: customers book and pay at any hour, and staff see the whole fleet and every booking in one place.

## What it does

- **Booking site:** customers pick dates, browse the fleet by type, choose self-drive or with a driver, and pay in full or a 20% down payment through GCash. A receipt is emailed and they can check their booking any time.
- **Staff portal:** fleet management, bookings with pick-up and return records, payments and refunds, walk-in customers, maintenance status, employee accounts, reports and an audit log.
- **GPS tracking:** each vehicle carries a GPS tracker. Staff see every vehicle on a live map, play back a rental's route with its stops, and a surcharge is added when a rented car is driven into a province outside the service area.
- **Roles:** Super Admin, Admin and Staff each see only what their role allows; revenue figures are hidden from staff on the server, not just on the screen.

## How it works

The front end is React with Vite and Tailwind CSS, built on a design system shared by the booking site and the portal. The back end is Node.js with Express and MySQL, with JSON Web Token sign-in. The server keeps the one connection to the trackers and streams their positions to the portal over Server-Sent Events; Leaflet draws the map and Recharts the charts. Payments go through PayMongo, and receipts are generated as PDFs.
