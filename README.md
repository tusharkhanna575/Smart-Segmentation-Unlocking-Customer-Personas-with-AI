# Customer groups that hold up under questioning

K-means always returns groups, even from noise. This project divides 200 mall customers and then tries to prove the groups are real.

![The five customer groups by income and spending](assets/result.png)

## Results

- Five groups. Silhouette, BIC and stability agree. The gap statistic peaks at nine but levels off from five
- Silhouette of 0.55, against 0.40 for pure noise
- The groups come back almost unchanged when customers are resampled (0.97 out of 1)
- 35 customers earn a lot and spend little: the group most worth asking about

## What is inside

- K-means written by hand and matched to scikit-learn
- Noise test and stability test
- A function that places new customers and says how clear the choice is

## Run it

```bash
git clone https://github.com/tusharkhanna575/Smart-Segmentation-Unlocking-Customer-Personas-with-AI.git
cd Smart-Segmentation-Unlocking-Customer-Personas-with-AI
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `Mall_Customers.csv` | Data |
| `customers_with_groups.csv` | Customers with their group |

## Data

Mall Customers practice dataset, 200 rows (included).

## Limits

A tidy practice dataset of unclear origin. Real customers are messier.

---

Day 5 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
