# Your First Website

A hands-on guide to building and deploying your own website, created for National Apprenticeship Week 2026.

By the end of this session, you'll have a live website with your own content, accessible to anyone in the world via a URL.


## What You'll Need

- A GitHub account (free) — sign up at [github.com](https://github.com)
- A web browser (this works on your phone)


## What You'll Learn

- How websites work behind the scenes
- Writing content with Markdown
- Using GitHub to store and publish your site
- How to keep building after this session


---


## Step 1: Get Your Own Copy of This Site

This repository is a **template** — a starter project you can copy and make your own.

1. Make sure you're signed in to GitHub
2. Tap the green **"Use this template"** button at the top of this page
3. Choose **"Create a new repository"**
4. Give your repository a name (e.g., `my-website`)
5. Make sure **Public** is selected
6. Tap **"Create repository"**

You now have your own copy of this project. Everything you change from here won't affect the original template.


---


## Step 2: Turn On GitHub Pages

GitHub Pages is a free service that turns your repository into a live website.

1. In your new repository, tap **Settings** (the gear icon)
2. In the left sidebar, tap **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Under **Branch**, select **main** and **/ (root)**
5. Tap **Save**

Give it a minute or two, then visit:

```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME
```

That's your website. It's live. Anyone with that link can see it.


---


## Step 3: Meet Markdown

The content on your site is written in **Markdown** — a simple way to format text without needing to write HTML code.

Here's a quick reference:

| What you type | What you get |
|---|---|
| `# Heading` | A large heading |
| `## Smaller heading` | A smaller heading |
| `**bold text**` | **bold text** |
| `*italic text*` | *italic text* |
| `[Link text](https://example.com)` | A clickable link |
| `- Item` | A bullet point |
| `1. Item` | A numbered list item |
| `![Alt text](image-url)` | An image |

That's most of what you need. Markdown is used everywhere — GitHub, Notion, Slack, Discord, and many other tools you may already use.


---


## Step 4: Edit Your Homepage

1. Go to your repository's main page
2. Tap on **index.md**
3. Tap the **pencil icon** to edit
4. Change the content — make it yours
5. Scroll down and tap **"Commit changes"**

After a minute or two, refresh your site to see the changes live.


---


## Step 5: Under the Hood — The `<head>` Tag

Your Markdown gets transformed into HTML — the language that web browsers actually understand. You can see this for yourself: on your live site, right-click (or long-press on mobile) and choose **"View Page Source"**.

Near the top, you'll find the `<head>` tag. This section isn't visible on the page itself, but it tells the browser important things about your site:

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My First Website</title>
  <meta name="description" content="Built during National Apprenticeship Week 2026">
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
```

Here's what each part does:

- **`<meta charset="utf-8">`** — tells the browser which character set to use, so text displays correctly
- **`<meta name="viewport" ...>`** — makes the site work properly on mobile devices
- **`<title>`** — the text shown in the browser tab (this comes from `title` in your `_config.yml`)
- **`<meta name="description" ...>`** — used by search engines when showing your site in results
- **`<link rel="stylesheet" ...>`** — loads the CSS file that controls how your site looks

Your content — the Markdown you write — appears inside the `<body>` tag, further down. The `<head>` is the setup; the `<body>` is what people see.


---


## Step 6: Change Your Theme

This is where it gets interesting. All your content stays exactly the same, but the entire look of your site changes.

1. Go to your repository and open **_config.yml**
2. Tap the pencil icon to edit
3. Change the `theme` line to something different:

```yaml
theme: jekyll-theme-slate
```

4. Commit the change and wait a couple of minutes

Your site now looks completely different — same words, same structure, different presentation. This is the power of separating **content** from **design**. The Markdown files hold your content; the theme controls the visual style. Change one without touching the other.

### Available Themes

Try any of these — just replace the theme name in `_config.yml`:

- `jekyll-theme-cayman` — the one you started with
- `jekyll-theme-slate` — dark sidebar, clean layout
- `jekyll-theme-minimal` — stripped back, content-focused
- `jekyll-theme-architect` — blueprint-inspired design
- `jekyll-theme-hacker` — green-on-black terminal aesthetic
- `jekyll-theme-midnight` — dark theme with blue accents
- `jekyll-theme-dinky` — compact, notebook-style
- `jekyll-theme-leap-day` — colourful with a date-inspired header
- `jekyll-theme-merlot` — warm, traditional feel
- `jekyll-theme-modernist` — bold typography
- `jekyll-theme-tactile` — textured, tactile design
- `jekyll-theme-time-machine` — retro, futuristic style


---


## Step 7: Add a New Page

1. Go to your repository's main page
2. Tap **"Add file"** then **"Create new file"**
3. Name it something like `projects.md`
4. Add this at the top of the file, followed by your content:

```markdown
---
layout: default
---

# My Projects

Write about what you've been working on here.
```

5. Commit the file

Your new page will be live at:

```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/projects
```

To link to it from your homepage, edit `index.md` and add:

```markdown
[See my projects](projects.md)
```


---


## What Next?

You've built and deployed a real website. Here are some ways to keep going:

**Explore on your own** — add more pages and link them together, try different themes, or add images by uploading them to your repository and referencing them in Markdown.

**Take it further with Cloudflare** — deploy your site to a global network, add dynamic features like a visitor counter, and connect your own domain name. See the [Cloudflare Extension Guide](extensions/cloudflare.md) in this repository for a step-by-step walkthrough.


---


## Useful Links

- [Markdown Guide — Basic Syntax](https://www.markdownguide.org/basic-syntax/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Supported Jekyll Themes for GitHub Pages](https://pages.github.com/themes/)
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
