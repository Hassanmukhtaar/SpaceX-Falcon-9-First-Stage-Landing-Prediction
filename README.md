# SpaceX Falcon 9 First Stage Landing Prediction

## Overview
SpaceX advertises Falcon 9 launches at about $62 million, while other providers
charge $165 million or more. Most of the savings come from reusing the first
stage. This project predicts whether the first stage will land successfully,
which helps estimate the cost of a launch.

## Project Workflow
1. **Data collection**: SpaceX REST API and web scraping of Falcon 9 launch records from Wikipedia
2. **Data wrangling**: handled missing values and created the `Class` label (1 = landed, 0 = did not land)
3. **EDA with SQL**: queries on launch sites, payload mass, and outcomes
4. **EDA with visualization**: Matplotlib and Seaborn charts
5. **Interactive map**: Folium map of launch sites, outcomes, and distances to coastline, railway, highway, and city
6. **Dashboard**: Plotly Dash app with site dropdown, payload slider, pie chart, and scatter plot
7. **Predictive analysis**: Logistic Regression, SVM, Decision Tree, and KNN tuned with `GridSearchCV` (cv = 10)

## Results
- Launch success rates improve over time and vary by site and payload range
- Launch sites are close to the coastline and far from cities
- Best model: SVM with 83.33% accuracy on the test set

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Folium, Plotly Dash, SQL

## Repository Structure
| File | Description |
|------|-------------|
| `01_data_collection_api.ipynb` | Data collection using the SpaceX API |
| `02_data_collection_webscraping.ipynb` | Web scraping Falcon 9 launch records |
| `03_data_wrangling.ipynb` | Cleaning and creating the landing label |
| `04_eda_sql.ipynb` | EDA with SQL |
| `05_eda_visualization.ipynb` | EDA with visualization |
| `06_folium_launch_sites.ipynb` | Interactive map |
| `spacex_dash_app.py` | Plotly Dash dashboard |
| `07_machine_learning_prediction.ipynb` | Classification models |
| `SpaceX_Capstone_Presentation.pdf` | Final presentation |

## Author
Hassan Mukhtar
