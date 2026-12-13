# Challenges Residents Face in Enrolling for and Using the Fayda Digital ID in Addis Ababa

**Group Research Project: Research Project Execution and Final Report**
Addis Ababa University · School of Information Science · Research and Technical Writing
Repository: `aau-cncs-group-6` · December 2026

## Project overview

Fayda is Ethiopia's national digital ID (Proclamation No. 1284/2023). Each resident receives a unique 12-digit Fayda Identification Number (FIN) backed by biometrics, and banks, telecom operators and public offices increasingly require it. This small-scale mixed-methods study, based on the approved research proposal, examines the challenges residents of Addis Ababa face when enrolling for and using Fayda. The repository documents the whole process: design, instruments, pilot, data collection, analysis and report.

- **RQ1:** What technical, administrative, and logistical challenges do residents in Addis Ababa experience during the Fayda Digital ID enrollment process?
- **RQ2:** What operational and usability obstacles do residents encounter when attempting to authenticate and use the Fayda Digital ID for accessing public and private services in Addis Ababa?

## Methods and data

- **Questionnaire survey:** 14 items, 16 resident responses (Amharic export and English translation). Descriptive analysis (counts and percentages); no inferential tests because the sample is small.
- **Semi-structured interviews:** guide with 8 resident questions and 7 key-informant questions. Thematic analysis following Braun and Clarke (2006): 101 initial codes, 19 categories, seven themes.
- **Observation checklists:** Checklist 1 (enrollment centers, RQ1) and Checklist 2 (service authentication, RQ2), one completed each. Descriptive summary.
- **Timeline** (from the meeting notes): planning on November 25, pilot study on December 8 and field data collection at Ethio Telecom branches and banks on December 10, 2026.

The samples are small and purposive, so the findings are indicative and cannot be generalized statistically.

## Repository structure

```text
aau-cncs-group-6/
├── README.md
├── proposal/                    # approved research proposal
│   └── group 2 proposal.docx
├── instruments/                 # final data collection instruments
│   ├── Questionnaire.docx
│   ├── Interview_Guide.docx
│   └── Observational Checklists.docx
├── pilot-study/                 # unmodified instruments, pilot data, summary of revisions
│   ├── Questionnaire(unmodified).docx
│   ├── Interview Guide(unmodified).docx
│   ├── Observational Checklists(unmodified).docx
│   ├── Questionnaire pilot responses.csv          (7 responses)
│   ├── Fayda Pilot Interview Responses complied.docx
│   └── Pilot Phase summary.docx
├── data/                        # anonymized datasets
│   ├── Data Collection notes.docx
│   ├── Fayda Survey English(translated).xlsx      (16 responses)
│   ├── ፋይዳ ጥናት.xlsx                              (same 16 responses, Amharic)
│   ├── Fayda Interview Responses (Compiled).docx
│   └── Observational Checklists answered.docx
├── analysis/                    # analysis outputs
│   ├── Fayda_Survey_Analysis (3).xlsx
│   ├── Fayda Thematic_Analysis.docx
│   ├── Fayda Observational Checklist Summary.xlsx
│   └── Note on Data Analysis Procedures.docx
├── Report/
│   └── Fayda Research Report.docx
├── Presentation/
│   └── Fayda Research Presentation.pptx
├── Meeting-Notes/
│   └── meeting notes.docx
└── References/                  # reference list and reference PDFs
    ├── References.docx
    ├── communication Strategy - NIDP_V4.0.pdf
    └── P176629109fd9d0d41a1641562c9dc749cc.pdf
```

## Software

