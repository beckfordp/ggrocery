# Product Guidelines — gGrocery

## Language
Use the domain's words ([primer glossary](../docs/primer.md#words-the-domain-uses)):
slot, slot reservation, capacity, cutoff, amend, substitution rule, substitute, pick
list, tote, weighed item, drop. The same word in stories, APIs, events and UI.

## Stories
- The [story map](../docs/story-map.md) is the source; a story that changes the map
  changes the map first.
- Stories are written per release slice, in gluon's `docs/user-stories.md` format
  (US-N, tasks naming the service).

## Reuse
- [Reuse, not copies](../README.md#reuse-not-copies): gluon services as they are where
  they fit; where they don't, a change request in the gluon service's backlog. Never a
  copy of a gluon service.

## Repo hygiene
- Commits: `<type>(<scope>): <description>`, one line.
- Never commit `.idea/` or `.claude/`.
