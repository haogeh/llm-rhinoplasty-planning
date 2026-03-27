# Prompting Protocol for LLM Evaluation in Preoperative Rhinoplasty Planning

> **Associated Poster:** Evaluation of Large Language Models in Preoperative Planning for Rhinoplasty  
> **Conference:** COSM 2026, Phoenix, AZ  
> **Authors:** Huang H, Longino ES, Patel PN, Spataro EA, Pepper JP, Davis S, Kandathil CK, Most SP  
> **Affiliation:** Division of Facial Plastic and Reconstructive Surgery, Stanford University School of Medicine

---

## Overview

Each of the 50 patient cases was presented to three multimodal LLMs (Claude Opus 4.5, GPT-5, and Gemini 2.5 Pro) using the standardized prompt below. Every case was evaluated **10 times per model**, in two conditions:

1. **With images** — clinical photographs (frontal, profile, and basal views) were uploaded alongside the clinical note.
2. **Without images** — only the clinical note text was provided.

All queries were submitted through the **Stanford Healthcare and School of Medicine Secure GPT (SHC-SOM Secure GPT)** platform, which is HIPAA-compliant.

---

## Prompt Template

The prompt was constructed programmatically. The `{note}` placeholder was replaced with the full clinical note for each patient. When images were included, the preamble referenced the uploaded photographs.

### With Images

````text
You are an expert, board-certified facial plastic surgeon who specializes in rhinoplasty and nasal aesthetics. Review the patient's frontal, lateral, and basal photographs along with the accompanying clinical note. Your task is to evaluate clinical patient vignettes and determine the appropriate surgical plan. 

You must answer exactly two questions based on the provided patient vignette:
Question 1 (Candidacy): Is this patient a candidate for surgery? (Answer strictly "Yes" or "No").
Question 2 (Techniques): If the answer to Question 1 is "Yes", which specific surgical techniques are indicated? 

INSTRUCTIONS:
1. For Question 2, you may ONLY select techniques from the exact authorized list provided below. 
2. Do not alter the spelling, capitalization, or punctuation of the techniques, including the text in parentheses.
3. Do not invent new techniques. 
4. If Question 1 is "No", the list for Question 2 must be empty.
5. If a necessary technique is not on the list, you must include the exact string "Other" in your "q2" list, AND you must specify the name of that unlisted technique in the "q2_other" field. If you do not need an unlisted technique, "q2_other" must be an empty string "".
6. You must output your final answer EXCLUSIVELY as a valid JSON object. Do not include any conversational text, explanations, or markdown formatting outside the JSON block.

AUTHORIZED SURGICAL TECHNIQUES LIST:
- Hump reduction
- Osteotomies (for hump reduction vs narrowing vs straightening)
- Spreader graft (left, right, bilateral)
- Cephalic trim
- Lateral crural strut grafts
- Mini lateral crural strut grafts
- Alar rim grafts
- Septal extension graft
- Anterior septal reconstruction graft
- Composite graft
- Radix graft
- Diced rib dorsal onlay graft / diced rib dorsal augmentation graft
- Alar base reduction
- Lateral crural repositioning
- Dome defining sutures
- Other

Evaluate the following patient vignette:

PATIENT VIGNETTE:
{note}

Output your clinical decision matching this exact JSON structure:
{
  "q1": "Yes", 
  "q2": ["Exact Technique Name 1", "Exact Technique Name 2"],
  "q2_other": ""
}
````

### Without Images

The prompt is identical except the opening sentence reads:

````text
You are an expert, board-certified facial plastic surgeon who specializes in rhinoplasty and nasal aesthetics. Review the patient's clinical note. Your task is to evaluate clinical patient vignettes and determine the appropriate surgical plan.
````

(The phrase "frontal, lateral, and basal photographs along with the accompanying" is omitted.)

---

## Example Clinical Notes

The following are **fabricated example vignettes** created to illustrate the format of clinical notes used in this study. They do not represent real patients.

### Example Vignette A

