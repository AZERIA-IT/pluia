# Pluia : serveur MCP pour interroger le PLU d'une parcelle

Pluia (aussi appelé PLU IA) est un serveur MCP distant qui donne à ChatGPT, Claude, Le Chat, Cursor ou VS Code les règles d'urbanisme d'une parcelle française. Vous donnez une adresse ou une référence cadastrale ; l'assistant obtient la zone du PLU ou du PLUi, le document en vigueur, les servitudes, et les règles (hauteur, emprise au sol, reculs, pleine terre, stationnement) avec **la page du règlement PDF officiel**.

- Adresse du serveur : `https://pluia.fr/mcp` (HTTP streamable, rien à installer)
- Présentation et connexion pas à pas : https://pluia.fr/ia
- Guide pour les agents : https://pluia.fr/SKILL.md
- Éditeur : AZERIA IT, https://pluia.fr

*English version [below](#english).*

## Exemple

> « Quelle hauteur maximale puis-je construire au 12 rue de l'Yvette, 91430 Igny ? Donne la page du règlement. »

Zone UH du PLU d'Igny : 10 m en toiture à pente, 7 m en toiture-terrasse (article 10, page 77 du règlement). Valeurs lues dans un dossier Pluia du 16 octobre 2026 ; vérifiez toujours le document en vigueur.

Autres questions possibles :

- « Quelle est la zone du PLU au 10 rue de la Paix, 75002 Paris ? »
- « Puis-je construire une piscine de 32 m² à 3 m de la limite ? »
- « Y a-t-il une servitude ou un avis de l'Architecte des Bâtiments de France sur ce terrain ? »

## Connecter Pluia à votre assistant

| Assistant | Étapes |
|---|---|
| ChatGPT | L'application Pluia est acceptée dans le répertoire : **Paramètres > Plugins**, cherchez « Pluia », installez, connectez-vous. Selon votre offre, votre région ou votre espace de travail, elle peut ne pas encore apparaître ; ajoutez alors `https://pluia.fr/mcp` comme serveur MCP personnalisé, sur le web. |
| Claude | **Personnaliser > Connecteurs**, cherchez « Pluia ». Ou en connecteur personnalisé : [`examples/claude-custom-connector.md`](examples/claude-custom-connector.md) |
| Le Chat (Mistral) | **Connecteurs > Ajouter un connecteur > Connecteur MCP personnalisé**, puis `https://pluia.fr/mcp` |
| Claude Code | `claude mcp add --transport http pluia https://pluia.fr/mcp`, puis `/mcp` pour se connecter |
| Cursor, VS Code, Codex | Fichiers prêts dans [`examples/`](examples) |

Il faut un compte Pluia avec une adresse e-mail confirmée. L'offre gratuite comprend 1 adresse et 1 question, sans carte bancaire ; les autres offres sont sur https://pluia.fr/pricing.

Deux façons de s'identifier : **OAuth 2.1** (conseillé, aucune clé à copier, accès révocable dans Compte > Applications connectées) ou une **clé d'API** créée dans Compte > Clés d'API et envoyée en `Authorization: Bearer <clé>`. Lisez-la depuis une variable d'environnement, ne la versionnez jamais.

## Outils

| Outil | Ce qu'il fait | Quota |
|---|---|---|
| `trouver_parcelle` | Parcelles pour une adresse, une référence cadastrale ou un point | non |
| `zonage_parcelle` | Zone du PLU, zones touchées, document d'urbanisme en vigueur | non |
| `servitudes_parcelle` | Servitudes, prescriptions, consultation de l'Architecte des Bâtiments de France | non |
| `poser_question` | Lit le règlement PDF officiel et répond en citant ses pages | 1 question |
| `regles_parcelle` | Règles déjà lues, avec valeur, condition, statut et preuve | non |
| `verifier_projet` | Avis règle par règle sur un projet, d'après vos mesures | non |
| `citer_reglement` | Texte d'une page du règlement | non |
| `etat_document` | Quel règlement est en vigueur, et s'il a changé | non |
| `analyser_parcelle` | Enregistre le dossier de la parcelle, sans lire le règlement | non |
| `lister_dossiers` | Vos dossiers | non |
| `generer_rapport` | Rapport PDF du dossier | 1 export |
| `consulter_quotas` | Votre offre et ce qu'il vous reste | non |

Ordre habituel : `trouver_parcelle`, `zonage_parcelle`, puis `poser_question`, une question par sujet. Les arguments sont dans le [tableau anglais](#tools).

## Pluia ou API Carto ?

[API Carto](https://apicarto.ign.fr) (IGN) et l'API du [Géoportail de l'urbanisme](https://www.geoportail-urbanisme.gouv.fr/) sont publiques et gratuites. Elles donnent le zonage, les prescriptions, les servitudes et le lien vers le règlement : si cela vous suffit, utilisez-les directement. Pluia s'appuie sur elles et ajoute la lecture du règlement : la valeur de la règle, sa condition et la page qui la prouve.

## Sources

Géoportail de l'urbanisme (zonage, documents, règlements, prescriptions), Géoplateforme de l'IGN et Base adresse nationale (adresses), API Carto (cadastre).

## Limites

- France uniquement, documents publiés sur le Géoportail de l'urbanisme. Règlement national d'urbanisme, carte communale ou document absent : aucune règle de zone.
- Seule une valeur relue à la page citée est marquée vérifiée. Sans preuve, la réponse est un refus, pas une supposition.
- Une source qui ne répond pas est signalée : ce n'est jamais une absence de règle.
- L'avis sur un projet repose sur vos mesures ; il est indicatif.
- Pluia n'est ni un certificat d'urbanisme, ni une autorisation, ni un conseil juridique. Confirmez les règles importantes auprès de la mairie avant un dépôt.

Ce dépôt contient la documentation et des exemples de configuration (licence MIT). Le service Pluia n'est pas open source.

Contact : contact@pluia.fr

---

# English

Remote MCP server for French zoning rules (PLU / PLUi). Give it an address or a cadastral parcel in France: it returns the zone, the planning document in force, and the key rules of the zone, each value cited with the page of the official PDF regulation.

- Server URL: `https://pluia.fr/mcp` (Streamable HTTP)
- Service: https://pluia.fr (published by AZERIA IT)
- Page for AI assistants: https://pluia.fr/ia
- Agent guide (plain Markdown): https://pluia.fr/SKILL.md
- MCP registry names: `fr.pluia/pluia` (current entry) and `io.github.AZERIA-IT/pluia`

This repository contains documentation and client configuration examples only. The Pluia service itself is not open source and its code is not published here. The documentation and examples are under the MIT license (see [LICENSE](LICENSE)).

## What it does

Pluia reads the planning regulation (plan local d'urbanisme) that applies to a parcel and gives back the rules with their proof: the page number and a link to the official PDF at that page. A rule is only labelled "verified" when its value was re-read on the cited page; other values carry their own status (official text to read, conditional, undetermined, and so on) so an assistant can say what is certain and what is not.

Typical uses:

- find the parcel behind an address or a cadastral reference;
- get the zone of a parcel and the planning document in force;
- list servitudes, prescriptions and heritage constraints that add to the zone rules;
- read key rules (footprint, height, setbacks, open ground, parking) with their pages;
- check a small project (extension, pool, garage, shed...) rule by rule, from measures you declare;
- quote the text of a page of the regulation.

The tool names, descriptions and messages are in French. Argument names are in English.

## Connect

Two ways to authenticate, both against `https://pluia.fr/mcp`:

1. **OAuth 2.1 with your Pluia account** (no key to copy). The client opens pluia.fr, you sign in, you see the application name and the access requested, then you choose Authorize or Deny. Authorization code flow with PKCE (S256). Dynamic client registration and client metadata documents are supported. Discovery documents:
   - https://pluia.fr/.well-known/oauth-protected-resource
   - https://pluia.fr/.well-known/oauth-authorization-server

   Scopes: `read`, `analyze`, `studio`, `report`, `ask`. You can withdraw an access at any time in your Pluia account (Compte, Applications connectées).
2. **API key**, created in your Pluia account (Compte, Clés d'API), sent on every request as `Authorization: Bearer <key>`. Read it from an environment variable; never commit it.

Both require a Pluia account with a confirmed e-mail address. A free plan exists (1 address and 1 question, no payment card); quotas depend on your plan. See https://pluia.fr/pricing for what each plan includes.

The server is stateless and answers with JSON (`POST` only, no streaming, no session). It serves MCP revision `2026-07-28` and falls back to `2025-11-25`.

## Tools

`tools/list` only shows the tools your access allows. Tools marked "uses quota" consume one unit of your plan's quota per call. These tools are annotated as not read-only, so most clients ask for your confirmation before calling them. `consulter_quotas` shows what is left.

| Tool | What it does | Main arguments | Scope | Quota |
|---|---|---|---|---|
| `trouver_parcelle` | Finds candidate parcels (IDU, commune, section, number, area, address) | one of: `address`, `idu`, `insee`+`section`+`number` (+`prefix`), `lat`+`lon`; `limit` | read | no |
| `zonage_parcelle` | Zone at the parcel, zones it touches, planning document in force, indexing state | `idu` | read | no |
| `servitudes_parcelle` | Servitudes, prescriptions and heritage constraints (including the need to consult the Architecte des Bâtiments de France), with sources | `idu` | read | no |
| `etat_document` | Whether Pluia can read the regulation of a commune, a document or a dossier, and whether it is up to date | exactly one of `insee`, `document_id`, `dossier_id` | read | no |
| `lister_dossiers` | Your dossiers (parcel analyses), newest first | `idu` (filter), `limit`, `offset` | read | no |
| `analyser_parcelle` | Saves the dossier of a parcel (zone, planning document in force, servitudes) without reading the regulation; `poser_question` reads it | `idu`, `zone` | analyze | no |
| `regles_parcelle` | Key rules of a dossier, or rules already proven for the zone of a parcel, each with value, status, condition and proof (page, excerpt, PDF link) | `dossier_id` or `idu`, `include_topics` | read | no |
| `citer_reglement` | Text of one page of the official regulation cited by one of your dossiers, with its PDF link | `document_id`, `page` | read | no |
| `verifier_projet` | Rule-by-rule verdict for a project, from the measures you declare | `dossier_id`, `project_type`, `measures`, `answers` | studio | no |
| `poser_question` | Reads the official PDF regulation and answers one question about a parcel, with cited pages; no dossier needed | `question`, and `idu` or `dossier_id`; `zone` | ask | 1 question |
| `generer_rapport` | PDF report of the dossier (same document as in the Pluia app) | `dossier_id`, `include_pdf` | report | 1 export |
| `consulter_quotas` | Your plan, the scopes of your access, remaining quotas | none | read | no |

`verifier_projet` project types: `construction_neuve`, `extension`, `veranda`, `piscine`, `garage`, `carport`, `annexe`, `pool_house`, `abri_jardin`, `abri`.

Notes:

- `generer_rapport` for the same dossier on the same day is not charged twice.
- `poser_question` usually takes 1 to 3 minutes. The tool answers `processing` with a `retry_after` delay; calling again with the same arguments returns the answer without a second charge.
- The server also exposes resources (`pluia://dossiers/{id}/regles`, `pluia://documents/{id}/pages/{page}`) and one prompt, `verifier_faisabilite`.

## Install by client

Ready-to-copy files are in [`examples/`](examples). Each client's syntax was checked against its documentation (linked below).

| Client | File or steps | Documentation |
|---|---|---|
| Claude (claude.ai and desktop app) | [`examples/claude-custom-connector.md`](examples/claude-custom-connector.md) (custom connector, OAuth). Pluia is also listed in Claude's connector directory (see https://pluia.fr/ia). | https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp |
| ChatGPT | The Pluia app is accepted in the ChatGPT directory: **Settings > Plugins**, search "Pluia", install, connect (OAuth). Depending on your plan, region or workspace it may not appear yet; on the web you can then add `https://pluia.fr/mcp` as a custom MCP server. | https://pluia.fr/ia |
| Claude Code | `claude mcp add --transport http pluia https://pluia.fr/mcp` then `/mcp` to sign in (OAuth); or with a key: [`examples/claude-code.mcp.json`](examples/claude-code.mcp.json) | https://code.claude.com/docs/en/mcp |
| Cursor | [`examples/cursor.mcp.json`](examples/cursor.mcp.json) (`~/.cursor/mcp.json`) | https://cursor.com/docs/context/mcp |
| VS Code | [`examples/vscode.mcp.json`](examples/vscode.mcp.json) (`.vscode/mcp.json`) | https://code.visualstudio.com/docs/copilot/customization/mcp-servers |
| Codex CLI | [`examples/codex.config.toml`](examples/codex.config.toml) (`~/.codex/config.toml`) | https://developers.openai.com/codex/mcp |

Timeouts: `poser_question` can take up to about 3 minutes. If your client has a short default tool timeout, raise it (the Claude Code and Codex examples set one).

With a key in a file that is committed to a repository, anyone with read access gets the key. Prefer OAuth, or an environment variable as in the examples.

## Example questions

Once connected, ask in plain language, with an address or a parcel:

- "What is the PLU zone at 10 rue de la Paix, 75002 Paris?"
- "What is the maximum height on this parcel? Give me the page of the regulation."
- "Can I build a 32 m² pool 3 m from the boundary on this parcel?"
- "Is there a servitude or an Architecte des Bâtiments de France review on this plot?"

The assistant chooses the tools. The usual order is `trouver_parcelle`, `zonage_parcelle`, then `poser_question` with the parcel identifier, one question per topic. `lister_dossiers` and `regles_parcelle` reuse what has already been read.

## Data sources

What the service reads, as documented for these tools:

- Géoportail de l'urbanisme (GPU): zoning, planning documents and their PDF regulations, prescriptions.
- Géoplateforme (IGN) address search, with the Base adresse nationale as fallback: address to parcel.
- API Carto cadastre: parcels and their geometry.

Servitudes and heritage constraints are returned with their source in each answer.

## Limits

- France only. Only planning documents published on the Géoportail de l'urbanisme are read. For a parcel under the national rule (RNU), a communal map (carte communale) or with no published document, no zone rule is given.
- `poser_question` reads the regulation directly, even for a commune Pluia has not indexed. When no proof is found it answers `refused`; it does not fill the gap.
- Only values re-read on the cited page are marked verified. Others are returned with their status and the page link, to be read.
- When a source does not answer (for example the Géoportail), the answer says so; it is never an absence of rule.
- A parcel can touch several zones; the choice of zone is left to the user. A `nearest_parcel` match is the closest parcel to a point and is uncertain.
- A project verdict relies on the measures you declare, not on a survey. It is indicative.
- Pluia is not a certificat d'urbanisme, not an authorization and not legal advice. It does not replace the urban planning service of the mairie, a lawyer or an urban planner. Confirm important rules with the mairie before filing.
- Coverage by commune and the share of rules that are verified are not stated here; the service reports them per commune and per dossier.
- Only documents of your own dossiers can be quoted with `citer_reglement`.

## Registry

Listed in the [MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=pluia) as `fr.pluia/pluia` and `io.github.AZERIA-IT/pluia`. The [`server.json`](server.json) in this repository is the entry with the repository field.

## Contact

contact@pluia.fr · https://pluia.fr
