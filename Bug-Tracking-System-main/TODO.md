# Admin Dashboard Functionality & Validation Tasks

## Overview
Add validation and functionality to admin dashboard page (templates/admin-dashboard-enhanced.html) to ensure all buttons work properly and redirects are correct.

## Tasks
- [ ] Update sidebar navigation hrefs to point to correct Flask routes (/admin, /user-management, /reports)
- [ ] Fix header notification bell (remove incorrect /logout href, add JS alert for future notifications)
- [ ] Add client-side search functionality to filter recent bugs and users tables
- [ ] Update chart action buttons (Week/Month/Year) to JS functions that change active state and update chart data
- [ ] Add export button functionality to download stats as CSV
- [ ] Fix user table action links (Edit/View) to open modals or redirect properly
- [ ] Add JS modals for user edit/view actions with basic validation
- [ ] Ensure all redirects work via existing backend routes with @require_role protection
- [ ] Test all buttons and redirects after changes

## Files to Edit
- templates/admin-dashboard-enhanced.html (main changes: links, JS additions)
- app.py (minor: verify routes, no edits needed)

## Dependencies
- Existing Flask routes: /admin, /user-management, /reports, /bugs, /bug/<id>, /logout
- Chart.js already included
- Jinja data from backend (stats, recent_bugs, recent_users)

## Followup
- Run app.py and test as admin user
- Verify search filters tables, buttons trigger actions, redirects work
- If issues, check MongoDB connection or add server-side routes if needed
