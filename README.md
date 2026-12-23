# GPKA libraries

This repository is where the GPKA tool finds the libraries a person can install: the catalog, one manifest for each library, and the packs on its Releases. It holds no program code and no database.

- `libraries/catalog.json` names each library, where the tool gets it, and its manifest.
- `libraries/<id>/manifest.csv` lists every document of a library, with the checksum of each file.
- A Release (`packs-2026.12.17`, the first) carries the packs: one zip of each library's files, under 2 GiB, with its `.sha256`.

The law (the U.S. Code, the Code of Federal Regulations and the Constitution) is not kept here: the tool takes it straight from its official publishers.

Never here: a document held by its marking or by its owner's decision, and a database. Every manifest is written after the release screen of the library it comes from.

This is not an official source of law or policy. The documents are public works of the United States Government, as their publishers printed them.

## State (24 December 2026)

The catalog names 11 libraries, and each has a manifest.

| Library | Documents | Files | MB | Where the tool gets it |
|---|---:|---:|---:|---|
| dod-issuances (DoD Directives and Instructions) | 1,117 | 1,117 | 335.1 | the Directives Division; a pack here as fallback |
| dodfmr (DoD Financial Management Regulation) | 331 | 331 | 135.8 | the FMR site; a pack here as fallback |
| cjcs (Joint Staff instructions, manuals, notices, guides) | 154 | 155 | 138.4 | the CJCS Directives Library; a pack here as fallback |
| navy (Department of the Navy instructions, manuals and notices) | 1,030 | 1,030 | 367.7 | the Department of the Navy Issuances site; a pack here as fallback |
| mco-1 (Marine Corps orders below 5000) | 270 | 274 | 368.4 | MCPEL; a pack here |
| mco-2 (Marine Corps orders from 5000) | 186 | 188 | 191.7 | MCPEL; a pack here |
| usmc-messages (Marine Corps bulletins) | 19 | 20 | 8.7 | MCPEL; a pack here |
| marforeuraf (MARFOREURAF orders and bulletins) | 65 | 65 | 43.0 | only the pack here: no public listing exists |
| usc (U.S. Code) | | 58 | 665.6 | the Office of the Law Revision Counsel |
| cfr (Code of Federal Regulations) | | 49 | 774.4 | the eCFR |
| constitution | | 0 | | the GPO House Manual files |

The packs are on the Releases [packs-2026.12.17](https://github.com/Mike-A-Gannon/gpka-libraries/releases/tag/packs-2026.12.17) and, for the Navy, [packs-2026.12.24](https://github.com/Mike-A-Gannon/gpka-libraries/releases/tag/packs-2026.12.24) (subjects 1000 to 13000): every file in a pack is one its manifest lists, by checksum, and nothing else. Install one with `python -m gpka library add <id>` (the tool downloads the pack and checks it), or from a pack you downloaded with `python -m gpka library add <id> --from gpka-library-<id>-2026.12.17.zip`.

The Marine Corps Finance Policy Manual is limited distribution and is never published here, nor is the PRIUM. Each manifest was written after the release screen: a document with a classification or dissemination marking, one not screened, and one a person must look at first are not listed. `python -m gpka library check --into <this folder>` checks the catalog and every manifest.
