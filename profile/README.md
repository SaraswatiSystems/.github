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
| **LLM Training Framework** | Train GPT-2 from scratch on one NVIDIA GPU, with no PyTorch in the training path. On an RTX 3090 it matches PyTorch mixed-precision training speed at batch 4 and is slower at larger batches; see [Performance](https://saraswatisystems.github.io/llm-training/wiki/Performance.html). Three models trained with it are on Hugging Face, with two 4-bit builds of Qwen2.5-Coder that we quantised | [Repository](https://github.com/SaraswatiSystems/llm-training) · [Documentation](https://saraswatisystems.github.io/llm-training/) · [Release 1.1.1](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.1.1) · [Models](https://huggingface.co/saraswatisystems) |
| **MyLang** | Try an experimental systems language whose compiler is written in itself and builds itself byte-for-byte, with no assembler, linker or C library. Early preview: 33 of 117 example programs work; see [What does not work yet](https://saraswatisystems.github.io/mylang/wiki/Limits.html) | [Repository](https://github.com/SaraswatiSystems/mylang) · [Documentation](https://saraswatisystems.github.io/mylang/) · [Release 0.1.0-preview](https://github.com/SaraswatiSystems/mylang/releases/tag/v0.1.0-preview) |

The Universal Database and LLM Training Framework documentation have step-by-step guides, a cheat sheet and practice labs with solutions. The MyLang documentation is a language guide with tested examples and a list of known limits.

## Latest releases

- 2026-12-23 — Qwen2.5-Coder [1.5B](https://huggingface.co/saraswatisystems/Qwen2.5-Coder-1.5B-Instruct-AWQ-GPTQ) and [7B](https://huggingface.co/saraswatisystems/Qwen2.5-Coder-7B-Instruct-AWQ-GPTQ) Instruct, quantised to 4 bits with our own quantiser, on Hugging Face (standard AWQ format; Apache-2.0, as the original models)
- 2026-12-23 — [GPT-2 Large Wikipedia model](https://huggingface.co/saraswatisystems/gpt2-large-wiki-1024) updated to 250,000 training steps
- 2026-12-23 — [LLM Training Framework 1.1.1](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.1.1) (a guard for the optional whole-backward gradient scale when micro-batch sizes differ)
- 2026-12-23 — [LLM Training Framework 1.1.0](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.1.0) (gradient accumulation fix, two new training options)
- 2026-12-22 — [GPT-2 Wikipedia models](https://huggingface.co/saraswatisystems) on Hugging Face: Large (720M), Medium (312M) and Small (92M), context 1024, trained from scratch with the LLM Training Framework
- 2026-12-22 — [LLM Training Framework 1.0.1](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.0.1) (fixes four gradient bugs in 1.0.0)
- 2026-12-20 — [MyLang 0.1.0-preview](https://github.com/SaraswatiSystems/mylang/releases/tag/v0.1.0-preview) (pre-release)
- 2026-12-15 — [LLM Training Framework 1.0.0](https://github.com/SaraswatiSystems/llm-training/releases/tag/v1.0.0)
- 2026-12-15 — [Universal Database 1.0.0](https://github.com/SaraswatiSystems/universal-database/releases/tag/v1.0.0)

## Activity

| Project | Downloads | Stars | Forks |
|---|---|---|---|
| [Universal Database](https://github.com/SaraswatiSystems/universal-database) | ![Universal Database release downloads](https://img.shields.io/github/downloads/SaraswatiSystems/universal-database/total?label=downloads&color=blue) | ![Universal Database stars](https://img.shields.io/github/stars/SaraswatiSystems/universal-database?label=stars&color=blue) | ![Universal Database forks](https://img.shields.io/github/forks/SaraswatiSystems/universal-database?label=forks&color=blue) |
| [LLM Training Framework](https://github.com/SaraswatiSystems/llm-training) | ![LLM Training Framework release downloads](https://img.shields.io/github/downloads/SaraswatiSystems/llm-training/total?label=downloads&color=blue) | ![LLM Training Framework stars](https://img.shields.io/github/stars/SaraswatiSystems/llm-training?label=stars&color=blue) | ![LLM Training Framework forks](https://img.shields.io/github/forks/SaraswatiSystems/llm-training?label=forks&color=blue) |
| [MyLang](https://github.com/SaraswatiSystems/mylang) | ![MyLang release downloads](https://img.shields.io/github/downloads/SaraswatiSystems/mylang/total?label=downloads&color=blue) | ![MyLang stars](https://img.shields.io/github/stars/SaraswatiSystems/mylang?label=stars&color=blue) | ![MyLang forks](https://img.shields.io/github/forks/SaraswatiSystems/mylang?label=forks&color=blue) |

![Profile views](https://komarev.com/ghpvc/?username=SaraswatiSystems&label=Profile%20views&color=blue)

Downloads count the files attached to each project's releases. Profile views count loads of this page and are approximate.

## The stack

| Layer | What it is | Status | Where |
|---|---|---|---|
| Language | MyLang, our own systems language, compiled to native code; its compiler is written in itself and compiles itself | MyLang 0.1.0-preview released | [mylang](https://github.com/SaraswatiSystems/mylang) |
| Data engine | A multi-model database with five storage engines (row, column, time-series, blob, vector), built in pure Python with zero external dependencies | Universal Database 1.0.0 released | [universal-database](https://github.com/SaraswatiSystems/universal-database) |
| AI runtime | Custom CUDA training stack for GPT-2; our own 4-bit quantiser and serving engine, both private | LLM Training Framework 1.1.1 released, with three trained GPT-2 models and two quantised Qwen2.5-Coder models; serving engine in progress, not released | [llm-training](https://github.com/SaraswatiSystems/llm-training) · [models](https://huggingface.co/saraswatisystems) |
| Operating system | A kernel written in our own language; early prototypes boot in a virtual machine | In progress | Private |

The current status of every layer is on [The Stack](https://saraswatisystems.com/stack/). Other repositories stay private while we build, and public releases appear here as they are ready.

## Licence

Our public releases are **source-available**, not OSI "open source". Each is offered under either of two licences, at your choice:

- **PolyForm Noncommercial 1.0.0** — free for noncommercial use, personal research and study, and for charitable, educational, public research and government organizations.
- **PolyForm Small Business 1.0.0** — free for companies with fewer than 100 people and less than 1,000,000 USD revenue in the prior tax year (2019 dollars, inflation-adjusted). Commercial use is allowed.

Everyone else needs a commercial licence: email admin@saraswatisystems.com. The quantised Qwen2.5-Coder models are the exception: they are derived from Apache-2.0 models and stay under Apache-2.0. This is a summary only; the binding terms are in the `NOTICE` file of each repository.

## Contributing and security

- Contributions are welcome under each project's Contributor License Agreement. See [CONTRIBUTING](https://github.com/SaraswatiSystems/.github/blob/main/CONTRIBUTING.md).
- To report a security problem, see [SECURITY](https://github.com/SaraswatiSystems/.github/blob/main/SECURITY.md). Please do not open a public issue for it.

## Contact

- 🌐 [saraswatisystems.com](https://saraswatisystems.com)
- 💼 [LinkedIn](https://www.linkedin.com/company/saraswatisystems)
- ✉️ admin@saraswatisystems.com

Built in Bhārata · Saraswati Systems LLP
