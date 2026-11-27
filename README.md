# Oil Market Analysis

An exploratory data analysis project evaluating the consequences of the US-Iran conflict on Brent crude oil prices, with both market volatility and price fluctuations.

## Table of contents
* [General info](#general-info)
* [Technologies](#technologies)
* [Files in Repository](#files-in-repository)
* [Setup & Usage](#setup--usage)
* [Visualizations](#visualizations)

## General info
This repository contains quantitative analysis of Brent crude oil market dynamics. The project processes historical price datasets to analyze trends, assess structural shifts, and visualize price movements.

## Technologies
Project is created with:
* Python version: 3.x
* Pandas / NumPy for data manipulation
* Matplotlib / Seaborn for data visualization
* Jupyter Notebook

## Files in Repository
* `Oil_Prices.ipynb` - Main notebook containing data cleaning, analysis, and visualization code
* `5Y_Oil_Prices.csv` - Historical 5-year Brent crude oil price dataset
* `Oil.csv` - Additional historical market data

## Setup & Usage
To run this project locally, ensure you have Jupyter and Pandas installed, then open the notebook

## Visualizations

![Brent crude over five years, with the 2022 and 2026 shocks shaded](figures/brent_5y_comparison.png)

*The 2026 spike was far larger than 2022's (+94% vs +34% above the pre-shock price), yet Brent was back at its pre-conflict level within four months; after the 2022 invasion it took about six months to settle sustainably below its pre-invasion price.*

![Pre-conflict trend in Brent alongside UBS's June 2026 forecast](figures/brent_trend_ubs_forecast.png)

*A linear fit over Oct 2022 – Feb 2026 shows Brent falling about $6.6/bbl a year (R² = 0.57). UBS's June 2026 forecast sits well above that trend through mid-2027 (around $80–85 against a trend value near $57), implying UBS expects prices to stay elevated.*
