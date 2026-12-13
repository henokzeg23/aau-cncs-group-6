# Challenges Residents Face in Enrolling for and Using the Fayda Digital ID in Addis Ababa

**Addis Ababa University — School of Information Science**  
**Repository:** `aau-cncs-group-6`

## Project overview

This research project examines the challenges residents in Addis Ababa face when enrolling for and using the Fayda Digital ID. It focuses on technical, administrative, logistical, operational, and usability issues that can affect registration and the authentication of Fayda IDs when residents access public and private services.

The repository brings together the research proposal, data-collection instruments, pilot-study materials, collected data, analysis documents, and references. It is intended to document the research work as well as preserve the materials used to produce the findings.

## Research questions

1. **Enrollment (RQ1):** What technical, administrative, and logistical challenges do residents in Addis Ababa experience during the Fayda Digital ID enrollment process?
2. **Authentication and use (RQ2):** What operational and usability obstacles do residents encounter when attempting to authenticate and use the Fayda Digital ID for accessing public and private services in Addis Ababa?

## Research approach and methods

The project uses a mixed-methods approach. The materials in this repository document the following data-collection methods:

- **Questionnaire survey:** structured questions about respondent background, registration experience, Fayda use, authentication problems, and suggested improvements.
- **Semi-structured interviews:** resident interviews and key-informant questions for registration officers and service providers.
- **Structured observations:** two checklists covering enrollment-center processes and service authentication.
- **Secondary sources:** policy and implementation material and academic literature listed in the references document.

The survey data are summarized using descriptive analysis. Interview responses are examined using thematic analysis, and the completed observation checklists are summarized descriptively. The analysis documents describe the procedures used for each source.

## Repository structure

The paths below use the folder names and capitalization present in this repository.

```text
.
├── analysis/
│   ├── Fayda Observational Checklist Summary.xlsx
│   ├── Fayda Thematic_Analysis.docx
│   ├── Fayda_Survey_Analysis (3).xlsx
│   └── Note on Data Analysis Procedures.docx
├── data/
│   ├── Data Collection notes.docx
│   ├── Fayda Interview Responses (Compiled).docx
│   ├── Fayda Survey English(translated).xlsx
│   ├── Observational Checklists answered.docx
│   └── ፋይዳ ጥናት.xlsx
├── instruments/
│   ├── Interview_Guide.docx
│   ├── Observational Checklists.docx
│   ├── Questionnaire.docx
│   └── README.md
├── Meeting-Notes/
│   └── README.md
├── pilot-study/
│   ├── Fayda Pilot Interview Responses complied.docx
│   ├── Interview Guide(unmodified).docx
│   ├── Observational Checklists(unmodified).docx
│   ├── Pilot Phase summary.docx
│   ├── Questionnaire pilot responses.csv
│   ├── Questionnaire(unmodified).docx
│   └── README.md
├── Presentation/  # Fayda Research Presentation
│   └── README.md
├── proposal/
│   ├── group 2 proposal.docx
│   └── README.md
├── References/
│   ├── References.docx
│   └── README.md
├── Report/        # Fayda Research Report
│   └── README.md
└── README.md
```

### Folder guide

| Folder | Contents |
|---|---|
| `proposal/` | The research proposal describing the study background, problem, research questions, objectives, proposed approach, and initial references. |
| `instruments/` | The questionnaire, semi-structured interview guide, and enrollment/service-authentication observation checklists used as the final data-collection instruments. |
| `pilot-study/` | Pilot questionnaire responses, pilot interview responses, the unmodified instruments, and a summary of instrument review and revisions. |
| `data/` | The English-translated and Amharic survey exports, compiled interview responses, completed observation checklists, and dataset documentation. |
| `analysis/` | The survey-analysis workbook, thematic-analysis report, observation-summary workbook, and note describing the data-analysis procedures. |
| `Report/` | Contains the final research report, **Fayda Research Report**. |
| `Presentation/` | Contains the final presentation, **Fayda Research Presentation**. |
| `Meeting-Notes/` | Intended location for project meeting records. In the supplied repository archive, this folder contains only a placeholder `README.md`; no meeting notes were present. |
| `References/` | The project reference list. |

## Data and analysis files

### Data

- `data/Fayda Survey English(translated).xlsx` — English-translated questionnaire export containing **16 survey responses**.
- `data/ፋይዳ ጥናት.xlsx` — Amharic questionnaire-response export corresponding to the survey dataset.
- `data/Fayda Interview Responses (Compiled).docx` — compiled interview responses.
- `data/Observational Checklists answered.docx` — completed enrollment and service-authentication observation checklists.
- `data/Data Collection notes.docx` — description of the research design, data sources, collection methods, cleaning, anonymization, and consent process.

### Pilot-study data

- `pilot-study/Questionnaire pilot responses.csv` — pilot questionnaire export containing **7 responses**.
- `pilot-study/Fayda Pilot Interview Responses complied.docx` — pilot interview responses.
- `pilot-study/Pilot Phase summary.docx` — records the instrument review and revisions made after piloting.

The pilot summary records that the questionnaire was shortened by removing the occupation question; that the interview guide was to separate the document and personal-information-correction issues, add probes, and rephrase a key-informant question more neutrally; and that the observation checklist was retained without changes. The final interview guide still presents the document and personal-information issue in one main question with a correction-related probe, so check that it reflects the revision described in the pilot summary before treating the change as fully implemented.

### Analysis outputs

