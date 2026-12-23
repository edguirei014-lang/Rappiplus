# Rappiplus to support data-driven business decisions. – Sprint 12

This repository contains the analysis carried out during Sprint 12

## Objective

The objective of this project is to evaluate the performance of the RappiPlus service in order to support data-driven business decisions.

## Datasets Used

1.-`rappiplus_orders_raw.csv` order information, pricing, discounts and revenue

2.-`rappiplus_catalog.csv` product costs, categories, and suppliers

3.-`rappiplus_marketing_spend.csv` marketing investment by channel and country

4.-`experiment_checkout_ui.csv` results of an A/B test at checkout

### 1. Review and validate data quality

The dataset was loading with `pandas`, and the structure of the file was reviewed using:

- `.head()`
- `.describe()`
- `.info()`

This helped identify columns, data types, number of records, and potential initial issues.

Detele rows in blank,nulls, outliners and duplicated

Normalize text and formatting

create new `clean` vertions for orders, catalog and marketing

### 2. Analyze whether the business is profitable

Load clean data

join orders and catalog

Review profit, average ticket size, most sell product

Creation of graphics

### 3. Understanding where users drop off

Create a connection to the dataset with sql

Create a drop-off percentage table

### 4. Evaluate whether users return

Creation of a weekly retention table and heatmap

### 5. Validate whether the changes have an impact (statistical test)

Analyze the `experiment_checkout_ui.csv` dataset to identify the primary metric: conversion.

perform a Z-test in order  to validate.

### 6. Dashboard in power bi

## Overview ejecutivo

This tab includes labels with data such as: 
*total revenue 
*average ticket size
*total commission
*marketing spent
*Order quantity
*Profit

Graffic profit and category product

A line chart of total revenue YTD for month

A line chart of profit by month-year.

Filters for country and year also buttons for `Drill Trough`

## Detalle o Drill Trough


Filters for moth, country, device and product category also buttons for `OVerview ejecutivo`

And a Data table

## 📂 Repository Contents

- `notebooks/S12 Estudiante_Proyecto_Final_Rappiplus.ipynb`
  → Main notebook with data cleaning, EDA, distributions, outliers, and conclusions.

## ▶ How to Open the Notebook on GitHub

1. Open the `.ipynb` file on GitHub
2. Click **Open in Colab**

## 📘 How to Reproduce the Analysis

1. Open `S12 Estudiante_Proyecto_Final_Rappiplus.ipynb`
2. Run the cells in order
3. The notebook automatically loads the dataset from `/data/` or from a public link (as applicable)

## 📘 Download the pbix

1. Download the `.pbix` file `Proyecto_final_Rappiplus.pbix`  from GitHub
2.  **Open in Power BI**

## 🧠 Analysis Goals
Evaluate the performance of the RappiPlus service in order to support data-driven business decisions.
