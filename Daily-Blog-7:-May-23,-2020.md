**Summary** 

This was my final work period before submission, and I spent it coding one final feature to better the functionality of the site and make it unique. I created a "Search for a country" feature. Users can now find the country of their choice on the map. This is helpful to users who do not know where certain countries are located geographically.

**Use of Time and Resources**

Although this was only a 1 hour work period, I got a lot of work done because I was focussed. The first 15 minutes were spent creating the "submit" button, creating the input box, and organizing these two elements on my homepage. The final 45 minutes were allocated to creating a functioning sequential search to find the countries that users inputted and signalling them on the map. These signals are in the form of large black circles that flash onto the inputted country for 1 second. As usual, I used IDE brackets to complete this.

**Tasks**

Task 1. Search for a Country feature - 1 hr

Step 1. Code a submit button in HTML that when clicked, activates a function called "country". Also, create an input box with id "country". Place these two items on the homepage under the map. Also, create a 1 px black border around these two items.

Step 2. In the country function, create a variable called countryname, which fetches the inputted text using it's id. This is done with the following code: `countryname = document.getElementById("country").value`

Step 3. Use a for loop to loop through the JSON data containing all the countries. If the inputted country text matches any of the country names in the data, draw a circle into the map with the same latitude and longitude as the chosen country. To make the circle disappear after one second, use the setTimeout method to clear the layer that the circle was in after 1000 milliseconds (1000 milliseconds = 1 second). This is done with the following code:

`for (i = 0; i < data.length; i++) {`

                if(countryname==data[i]['Country_Region']){

                    L.circle([data[i]['Lat'],data[i]['Long_']],{color:'black',fillColor:'black',fillOpacity:0.5,radius:300000}).addTo(findcountry)

                    setTimeout(function clear(){findcountry.clearLayers();},1000)
                }


**Search for a Country Feature:**

![](https://github.com/DaveySeeman/dashboard/blob/master/DailyBlog7.png)

