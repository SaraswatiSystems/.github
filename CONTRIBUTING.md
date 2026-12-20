# Contributing to Saraswati Systems projects

Thank you for wanting to help. This page applies to every public repository of Saraswati Systems.

## Before you start

- **Open an issue first** for anything larger than a small fix. Describe the problem and the change you propose. This avoids work on something we cannot merge.
- **Read the licence.** Our projects are source-available under PolyForm licences, not OSI open source. The `NOTICE` file of each repository has the binding terms.

## The Contributor License Agreement

We accept contributions only under the Contributor License Agreement (CLA) of the project. It is the file `CLA.md` in each repository:

- [LLM Training Framework CLA](https://github.com/SaraswatiSystems/llm-training/blob/main/CLA.md)
- [MyLang CLA](https://github.com/SaraswatiSystems/mylang/blob/main/CLA.md)
- [Universal Database CLA](https://github.com/SaraswatiSystems/universal-database/blob/main/CLA.md)

You keep ownership of your contribution. The CLA gives the company the rights it needs to distribute the project under its licences, including commercial licences.

To sign, follow the "How to sign" section of the CLA: send the email it describes to admin@saraswatisystems.com with the subject "CLA signature". Please sign before your first pull request.

## Making a change

1. Fork the repository and create a branch for your change.
2. Keep the change small and focused on one thing.
3. Run the project's tests. The README of each repository says how.
4. Update the documentation when behaviour changes. The guides are in `docs/wiki/`.
5. Open a pull request. Say what the change does, why, and how you tested it.

## Reporting a bug

Open an issue in the repository of the project. Include the exact command or code, the full error or output, and your environment (operating system, Python version, for the training framework the GPU model and CUDA version, and for MyLang the SHA-256 of `bin/mylangc`).

## Security problems

Do not open a public issue. Follow [SECURITY.md](SECURITY.md).
