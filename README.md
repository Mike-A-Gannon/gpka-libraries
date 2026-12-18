# GPKA libraries

This repository is where the [GPKA](https://github.com/usgpo/uslm) tool finds the libraries a person can install: the catalog, one manifest for each library, and the packs on its Releases. It holds no program code and no database.

- `catalog.json` names each library, where the tool gets it, and its manifest.
- `libraries/<id>/manifest.csv` lists every document of a library, with the checksum of each file.
- Each Release `library-<id>-<version>` carries the pack of a library: one zip of its files, under 2 GiB.

The law (the U.S. Code, the Code of Federal Regulations and the Constitution) is not kept here: the tool takes it straight from its official publishers.

Never here: a document held by its marking or by its owner's decision, and a database. Every manifest is written after the release screen of the library it comes from.

This is not an official source of law or policy. The documents are public works of the United States Government, as their publishers printed them.
