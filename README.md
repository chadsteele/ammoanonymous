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
- A chapter locator preview, a chapter-start request form, and an interest signup form.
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



## Deployment

Netlify runs the build, publishes `dist`, and rewrites paths to the single-page app. The interest, chapter-interest, and chapter-start forms use Netlify Forms, with form detection enabled and a site-wide email notification forwarding submissions to email. Netlify scans each deploy for forms, so deploy after adding or changing form declarations. Chapter listings are not available yet; the chapter-interest form only collects state and ZIP code to express interest. The chapter-start form collects contact and location details as a request; it does not create a listing.

Each form sets a branded, form-specific subject for notification emails. The sender and message layout remain Netlify's, and the message contains the submitted form fields. Subject values are duplicated in `index.html` for Netlify's build-time form detection and in the matching Svelte component for submissions; keep both in sync. Subjects set in the forms override subjects configured in Netlify's notification settings.

Forms submitted with JavaScript show a confirmation after Netlify accepts the submission, or an error with the entered values retained if the request fails. Form handling requires a deployed Netlify site; the local Vite server does not process submissions.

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
