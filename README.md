# One Word a Day

A free, responsive vocabulary website. English is the first available language.

## Daily word system

The curated collection in `index.html` supplies one dated word per UTC calendar day. The sequence advances automatically, and visitors can browse earlier words and the full collection. Words are selected for practical use in conversation, school, and work, with plain definitions and natural example sentences. No API key, paid service, or outside dictionary dependency is required.

To add or revise words, edit the `WORDS` array in `index.html`. Each entry includes the word, pronunciation, part of speech, topic, definition, and examples.

## Pages

- Home explains the idea.
- Languages lists available languages.
- English shows the daily word, examples, private practice, and date navigation.
- Favorites collects starred entries.
- Profile stores an optional name and learning focus.
- More browses the collection and lets visitors create personal word pages.

Favorites, profile details, practice sentences, and added words use browser localStorage. They stay in that browser and are not synced or visible to other visitors. Public submissions and cross-device accounts require a database and sign-in service.

## Deployment

The included GitHub Actions workflow publishes the repository root to GitHub Pages after pushes to `main`. In **Settings → Pages**, select **GitHub Actions** as the build and deployment source if it is not already selected. The site has no build step or runtime dependency.
