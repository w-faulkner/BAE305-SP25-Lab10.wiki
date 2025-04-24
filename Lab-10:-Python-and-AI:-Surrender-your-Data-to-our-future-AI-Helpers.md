# Lab 10 - Python and AI: Surrender your Data to our future AI Helpers
***
### By: Will Faulkner and Lauren Lanham
### April 23, 2025
***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; This lab explores the application of Python-based software for efficient data retrieval and analysis within a water quality database using Large Language Model (LLM) AI-driven methods. The pandas library is leveraged to process structured datasets, refine raw data, and generate visual representations of trends over time. Additionally, a web-based application is built using Streamlit, providing functionalities for database integration, contaminant selection, measurement range customization, and dynamic mapping of water quality stations. AI-assisted prompt engineering plays a critical role in optimizing code generation, ensuring accuracy and adaptability in data presentation. The project incorporates comprehensive documentation, detailing AI-generated prompts, repository structures, and the final application's online accessibility. By integrating advanced data science techniques with AI support, this lab demonstrates practical approaches for analyzing complex environmental datasets while enhancing usability through interactive and automated components. The process emphasizes refining computational efficiency, improving data visualization, and streamlining workflows for effective water quality monitoring.

## Materials 
* Computer with internet access
* station.csv Excel sheet
* narrowresult.csv Excel sheet

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; There was no circuit assembly required for this lab. The entirety of this lab was online using Anaconda and an LLM AI.

## Test Equipment
* Computer
* Python compiler
* Preferred LLM AI

## Test Procedure
&nbsp;&nbsp;&nbsp;&nbsp; For the first part of this lab, you will need to download the station.csv from Canvas. Open the file and explore some of the data in the sheet to get an understanding of the data available in the sheet. Upload the data sheet to your cloud service if needed. Next, you need to opened your preferred LLM AI. You will ask AI questions to generate a Python code that can access the database, filters for names of water quality testing sites, and displays the location of the sites. You also need to remove any sites that are duplicates. Once you have compiled the code and fixed all of the errors, you can move on to the second part of the lab. For the second part of the lab, you will need the narrowresult.csv. Be sure to upload the file to the cloud service if needed. Again, open the excel sheet and glance over the data. Then, use your AI to create a Python code that accesses the database and filters for water quality characteristics based on your input. In the code, you need to generate a graph with the results. Make each station is different color on the graph and it is organized in chronological order. The X-axis should represent time, and the Y-axis should be the measured value from the data sheet. Lastly, ask your AI to modify the code to ask you for two characteristics at the same time. The last part of the lab will combine part one and part two by creating an app that will allow users to search for contaminants in the database. First, you need to open your GitHub account in a browser window. Then, add a new tab and go to streamlit.io. Click the sign in page and create a new account if you don’t already have one. It would be best to create a new account with GitHub because it will make it easier to link them. Once you have your Streamlit account set up, go back to GitHub and create a new repository. In the main branch, create an empty file named “streamlit_app.py” and commit the changes. Go back to streamlit.io and click on the “create app” button. Then select “deploy a public app from GitHub.” Choose the main branch of the repository that you just created. Then click the deploy button. You sure get a blank page when it is done creating the app. To edit your app, click the pencil icon and wait for the GitHub codespaces to be created. Next, ask your AI to generate code for the app. You want your app to allow you to select a contaminant, define range values, and then show you a map and graph with the locations that fit your filters. You will more in likely have many bugs that you need to fix. Your AI can help with debugging. You can tell your AI the errors that you are getting in your code. Use another browser tab to test your app. There might be libraries that you need to install every time you open codespaces. After your app is successfully running, create a file called “requirements.txt” and add the list of libraries that are needed to run your app. Lastly, save and correctly commit all of your work. 

## Test Results
&nbsp;&nbsp;&nbsp;&nbsp; For all LLM AI questions, ChatGPT-4o was used to generate the Python code, which was inserted into Anaconda.

