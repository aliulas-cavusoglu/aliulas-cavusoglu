## Ali Ulas Cavusoglu

**Data Science · Machine Learning · Analytics** | MSc Data Science & AI Strategy, emlyon business school, Paris

I build data projects end to end: cleaning raw data, modeling, testing results against baselines, and writing up what the results do and do not show. My hands-on work covers deep learning for computer vision in PyTorch, statistical modeling in Python, and SQL analytics on a data-warehouse model. Open to data science and machine learning opportunities.

[LinkedIn](https://www.linkedin.com/in/ali-ulas-cavusoglu/)

### Selected projects

**[Autonomous driving: steering angle prediction](https://github.com/aliulas-cavusoglu/autonomous-driving-steering-prediction)** · PyTorch, computer vision
- Trained CNNs on 64k car-camera frames (center, left and right cameras) on GPU with mixed precision; benchmarked PilotNet against ResNet18 transfer learning.
- Ran 10 controlled experiments (head design, partial fine-tuning, hyperparameter sweep, test-time augmentation, ensembling). Best model: test RMSE 0.255 vs. 0.289 for the baseline.
- Diagnosed why validation gains did not carry over to test (camera-sampling strategy, right-biased test predictions) and quantified under-steering on sharp turns.

**[Perceived employability of senior executives](https://github.com/aliulas-cavusoglu/senior-executive-employability)** · Python, statistical modeling
- Cleaned and analyzed survey data from 457 senior executives in France across 12 employability dimensions.
- Linear regression explains 45% of the variance in professional self-efficacy (R² = 0.448). Benchmarked a logistic classifier against a majority-class baseline and showed that its 85.9% accuracy adds no predictive value.
- Delivered a reproducible notebook and an 11-page written report.

**[SQL business analytics: time series, performance & segmentation](https://github.com/aliulas-cavusoglu/sql-time-series-business-analysis)** · PostgreSQL
- Trend, seasonality, cumulative, year-over-year and part-to-whole analysis on a bronze / silver / gold data warehouse.
- Segmented customers (VIP / regular / new) and products by performance; built two reusable reporting views with KPIs such as average order value, recency and monthly revenue.

### Skills

- **Programming & data:** Python (pandas, NumPy, Matplotlib, seaborn), SQL (PostgreSQL: window functions, CTEs, views)
- **Machine learning & statistics:** PyTorch, torchvision, scikit-learn, statsmodels, SciPy · CNNs, transfer learning, linear and logistic regression, model evaluation against baselines
- **Tools:** Jupyter, Git & GitHub, Kaggle (GPU), pgAdmin
