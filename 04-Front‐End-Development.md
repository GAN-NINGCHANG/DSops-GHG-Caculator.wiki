# Overview
The DSops Building GHG Emission Calculator’s front-end is developed using **Python** and **Streamlit** to create an interactive, accessible, and visually engaging web application. The web application consists of three main components:

1. Main Page: Provides an introduction to the app, explaining its purpose and functionality.
2. Data Collection: Allows users to upload data files or input information required for estimating emissions.
3. Result Output: Displays the estimation results and provides visualizations, comparisons, and downloadable reports.

***

# Front-End Components
## 1. Home Page 
* Title and Introduction 
The page begins with a prominent title, "Building Carbon Emission Calculator," and an introductory message. This section introduces the purpose of the tool, which is to help users estimate the carbon emissions of buildings based on input parameters like floor size, air conditioning use, and location. The introduction highlights the importance of understanding carbon footprints for sustainability and encourages users to explore the tool.

* Image Encoding and Embedding 
The code defines a helper function, get_base64_image(), which converts image files to Base64 format. This enables the app to embed images directly in the HTML/CSS as encoded strings, allowing for easy display of background images and logos. Three images are encoded this way: the background image, NUS logo, and DSOps logo.

* Custom CSS for Styling 
Custom CSS is used to define the background, navigation bar, and buttons. The background includes a semi-transparent overlay over an image for improved readability. The navigation bar (banner) is styled to contain logos and links to various sections, providing a fixed, professional appearance. Button styling includes hover and scaling effects, creating an engaging interactive experience for the user.

* Navigation Bar with Embedded Logos 
The code adds a custom navigation bar with links that scroll to different sections of the app (e.g., Introduction, About Us, How It Works). This banner includes embedded logos for NUS and DSOps as Base64 images, positioned at either end of the bar. These logos enhance the branding and usability of the app by making navigation accessible at the top.

* Introduction Section with Call-to-Action Button 
The Introduction section is created using a two-column layout:
Left Column: Displays the app title, description, and a large call-to-action button labeled "Start exploring!" which, when clicked, changes the app’s page state to initiate exploration.
Right Column: Shows an image related to buildings, adding visual context. The image is styled with shadowing and borders to blend well with the overall app theme.

* Section-Specific Anchors and Layouts 
Each subsequent section (e.g., About Us, How It Works) is prefixed with an HTML anchor tag. These anchors link to corresponding navigation items, enabling smooth scrolling to each section. Each section includes a title and descriptive content formatted with HTML tags, allowing flexibility in styling.

* About Us Section 
This section describes the team behind the app, their mission, and expertise. The "About Us" content includes background information on the team’s data science and sustainability knowledge, using HTML paragraphs for readability.

* How It Works Section 
The "How It Works" section explains the algorithm and logic of the Carbon Emission Estimator, describing how user inputs (e.g., floor size, location, air conditioning) are analyzed to estimate emissions. The content is structured to clarify the step-by-step process and the app’s backend functionality.

* How It Can Help You Section 
This section explains the benefits of using the tool, focusing on how different users (e.g., building owners, architects, policymakers) can make informed decisions based on the data provided by the calculator. The text is styled to be accessible and informative.

* Contact Us Section 
The final section provides contact information, formatted with larger text for ease of readability. The contact email is displayed to allow users to reach out with questions or feedback.

## 2. Data Collection
### Electricity, Water, Waste and Natural Gas
* Title and Introduction
The page begins with a title and an introductory message that explains the purpose of the tool, which is to calculate **Greenhouse Gas (GHG) emissions** for an office building in Singapore. The user is prompted to enter relevant data for various activity categories (such as electricity, gas, etc.) to help compute the emissions.

* Main Framework
The page uses a dictionary to store the activity categories and their corresponding sub-activities. These categories include Basic Information, Electricity, Gas, Water Consumption, and Waste Management. 

* Custom Progress Bar with Nodes
The page features a custom progress bar, which not only shows the percentage of completion but also has nodes that represent each activity category. These nodes help visualize which activity the user is currently working on (highlighted in blue) and which ones are yet to be completed (gray). This offers a clear visual representation of progress.

* Adding and Removing Sub-Activities
Users can add a sub-activity to each activity category by clicking a + button. This creates a new set of input fields for the user to fill out. Additionally, each sub-activity has a - button, allowing the user to delete it if needed. The page automatically refreshes after the deletion to show the updated list of sub-activities.

* Displaying and Editing Sub-Activities
Depending on the activity category the user is in, different types of input fields are shown for each sub-activity. For example, under Basic Information, users must enter employee number, building area, and main building activity type (e.g., office, hotel). In the Electricity category, the user is prompted to select the type of electricity consumption, input operating hours, and power usage.

