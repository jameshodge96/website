# TJ Unwrapped

Hub at `/` (the vinyl cover) and one folder per year. This year lives at `/2026/`.

## Publish on GitHub Pages
1. Create a new GitHub repo (e.g. `tj-unwrapped`) and upload everything in this folder (keep the folder structure, and the hidden `.nojekyll` file). 
2. Repo > Settings > Pages > Build and deployment: Source = "Deploy from a branch", Branch = `main`, folder `/ (root)`. Save.
3. Same page > Custom domain: `tj-unwrapped.co.uk` (the `CNAME` file already says this). Tick "Enforce HTTPS" once it's available.
4. At your domain registrar, add DNS records for `tj-unwrapped.co.uk`:
   - Four `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - One `CNAME` record: `www` pointing to `<your-github-username>.github.io`
   DNS can take from a few minutes to a day.

## Adding next year
Copy `2026/` to `2027/`, edit the content block near the top of its `index.html`, swap the photos in `img/`, and add a second sleeve to the hub.

## Privacy
Pages sites are public to anyone with the link. The pages ask search engines not to index them (`robots.txt` and a noindex tag), but that is a request, not a lock.
