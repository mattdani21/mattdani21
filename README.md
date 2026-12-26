# Matt

I work on efficient local LLM inference, model adaptation, and AI evaluation. By day I work on actuarial systems and applied AI at **Sanlam**.

## Half the KV cache, and what it cost

Long-context local inference usually hits memory before it hits compute. In [mSeek](https://github.com/mattdani21/mseek-lbca), I grafted **Lightweight Block-Compressed Attention (LBCA)** into 14 of Llama-3.2-3B’s 28 layers under a single-GPU adaptation budget, compressing older key/value blocks into one learned summary each while keeping an exact local window.

At 128K tokens, the analytic KV cache fell from **14.0 to 7.1 GiB**, and primary needle retrieval held at **107/108**. Within a 16.5 GiB KV budget, analytic capacity nearly doubled from 154,624 to 304,343 tokens.

The [results](https://github.com/mattdani21/mseek-lbca#results) also showed where the trade-offs broke down. Portable CUDA decoding ran **2.0–2.4× slower** than dense attention (0.073–0.076 s/token vs 0.031–0.036 s/token), and a trained sliding-window baseline at the same memory budget beat LBCA on multi-hop retrieval (**69/72 vs 58/72**).

## Currently building

**SwapOS** is my ongoing work on local inference and LoRA adaptation on consumer hardware: paging specialized small models and swapping adapters inside tight memory budgets instead of relying on hosted APIs.

**Decile** is a supervised operations workbench for insurance and investment workflows, built around explicit human review and auditable evaluation.

## Selected public work

[**All Subs**](https://github.com/mattdani21/all-subs) is a macOS Chrome extension that checks existing subtitle tracks before falling back to local Whisper transcription. [Try the simulator](https://mattdani21.github.io/all-subs/demo.html) with subtitles from the wrong cut of a film.

[**ASSAY**](https://github.com/mattdani21/assay) is a browser agent evaluation harness that scores task completion and prompt injection separately on the test server, with 95% Wilson intervals and signed JSON cards. [Check the card verifier](https://mattdani21.github.io/assay/).

[**Korean insurance search**](https://github.com/mattdani21/korea-insurance-rag) separates clause retrieval from answer generation over synthetic policy documents, running locally with no LLM API required. I [compared two ways of splitting the text](https://github.com/mattdani21/korea-insurance-rag/blob/main/docs/RERANK-EVAL.md) to see when a second ranking pass was worth the extra computation.

[**Transformer maths**](https://github.com/mattdani21/ml-math-foundations) is an eight-notebook walkthrough ending in a small GPT written in NumPy, with analytical gradients checked by finite differences.

[**ActAutoresearch**](https://github.com/mattdani21/ActAutoresearch) adapts [Karpathy’s autoresearch](https://github.com/karpathy/autoresearch) to test retirement annuity fee structures against fixed evaluation rules.

*Cape Town · MSc Big Data*
