# Dot Bookstore: Website Overhaul Proposal
Author: Mohammed Abdelhakim · Group 3 · 1 Jan 2027

## 1. Today’s site what it has, and 3 problems from your audit
The current Dot Bookstore site is a simple static page with a hero section and footer. Based on the Lighthouse audit of my live page, the site performs well in Performance (100) and Accessibility (100), but has minor issues in Best Practices (96) and SEO (90). The main problem is the missing meta description, which hurts search engine visibility. Additionally, the site lacks a favicon and meaningful content for users.

## 2. Lighthouse audit a table: category · score · top finding · fix

| Category | Score | Top Finding | Fix |
|---|---|---|---|
| Performance | 100 | No major issues detected | Keep assets optimized and minimal |
| Accessibility | 100 | No major issues detected | Maintain semantic HTML structure |
| Best Practices | 96 | Missing favicon | Add a `favicon.ico` to the root directory |
| SEO | 90 | Document does not have a meta description | Add `<meta name="description" content="...">` in the `<head>` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals 3 measurable goals, e.g. “Performance 90+ on Mobile”
1. Achieve a Lighthouse Performance score of 90+ on Mobile for all new pages.
2. Implement a searchable book catalogue with at least 50 books loaded via API.
3. Ensure 100% of book images have descriptive alt text for Accessibility score of 100.

## 4. Proposed site pages and features: static or full-stack, and why
- **About Page:** Static site (HTML/CSS on GitHub Pages). It rarely changes and needs to load instantly for all users.
- **Catalogue:** Full-stack web app (Front end + API + Database). Books are frequently added/removed, and users need to search and filter dynamically.
- **Notify Me Form:** Full-stack web app. It requires a backend to securely store user emails and trigger notifications when a book is back in stock.

## 5. Tools e.g. HTML/CSS, JavaScript, an API, a database, GitHub Pages
- **Front end:** HTML, CSS, JavaScript (Vanilla or a lightweight framework).
- **Back end / API:** Node.js with Express (or Python Flask) to handle catalogue data and form submissions.
- **Database:** SQLite or PostgreSQL to store book details and user email subscriptions.
- **Hosting:** GitHub Pages for static pages (with HTTPS/SSL), and a cloud provider (like Render or Vercel) for the API and database.

## 6. Plan phases 1, 2, 3 with what ships in each
- **Phase 1:** Build the static "About" page and basic site layout (HTML/CSS). This is a quick win and establishes the design system.
- **Phase 2:** Develop the Book Catalogue. Set up the database, build the API to serve book data, and create the front-end search interface.
- **Phase 3:** Implement the "Notify Me" form. Connect the front-end form to the backend API to store emails and send confirmation messages.

## 7. How we work branches, pull requests, reviews, who merges
The team will use the `main` branch as the single source of truth for production-ready code. Each developer will create a feature branch (e.g., `feature/catalogue`) from `main`. When work is done, they open a Pull Request (PR) on GitHub. Another team member must review the code, leave comments, and approve it. The developer fixes any requested changes, and once approved, the PR is merged into `main` by the reviewer or the author.

## 8. Risks 2 risks and what you would do about each
1. **Risk:** API downtime or database failure could break the catalogue. **Mitigation:** Use a reliable hosting provider with auto-scaling and implement error handling on the front end to show a friendly message.
2. **Risk:** Scope creep (adding too many features) could delay the launch. **Mitigation:** Stick strictly to the 3-phase plan and prioritize core features (search and notify) over nice-to-haves.

---

## Part A answers

**1. Static site vs. full-stack web app**
A static site (HTML/CSS on GitHub Pages) is perfect for the **About page** because the content rarely changes, it loads extremely fast, and it requires no server maintenance. However, the **Catalogue** and **Notify me form** require a full-stack web app (front end + API + database). The catalogue needs a database to manage book inventory and allow dynamic searching, while the notify form needs a backend to securely store user emails and trigger automated notifications when books are restocked.

**2. Three most important problems from the old site audit**
1. **Performance (Score 38):** The 2.4 MB hero photo causes a 7.8s Largest Contentful Paint, which severely hurts mobile users on slow connections. **Fix:** Compress the image, use modern formats like WebP, and implement lazy loading.
2. **Accessibility (Score 72):** Light grey text on a white background fails contrast requirements, hurting visually impaired users. Book covers missing alt text hurt screen reader users. **Fix:** Increase text contrast to meet WCAG standards and add descriptive `alt` attributes to all images.
3. **Best Practices (Score 75):** The page loads over `http://` instead of `https://`, which is a security risk for all users and can trigger browser warnings. **Fix:** Migrate the site to HTTPS by installing an SSL certificate.

**3. Plan order and Git workflow**
The team should build the **About page first** (Phase 1) as a quick, low-risk win to establish the design. Second, build the **Catalogue** (Phase 2) because it is the core feature customers need to browse books. Third, build the **Notify me form** (Phase 3) to capture user interest for out-of-stock items. For Git workflow, everyone works on separate feature branches branched from `main`. They open Pull Requests for peer review, address feedback in fix commits, and only merge to `main` after approval, ensuring no work is lost or overwritten.