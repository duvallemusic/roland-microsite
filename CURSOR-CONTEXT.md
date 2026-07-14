# Cursor context — Bruno Costa × Roland application microsite

## What we are building

We are building a one-page application microsite for Bruno Costa’s application to a Roland role related to CRM, lifecycle marketing, email marketing and customer communication.

This is not meant to behave like a generic personal portfolio. It is a focused application experience that demonstrates the work before asking the recruiter to evaluate claims about the candidate.

The central idea is:

> “I didn’t want to tell you what I could build. I wanted to show you.”

The page connects:

- Bruno’s real background in music, DJ performance, production, audio technology and content;
- an independent Roland Cloud lifecycle campaign created specifically for the portfolio;
- three responsive HTML emails for distinct customer moments;
- the campaign strategy PDF with segmentation, triggers, KPIs, A/B tests and implementation notes;
- six embedded short-form content examples: three original TikTok videos and three Instagram brand partnerships;
- portfolio, CV, LinkedIn and contact links.

## Why we are doing it this way

Sending a heavily designed HTML application directly inside an email is risky because Outlook, Gmail and corporate security filters may strip CSS, block images or break the layout.

The safer and stronger approach is:

1. Send a concise, professional application email.
2. Include one primary CTA linking to this microsite.
3. Let the microsite deliver the visual experience and campaign case study.
4. Keep CV and portfolio immediately accessible.

This turns the application itself into a small lifecycle journey:

Email → landing experience → campaign proof → portfolio/CV → interview.

## Target reader

The first reader may be an HR recruiter, but the page must also hold up when forwarded to a CRM, marketing or hiring manager.

Therefore the page should be:

- visually distinctive but not gimmicky;
- easy to scan in under two minutes;
- credible to a marketing specialist;
- clear to a non-technical recruiter;
- mobile responsive;
- accessible;
- fast and deployable as a static site.

## Desired tone

Confident, concise, professional and music-native.

Avoid:

- exaggerated claims;
- pretending this project was commissioned by Roland;
- excessive animation;
- fan-page language;
- visual clutter;
- generic corporate buzzwords;
- making the recruiter hunt for the CV or portfolio.

## Visual direction

The current direction uses:

- dark, premium editorial styling;
- Roland-inspired red as an accent, without claiming official brand approval;
- large typography;
- authentic personal photography;
- clear campaign cards;
- limited scroll animation;
- high contrast and generous spacing.

Maintain the portfolio disclaimer in the footer and in the campaign materials.

## Existing project structure

- `index.html` — main application microsite
- `styles.css` — all site styling
- `script.js` — current-year footer and reveal-on-scroll behavior
- `email-01-trial-to-paid.html` — campaign email 1
- `email-02-core-to-pro.html` — campaign email 2
- `email-03-pro-to-ultimate.html` — campaign email 3
- `assets/images/portrait-sp404.jpeg` — Bruno holding a Roland SP-404
- `assets/images/dj-performance.jpeg` — Bruno performing with a Roland DJ controller
- `assets/images/hero-email-1.jpg`
- `assets/images/hero-email-2.jpg`
- `assets/images/hero-email-3.jpg`
- `assets/campaign/Roland-Cloud-Membership-Momentum.pdf`

## Embedded proof-of-work content

The microsite includes a “Selected Content & Product Storytelling” section with:

### Duvalle Music / TikTok
- SP-404MKII review
- Making a talkbox with Nintendo DS
- Making a beat with SP-404MKII

### Commercial work / Instagram
- Xiaomi
- Vans
- Discovery Kids

The Instagram work comes from the content operation behind Bruno’s wife’s profile. Bruno has participated in that operation since 2020 across organic production and more than 200 commercial deliveries. Do not imply that every production role was performed exclusively by Bruno unless the final copy is updated with exact responsibilities.

Embeds rely on third-party availability and may be blocked by privacy settings, browser policies or platform changes. Preserve the direct external link beneath every embed as a fallback.

The three email HTML files also use `assets/hero-email-1.jpg`, `assets/hero-email-2.jpg` and `assets/hero-email-3.jpg` for compatibility with their existing relative paths.

## Required edits before publishing

Search `index.html` for these placeholders and replace them:

- `YOUR_PORTFOLIO_URL`
- `YOUR_CV_URL`
- `YOUR_LINKEDIN_URL`
- `YOUR_EMAIL`

Also review:

- final role title;
- English copy for personal accuracy;
- whether GitHub should appear as an additional CTA;
- whether the strategy PDF should open in a new tab or download;
- page metadata and social preview image;
- the final domain/path used for deployment.

## Technical constraints

Keep the project static unless there is a strong reason to add a framework.

Preferred deployment options:

- GitHub Pages;
- Netlify;
- Vercel static deployment;
- personal domain hosting.

Do not introduce React, Next.js, build tooling or external dependencies merely for style. The current version can be opened locally by double-clicking `index.html` and can be deployed as-is.

## Prompt for continuing work in Cursor

Use the following instruction when asking Cursor to modify the project:

“Act as a senior front-end designer and lifecycle marketing portfolio editor. You are editing a focused application microsite for Bruno Costa’s Roland application. Preserve the core positioning: this is a professional proof-of-work experience, not a generic personal portfolio or fan site. Keep it static, responsive, accessible and fast. Use the existing dark editorial visual language, authentic music photography and restrained Roland-inspired red accent. Improve hierarchy, copy clarity and recruiter usability without adding unnecessary frameworks or heavy animation. Do not imply that the campaign was commissioned or approved by Roland. Preserve direct access to the three HTML emails, strategy PDF, six short-form content examples, portfolio, CV, LinkedIn and contact details. Before making major structural changes, explain why they improve the hiring experience.”
