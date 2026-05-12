# FamilySearch Research

Local-first FamilySearch research support for ancestor-story development.

This is meant to help with:

- signing into a FamilySearch account through your custom app key
- finding the current user and linked tree person
- pulling an ancestor's ancestry, notes, sources, and memories
- exporting a local dossier you can turn into a book source packet later

## Current App Key

Gmail has the FamilySearch beta app key Gordon Clarke sent on **January 31, 2025**.

The email also said:

- it was enabled on **beta**
- the **client_id is the AppKey**
- Gordon could provide callback URIs if needed

That means this repo should start against the FamilySearch beta environment unless you later get this app approved for production too. Keep the actual app key in the ignored local config, not in Git.

## Files

- Script: `scripts/familysearch_story_research.py`
- Local config: `config/familysearch.local.json`
- Local token: `secrets/familysearch-token.json`
- Local exports: `research/familysearch/exports/`

Those local files are gitignored.

## Setup

1. Write the local config template:

```bash
cd ~/Documents/Codex/personal/family/ancestor-books
python3 scripts/familysearch_story_research.py init-config
```

2. Put your app key into `config/familysearch.local.json`.

Default settings point at beta:

- auth base: `https://ident.familysearch.org/cis-web/oauth2/v3`
- api base: `https://apibeta.familysearch.org/platform`
- redirect uri: `http://127.0.0.1:8788/callback`

3. Make sure that redirect URI is registered with FamilySearch for the app key.

4. Run OAuth:

```bash
python3 scripts/familysearch_story_research.py oauth-authorize
```

## Useful Commands

Read the current signed-in user:

```bash
python3 scripts/familysearch_story_research.py current-user
```

Read the current linked tree person:

```bash
python3 scripts/familysearch_story_research.py current-person
```

Read a specific person:

```bash
python3 scripts/familysearch_story_research.py person --person-id KW7S-BQ3
```

Pull ancestry:

```bash
python3 scripts/familysearch_story_research.py ancestry --person-id KW7S-BQ3 --generations 4
```

Pull sources, memories, and notes:

```bash
python3 scripts/familysearch_story_research.py sources --person-id KW7S-BQ3
python3 scripts/familysearch_story_research.py memories --person-id KW7S-BQ3
python3 scripts/familysearch_story_research.py notes --person-id KW7S-BQ3
```

Export a local story dossier:

```bash
python3 scripts/familysearch_story_research.py story-dossier --person-id KW7S-BQ3 --generations 4
```

That writes:

- `person.json`
- `ancestry.json`
- `notes.json`
- `sources.json`
- `memories.json`
- `README.md`

under `research/familysearch/exports/<PERSON_ID>/`.

## How This Fits Ancestor Books

Recommended flow:

1. Pull a dossier for one ancestor.
2. Read notes, source titles, and memory descriptions for likely story material.
3. If the source is strong enough, copy the distilled story material into a book project's `manuscript/source-outline.md`.
4. Keep raw FamilySearch exports local and separate from the polished source outline.

That separation matters. The project files should carry your curated source notes, not a raw dump of private family data.

## Limitations

- This is read-only scaffolding.
- It does not yet download memory binaries or attached documents.
- It does not yet map FamilySearch people directly into book project folders.
- It assumes the beta app key and callback URI are valid for your FamilySearch account.