- `analysis/Fayda_Survey_Analysis (3).xlsx` — workbook with `Respondent Profile`, `Registration`, `Fayda Usage`, `Suggestions`, and `Cleaned Data` sheets. The summary sheets use spreadsheet formulas to calculate descriptive counts and percentages from the cleaned data.
- `analysis/Fayda Thematic_Analysis.docx` — thematic analysis of interview responses. It describes an inductive process based on the six phases of Braun and Clarke (2006) and reports 101 initial codes, 19 categories, and seven themes.
- `analysis/Fayda Observational Checklist Summary.xlsx` — descriptive summary of the completed observation checklists, with notes on interpretation and limitations.
- `analysis/Note on Data Analysis Procedures.docx` — overview of the descriptive survey analysis, interview thematic analysis, and checklist summary procedure.

## Final deliverables

- **Final research report:** `Fayda Research Report`, stored in `Report/`.
- **Final presentation:** `Fayda Research Presentation`, stored in `Presentation/`.

These are the project's final report and presentation deliverables. Their exact file extensions are not stated in this README; refer to the file names shown in GitHub.

## Software and file formats

The supplied analysis materials use **Excel-compatible `.xlsx` workbooks** and a **`.csv`** dataset for tabular data, and **`.docx`** documents for the proposal, instruments, interview responses, analysis reports, and references. A spreadsheet application that supports `.xlsx` formulas (such as Microsoft Excel or LibreOffice Calc), a word processor that supports `.docx`, and a CSV-capable application are therefore sufficient to open the supplied files. Use the file extensions shown in GitHub to identify the format of the final report and presentation files.

The project files do not identify the exact application versions used. No SPSS, R, Python, NVivo, or other analysis scripts/notebooks are included in the analysis materials; the available analysis is documented in the spreadsheets and Word reports.

## Reproducing or reviewing the analysis

The repository does not contain a fully automated analysis pipeline. The results can be reviewed from the supplied source data and analysis documents as follows:

1. **Survey analysis:** Open `analysis/Fayda_Survey_Analysis (3).xlsx` in an `.xlsx`-compatible spreadsheet application. Review the `Cleaned Data` sheet and the `Respondent Profile`, `Registration`, `Fayda Usage`, and `Suggestions` summary sheets. Recalculate the workbook formulas if the spreadsheet application does not calculate them automatically. The cleaned data used by the summary formulas are included in the workbook.
2. **Interview analysis:** Read `data/Fayda Interview Responses (Compiled).docx` alongside `analysis/Fayda Thematic_Analysis.docx`. The thematic-analysis report describes the coding and theme-development process; the six-phase approach is attributed there to Braun and Clarke (2006).
3. **Observation analysis:** Compare `data/Observational Checklists answered.docx` with `analysis/Fayda Observational Checklist Summary.xlsx`. The workbook includes explanatory notes and limitations for the observations.
4. **Analysis procedures:** Consult `analysis/Note on Data Analysis Procedures.docx` for the project’s summary of how each type of data was analyzed.

Survey percentages should be interpreted with their valid response counts: some questions have fewer valid answers because inconsistent answers were omitted question-by-question, and multiple-response questions can produce percentages that add to more than 100%.

## Data-quality and interpretation notes

- The thematic-analysis report describes **eight coded interview participants** (five residents and three registration officers). However, the compiled interview-response document in `data/` contains **six participant headings**. These records do not agree, so the interview sample description should be reconciled against the original interview records before a final sample count is quoted.
- The proposal mentions focus-group discussions as part of the proposed approach, but no focus-group instrument or focus-group dataset was found in the supplied archive. The methods described above are the methods documented by the data-collection notes and available project files.
- The observation-summary workbook states that each checklist represents a single observation and that some site, date, time, and observer details are blank. It also flags an ambiguous pair of responses in the service-authentication checklist about repeated attempts. Check the original form before interpreting that item. The observation findings should be treated as descriptions of those occasions, not as representative estimates.
- The data-collection notes state that personal names, contact details, and Fayda/ID reference numbers were removed. Review the files before making the repository public and ensure that no identifying information has been inadvertently included. The observation instrument specifically instructs observers not to record names, FINs, contact details, or biometric information.

## AI Usage Declaration

Generative AI was used in this project for the following tasks:

- **Translation:** The questionnaire and interview guide were first written in English, and AI was used to translate them into the participants native languages.
- **File organization:** AI was used to help structure the project files.
- **Language editing:** AI was used to correct grammatical mistakes in project documents.

## References

The project’s reference list is available in [`References/References.docx`](References/References.docx). It includes the Ethiopian Digital Identification Proclamation, Fayda National ID materials, World Bank/NIDP material, and academic literature cited in the project documents.

## Group Contribution Statement:

Project Title: Challenges Residents Face in Enrolling for and Using the Fayda Digital ID in Addis Ababa

Date: December 13, 2026

This statement outlines the contributions of each group member toward completing the research project, final report, and GitHub repository:

- Amir Taher: developed the interview guide, questionnaire and observational checklist (did the entire instrument),conducted semi structured interviews and questionnaire, compiled and organized the data obtained ,ran analysis on the data, led the pilot study and instrument revisions and assisted in drafting the final report.
- Abdella Anwar: Collected data using the observational checklist and conducted semi structured interviews, structured the git hub repository ,participated in the pilot study, made the report and prepared the presentation slides.
- Abraham Eshetu: Conducted interviews and Participated in the pilot study. However ,his overall contribution was limited.
- Henok Zegeye: Conducted interviews and Participated in the pilot study. However ,his overall contribution was limited.
- Eyeuel Gezahegn: Participated only in the pilot study stage. Beyond the pilot study, did not complete assigned tasks or follow up instructions, repeatedly citing excuses(I am outside the city,I am busy …) rather than contributing
