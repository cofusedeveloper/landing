# Astro Starter Kit: products

```sh
npm create astro@latest -- --template products
```

## Deploying / publishing

This project is configured to build a static site with Astro. To publish the site to GitHub Pages we included a GitHub Actions workflow that builds and deploys the generated `dist/` folder to the `gh-pages` branch.

Steps to publish:

1. Create a GitHub repository and push this project to it (public repository as requested):

```bash
git remote add origin git@github.com:<your-username>/miblog.git
git branch -M main
git push -u origin main
```

2. The workflow will run on push to `main` and deploy to `gh-pages`. The repository's GitHub Pages settings should be set to publish from the `gh-pages` branch (or the Actions-deploy step will do that automatically in many cases).

3. Ensure your DNS points `iqqi.pro` to GitHub Pages or your chosen host. A `public/CNAME` file with `iqqi.pro` is included.

If you prefer Vercel/Netlify/Cloudflare Pages, you can connect the repo to those services instead and they will handle builds and domain/TLS automatically.


> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

Features:

- ✅ Minimal styling (make it your own!)
- ✅ 100/100 Lighthouse performance
- ✅ SEO-friendly with canonical URLs and OpenGraph data
- ✅ Sitemap support
- ✅ RSS Feed support
- ✅ Markdown & MDX support

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
├── public/
├── src/
│   ├── components/
│   ├── content/
│   ├── layouts/
│   └── pages/
├── astro.config.mjs
├── README.md
├── package.json
└── tsconfig.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

The `src/content/` directory contains "collections" of related Markdown and MDX documents. Use `getCollection()` to retrieve products from `src/content/products/`, and type-check your frontmatter using an optional schema. See [Astro's Content Collections docs](https://docs.astro.build/en/guides/content-collections/) to learn more.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Check out [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

## Credit

This theme is based off of the lovely [Bear products](https://github.com/HermanMartinus/bearproducts/).
