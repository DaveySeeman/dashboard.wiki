**Summary:**
During this work period at home I changed the data from the example data, taken on March 22, 2020 to more recent data taken on April 21, 2020. This process required me to use data wrangling. 

**Use of Time and Resources:** This was a 45 minute work period. For the first 30 minutes of the work period, I followed the steps on Mr. Hoel's "Milestone #1" video to replace the data and modify convert.py (the steps to do this are explained in the tasks section below). After these 30 minutes I had a problem, my map was not showing up, and my console signified that there was a syntax error in my index.html. For the final 15 minutes I used error checking to figure out that the problem was that I was using the wrong element numbers in my templist.

**Tasks:**

1. Retrieve and Wrangle data - 20 minutes

I retrieved the data from the Johns Hopkins dialy reports of covid-19. I then wrangled this data to remove all commas. Also some data did not contain latitude and longitude. I removed this data too.

2. Modify convert.py - 25 minutes

I modified convert.py to contain the proper element numbers in my templist. I also changed the line fi=open("03-22-2019),"r") to fi = open("04-21-2020.csv","r") so that the new data file is opened instead of the old one. I then ran the new convert.py in my covid-19 file's terminal. The terminate wrote out 233 markers into the leaf.txt file, which I copy-pasted into my index.html.

**Before Work Period:**

![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog2%231.png)

**After Work Period**

![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog2%232.png)