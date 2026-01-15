# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The purpose of this survey is to identify the specific drivers behind the high turnover rates observed among entry- and lower-level staff across various departments. By collecting data on employee sentiment and workplace pain points, the HR department aims to implement evidence-based policy changes that will improve long-term employee satisfaction and retention


```

Describe your target population, sampling frame, sampling units, and overall sampling strategy:
```
Target Population: All current entry- and lower-level employees at the tech company xy
Sampling Frame: The complete list of active employee email addresses and IDs for entry-level and lower-level positions from HR database
Sampling Units: The individual employees who are selected from the frame to receive the survey
Overall Sampling Strategy: I will utilize Stratified Random Sampling. Because the prompt mentions turnover across "many departments," I will use departments as strata (e.g., Engineering, Marketing etc) to ensure the results represent the unique experiences of each area. Within each department, a Simple Random Sample (SRS) without replacement will be conducted to select respondents, ensuring every employee in that stratum has an equal selection probability

```

Your 5-10 question survey:
```
Participation and Confidentiality Notice: Your participation in this survey is entirely voluntary. All responses are strictly anonymised; your individual identity is not known and cannot be linked to your feedback. Results will only be shared in aggregate form (e.g., '70% of staff identified X as a concern') to ensure that no individual can be identified by their specific responses. Providing feedback regarding your workplace will have no impact on your job security or performance evaluations

1. Which of the following factors has the BIGGEST impact on your daily job satisfaction? (Select one)
• Work-life balance
• Compensation and benefits
• Relationship with management
• Career advancement opportunities
• Company culture/social environment

2. Please rate your agreement with the following statement: "I see a clear path for career progression within this company." 
Strongly Disagree Disagree Neutral Agree Strongly Agree

3. How often do you receive constructive feedback from your direct supervisor regarding your performance?
• Daily
• Weekly
• Monthly
• Rarely/Never

4. On average, how many hours per week do you work beyond your scheduled requirements?
• 0 hours
• 1–5 hours
• 6–10 hours
• More than 10 hours

5. Have you actively looked for a new job outside of company xy in the past three months?
• Yes
• No

```

## Part B - Survey Evaluation:

Identify and describe survey features:

```

**Sample type**
Stratifed probablity sample (divides target population into 27 geographic strata) using a two-stage design (groups of telephones associated with an address -> one individual randomly selected)

**Sample size**
50, 000 households

**Target population**
All persons 15 years of age and older living in the ten provinces of Canada

**Sampling frame**
The sampling frame combines landline and cellular telephone numbers obtained from the Census and various administrative records (such as billing files)

**Survey mode(s)**
Multi-mode collection strategy: online electronic questionnaire or computer assissted telephone interviewing

**Timeline**
Data collection ran from Sept 4 2018 to Dec 28 2018, with the reference period for the survey being 12 months preceding the interview date

**Response rate**
Response rate for Cycle 33 was 41.9%

**Weights**
Person-level weight -  calculate estimates for the number of non-institutionalised persons aged 15 and over who possess specific characteristics
Weighting adjustments - rejective sampling adjustments (for non-volunteers); non-response (adjust survey weights to account for units/individuals that did not participate); income distribution calibration; external benchmarking for gender ratio by province; coverage correction for households without telephones

**Data processing**
Statistics Canada used a structured environment known as SSPE to monitor data processing. Edits were performed automatically and manually at various stages of processing at macro and micro levels. 

**Cleaning, imputation**
Cleaning and Edits: The system performed automatic and manual edits, including consistency checks (e.g., matching age against birth date) and flow edits to ensure respondents followed the correct questionnaire path. Interviewers using the CATI system could resolve many errors immediately with the respondent. 
Imputation: Missing or partial data were primarily filled using donor records via a "score function" to find the "nearest" donor with similar characteristics. If this failed, mean imputation was used

**Sources of error**
Sampling Error: This refers to the natural variation between sample estimates and the results that would have been obtained from a full census.
• Non-sampling Error: This includes response errors, processing errors, and errors arising from imperfect coverage or non-response

**Limitations, known biases**
• Coverage Bias: Because the sampling frame relies on telephone numbers, households without telephones are excluded from the surveyed population. 
• Non-response Bias: Despite adjustments to the survey weights to account for non-responding households, non-response remains a potential source of bias.
• Geographic and Institutional Exclusions: The survey excludes residents of the three Territories and full-time residents of institutions, meaning the data does not represent these specific populations.
• Income Estimates: The survey documentation note that income questions have high non-response rates and respondents often provide only "rough estimates". The 2018 survey mitigated this through administrative tax linkage, though this was limited to those who consented

Source: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234#a1  (GSS GVP Cycle 33)
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
