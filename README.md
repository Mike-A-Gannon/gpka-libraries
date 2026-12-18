# GPKA libraries

This repository is where the GPKA tool finds the libraries a person can install: the catalog, one manifest for each library, and the packs on its Releases. It holds no program code and no database.

- `libraries/catalog.json` names each library, where the tool gets it, and its manifest.
- `libraries/<id>/manifest.csv` lists every document of a library, with the checksum of each file.
- Each Release `library-<id>-<version>` carries the pack of a library: one zip of its files, under 2 GiB.

The law (the U.S. Code, the Code of Federal Regulations and the Constitution) is not kept here: the tool takes it straight from its official publishers.

Never here: a document held by its marking or by its owner's decision, and a database. Every manifest is written after the release screen of the library it comes from.

This is not an official source of law or policy. The documents are public works of the United States Government, as their publishers printed them.

## State (18 December 2026)

The catalog names 11 libraries, and each has a manifest.

| Library | Documents | Files | MB | Where the tool gets it |
|---|---:|---:|---:|---|
| dod-issuances (DoD Directives and Instructions) | 1,117 | 1,117 | 335.1 | the Directives Division; a pack here as fallback (to come) |
| dodfmr (DoD Financial Management Regulation) | 331 | 331 | 135.8 | the FMR site; a pack here as fallback (to come) |
| cjcs (Joint Staff instructions, manuals, notices, guides) | 154 | 155 | 138.4 | the CJCS Directives Library; a pack here as fallback (to come) |
| navy (SECNAV instructions and manuals) | 122 | 122 | 34.2 | the Department of the Navy Issuances site; a pack here as fallback (to come) |
| mco-1 (Marine Corps orders below 5000) | 270 | 274 | 368.4 | MCPEL; a pack here (to come) |
| mco-2 (Marine Corps orders from 5000) | 186 | 188 | 191.7 | MCPEL; a pack here (to come) |
| usmc-messages (Marine Corps bulletins) | 19 | 20 | 8.7 | MCPEL; a pack here (to come) |
| marforeuraf (MARFOREURAF orders and bulletins) | 65 | 65 | 43.0 | only a pack here (to come): no public listing exists |
| usc (U.S. Code) | | 58 | 665.6 | the Office of the Law Revision Counsel |
| cfr (Code of Federal Regulations) | | 49 | 774.4 | the eCFR and GovInfo |
| constitution | | 0 | | the GPO House Manual files |

The Marine Corps Finance Policy Manual is limited distribution and is never published here, nor is the PRIUM. Each manifest was written after the release screen: a document with a classification or dissemination marking, one not screened, and one a person must look at first are not listed. `python -m gpka library check --into <this folder>` checks the catalog and every manifest.