Files are `.docx` (Word), `.xlsx` (Excel), `.csv` and `.pptx` (PowerPoint) and `.pdf`; any compatible application (for example Microsoft Office, LibreOffice or Google Docs/Sheets/Slides) can open them. The analysis was done in spreadsheets and Word documents. There are no scripts and no SPSS, R, Python or NVivo files, so nothing needs to be installed or run. Project history is kept with Git and GitHub. Generative AI was also used for some tasks (see the [AI Usage Declaration](#ai-usage-declaration)).

## Reproducing the analysis

1. **Survey:** open `analysis/Fayda_Survey_Analysis (3).xlsx` (recalculate if needed). The `Cleaned Data` sheet holds the 16 cleaned records, and the `Respondent Profile`, `Registration`, `Fayda Usage` and `Suggestions` sheets calculate counts and percentages from it with formulas. `Cleaned Data` was built from `data/Fayda Survey English(translated).xlsx` by dropping the timestamp and gender columns, standardizing sub-city spellings, leaving inconsistent answers blank question by question, and grouping the open-ended suggestions into categories. Read percentages with their valid answer counts (some questions have fewer than 16 answers, and multiple-answer questions add up to more than 100%).
2. **Interviews:** read `data/Fayda Interview Responses (Compiled).docx` with `analysis/Fayda Thematic_Analysis.docx`, which documents the six coding phases, the themes and the participant codes (R1 to R5 for residents, KI1 to KI3 for registration officers).
3. **Observations:** compare `data/Observational Checklists answered.docx` with `analysis/Fayda Observational Checklist Summary.xlsx`.
4. `analysis/Note on Data Analysis Procedures.docx` summarizes the procedure for each data type, and `Report/Fayda Research Report.docx` (Table 3) compares the three sources.

## Pilot study

The instruments were piloted before data collection (see `pilot-study/Pilot Phase summary.docx`). Comparing the unmodified and final instruments shows that the occupation question was removed from the questionnaire (15 items to 14), optional probes were added to the interview guide and one key-informant question was reworded to be more neutral, and the observation checklist was kept unchanged.

## Ethics and data protection

Names, phone numbers, email addresses and Fayda/ID numbers were removed from the datasets, participants are identified only by numbers or codes, and participants gave voluntary consent (see `data/Data Collection notes.docx`). The observation checklist tells observers not to record names, FINs, contact details or biometric information.

## Notes on the data

- **Interviews:** the compiled file in `data/` has six participant records (one resident, five service providers) and the pilot interview file has five resident records, while the thematic analysis and report describe eight coded participants (five residents and three registration officers).
- **Observations:** each checklist covers a single occasion, and the site, time and observer fields were left blank, so the results should not be generalized.

## Group members and roles

| Member | Role |
|---|---|
| Amir Taher | Developed the instruments; interviews and questionnaire; compiled the data and ran the analysis; led the pilot study; assisted with the report |
| Abdella Anwar | Observation data collection and interviews; structured the repository; produced the report and slides |
| Abraham Eshetu | Interviews; pilot study participation |
| Henok Zegeye | Interviews; pilot study participation |
| Eyeuel Gezahegn | Pilot study participation |

## Group Contribution Statement:

**Project Title:** Challenges Residents Face in Enrolling for and Using the Fayda Digital ID in Addis Ababa

**Date:** December 13, 2026

This statement outlines the contributions of each group member toward completing the research project, final report, and GitHub repository:

- **Amir Taher:** developed the interview guide, questionnaire and observational checklist (did the entire instrument),conducted semi structured interviews and questionnaire, compiled and organized the data obtained ,ran analysis on the data, led the pilot study and instrument revisions and assisted in drafting the final report.
- **Abdella Anwar:** Collected data using the observational checklist and conducted semi structured interviews, structured the git hub repository ,participated in the pilot study, made the report and prepared the presentation slides.
- **Abraham Eshetu:** Conducted interviews and Participated in the pilot study. However ,his overall contribution was limited.
- **Henok Zegeye:** Conducted interviews and Participated in the pilot study. However ,his overall contribution was limited.
- **Eyeuel Gezahegn:** Participated only in the pilot study stage. Beyond the pilot study, did not complete assigned tasks or follow up instructions, repeatedly citing excuses(I am outside the city,I am busy …) rather than contributing 

## AI Usage Declaration

Generative AI was used in this project for the following tasks:

- **Translation:** The questionnaire and interview guide were first written in English, and AI was used to translate them into the participants' native languages.
- **File organization:** AI was used to help structure the project files.
- **Language editing:** AI was used to correct grammatical mistakes in project documents.
