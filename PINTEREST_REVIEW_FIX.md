# Pinterest Developer App Review — Fix Plan

Pinterest rejected the PinPilot developer application. This document is the plan to address every rejection reason and resubmit.

---

## Rejection Reasons (from Pinterest email)

1. Website must be online and accessible
2. Website must not be a social media site
3. URL must be registered with an entity/company/app
4. App description must be complete and accurate

---

## 1. Public Website Requirement

### What URL to submit

Submit a dedicated public URL that clearly belongs to PinPilot. Options in order of preference:

| Option | URL example | Pros | Cons |
|--------|------------|------|------|
| Custom domain | `pinpilot.app` or `pinpilot.site` | Most professional, clearly "registered with an entity/app" | ~$10-15/yr, DNS setup |
| Vercel subdomain | `pinpilot-site.vercel.app` | Free, instant deploy from this repo | Less professional, "vercel.app" may look generic |
| GitHub Pages | `elcomparob111.github.io/pinpilot-site` | Free, deploy from this repo | GitHub username in URL looks personal |

**Recommendation:** Custom domain (e.g. `pinpilot.app`) pointed at a Vercel deployment. This directly addresses rejection reason #3 — the URL is registered to the app. Vercel subdomain is acceptable as a fallback.

### What will NOT work

- **localhost / 127.0.0.1** — Not publicly accessible. Pinterest reviewers cannot reach it.
- **Cloudflare Tunnel / ngrok** — Temporary URLs that go offline. Reviewers may check days later.
- **Social media profiles** — Explicitly rejected in reason #2 (Twitter, GitHub profile, etc.).
- **GitHub repo URL** — A code repository is not a product website.

### Deployment steps

1. Connect this repo (`pinpilot-site`) to Vercel.
2. Deploy `index.html` (and additional pages below) as a static site.
3. If using a custom domain: purchase domain, add DNS records in Vercel, verify.
4. Confirm the site loads over HTTPS at the final URL.

---

## 2. Landing Page Content

The current `index.html` is a minimal placeholder. It needs to be expanded to satisfy Pinterest's review. The landing page must include:

### Required sections

| Section | What to include |
|---------|----------------|
| **Product name** | PinPilot |
| **What PinPilot does** | An affiliate marketing workflow tool that helps Amazon Associates create and publish Pinterest content. Users enter product details, generate optimized pin titles and descriptions with AI, design pins in Canva, and publish to Pinterest. |
| **Who it is for** | Amazon Associates and affiliate marketers who use Pinterest as a traffic channel. |
| **How Pinterest API will be used** | PinPilot uses the Pinterest API to: (1) list the user's Pinterest boards after OAuth authorization, and (2) publish user-approved pins to a selected board. PinPilot never scrapes Pinterest, never publishes without explicit user action, and never accesses data beyond what the user authorizes. |
| **Screenshots / demo** | 2-4 screenshots or a short embedded video showing the workflow: product entry, generated titles, Canva pin creation, publish flow. |
| **Support / contact** | Support email (e.g. `support@pinpilot.app` or `dropship222@icloud.com`). |
| **Privacy Policy link** | Link to `/privacy` (see section 4). |
| **Terms of Use link** | Link to `/terms` (see section 4). |

### Current gaps in `index.html`

- No description of how Pinterest API is used.
- No screenshots or demo section.
- No Terms of Use link.
- Privacy policy links to an external Gist — should be a page on the same domain.
- "Personal project" badge undersells legitimacy for Pinterest review. Consider rewording to focus on the app itself.

---

## 3. Pinterest App Description Draft

Use this as the app description when resubmitting. Adapt as needed for character limits.

> **PinPilot** is an affiliate marketing workflow tool for Amazon Associates who publish on Pinterest.
>
> **What it does:**
> Users manually enter product details (name, price, benefits, audience) and their Amazon Associates affiliate link. PinPilot uses AI to generate optimized Pinterest pin titles and descriptions for that product. Users can then create a pin design in Canva directly from PinPilot and publish it to Pinterest.
>
> **How PinPilot uses the Pinterest API:**
> - **Board listing:** After the user authorizes PinPilot via OAuth, PinPilot calls the Pinterest API to retrieve the user's boards so they can select which board to publish to.
> - **Pin publishing:** When the user explicitly clicks "Publish," PinPilot creates a pin on the selected board using the Pinterest API. The pin includes the user's title, description, image, and destination URL (their affiliate link).
>
> **What PinPilot does NOT do:**
> - Does not scrape Pinterest or any Pinterest content.
> - Does not publish pins without explicit user action (no automated or scheduled posting).
> - Does not access any Pinterest data beyond the authorized user's boards and pin creation.
> - Does not store Pinterest credentials — OAuth tokens are used per-session.
>
> **Website:** [final URL here]
> **Privacy Policy:** [final URL]/privacy
> **Terms of Use:** [final URL]/terms
> **Contact:** dropship222@icloud.com

