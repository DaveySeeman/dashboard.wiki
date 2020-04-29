**Summary:**

This 40 minute work period was focussed on completing milestone 2, creating navigation. This process took several steps outlined in the "tasks" section. The process required me to create two new pages: an about page, and a visuals page, which will now be added to my repo.

**Use of Time and Resources:**

For the first 10 minutes I created the two new pages and added them into this repo. The rest of the work period I spent on the nav bar. A very useful resource I used to code my animated nav bar was a piece of free sample code from codepen.io. The link is here: https://codepen.io/knyttneve/pen/LKrGBy. I modified the sample code and inserted it into my website, which took 10 minutes. To do this, I had to position the nav bar into my website and change the nav bar's labels. For the final 20 minutes, I had an issue that Nav bar's animations were not working because the sample code was originally created for only one page. The way I solved this problem is explained in step 4 of task 2.

**Tasks:**


Task 1: Two New Pages - 10 minutes

* Step 1. Create two new HTMl pages, one called visuals.html, and one called about.html.
* Step 2. Add these files to your "Covid-19" folder, and to your Github repo.

Task 2: Animated Nav Bar - 30 minutes

* Step 1. Code a basic nav bar with three buttons labeled "Home", "About", and,"Visuals". Each button takes the user to the page that matches the button's label when clicked. This can be achieved using the ,`<a>` tag. Put this nav bar on all three pages.
* Step 2. Code some CSS into the nav bar. Use the box-shadow property to add a shadow to the nav bar. Use border-radius to make the nav bar rounded on its edges. Position the nav bar to fit well on your page.
* Step 3. Code some sort of indicator to identify which page the user is on using CSS. I decided that this indicator would be a rounded, coloured rectangle below the page label on the nav bar. Using CSS, set the indicator to be visible if the "is-active" class is on. This is done with the following code: 

`.nav-item:not(.is-active):hover:before {`
  `opacity: 1;`
  `bottom: 0;`
`}`

* Step 4. Add "is-active" to one of the <a> hrefs in HTML, depending on the page the user is on. This can be done like so:
 ` <a href="#" class="nav-item is-active" active-color="orange">Home</a>`
* Step 5. Using javascript, make the CSS page indicator float into its position when a new page is selected. This can be done with the code shown below.

`const indicator = document.querySelector('.nav-indicator');`        
`const items = document.querySelectorAll('.nav-item');`

`function handleIndicator(el) {`
    `items.forEach(item => {`
        `item.classList.remove('is-active');`
        `item.removeAttribute('style');`
  `});`              
    `indicator.style.width = ${el.offsetWidth}px;`
    `indicator.style.left = ${el.offsetLeft}px;`
    `indicator.style.backgroundColor = el.getAttribute('active-color');`

    `el.classList.add('is-active');`
    `el.style.color = el.getAttribute('active-color');`
`}`       
`items.forEach((item, index) => {`
    `item.addEventListener('click', (e) => { handleIndicator(e.target)});`
    `item.classList.contains('is-active') && handleIndicator(item);`
`});`

**To see the newly improved nav bar in action, check out the video called "DailyBlog4.mov" in this repo because I could not find a way to insert videos into wikis.**