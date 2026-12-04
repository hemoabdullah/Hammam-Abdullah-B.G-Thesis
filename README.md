# Hammam-Abdullah-B.G-Thesis

# Freelance Project Decision Support System (AHP & TOPSIS)

A web-based Decision Support System (DSS) designed to help freelancers evaluate, compare, and prioritize multiple project opportunities based on their individual preferences and priorities.

## Overview

Freelancers frequently receive multiple project offers with different characteristics, making it difficult to determine which opportunities provide the best overall value. Choosing projects based solely on compensation or personal intuition may result in excessive workloads, deadline pressure, unreliable clients, or mismatches between project requirements and individual capabilities.

This project aims to provide a structured and transparent approach to freelance project selection by combining two Multi-Criteria Decision Making (MCDM) methods: **Analytical Hierarchy Process (AHP)** and **Technique for Order Preference by Similarity to Ideal Solution (TOPSIS)**.

Users can define their own priorities, evaluate incoming project offers, and receive ranked recommendations based on their preferences.

## Objectives

- Develop a web-based Decision Support System for individual freelancers.
- Apply AHP to calculate personalized criteria weights.
- Apply TOPSIS to rank freelance project alternatives.
- Provide transparent scoring and ranking results.
- Evaluate ranking agreement with freelancers' personal preferences.
- Analyze ranking stability through sensitivity analysis.
- Measure user acceptance using the Technology Acceptance Model (TAM).

## Evaluation Criteria

The system considers six main criteria for evaluating freelance project opportunities:

| No. | Criterion | Description |
|---|---|---|
| 1 | Compensation | Project payment or offered budget |
| 2 | Deadline Pressure | Workload and time constraints associated with the deadline |
| 3 | Skill Compatibility | Compatibility between project requirements and the freelancer's skills |
| 4 | Client Reliability | The client's reliability and payment history |
| 5 | Scope Clarity | Clarity and completeness of project requirements |
| 6 | Long-Term Potential | Opportunities for future collaboration and professional growth |

Each project is evaluated using a scale of 1–5, depending on the criterion.

## Methodology

### 1. Analytical Hierarchy Process (AHP)

AHP is used to determine the relative importance of the six evaluation criteria through pairwise comparisons.

The method includes:
- Pairwise comparison matrix.
- Criteria priority weight calculation.
- Consistency Index (CI) calculation.
- Consistency Ratio (CR) testing.

This allows each freelancer to establish personalized priorities when evaluating project opportunities.

### 2. Technique for Order Preference by Similarity to Ideal Solution (TOPSIS)

TOPSIS is used to calculate the final ranking of project alternatives.

The process includes:
- Decision matrix construction.
- Matrix normalization.
- Weighted normalized decision matrix calculation.
- Positive and negative ideal solution determination.
- Distance calculation from ideal solutions.
- Preference score calculation.
- Final project ranking.

Projects with higher preference scores are considered more suitable according to the user's selected criteria and weights.

## System Evaluation

The system will be evaluated through four main approaches:

| Evaluation | Purpose |
|---|---|
| Calculation Verification | Verify the accuracy of AHP and TOPSIS calculations. |
| Spearman's Rank Correlation | Measure agreement between system rankings and freelancers' personal rankings. |
| Sensitivity Analysis | Examine ranking stability when criteria weights are modified. |
| Technology Acceptance Model (TAM) | Evaluate perceived usefulness and perceived ease of use. |

## Research Scope

- **Target Users:** Individual freelancers in digital-related fields.
- **Fields:** Web Development, Graphic Design, UI/UX Design, and Content Writing.
- **Evaluation Criteria:** Six criteria.
- **Project Alternatives:** 20–30 freelance project case studies.
- **Respondents:** 10–15 freelancers with experience completing at least three projects.
- **Project Input:** Manual data entry by users.
- **Platform:** Web-based application.

## Technology Stack

- **Framework:** Next.js
- **Decision-Making Methods:** AHP and TOPSIS
- **Evaluation Techniques:** Spearman's Rank Correlation, Sensitivity Analysis, and TAM

## Key Features

- Personalized criteria weighting using AHP.
- Pairwise comparison with consistency checking.
- Manual freelance project management.
- Multi-criteria project evaluation.
- Automated project ranking using TOPSIS.
- Transparent calculation and scoring results.
- Ranking comparison and sensitivity evaluation.

## Research Contribution

Unlike previous decision support systems that primarily focus on project prioritization at the team or organizational level, this research focuses on individual freelancers who independently evaluate incoming project opportunities.

It also incorporates empirical ranking comparisons with human preferences, sensitivity analysis, and standardized user acceptance evaluation to assess the system beyond mathematical calculation accuracy.

## Project Status

**Academic Research & Development — Undergraduate Thesis (Skripsi)**

This project is developed as part of the Applied Bachelor's Degree in Informatics Engineering at Politeknik Negeri Malang, Indonesia.

---

*This project is intended as a decision support tool. Final project selection remains the responsibility of the freelancer.*
