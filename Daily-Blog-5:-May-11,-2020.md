**Summary:**

This was a long, 3 hour work period that I spend creating a Javascript scatter plot graph using a basic looping algorithm.
I also made some minor CSS font changes. Overall, it was a valuable work period because I learned how to create scatter plot graphs in Javascript.

**Use of Time and Resources:**

I spent 5 minutes on CSS font changes at the beginning of the work period. For the next 25 minutes, I coded the HTML portion of the scatter plot graph. For the next hour I coded a looping algorithm to draw points from my data into the graph which shows the death count for different countries. These points would be labeled with their corresponding country's name. Once this was finished, I ran into a bug. My labels were not appearing at the same location as the points. After an hour of error checking, I realized that this happened because the coordinate plane in a Canvas is flipped (lower elements have higher y coordinates). I solved this problem by inverting the coordinates by the size of the canvas. For example, since the canvas was 480 pixels tall, I had to write: `480 - pointycoordinate`. For the final 30 minutes, I styled the graph using a gradient, and I added labels to the graph.

**Tasks**

Task 1. CSS Styling - 5 Mins

Step 1. (Only step) I changed `<h1>` and `<h3>` text to have the "monospace" font. This was done using the `font-family` method.

Task 2. Scatter Plot graph - 2 hrs 55 mins

Step 1. Create a canvas using the `<canvas>` tag. Put this canvas on the "Visuals" page.

Step 2. Using Javascript, create a function that draws points into the graph. Call this function drawgraph. The points represent Covid-19 deaths of various countries found in the data. Inside the function, use a looping algorithm to draw arcs in the form of circles into the graph based on the amount of deaths that the circle represents. For example, the circle for Italy is placed at the top of the graph because they have the most deaths. Above each point/circle there should be a label containing the country's name. Also, only draw countries that have more than 2,000 deaths so that the graph is not too crowded. This can be done with the following if statement: `if(data[i]["Deaths"]>2000){...}`

Step 3. In CSS add a linear gradient to the graph that is green at the bottom and red at the top. This is done with the `linear-gradient` method.

Step 4. Add horizontal and vertical axis title to the graph. Horizontal axis title is "countries". Vertical axis title is "Covid-19 deaths up until April 21, 2020". The vertical axis title must be rotated 90 degrees which is done using the code `transform: rotate(-90deg);`

Below is the scatter plot graph that was created today:

![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog5.png)