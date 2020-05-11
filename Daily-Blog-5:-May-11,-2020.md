**Summary:**

This was a long, 3 hour work period that I spend creating a Javascript scatter plot graph using a basic looping algorithm.
I also made some minor CSS font changes. Overall, it was a valuable work period because I learned how to create scatter plot graphs in Javascript.

**Use of Time and Resources:**

I spent 5 minutes on CSS font changes at the beginning of the work period. For the next 25 minutes, I coded the HTML portion of the scatter plot graph. Next, for hour I coded a looping algorithm to draw points from my data into the graph. These points would be labeled with the country name. Once this was finished, I run into a bug. My labels were not appearing at the same location as the points. After an hour of error checking, I realized that this happened because the coordinate plane in a Canvas is flipped (lower elements have a higher y coordinate). I solved this problem by inverting the coordinates by the size of the canvas. For example, since the canvas was 480 pixels tall, I had to write: `480 - pointycoordinate`. For the final 30 minutes, I styled the graph using a gradient, and I added labels to the graph.

**Tasks**

1. CSS Styling - 5 Mins
