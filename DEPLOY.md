# Going live — step by step

You have two things already: a Cloudflare Pages account and a Zoho CRM
account. This gets the site published on your own domain and the waitlist
form landing in Zoho, on the free tier of both.

---

## 1. What's in this folder

```
unicorn-labs-site/
  index.html       ← the homepage
  thank-you.html    ← where the form redirects after a successful submit
  DEPLOY.md         ← this file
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

## 4. Wire the waitlist form to Zoho CRM

Zoho CRM has a **Web-to-Lead form** feature built into the free tier that
posts form submissions straight into your Leads module — no Zapier, no
middleware, no cost.

1. In Zoho CRM: **Setup → Developer Space → Web Forms → Leads → Create Web
   Form**.
2. Add the fields you want captured. At minimum, map **Last Name**,
   **Company**, and **Email** — these already match the `name=""`
   attributes in `index.html`, so no HTML changes are needed if you use
   Zoho's default field names.
3. Zoho generates an HTML snippet for the form. You don't need the whole
   snippet — you need three values out of it:
   - the form's **action URL** (something like
     `https://crm.zoho.com/crm/WebToLeadForm`)
   - the hidden field **`xnQsjsdp`**
   - the hidden field **`zc_gad`** (sometimes blank — copy whatever value
     Zoho gives you, even if empty)
4. Open `index.html`, find the `<form id="waitlist-form">` block near the
   bottom, and replace:
   - `YOUR_ZOHO_FORM_ACTION_URL` → the action URL
   - `YOUR_XNQSJSDP` → your `xnQsjsdp` value
   - `YOUR_ZC_GAD` → your `zc_gad` value
   - `YOUR-DOMAIN` in the `returnURL` hidden field → your live domain, so
     it points at `thank-you.html`
5. Delete `onsubmit="return false"` from the `<form>` tag — that attribute
   is only there so the button doesn't misfire while the form is unwired.
6. Commit and push. Submit a real test entry on the live site and confirm
   it appears in Zoho under Leads within a minute.

### On the step-2 fields (company specifics)

The form currently captures name, company and email — step one only. The
five qualification questions (revenue band, funding stage, CMO on board,
payroll, spend) are listed as a preview under the button but aren't wired
to anything yet, by design — that was the deliberate two-step split.

Two ways to actually build step two, in order of effort:

- **Simplest:** make those five questions their own Zoho web form on
  `thank-you.html`, i.e. the page they land on right after submitting step
  one already asks the follow-up questions. Same Web-to-Lead mechanism,
  same setup as above, second form.
- **More seamless:** reveal the five fields inline with JavaScript after
  step one is filled, all inside one Zoho form, so it never feels like a
  page change. This needs a bit more code — flag it if you want this
  built out.

Either way, keep step one short. The point of splitting it was to capture
a contactable lead before asking about payroll.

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
