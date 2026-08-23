# Sttylette Luxury Salon & Academy on GitHub Pages

## Deploy the prebuilt zip

1. Unzip `sttylette-github-pages.zip`.
2. Upload the contents directly to the root of your GitHub Pages repository.
3. Make sure `index.html` is at the repository root.
4. In GitHub, open **Settings → Pages** and choose **Deploy from a branch**.
5. Select your publishing branch and the `/ (root)` folder, then save.

The bundle is built with relative asset paths, so it works both at
`username.github.io` and at `username.github.io/repository-name`.

## Deploy from source

From the project root, run:

```bash
BASE_PATH=./ PORT=4173 pnpm --filter @workspace/sttylette-salon run build
```

Upload the generated files from
`artifacts/sttylette-salon/dist/public/` to your Pages repository.

The site is static. The appointment form displays an on-page confirmation and
does not send email or store submissions until a booking backend is connected.