### Part 1 – Map It
|Goal| Prompt|
|---|---|
| Generate initial code| Attach the station.csv file. Generate a Python code for this database that filters for the names of water quality measurement sites and displays the location information for all sites without repetition. |
|Map the pinpoints at the location of each station| Now, can you generate a Python code that creates a map that pinpoints the location of every station in the database|
|Make the map display in Python instead of a separate HTML. | create a Python code that will create the map. |
| The map still appeared as an HTML link inside Python; however, I wanted to view the map in code space, so this prompt fixes that. | Adjust the code so that I can see the map in a Python code environment and not as HTML|
<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab10/blob/main/L10P1.png"  
alt=" Map of station locations">  
<figcaption> <h6> Figure 1. The station map that was output from Anaconda after completing part 1 of the lab. </figcaption>  
</figure>  
</p>  

### Part 2 – What’s Normal
|Goal| Prompt|
|---|---|
|Generate initial code| Attach the narrowresukt.csv file. Generate a Python code that accesses the database, filters for desired water quality characteristics, and plots the results. Each site needs to be a separate line and color. The Y-axis needs to be measured values, and the X-axis is time. I want the code to ask me what characteristic to plot |
| Fix errors| The code you gave me is giving me this error: /tmp/ipykernel_388/3762130755.py:15: SettingWithCopyWarning: A value is trying to be set on a copy of a slice from a DataFrame. Try using .loc[row_indexer,col_indexer] = value instead See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy filtered["ActivityStartDate"] = pd.to_datetime(filtered["ActivityStartDate"], errors='coerce') /tmp/ipykernel_388/3762130755.py:16: SettingWithCopyWarning: A value is trying to be set on a copy of a slice from a DataFrame. Try using .loc[row_indexer,col_indexer] = value instead See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy filtered["ResultMeasureValue"] = pd.to_numeric(filtered["ResultMeasureValue"], errors='coerce')|
|Adjust the code to plot two characteristics at the same time| Now modify the code to ask for two characteristics|
| Fix errors| I am getting this error: No artists with labels found to put in legend. Note that artists whose label start with an underscore are ignored when legend() is called with no argument. |
| Wanted code adjusted to plot the characteristics in chronological order| Modify the code to plot them in chronological order|
<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab10/blob/main/L10P2.png"  
alt=" Graphs representing measured water characteristics over time">  
<figcaption> <h6> Figure 2. The graphs that were output from Anaconda after completing part 2 of the lab. These graphs represent a measured water characteristic over time. </figcaption>  
</figure>  
</p>  

