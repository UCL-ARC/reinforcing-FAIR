---
title: "FAIR Methods and Software"
teaching: 10 # teaching time in minutes
exercises: 30 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- Why should methods and software be FAIR?
- How do I assess the FAIRness of my software?
- How can I improve the FAIRness of my methods and software?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Describe what makes methods FAIR
- Describe pre-registration
- Explain how pre-registration can support research integrity and the 3Rs
- Describe what makes software FAIR
- Evaluate the FAIRness of a software repository
- Assess the FAIRness of their software

::::::::::::::::::::::::::::::::::::::::::::::::

## Transparency and FAIR methods

Earlier we discussed how a lack of transparency can reduce the reproducibility of both an experimental process and results. In her lightening talk at the 2025 Festival of the Hidden Ref Emma Ganley spoke about how the sharing of research methods of foundational to reproducibility and rigour by enabling others to verify, adapt, or build upon research.

[Watch Emma Ganley's Lightening talk - 5 mins](https://www.youtube.com/watch?v=EQ_Add2dEPw&t=2118s)

Clearly defined and maintained experimental protocols and the use of electronic lab notebooks can aid transparency and reproducibility.

In addition to recording what we have done, we can also document what we intend to do. By predefining how we intend to analyse our results, we can reduce the risk of [p-hacking](https://embassy.science/wiki/Theme:6b584d4e-2c9d-4e27-b370-5fbdb983ab46) or being guiding by our interaction with Gen AI enabled research tools.

Pre-registration enables researchers to pre-declare their experimental protocol and/or data analysis plans. These are often hosted on dedicated platforms, these can be embargoed (private) until a specified date or published (public) and issued a DOI. This makes your methods findable and accessible in addition to reproducible. Pre-registered protocols are not fixed and can be amended. These are tracked alongside the reasons for amendment increasing overall transparency and trustworthiness to the research process. Example platforms for registration are [OSF](https://osf.io/) and [Protocols.io](https://www.protocols.io/).

![Connected recorded cycle: plan prospectively -> share outputs -> report outcomes -> make your work findable and linkable](images/connected-record.png)

Image from:[https://osf.io/](https://osf.io/)

::::::::::::::::::::::::::::::::::::: instructor

Here you may choose to discuss auto-tagging in qualitative text analysis - this may not align with the original aims.

In addition, if the researcher is bouncing ideas with a LLM around data analysis, it may suggest tests that are not aligned with 
the study aims or an analysis the researcher does not understand.

::::::::::::::::::::::::::::::::::::::::::::::::

- Learn more about p-hacking: [Video: Lies, damn lies and statistics (20mins)](https://www.youtube.com/watch?v=Et9pORQHR2A)
- [Head ML, Holman L, Lanfear R, Kahn AT, Jennions MD. The extent and consequences of p-hacking in science. PLoS Biol. 2015 Mar 13;13(3):e1002106. doi: 10.1371/journal.pbio.1002106. PMID: 25768323; PMCID: PMC4359000.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4359000/)

::::::::::::::::::::::::::::::::::::: discussion 

## Discussion: Pros and cons of pre-registration

This activity should take 10 minutes

Spend a few minutes reviewing the OSF guidance on [Effective Practices for a Rigorous Preregistration](https://help.osf.io/article/330-welcome-to-registrations#Effective-Practices-for-a-Rigorous-Preregistration-9U3pG)

In pairs or small groups, discuss the pros and cons of preregistration.

Ask each pair/small group to share one thing that stands out to them re: preregistration.

::::::::::::::::::::::::::::::::::::::::::::::::

## Why make software FAIR?

Software can play multiple roles in the research process. It can be a key part of our methodology, data analysis process or data visualisation tooling. Changes in software versions, packages and compiler capabilities can change software behaviour or its ability to run over time. Additionally, changes in computing hardware and for machine learning algorithms, seeds, can also impact calculations undertaken.

It is important to properly document versions of programming languages and packages used, alongside information about the hardware on which it was developed to enable reproduction. Version control can be used to help you keep track of changes to software over time, and good commit messages outline why those changes were made. This enables transparency and the ability to rollback to previous versions of the software.

Software can be formally versioned, and/or packaged, receiving a DOI for that specific version. This can then be referred to in publications and protocols. In some instances it can be beneficial to share a container with the specific software setup alongside a publication, enabling long term reproducibility.

## FAIR software checklists

In May 2022 the Research Data Alliance (RDA) published the FAIR Principles for Research Software (FAIR4RS Principles), these are amendment of the FAIR principles which are usually applied to data for software. 

The FAIR4RS Principles:
**F: Software, and its associated metadata, is easy for both humans and machines to find.**
- F1. Software is assigned a globally unique and persistent identifier.
  - F1.1. Components of the software representing levels of granularity are assigned distinct identifiers.
  - F1.2. Different versions of the software are assigned distinct identifiers.
- F2. Software is described with rich metadata.
- F3. Metadata clearly and explicitly include the identifier of the software they describe.
- F4. Metadata are FAIR, searchable and indexable.
**A: Software, and its metadata, is retrievable via standardized protocols.**
- A1. Software is retrievable by its identifier using a standardized communications protocol.
  - A1.1. The protocol is open, free, and universally implementable.
  - A1.2. The protocol allows for an authentication and authorization procedure, where necessary.
- A2. Metadata are accessible, even when the software is no longer available.
**I: Software interoperates with other software by exchanging data and/or metadata, and/or
through interaction via application programming interfaces (APIs), described through
standards.**
- I1. Software reads, writes and exchanges data in a way that meets domain-relevant community standards.
- I2. Software includes qualified references to other objects.
**R: Software is both usable (can be executed) and reusable (can be understood, modified, built
upon, or incorporated into other software).**
- R1. Software is described with a plurality of accurate and relevant attributes.
  - R1.1. Software is given a clear and accessible license.
  - R1.2. Software is associated with detailed provenance.
- R2. Software includes qualified references to other software.
- R3. Software meets domain-relevant community standards.

Chue Hong, N. P., Katz, D. S., Barker, M., Lamprecht, A.-L., Martinez, C., Psomopoulos, F. E., Harrow, J., Castro, L. J., Gruenpeter, M., Martinez, P. A., Honeyman, T., Struck, A., Lee, A., Loewe, A., van Werkhoven, B., Jones, C., Garijo, D., Plomp, E., Genova, F., … RDA FAIR4RS WG. (2022). FAIR Principles for Research Software (FAIR4RS Principles) (Version 1.0). Zenodo. [https://doi.org/10.15497/RDA00068](https://doi.org/10.15497/RDA00068)

This had led in recent years to a range of checklists being developed for evaluating the FAIRness of software. 

- [TU Delft: FAIR checklist for research software](https://tu-delft-dcc.github.io/docs/software/fair_software/checklist.html)
- [Netherlands eScience Center and Australian Research Data Commons: FAIR software checklist](https://fairsoftwarechecklist.net/v0.2/)
- [{RSQ}Kit: Adopting FAIR research software practices](https://everse.software/RSQKit/fair_rs)

::::::::::::::::::::::::::::::::::::: challenge 

## Evaluating the FAIRness of a project

This activity should take 10 minutes

Using a one of the checklists or command line tools evaluate the FAIRness of:

[eScience Center - matchms](https://github.com/matchms/matchms) - Matchms is an open-source Python package to import, process, clean, and compare mass spectrometry data.

Or you can choose a code base that you regularly use for your work.

::::::::::::::::::::::::::::::::::::::::::::::::

FAIR practices are easier to embed from the start of a project, than to retro fit to projects. However, there are some actions that everyone can take to make methods and software more user friendly for future selves and our colleagues.

::::::::::::::::::::::::::::::::::::: challenge 

## Reflection task - how FAIR are your methods and software?

This activity should take 15 minutes

**Methods**
Key questions:

- How well documented are your lab protocols?
- Could your experiments easily be reproduced if needed?
- Are any specific equipment or assays used?

**Software**

The University of Surrey has developed [Six steps guidance for reproducible research software](https://docs.pages.surrey.ac.uk/research_software/guides/_pages/reproducible_software.html#guides-reproducible-software)

How many of your projects align with all 6 steps?

What actions do you need to take to improve the FAIRness of your software?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- FAIR principles apply to methods and software
- Transparency in processes aide reproducibility
- Checklists and automated tools can help assess FAIRness of software
  
::::::::::::::::::::::::::::::::::::::::::::::::
