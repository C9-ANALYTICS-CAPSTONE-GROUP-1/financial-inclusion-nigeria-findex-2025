# Financial Inclusion in Nigeria: A Power BI Analysis of Global Findex 2025

> Group 1 Capstone Project | Power BI | Data Analysis & Visualization

An interactive Power BI dashboard that measures how many Nigerian adults have access to formal financial services, who is being left out, and what is holding them back.

<!-- Add a hero screenshot of your Homepage or Page 1 here -->
![Dashboard preview]<img width="1211" height="670" alt="Screenshot 2026-11-30 175530" src="https://github.com/user-attachments/assets/26d92518-42a8-4aa9-ace9-daceb379459d" />


---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Data Source](#3-data-source)
4. [Tools and Skills Used](#4-tools-and-skills-used)
5. [Data Preparation](#5-data-preparation)
6. [Data Model and Measures](#6-data-model-and-measures)
7. [Dashboard Walkthrough](#7-dashboard-walkthrough)
8. [Key Findings](#8-key-findings)
9. [Recommendations](#9-recommendations)
10. [Limitations](#10-limitations)
11. [How to Open the Project](#11-how-to-open-the-project)
12. [Repository Structure](#12-repository-structure)


---

## 1. Project Overview

Financial inclusion means that people can access useful, affordable financial products such as accounts, payments, savings and credit. It is widely treated as a driver of poverty reduction and economic growth.

This project uses survey microdata on Nigeria to answer a practical question: **who in Nigeria is financially included, who is excluded, and why?** The result is a four-page Power BI report with a homepage, two analysis pages, and a final page of insights and recommendations.

## 2. Business Problem and Objectives

A policymaker, bank or fintech wanting to expand access needs to know where the gaps are before spending money. This report is designed for that audience.

**Objectives**
- Measure the overall level of financial inclusion and exclusion.
- Compare inclusion across **gender, age group and education level**.
- Measure **digital payment adoption** and **mobile money account ownership**, and test how **phone and internet access** relate to them.
- Understand **savings and borrowing behaviour** (formal vs informal sources).
- Identify the **main barriers** that stop people from owning an account.
- Turn the findings into **actionable recommendations**.

## 3. Data Source

- **Dataset:** World Bank Global Findex 2025, Nigeria microdata (`Findex_Microdata_2025_updateNigeria.csv`).
- **Level of data:** one row per survey respondent (individual-level microdata). The file has **780 respondents** (each with a unique ID, `wpid_random`) and **199 variables**.
- **Survey year:** 2024 fieldwork (published as part of the Global Findex 2025 database). The file also records the adult population of Nigeria used for weighting (about 133.3 million adults).
- **Access:** [The Global Findex Database 2025 (World Bank)](https://www.worldbank.org/en/publication/globalfindex). Individual-level microdata is available through the [World Bank Microdata Library](https://microdata.worldbank.org/index.php/catalog/7860).
- **Respondents analysed:** 780 (shown on the dashboard as *Total Respondents*). 



## 4. Tools and Skills Used

| Area | Detail |
|---|---|
| BI tool | Microsoft Power BI Desktop |
| Data preparation | Power Query (Power BI) |
| Calculations | DAX measures |
| Visuals | Clustered column and bar charts, donut charts, KPI cards, slicers |
| Design | Custom page layout (1920 × 1080), page navigation buttons, consistent colour palette, icon set |
| Analysis | Demographic segmentation, rate comparison, response counting, insight writing |

## 5. Data Preparation

The raw Findex file has 199 columns, so the team first selected the fields needed for **10 research questions** and documented them in a column guide.

**Research questions**
1. How many respondents own formal bank or mobile money accounts?
2. What proportion have no financial account?
3. How many use digital payment services?
4. How do phone ownership, internet access and digital adoption relate?
5. How does account ownership differ by gender?
6. How do age, education and income relate to access?
7. How many save through formal financial institutions?
8. What are the main sources of borrowing?
9. Why do some respondents not own an account?
10. What challenges prevent access to mobile money and other digital services?

**Columns used (original name → meaning)**

| Theme | Columns |
|---|---|
| Account ownership | `account_fin` (bank/institution), `account_mob` (mobile money), `account` (any) |
| Digital adoption | `dig_account`, `merchantpay_dig`, `anydigpayment`, `internet_use`, `con1` (mobile phone ownership) |
| Demographics | `female`, `age`, `educ`, `inc_q` (income quintile) |
| Savings | `saved`, `fin17a` (formal institution), `fin17b` (mobile money), `fin17c` (informal group) |
| Borrowing | `borrowed`, `fin22a` (formal institution), `fin22a_1` (mobile money), `fin22b` (friends/family), `fin22c` (informal savings club) |
| Barriers to an account | `fin11a` to `fin11f` (too far, fees, documentation, lack of money, family member has one, lack of trust) |
| Barriers to mobile money / phones | `fin14a` to `fin14e`, `con2a` to `con2g` |
| Identifiers and weights | `year`, `wpid_random` (respondent ID), `wgt` (survey weight) |

**Preparation steps (done in Power Query)**

1. **Imported** the CSV with *Get data → Text/CSV → Transform Data*.
2. **Selected columns.** Used *Choose Columns* to keep only the fields listed above (about 45 of 199), which keeps the model small and focused on the ten questions.
3. **Set data types.** Respondent ID as text, age as a whole number, survey weight as a decimal, and all indicator fields as whole numbers.
4. **Recoded survey values into labels** and created the grouping columns used by the report:

   | New column | Rule |
   |---|---|
   | Gender Category | `female` = 1 → Male, `female` = 2 → Female |
   | Education Category | `educ` = 1 → Primary or less, 2 → Secondary, 3 → Tertiary or more, blank → Unknown |
   | Age Group | 15 to 24, 25 to 34, 35 to 44, 45 to 54, 55 to 64, 65+ (from `age`) |
   | Phone ownership | `con1` = 1 → Yes, 2 → No |
   | Internet use | `internet_use` = 1 → Yes, 0 → No |

   Codes were checked against the Global Findex codebook. `[CONFIRM your coding matches your report.]`
5. **Handled missing values.** Only 2 respondents had a missing education level, so they were labelled *Unknown* and kept. Blanks in the follow-up survey questions were **kept on purpose**: they mean the question was skipped for that respondent, not that data is missing. For example, the "reasons for not having an account" questions (`fin11a` to `fin11f`) were answered by only **244 of the 1,000** respondents, those without a financial-institution account.
6. **Built two long-format tables with Unpivot** so that response counts can be charted:
   - **Barriers to account ownership:** duplicated the table, kept the respondent ID and `fin11a` to `fin11f`, selected *Unpivot Other Columns*, kept only rows where the value is 1 ("yes, this was a reason"), and replaced the codes with readable names (Institution too far, Fees too expensive, Lack of documentation, Lack of money, Family member has one, Lack of trust). The result has the columns **Barrier to Account Ownership** and **Barrier Response**.
   - **Source of borrowing:** the same method on `fin22a`, `fin22a_1`, `fin22b` and `fin22c`, giving **Source of Borrowing** and **Borrowing response**.
7. **Loaded the data** with *Close & Apply* and built the DAX measures (next section).
8. **Validated the results** against counts taken directly from the CSV before building any visuals:

   | Check | Expected value |
   |---|---|
   | Total respondents | 780 |
   | Respondents with any account (`account` = 1) | 784 (78.4%, unweighted) |
   | Borrowed from friends or family | 587 |
   | Borrowed from a formal institution | 57 |
   | Respondents answering the "no account" reasons | 244 |

9. **Survey weights.** The data includes a weight (`wgt`). `[STATE: weights applied YES / NO, and why.]` Weighted estimates are lower than unweighted ones here (for any account ownership, about 63% weighted vs 78% unweighted), so this choice should be explained to readers.

## 6. Data Model and Measures

**Table:** `Findex_Microdata_2025_updateNigeria` (plus a second copy used for barrier analysis).

**Calculated measures** (grouped in a measures table called *Financial Inclusion Measures*):

| Measure | What it shows |
|---|---|
| `total respondents` | Number of people surveyed |
| `overall financial inclusion %` | Share of respondents with access to formal financial services |
| `financial exclusion %` | The complement of the above |
| `digital payment adoption %` | Share who make or receive digital payments |
| `digital payment non adoption %` | The complement of the above |
| `mobile money account ownership %` | Share who own a mobile money account |
| `formal savings %` | Share who save at a formal financial institution |


```DAX
overall financial inclusion % = DIVIDE
(CALCULATE(COUNTROWS('Findex_Microdata_2025_updateNigeria'),
'Findex_Microdata_2025_updateNigeria'[overall account ownership] = 1),
[total respondents], 0)

total respondents = COUNTROWS('Findex_Microdata_2025_updateNigeria')
financial exclusion % = DIVIDE
(CALCULATE(COUNTROWS('Findex_Microdata_2025_updateNigeria'),
'Findex_Microdata_2025_updateNigeria'[overall account ownership] = 0),
 [total respondents], 0)

mobile money account ownership % = DIVIDE
(CALCULATE(COUNTROWS('Findex_Microdata_2025_updateNigeria'),
 'Findex_Microdata_2025_updateNigeria'[mobile money account ownership] = 1),
 [total respondents], 0)

formal savings % = DIVIDE
(CALCULATE(COUNTROWS('Findex_Microdata_2025_updateNigeria'),
'Findex_Microdata_2025_updateNigeria'[saved at a financial institution] = 1),
[total respondents], 0)

```

## 7. Dashboard Walkthrough

| Page | Purpose | Main visuals |
|---|---|---|
| **Homepage** | Navigation hub | Page navigator buttons |
| **Page 1: Overview** | Who is included? | KPI cards (respondents, digital payment adoption, mobile money ownership); inclusion by gender, age group and education; inclusion vs exclusion donut; digital adoption by phone and internet access; slicers for gender and phone ownership |
| **Page 2: Usage and Barriers** | How do people use finance, and what blocks them? | Digital payment donut; source of borrowing; barriers to account ownership; formal savings card; slicers |
| **I&R: Insights and Recommendations** | So what? | Written insights and recommendations |

Slicers let a reader filter every visual on the page by **gender** and **mobile phone ownership**.

### Page 1: Overview
<img width="1210" height="674" alt="Page 1: Overview" src="https://github.com/user-attachments/assets/e83b3c9a-9a0f-4788-b971-c8ed485f65e1" />
### Page 2: Usage and Barriers
<img width="1211" height="679" alt="Page 2: Usage and Barriers" src="https://github.com/user-attachments/assets/57e9b2b4-3960-41c9-abb6-a78e51104d05" />
### Insights and Recommendations
<img width="1211" height="670" alt="Insights and Recommendations" src="https://github.com/user-attachments/assets/89204cc4-3d83-490b-8ded-eef520443e64" />

## 8. Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Most adults are included, but a clear gap remains | **82.53%** financially included vs **17.47%** excluded |
| 2 | Education is the biggest divider | **92.75%** (tertiary) vs **54.48%** (primary or less): a gap of about **38 percentage points** |
| 3 | There is a gender gap | **86.67%** of men vs **77.06%** of women: about **9.6 percentage points** |
| 4 | Age matters | Inclusion peaks at **90.30%** among adults aged **25 to 34** |
| 5 | Internet access drives digital payments | **92%** adoption with internet vs **54%** without |
| 6 | Formal savings lag digital payments | Formal savings adoption is **58.48%** |
| 7 | Informal borrowing dominates | **587** responses for friends and family vs **57** for formal institutions (roughly 10 to 1) |
| 8 | Cost and distance are the main barriers | Lack of money (**103** responses) and distance to an institution (**85**), then reliance on a family member's account and documentation |

## 9. Recommendations

1. **Target underserved groups:** women, younger and older adults, and people with lower education, using accessible financial education.
2. **Expand financial access:** low-cost accounts, simpler account opening, lower transaction fees, and more agent banking.
3. **Improve digital connectivity:** affordable internet, mobile-friendly platforms and digital literacy training.
4. **Address gender inequality:** awareness campaigns and easier account opening aimed at women.
5. **Reduce access barriers:** community banking, agent networks, simplified documentation, and trust-building campaigns.
6. **Promote formal savings and credit:** encourage formal savings and affordable formal credit as alternatives to informal borrowing.

## 10. Limitations

- Findings come from a **single survey** and show associations, not proof of cause. For example, internet access and digital payments move together, but this analysis does not prove one causes the other.
- The **barrier and borrowing** charts show **counts of responses** (for example 103 and 587), which come from the subsets of people who answered those questions. They should not be compared directly with percentages that use all respondents.
- `[State whether survey weights were used. If not, say results describe the sample and may not perfectly represent the national population.]`
- Survey answers are **self-reported**.

## 11. How to Open the Project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download `Group_1_Capstone_project_1.pbix` from this repository.
3. Open it in Power BI Desktop and use the **Homepage** buttons to navigate.

## 12. Repository Structure

```
.
├── README.md
├── Group_1_Capstone_project_1.pbix     # the Power BI report
├── images/                             # dashboard screenshots
│   ├── page1_overview.png
│   ├── page2_usage_barriers.png
│   └── insights_recommendations.png
└── docs/
    └── data_dictionary.md              
```


## Acknowledgements

Data: World Bank Global Findex 2025. 
