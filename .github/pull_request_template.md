<!--
  .github/pull_request_template.md
  GitHub pre-fills every new PR description in this repo with this file.
  Text inside these comment markers is hidden when the PR is displayed,
  so the prompts guide you without cluttering the page.
  Never delete a section: write "None" instead, so a reviewer (future you)
  can see that you considered it.
-->

## What and why

<!-- What does this PR change, and why? Link the issue it closes, e.g. "Closes #12". -->

## How I tested it

<!-- The commands you ran and what they showed, tests added or changed, manual checks. -->

## Security

<!-- Answer every line. "None" is a valid answer; a blank is not. -->

- **New inputs or trust boundaries:** <!-- New endpoints, parameters, uploads, webhooks or outside calls? Where does untrusted data enter? -->
- **Data touched:** <!-- Which data is read, written or exposed? Any secrets, tokens or findings? -->
- **Authorization changes:** <!-- Who can now do something they couldn't before, or no longer can? -->
- **Threat model:** <!-- Link the updated file in docs/threat-models/, or write "No change, because ..." -->

## Explain-back

<!--
  In your own words, without looking at the diff: how does this change work,
  and what would break if its most important line were removed?
  If you can't explain a line, don't merge it.
-->

## Checklist

- [ ] No AI tool wrote code in this change
- [ ] CI is green
- [ ] I reviewed the diff on GitHub after a break
