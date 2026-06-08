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

The number of your chosen topic: `#3`

Describe the purpose of your survey:
```
This survey looks at the relationship between age and music taste with a focus on perceptions of popular music. The goal is to capture both cross-sectional differences across age and retrospective self-reports of how individuals own tastes have shifted over time. 
```

Describe your target population, sampling frame, sampling units, and observational units:
```
The target populations are adults 18+ in Canada who listen to music at least occasionally. Because the study requires age diversity and retrospective self-reporting (same individual at different life stages), a stratified random sample is appropriate-stratifying by age group to ensure enough representation across life span with oversampling of older groups if needed to balance sizes. 

The sampling frame would be panel recruited through university pools (fo younger adults) and community/online recruitment targeting older age brackets, supplemented by social media outreach. Sampling units are individual people (one per household if household-based recruitment is used). Observational units are also individual people, both their currernt music preferences and their retrospective accounts of past preferences. 

This cross-sectional +retrospective design is justified because a true longitudinal study would be prohibitevely slow for a research project, while a purely cross-sectional design conflates cohort effects with age effects. Stratified sampling ensures the analysis isn't dominated by whichever age groups is easiest to recruit. 
```

Your 5-10 question survey:
```
1. What is your age
2. How often do you currently listen to music?
3. Which genres do you most enjoy listening to right now? 
4. How would you describe your attitude toward the popular music of today? 
5. Thinking back to when you were between 15 and 25 years old, which genres did you listen to most? 
6. compared to the music you listened to at age 15-25, how do you feel about the music you listen to now? 
7. Do you think your music taste has become more or less open to new genres as you've gotten older
8. When you encounter a new popular song you've never heard before, what is your initial reaction most often? 
9. To what extent do you agree: "Popular music today is lower quality than the popular music of my youth."
10. What do you think most influences your music taste?
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: stratified probability sample with a cross-sectional design. Two stages: first stage samples clusters of telephone numbers linked to addresses; second stage randomly selects one eligible person per household. "Rejective sampling" was used so that all identified volunteers complete the full interview, while non volunteers are sub-sampled and randomly assigned to a long or short interview. 

2. Sample size
- 50,000 units in the field sample. -40,000 invitation letters sent. Target of
-24,000 completed questionnaires.

3. Target population
Canadians aged 15+ living in private households across the ten provinces.
Excludes full-time residents of institutions and all three territories.

4. Sampling frame
An integrated frame combining landline and cellular phone numbers (from the
Census and admin sources) with Statistics Canada's Address Register.
Households without any phone service are excluded.

5. Survey mode
Electronic questionnaire (EQ, offered for the first time in 2018) or
Computer-Assisted Telephone Interviewing (CATI). Respondents chose their
preferred mode and language (English or French). No proxy responses allowed.
Average completion time was ~44 minutes.

6. Timeline
Data collection: September 4 to December 28, 2018. Reference period: the
12 months preceding each respondent's interview date. Data released
January 26, 2021.

7. Response rate
41.9%.

8. Weights
WGHT_PER: person-level weight for producing population estimates. Bootstrap
weights are also provided for variance estimation. Weights account for
rejective sub-sampling, nonresponse (using administrative data on
non-respondents), and post-stratification to age-sex-province estimates.
Weights were also adjusted to match the 2017 Canadian Income Survey income
distribution by province.

9. Data processing
Processing used Statistics Canada's SSPE system. Edits were applied at
multiple stages including consistency checks, flow edits, and range checks.
The CATI system enforced these in real time; unresolved errors were escalated
to head office for review.

10. Cleaning, imputation, etc.
Nearest-donor hot-deck imputation: missing values on a recipient record were
filled using the donor record with the most matching characteristics. Mean
imputation was used where hot-deck was not possible. Imputation covered nine
steps across volunteering variables, donation amounts, and income. Income was
not asked directly; instead it was linked to 2017 CRA tax records (T1FF) for
81.9% of respondents, with the rest imputed.

11. Sources of error
Sampling error: estimates vary across repeated samples; bootstrap weights are
provided to quantify this. Non-sampling errors include coverage error
(phone-less households and territories excluded), nonresponse error (41.9%
response rate despite weighting adjustments), response error (recall bias,
social desirability bias, and potential mode effects from the new EQ), and
processing error (minimized through structured editing).

12. Limitations and known biases
Results are not comparable with any previous GSS GVP cycle because of the
new EQ mode and major questionnaire redesign. The 41.9% response rate is
low and introduces potential nonresponse bias. Territories, institutions,
and phone-less households are all excluded. Volunteering and donation
figures are likely overreported due to social desirability bias. Respondents
who declined tax record linkage required imputation for income.

13. Links to documentation
Statistics Canada survey record (Cycle 33):
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234

PUMF User Guide:
https://www150.statcan.gc.ca/n1/en/catalogue/452500112021001

The Daily release (January 26, 2021):
https://www150.statcan.gc.ca/n1/daily-quotidien/210126/dq210126h-eng.htm

GSS Overview:
https://www150.statcan.gc.ca/n1/pub/89f0115x/89f0115x2019001-eng.htm
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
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
