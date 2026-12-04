---
layout: post
title: About
permalink: /about/
comments: true
gallery_images:
  - Pumpkin.jpg
  - Cherry.jpg
  - Tower.jpg
  - Cart.jpg
  - Me.jpg
  - Car.jpg
  - deer.jpg
  - Lobster.jpg
  - bunny.jpg
  - mom.jpg
  - Disney.jpg
  - Costume.jpg
 
---

<!-- markdownlint-disable MD033 -->

## As a conversation Starter

Here are some places I have lived.

<comment>
Flags are made using Wikipedia images
</comment>

<!-- The OCS grid grammar styles the container; JavaScript uses its id to add locations. -->
<div class="ocs__grid ocs__grid--card" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    // 1. Make a connection to the HTML container defined in the HTML div
    var container = document.getElementById("grid_container"); // This container connects to the HTML div

    // 2. Define a JavaScript object for our http source and our data rows for the Living in the World grid
    var http_source = "https://upload.wikimedia.org/wikipedia/commons/";
    var living_in_the_world = [
        {"flag": "0/01/Flag_of_California.svg", "greeting": "Hey", "description": "California - forever"},
        {"flag": "/f/f7/Flag_of_Texas.svg", "greeting": "howdy", "description": "texas - 2 years"},
       
    ];

    // 3a. The OCS card grid adjusts its columns to the available space.

    // 3b. Build grid items inside of our container for each row of data
    for (const location of living_in_the_world) {
        // Create a grid cell for each location
        var gridItem = document.createElement("div");
        gridItem.className = "ocs__grid-cell";
        // Add "img" HTML tag for the flag
        var img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail";
        img.src = http_source + location.flag; // concatenate the source and flag
        img.alt = location.flag + " Flag"; // add alt text for accessibility

        // Add "p" HTML tag for the description
        var description = document.createElement("p");
        description.textContent = location.description; // extract the description

        // Add "p" HTML tag for the greeting
        var greeting = document.createElement("p");
        greeting.textContent = location.greeting;  // extract the greeting

        // Append img and p HTML tags to the grid item DIV
        gridItem.appendChild(img);
        gridItem.appendChild(description);
        gridItem.appendChild(greeting);

        // Append the grid item DIV to the container DIV
        container.appendChild(gridItem);
    }
</script>

### Journey through Life

Here is what I did at those places

- I was born in texas at a younge age and came to california
- I went to oak valley middle school 
- 🏫 Del norte im a junior


### What I watch in my free time
- In  my free time I watch anime here are my favorites 
- Bleach: Watched it maybe 2 years ago its one of my favorites because of the storyline 
- Blue lock: its about soccer and a persons goal to strive to the top its one of my favorites because its pretty new and there isnt that many animes like it
- Jjba: A clasic this is in multiple parts following diffrent people this is my all time favorite because of the artstyle and the action that goes on in it.

### Culture, Family, and Fun

I love my family I enjoy card games, sports, and board games.

- I am Irish and italian 
- My dads side is the italian my last name is diloreto so thats where i got it from
- my moms side is the Irish thats the reason my beard if you look at it up close is red
- for fun I play videogames, volleyball, basketball, and soccer with my friends
- I like open world type videogames or turn based games like dnd
- when I grow up I want to follow my dads footsteps and become a computer engineer 
- I got a honda civic touring once i got my license and i love it!



<comment>
Gallery of Pics
</comment>
{% comment %}
Assign the one-per-line front matter list for the gallery iteration.
{% endcomment %}
{% assign gallery_images = page.gallery_images %}
<div class="ocs__grid ocs__grid--gallery">
  {% comment %}
  Render one OCS thumbnail for each filename in the list.{% endcomment %}
  {% for image in gallery_images %}
  <div class="ocs__grid-cell">
    <div class="ocs__image-frame ocs__image-frame--cover ocs__image-frame--thumbnail">
      <img src="{{site.baseurl}}/images/about/{{image}}" alt="Image {{forloop.index}}">
    </div>
  </div>
  {% endfor %}
</div>
