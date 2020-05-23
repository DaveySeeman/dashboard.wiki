**Summary:**

This was an exiting, 2 hour work period that I spent on both bug fixing and adding a choropleth map graph into my website. I am proud of some innovative changes I made to the choropleth graph so that it is different from the example one.

**Use of Time and Resources:**

I spent half the work period (1 hour) on fixing the bug where US and Canada deaths and recovered cases do not hold a value. The method I used to do this is explained in the tasks section of this blog. For the next 30 minutes, I followed the tutorial on game of 5 to add a choropleth map graph into my website. The following 20 minutes of this period was spent making the graph look unique using CSS and Javascript. The next 5 minutes was allocated to adding some instructions to my index.html page (explained below). I also spent 5 minutes at the end of the work period changing some of the file names. My "about.html" file was changed to "choropleth.html" because the choropleth graph was placed on that page. Also visuals.html was changed to graph.html.

**Tasks:**

Task 1. Fix error where US and Canada show no "Recovered Cases" or "deaths" - 1 hour

The US and Canada did not show "Recovered Cases" or "deaths" in my index.html map graph because the data did not contain latitudes and longitudes for the full country. To make each of the red circles in my index.html map display the full Canada and US data rather than the data split up into provinces, I had to add a fake latitude and longitude for the full country. I used 55,-100 for Canada and 35,-100 for the US. 

Step 1. Manually create circles for Canada and America using the fake latitudes and longitudes: `L.circle([55,-100],{color:'red',fillColor:'#f03',fillOpacity:0.5,radius:65940}).addTo(layergroup).bindPopup('Canada : 13188')
                L.circle([35,-100],{color:'red',fillColor:'#f03',fillOpacity:0.5,radius:376020}).addTo(layergroup).bindPopup('US : 75204')`
Step: 2. Add the following code in convert.py so that no Canadian provinces or American States show up: 
`if (int(deaths) > 0 and str(country)!="US" and str(country)!="Canada"): #create circles`

Task 2. Choropleth Map Graph - 50 minutes

Step 1. Follow the instructions on the Game of 5 video to code a chorpleth map graph and place it on the about.html page. Make sure to add `provs =` into the "cloropleth.geojson" file. 

Step 2. Customize colours in map to go from light orange to dark red using javascript if statements. Also, customize the popups that contain death counts of various provinces to become bold, red `h1` text by adding the following code: `layer.bindPopup('<center><h3 style="color:black; font-family:monospace;">Deaths:</h3><b><h1 style="color:red;">'+feature.properties.deaths+'</h1></b></center>');`

Finished Choropleth Map:

![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog6.png)

Task 3. Instructions on Index.html - 5 minutes

Step 1. Add the words,"Choose a data type" into index.html so that users know to choose either "recovered", "deaths", or "confirmed" if they want to see data show up. Also, create a border around this text so that it pops out towards users.

Task 4. File Names - 5 minutes

Step 1. Change visuals.html to graph.html. Change about.html to choropleth.html because the choropleth graph is placed on this page. 

Step 2. Due to the file name changes, some changes must be made to the navbar. Replace navbar page label "About"  to instead be, "In Canada". Change the page label, "Visuals" to become, "Graph".