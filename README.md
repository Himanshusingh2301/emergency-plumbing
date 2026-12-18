# Emergency Plumbing Design Gallery

Astro + Tailwind CSS gallery with three independent homepage concepts for an emergency plumbing business serving the United States. The sample business details and phone number are placeholders; replace them before publishing.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL printed by Astro. The gallery at `/` links to each preview:

- `/designs/website-1`
- `/designs/website-2`
- `/designs/website-3`

## Portable sections

Each website keeps its sections in `src/components/designs/website-1/`, `website-2/`, or `website-3/`. Every section is an Astro component with its own markup and scoped styles (including any small animation). Copy the component file to move that section. `GalleryBack.astro` is the small gallery return link used across concepts. Site-wide reset and Tailwind import live in `src/styles/global.css`; each design section styles its own presentation.

The three visual directions are intentionally separate. Gallery links are in `src/pages/index.astro`; each website's route page is in its own folder under `src/pages/designs/`.
