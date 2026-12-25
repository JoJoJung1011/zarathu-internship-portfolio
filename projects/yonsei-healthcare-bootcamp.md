# Yonsei Digital Healthcare Bootcamp 2026

Quarto · HTML / CSS / JavaScript · OHDSI ATLAS · OMOP Common Data Model

## Project background

I contributed to educational materials for the July 2026 Yonsei Digital
Healthcare Bootcamp. My work included the July 22 session **CDM estimation
패키지 만들기 in ATLAS** and related R study-package instructions. The published
schedule credits Jinseob Kim as the instructor for these sessions.
[Original schedule and repository](https://github.com/zarathucorp/yonsei-healthcare-bootcamp-2026)

[Open the original ATLAS presentation](https://zarathucorp.github.io/yonsei-healthcare-bootcamp-2026/2026-07-22-1430-cdm-estimation-atlas/index.html)

[![Concept ACEI slide with the Concept ID copy button below the table](../assets/screenshots/atlas-concept-copy.jpg)](https://zarathucorp.github.io/yonsei-healthcare-bootcamp-2026/2026-07-22-1430-cdm-estimation-atlas/index.html#/concept-acei)

*The copy button in the published ATLAS training slides. Materials: Zarathu;
instructor: Jinseob Kim. I added the Concept ID copying interaction.*

## Problem and my contributions

The training slides contain concept tables that learners use while building
cohort definitions in ATLAS. Manually transferring lists of Concept IDs from a
slide into the application was an opportunity to make the exercise easier to
follow.

I added copy buttons beside the concept tables. Each button copies the relevant
ID list, allowing learners to paste it into ATLAS. The change was made in the
Quarto presentation and its rendered HTML, rather than in ATLAS itself.

I also added a slide explaining the concept-import steps and adjusted the
ordering and layout of images in the related study-package instructions.

## Commit evidence

These commits are attributed to `JoJoJung1011` in the original repository:

| Date | Commit | Contribution |
| --- | --- | --- |
| July 15, 2026 | [`b739d29`](https://github.com/zarathucorp/yonsei-healthcare-bootcamp-2026/commit/b739d2950c8968f794ec69be5de8c90776c4cba5) | Added Concept ID copy buttons to the ATLAS slides |
| July 15, 2026 | [`15880a5`](https://github.com/zarathucorp/yonsei-healthcare-bootcamp-2026/commit/15880a510ca4e25f73f9e4ce93ba01b2f7f10e99) | Added concept-import instructions and reordered study-package images |
| July 15, 2026 | [`7115760`](https://github.com/zarathucorp/yonsei-healthcare-bootcamp-2026/commit/71157607dff2c647d8123a9d6e72c8ab4efd1737) | Adjusted the study-package slide image layout |

## Validation and results

The copy buttons are included in the published presentation alongside the
concept tables. The commit history records the copy-handling logic and the
matching Quarto and HTML updates, along with the concept-import instructions
and layout improvements.

Together, these changes connected the slide content to the hands-on ATLAS
exercise: learners could copy the supplied IDs and follow the import steps
from the training materials.

## What I learned

A small interaction can be useful in a technical lesson when it connects the
explanation directly to the next step of an exercise. Working with Quarto also
gave me practice maintaining the editable source and the rendered presentation
together.

[Back to the portfolio](../README.md)
