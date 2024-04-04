Welcome to the pyspark-credit-card-data wiki!

# Fake Credit Card Historical Data Generator

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#Structure)
- [Usage](#usage)
- [Output](#Output)

## Overview

The Fake Credit Card Historical Data Generator is a Python script designed to create historical data for credit cards. It utilizes PySpark for distributed data processing and Faker for generating realistic synthetic data. The script generates static user and credit card data, along with monthly transaction data for a specified number of years.

One of the key features of the Fake Credit Card Historical Data Generator is its utilization of PySpark for distributed data processing. PySpark enables efficient processing of large datasets across a cluster of machines, making it suitable for generating extensive historical data. By leveraging PySpark, the script can scale seamlessly to handle massive volumes of synthetic data generation tasks.

## Prerequisites
Before using the script, make sure you have the following installed:
- Apache Spark
- Python 3
- Faker

## Structure
<img width="471" alt="Screenshot 2024-01-18 at 10 32 39 AM" src="https://github.com/DataFoundryHub/pyspark-credit-card-data/assets/30507087/3e970d24-85ba-42b8-acf8-40f3af9e99d6">

## Output
#Understanding the Generated Data
The script generates both static user information and credit card data, along with monthly transaction records. The data includes various attributes such as user IDs, names, addresses, credit card numbers, transaction amounts, and timestamps. These attributes are randomized yet adhere to realistic patterns, thanks to the Faker library.

<img width="703" alt="Screenshot 2024-01-18 at 10 40 13 AM" src="https://github.com/DataFoundryHub/pyspark-credit-card-data/assets/30507087/f568acb7-d48c-4a8f-b3f2-ab7f3bc96fbc">

<img width="703" alt="Screenshot 2024-01-18 at 10 40 59 AM" src="https://github.com/DataFoundryHub/pyspark-credit-card-data/assets/30507087/a1367d4e-f4f5-4d2e-bb3d-5e5849d59d3b">

<img width="703" alt="Screenshot 2024-01-18 at 10 41 37 AM" src="https://github.com/DataFoundryHub/pyspark-credit-card-data/assets/30507087/b47f289f-3e02-4b54-8a9f-fc1f58335b5d">
