---
layout: page
title: Seminar
permalink: /seminar/
---

<div align="center" style="margin-bottom: 10px;">
  <a href="https://ai.nb.no/" target="_blank">
    <img src="/images/nb.png" alt="Nasjonalbiblioteket" height="45"/>
  </a>
  &nbsp;&nbsp;
  <a href="https://www.ntnu.edu/norwai" target="_blank">
    <img src="/images/ntnu.png" alt="Noregs teknisk-naturvitskaplege universitet" height="40"/>
  </a>
  &nbsp;&nbsp;
  <a href="https://www.mn.uio.no/ifi/english/research/groups/ltg/" target="_blank">
    <img src="/images/uio.png" alt="Universitetet i Oslo" height="50">
  </a>
</div>
<div align="center" style="margin-bottom: 10px;">
  <a href="https://www.sigma2.no/" target="_blank">
    <img src="/images/sigma2.png" alt="Sigma2 AS" height="40">
  </a>
  &nbsp;&nbsp;
  <a href="https://sprakradet.no/" target="_blank">
    <img src="/images/lcn.png" alt="Språkrådet" height="40">
  </a>
</div>
<div align="center" style="margin-bottom: 40px;">
  <a href="https://nr.no/" target="_blank">
    <img src="/images/nr.jpg" alt="Norsk Regnesentral" height="70">
  </a>
  &nbsp;&nbsp;
  <a href="https://simula.no/" target="_blank">
    <img src="/images/simula.png" alt="Simula Research Laboratory" height="40">
  </a>
  &nbsp;&nbsp;
  <a href="https://www.uib.no/det-samfunnsvitenskapelige-fakultet/institutt-for-informasjons-og-medievitenskap" target="_blank">
    <img src="/images/uib.png" alt="Universitetet i Bergen" height="50">
  </a>
  &nbsp;&nbsp;
  <a href="https://www.uis.no/en/research/stavanger-ai-lab/information-technology/information-access-and-artificial-intelligence-iai" target="_blank">
    <img src="/images/uis.jpg" alt="Universitetet i Stavanger" height="50">
  </a>
</div>

<div align="center" class="page-heading" style="margin-bottom: 20px;">
  <strong>On-Line Public Seminar Series</strong>
</div>

## <a id="background">Background</a>

Starting in late 2026, _Språkmodellklynge Norge_ launches an on-line seminar
series, which will be offered about every month or two.
The seminar is open to all interested parties (from across Norway and beyond)
and typically has a technical, research-oriented focus.
Its primary goal is to facilitate knowledge exchange among researchers and
developers of large language models.
Each seminar lasts for one full hour, including time for
questions and discussion.
To receive updates regarding the seminar series, please
[sign up for news](https://nettskjema.no/a/klynga)
from _Språkmodellklynge Norge_ and
[follow us on LinkedIn](https://www.linkedin.com/company/klynga).

### <a id="2701">Friday, Januar 22, 2027: 11:00–12:00</a>

**The Borealis Family of Language Models for Norwegian and Sámi**

([Vegard Skogstad](https://www.nb.no/ansatte/vegard-skogstad/),
 [Marthe Midtgaard](https://www.nb.no/ansatte/marthe-loken-midtgaard/),
 [Javier de la Rosa](https://www.nb.no/ansatte/javier-de-la-rosa/))

In 2025, the National Library of Norway was tasked with developing language
models for Norwegian and Sámi to serve the needs of Norwegian society.
In early 2026, we released the first fine-tuned models in the Borealis family,
followed by a preview of its successor that summer.
Borealis 2, which is set for official release soon, incorporates continued
pre-training and multiple stages of post-training, targeting a range of
capabilities and objectives, from tool use to model alignment.

This presentation will introduce the initiative, how it was organized, and the
key lessons learned throughout the development process.
We then explore the technical decisions behind Borealis, from base model
selection and data curation to the design of our training pipelines.
Particular emphasis is placed on the criteria that guide our choice of base
models, the continuous pre-training methods and the post-training techniques
used to improve performance in Norwegian and Sámi without compromising the
existing capabilities of the base model.

We conclude with a discussion of our evaluation methodology and how we use our
in-house evaluation suite, NB-GPT-BENCH, to assess the readiness of our models
for emerging agentic applications. 

### <a id="2612">Tuesday, December 15, 2026: 11:00–12:00</a>

**OpenEuroLLM: Fully Open European Language Models**  
**– With Some but Limited Capabilities for Norwegian and Sámi**

([Andrey Kutuzov](https://www.mn.uio.no/ifi/english/people/aca/andreku/index.html),
[Stephan Oepen](https://www.mn.uio.no/ifi/english/people/aca/oe/index.html),
[David Samuel](https://www.mn.uio.no/ifi/english/people/aca/davisamu/index.html))

<div align="center" style="margin-top: 25px; margin-bottom: 15px;">
  <span>
    <a href="https://klynga.github.io/seminar/26/1215/slides.pdf" target="_blank"><img src="/images/pdf.svg" width="50"/></a>
    &nbsp;&nbsp;<a href="https://klynga.github.io/seminar/26/1215/slides.pdf" target="_blank">Presentation</a>
  </span>
</div>

The Digital Europe flagship project [OpenEuroLLM](https://www.openeurollm.eu/)
develops a family of fully open large language models (LLMs).
The project puts strong emphasis on linguistic equity and support for the
languages of Europe in training and evaluation, combined with a commitment
to open science, transparency, and replicability.
The consortium comprises 21 leading R&D laboratories from nine countries,
with a personnel budget of some 37 million Euros and European compute
allocations corresponding to a value substantially larger than that.

We will review the basic LLM development cycle in the project and
report in technical detail on three production runs in 2026:
training from scratch dense models of 9B and 32B parameters,
as well as a hybrid architecture of 160B parameters.
The first OpenEuroLLM production model,
[Prelude 🎶 9B base](https://openeurollm.eu/prelude)
was released in early December 2026.
We will present evaluation results for common benchmarks translated across
languages and a deep-dive into Norwegian representation in the training data,
plus evaluation results from the natively constructed
[NorEval](https://huggingface.co/spaces/openeurollm/oellm_progress) benchmark suite.
