# DeskCompass

**Verified need before the money moves. Verified impact after.**

DeskCompass helps school funders in Nigeria see which schools truly need support, prove the need is real, and track what their money changed.

Built for the 10Alytics Hackathon 2026 (Education Track).

| | |
|---|---|
| **Live prototype** | https://deskcompass.netlify.app/ (best viewed on desktop) |
| **Demo video** | [Watch on Google Drive](https://drive.google.com/drive/folders/1XyOBX0tPEclJwPvrvq9jV4ffod-_jak6) |
| **Data analysis** | [analysis/DeskCompass_Education_Data_Analysis.ipynb](analysis/DeskCompass_Education_Data_Analysis.ipynb) |

---

## The problem

More than 10 million primary-age children in Nigeria are out of school, and only 1 in 4 children can read at a basic level ([UNICEF Nigeria, 2025](https://www.unicef.org/nigeria/stories/unicef-nigeria-and-federal-government-nigeria-reaffirm-commitments-children)).

Money does flow into education from NGOs, company CSR budgets, alumni and diaspora groups, and development partners. But funders face three blind spots:

1. **Where?** They cannot see which schools need help right now.
2. **Did it arrive?** They have no proof that resources reached the school.
3. **Did it work?** They cannot tell whether learning improved, or whether the change lasted.

The result: support goes to the wrong places, new resources are bought while spare ones sit unused nearby, and funders give once and stop.

## The solution

DeskCompass follows the money from need to result:

1. **Discover need.** A map of out-of-school rates by state. Tap a state to see schools ranked by biggest gap: what they need against what they have.
2. **Check the proof.** Every need shows how it was verified: *checked in person*, *checked from documents*, or *reported by school*, with evidence files and a named reviewer.
3. **Fund smarter.** Each need shows spare items at nearby schools, so resources are reused before anything is bought new.
4. **Track and prove impact.** Funders follow committed vs disbursed money and delivery status, and see verified results such as attendance after support.

| Discover | School profile | Portfolio |
|---|---|---|
| ![Discover](screenshots/discover.jpg) | ![School profile](screenshots/school-profile.jpg) | ![Portfolio](screenshots/portfolio.jpg) |

> The prototype uses clearly labelled sample data for Lagos. Map shading is illustrative.

## What the data shows

I analysed four datasets in Python (pandas, matplotlib) to ground the product in evidence. Full workings, including cleaning steps and limitations, are in the [notebook](analysis/DeskCompass_Education_Data_Analysis.ipynb).

| Question | Finding |
|---|---|
| **Access:** are children in school? | About 1 in 4 primary-age children in Nigeria was out of school in 2023, about 2.4 times the world rate. |
| **Learning:** are they learning? | A Nigerian child gets about 5.0 years of real learning, less than half the 10.8 years in high-income countries. |
| **Progress:** is it improving? | The share of Nigerians with no formal education fell from 28% to 23% (2015 to 2020): real progress, but too slow to close the gap soon. |
| **Equity:** who is left behind? | Girls trailed boys in primary enrolment by about 11 percentage points on average (2000 to 2010). |

![Learning gap](charts/learning_gap.png)

**The fourth finding shaped the product:** Nigeria has no national out-of-school data for 2011 to 2022, and none of the datasets go below country level. Decision-makers are working with old or missing information. DeskCompass is built to create that missing school-level evidence.

## My role: product manager

I led the product from concept to submission:

- **Scoping.** Narrowed an initial six-module concept to one focused problem: funders cannot verify school need or impact.
- **Product definition.** Wrote the product concept, the build brief for the developers (screens, real vs simulated features, sample data, design rules), and the demo story.
- **Data analysis.** Sourced external data (UNESCO via Our World in Data) to fill gaps in the provided datasets, and ran the analysis in Python.
- **Pitch.** Wrote the 12-slide pitch, the submission answers, and scripted and produced the demo video.

## Team

- **Ewere Praise Festus ([@Ewere-PF](https://github.com/Ewere-PF))**: product manager and data analysis
- **Usman Salah**: developer (prototype built with HTML, CSS and JavaScript, deployed on Netlify)
- **Koyinsola Samuel**: UI/UX designer

## Repository structure

```
analysis/      Jupyter notebook with the full data analysis
data/          CSV datasets used in the analysis
charts/        Charts used in the pitch
screenshots/   Prototype screens
```

## Running the analysis

Open the notebook in [Google Colab](https://colab.research.google.com/) or Jupyter. Outside Colab, it reads the CSV files from the `data/` folder.

## What's next

- Pilot with 20 schools in Lagos alongside an NGO or CSR partner.
- Add photo check-ins and a sustainability score (follow-ups at 30, 90 and 180 days).
- Scale to the North-West and North-East, where 73% of Nigeria's out-of-school children live.

## Sources

- **Provided datasets (10Alytics):** learning-adjusted years of school, share of population with no formal education, primary enrolment by sex.
- **External:** UNESCO Institute for Statistics, via [Our World in Data](https://ourworldindata.org/grapher/children-not-in-school); [UNICEF Nigeria](https://www.unicef.org/nigeria/stories/unicef-nigeria-and-federal-government-nigeria-reaffirm-commitments-children).
