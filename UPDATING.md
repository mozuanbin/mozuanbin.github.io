# Updating the Website

This site is built with Hugo and GitHub Pages. Most updates can be made by editing files directly on GitHub.

## Add A New Paper

Edit `data/papers.yaml` and add a new entry:

```yaml
- title: "Paper Title"
  authors:
    - "Zuanbin MO"
    - "Coauthor Name"
  year: 2026
  status: "working paper"
  venue: ""
  pdf: "/files/paper-title.pdf"
  link: ""
  abstract: ""
  description: "One sentence about the paper."
  job_market_paper: false
  tags:
    - "fisheries governance"
```

If the paper has a PDF, upload it to `static/files/` and use the same filename in the `pdf` field.

## Update The Bio

Edit `content/_index.md`. The paragraphs in that file appear in the Bio section of the homepage.

## Add Teaching

Edit `data/teaching.yaml` and add a new entry:

```yaml
- course: "Course Name"
  role: "Teaching Assistant"
  institution: "The University of Tokyo"
  term: "2026"
  instructor: ""
```

## Add A Talk Or Presentation

Edit `data/presentations.yaml` and add a new entry:

```yaml
- title: "Presentation Title"
  format: "Presented in person"
  events:
    - venue: "Conference Name"
      location: "City, Country"
      date: "Jun. 2026"
```

## Add A Blog Post

Create a new folder such as `content/blog/post-title/`, then create `index.md` inside it:

```markdown
---
title: "Post Title"
date: 2026-06-28
description: "One-sentence summary."
tags: ["trade", "fisheries"]
---

Write the post here.
```

Add a Blog menu item in `hugo.yaml` if you want blog posts linked from the navigation.

## Update The CV

Replace `static/files/cv.pdf` with the new CV and keep the filename exactly the same.

## Change The Photo

Replace `static/images/photo.png` with a new image. A square image works best.

## Add News

For a short news feed, create `data/news.yaml` with entries like this, then add a news section to `layouts/index.html`:

```yaml
- date: "2026-06-28"
  text: "Paper presented at Conference Name."
```

## Mark A Paper As Published

In `data/papers.yaml`, change:

```yaml
status: "working paper"
```

to:

```yaml
status: "published"
venue: "Journal Name"
```

## Add A Job Market Paper

Set `job_market_paper: true` on the relevant paper in `data/papers.yaml`. The homepage will highlight it automatically.

After changes are pushed to `main`, GitHub Pages rebuilds and deploys the site automatically, usually within about two minutes.
