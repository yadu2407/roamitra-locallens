# Implementation notes

I built LocalLens as a small, complete front-end prototype because the assignment asks for a simple working version using HTML, Bootstrap 5 and JavaScript, with sample data and responsive design.

The main interaction is a discovery flow: search a destination, narrow the list with category filters, inspect an experience, and save interesting places. The saved list uses localStorage so the interaction survives a page refresh without requiring a backend.

I used cards to make each recommendation scannable, and a detail modal to keep the initial page compact while still exposing practical context such as suggested visit time, budget and a local tip. The sample content is deliberately labelled as illustrative.

## What I would improve next
1. Connect a backend/API for verified place data, current opening hours and price updates.
2. Add accounts and cloud-synced wishlists so saved places work across devices.
3. Let verified local contributors submit recommendations, with moderation and reporting.
4. Add maps, distance estimates, accessibility details and public-transport guidance.
5. Run usability tests with first-time travellers and local residents, then improve the discovery filters based on observed behaviour.
