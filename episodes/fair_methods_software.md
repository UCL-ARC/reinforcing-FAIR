---
title: "FAIR Methods and Software"
teaching: 10 # teaching time in minutes
exercises: 30 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- tbc
- tbc
- tbc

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

## FAIR software checklist

Todd 



::::::::::::::::::::::::::::::::::::: challenge 

## Evaluate a repo?

This activity should take 10 minutes


::::::::::::::::::::::::::::::::::::::::::::::::


## Open software and Transparency

::::::::::::::::::::::::::::::::::::: challenge 

## Reflection task - how FAIR are your methods and software?

This activity should take 10 minutes

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Use `.md` files for episodes when you want static content
- Use `.Rmd` files for episodes when you need to generate output
- Run `sandpaper::check_lesson()` to identify any issues with your lesson
- Run `sandpaper::build_lesson()` to preview your lesson locally

::::::::::::::::::::::::::::::::::::::::::::::::
