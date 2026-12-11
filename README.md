# Beauty & Product Reviews — CSCI322 Data Analysis Final Project (Idea 13)

**Team:** Jomana Amr, Fatma Nagy, Ahmed Salem, Mohammed Ziyad, Ahmed Alsayed, Ouda Mahmoud

## Research questions
1. **Q1:** Do high-end skincare products receive more polarized reviews than budget brands?
2. **Q2:** Is there a link between product price and average rating for cosmetics on e-commerce sites?

## Results
- **Q1: No.** High-end skincare is not more polarized than budget skincare; its ratings are slightly *less* spread out (r = −0.095, p = 0.04, very small effect).
- **Q2: Very weak positive link.** r = 0.06 (p = 0.007); +100 USD ≈ +0.05 stars; price explains less than 1% of the differences in ratings.

## Data
| Source | Link |
|---|---|
| Sephora Products and Skincare Reviews (Nady Inky, Kaggle) | https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews |
| Amazon Reviews 2023 — All_Beauty (McAuley Lab, UC San Diego) | https://amazon-reviews-2023.github.io |

Final dataset: **2,001 products** (stratified random sample) and **416,394 individual skincare ratings**.

## Files
| File | Content |
|---|---|
| `CSCI322_Project13.ipynb` | the full analysis notebook |
| `CSCI322_Project13.html` | the same notebook, viewable in any browser |
| `screenshots/` | charts used in the presentation and report |
| `data/` | processed data (sample, clean data, Q1 reviews) |

## How to run
1. Download the raw data from the two links above and place it in:
   - `data/raw/sephora/` → `product_info.csv` + the 5 `reviews_*.csv` files
   - `data/raw/amazon/` → `meta_All_Beauty.jsonl.gz` + `All_Beauty.jsonl.gz`
2. Open Anaconda Prompt in the project folder → `jupyter notebook` → open the notebook → **Run All Cells**.

**Libraries:** pandas, numpy, matplotlib, seaborn, requests, beautifulsoup4, scipy
