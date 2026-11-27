# Client website demos

Four static demo sites (plain HTML, CSS and JavaScript, no build step):

| Folder | Demo |
| --- | --- |
| `plumbing/` | FlowRight Plumbing |
| `gym/` | Ironworks Strength Club |
| `construction/` | Ndlovu & Pillay Construction |
| `salon/` | Maison Lune Beauty |

`index.html` at the root is a small landing page linking to all four.

All business names, addresses, phone numbers and reviews are fictional. The forms only show a confirmation message and send nothing.

## Run locally

Open any `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, go to Settings, Pages, and set the source to the `main` branch, root folder.
3. The site appears at `https://<username>.github.io/<repo>/`.

## Use your own domain

1. In Settings, Pages, enter your domain (for example `demos.yourdomain.co.za`) under Custom domain. GitHub creates a `CNAME` file for you. Tick "Enforce HTTPS" once it is available.
2. At your DNS provider, add a record:
   - Subdomain: `CNAME` record, name `demos`, value `<username>.github.io`
   - Apex domain: four `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. DNS can take from a few minutes to a few hours.

Fonts load from Google Fonts. Everything else is self-contained.
# quickdemos
