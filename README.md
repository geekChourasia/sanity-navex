# Sanity CMS – Blog Backend

This repository contains the **Sanity CMS studio** used to manage content for the Hugo blog frontend.

The CMS allows editors to create and manage:

* Blog posts
* Authors
* Categories
* Images

Content is delivered through the **Sanity API** and consumed by the Hugo frontend.

---

## Tech Stack

* **Sanity Studio v3**
* **GROQ** for querying content
* **Node.js**

---

## Project Structure

```
navex_assignment
│
├── schemas/              # Content schemas
│   ├── blogPost.js
│   ├── author.js
│   └── category.js
│
├── sanity.config.ts      # Sanity configuration
├── package.json
└── README.md
```

---

## Run Sanity locally

Install dependencies:

```
npm install
```

Start the Sanity Studio:

```
sanity dev
```

Studio runs at:

```
http://localhost:3333
```

---

## Deploy Sanity Studio

To deploy the CMS:

```
sanity deploy
```

This creates a hosted studio such as:

```
https://your-project.sanity.studio
```

---

## API Access

Content is available via the Sanity API:

```
https://<project-id>.api.sanity.io/v2023-01-01/data/query/production
```

Example GROQ query:

```
*[_type == "blogPost"]{title,excerpt}
```

---

## Frontend Integration

This CMS powers a **Hugo static website** which fetches content and generates Markdown files for the blog.

---

## Author

Abhishek Chourasia
