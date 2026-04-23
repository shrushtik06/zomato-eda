\# 🍽️ Zomato Bangalore Restaurant Analysis



\## Overview

Exploratory Data Analysis on 51,717 Zomato restaurant listings from Bangalore.

This project uncovers insights about ratings, cuisines, locations, and pricing

to understand what makes a successful restaurant in Bangalore.



\## Key Findings

1\. \*\*Rating Distribution\*\* — Most restaurants score between 3.5 and 4.0 stars

2\. \*\*Top Cuisines\*\* — Premium cuisines dominate the highest ratings

3\. \*\*Cost vs Rating\*\* — Higher priced restaurants tend to get better ratings

4\. \*\*Top Locations\*\* — BTM Layout has the most restaurants in Bangalore

5\. \*\*Online Orders\*\* — Restaurants without online ordering rate higher, suggesting premium restaurants avoid delivery platforms

6\. \*\*Restaurant Type\*\* — Pubs and Cafes are the highest rated restaurant types in Bangalore



\## Project Structure



zomato-eda/

├── data/                  <- raw dataset (not pushed to GitHub)

├── notebooks/

│   └── zomato\_eda.ipynb   <- main analysis notebook

├── outputs/               <- saved charts

│   ├── rating\_distribution.png

│   ├── top\_cuisines.png

│   ├── cost\_vs\_rating.png

│   ├── top\_locations.png

│   ├── online\_order\_vs\_rating.png

│   └── rest\_type\_ratings.png

├── README.md

├── requirements.txt

└── .gitignore



\## Charts

\### Rating Distribution

!\[Rating Distribution](outputs/rating\_distribution.png)



\### Top Cuisines by Rating

!\[Top Cuisines](outputs/top\_cuisines.png)



\### Cost vs Rating

!\[Cost vs Rating](outputs/cost\_vs\_rating.png)



\### Top Locations

!\[Top Locations](outputs/top\_locations.png)



\### Online Orders vs Rating

!\[Online Orders](outputs/online\_order\_vs\_rating.png)



\### Restaurant Type vs Rating

!\[Restaurant Type](outputs/rest\_type\_ratings.png)



\## Tools Used

| Tool | Purpose |

|------|---------|

| Python 3 | Core programming language |

| Pandas | Data cleaning and manipulation |

| NumPy | Numerical operations |

| Matplotlib | Data visualization |

| Seaborn | Statistical visualizations |

| Missingno | Missing value analysis |

| Jupyter Notebook | Interactive development |



\## Dataset

\- \*\*Source:\*\* \[Zomato Bangalore Restaurants - Kaggle](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)

\- \*\*Rows:\*\* 51,717 restaurants

\- \*\*Columns:\*\* 17 features

\- \*\*Clean dataset:\*\* 41,665 restaurants after cleaning



\## How to Run

1\. Clone the repository

```bash

git clone https://github.com/shrushtik06/zomato-eda.git

cd zomato-eda

```

2\. Install dependencies

```bash

pip install -r requirements.txt

```

3\. Download the dataset from Kaggle and place it in the `data/` folder

4\. Open Jupyter Notebook

```bash

jupyter notebook

```

5\. Open `notebooks/zomato\_eda.ipynb` and run all cells



\## Author

\*\*Shrushtik\*\*

\- GitHub: \[@shrushtik06](https://github.com/shrushtik06)

