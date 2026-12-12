# Should multi-agent systems discard incorrect answers?

**Wrong but Useful: Trajectory Value Beyond Answer Correctness in Multi-Agent Messages** · arXiv preprint

Chih-Hsuan Yang¹\*, Anjir Ahmed Chowdhury², Cheng-Hau Yang¹, Weijian Zheng¹, Fernando Llorente³, Xiaolong Ma¹, Xinyang Li², Eliu A. Huerta¹⁴, Feng Yan², Ian T. Foster⁴¹, Rajeev Thakur¹

¹ Argonne National Laboratory · ² University of Houston · ³ Brookhaven National Laboratory · ⁴ University of Chicago · \* bellayang@anl.gov

[Paper](https://arxiv.org/abs/2608.14375) · [PDF](https://arxiv.org/pdf/2608.14375) · [Project site](https://chihhsuan-yang.github.io/AAAI_Wrong-but-Useful/) · [Dataset](https://huggingface.co/datasets/AgentsSci/AAAI_Wrong-but-Useful) · [BibTeX](citation.bib)

**Data use.** The full dataset is non-commercial. Do not train on LAB-Bench. Consult the [dataset card](https://huggingface.co/datasets/AgentsSci/AAAI_Wrong-but-Useful) for source-specific terms, the missing contamination canary and the disputed Omni-MATH-2 license.

An agent team can filter proposals by their final answers, but a message with a wrong answer may contain reasoning that helps the solver. Diverse Hypothesis Deliberation (DHD) caches independently generated messages and replays the same receiving agent with an individual message present or removed. The difference in the receiver’s probability of answering correctly measures that message’s *trajectory value* in that pool.

## Findings

- Across five mathematics and science benchmarks, the strongest evidence came from Gemma. In fresh calls, 34 of 73 selected wrong-answer messages passed individual confirmation. The conservative result depended on SciBench. Evidence for gpt-oss was weaker. See Figure 1 and Table 5.
- On held-out replay blocks of the same problems, a Gemma rule using message-specific measurements improved accuracy by 1.61 percentage points over the strongest tested correctness-only rule (95% interval 1.01–2.25). Table 6 reports the comparison. Predicting that benefit on new problems remains an open question.

## Reproduce the archive analysis

The bundled data support offline regeneration of six figures, leave-one-out summary counts and two robustness tables from the [original measurement study](https://arxiv.org/abs/2608.14375v1). The fresh-call confirmation experiment is outside this archive's coverage. The [reproduction map](docs/PAPER_REPRODUCTION_MAP.md) identifies the inputs available for each result.

From the repository root, use Python 3.11 or later and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock
python -m pytest
python scripts/validate_inputs.py
bash scripts/reproduce_analysis.sh
```

The analysis writes six figures in PDF, PNG and SVG formats plus two JSON summaries to `reproduced/`. Both comparisons against the expected summaries should print `PASS`. The [reproduction guide](REPRODUCE.md) specifies which rows and columns are recomputed, and which are covered only by checksums. To verify all tracked files, run `shasum -a 256 -c SHA256SUMS`.

| Research task | Start here |
|---|---|
| Find a figure’s underlying numbers or a table’s coverage | [Figure source files](figures/) and [paper-to-artifact map](docs/PAPER_REPRODUCTION_MAP.md) |
| Measure the effect of hiding a message in your own pool | [DHD implementation](src/dhd/), [protocol configuration](configs/paper/), and [live replay instructions](REPRODUCE.md#4-protocol-smoke-test-procedure-not-byte-identical-text) |
| Reuse the recorded measurements | [Hugging Face dataset and scope filters](https://huggingface.co/datasets/AgentsSci/AAAI_Wrong-but-Useful), [bundled derived data](data/derived/) |
| Check environment, model identity or data rights | [Environment](ENVIRONMENT.md), [upstream models](docs/MODEL_DEPENDENCIES.md), [data licensing](DATA.md), [third-party notices](THIRD_PARTY_NOTICES.md) |

The recorded results concern particular message pools and receivers. A single correctness flip may reflect sampling variation. Benchmark-level rates vary, and rates pooled within a model family apply only to their stated denominators. In the masking diagnostic, the exact paired test with ties gives p = 0.0547 for reasoning-masked versus full messages. The results do not establish which part of every message to retain.

## Related research

[Precise but Uncoupled](https://chihhsuan-yang.github.io/NeurIPS26_Precise-but-Uncoupled/) asks whether feedback leads to a repair. The [research agenda](https://chihhsuan-yang.github.io/projects/#agent-design) connects communication to roles, correction and memory.

## Citation and contact

Use the [paper citation](citation.bib) or [CITATION.cff](CITATION.cff). Code is distributed under the [MIT License](LICENSE). Corresponding author: Chih-Hsuan Yang, bellayang@anl.gov.

## Acknowledgments

This research used resources of the Argonne Leadership Computing Facility, a
U.S. Department of Energy (DOE) Office of Science user facility at Argonne
National Laboratory (ANL) operated under Contract No. DE-AC02-06CH11357. The
work was also supported under the same contract by the DOE Office of Science's
Advanced Scientific Computing Research Program and by Laboratory Directed
Research and Development (LDRD) funding from ANL, provided by the Director, DOE
Office of Science.