---

## 4. Required Pages

The site currently has one page (`index.html`). Pinterest review requires these:

### 4.1 Landing page (`/` or `/index.html`)

Expand the current page per section 2 above.

### 4.2 Privacy Policy (`/privacy` or `/privacy.html`)

The current privacy policy is hosted on GitHub Gist. Move it to a page on the same domain. The policy should cover:

- What data PinPilot collects (product entries, affiliate links — stored in localStorage, not on a server).
- Pinterest OAuth: what scopes are requested, what data is accessed (boards, pin creation), that tokens are not permanently stored.
- OpenAI API usage: product details are sent to OpenAI to generate titles/descriptions. No personal user data is sent.
- Canva integration: PinPilot creates pin designs via Canva's API. User authorizes Canva separately.
- No analytics or tracking (if true — update if analytics are added later).
- Contact email for privacy questions.

### 4.3 Terms of Use (`/terms` or `/terms.html`)

Standard terms covering:

- PinPilot is provided as-is.
- Users are responsible for their own affiliate links, FTC disclosures, and Pinterest compliance.
- Users must have valid Amazon Associates and Pinterest accounts.
- PinPilot is not affiliated with Amazon, Pinterest, or Canva.
- Right to modify or discontinue the service.
- Contact email.

### 4.4 Contact / Support

This can be a section on the landing page rather than a separate page. Must include:

- A working email address (e.g. `dropship222@icloud.com` or `support@pinpilot.app`).
- Optionally a contact form.

---

## 5. Demo Requirements

Pinterest may request a demo video. Have one ready before resubmitting.

### What the recording should show

1. **Product entry:** User types a product name, pastes an affiliate link, optionally adds price/benefits/audience. Clicks "Analyze."
2. **AI generation:** PinPilot generates pin titles and descriptions. User reviews the results.
3. **Save project:** User saves the project with a chosen title and description.
4. **Canva design creation:** User clicks "Create Canva Pin," Canva opens with a Pinterest-sized design draft.
5. **Publish flow (if available):** User selects a Pinterest board from a dropdown, reviews the pin preview (title, description, image, affiliate link), and clicks "Publish." The pin appears on their Pinterest board.
6. **OAuth consent (if available):** Show the Pinterest authorization screen where the user grants PinPilot access.

### Recording guidelines

- Keep it under 2 minutes.
- No narration required — on-screen text captions are sufficient.
- Show real product data, not placeholder text.
- Blur or crop any sensitive data (API keys, full email addresses if needed).
- Host on YouTube (unlisted) or Loom and include the link in the app submission.

### If native Pinterest publishing is not yet built

Record the current workflow up to and including Canva pin creation (steps 1-4), then add a text slide or caption:

> "Pinterest API integration will enable direct board selection and pin publishing from this screen. Currently, users publish via Canva's built-in Pinterest panel."

This demonstrates the real product and explains the planned API use honestly.

---

## 6. Resubmission Checklist

Complete every item before resubmitting the Pinterest developer application.

### Website

- [ ] Landing page expanded with all sections from section 2
- [ ] Site deployed to a public URL (Vercel + custom domain or Vercel subdomain)
- [ ] Site loads over HTTPS
- [ ] Privacy policy page live at `/privacy`
- [ ] Terms of use page live at `/terms`
- [ ] Contact email visible on the landing page
- [ ] All links work (privacy, terms, contact)

### Pinterest Developer App

- [ ] App description updated with the draft from section 3
- [ ] Website URL field set to the live public URL (not localhost, not GitHub)
- [ ] Redirect URI set to the correct callback URL (e.g. `https://pinpilot.app/api/auth/callback/pinterest` or equivalent)
- [ ] OAuth scopes limited to what is described: `boards:read`, `pins:write` (and `pins:read` if needed)
- [ ] Privacy policy URL field set to the live `/privacy` page
- [ ] Terms of use URL field set to the live `/terms` page (if Pinterest's form has this field)

### Demo

- [ ] Screen recording completed showing the workflow (section 5)
- [ ] Video hosted on YouTube (unlisted) or Loom
- [ ] Video link included in app description or supplementary materials field

### Final verification

- [ ] Open the site URL in an incognito browser — confirm it loads without login
- [ ] Click every link on every page — confirm nothing 404s
- [ ] Review the app description for accuracy — no claims about features that don't exist yet
- [ ] Confirm the privacy policy matches actual data practices
- [ ] Submit

---

## What NOT to do yet

- Do not build Pinterest OAuth or publishing code. The app must be approved first.
- Do not connect scoring providers (Google Ads, Amazon PA-API, etc.).
- Do not present mock data as live data on the landing page.
- Do not claim features that are not built (e.g. "automatic scheduling" or "analytics dashboard").
