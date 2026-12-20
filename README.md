# Investing in a Perfume Inspired by Cambodian Flowers

**Name:** Chhon Kimleng  
**ID:** 16023

This project uses a smell test and survey to find out which flower scent young people in Cambodia like most, and to check if a perfume made from that scent can make a profit.

> **Note:** The survey data and costs in this repository are sample data I made up to show how the analysis works. They are not real survey results. To use real data, replace `data/survey_raw.csv` and run `analysis.py` again.

## Demo Link

Coming soon.

## Table of Contents

- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Screenshots of Visualizations/Results](#screenshots-of-visualizationsresults)
- [Technologies](#technologies)
- [Setup](#setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding

A new perfume brand wants to sell a scent that feels Cambodian and that young people will want to buy. Before spending money, the brand needs to know which scent is the most popular and whether the shop can earn a profit.

Questions:

- Which flower scent do people aged 18 to 30 like the most?
- Which flower scent can represent Cambodia as a perfume?
- Can the shop earn a profit after paying rent, staff, and ingredients?

The people who benefit are the business owner, who decides whether to invest, and young customers, who get a scent they like.

## Data Understanding

I plan to run a smell test and survey with 100 people aged 18 to 30. Each person smells four flower samples (Romduol, Jasmine, Lotus, Frangipani) and gives each one a rating from 1 to 5. I also estimate the cost of rent, staff, and ingredients by checking social media and asking suppliers.

| Field | Description |
| :--- | :--- |
| `respondent_id` | ID of each person |
| `age` | Age of the person (18 to 30) |
| `Romduol`, `Jasmine`, `Lotus`, `Frangipani` | Rating of each scent, from 1 to 5 |
| `favorite` | The scent the person rated highest |

Checks I made on the raw data:

- Are all ratings and budgets filled in?
- Are there duplicate answers?
- Are the supplier prices affordable?

The raw sample file had 103 rows, with 3 duplicate rows and 2 missing Jasmine ratings. After cleaning, 100 rows are left.

## Screenshots of Visualizations/Results

### 1. Average rating by scent

![Average rating by scent](images/average_rating.png)

Romduol has the highest average rating (4.05), followed by Jasmine (3.63), Lotus (3.27), and Frangipani (2.95).

### 2. Favorite scent votes

![Favorite scent votes](images/favorite_votes.png)

72 of 100 people chose Romduol as their favorite. Jasmine got 22 votes, and Lotus and Frangipani got 3 each.

### 3. Monthly cost breakdown

![Monthly cost breakdown](images/cost_breakdown.png)

If the shop sells 150 bottles a month, the total cost is $1,625. Ingredients are the biggest cost ($600), then staff ($500), rent ($300), and packaging ($225).

### 4. Break-even point

![Break-even point](images/break_even.png)

The shop needs to sell 85 bottles a month to cover its costs. At 150 bottles a month, the profit is about $625.

### Assumptions

| Item | Value |
| :--- | :--- |
| Rent | $300 per month |
| Staff (2 people) | $500 per month |
| Ingredients | $4.00 per bottle |
| Bottle and packaging | $1.50 per bottle |
| Selling price | $15.00 per bottle |
| Profit per bottle | $9.50 |

## Technologies

- Python (pandas, numpy) to clean and analyze the data
- matplotlib to make the charts
- Markdown, Git, and GitHub for documentation

## Setup

This repository has the README, the data files, the charts, and the Python script.

```bash
# Clone the repository
git clone https://github.com/kimlengchhon/PA_HW_01.git

# Go into the project folder
cd PA_HW_01

# Install the libraries and run the analysis
pip install pandas numpy matplotlib
python analysis.py
```

The script saves the cleaned data in `data/survey_clean.csv` and the charts in `images/`.

## Approach

This project follows the six steps of the Data Analysis Lifecycle.

1. **Asking the Question**
   Which flower scent would young people like, and which scent can represent Cambodia as a perfume?
2. **Getting the Data**
   Do a smell test and survey with 100 people aged 18 to 30. Each person rates the samples from 1 to 5. Estimate the cost of rent, staff, and ingredients from social media and suppliers.
3. **Investigating the Data**
   Check that the data is complete, that ratings and budgets are filled in, and that supplier prices are affordable.
4. **Preparing the Data**
   Remove duplicate answers, fix errors and missing values, and use one currency (USD).
5. **Analyzing the Data**
   Compare the scents to see which one people like more, calculate the total cost, and check if the shop can earn a profit.
6. **Presenting the Results**
   Romduol is more popular than Jasmine and has a higher rating. It is also Cambodia's national flower, so it is a good choice for this perfume. With a profit of $9.50 per bottle, the shop breaks even at 85 bottles a month, so I think the idea is worth investing in.

The main limits are the small sample of 100 people and the cost numbers, which are only estimates.

## Status

The analysis is finished using sample data. The next step is to collect real survey answers and supplier prices, then run `analysis.py` again to update the charts.

## Credits

Chhon Kimleng (ID: 16023). Course material: Data Analysis Lifecycle.
