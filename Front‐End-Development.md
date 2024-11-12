# Overview
The DSops Building GHG Emission Calculator’s front-end is developed using **Python** and **Streamlit** to create an interactive, accessible, and visually engaging web application. The web application consists of three main components:

1. Main Page: Provides an introduction to the app, explaining its purpose and functionality.
1. Data Gathering Page: Allows users to upload data files or input information required for estimating emissions.
1. Result Output Page: Displays the estimation results and provides visualizations, comparisons, and downloadable reports.

# Front-End Components
## 1. Main 
## 1. Home Page 
The main page serves as the welcoming screen of the DSops Building GHG Emission Calculator. It introduces the app's purpose and provides a quick overview of its functionality. This page is designed with images and custom CSS styling to create a easy-to-understand interface, setting the tone for the app. Users can learn about the purpose of the app and the types of emissions that will be calculated.
## 2. User Input Page 
The data gathering page is where users upload data files or enter relevant building and commute details. This page includes a file uploader for CSV files that contain information such as building name, air conditioning usage, gas consumption, cold water usage, commuting emissions, and renewable energy use.
* File Validation: The app checks whether the uploaded CSV file contains the required columns (BuildingName, AC, GAS, COLDING, COMMUTE, and RENEWABLE). If these columns are missing, the app prompts the user with an error message, ensuring data integrity.
* Sidebar Selection: A sidebar component allows users to select a specific building for which they want to analyze GHG emissions.
## 3. Transportation Input Page 
## 4. Result Output Page
The result output page displays the results of the GHG emission estimation and provides additional visualizations and comparison insights:
* GHG Emission Overview: Displays key metrics for the selected building, highlighting the highest emission factor to help users identify significant areas of improvement.
* Top 5 Closest Companies: Uses Euclidean distance calculations to identify and list companies with similar GHG profiles, enabling comparative analysis.
* Visualization with Altair: A stacked bar chart created with Altair visualizes the GHG emissions across different factors (AC, gas, cold water, commuting, and renewable energy use) for the selected company and similar companies.
* PDF Report Generation: Users can generate and download a PDF report summarizing the selected company's emissions data and providing comparison information. This report generation feature utilizes ReportLab to create a downloadable, print-friendly document.
 
# Front-End Technologies and Libraries
The app’s front-end utilizes several key libraries and tools to deliver a smooth, engaging experience:

* Streamlit: The primary framework for building the interactive web application. Streamlit components such as file_uploader, markdown, and sidebar facilitate user interaction and input.
* Pandas: Used for handling and processing uploaded CSV data.
* Altair: A declarative statistical visualization library to create bar charts and other graphical elements.
* NumPy: Assists with numerical calculations, particularly in calculating Euclidean distances for comparative analysis.
* ReportLab: A powerful library for generating PDF reports, enabling users to download a summary of their results.