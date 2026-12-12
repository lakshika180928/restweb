# Ex.06 Complex Problem: Restaurant Website
## Date:12/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
home.html
```

<html>
<head>
  <title>Home</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>
<div class="content">
  <h1>S&amp;L RESTAURANT</h1>
  <h2>The taste of India!</h2>
  <p><i>"Taste the Luxury, Feel the Love."</i></p>
  <p>Cooked with Tradition, Served with Pride,Unforgettable Flavours in Every Bite.</p>
</div>
 

  <div class="photos">
    <img src="photo.jpeg">
    <img src="dining.png">
  </div>

  <footer>S LAKSHIKA - (26019050)</footer>
</body>
</html>
```
menu.html
```


<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>MENU</h1>

  <div class="cards">
  <div class="card"><img src="briyani.png"><h3>Biryani</h3><p>Rs. 220</p></div>
  <div class="card"><img src="chicken65.png"><h3>Chicken 65</h3><p>Rs. 180</p></div>
  <div class="card"><img src="parotta.png"><h3>Parotta</h3><p>Rs. 60</p></div>
  <div class="card"><img src="paneer.png"><h3>Butter Chicken</h3><p>Rs. 240</p></div>
  <div class="card"><img src="dosa.png"><h3>Dosa</h3><p>Rs. 80</p></div>
  <div class="card"><img src="grill.png"><h3>Tandoori Chicken</h3><p>Rs. 260</p></div>
  <div class="card"><img src="jamun.png"><h3>Gulab Jamun</h3><p>Rs. 70</p></div>
  <div class="card"><img src="payasam.png"><h3>Payasam</h3><p>Rs. 90</p></div>
  <div class="card"><img src="thokku.png"><h3>Chilli Parotta</h3><p>Rs. 280</p></div>
  <div class="card"><img src="fried.png"><h3>Chicken Rice</h3><p>Rs. 110</p></div>
  <div class="card"><img src="rasamalai.png"><h3>Rasamalai</h3><p>Rs. 70</p></div>
  <div class="card"><img src="ice.png"><h3>Ice Cream</h3><p>Rs. 90</p></div>
</div>
</div>

  <footer>S LAKSHIKA (26019050)</footer>
</body>
</html>
```
admin.html
```
<html>
<head>
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>ADMINISTRATION TEAM</h1>

  <div class="cards">
    <div class="card"><img src="rest.jpeg"><h3>S Lakshika</h3><p>CEO</p></div>
    <div class="card"><img src="ruthraj.png"><h3>Ruthraj</h3><p>Marketing Manager</p></div>
    <div class="card"><img src="dhoni.png"><h3>Dhoni</h3><p>Operations Manager</p></div>
    <div class="card"><img src="jadeja.png"><h3>Jadeja</h3><p>HR Manager</p></div>
    <div class="card"><img src="dube.png"><h3>Dube</h3><p>Executive Chef</p></div>
    <div class="card"><img src="rohit.png"><h3>Rohit</h3><p>Customer Service Manager</p></div>
  </div>

  <footer> S LAKSHIKA - (26019050)</footer>
</body>
</html>
```
contact.html
```


<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>CONTACT</h1>

  <div class="content">
    <h2>Visit us at:</h2>
    <p>S&L Restaurant<br>
       45, Gandhi Road,<br>
       Anna Nagar,Chennai<br>
       Tamil Nadu-600040,<br>
       India</p>

    <h2>Phone:</h2>
    <p>+91 6381952036</p>

    <h2>Email ID:</h2>
    <p>s.lakshika1809@gmail.com</p>
  </div>

  <footer>S LAKSHIKA- (26019050)</footer>
</body>
</html>
```
home.css
```
body {
    background-color: black;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    font-family: Arial;
    text-align: center;
    margin: 0;
}

nav {
    background-color: lavender;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 40px;
    align-items: center;
    flex-direction:row;
    flex-wrap: wrap;
    text-align: center;
    margin: 20px 20px 0 auto;
    border: 2px solid;
    width:100%;
  

}
nav a {
  margin: 0 20px;
  color: darkblue;
}

h1 {
  font-family: 'Great Vibes',cursive;
  font-size: 80px;
  color: chartreuse;
  margin: 20px;
}

.content {
  padding: 20px;
}
.content h2 {
    color: white;
}

.content p {
    color: white;
}

.photos {
  text-align: center;
}
.photos img {
  width: 300px;
  height: 300px;
  object-fit: cover;
  margin: 5px;
}

footer {
  background-color: gray;
  text-align: center;
  padding: 5px;
  color: black;
}
```
menu.css
```
body {
    background-color: black;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    font-family: Arial;
    text-align: center;
    margin: 0;
}
h1 {
    background-color: plum;
    color: purple;
    padding: 20px;
}

h2 {
    color: magenta;
}

nav {
    background-color: lavender;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 40px;
    align-items: center;
    flex-direction:row;
    flex-wrap: wrap;
    text-align: center;
    margin: 20px 20px 0 auto;
    border: 2px solid;
    width:100%;
  

}

nav a {
    color: dusty palevioletred;
    text-decoration: none;
    margin:0 20px;
}

p {
    font-size: 25px;
    color: blue;
}

h3 {
    color: white;
}

img {
    width: 250px;
    height: 180px;
}

form {
    background-color: beige;
    padding: 25px;
    margin: 20px;
}

input {
    padding: 10px;
    width: 200px;
}

button {
    background-color: brown;
    color: white;
    padding: 10px 25px;
    border: none;
}

footer {
    background-color: gray;
    color: black;
    padding: 10px;
    margin-top: 30px;
}

.menu-container {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    gap: 40px;
    flex-wrap: wrap;
}

.menu-item {
    text-align: center;
    padding: 15px;
}

.menu-item img {
    width: 250px;
    height: 180px;
}

.cards {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
}

.card {
    width: 250px;
    text-align: center;
    padding: 10px;
}

.card img {
    width: 250px;
    height: 180px;
    object-fit: cover;
}
```
admin.css
```
body {
    background-color: black;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    font-family: Arial;
    text-align: center;
    margin: 0;
}


h1 {
    background-color: aqua;
    color: blue;
    padding: 20px;
}

h2 {
    color: magenta;
}

nav {
    background-color: lavender;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 40px;
    align-items: center;
    flex-direction:row;
    flex-wrap: wrap;
    text-align: center;
    margin: 20px 20px 0 auto;
    border: 2px solid;
    width:100%;
  

}

nav a {
    color: dusty palevioletred;
    text-decoration: none;
    margin:0 20px;
}

p {
    font-size: 25px;
    color: blue;
}

h3 {
    color: white;
}

img {
    width: 250px;
    height: 180px;
}

form {
    background-color: beige;
    padding: 25px;
    margin: 20px;
}

input {
    padding: 10px;
    width: 200px;
}

button {
    background-color: brown;
    color: white;
    padding: 10px 25px;
    border: none;
}

footer {
    background-color: gray;
    color: black;
    padding: 10px;
    margin-top: 30px;
}

.menu-container {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    gap: 40px;
    flex-wrap: wrap;
}

.menu-item {
    text-align: center;
    padding: 15px;
}

.menu-item img {
    width: 250px;
    height: 180px;
}
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
    justify-items: center;
    padding: 20px;
}
.card {
    width: 250px;
    text-align: center;
    padding: 10px;
}

.card img {
    width: 250px;
    height: 180px;
    object-fit: cover;
}

```
contact.css
```
body {
    background-color: black;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    font-family: Arial;
    text-align: center;
    margin: 0;
}

nav {
    background-color: lavender;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 40px;
    align-items: center;
    flex-direction:row;
    flex-wrap: wrap;
    text-align: center;
    margin: 20px 20px 0 auto;
    border: 2px solid;
    width:100%;
  

}

nav a {
  margin: 0 20px;
  color: darkblue;
}

h1 {
  font-size: 80px;
  color: gold;
  margin: 20px;
}

.content {
  padding: 20px;
}
.content h2 {
    color: white;
}

.content p {
    color: white;
}

footer {
  background-color: gray;
  text-align: center;
  padding: 5px;
  color: black;
}
```


## OUTPUT:
![alt text](<Screenshot (181).png>)
![alt text](<Screenshot (182).png>)
![alt text](<Screenshot (183).png>)
![alt text](<Screenshot (184).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
