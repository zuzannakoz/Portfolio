# Attention Detection: PCA and Cluster Analysis

## Goal
To identify groups of similar observations in data on students' attention
during online learning, and describe what distinguishes them.

## Data
Hossen, M. K., & Uddin, M. S. *Students Attention Detection Dataset*.
Mendeley Data, V2. https://data.mendeley.com/datasets/smzggbnkd2/2

Changes made: rows with missing values and selected columns were removed,
variables were recoded and normalised, and principal components were added.

## Methods
- Principal component analysis (three components retained)
- Zero unitarisation (min-max scaling to 0–1) before clustering,
  for easier interpretation
- Choosing the number of clusters (elbow, silhouette, gap statistic, NbClust)
- Hierarchical clustering (Ward) and k-means
- Decision trees to explain the hierarchical cluster assignments

## Principal components
| Component | Interpretation |
|---|---|
| PCA1 | Face size |
| PCA2 | Horizontal face position and rotation |
| PCA3 | Vertical face position and rotation around the x-axis |

## Results
Four clusters were identified:

| Cluster | Profile |
|---|---|
| Present but absent | Poorly detected face, very poor head pose and low PCA values, but no phone use and hands visible |
| Engaged | Both hands visible and all other indicators as expected |
| Openly distracted | Phone always detected, few hands visible and rather poor head pose |
| Masters of appearances | Similar to the engaged group, but differ on PCA3 and have no hands visible |

The PCA3 pattern was interpreted as the face turning down and to the right.
In a mostly right-handed population, this **may** suggest glancing at a
phone or notes. This is a hypothesis: the data do not show what the
student was looking at. It is especially interesting for the "masters of
appearances", whose hands are also out of frame.

## How to run
1. Put the data file in the same folder as `attention_detection.Rmd`.
2. In `read_excel`, replace the full path with the file name only.
3. Open the file in RStudio and click **Run All**.

## Tools
R, R Markdown, dplyr, ggplot2, factoextra, NbClust, rpart, visNetwork
