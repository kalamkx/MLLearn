# ExtraaLearn Lead Conversion Model

## Purpose

This notebook builds a tool to help ExtraaLearn decide which interested people, or leads, may be more likely to become paying customers. The business goal is to help the team prioritize follow-up when there are more leads than the team can contact with equal effort.

The model learns from past lead records. It looks for patterns in a lead's profile and interactions with ExtraaLearn, then predicts the lead's recorded conversion status.

## How the notebook works

1. It loads historical lead records from `ExtraaLearn.csv`.
2. It reviews the data for missing values, duplicates, unusual values, and patterns in lead behavior.
3. It separates the historical records into a training group and a test group. The test group is held back to check how well the model performs on records it did not learn from.
4. It compares several prediction approaches, including decision trees and groups of decision trees. It also tests adjusted versions of some approaches.
5. It measures accuracy, precision, recall, and F1 score. The notebook emphasizes **recall**: finding as many leads who really convert as possible. This reflects the business assumption that missing a future customer is more costly than spending some time on a lead who does not convert.
6. It saves the model selected in `model_config.json`, including its data-preparation steps, as `backend_files/edtech_forcast.joblib`. The default selection is tuned bagging.
7. It includes example code for a Flask API and a Streamlit screen so another application can submit lead details and receive a prediction.

In plain terms, the model looks at examples from the past, learns patterns associated with conversion, and applies those patterns to a new lead.

## Choosing a model

Change the `model` value in `model_config.json` to choose which trained model is saved for the API:

| Configuration value | Model |
| --- | --- |
| `decision_tree` | Decision Tree |
| `tuned_decision_tree` | Decision Tree with adjusted settings |
| `bagging` | Bagging Classifier |
| `tuned_bagging` | Bagging Classifier with adjusted settings |

The notebook trains and evaluates these candidates, then saves the configured choice to the same model file the API already loads. If running in Colab, put a copy of `model_config.json` beside `ExtraaLearn.csv` in the Google Drive folder used by the notebook. After changing the choice, rerun the notebook through the model-saving step and redeploy or restart the API to use the new model.

## Information used

The prediction uses lead information such as age, occupation, how the person first contacted ExtraaLearn, profile completion, website visits and time spent, recent activity, and marketing or referral channels. The API example expects these fields:

`age`, `current_occupation`, `first_interaction`, `profile_completed`, `website_visits`, `time_spent_on_website`, `page_views_per_visit`, `last_activity`, `print_media_type1`, `print_media_type2`, `digital_media`, `educational_channels`, and `referral`.

The outcome being predicted is the historical `status` field. The unique lead ID is not a behavior signal and is excluded from the model inputs.

## How to use the prediction

The API example returns a predicted status for one lead at a time. Treat this as a **follow-up aid**, not a promise that a person will or will not buy. The notebook returns a category, not a confidence percentage or a ranked probability.

A practical use is to include predicted likely-to-convert leads in a sales or advising follow-up queue, then let staff apply their context and judgment. Because the model favors recall, it may also flag some leads who ultimately do not convert; those cases can create extra outreach work.

## What the results can and cannot tell you

- The test results estimate performance on a held-out portion of this particular historical dataset. They do not guarantee future results.
- The data should reflect the leads and marketing process where the model will be used. Changes in audience, programs, or campaigns can make predictions less reliable.
- The notebook's final “Actionable Insights and Business Recommendations” section is empty. It does not yet establish which factors drive conversion or provide validated customer profiles. Review the analysis results before making campaign or staffing decisions.
- Check the model's test-set recall alongside precision and the volume of leads flagged. The right balance depends on outreach capacity and the cost of missed conversions versus extra follow-up.

## Running and deployment notes

The notebook expects the CSV at a Google Drive path and includes Colab-specific steps. The deployment example separates a Flask API from a Streamlit interface and uses Docker and GitHub Codespaces. These are example deployment steps, not a complete production service; paths, access controls, hosting, monitoring, and the live API address must be configured and tested for the intended business environment.

**Protect credentials:** the GitHub publishing section uses a Personal Access Token. Store it in the notebook platform's secret store, never paste it into source code, and never print it. The notebook currently contains a `print(GITHUB_TOKEN)` statement in that section; remove that statement before running the cell so the secret is not displayed or saved in notebook output. Revoke and replace any token that has already been exposed.

Before using predictions in day-to-day operations, test the full workflow with representative lead records, confirm the returned status is interpreted correctly, and regularly compare predictions with actual outcomes.
