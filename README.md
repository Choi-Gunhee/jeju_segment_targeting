# Finding potential Jeju Air customers in Seoul

Which Seoul residents are becoming more interested in visiting Jeju, and where can an airline reach them? This project finds a target segment in travel survey data, then looks for similar people in a separate consumer data set.

*Data analysis project, July 2025. Notebooks and comments are in Korean.*

## Approach

1. **Prepare the survey.** 19,543 responses on how interest in 11 Korean regions has changed (5-point scale). Unknown income values were predicted with CatBoost.
2. **Find the segment.** 626 Seoul residents with growing interest in Jeju and a monthly household income under 7 million won were clustered by gender, age and income (PCA to 2 dimensions, then K-means with 4 clusters, silhouette 0.78). The chosen segment is mainly women aged 40 or older with a monthly income of 5 to 7 million won.
3. **Find similar people.** CatBoost and logistic regression learned to recognise the segment from gender, age and income, then scored 951 consumer records. Logistic regression selected 106 of them.
4. **Turn it into a plan.** Seoul commercial areas were ranked by income level, share of women and age mix to suggest places for outdoor advertising.

## Model check

| Model | Accuracy | AUC | Average precision |
| --- | --- | --- | --- |
| CatBoost | 0.961 | 0.971 | 0.420 |
| Logistic regression | 0.961 | 0.971 | 0.431 |

**How to read these numbers:**

- They were measured on the **training data**, so they are optimistic.
- The segment is rare, so high accuracy says little. Average precision is more useful, and it is moderate.
- The segment was built from the same kind of features that the models use, so a high AUC is expected.
- The simpler logistic regression did as well as CatBoost.

## What I would do next

- Measure on held-out data and tune the threshold for precision, not for a target list size.
- Check that the clusters stay stable with other cluster numbers and random seeds.
- Test the segment with a small real campaign before spending more.

## Files

| Notebook | Content |
| --- | --- |
| `1`, `2` | Data preparation and income prediction |
| `3`, `4` | Exploration and clustering |
| `5` | Ranking of Seoul commercial areas |
| `6`, `7` | Segment prediction |
| `8` | Spending patterns of the selected people |

The raw data is not included. It comes from the Korean Culture Big Data Platform and the Seoul Big Data Campus (links in the `.txt` proposal).

**Tools:** Python, pandas, scikit-learn, CatBoost, Matplotlib, Seaborn