* Removing Sub-Activities
Each sub-activity has a delete button. If the user clicks this button, the sub-activity is removed from the list.

* Navigation Buttons
The page has Previous and Next buttons that allow users to navigate between different activity categories. When the user clicks Next:
1. If they are on the first activity (Basic Information), the page checks whether all required fields have been filled in.
2. If any required field is missing, a warning is displayed, and the user cannot proceed until all fields are filled out.
3. If the required fields are complete, the page moves to the next activity.
4. If the user is on any activity other than the first, they can simply proceed to the next category.

### Transportation Data Collection
1. Page Introduction
This page provides users with a tool to input and upload transportation data for calculating and estimating commuting emissions. Users can either manually input company information (such as the company name or postal code) or upload a CSV file containing transportation data. The page uses this input data to estimate commuting emissions, helping users gain insights into transportation-related carbon emissions.
2. Page Layout and Functionality Overview
* Title and Introduction:
The page starts with the title "Transportation Data" and an introductory message explaining the page’s main purpose. The primary goal is to estimate commuting emissions based on user-provided data, promoting awareness and control over transportation-related carbon footprints.
* Image Encoding and Embedding:
The get_base64_image() helper function encodes the background image to Base64 format, making it easy to embed within HTML/CSS. The background image is styled with a semi-transparent overlay for a visually appealing design.
* Custom CSS Styling:
Custom CSS defines the page's background, container, navigation bar, and button styles. The background includes a gradient overlay, enhancing readability. Containers have defined borders and shadow effects, giving a professional and layered appearance.
3. Data Input Options
* Manual Data Entry:
Users can manually enter a company name or postal code (at least one is required).
There is an additional input field for specifying the number of work-from-home (WFH) days per week. This input affects the commuting emissions calculation by reflecting changes in work patterns.
* CSV File Upload Functionality:
    If valid company information or a postal code is provided, users can upload a CSV file containing transportation data. The uploaded file 
    is displayed on the page and can be used for additional emissions calculations.
    A sample CSV file is available for download to guide users on the expected file format.
4. Geolocation and Emissions Calculation
* Geolocation Retrieval:
    the Google Maps API, the system retrieves the geographical location of the company or office based on the provided company name or postal 
    code.
    With the location data, the system calculates commuting distances for different modes of transport, including walking, public transit, and 
    driving.
* Emissions Calculation:
Using the provided number of WFH days, commuting distances, and selected transportation modes, the system estimates commuting emissions. The result is displayed in kg CO2, providing users with a clear understanding of their commuting carbon footprint.
5. Result Display and Page Interaction
* Result Display:
The estimated commuting emissions are displayed based on the calculation results.
Relevant data and results are saved in st.session_state to enable stateful access and sharing across pages.
* Navigation and Submit Buttons:
The page includes a "Previous" button for navigating back and a "Submit" button to submit the input data and proceed to the next page.
Upon successful submission, a confirmation message is displayed along with detailed input data.

## 3. Output and Visualization
* Loading Data and Parameters
Data is loaded primarily through `st.session_state.global_vars`, which retrieves details the user has entered on previous pages, including building information and emission-related data. The code also calculates the amount of various types of waste by multiplying benchmark values with the building's occupancy, making it easy for users to avoid repetitive data entry. All this data is then stored in a dictionary called `data`, ready for later display and analysis. This design improves efficiency and readability by centralizing data management.

* Displaying Page Content
At the top of the page, `st.title` and `st.markdown` create a title and brief introduction to guide the user on the page’s main purpose. By reading a data table from a file and appending the current building's data to it, users can view fresh data and comparison results in real-time. This approach keeps page functions clear and easy to follow, so users can understand changes in the data at a glance, enhancing usability and real-time information updates.

* Calculating Similar Buildings
The `calculate_euclidean_distance` function calculates the similarity between the user’s building and others by measuring the Euclidean distance, focusing on key emission-related parameters. This function identifies the five most similar buildings to serve as reference points. This design helps users compare their building’s emissions with similar buildings, providing a useful benchmark and aiding in identifying where their building stands among peers.

* Displaying GHG Emission Overview
The page provides an overview of greenhouse gas emissions using `st.metric`, which displays each emission type with its respective value. The largest emission source is highlighted to help users quickly spot the main contributor. The code extracts and formats emission type names using regular expressions, ensuring they’re displayed in a readable format. This design not only displays emission data but also enhances users’ understanding, making it easy to identify and take action on high-emission sources.

