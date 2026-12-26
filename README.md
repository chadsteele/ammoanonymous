<p align="center">
  <img src="./docs/logo.svg" alt="Ammo Anonymous logo: a flower emerging from a firearm" width="320">
</p>

[![Netlify Status](https://api.netlify.com/api/v1/badges/ef6fd515-642e-41ff-a6dc-12e9eed74e6f/deploy-status)](https://app.netlify.com/projects/ammoanonymous/deploys)

# AmmoAnonymous.org

**Courage doesn't Carry**

Ammo Anonymous is an independent educational and advocacy group encouraging clarity, de-escalation, responsible choices, and support for families. This open-source site is built with Svelte 5 and Vite.

The site is not affiliated with the NRA or Alcoholics Anonymous. It is a peer-support organization, not emergency care. In the U.S., call or text [988](https://988lifeline.org/) for crisis support, or call 911 if there is immediate danger.

## What's here

- Educational resources on family safety, mental health, and lead exposure.
- A proposed peer-support framework and links to crisis resources.
- A proposed 12-step program for reflection and safer choices.
- A chapter locator preview and an interest signup form.
- Responsive layouts and clean, shareable URLs.

## Getting started

Use Node.js 24 (see `.nvmrc`), then run:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. To build and preview the production site:

```sh
npm run build
npm run preview
```

## Gunsight component

Wrap an image or a div in `Gunsight` to add a circular view, black surround, and crosshairs:

```svelte
<script>
  import Gunsight from './components/Gunsight.svelte';
</script>

<Gunsight>
  <img src="/example.jpg" alt="A landscape" style="display: block; width: 100%; height: auto;">
</Gunsight>
```

The wrapper takes the width available to it and its height from its content. The content slowly zooms in and out behind the fixed crosshairs; the animation is disabled when reduced motion is preferred. The overlay is decorative and does not intercept pointer events or hide the content from assistive technology.

## Deployment

Netlify runs the build, publishes `dist`, and rewrites paths to the single-page app. Both interest forms use Netlify Forms, with form detection enabled and a site-wide email notification forwarding submissions to `zippyskippy+ammoanonymous@gmail.com`. Netlify scans each deploy for forms, so deploy after adding or changing form declarations. Chapter listings are not available yet; the chapter-interest form only collects state and ZIP code to express interest.

## Roadmap

Ideas for future work:

- Enable people to create, promote, and find chapters.
- Create and share commitments.
- Create interventions for friends and family.
- Raise funds to destroy guns.
- Create a detailed curriculum for the 12 steps.
- Explore other ideas from the community.

These are ideas, not features currently available on the site.

## Contributing

Contributions and discussion are welcome. [Open an issue](https://github.com/chadsteele/ammoanonymous/issues) to report a problem or propose an idea, or submit a pull request. For larger changes, please discuss the approach in an issue first.

Before submitting a pull request, run `npm run build` and describe what you changed and how you checked it.

## License

This project is available under the [MIT License](./LICENSE).
