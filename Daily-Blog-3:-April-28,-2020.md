**Summary:** 
This was a 2 hour long work period I spend making some significant advancements on my dashboard. I created a feature that allows users to switch what data shows up on the map, whether it be confirmed cases, recovered cases, or deaths. I also set up an external CSS page so that all three of my pages will eventually look similar. My external CSS stylesheet will set the same page styling for all three pages so that my site looks uniform. For example, all my pages will have the same background colour. Right now, I am planning on using a light blue colour scheme, however, this might be changed in the future.

**Use of Time and Resources:**

For the first hour and 30 minutes, I used Javascript, HTMl, and Python to code a feature that allows users to change the type of data that they are seeing. The specific steps and skills used to create this are explained below.

I spent 20 minutes creating the external CSS page nearing the end of the work period. For the final 10 minutes, I coded some basic styling such as the light blue background and the bright red H1 text. I will probably change these colours in the future because I think that they distract users from the content.

**Tasks:**

1. Allow users to change the data that appears on the map. Users can control whether they are seeing confirmed cases data, recovered cases data, or deaths data. - 1 hr 30 minutes
* Step 1. Create three separate python documents to convert John Hopkins data into Javascript. One to convert confirmed cases data, One to convert recovered cases data, and one to convert deaths data.
* Step 2. In HTML, create a moveselect option menu and a submit button. The option menu will contain the options "confirmed", "deaths", and "recovered". When the submit button is clicked, a Javascript function called "submit" will activate. The function will retrieve what the user selected in the option box.
* Step 3. Javascript if statement checks if user selected "recovered". If so, recovered cases data is displayed. Do the same for the "confirmed" and "deaths" options.
* Step 4. All data should be added to a layerGroup instead of directly onto the map. This way, I could use the clearLayers() method to refresh the map if the user clicks the submit button again.


2. Create CSS Stylesheet and start to style website - 30 minutes:
* Step 1. Create a new file called dash.css and insert it into my "Covid-19" folder on the computer.
* Step 2. Using basic CSS attributes such and background-colour, start to style homepage. Make background colour aqua (light blue) and make h1 text red (using the colour attribute).
* Upload newly created stylesheet into Github repo.


**Site After Work Period:**
![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog3.png)