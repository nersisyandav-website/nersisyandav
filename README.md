# Davit Nersisyan — Documentary Photographer

Portfolio website of **Davit Nersisyan**, a documentary and art photographer based in Yerevan, Armenia.

**Live site: https://nersisyandav-website.github.io/nersisyandav/**

Instagram: [@nersisyandav](https://www.instagram.com/nersisyandav/) · Contact: nersisyandav@gmail.com

## What's on the site

- **Blinds**: the long-term project on the sensory world of people with visual disabilities (IMA next Grand Prix 2021, Prince Claus Seed Award 2024), with a video
- **Gallery**: black and white documentary and street photography
- **Clubbing**: nightlife, clubs and live music in colour
- **Publications**: ReVue and EVN Report articles about or by Davit
- **Bio**: who Davit is, his awards and how to commission him

## How it is built

The whole site is a single page with no build step. GitHub Pages serves the `main` branch as it is.

| File | What it is |
|---|---|
| `index.html` | The whole site: layout, styles, the photo lists and the bio |
| `assets/` | The photos (`img000.jpg` … `img066.jpg`) and the video thumbnail |
| `sitemap.xml` | Tells Google and Bing where the site is |
| `.nojekyll` | Makes GitHub Pages publish the files as they are, without processing |

## Updating the site

Every change pushed to `main` goes live in 1–2 minutes. To check that it has, open the repo's **Actions** tab and wait for the green tick.

**Adding a photo.** Put the file in `assets/`, then add a line to the right list in `index.html`. The lists are `blindsData`, `galleryData` and `clubbingData`.

```js
{src:'assets/img067.jpg',ratio:1.5,span:1,alt:'What the photo shows, in one sentence'},
```

- `ratio` is width ÷ height, for example 1.5 for a landscape 3:2 photo and 0.667 for a portrait.
- `span:2` makes the photo two columns wide.
- `alt` describes the photo for screen readers and search engines. Always fill it in.
- Export photos at **2400 px on the long side** at about 85% JPEG quality. Bigger files only slow the site down.

**Adding a publication.** Add a line to `pubsData` with its cover image, a label and the article's address in `url`. Also add the article to the `"subjectOf"` list in the schema block in `<head>`.

**Changing the bio.** Edit the paragraphs inside `<div class="cv-body">`. Keep the first sentence as it is: *"I am Davit Nersisyan, a documentary and art photographer based in Yerevan, Armenia."* Search engines and AI assistants pick it up as the summary of who he is.

**Search and sharing.** The `<title>`, the description, the `og:` tags (used for link previews) and the `application/ld+json` block (structured data about Davit, his awards and publications) are all in `<head>`. Check the structured data with [validator.schema.org](https://validator.schema.org/) after any change.

## If the site moves to its own domain

If the site gets its own domain, update the address in these places:

- `<link rel="canonical">`, `og:url`, `og:image` and `"url"` in `index.html`
- `sitemap.xml`
- this README and the repo's website field

Then add the domain under **Settings → Pages → Custom domain**.

## Rights

© Davit Nersisyan. All photographs are his. They may not be reused without permission.
