## Results
For all LLM AI questions, ChatGPT-4o was used to generate the Python code.
### Part 1 – Map It
|Goal| Prompt|
|---|---|
| Generate initial code| Attach the station.csv file. Generate a Python code for this database that filters for the names of water quality measurement sites and displays the location information for all sites without repetition. |
|Map the pinpoints at the location of each station| Now can you generate a python code that creates a map that pinpoints the location of every station in the database|
|Make the map display in Python instead of a separate HTML| create a python code that will create the map. |
| The map still appeared as an HTML link inside Python, however, I wanted to view the map in codespace, so this prompt fixes that.| Adjust the code where I can see the map in a python code environment and not as a html|
### Part 2 – What’s Normal
|Goal| Prompt|
|---|---|
|Generate initial code| Attach the narrowresukt.csv file. generate a python code that access the database, filters for desired water quality characteristics, and plots the results. Each site needs to be a separate line and color. Y axis needs to be measured values and x axis is time. I want the code to ask me what characteristic to plot |
| Fix errors| the code you gave me is giving me this error: /tmp/ipykernel_388/3762130755.py:15: SettingWithCopyWarning: A value is trying to be set on a copy of a slice from a DataFrame. Try using .loc[row_indexer,col_indexer] = value instead See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy filtered["ActivityStartDate"] = pd.to_datetime(filtered["ActivityStartDate"], errors='coerce') /tmp/ipykernel_388/3762130755.py:16: SettingWithCopyWarning: A value is trying to be set on a copy of a slice from a DataFrame. Try using .loc[row_indexer,col_indexer] = value instead See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy filtered["ResultMeasureValue"] = pd.to_numeric(filtered["ResultMeasureValue"], errors='coerce')|
|Adjust the code to plot two characteristics at the same time| now modify the code to ask for two characteristics|
| Fix errors| i am getting this error: No artists with labels found to put in legend. Note that artists whose label start with an underscore are ignored when legend() is called with no argument. |
| Wanted code adjusted to plot the characteristics in chronological order| modify the code to plot them in chronological order|
