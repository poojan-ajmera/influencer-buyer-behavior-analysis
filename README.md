# Influencer Buyer Behavior Analysis

This project analyzes how influencer marketing content shapes consumer buying behavior, with a focus on impulse-driven versus intent-driven purchases.

Using a public survey dataset on influencer marketing, the project explores how influencer trust, content format, platform exposure, and product category relate to consumer purchase behavior.

## Project Objective

The goal of this project was to understand whether influencer content encourages impulse purchases or more researched, intent-driven buying decisions.

Key questions explored:

- Are consumers more likely to make impulse purchases after engaging with influencer content?
- Does influencer trust affect buying behavior?
- Are spontaneous content formats more connected to impulse buying?
- Are structured content formats more connected to intent-driven purchases?
- Do product categories influence whether consumers buy impulsively or intentionally?

## Data Source

The project uses the public Impact of Marketing Influencers Dataset from FigShare.

The original dataset includes survey responses related to:

- Consumer demographics
- Social media platform usage
- Influencer trust and credibility
- Product discovery behavior
- Purchase likelihood
- Impulse purchase tendency

Large duplicate or intermediate files are not included. This repository keeps the original public dataset and the processed datasets used for analysis.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook
- Excel

## Repository Contents

- `data/raw/` contains the original public dataset.
- `data/processed/` contains cleaned and feature-engineered datasets.
- `notebooks/` contains the main analysis notebook.
- `reports/` contains the final project report.

## Methodology

The analysis included:

- Data cleaning and preprocessing
- Feature engineering for buyer type, content type, and product type
- Exploratory data analysis
- Correlation analysis
- Logistic regression
- KMeans clustering
- Consumer segmentation
- Managerial recommendations

## Key Findings

- Most consumers in the analysis were intent-driven, but impulse buyers still represented a meaningful segment.
- Structured content was more associated with intent-driven purchases.
- Instagram showed stronger purchase likelihood among impulse buyers.
- Trust in influencers was a statistically significant predictor of impulse buying behavior.
- Content type and product type alone were less predictive after controlling for trust.
- KMeans clustering identified three consumer segments based on trust, platform usage, and buying behavior.

## Model-Based Analysis

A logistic regression model was used to predict buyer type.

Key result:

- Trust in influencers was statistically significant.
- Model accuracy was approximately 77%.

KMeans clustering was also used to segment consumers into three groups:

- Trustful, purchase-prone users
- Skeptical, less engaged users
- Rational users with moderate engagement and trust

## Managerial Implications

The findings suggest that brands should focus on building influencer trust rather than relying only on content format.

Recommended strategies include:

- Use Instagram and TikTok for impulse-oriented products such as fashion, beauty, and food.
- Use YouTube and structured content for higher-involvement products such as electronics.
- Build long-term influencer partnerships to improve credibility.
- Segment campaigns based on consumer trust and purchase behavior.
- Use emotional, time-sensitive promotions for impulse-prone buyers.
- Use rational, information-rich messaging for intent-driven buyers.

## Presentation

Prezi presentation: https://prezi.com/view/JzJGiboSY9gwuF2oPmR7/

## How to Use This Repository

1. Open the notebook in the `notebooks/` folder.
2. Review the processed datasets in `data/processed/`.
3. Read the final report in the `reports/` folder.
4. Use the README for a quick overview of the project story and findings.

## Future Improvements

- Add more advanced classification models.
- Improve segmentation with additional behavioral variables.
- Compare influencer platforms more deeply.
- Build an interactive dashboard for campaign strategy recommendations.
- Validate findings with a larger and more recent survey sample.
