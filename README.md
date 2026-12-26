# Matt

I work on actuarial systems and applied AI at **Sanlam**. Outside work, my research focuses on efficient local LLM inference, model adaptation, and evaluating AI systems where headline scores mislead.

## A cheaper annuity, on paper

I adapted [Karpathy’s autoresearch](https://github.com/karpathy/autoresearch) to test retirement annuity fees. In [ActAutoresearch](https://github.com/mattdani21/ActAutoresearch), the search can change the fees, but the rules for judging them stay fixed.

[Proposal 23](https://github.com/mattdani21/ActAutoresearch/blob/025524f00627e2bff3c2dc096529df77dfec344f/experiments.jsonl#L24) offered a bonus on the four dates used to disclose costs. In the simulation, the average Effective Annual Cost fell from **2.57% to 1.15%**. Yet at 6% annual growth, an investor who left after 16 years would have received **1.24% less** than under the previous fee structure.

That’s why the [evaluator](https://github.com/mattdani21/ActAutoresearch/blob/025524f00627e2bff3c2dc096529df77dfec344f/prepare.py#L347-L398) also checks what happens between disclosure dates. Of 80 proposals using synthetic data, 31 improved the headline figure. The checks rejected 19 of those 31.

## Selected public work

[**mSeek**](https://github.com/mattdani21/mseek-lbca) tests learned KV-cache compression in a 3B language model under a single-GPU adaptation budget. At 128K tokens, the estimated cache fell from 14.0 to 7.1 GiB and primary needle retrieval held at 107/108. [Decoding took longer](https://github.com/mattdani21/mseek-lbca#results), and a trained sliding window did better on multi-hop retrieval at the same memory budget.

[**ASSAY**](https://github.com/mattdani21/assay) is a browser agent evaluation harness that scores task completion and prompt injection separately on the test server, with 95% Wilson intervals and signed JSON cards. [Check the card verifier](https://mattdani21.github.io/assay/).

[**Korean insurance search**](https://github.com/mattdani21/korea-insurance-rag) separates clause retrieval from answer generation over synthetic policy documents. I [compared two ways of splitting the text](https://github.com/mattdani21/korea-insurance-rag/blob/main/docs/RERANK-EVAL.md) to see when a second ranking pass was worth the extra computation.

[**All Subs**](https://github.com/mattdani21/all-subs) is a Chrome extension for macOS that checks existing subtitle tracks before falling back to local Whisper transcription. [Try the simulator](https://mattdani21.github.io/all-subs/demo.html) with subtitles from the wrong cut of a film.

[**Transformer maths**](https://github.com/mattdani21/ml-math-foundations) is an eight-notebook walkthrough ending in a small GPT written in NumPy, with analytical gradients checked by finite differences.

## Currently building

**SwapOS** is my ongoing work on local inference and LoRA adaptation on consumer hardware: paging specialized small models and swapping adapters inside tight memory budgets instead of relying on hosted APIs.

**Decile** is a supervised operations workbench for insurance and investment workflows, built around explicit human review and auditable evaluation.

*Cape Town · MSc Big Data*
