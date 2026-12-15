<p align="center">
  <a href="https://saraswatisystems.com"><img src="https://saraswatisystems.com/assets/og.jpg" alt="Saraswati Systems — Knowledge is infrastructure." width="720"></a>
</p>

# Saraswati Systems

**Knowledge is infrastructure.** We are building a full software stack in-house — our own language, data engine, AI runtime and operating system — so that the systems which store, compute and speak knowledge can be owned, not rented.

We are named in honour of Maa Saraswati, the goddess of knowledge. *Vidyā for the information age.*

## Start here

| Product | What you can do with it | Links |
|---|---|---|
| **Universal Database** | Keep row, column, time-series, blob and vector data in one engine, with SQL and full-text search. Pure Python 3.12+, with no required dependencies | [Repository](https://github.com/SaraswatiSystems/universal-database) · [Documentation](https://saraswatisystems.github.io/universal-database/) · [Release 1.0.0](https://github.com/SaraswatiSystems/universal-database/releases/tag/v1.0.0) |
| **LLM Training Framework** | Train GPT-2 from scratch on one NVIDIA GPU, with no PyTorch in the training path. On an RTX 3090 it matches PyTorch mixed-precision training speed at batch 4 and is slower at larger batches; see [Performance](https://saraswatisystems.github.io/llm-training/wiki/Performance.html) | [Repository](https://github.com/SaraswatiSystems/llm-training) · [Documentation](https://saraswatisystems.github.io/llm-training/) · [Release 1.0.0](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.0.0) |

Both sets of documentation have step-by-step guides, a cheat sheet and practice labs with solutions.

## Latest releases

- 2026-12-15 — [LLM Training Framework 1.0.0](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.0.0)
- 2026-12-15 — [Universal Database 1.0.0](https://github.com/SaraswatiSystems/universal-database/releases/tag/v1.0.0)

## Activity

| Project | Downloads | Stars | Forks |
|---|---|---|---|
| [Universal Database](https://github.com/SaraswatiSystems/universal-database) | ![Universal Database release downloads](https://img.shields.io/github/downloads/SaraswatiSystems/universal-database/total?label=downloads&color=blue) | ![Universal Database stars](https://img.shields.io/github/stars/SaraswatiSystems/universal-database?label=stars&color=blue) | ![Universal Database forks](https://img.shields.io/github/forks/SaraswatiSystems/universal-database?label=forks&color=blue) |
| [LLM Training Framework](https://github.com/SaraswatiSystems/llm-training) | ![LLM Training Framework release downloads](https://img.shields.io/github/downloads/SaraswatiSystems/llm-training/total?label=downloads&color=blue) | ![LLM Training Framework stars](https://img.shields.io/github/stars/SaraswatiSystems/llm-training?label=stars&color=blue) | ![LLM Training Framework forks](https://img.shields.io/github/forks/SaraswatiSystems/llm-training?label=forks&color=blue) |

![Profile views](https://komarev.com/ghpvc/?username=SaraswatiSystems&label=Profile%20views&color=blue)

Downloads count the files attached to each project's releases. Profile views count loads of this page and are approximate.

## The stack

| Layer | What it is | Status | Where |
|---|---|---|---|
| Language | Our own systems language, compiled to native code; its second compiler is written in itself and compiles itself | Working | Internal |
| Data engine | A multi-model database with five storage engines (row, column, time-series, blob, vector), built in pure Python with zero external dependencies | Universal Database 1.0.0 released | [universal-database](https://github.com/SaraswatiSystems/universal-database) |
| AI runtime | Custom CUDA training stack for GPT-2; serving is in progress | LLM Training Framework 1.0.0 released; serving in progress | [llm-training](https://github.com/SaraswatiSystems/llm-training) |
| Operating system | A kernel written in our own language; early prototypes boot in a virtual machine | In progress | Private |

The current status of every layer is on [The Stack](https://saraswatisystems.com/stack/). The language is internal: we build it for our own operating system and products. Other repositories stay private while we build, and public releases appear here as they are ready.

## Licence

Our public releases are **source-available**, not OSI "open source". Each is offered under either of two licences, at your choice:

- **PolyForm Noncommercial 1.0.0** — free for noncommercial use, personal research and study, and for charitable, educational, public research and government organizations.
- **PolyForm Small Business 1.0.0** — free for companies with fewer than 100 people and less than 1,000,000 USD revenue in the prior tax year (2019 dollars, inflation-adjusted). Commercial use is allowed.

Everyone else needs a commercial licence: email admin@saraswatisystems.com. This is a summary only; the binding terms are in the `NOTICE` file of each repository.

## Contributing and security

- Contributions are welcome under each project's Contributor License Agreement. See [CONTRIBUTING](https://github.com/SaraswatiSystems/.github/blob/main/CONTRIBUTING.md).
- To report a security problem, see [SECURITY](https://github.com/SaraswatiSystems/.github/blob/main/SECURITY.md). Please do not open a public issue for it.

## Contact

- 🌐 [saraswatisystems.com](https://saraswatisystems.com)
- 💼 [LinkedIn](https://www.linkedin.com/company/saraswatisystems)
- ✉️ admin@saraswatisystems.com

Built in Bhārata · Saraswati Systems LLP
