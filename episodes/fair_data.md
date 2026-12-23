---
title: "FAIR Data"
teaching: 10 # teaching time in minutes
exercises: 30 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- tbc
- tbc
- tbc

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Describe what makes Data FAIR
- Evaluate the FAIRness of a data set
- Assess the FAIRness of their data

::::::::::::::::::::::::::::::::::::::::::::::::

## Revisiting FAIR

We mostly think about the FAIR Principles in the context of data. Data in this context encompasses a range of objects, both digital and analogue.

![Data can be: geographical, cultural, scientific, financial, statistical, meteorological, natural or transport](images/TypesOfData.png)

These data objects should be:
- Findable
- Accessible
- Interoperable
- Reusable

Data themselves are cultural objects. As such they are neither objective nor apolitical. Before using any data objects we need to understand the contexts in which they were created. Including the decision making process around what has been captured, what was excluded and why. This helps us understand the limitations of the data and if there are any biases we should be mindful of. Good metadata should include this information.

::::::::::::::::::::::::::::::::::::: discussion 

## Round the room - What makes data FAIR?

This activity should take 5 minutes

This could be a either an online exercise or facilitated as a group discussion.

What makes data objects FAIR?

::::::::::::::::::::::::::::::::::::::::::::::::

## A FAIR data checklist? - repositories, meta data, DOIs, file formats

The full list of the FAIR guiding principles can seem quite overwhelming:

To be Findable:
- F1. (meta)data are assigned a globally unique and persistent identifier
- F2. data are described with rich metadata (defined by R1 below)
- F3. metadata clearly and explicitly include the identifier of the data it describes
- F4. (meta)data are registered or indexed in a searchable resource

To be Accessible:
- A1. (meta)data are retrievable by their identifier using a standardized communications protocol
  - A1.1 the protocol is open, free, and universally implementable
  - A1.2 the protocol allows for an authentication and authorization procedure, where necessary
- A2. metadata are accessible, even when the data are no longer available

To be Interoperable:
- I1. (meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation.
- I2. (meta)data use vocabularies that follow FAIR principles
- I3. (meta)data include qualified references to other (meta)data

To be Reusable:
- R1. meta(data) are richly described with a plurality of accurate and relevant attributes
  - R1.1. (meta)data are released with a clear and accessible data usage license
  - R1.2. (meta)data are associated with detailed provenance
  - R1.3. (meta)data meet domain-relevant community standards

However, a number of tools have been developed to 

::::::::::::::::::::::::::::::::::::: challenge 

## Evaluate a data set

Adjust timing


::::::::::::::::::::::::::::::::::::::::::::::::

## FAIR but not open

A key principle of FAIR is accessibility. However, just because something is accessible it does not mean that it is open. This mistake is often made
with information available online.

Data sets from the UK Data Service are accessible, but they are not open. Different data sets have different levels of control and terms of use, additionally a UK Data Service account is required to access some of the data sets.

There are degrees of openness. Open data can be licenced under and [Open Government Licence (OGL)](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) or a Creative Commons Licence. [Creative Commons Licences](https://creativecommons.org/cc-licenses/) have varying levels of permissiveness.

  
::::::::::::::::::::::::::::::::::::: challenge 

## Reflection task - how FAIR is your data?

This activity should take 10 minutes


::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Use `.md` files for episodes when you want static content
- Use `.Rmd` files for episodes when you need to generate output
- Run `sandpaper::check_lesson()` to identify any issues with your lesson
- Run `sandpaper::build_lesson()` to preview your lesson locally

::::::::::::::::::::::::::::::::::::::::::::::::
