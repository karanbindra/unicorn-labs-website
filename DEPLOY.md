# Going live — step by step

You have two things already: a Cloudflare Pages account and a Zoho CRM
account. This gets the site published on your own domain and the waitlist
form landing in Zoho, on the free tier of both.

---

## 1. What's in this folder

```
unicorn-labs-site/
  index.html                     ← the homepage
  thank-you.html                 ← where the form redirects after a successful submit
  favicon.svg                    ← the mark, vector — modern browsers use this
  favicon.ico                    ← fallback for older browsers
  favicon-16x16.png              ← fallback PNG sizes
  favicon-32x32.png
  apple-touch-icon.png           ← iOS home-screen icon
  android-chrome-192x192.png     ← Android home-screen icon
  android-chrome-512x512.png
  DEPLOY.md                      ← this file
```

That's the whole site. No build step, no dependencies — it's static HTML
with everything (fonts aside) embedded in the file.

---

## 2. Put it in a GitHub repo

Cloudflare Pages deploys from a git repository, so the site needs to live in
one first — this is also what makes "add more pages later" easy, since a
new page is just a new file and a `git push`.

1. Create a new repository on GitHub — call it `unicorn-labs-site` or similar.
2. Upload the three files in this folder to the repo (drag-and-drop on
   GitHub's web UI works fine, no command line required).

---

## 3. Connect Cloudflare Pages

1. In Cloudflare, go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick the repository you just created.
3. Build settings: leave **Framework preset** as *None*, **Build command**
   blank, **Build output directory** as `/`. There's nothing to build —
   Cloudflare just serves the files as-is.
4. Deploy. You'll get a working `*.pages.dev` URL within a minute or two —
   check the page looks right there before moving to your domain.

### Connecting your own domain

1. In the Pages project, go to **Custom domains → Set up a domain**.
2. Enter your domain (e.g. `unicornlabs.com`).
3. If your domain's DNS is already on Cloudflare, this is close to
   instant. If it's elsewhere, Cloudflare gives you a CNAME record to add
   at your registrar — do that and it propagates within a few hours.

From this point, every `git push` to the repo redeploys the live site
automatically.

---

## 4. Wire the waitlist form to Zoho CRM — ✅ done

This is already wired into `index.html` with real values from your
`UL-Homepage-Leads` form — action URL, `xnQsjsdp`, `xmIwtLD`, the honeypot
field, and the analytics tracking script are all in place. Nothing left to
edit here. The steps below are kept for reference, in case you ever rebuild
the Zoho form from scratch and need to swap in new values.


The site's waitlist form asks for **three things: name, company, email.**
That's it — no second step, no custom fields. Zoho's free tier doesn't
support custom fields, and every one of the original follow-up questions
(revenue band, funding stage, CMO status, payroll, spend) would have
needed one. Rather than fight the plan's limits, those questions are
dropped from the form entirely — you can ask them directly once someone's
on the list.

Zoho CRM's **Web-to-Lead form** feature (free tier) posts submissions
straight into your Leads module using only standard fields — no Zapier,
no middleware, no cost, and no custom-field problem.

1. In Zoho CRM: **Setup → Developer Space → Web Forms → Leads → Create Web
   Form**.
2. Add three fields, all standard, no custom fields needed:

   | On the page | Zoho field | Type |
   |---|---|---|
   | Name | *(standard)* Last Name | Text |
   | Company | *(standard)* Company | Text |
   | Email | *(standard)* Email | Email |

3. On the form's settings screen (the one with **Form Location URL** and
   **Action on Submission**):
   - **Form Location URL** — enter `https://www.unicornlabs.co/` (or
     wherever the form actually lives). Zoho uses this to validate
     submissions are coming from your real site rather than somewhere
     else, so it needs to be exact.
   - **Action on Submission** — choose **Redirect to Custom URL** (already
     selected in your screenshot) and enter
     `https://www.unicornlabs.co/thank-you` in the URL field. Cloudflare
     Pages serves `thank-you.html` at that clean URL automatically, no
     `.html` needed.
   - Leave **Assign Owner** as the default (you) and **Notify Leads Owner**
     on, so you get an email the moment someone applies.
4. Zoho generates an HTML snippet once the form is saved. You need three
   things out of it:
   - the form's **action URL** (something like
     `https://crm.zoho.com/crm/WebToLeadForm`)
   - the hidden field **`xnQsjsdp`**
   - the hidden field **`zc_gad`** (sometimes blank — copy whatever value
     Zoho gives you, even if empty)
5. Open `index.html`, find the `<form id="waitlist-form">` block near the
   bottom, and replace `YOUR_ZOHO_FORM_ACTION_URL`, `YOUR_XNQSJSDP`,
   `YOUR_ZC_GAD`, and `YOUR-DOMAIN` in the `returnURL` hidden field with
   your live domain. The `name=""` attributes on the three visible fields
   already match Zoho's standard field names, so nothing else to check.
6. Commit and push. Submit a real test entry on the live site and confirm
   it appears in Zoho under Leads within a minute.

---

## 5. Adding pages later

Because this is a plain static site, a new page is just a new HTML file in
the same repo — a `/brandstand` page, an `/about` page, whatever comes
next. Add the file, link to it from `index.html`, push to GitHub, and
Cloudflare redeploys automatically. No page limits, no branding footer,
no plan to upgrade.

---

## 6. Before you consider it live

- [ ] Open the `*.pages.dev` URL and click through every section on both
      desktop and phone.
- [ ] Submit a real test entry through the waitlist form and confirm it
      lands in Zoho.
- [ ] Confirm the custom domain resolves and serves HTTPS (Cloudflare
      issues the certificate automatically — no action needed, just wait
      for it to finish provisioning).
- [ ] Check the "Partner enquiry" button still scrolls to the waitlist
      section correctly once the form's `action` is set.
- [ ] Confirm the favicon (the mark) shows up in the browser tab — hard-refresh
      if it doesn't appear immediately, browsers cache favicons aggressively.
