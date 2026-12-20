# Coolify DevOps

Public skill library, also the `library/` subtree of a private deployment repo. Never include real domains, IPs, instance names, projects, resources, volumes or server policy. Use keys from the consumer’s `instance.yaml` and anonymous placeholders.

## Editing a skill

`skills/<name>/SKILL.md` frontmatter: matching name, imperative trigger description under 1024 characters, MIT license, compatibility, `metadata.author` and `metadata.version` matching `package.json`. Keep the body under 500 lines. Focus on defaults, exceptions and mistakes the agent cannot infer. Load deeper material from `references/` when needed.

The renderer in `skills/setup-coolify-devops/scripts/scaffold.js` builds consumer files from that skill’s `assets/`. Platform lessons belong in the source runbooks under `assets/docs/`, never only in rendered files. Fold hard-won platform lessons into the relevant skill in the same change. Skills follow those docs. Other skills read rendered `docs/`, not sibling skill directories. Keep `skills.sh.json` and the Claude plugin manifests consistent.

## Checks

`npm run check` runs scaffold smoke tests, template, skill, version and index validation. `npm run validate:plugin` also checks Claude locally. The plugin loader ignoring the root contributor guide is expected.

## Releasing

For published skill changes bump `package.json`, `.claude-plugin/plugin.json` and every skill’s `metadata.version` together. Add a dated version entry atop `CHANGELOG.md` for release notes. Check with `npm run validate:versions`.

Only publish through the authorised deployment repo’s `npm run publish-library` (`bin/publish-library.sh`). A push to public main can publish a release and artifacts. An existing version allows docs-only changes but rejects changed skill content. Never publish as part of a check.
