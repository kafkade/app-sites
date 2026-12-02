# app-sites

The public websites for the kafkade apps, built from shared components so they stay
consistent.

| Site | App | Status | Milestone |
| --- | --- | --- | --- |
| brega.kafkade.com | brega — tasks, habits, and capacity | planned | [brega.kafkade.com](https://github.com/kafkade/app-sites/milestone/3) |
| toku.kafkade.com | toku — a private personal library | planned | [toku.kafkade.com](https://github.com/kafkade/app-sites/milestone/2) |
| fond.kafkade.com | fond — recipes and cooking | planned | [fond.kafkade.com](https://github.com/kafkade/app-sites/milestone/4) |
| ldgr.kafkade.com | ldgr — zero-knowledge personal finance | planned | [ldgr.kafkade.com](https://github.com/kafkade/app-sites/milestone/1) |

## Where things stand

Nothing is built yet. The first step is the
[stack, layout, and hosting decision](https://github.com/kafkade/app-sites/issues/1),
then the [shared foundation](https://github.com/kafkade/app-sites/issues/2) every site
uses ([Shared foundation milestone](https://github.com/kafkade/app-sites/milestone/5)).

## Principles

- **Static and private:** no third-party requests, fonts, or analytics on page load.
- **Honest:** every claim traces to the app's own docs; apps that aren't published show a
  pre-release state, never a dead store link; no invented testimonials or numbers.
- **On brand:** each site uses its app's assets from the app repository's `brand/` folder
  and follows the [kafkade app system](https://github.com/kafkade/brand). App names are
  lowercase everywhere.

## Related

- Brand rules, colour registry, and fonts: [kafkade/brand](https://github.com/kafkade/brand)
- Each app's brand assets: `brand/` in [brega](https://github.com/kafkade/brega),
  [toku](https://github.com/kafkade/toku), [fond](https://github.com/kafkade/fond), and
  [ldgr](https://github.com/kafkade/ldgr)
- Repository settings: kafkade/github-infra (`repos/app-sites/`)
