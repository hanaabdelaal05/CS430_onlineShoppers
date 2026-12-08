CS 430 Final Project: Which Online Shopping Sessions End in a Purchase?

Dataset: UCI Online Shoppers Purchasing Intention (Sakar et al., 2019, CC BY 4.0), included as online_shoppers_intention.csv.

Research question: Can an online store predict whether a browsing session will end in a purchase from visitor behavior, and how much of that predictability disappears when PageValues is removed?

Files
CS430_Final_Project_Online_Shoppers.ipynb: full analysis (EDA, cleaning log, pipeline, models, tuning, interpretation). Runs top to bottom in about 4 minutes.
online_shoppers_intention.csv: data.
report
PowerPoint presentation
How to run

pip install pandas scikit-learn matplotlib seaborn jupyter, then open the notebook and run all cells. random_state = 42 is used throughout.

Headline result

Tuned Random Forest: ROC-AUC 0.93 with PageValues, 0.79 without; F1 0.67 vs 0.44. Almost all of the skill comes from PageValues.

Use of AI

I used Claude (Anthropic) to help plan the analysis and write the first version of the code and text. I reviewed and ran the notebook and I can explain every step.
