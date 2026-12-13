<div align="center">

# Shark Tank India: Startup Investment Analysis

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

**An interactive dashboard for exploring startup pitches from Shark Tank India**

</div>

---

## Introduction

Startup investment analysis is the study of how startups raise money and what influences investment decisions. Shark Tank India, a television show in which founders pitch to investors known as "Sharks", provides real pitches for this kind of study.

## Objectives

- Compare startup participation across industries.
- Examine total deal amounts by industry and season.
- Review the distribution of accepted offers.
- Explore the composition of founding teams.

## Dashboard Preview

![Dashboard](dashboard.png)

*The preview shows the dashboard with one startup, DigiQure, selected.*

## Dashboard Components

```mermaid
flowchart TB
    D[Shark Tank India Dashboard]
    D --> I[Industry Analysis<br/>Bar chart]
    D --> V[Investment Analysis<br/>Bar chart]
    D --> O[Accepted Offers<br/>Pie chart]
    D --> F[Founder Analysis<br/>Column chart]
    D --> S[Season Analysis<br/>Line chart]
    D --> C[Filters<br/>Season and Industry]
    classDef main fill:#0d2650,color:#fff,stroke:#0d2650
    classDef item fill:#e8f0fd,color:#0d2650,stroke:#1e6fe0
    class D main
    class I,V,O,F,S,C item
```

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Excel | Inspecting and organising the dataset |
| Python | Cleaning and analysing the data |
| Google Colab | Running the Python notebook |
| Looker Studio | Visualisation and dashboard creation |

## Workflow

```mermaid
flowchart LR
    A[Collect] --> B[Clean] --> C[Analyse] --> D[Visualise] --> E[Dashboard]
    classDef step fill:#1e6fe0,color:#fff,stroke:#0d2650
    class A,B,C,D,E step
```

## Sample Insight: DigiQure

| Industry | Season | Deal Amount | Offer | Male Presenters |
|:---:|:---:|:---:|:---:|:---:|
| Medical/Health | 2 | 40 | Accepted | 2 |

*Deal amount is shown in the units of the source data.*

## Planned Enhancements

| Feature | Description |
|---|---|
| KPI scorecards | Total startups, total deal amount and acceptance rate |
| Top 10 deals | Ranking of the largest investments |
| Season comparison | Side-by-side view of seasons |
| Founder mix | Male, female and mixed teams |
| Startup search | Find a startup by name |

## Limitations

- The sample insight describes a single startup, not overall trends.
- The founder chart currently shows male presenters only.

## Conclusion

The project shows how investment data can be turned into an interactive dashboard. Active selections should always be checked before drawing conclusions from a chart.
