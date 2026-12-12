# DS220-Project2

## Overview
This project explores historical patterns among Nobel Prize laureates across prize categories, gender distribution, birth countries, repeat winners, decade trends, and shared prizes. The analysis can help researchers and educators understand long-term equity and representation trends in prestigious global academic recognition, including disparities in gender and geographic representation.

## Dataset
- Source: Public Nobel Prize dataset (`nobel.csv`) loaded via pandas from GitHub.
- Preprocessing: Converted birth dates, calculated age at award (`win_age`), removed records with missing key fields or negative winning age, and standardized category labels.
- Limitation: This dataset contains only award winners, not nominees, so results cannot fully represent the pool of eligible researchers.

## Key Questions Addressed
1. Total valid Nobel laureate records after cleaning.
2. Winner counts by Nobel prize category.
3. Gender distribution of laureates.
4. Top 10 birth countries of laureates.
5. Individuals who won more than one Nobel Prize.
6. Laureate count trends by decade.
7. Percentage of female winners by category.
8. Changes in the proportion of female laureates over decades.
9. Shared prizes (>1 laureate in a prize year and category) and average laureates per prize across categories.

## How to View
Open the Jupyter Notebook (`.ipynb`) or rendered HTML report in this repository to view the code, outputs, and visualizations.
