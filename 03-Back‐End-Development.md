# Overview

The DSops Building GHG Emission Calculator’s back-end is responsible for processing data inputs, running calculations based on the emission factor method, and applying machine learning models to estimate missing activity data. This calculation layer is critical to providing accurate estimates for various GHG emission sources, including electricity usage, water consumption, and commuting emissions. The back end is implemented primarily with Python and makes extensive use of machine learning to enhance estimation accuracy.

The following sections break down each aspect of the calculation, with a focus on the electricity usage estimation process.

***

# Benchmark

For the estimated data, we calculated the daily energy and water consumption for hotels, retail buildings, office buildings, and mixed-use buildings based on known data and appropriate formulas, considering factors such as the number of people, total building area, and for hotels, additional factors like the number of rooms and occupancy rate. Below are the estimation methods and calculation formulas for each building type.

## Energy Consumption Estimation

1. **Hotel Total Energy Consumption**  
   The energy consumption of a hotel includes energy for individual rooms, public areas, and dining areas. Considering the occupancy rate, the formula is as follows:  
   Total Energy Consumption = (Energy per Room × Number of Rooms + Energy per Public Area × Public Area + Energy per Dining Area × Dining Area) × Occupancy Rate

2. **Retail Total Energy Consumption**  
   The energy consumption of retail buildings mainly comes from lighting, air conditioning, and other equipment. The formula is as follows:  
   Total Energy Consumption = (Lighting Energy + Air Conditioning Energy + Other Equipment Energy) × Building Area

3. **Office Total Energy Consumption**  
   The energy consumption of office buildings comes from lighting, air conditioning, and other equipment. The formula is as follows:  
   Total Energy Consumption = (Lighting Energy + Air Conditioning Energy + Other Equipment Energy) × Building Area

4. **Mixed Development Total Energy Consumption**  
   For mixed-use buildings, the total energy consumption is calculated by multiplying the area ratio of each building type by the corresponding energy consumption for that building type, as follows:  
   Total Energy Consumption = Building Type Area Ratio × Corresponding Energy Consumption × Building Area

## Water Consumption Estimation

1. **Hotel Total Water Consumption**  
   The water consumption of hotels includes water for cleaning and for people’s use (such as cleaning facilities and bathing). The formula is as follows:  
   Total Water Consumption = Cleaning Water per Area × Building Area + (Per Capita Cleaning Facility Water + Per Capita Bathing Water) × Total People

2. **Retail Total Water Consumption**  
   The water consumption of retail buildings includes cleaning water, water for cleaning facilities, and water for dining areas. The formula is as follows:  
   Total Water Consumption = Cleaning Water per Area × Building Area + Per Capita Cleaning Facility Water × Total People + Water per Dining Area × Dining Area

3. **Office Total Water Consumption**  
   The water consumption of office buildings includes cleaning water and water for people’s use (such as cleaning facilities and drinking water). The formula is as follows:  
   Total Water Consumption = Cleaning Water per Area × Building Area + (Per Capita Cleaning Facility Water + Per Capita Drinking Water) × Total People

4. **Mixed Development Total Water Consumption**  
   For mixed-use buildings, the total water consumption is calculated similarly by using the area ratio and corresponding water consumption data for each building type:  
   Total Water Consumption = Building Type Area Ratio × Corresponding Water Consumption × Building Area

## Benchmark Data

- **Energy per Room** (15-20 m²): 11-15 kWh/day  
- **Energy per Public Area**: 0.52-0.71 kWh/day  
- **Energy per Dining Area**: 0.6-0.8 kWh/day  
- **Lighting Energy**: 0.04-0.05 kWh/day  
- **Air Conditioning Energy**: 0.27-0.37 kWh/day  
- **Other Equipment Energy**: 0.08-0.14 kWh/day  
- **Drinking Water per Capita**: 2.74-3.70 L/day  
- **Water per Dining Area**: 0.16t-0.3t/day  
- **Cleaning Water per Area**: 1-2 L/day  
- **Per Capita Cleaning Facility Water**: 6-9 L/visit  
- **Per Capita Bathing Water**: 90-120 L/visit

## Data Sources

