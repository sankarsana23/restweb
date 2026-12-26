# Ex.07 Restaurant Website
## Date:26/12/2026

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
Publish the website in the given URL.

## PROGRAM:
```
home.html
<html>
<head>
    <title>CRAVE - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
        <h1>CRAVE</h1>
        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>
    <main>
        <div class="box">

            <h2>Welcome to CRAVE</h2>

            <h3>Where Every Bite Becomes a Memory</h3>

            <img src="images.jpg" alt="CRAVE Restaurant">

            <p>
                Experience the joy of delicious food and wonderful moments.
            </p>
            <p>
                At CRAVE, we bring together taste, quality and comfort
                to make every dining experience special.
            </p>

        </div>

    </main>

    <footer>

        <p> &copy; 2026  |   SANKARSANA (26014567)</p>

    </footer>

</body>

</html>

home.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}


header {
    background-color: darkolivegreen;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 30px;
}

.navigation a {
    color: FloralWhite;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 1.5px;
    padding: 8px 4px;
}

.navigation a:hover {
    color: goldenrod;
    border-bottom: 2px solid;
}




main {
    padding: 40px 20px;
}

.box {
    width: 600px;
    margin: auto;
    background-color: ivory;
    padding: 25px;
    border: 2px solid goldenrod;
    border-radius: 10px;
}

.box h2 {
    color: darkolivegreen;
    font-size: 30px;
    margin: 10px;
}

.box h3 {
    color: goldenrod;
    font-size: 17px;
    font-weight: normal;
    margin: 10px;
}

.box img {
    width: 400px;
    height: 220px;
    object-fit: cover;
    border: 2px solid goldenrod;
    border-radius: 8px;
    margin: 15px;
}

.box p {
    font-size: 16px;
    line-height: 1.5;
    margin: 10px;
}

footer {
    background-color: darkolivegreen;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

menu.html
<html>
<head>
    <title>CRAVE - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>
    <header>
        <h1>CRAVE</h1>
        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>
    </header>
    <main>
        <h1>Our Menu</h1>
        <p class="tagline">Delicious Moments, Served Fresh</p>
        <div class="menu-container">

            <div class="food">
                <img src="pizza.jpg" alt="Margherita Pizza">
                <h3>Margherita Pizza</h3>
                <p>Rs.249</p>
            </div>

            <div class="food">
                <img src="pasta.jpg" alt="White Sauce Pasta">
                <h3>White Sauce Pasta</h3>
                <p>Rs.229</p>
            </div>

            <div class="food">
                <img src="lasagna.jpg" alt="Veg Lasagna">
                <h3>Veg Lasagna</h3>
                <p>Rs.249</p>
            </div>

            <div class="food">
                <img src="bruschetta.jpg" alt="Bruschetta">
                <h3>Bruschetta</h3>
                <p>Rs.159</p>
            </div>

            <div class="food">
                <img src="brownie.jpg" alt="Chocolate Brownie">
                <h3>Chocolate Brownie</h3>
                <p>Rs.129</p>
            </div>

            <div class="food">
                <img src="coffee.jpg" alt="Iced Coffee">
                <h3>Iced Coffee</h3>
                <p>Rs.149</p>
            </div>
        </div>
    </main>
    <footer>
        <p> &copy; 2026  |   Harini Shree S  (26014130)</p>
    </footer>
</body>
</html>

menu.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}


header {
    background-color: darkolivegreen;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 25px;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    padding: 8px;
}

.navigation a:hover {
    color: gold;
}

main {
    padding: 30px 20px;
}

main h1 {
    color: darkolivegreen;
    font-size: 38px;
    margin-bottom: 5px;
}

.tagline {
    color: goldenrod;
    font-style: italic;
    margin-bottom: 30px;
}

.menu-container {
    width: 900px;
    max-width: 95%;
    margin: auto;
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.food {
    background-color: white;
    border: 2px solid goldenrod;
    border-radius: 10px;
    padding: 12px;
    width: 250px;
}

.food img {
    width: 100%;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
    border: 2px;
}

.food h3 {
    color: darkolivegreen;
    margin: 12px 0 5px;
    font-size: 18px;
}

.food p {
    color: goldenrod;
    font-size: 17px;
    font-weight: bold;
    margin: 5px;
}


footer {
    background-color: darkolivegreen;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

admin.html
<html>

<head>
    <title>CRAVE - Our Team</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <header>

        <h1>CRAVE</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <main>

        <h2>Meet Our Team</h2>

        <p class="tagline">The People Behind CRAVE</p>

        <div class="members">

            <div class="member">
                <img src="harini.jpeg" alt="Founder">
                <h3>Harini Shree</h3>
                <p>Founder</p>
            </div>

            <div class="member">
                <img src="nari.jpg" alt="Co-Founder">
                <h3>Nari</h3>
                <p>Co-Founder</p>
            </div>

            <div class="member">
                <img src="ko.jpg" alt="CEO">
                <h3>Kobar</h3>
                <p>CEO</p>
            </div>

        </div>

        <div class="members">

            <div class="member">
                <img src="mona.jpg" alt="Manager">
                <h3>Mona</h3>
                <p>Manager</p>
            </div>

            <div class="member">
                <img src="puchi.jpg" alt="Marketing Manager">
                <h3>Kattupoochi</h3>
                <p>Marketing Manager</p>
            </div>

            <div class="member">
                <img src="eli.jpg" alt="Head Chef">
                <h3>Ramee</h3>
                <p>Head Chef</p>
            </div>

            <div class="member">
                <img src="cow.jpg" alt="Assistant Chef">
                <h3>Muttapoochi</h3>
                <p>Assistant Chef</p>
            </div>

        </div>

    </main>

    <footer>

        <p> &copy; 2026  |   SANKARSANA  (26014567)</p>

    </footer>

</body>

</html>

admin.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}


header {
    background-color: darkolivegreen;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    margin: 12px;
    font-size: 15px;
}


main h2 {
    font-size: 30px;
    margin-bottom: 5px;
}

.tagline {
    color: darkgoldenrod;
    font-style: italic;
    margin: 25px;
}


.members {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin: 15px auto;
}

.member {
    width: 180px;
    padding: 12px;
    border: 2px solid goldenrod;
    border-radius: 18px;
    background-color: ivory;
}

.member img {
    width: 120;
    height: 120px;
    border-radius: 12px;
    margin: 15px;
}

.member h3 {
    font-size: 17px;
    margin: 10px 0 5px;
}

.member p {
    font-size: 14px;
    margin: 5px;
    color: darkgoldenrod;
}


footer {
    background-color: darkolivegreen;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

contact.html
<html>

<head>
    <title>CRAVE - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>

    <header>

        <h1>CRAVE</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <div class="contact">

        <h2>Contact Us</h2>

        <p>We Would Love to Welcome You!</p>

        <img src="restaurant.png" width="500" alt="CRAVE Restaurant">

        <h2>Visit Us</h2>

        <p>Address: Chennai, Tamil Nadu</p>

        <p>Phone: +91 98765 43210</p>

        <p>Email: crave@gmail.com</p>

        <p>Opening Hours: 10:00 AM - 10:00 PM</p>

    </div>


    <footer>

        <p> &copy; 2026  |  SANKARSANA AGM  (26014567)</p>

    </footer>

</body>

</html>

contact.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}



header {
    background-color: darkolivegreen;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    margin: 12px;
    font-size: 15px;
}


.contact {
    width: 55%;
    margin: 20%;
    padding: 8px;
    border: 3px solid goldenrod;
    border-radius: 20px;
    box-sizing: border-box;
    margin-left: 23%;
}

.contact h2 {
    font-size: 26px;
    margin: 15px;
}

.contact p {
    font-size: 16px;
    line-height: 1.5;
    margin: 10px;
}

.contact img {
    width: 55%;
    height: 200px;
    border-radius: 15px;
    margin: 15px;
}


footer {
    background-color: darkolivegreen;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}
```

## OUTPUT:
<img width="2096" height="1168" alt="image" src="https://github.com/user-attachments/assets/f6d5233b-fd9a-414e-b819-16600fa9a4e9" />
<img width="2096" height="1168" alt="image" src="https://github.com/user-attachments/assets/11ba75f9-c0f6-49bb-8d31-b6b0750a79de" />
<img width="2096" height="1168" alt="image" src="https://github.com/user-attachments/assets/6dd51c07-f43d-4c1b-b404-84c3c0e22f9d" />

<img width="2096" height="1168" alt="image" src="https://github.com/user-attachments/assets/a9d8f6db-0219-4817-94ba-83920bab2194" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
