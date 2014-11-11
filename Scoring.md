The following formulas use a score range of 0 to 1. (Can be normalized to any scale for display.)

**Question score (QS)** = Response score * question weight

**Assessment section weight (ASW)** = 0.05 (Storage|Container ASS); 0.05 (Use|Access ASS); 0.4 (Condition ASS)

**Assessment section score (ASS)** = (sum of QS in section / # of questions in section) * ASW

#### _If format is Unbound Paper --> Original Document_

**Format score (FS)** = 0.6 * Support type + 0.4 * Ink/Media type

#### _If format is Bound Paper_

**Format score (FS)** = 0.6 * Page Support type + 0.4 * Ink/Media type

#### _If any other format_

**Format score (FS)** = Score of selected format


#### _All Formats_
**Location score (LS)** = 0.55 * (Environment LSS) + 0.3 * (Emergency Preparedness LSS) + 0.15 * Temperature

**Resource score (RS)** = 0.4 * (FS) + 0.1 * (LS) + ASS

**Institution score** = sum of RS in institution / # of assessed resources in institution
