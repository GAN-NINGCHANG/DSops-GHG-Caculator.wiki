The DSops Building GHG Emission Calculator is built on several foundational design and calculation principles:

# Commonly Used Frameworks for GHG Emissions Calculation

Several internationally established frameworks provide guidance on how to measure and report GHG emissions, including:

* ** The Greenhouse Gas Protocol: **This globally recognized standard divides emissions into Scopes 1, 2, and 3, depending on the source and type of emission. Scope 2 covers indirect emissions from purchased electricity, while Scope 3 includes indirect emissions from activities such as employee commuting.
* **ISO 14064:** An international standard that specifies principles for the quantification and reporting of GHG emissions, offering consistency for organizations to follow.
* **Carbon Disclosure Project (CDP): **Provides a reporting platform that encourages transparency and allows organizations to disclose environmental impact, including building and operational emissions.
These frameworks offer comprehensive guidelines, yet practical implementation can be challenging. Many small-to-medium-sized organizations lack the resources to gather the detailed data required for these frameworks, which makes simplified approaches, like the emission coefficient method, attractive for widespread adoption.

***

# Emission Coefficient Method
The DSops Building GHG Emission Calculator adopts the emission factor/coefficient method, a widely recognized approach for estimating GHG emissions in building energy use and transportation. This method is favored for its simplicity, transparency, and effectiveness in delivering accurate estimates without the need for exhaustive data collection.

**Why the Coefficient Method?**
The coefficient method is highly respected in emissions estimation because it:

* **Is Globally Recognized: **Supported by organizations like the GHG Protocol, this method offers a standardized way to calculate emissions that can be easily integrated into various sustainability frameworks.
* ** Requires Limited Data:** Works effectively even with limited data, making it accessible to a wide range of users.
* ** Ensures Accuracy Through Standardized Coefficients:** By applying established coefficients for specific activities (e.g., electricity usage, water consumption, vehicle commuting), it provides accurate estimates while minimizing data requirements.

***

# Calculation Methodology

In the coefficient method, GHG emissions are calculated by multiplying the level of a specific activity (such as electricity use or kilometers commuted) by an emission factor, or coefficient, which represents the GHG emissions per unit of activity. For example:

Scope 2 Emissions: The app asks users to provide data on electricity and water usage. If this data is not available, the app will estimate these values based on information such as employee population, floor area, and air conditioning parameters. The calculated or provided usage is then multiplied by emission factors specific to the building's location to yield Scope 2 emissions.

Scope 3 Emissions: For Scope 3, the app uses location-based data to calculate employee commute distances, either from specific addresses or from general building location data. The app then applies emission factors for various transportation modes to estimate GHG emissions from commuting.

Finally, the app aggregates Scope 2 and Scope 3 emissions to give users a total GHG emission estimate for the building, providing them with a comprehensive overview of their environmental impact.