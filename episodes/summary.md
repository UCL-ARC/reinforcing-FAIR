---
title: "Summary"
teaching: 10 # teaching time in minutes
exercises: 35 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- tbc


::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain the phrase "as closed as necessary, as open as possible"
- Identify steps on how to improve the FAIRness of their data, software and methods

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Imagine the following scenario:

Ali is a Research Assistant and has recently joined a new study. The team on this study is small, comprising solely of Ali and a Research Associate. Unexpectedly, the Research Associate leading the study is unavailable for an unknown period of time. The Primary Investigator has asked Ali to pick up where the Research Associate has left off.

What does Ali need to know and to be available to them to continue the study?

::::::::::::::::::::::::::::::::::::: discussion 

## Research continuation

This activity should take 15 minutes

In small groups consider the scenario above, and answer the question: 

What does Ali need to know and to be available to them to continue the study?

Bring the group together to discuss what is needed for continuation.

Group prompts: 

- Would having FAIR practices embedded in daily practices help Ali in this scenario?
- What are the risks to the study if these items are not available?

::::::::::::::::::::::::::::::::::::::::::::::::

## FAIR vs open revisited

Let's remind ourselves of the FAIR principles:

- **Findable**: Objects and metadata should be easy to locate for both humans and machines. This involves assigning globally unique and persistent identifiers, providing rich metadata, and registering or indexing data in searchable resources.
- **Accessible**: Once found, objects should be retrievable using standardised protocols. This includes ensuring that metadata remains accessible even if the data itself is no longer available.
- **Interoperable**: Objects should be compatible with other objects and tools. This requires using standardised vocabularies and formats, facilitating integration with other data sources.
- **Reusable**: Objects should be well-described and documented to allow for replication and further use. This entails clear licensing, detailed provenance information, and adherence to community standards.

Let's know compare this with the definition of Open Research, as given by the Organisation for Economic Co-operation and Development (OECD). Open Research is the practice of making “the primary outputs of publicly funded research results – publications and the research data – publicly accessible in a digital format with no or minimal restriction.”

There are overlaps with the FAIR principles in the key steps of how Open Research can be achieved, but they are subtly different. 

Revisiting our scenario, Ali needs to be able to find and access key information about the study. They may need access to data sets that are compatible with the tools they have access to. They will also need to be able to reuse any software or research protocols. Within this context replication and further use would be within the confines of the study team or broader research group under the PI. Aligning with the FAIR principles but not necessarily with Open Research.

- [Open Science: Guide to FAIR](https://openscience.eu/article/infrastructure/guide-fair-principles)
- [Turing Way: Open Research](https://book.the-turing-way.org/reproducible-research/open/)

::::::::::::::::::::::::::::::::::::: challenge 

## Think, pair, share - "as closed as necessary, as open as possible"

This activity should take 10 minutes

In pairs:
- spend 2 minutes thinking about what FAIR means to you
- spend 5 minutes discussing with your partner
- share back your definition to the group

::::::::::::::::::::::::::::::::::::::::::::::::

## Embedding FAIR into daily practice

The FAIR Principles can seem quite daunting initially. However, small acts embedded into daily practice can make a big difference. 

These can include:

- Version control
- Recording key decisions
- Documenting experimental protocols / methods
- Using shared tooling and standardised file formats
- Store objects in a shared location

What would happen of you or a member of your team was unexpectedly available?

What would you need to have available to verify a result 6 months after publication?

FAIR principles help us help our future selves but also to help us align with the key tenets of research integrity.

::::::::::::::::::::::::::::::::::::: challenge 

## Postcard to future self 

This activity should take 10 minutes

- What FAIR actions are will you commit to embedding over the next 6 weeks?
- Set yourself a calendar to review your commitments

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Use `.md` files for episodes when you want static content
- Use `.Rmd` files for episodes when you need to generate output
- Run `sandpaper::check_lesson()` to identify any issues with your lesson
- Run `sandpaper::build_lesson()` to preview your lesson locally

::::::::::::::::::::::::::::::::::::::::::::::::
