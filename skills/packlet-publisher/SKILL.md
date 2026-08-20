---
name: packlet-publisher
description: Create or update a Jinnang review draft from one to twenty local Agent Skills when the user intends to publish them through Packlet.
---

# Packlet Publisher

Use the latest official CLI through `npx`; do not install or copy a second publisher implementation.

1. Select the repository or directory that contains the source and the exact `SKILL.md` paths to include. Pass each selected path with a separate `--skill`. The CLI accepts 1–20 Skills and uploads only their directory subtrees.
2. Read the proposal schema before constructing proposal JSON:

   ```bash
   npx --yes --package @packlet-ai/cli@latest packlet schema
   ```

   Write all user-facing proposal copy in the language of the user's current conversation, or in the language the user requests. Apply this rule to the Pouch title and description, input labels and descriptions, placeholders, and choice labels. Keep code identifiers, environment variable names, paths, URLs, and proper nouns in their source form when translation would change their meaning. The source Skill's language does not set the proposal language.

3. Create or update the review draft. Use `personal` or a Workspace ID for `--workspace`. Generate a new UUID for `--request-id`; reuse it only when retrying the exact same request.

   ```bash
   npx --yes --package @packlet-ai/cli@latest packlet draft create \
     --workspace personal \
     --root /absolute/path/to/source-root \
     --skill skills/example/SKILL.md \
     --proposal /absolute/path/to/proposal.json \
     --request-id 00000000-0000-4000-8000-000000000000
   ```

   For an existing Pouch, use `draft update` and add `--pouch` with its Pouch ID or management URL. Do not compare files to decide whether an update is worthwhile; the user's intent to submit an update is sufficient.

`--proposal -` reads JSON from stdin. Add `--origin https://...` only when the user explicitly targets another Jinnang deployment.

The first command that needs authorization prints a verification URL and code to stderr. Ask the user to approve that device request in Jinnang, then let the same command continue. Never request, print, copy, or send a Publisher Token.

Read the single terminal JSON object from stdout. Success contains `status: "draft_created"` and `review_url`; return that URL to the user. An error contains `status: "error"`, `code`, and may include `issues` or `agent_message`; explain those fields without inventing a successful result.

This workflow creates a review draft only. It never authorizes the Agent or CLI to publish the Pouch.
