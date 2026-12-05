# Inclusify

Inclusify helps researchers and editors review language about LGBTQ+ people in Hebrew and English academic writing. A reviewer uploads a paper, opens a highlighted passage to see why it was flagged, and decides whether the suggested wording preserves the author’s meaning. The findings can be exported as a report.

[Watch the original single-document workflow (MP4)](https://github.com/Wieder-Shahaf/inclusify-se4ml/blob/main/docs/media/inclusify-demo.mp4) · [Analysis pipeline](docs/Analysis-Pipeline.png) · [Developer setup](ONBOARDING.md)

## From a paper to a reviewable suggestion

Docling extracts document text. The analysis backend sends passages to a language model served by vLLM and returns findings with severity, explanations, and suggested alternatives. The React and Next.js frontend presents the results in the document review workflow. The repository includes a Qwen2.5-3B-Instruct LoRA adapter and Python evaluation code. [Adapter configuration](ml/adapters/qwen_r8_d0.2/adapter_config.json) · [Evaluation code](ml/training/evaluate.py)

## Project and team

Developed at the Technion with Achva LGBT Organization. Shahaf Wieder worked on the full stack and ML, Barak Sharon on backend and infrastructure, Rasha Daher on frontend and UX, Lama Zarka on ML and NLP, and Adan Daxa on research and QA.

The engineering continuation adds concurrent workers, a fair queue across users, and live document status. [Inclusify SE4ML](https://github.com/Wieder-Shahaf/inclusify-se4ml) · [MIT license](LICENSE)
