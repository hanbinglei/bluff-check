# Academic basis & references

## Core support

### Self-Refine (NeurIPS 2023)

Madaan, A., Tandon, N., Gupta, P., et al. "Self-Refine: Iterative Refinement with
Self-Feedback." NeurIPS 2023. arXiv:2303.17651. https://selfrefine.info/

- **Finding:** an LLM can generate feedback on its own output and iteratively refine it,
  improving quality across 7 tasks (reported average gain ~20% on their benchmarks).
- **Relevance:** the most direct basis for Bluff Check — it validates the
  generate → feedback → refine pattern.
- **Difference:** Self-Refine typically runs multiple rounds with multi-step prompts.
  Bluff Check fixes this to a single, low-token pass with an explicit skip list.

### Constitutional AI (Anthropic, 2022)

Bai, Y., Kadavath, S., et al. "Constitutional AI: Harmlessness from AI Feedback."
arXiv:2212.08073.

- **Finding:** guiding a model to self-critique and revise against a set of principles
  measurably improves harmlessness and helpfulness.
- **Relevance:** supports using a structured principle/dimension list over vague doubt.

### Lost in the Middle (Liu et al., 2023)

Liu, N. F., Lin, K., Hewitt, J., et al. "Lost in the Middle: How Language Models Use
Long Contexts." TACL 2024. arXiv:2307.03172.

- **Finding:** model performance is highest when relevant information is at the start or
  end of the context and drops for information in the middle (a U-shaped curve).
- **Relevance:** the basis for the `context > 2000 tokens` and `instruction_in_middle`
  factors in the review-need score.

### DSPy (Khattab et al., 2023)

Khattab, O., et al. "DSPy: Compiling Declarative Language Model Calls into Self-Improving
Pipelines." arXiv:2310.03714.

- **Finding:** treats prompting as programming, with assertions and self-refine modules.
- **Relevance:** supports the "score first, then improve the low-scoring dimensions"
  pattern as something reproducible and measurable.

---

## Counter-evidence (why the Pre-filter exists)

### Huang et al., 2023 — LLMs Cannot Self-Correct Reasoning Yet

Huang, J., Chen, X., Mishra, S., et al. "Large Language Models Cannot Self-Correct
Reasoning Yet." ICLR 2024. arXiv:2310.01798.

- **Finding:** with **no external feedback / oracle**, intrinsic self-correction on
  reasoning benchmarks (GSM8K, CommonSenseQA, HotpotQA) frequently *fails to improve*
  and **sometimes degrades** accuracy — the model can talk itself out of a correct answer.
  (The paper reports task-dependent drops; it does not report a single headline percentage,
  so this skill deliberately avoids quoting a precise figure.)
- **Impact on this skill:**
  - This is the counter-evidence Bluff Check is built to respect.
  - It directly motivates the Pre-filter — hard-blocking pure math/logic/reasoning answers.
  - It is cited in the "when to skip" table.
  - It is also why Step 5 emphasizes *external* execution feedback for code, rather than
    relying on pure self-critique.

### Kamoi et al., 2024 — When Can LLMs Self-Correct?

Kamoi, R., Zhang, Y., Zhang, N., et al. "When Can LLMs Actually Correct Their Own
Mistakes? A Critical Survey of Self-Correction of LLMs." TACL 2024. arXiv:2406.01297.

- **Finding:** a survey concluding that reliable self-correction generally requires
  external signals (tests, tools, verifiers); intrinsic self-correction works mainly for
  style/quality refinement, not for fixing factual or reasoning errors.
- **Impact:** supports scoping Bluff Check to *quality refinement* (code readability,
  docs, translation) and keeping correctness-critical checks on external feedback.

---

## Empirical observations (not formal citations)

### Sycophancy trap

LLMs lean toward agreeing with a user's implied judgment rather than genuinely finding
problems. Telling a model "there's a bug" often triggers a hollow apology-and-"fix" that
changes correct output.

**Mitigation:** structured review dimensions + role-shaping ("as a senior reviewer")
instead of a vague "look again" or "there's an error".

### Role-shaping effectiveness

In practice, "as a senior reviewer" outperforms generic re-review prompts, consistent
with the reviewer-role design used in multi-agent frameworks such as CrewAI.

---

## BibTeX

```bibtex
@inproceedings{madaan2023selfrefine,
  title={Self-Refine: Iterative Refinement with Self-Feedback},
  author={Madaan, Aman and Tandon, Niket and Gupta, Prakhar and others},
  booktitle={NeurIPS},
  year={2023}
}

@article{bai2022constitutional,
  title={Constitutional AI: Harmlessness from AI Feedback},
  author={Bai, Yuntao and Kadavath, Saurav and others},
  journal={arXiv:2212.08073},
  year={2022}
}

@article{liu2023lostmiddle,
  title={Lost in the Middle: How Language Models Use Long Contexts},
  author={Liu, Nelson F. and Lin, Kevin and Hewitt, John and others},
  journal={TACL / arXiv:2307.03172},
  year={2023}
}

@article{huang2023cannot,
  title={Large Language Models Cannot Self-Correct Reasoning Yet},
  author={Huang, Jie and Chen, Xinyun and Mishra, Swaroop and others},
  journal={ICLR / arXiv:2310.01798},
  year={2023}
}

@article{kamoi2024selfcorrect,
  title={When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of
         Self-Correction of LLMs},
  author={Kamoi, Ryo and Zhang, Yusen and Zhang, Nan and others},
  journal={TACL / arXiv:2406.01297},
  year={2024}
}

@software{hono_bluff_check_2026,
  title={Bluff Check: Lightweight Self-Review for LLM Outputs},
  author={Hono},
  year={2026},
  url={https://github.com/hono/bluff-check}
}
```