- [Energy performance of hotel buildings in Singapore](https://www.researchgate.net/publication/222687653_A_study_on_energy_performance_of_hotel_buildings_in_Singapore)
- [Lighting and Air Conditioning in Singapore](https://www.litoelectrical.com/blog/hdb-home-lighting-guide-singapore), [What size of air conditioner do I need?](https://www.hitachiaircon.com/sg/magazine/what-size-of-air-conditioner-do-i-need)
- [International Journal of Low-Carbon Technologies](https://academic.oup.com/ijlct/article/11/1/66/2363520)
- [Harvard Health - How much water should you drink?](https://www.health.harvard.edu/staying-healthy/how-much-water-should-you-drink)
- [Lighting for office buildings in Singapore](https://www.lighting-singapore.com/articles/lighting-for-office.html), [BCA](https://www.bca.gov.sg)
- [Water KPIs for Offices](https://www.ciria.org/CIRIA/Resources/Free_publications/KPI_water_offices.aspx)
- [Sustainability and Water Consumption in Bathrooms](https://www.hansgrohe.com.sg/magazine/sustainability/water-consumption-bath-tub)

***

# Emission Factor Method

The app uses the emission factor (or emission coefficient) method, where total GHG emissions for an activity are calculated by multiplying the activity data (e.g., electricity usage) by a predefined emission factor. This method is widely recognized for its effectiveness in providing accurate GHG estimates and is supported by global standards such as the Greenhouse Gas Protocol.

## **Basic Framework**

The calculation framework includes several key components, encompassing the major sources of emissions from an office building: **Electricity**, **Natural Gas**, **Water**, **Waste**, and **Commute**. Each source is handled individually before aggregating the results into total office emissions.

- **Electricity**: The GHG emissions from electricity are calculated using the formula:  
  ```math
  \text{Electricity Emissions} = (\text{Electricity Amount} \times \text{Electricity Factor}) \times (1 - \text{Renewable Percentage})
  ```
  This accounts for the share of renewable energy used, reducing the emission footprint proportionally.

- **Natural Gas**: Natural gas emissions are estimated as:  
  ```math
  \text{Natural Gas Emissions} = \text{Natural Gas Amount} \times \text{Natural Gas Factor}
  ```

- **Water**: The emissions from water consumption are calculated by:  
  ```math
  \text{Water Emissions} = \text{Water Amount} \times \text{Water Factor}
  ```
  This considers the emissions associated with water extraction, treatment, and distribution.

- **Waste**: Waste-related emissions are summed across all waste types:  
  ```math
  \text{Waste Emissions} = \sum (\text{Certain Type Waste Amount} \times \text{Corresponding Factor})
  ```
  This approach accommodates the diverse emissions profiles of different waste materials.

- **Commute**: Employee commute emissions are calculated with:  
  ```math
  \text{Commute Emissions} = \left[ (\text{Drive Distance} \times \text{Drive Factor}) + (\text{Transit Distance} \times \text{Transit Factor}) \right] \times (1 - \text{Work Frequency})
  ```
  This formula adjusts for the reduction in commuting emissions due to remote work.

The total GHG emissions for the office building are then obtained by summing the emissions from all these sources.

---

## **Determination of Emission Factors**

The emission factors used in the calculations are carefully sourced from reliable organizations and tailored to the Singaporean context, ensuring relevance and accuracy:

- **Electricity**: 
  - Unit: kg CO₂/kWh
  - Value: 0.4168
  - Source: **Energy Market Authority (EMA)**
  - This factor reflects the average emissions from Singapore’s energy grid, accounting for the energy mix of fossil fuels and renewables.

- **Natural Gas**: 
  - Unit: kg CO₂/t
  - Value: 2,692.8
  - Source: **National Environment Agency (NEA)**
  - This represents emissions from the combustion of natural gas for energy generation.

- **Water**: 
  - Unit: kg CO₂/t
  - Value: 1.3
  - Source: Life cycle assessment of water supply in Singapore
  - The factor captures emissions from water extraction, treatment, and distribution processes.

- **Waste**:
  - Unit: kg CO₂/t
  - Value: Differing by waste type
  - Source: **Environmental Protection Agency (EPA)**
  - The emissions depend on the type of waste material (e.g., plastics, wood, ferrous metal). Factors account for processes such as production, recycling, landfill, combustion, and composting, adjusted for Singapore’s recycling rates.

- **Commute**:
  - Units:
    - Drive: 0.118 kg CO₂/km
    - Transit: 0.0431 kg CO₂/km
  - Source: **SMRT (Singapore Mass Rapid Transit)**
  - These values represent emissions per kilometer for private vehicles and public transport, based on average commuting behavior in Singapore.

---

### **1. Key Considerations**
- **Renewable Energy Adjustment**: The renewable percentage factor in the electricity emissions calculation allows users to account for the proportion of electricity sourced from renewable energy, such as solar power. This adjustment reduces emissions proportionally.
- **Work Frequency Impact**: By factoring in remote work through a “work frequency” multiplier, the model dynamically adjusts commute emissions to reflect modern work patterns, such as hybrid or fully remote setups.

---

### **2. About Waste Emissions**
The emissions from waste were determined based on detailed classifications:
- Categories include **ferrous metal**, **paper/cardboard**, **construction & demolition waste**, **plastics**, **food**, **horticultural waste**, **wood**, **textile/leather**, **glass**, and others.
- Lifecycle emissions were calculated using an **LCA (Life Cycle Assessment) approach**, combining emissions from:
  - Production
  - Recycling
  - Landfill disposal
  - Combustion
  - Composting
- Singapore’s recycling rate was incorporated to reflect local waste management practices.

---

***
## GHG Emission from Electricity Usage
### 1. Data Collection

The dataset originates from the Building and Construction Authority (BCA) in Singapore, providing insights into building energy consumption and sustainability measures. More details can be found here([BCA | bca-building-energy-benchmarking-and-disclosure](https://www1.bca.gov.sg/buildsg/sustainability/regulatory-requirements-for-existing-buildings/bca-building-energy-benchmarking-and-disclosure)). Key variables include Building Name and Address, detailing the building’s identification and location. The dataset also includes Building Type and Main Function, categorizing the purpose and structure of each building. Building Size classifies properties based on Gross Floor Area (GFA), while Year Obtained TOP/CSC specifies the year the building received its Temporary Occupation Permit or Certificate of Statutory Completion.

Environmental data points such as Green Mark Rating and Green Mark Award Year indicate the building's sustainability rating and the award year. Green Mark Version details the standard version applied, which evolves to meet higher environmental standards. Gross Floor Area (m²) quantifies the total floor area, and Percentage of Air-conditioned Floor Area (%) shows the portion of the area that is air-conditioned. Average Monthly Building Occupancy Rate (%) reflects the occupancy trends, while Number of Hotel Rooms specifies room count for hotel buildings.

Technical specifications such as Type of Air-conditioning System, Age of Chiller, and Centralised Air-conditioning Plant Efficiency (kW/RT) provide insights into the building's cooling system. The dataset also records the Year of Last Chiller Plant Audit or Health Check and the Percentage Usage of LED (%), highlighting energy efficiency measures. Installation of Solar PV (Y/N) indicates whether the building has solar panels. Finally, Energy Use Intensity (EUI) (kWh/m² per year) from 2017 to 2020 offers an annual measure of energy efficiency, with lower values indicating better performance.

### 2. Data Processing

1. Data Cleaning                                                                                                                            The data cleaning phase improved dataset reliability by addressing common issues:
* Data Type Standardization: Ensured numerical fields (e.g., Gross Floor Area) were in a consistent format to facilitate accurate computation.
2. Standardization
To create comparable metrics, standardization was applied:
* Unit Conversion: Converted Gross Floor Area from square meters to square feet to match analysis needs.
3. Feature Engineering
Feature engineering introduced additional metrics to enhance the analysis:
* Building Type Encoding: Building Type was mapped to numerical categories, enabling easier processing by the machine learning model.
Total Energy Consumption Calculation: Derived by multiplying 2020EUI by SQFT, giving an estimate of the building's total energy usage, crucial for predictive modeling.


### 3. Model Selection and Construction

The primary features were SQFT (property area in square feet) and PBA_Encoded (property building type). RandomForestRegressor was selected for its ability to handle non-linear data and capture complex interactions between features.

![Screenshot 2024-11-14 at 1 58 57 PM](https://github.com/user-attachments/assets/57c0fc35-f3fc-4491-8e4e-45d6a571ee6e)

The model construction uses  grid search for hyperparameter tuning to find optimal key parameters:
1. Number of Estimators: 50, 100, and 200 trees, tuning ensemble size for accuracy.
2. Maximum Depth: None, 10, 20, and 30, balancing model flexibility and generalization.
3. Minimum Samples Split and Leaf: 2, 5, 10 for split and 1, 2, 4 for leaf to refine node and branch structure.
4. Max Features: Tested values None, sqrt, and log2 to optimize feature consideration per split.

### 4. Calculation of Total Electricity Emissions

For electricity, the model’s predicted electricity consumption value is multiplied by an emission factor specific to electricity consumed. This emission factor represents the greenhouse gases emitted per unit of electricity consumed, capturing emissions associated with generation of electricity.

![Screenshot 2024-11-14 at 2 09 19 PM](https://github.com/user-attachments/assets/290143a6-222b-4239-9930-a795fc48c1ce)


***

## GHG Emission from Water Usage, Generated Waste and Natural Gas Consumption
### 1. Data Collection
For this analysis, data was gathered from various sources to quantify the water consumption and the volume of waste generated by an office building. Key data points includes:
* Water Usage: Measured in cubic meters (m³), this includes consumption from general building operations, employee use, and any other water-related activities. Data was obtained from the Public Utilities Board (PUB) of Singapore, which provides comprehensive water usage statistics and reports. More details can be found here([Water Conservation | PUB, Singapore’s National Water Agency](https://www.pub.gov.sg/Public/WaterLoop/Water-Conservation)).This dataset includes variables such as PUBID (a unique identifier for each property), SQFT (property area in square feet), and multiple categories of natural gas usage (NGCOOK for cooking, NGBTU for total gas energy in BTUs, and NGCNS for total consumption).
* Generated Waste: The waste is categorized into different types, such as solid waste (e.g., food, plastic, paper) and wastewater. Data was collected on each type to assess its contribution to GHG emissions. Waste data was sourced from the National Environment Agency (NEA) of Singapore, which maintains detailed information on waste management. More information is available here([NEA | National Environment Agency](https://www.nea.gov.sg/our-services/waste-management/waste-statistics-and-overall-recycling)).The water dataset includes variables like PBA (property building approval category), PBA1 (a secondary classification of property type, such as residential or mixed-use), SQFT (building area in square feet), NWKER (number of workers associated with each property), and WTCNS (water consumption). The data covers properties with varied usage purposes, allowing for an analysis of water consumption based on property type and workforce size.
* Natural Gas Consumption: The Energy Market Authority (EMA) publishes extensive reports and datasets on Singapore’s energy consumption, especially natural gas, which powers the majority of electricity generation in Singapore. EMA reports cover total national natural gas usage, allowing for tracking of trends over time and across various sectors ([EMA | SES Chapter 3: Energy Consumption](https://www.ema.gov.sg/resources/singapore-energy-statistics/chapter3)).The waste dataset includes variables such as Type (waste classification), waste_type (specific types of waste, e.g., Ash & Sludge), waste_disposed_of_tonne (quantity of waste disposed in tonnes), total_waste_recycled_tonne, and total_waste_generated_tonne. Additionally, it includes a recycling_rate and year field, with data ranging from 2003 to 2023. This dataset also contains population data and per_capita_waste, which provides waste statistics per person for each year, supporting both annual and longitudinal analysis of waste trends and recycling efforts.

### 2. Data Processing
1. Data Cleaning
The data cleaning phase addressed typical inconsistencies to enhance dataset reliability. This included:
* Outlier and Anomaly Removal: Extreme values in variables such as SQFT, NWKER, NGCNS, and WTCNS were identified and addressed to prevent skewed analyses. Outliers were either removed or adjusted based on logical thresholds.
* Handling of Missing Data: Missing values in critical fields (e.g., waste disposal, total waste generated) were either filled through interpolation or imputed based on median values to maintain data continuity.
Data Type Standardization: Ensured that all numerical fields (e.g., energy and waste quantities) were in compatible formats to facilitate accurate computation.
2. Standardization
To create comparable metrics, standardization was applied:
* Unit Conversion: Energy values initially recorded in British Thermal Units (BTUs) were converted to tonnes, enabling cross-comparisons with other datasets and simplifying interpretability.
* Normalization by Area and Population: For metrics such as natural gas and water consumption, values were normalized per square foot or per capita. This normalization allowed for meaningful comparisons of energy and water efficiency across properties of varying sizes and workforce capacities.
3. Feature Engineering
Feature engineering added several derived variables to enhance analytical depth:
* Per Capita Water Consumption: Derived by dividing WTCNS (water consumption) by NWKER (number of workers), yielding an indicator of average water usage per person, which aids in assessing water usage efficiency.
* Natural Gas Consumption per Unit Area: Calculated by dividing NGCNS (total natural gas consumption) by SQFT (property area), providing insights into energy efficiency per square foot.
* Waste Disposal Intensity: Calculated as waste disposed per unit area or per capita, utilizing waste_disposed_of_tonne and population metrics, facilitating a granular understanding of waste generation patterns.

### 3. Model Selection and Construction
1. Model Selection for Water Usage: XGBoost Regressor
The dataset included three main features: SQFT (property area in square feet), NWKER (number of workers), and PBA (property building type). To make the data compatible with the XGBoost model, PBA was label-encoded to maintain its categorical nature while enabling effective handling by XGBoost, which supports mixed data types.
XGBoost was chosen for its powerful gradient-boosting mechanism, which builds an ensemble of decision trees iteratively, each learning from the previous model’s errors. The squared error loss function was used as the objective, aligning with the continuous nature of the target variable, WTCNS (water consumption).

![Screenshot 2024-11-14 at 2 15 11 PM](https://github.com/user-attachments/assets/7622c8b2-7ec8-40c9-8776-7cb48d593d9d)

To maximize model performance, Grid Search was conducted to optimize key hyperparameters, using 5-fold cross-validation to ensure reliability across data subsets. The hyperparameters tested included:

* Number of Estimators (50, 100, and 200): Adjusting the number of trees allowed for tuning the ensemble’s size.
* Learning Rate (0.01, 0.1, and 0.3): This controlled the model’s convergence speed, balancing accuracy with computational efficiency.
* Maximum Depth of Trees (3, 5, and 7): Regulating tree depth helped balance the model’s flexibility with its ability to generalize.

Each hyperparameter combination was evaluated based on the R² score, which measured the model's effectiveness in capturing the variability in water consumption. The optimal parameters were selected to maximize this score, resulting in an XGBoost model finely tuned for water usage prediction. 

2. Model Selection for Natural Gas: Baseline model
* Data Grouping
The dataset is divided based on the NGCOOK variable, creating two groups: NGCOOK=1 and NGCOOK=2, which represent different natural gas usage scenarios. Grouping by NGCOOK helps calculate consumption rates specific to each gas usage context.
* Calculating Average Consumption per Square Foot
For each group, the code computes the average natural gas consumption per square foot:
average_rate_per_sqft_1: Average natural gas consumption rate per square foot for NGCOOK=1.
average_rate_per_sqft_2: Average natural gas consumption rate per square foot for NGCOOK=2.
* Consumption Prediction Based on Area
The predicted natural gas consumption for each entry is then calculated by multiplying the property area (SQFT) by the average rate per square foot for each respective NGCOOK group (predicted_ngcns_1 and predicted_ngcns_2). This assumes a linear relationship between property area and natural gas consumption, with a stable average consumption rate within each usage scenario.

3. Model Selection for Waste Generated: ARIMA model
* Per Capita Waste Forecasting Using ARIMA:
    * ARIMA Forecasting by Waste Type
    For each waste type, an ARIMA model is fitted to historical per capita waste data to capture time-dependent patterns and trends. Using 
    parameters (1, 1, 1), the model accounts for potential trends and autocorrelation while transforming the data into a stationary series 
    suitable for forecasting.

   ![Screenshot 2024-11-14 at 2 17 46 PM](https://github.com/user-attachments/assets/b10a3478-2f67-4047-bc8b-62142784932a)

    * Generating Multi-Year Forecasts
    The trained ARIMA model produces forecasts for future years, allowing predictions for up to 5 years ahead for each waste type. The output 
    of this phase is a consolidated dataset with forecasted per capita waste values for each type, providing an overview of how per capita 
    waste may evolve over time.

* Estimating Total Waste Based on Population
With the per capita waste forecasts available, the next phase involves calculating the total waste based on a predefined population size (in this case, 1,000 people).

    * Total Waste Calculation per Waste Type
    For each waste type, the forecasted per capita waste is multiplied by the population size to estimate the total waste generated by that 
    type. This is performed for the most immediate forecasted year.

    * Aggregating Total Waste Across Types
    Each waste type’s estimated total waste is accumulated into an overall total, providing a comprehensive estimate of waste output across 
    all categories. This aggregation step delivers insights into the combined waste production for all waste types, enabling more informed 
    resource planning and waste management strategies.

### 4. Calculation of GHG Emission from Model
1. Water Consumption GHG Emission Calculation
For water, the model’s predicted water consumption value is multiplied by an emission factor specific to water usage. This emission factor represents the greenhouse gases emitted per unit of water consumed, capturing emissions associated with water sourcing, treatment, and distribution.

![Screenshot 2024-11-14 at 2 27 18 PM](https://github.com/user-attachments/assets/ef436d4e-0693-4ffb-a1e2-d31838ba0dec)

2. Natural Gas Consumption GHG Emission Calculation
For natural gas, the estimated total consumption from the model is multiplied by an emission factor specific to natural gas. This factor represents the greenhouse gases emitted per unit of natural gas used, capturing emissions from combustion or other usage scenarios relevant to natural gas.

![Screenshot 2024-11-14 at 2 27 59 PM](https://github.com/user-attachments/assets/44f29526-4034-4f73-9d28-ece4744cfe76)

3. Waste Consumption GHG Emission Calculation
In the case of waste, the forecasted total waste amount—based on per capita waste predictions and scaled by population—is multiplied by a waste emission factor. This factor reflects the GHG emissions released per unit of waste generated, accounting for emissions from waste treatment processes such as landfill, incineration, or recycling.

## GHG Emission from Transportation 
### 1. Data Collection
1. Singapore Population Distribution
This data is sourced from the Singapore Census of Population 2020, Statistical Release 2: Households, Geographic Distribution, Transport and Difficulty in Basic Activities. The dataset provides the population distribution across various administrative regions in Singapore, along with the transportation mode proportions within each region. This is an official dataset, and users do not need to provide any additional information to access it.
2. Singapore Map Data
The map data is obtained through the Google Maps API, which offers a variety of functions to retrieve the latitude and longitude of specific locations and calculate commuting distances for different modes of travel between two points. This data is generated dynamically by the API, so users are not required to provide additional information.
3. Office Building Information and Employee Commuting Modes
The input data is divided into two sections:
Required Information: The office building address (postal code or building name), the number of employees at the office (obtained from prior estimates), and the work model (e.g., days working from home per week). With these basic inputs, the system can estimate commuting emissions.
Optional Information: The residential addresses and specific commuting methods for individual employees. Providing this additional information allows for a more precise emissions calculation by enabling accurate commute route and distance measurements.

### 2. Data Processing and Calculation
1. Estimation Model
If users only provide the required information (office address, number of employees, and work model), the system will proceed with an estimation model for calculating commuting emissions. The steps are as follows:
* a. Distance Calculation: Using the office’s location and each administrative area’s location, the system calculates distances from the office to each administrative area using the Google Maps API.
* b. Weighted Average Distance: The population density data for each administrative region is used to calculate a weighted average of the distances from the office to each area, yielding an average effective commute distance for Singapore’s overall population.
    * Commute Mode Classification: Commute methods recorded in the population distribution data (e.g., driving, public transit, walking) are 
    used to align with the Google Maps API output (which includes only transit, driving, and walking).
2. Precise Calculation Model (if Optional Information is Provided)
If users provide detailed residential addresses and commute methods for employees, the system can use more specific data for a precise emissions calculation:
* a. Individual Commute Route Calculation: The system uses each employee’s residential address to calculate commute routes to the office via Google Maps API and confirms the commute method (e.g., driving, walking, transit).
* b. Total Commute Distance and Emissions Calculation: After summing the commute distances for all employees, the system calculates the total commute emissions for the office based on emissions factors specific to each commute mode.

### 3. GHG Emission Calculation from model 
After estimating or calculating the total distances for each commuting mode for all employees at the office, we apply emission factors for each mode of transportation (i.e., greenhouse gas emissions per person per kilometer for each specific commute mode). By multiplying these emission factors by the corresponding total distances, we obtain the greenhouse gas emissions for a single commute. We then incorporate the work model provided by the user—such as the number of days working from home each week—to calculate the total greenhouse gas emissions for all commutes over a specified period.

![Screenshot 2024-11-14 at 2 32 35 PM](https://github.com/user-attachments/assets/0d694beb-20d9-491c-89e3-3512e9d9fcb5)

# Data Management

To effectively manage user data and facilitate dynamic model updates, we use Firebase as the cloud database for this project. Firebase offers several advantages, including real-time data synchronization, high scalability, and robust security features, ensuring user data is both accessible and protected.

In our Firebase setup, we have structured the database into three main collections:

1. **Full_table**: This serves as a comprehensive repository for user-provided information, enabling us to consolidate and analyze all relevant data inputs effectively.
   
2. **Electricity_data**: This collection is specifically designed to store and update inputs related to the electricity consumption model. As users provide more data over time, this collection dynamically evolves to improve the model's precision in estimating electricity usage.

3. **Water_data**: This collection is used for the water consumption model. Similar to the electricity dataset, it integrates new user inputs continuously, enabling us to refine water consumption estimations incrementally.

As user engagement increases and more data becomes available, these models are continuously updated, enabling us to generate more accurate and personalized predictions. This dynamic approach ensures that the system remains responsive and improves over time to meet user-specific needs.

# Data Simulation

Given the constraints on the availability of real-world building data, we employed a data simulation approach to construct a comprehensive and detailed dataset suitable for industry benchmarking. This process was essential to ensure that the analysis captures the variability and complexity of greenhouse gas (GHG) emissions across diverse building types, while also addressing gaps in available data.

## **Step 1: Loading Data from Existing Sources**
We started with a limited dataset derived from real Singaporean buildings, including the following key variables:
- **Building_Type**: Categories such as residential, commercial, and industrial buildings.
- **Gross_Floor_Area (GFA)**: The total built-up area of each building.
- **Energy Use Intensity (EUI)**: Energy consumption per square meter, measured in kWh/m².

These initial variables provided a foundation for constructing the simulation.

---

## **Step 2: Dataset Expansion**
To create a representative dataset with 10,000 rows, we extended the initial dataset by:
1. **Adjusting Proportions**: Using the distribution of building types observed in the initial data to maintain realistic proportions of residential, commercial, and industrial buildings.
2. **Scaling Gross Floor Area**: Expanding the range of GFA values to include small, medium, and large-scale buildings, reflecting real-world variability across different types of developments.

This process ensured the expanded dataset included a diverse and realistic representation of building characteristics.

---

## **Step 3: Simulating Additional Attributes**
To enhance the richness of the dataset, we simulated other building-specific information, including:
- **Building_Name**: Assigning unique identifiers to each building for clarity and traceability.
- **Postal_Code**: Generating location-based identifiers to provide spatial context.
- **Work_Frequency**: Simulating employee work schedules (e.g., days worked in-office vs. remotely) to account for occupancy patterns.
- **Renewable_Energy_Proportion**: Estimating the proportion of energy sourced from renewables for each building, adding an environmental dimension.

These attributes introduced variability that allowed for more detailed modeling and analysis.

---

## **Step 4: Modeling Headcount Estimation**
Using our trained model and the simulated water dataset, we predicted the number of occupants for each building. The model utilized **Building_Type** and **Gross_Floor_Area** as independent variables to estimate building headcount. This step was critical, as occupancy data serves as a key input for calculating energy and water usage as well as emissions from human activities.

---

## **Step 5: Emission Source Modeling**
For each building, we applied trained models to estimate emissions from various sources, including:
- **Electricity Consumption**: Based on energy usage and emission factors for Singapore’s energy grid.
- **Water Consumption**: Using water usage predictions to estimate emissions associated with water supply and treatment.
- **Transport Emissions**: Simulating emissions from employee commutes by considering average distances and vehicle types.

Each emission source was paired with its corresponding emission factor (e.g., kg CO₂e per kWh, per liter of water, or per kilometer) to compute total emissions for each building.

---

## **Step 6: GHG Emissions Calculation**
For every building, total activity data (e.g., energy consumption, water usage, transport distances) was multiplied by its respective emission factors. This allowed us to calculate total GHG emissions for each building. Additionally, we derived **GHG Unit Intensity** metrics, such as emissions per square meter or per person, to enable standardized benchmarking across buildings.

---

## **Final Result**
The result of this simulation process was a **Full_Table** with 36 columns and 10,000 rows. This table includes detailed building characteristics, activity data, and calculated GHG emissions, providing a robust dataset for industry benchmarking. By simulating diverse scenarios and leveraging predictive models, this approach enables stakeholders to gain actionable insights into building sustainability and identify opportunities for emission reduction across different building types and scales.