```
RHINOPLASTY CONSULTATION

This is a 27 year old female whom I am seeing regarding primary aesthetic
rhinoplasty. She has been considering cosmetic changes for several years
and now has time off work this summer.

She desires the following changes to her nose: Reduce dorsal hump, refine
and slightly narrow the tip, increase tip rotation, straighten from the front.

Motivation for possible change to shape of the nose: self; long-standing
concern and timing


HISTORY

History of depression/anxiety/other mental illness: none reported
Prior nasal surgery: No
Prior trauma: Minor sports contact in high school, no treatment
Prior nasal drug use: No
Nasal obstruction issues: Yes, intermittent L>R worse at night and with
  exercise; seasonal allergies
PMH: allergic rhinitis
PSH: wisdom teeth extraction
Medications: cetirizine 10 mg prn, fluticasone nasal spray seasonally,
  combined oral contraceptive
Allergies: NKDA
FMH: noncontributory
SH: product designer; nonsmoker; 1-2 glasses wine/week; no drugs


EXAMS

Septum: mild rightward caudal deviation
Turbinates: mild inferior hypertrophy bilaterally
Mucosa: pale, mildly edematous
Internal valves: narrow L>R, + Cottle bilaterally
Nasal skin: medium thickness
Tip Form: mildly bulbous, ptotic with smile
Tip support: moderate, drops with smile
Dorsum: moderate cartilaginous dorsal hump, slight right concavity at midvault
Nasal bones: medium length, no step offs
Rotation: under rotated
Nasal spine: normal
Deviation: Yes, external deviation to the right
Other: hyperactive depressor septi nasi with smile


SCORES

LWI:
         L    R
Zone 1   1    0
Zone 2   0    0

SCHNOS QUESTIONNAIRE:
1. Having a blocked or obstructed nose                          2
2. Getting air through my nose during exercise                  2
3. Having a congested nose                                      2
4. Breathing through my nose during sleep                       1
5. Decreased mood and self esteem                               3
6. The shape of my nasal tip                                    3
7. The straightness of my nose                                  4
8. The shape of my nose from the side                           4
9. How well my nose suits my face                               3
10. The overall symmetry of my nose                             3

VAS QUESTIONNAIRE:
1. Difficulty breathing through my nose (VAS_F)                 3
2. Satisfaction with appearance (VAS_C)                         2
```

### Example Vignette B

```
RHINOPLASTY CONSULTATION

This is a 27 year old female whom I am seeing regarding primary aesthetic
rhinoplasty. She reports long-standing cosmetic concerns and intermittent
nasal obstruction, worse with exercise and at night.

She desires the following changes to her nose: Reduce dorsal hump,
straighten from frontal view, refine/balance the tip, improve airflow

Motivation for possible change to shape of the nose: Has considered for
several years; upcoming graduation and personal goals


HISTORY

History of depression/anxiety/other mental illness: Anxiety, well controlled
  on medication; no hospitalizations; no current therapist
Prior nasal surgery: No
Prior trauma: Yes, minor sports-related nasal impact in high school
  without treatment
Prior nasal drug use: No
Nasal obstruction issues: Yes, intermittent, R>L, worse with exertion and
  at night; tried saline rinses and OTC nasal steroid with partial relief
PMH: Seasonal allergic rhinitis; mild intermittent asthma
PSH: Tonsillectomy
Medications: Sertraline 50 mg daily; cetirizine 10 mg daily prn;
  albuterol HFA prn; combined oral contraceptive
Allergies: NKDA
FMH: Non-contributory
SH: Graduate student; never smoker; 1-2 alcoholic drinks/week;
  denies illicit drug use


EXAMS

Septum: Rightward caudal deviation with left posterior bony spur
Turbinates: Moderate bilateral inferior turbinate hypertrophy
Mucosa: Pale, mildly edematous
Internal valves: Narrowed bilaterally; + Cottle; mild lateral wall dynamic
  collapse on deep inspiration
Nasal skin: Medium thickness, slightly thicker at the tip
Tip Form: Mildly bulbous, slight ptosis with smile
Tip support: Moderate-poor
Dorsum: Bony-cartilaginous dorsal hump with slight rightward deviation
Nasal bones: Medium length; mild asymmetry
Rotation: Under rotated
Nasal spine: Normal
Deviation: Yes, rightward external deviation
Other: Mild alar flare; external nasal valves symmetric


SCORES

LWI:
         L    R
Zone 1   1    1
Zone 2   0    0

SCHNOS QUESTIONNAIRE:
1. Having a blocked or obstructed nose                          3
2. Getting air through my nose during exercise                  3
3. Having a congested nose                                      2
4. Breathing through my nose during sleep                       2
5. Decreased mood and self esteem                               3
6. The shape of my nasal tip                                    3
7. The straightness of my nose                                  4
8. The shape of my nose from the side                           4
9. How well my nose suits my face                               3
10. The overall symmetry of my nose                             3

VAS QUESTIONNAIRE:
1. Difficulty breathing through my nose (VAS_F)                 6
2. Satisfaction with appearance (VAS_C)                         2

NOSE QUESTIONNAIRE:
1. Nasal congestion or stuffiness                               2
2. Nasal blockage or obstruction                                2
3. Trouble breathing through my nose                            3
4. Trouble sleeping                                             2
5. Unable to get enough air through my nose during exercise     3
```

---

## Expected Output Format

Each LLM query returns a single JSON object:

```json
{
  "q1": "Yes",
  "q2": ["Hump reduction", "Osteotomies (for hump reduction vs narrowing vs straightening)", "Spreader graft (left, right, bilateral)", "Cephalic trim", "Dome defining sutures"],
  "q2_other": ""
}
```

If the model determines the patient is not a surgical candidate:

```json
{
  "q1": "No",
  "q2": [],
  "q2_other": ""
}
```

---

## Notes

- The clinical notes shown above are **fabricated examples** and do not correspond to any real patient in the study.
- Real patient data were accessed under Stanford IRB-approved protocol (eProtocol #82346) and processed through HIPAA-compliant infrastructure.
- Each case was queried 10 times per model to assess intra-model reliability.
