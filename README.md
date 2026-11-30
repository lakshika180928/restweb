# Ex.06 Complex Problem: Restaurant Website
## Date:30/11/2026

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
    <img src="c:\Users\acer\Downloads\WhatsApp Image 2026-11-26 at 10.12.50 PM.jpeg">
    <img src="c:\Users\acer\Downloads\S&L Restaurant_ Warm Modern Dining.png">
  </div>

  <footer>S LAKSHIKA - (26019050)</footer>
</body>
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
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 221933.png"><h3>Biryani</h3><p>Rs. 220</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222118.png"><h3>Chicken 65</h3><p>Rs. 180</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222153.png"><h3>Parotta</h3><p>Rs. 60</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222444.png"><h3>Butter Chicken</h3><p>Rs. 240</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222415.png"><h3>Dosa</h3><p>Rs. 80</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222228.png"><h3>Tandoori Chicken</h3><p>Rs. 260</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222255.png"><h3>Gulab Jamun</h3><p>Rs. 70</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 222326.png"><h3>Payasam</h3><p>Rs. 90</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-27 094953.png"><h3>Chilli Parotta</h3><p>Rs. 280</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-27 095041.png"><h3>Chicken Rice</h3><p>Rs. 110</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-27 095238.png"><h3>Rasamalai</h3><p>Rs. 70</p></div>
  <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-27 095214.png"><h3>Ice Cream</h3><p>Rs. 90</p></div>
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
    <div class="card"><img src="c:\Users\acer\Downloads\WhatsApp Image 2026-11-24 at 1.16.51 PM (1).jpeg"><h3>S Lakshika</h3><p>CEO</p></div>
    <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 223403.png"><h3>Ruthraj</h3><p>Marketing Manager</p></div>
    <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 223252.png"><h3>Dhoni</h3><p>Operations Manager</p></div>
    <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 223333.png"><h3>Jadeja</h3><p>HR Manager</p></div>
    <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 223439.png"><h3>Dube</h3><p>Executive Chef</p></div>
    <div class="card"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-26 223508.png"><h3>Rohit</h3><p>Customer Service Manager</p></div>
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
  margin: 0;
  font-family: Georgia, serif;
  background-color: pink;
  background-image: url("background.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: paleturquoise;
  border: 2px solid black;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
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
  margin: 0;
  font-family: Georgia, serif;
  background-color: pink;
  background-image: url("background.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: paleturquoise;
  border: 2px solid black;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: darkblue;
}

h1 {
  font-size: 80px;
  color: mediumvioletred;
  margin: 20px;
}

.cards {
  display: flex;
  gap: 15px;
  padding: 20px;
}
.card {
  background-color: beige;
  color: black;
  text-align: center;
  padding: 15px;
  border-radius: 10px;
  flex: 1;
}
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

footer {
  background-color: gray;
  text-align: center;
  padding: 5px;
  color: black;
}
```
admin.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  background-color: pink;
  background-image: url("background.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: paleturquoise;
  border: 2px solid black;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: darkblue;
}

h1 {
  font-size: 80px;
  color: magenta;
  margin: 20px;
}

.cards {
  display: flex;
  gap: 15px;
  padding: 20px;
}
.card {
  background-color: beige;
  color: black;
  text-align: center;
  padding: 15px;
  border-radius: 10px;
  flex: 1;
}
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

footer {
  background-color: gray;
  text-align: center;
  padding: 5px;
  color: black;
}
```
contact.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  background-color: pink;
  background-image: url("background.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: paleturquoise;
  border: 2px solid black;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: darkblue;
}

h1 {
  font-size: 80px;
  color: skyblue;
  margin: 20px;
}

.content {
  padding: 20px;
}

footer {
  background-color: gray;
  text-align: center;
  padding: 5px;
  color: black;
}
```


## OUTPUT:
![alt text](<Screenshot (76).png>)
![alt text](<Screenshot (77).png>)
![alt text](<Screenshot (78).png>)
![alt text](<Screenshot (79).png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
