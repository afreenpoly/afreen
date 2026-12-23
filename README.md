# Afreen Poly’s portfolio

Personal portfolio built with React, Vite and Tailwind CSS, with animated project sections and a contact form that opens an email draft.

## Run locally

Use Node.js and npm. This project uses Vite.

```sh
git clone https://github.com/afreenpoly/afreen.git
cd afreen
npm install
npx vite --host 127.0.0.1
```

Open the URL printed in the terminal, normally [port 5173](http://localhost:5173/). The command above binds to loopback. The included `npm run dev` script uses `--host` and may also expose the server on your network. Run `npm run build` to create `dist/` and `npm run preview` to inspect it locally.

## Try it

Start at the profile and scroll through the featured work and projects. The contact form uses `mailto:`. It opens a draft in your email client and leaves sending to you.

## Customize the page

[App.jsx](src/App.jsx) controls the loading screen and section order. Edit `Profile.jsx`, `Featured.jsx` and `Projects.jsx` in [src/components](src/components) to change the content. [netlify.toml](netlify.toml) points at the `dist` build directory.
