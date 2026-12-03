# LLM4Secrets

We study how secrets such as API keys, tokens and credentials leak into software artifacts, and how large language models can detect them. Our approach uses regular expressions to find candidate strings, then an LLM to decide which candidates are real secrets. This removes most of the false positives that make regex-based scanners hard to use.

## Papers

| Paper | Venue | Links | Code and data |
|---|---|---|---|
| Secret Breach Detection in Source Code with Large Language Models | ESEM 2025 | [DOI](https://doi.org/10.1109/ESEM64174.2025.00021) · [arXiv](https://arxiv.org/abs/2504.18784) · [Zenodo](https://doi.org/10.5281/zenodo.15273217) | [secrets-in-code](https://github.com/LLM4Secrets/secrets-in-code) |
| Secret Leak Detection in Software Issue Reports using LLMs: A Comprehensive Evaluation | MSR 2026 | [DOI](https://doi.org/10.1145/3793302.3793348) · [arXiv](https://arxiv.org/abs/2410.23657) · [Zenodo](https://doi.org/10.5281/zenodo.17430335) | [secrets-in-issues](https://github.com/LLM4Secrets/secrets-in-issues) |

## Repositories

- **[secrets-in-code](https://github.com/LLM4Secrets/secrets-in-code)**: secret detection in source code, evaluated on SecretBench data from 818 GitHub repositories. Fine-tuned LLaMA-3.1 8B and Mistral-7B reach F1 scores up to 0.985.
- **[secrets-in-issues](https://github.com/LLM4Secrets/secrets-in-issues)**: a benchmark of 54,148 instances from GitHub issue reports, including 5,881 manually verified secrets, with baselines, fine-tuned LLMs and an in-the-wild evaluation on 178 repositories.

Each repository has a `CITATION.cff` file, so GitHub's "Cite this repository" button gives the paper's citation.