* GHG Emissions Comparison
An Altair-stacked bar chart visualizes the emissions data comparison between the user’s building and similar buildings, with different colors representing each emission type. A red dashed line shows the average emission level across buildings. Similar buildings are anonymized for privacy, while the current building shows its actual name. This design allows users to compare their building’s emissions with others visually, identify their building’s standing, and ensure data privacy.

* Sensitivity Analysis
The sensitivity analysis uses the `sensitivity_analysis.EmissionsSensitivityAnalyzer` tool to identify the key factors affecting emissions and displays a tornado chart to help users easily see each variable’s impact. It also presents the top three influencing factors with suggestions for improvement and indicates the emission reduction from a 10% improvement in each factor. This analysis approach guides users to take targeted actions for emission reduction and provides quantitative data for effective decision-making.

* Generating a PDF Report
The page includes a PDF report generation feature, allowing users to download a PDF file containing their building information and emission analysis by clicking a button. The report includes a title, data summary, and tables, designed with grid lines for readability using ReportLab. This feature allows users to save the analysis results for future reference or sharing, meeting the needs for data archiving and sharing while extending the usefulness of the application’s information.

## 4. Connection between the Pages
* Streamlit Configuration and Layout
At the beginning, the code sets up Streamlit’s configuration to establish a wide-screen layout using `st.set_page_config(layout="wide")`. This layout choice is particularly suitable for applications requiring extensive visual space to display tables, charts, or input fields, enhancing readability and user interaction. By defining the layout explicitly, the application ensures a more user-friendly interface, especially for users on larger screens where data and UI elements can be spread out for easier interaction.
* Page State Management for Navigation
A key feature of this code is its ability to support multi-page navigation. To accomplish this, the application leverages Streamlit’s session state capabilities. Session state in Streamlit acts as a persistent memory during the user’s interaction with the app, enabling the app to "remember" user inputs and page states across interactions.
To keep track of the current page, the code initializes a `current_page` variable within `st.session_state`, setting it to `0` initially, which represents the home page. This `current_page` variable serves as a pointer that directs the application to render the correct page based on the user’s interactions. The navigation is managed by two helper functions, `next_page()` and `prev_page()`, which update `current_page` accordingly. When the "Next" button is clicked, `next_page()` increments the page number, while clicking the "Back" button triggers `prev_page()` to decrement it. This design limits the user to defined pages and prevents navigating outside the intended bounds, ensuring a linear and controlled flow.
* Page Rendering Logic
The code uses conditional statements to render each page based on the `current_page` variable’s value. Specifically, it employs an `if-elif` structure where each page module (i.e., `home`, `page_1`, `page_2`, `page_3`) corresponds to a specific value of `current_page`. This modular approach allows each page to be rendered independently, which enhances code readability and reusability. For instance, the `home.home()` function call triggers the rendering of the home page, while the `page_1.page_1()` function activates the first content page.
This separation of pages allows developers to design each page as a self-contained module. If a page requires updates or modifications, it can be adjusted independently without affecting other sections. The navigation is user-friendly as well, with "Next" and "Back" buttons guiding the user through a clear linear path. This approach is particularly effective for applications requiring sequential interaction, such as data input across multiple forms or educational content where information builds progressively.
* User Navigation Controls
The navigation controls are created with two Streamlit columns at the bottom of each page. This structure not only organizes the layout but also places navigation buttons in an intuitive position for the user. The "Back" button appears only when the user is not on the first page, providing contextual cues and reinforcing the sequential navigation of the application. For instance, if `current_page` is greater than 0, the "Back" button becomes available, allowing the user to navigate to the previous page. This user-centric design enhances accessibility by preventing unnecessary buttons from cluttering the interface.
* Global State Management
In addition to navigation, the application also manages a set of global variables using `st.session_state`. The `global_vars` dictionary initializes key-value pairs representing various building metrics and emission data points, such as `Building_Name`, `Waste_Amount`, and `Electricity_Amount`. These variables are set to `None` or `0` initially, serving as placeholders for future user inputs or calculations. By storing this data within `st.session_state`, the application ensures that information remains accessible across pages without requiring additional inputs from the user.
The `global_vars` structure offers flexibility and robustness, particularly for applications requiring data continuity across multiple interactions. For instance, a user might input building-related data on one page, which is then used in calculations on a subsequent page. This cross-page data sharing enables a seamless user experience where information flows naturally from one section to the next. The presence of duplicate initializations for `global_vars` suggests an area for code optimization. Ensuring only one instance of `global_vars` exists would reduce redundancy and improve code maintainability.

