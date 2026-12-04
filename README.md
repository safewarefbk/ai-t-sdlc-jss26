# Methodology workflow

The workflow methodology is described in 00\_AI\_T\_SDLC\_Methodology\_Process\_Flow.pdf

## 1 Define the Sources Query

Scopus Query for Academic sources

TITLE-ABS-KEY ( ( "artificial intelligence" OR "AI system\*" OR "AI-based system\*" OR "AI-enabled system\*" OR "machine learning" OR "deep learning" OR "generative AI" OR "large language model\*" OR "foundation model\*" OR "AI agent\*" OR "agentic AI" ) AND ( threat\* OR attack\* OR vulnerabilit\* OR "security risk\*" OR "AI security" OR "AI risk\*" OR "threat model\*" ) AND ( lifecycle OR "life cycle" OR "life-cycle" OR SDLC OR "software development" OR "software engineering" OR "development process\*" OR MLOps OR "by design" ) AND ( mitigat\* OR countermeasure\* OR "security control\*" OR "risk management" OR "best practice\*" OR guideline\* OR "security practice\*" OR "secure development" ) ) AND ( PUBYEAR \> 2020 AND PUBYEAR \< 2027 ) AND DOCTYPE ( ar ) AND LANGUAGE ( english ) AND ( LIMIT-TO ( SUBJAREA , "ENGI" ) OR LIMIT-TO ( SUBJAREA , "COMP" ) )

OUTPUT: 01\_export\_Scopus\_2026\_11\_05.csv

## 2 Decision Rules and Team allocation

Define the rule to use for source selection screening and team composition. OUTPUT: 02\_AI-T-SDLC\_Methodology\_Decision\_Rules.pdf

| Group | Composition | Assigned records | Allocation |
| :---- | :---- | :---- | :---- |
| Group A | \- Researcher A (with expertise in AI, Software Engineering, and Cybersecurity); \- Regulatory Compliance Expert A (with knowledge of relevant standards, framework, and regulations) | 124 | Rows 1 to 124 after deduplication |
| Group B | \- Researcher B (with expertise in AI, Software Engineering, and Cybersecurity); \- Regulatory Compliance Expert B (with knowledge of relevant standards, framework, and regulations) | 124 | Rows 125 to 248 after deduplication |

3 Screening

Records identified	248

Duplicates removed	0

Records screened	248

Records excluded by title/keywords/abstract	3

Records excluded after consulting	152

Reports included	93

OUTPUT: 03\_Screening.xlsx

## 4 Activities Extraction

An activity list is extracted from sources. (25 activities)

After review and merge, the final list is available. (20 activities)

OUTPUT: 04\_Activities\_Extraction.xlsx

## 5 Activity Record

Defined Activity Records considering sources, regulation, guidelines and ISO. Additional mapping.docx file contains information about additional resources used to enrich the record.

OUTPUT: 05\_AI-T-SDLC\_Activity\_Records\_A01-A20.docx

## 6 Extra

06\_PRISMA\_2020\_flow\_diagram\_AI-T-SDLC.docx and 07\_Additional mapping.docx

&nbsp;

---

# AI-T-SDLC Evaluation&nbsp;

The file AI-T-SDLC\_Framework\_Evaluation\_Feedback.pdf contains feedback received by practitioners.

&nbsp;