### Part 3 – Streamlit
|Goal| Prompt|
|---|---|
| Generate initial code| Attach station.csv and narrow.csv files. Generate an app for Streamlit that allows a user to upload two databases and search for contaminants in the databases. Once it has been selected, allow the user to define a range of values and dates. After modifying the range, update the map showing the locations of the stations with the contaminant within the range. Also, show a trend over time of the contaminant in all the stations shown|
| Fix errors| These are my errors in github codespaces: @w-faulkner ➜ /workspaces/AppCode (main) $ /usr/local/bin/python /workspaces/AppCode/streamlit_app.py Traceback (most recent call last): File "/workspaces/AppCode/streamlit_app.py", line 3, in <module> import plotly.express as px ModuleNotFoundError: No module named 'plotly' @w-faulkner ➜ /workspaces/AppCode (main) $ |
| Fix errors| This is the error that I am getting: streamlit.errors.StreamlitAPIException: Map data must contain a latitude column named: 'LAT', 'LATITUDE', 'lat', 'latitude'. Existing columns: 'LatitudeMeasure', 'LongitudeMeasure' Traceback: File "/workspaces/AppCode/streamlit_app.py", line 45, in <module> st.map(merged[['LatitudeMeasure', 'LongitudeMeasure']].dropna()) File "/home/vscode/.local/lib/python3.11/site-packages/streamlit/runtime/metrics_util.py", line 410, in wrapped_func result = non_optional_func(*args, **kwargs) ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ File "/home/vscode/.local/lib/python3.11/site-packages/streamlit/elements/map.py", line 242, in map deck_gl_json = to_deckgl_json( ^^^^^^^^^^^^^^^ File "/home/vscode/.local/lib/python3.11/site-packages/streamlit/elements/map.py", line 276, in to_deckgl_json lat_col_name = _get_lat_or_lon_col_name(df, "latitude", lat, _DEFAULT_LAT_COL_NAMES) ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ File "/home/vscode/.local/lib/python3.11/site-packages/streamlit/elements/map.py", line 351, in _get_lat_or_lon_col_name raise StreamlitAPIException(|
| Wanted ChatGPT to debug and fix the code internally| Can you fix my code? import streamlit as st import pandas as pd import plotly.express as px st.title("Contaminant Tracker") # Upload files result_file = st.file_uploader("Upload narrowresult.csv", type="csv") station_file = st.file_uploader("Upload station.csv", type="csv") if result_file and station_file: results_df = pd.read_csv(result_file) stations_df = pd.read_csv(station_file) # Ensure correct types results_df['ActivityStartDate'] = pd.to_datetime(results_df['ActivityStartDate'], errors='coerce') results_df['ResultMeasureValue'] = pd.to_numeric(results_df['ResultMeasureValue'], errors='coerce') # Sidebar filters contaminant = st.sidebar.selectbox("Select Contaminant", results_df['CharacteristicName'].dropna().unique()) filtered = results_df[results_df['CharacteristicName'] == contaminant] # Date range date_min, date_max = pd.to_datetime(filtered['ActivityStartDate']).min(), pd.to_datetime(filtered['ActivityStartDate']).max() date_range = st.sidebar.date_input("Select Date Range", value=(date_min, date_max)) # Value range val_min, val_max = filtered['ResultMeasureValue'].min(), filtered['ResultMeasureValue'].max() value_range = st.sidebar.slider("Select Value Range", float(val_min), float(val_max), (float(val_min), float(val_max))) # Filter by date and value filtered = filtered[ (filtered['ActivityStartDate'] >= pd.to_datetime(date_range[0])) & (filtered['ActivityStartDate'] <= pd.to_datetime(date_range[1])) & (filtered['ResultMeasureValue'] >= value_range[0]) & (filtered['ResultMeasureValue'] <= value_range[1]) ] # Merge with station data merged = filtered.merge(stations_df, on='MonitoringLocationIdentifier', how='left') # Show map st.subheader("Station Map") map_df = merged[['LatitudeMeasure', 'LongitudeMeasure']].dropna().rename( columns={'LatitudeMeasure': 'latitude', 'LongitudeMeasure': 'longitude'} ) st.map(map_df) # Trend plot st.subheader("Contaminant Trend Over Time") if not merged.empty: trend = merged.groupby('ActivityStartDate')['ResultMeasureValue'].mean().reset_index() fig = px.line(trend, x='ActivityStartDate', y='ResultMeasureValue', title=f"Average {contaminant} Levels Over Time") st.plotly_chart(fig) else: st.write("No data in selected range.")|
| Wanted to make the characteristics list alphabetical| Can you change the characteristics list to alphabetical order? |
| Wanted to change the trendlines of each station to different colors to easily see the different stations| Can you edit the trendline graph to display the trend of each station in different colors? |
| Certain characteristics were outputting errors. We wanted to fix the issue. | I am getting this error with ammonium: RangeError: values={[NaN,NaN]} needs to be sorted when allowOverlap={false} at T (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.CDo4zkBx.js:1:2586) at T.componentDidMount (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.CDo4zkBx.js:1:16782) at Tu (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:34888) at wu (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:34647) at wu (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:34538) at Ap (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:34142) at wp (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:44968) at Ma (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:44268) at Cu (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:48:39301) at Ge (https://glorious-train-pjw69gwgjwjj39w4g-8501.app.github.dev/static/js/index.B-cSXLfy.js:33:1883)  |
| Trendline graphs needed to auto update depending on the slider of values. | The trend graphs are not auto-updating based on the slider for values. |
| Trendline showing the entirety of values and was not just showing the values we wanted within our selected range. | Can you adjust the code to show only parts of the trendline that are within the selected value range? |
| The trendline graph only displayed a trendline if multiple points were presented in a selected data set. I wanted to see all the stations, even if there was only one sample of data from that site. | Can you get the graph to plot if there is only one data point within the value range? |
| Wanted to show a marker for all the data points on the graph. | Can you show the data points to the trendline? |
| Wanted the map in the app to have the ability to hover over a location and display which station that location dot was at. | Can you modify the code so that you can hover over a point on the map to show the station name? |
<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab10/blob/main/L10P3_1.png"  
alt=" Station map">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab10/blob/main/L10P3_2.png"  
alt=" Characteristic graph over time">  
<figcaption> <h6> Figure 3. The filtered station map (top) and filtered water characteristic map plotted over time bottom), which was developed during part 3 of this lab. </figcaption>  
</figure>  
</p>  
<h4> Links To the Created App and Repository from Lab 10 Part 3

Link to [app](https://cautious-yodel-5g6gwq5j94qhp6wr-8501.app.github.dev/)

Link to created [repository](https://github.com/w-faulkner/BAE305-SP25-Lab10/blob/main/requirements.txt)
## Discussions

### Part 1 – Map It
 &nbsp;&nbsp;&nbsp;&nbsp; During part one of this lab, we were first getting used to using Anaconda and using LLM AI technology to write code. The main benefit for us in this section was learning how LLM AI, specifically ChatGPT, responds to inputs. For example, when we asked for a map that pinpoints the location of every station in the station database, ChatGPT gave us an external HTML link for the map. While this was a map, we wanted a map to be displayed in our Anaconda code space. This taught us we may need to be more specific in the future parts of the lab to get what we want faster. Overall, this was simple code for Chat GPT to make for us, where no errors occurred in the code after running the first time. 

### Part 2 – What’s Normal
&nbsp;&nbsp;&nbsp;&nbsp; During part two of this lab, we wanted to work with a large dataset and extract specific information without a tremendous headache. Once again, we used ChatGPT for this. Creating the perfect interactive for this took a lot of thought and work to get exactly what we wanted. We originally presented the initial question in the lab manual to start our code. We then had to ask about errors that we encountered to quickly address issues. After sorting through initial issues, we asked to have the app ask for two characteristic things and plot the two characteristics. This also produced several errors once we modified our code, but using the power of AI, we were able to directly input the code into ChatGPT to resolve the issue. 

### Part 3 – Streamlit
&nbsp;&nbsp;&nbsp;&nbsp; The third portion of this lab was the most difficult and time-consuming portion of this lab. During this portion, we wanted to create a Streamlit app that allows users to upload both databases used in parts one and two to search for a contaminant. Once a contaminant was selected, we wanted to be able to define a range of values and a timeframe. We also wanted this selected contaminant to be displayed on a map that would display according to the filters we applied, like the range of values and timeframe. Additionally, we wanted to plot a trend over time of the contaminant in all the stations where the contaminant was measured. Creating this code required fixing a lot of errors and asking for additional features. As seen in the testing results section, there were several features this app needed to possess that we did not mention, that we had to ask to be input in our code. Overall, while this code was difficult to create, it was very beneficial to see how AI responded to the prompts we were inputting.

## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, this lab proved how beneficial AI technologies can be in a practical engineering world. During this lab, we worked through two databases that were full of gathered data from several months of research. Using AI and Python, we were able to clean up the data and display the data in a practical model that could be used by engineers for a variety of tasks. Without AI, sorting through and compiling all this data would have been nearly impossible or would have taken a tremendous amount of effort and time.
