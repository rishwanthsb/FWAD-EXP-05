# Ex.05 Complex Problem: Restaurant Website
## Date: 3.11.2026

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

<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden Restaurant</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fffaf2;
            color: #333;
        }

        /* HEADER */
        header {
            background-color: #5c2015;
            color: white;
            text-align: center;
            padding: 30px;
        }

        header h1 {
            font-size: 38px;
            letter-spacing: 3px;
        }

        header p {
            margin-top: 10px;
            color: #ffd9a0;
        }

        /* NAVIGATION */
        nav {
            background-color: #29201d;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            padding: 18px;
            gap: 45px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 18px;
            font-weight: bold;
        }

        nav a:hover {
            color: #ffb347;
        }

        /* BANNER */
        .banner {
            height: 350px;
            background:
            linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.5)),
            url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            padding: 50px;
            color: white;
        }

        .banner h2 {
            font-size: 45px;
            color: #ffd18b;
        }

        .banner p {
            font-size: 18px;
            margin-top: 15px;
        }

        /* COMMON SECTION */
        section {
            padding: 55px 8%;
            text-align: center;
        }

        .heading {
            font-size: 32px;
            color: #742b1c;
            margin-bottom: 30px;
        }

        /* HOME CARDS */
        .home-cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .home-card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #ddd;
        }

        .home-card img {
            width: 100%;
            height: 190px;
            object-fit: cover;
            border-radius: 10px;
        }

        .home-card h3 {
            margin: 15px;
            color: #742b1c;
        }

        /* MENU SECTION */
        #menu {
            background-color: #f5e9d8;
        }

        .menu-items {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .food {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 3px 10px #ccc;
        }

        .food img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .food h3 {
            color: #742b1c;
            margin: 12px;
        }

        .food p {
            padding: 0 10px 15px;
        }

        .price {
            color: #c15b18;
            font-weight: bold;
            font-size: 18px;
        }

        /* ADMINISTRATION */
        .team {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .member {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #ddd;
        }

        .member img {
            width: 150px;
            height: 150px;
            object-fit: cover;
            border-radius: 50%;
        }

        .member h3 {
            color: #742b1c;
            margin: 12px;
        }

        /* CONTACT */
        #contact {
            background-color: #f5e9d8;
        }

        .contact-box {
            background: white;
            max-width: 650px;
            margin: auto;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #ddd;
            line-height: 2.5;
        }

        /* FOOTER */
        footer {
            background-color: #29201d;
            color: white;
            text-align: center;
            padding: 30px;
        }

        footer h3 {
            color: #ffbd69;
            margin-bottom: 12px;
        }

        footer p {
            margin: 8px;
        }

        /* MOBILE DESIGN */
        @media(max-width: 768px) {
            .home-cards,
            .menu-items,
            .team {
                grid-template-columns: 1fr;
            }

            nav {
                gap: 20px;
            }

            .banner h2 {
                font-size: 30px;
            }
        }

    </style>
</head>

<body>

<!-- HEADER -->
<header id="home">
    <h1>SPICE GARDEN</h1>
    <p>Fresh Food | Great Taste | Happy Moments</p>
</header>

<!-- NAVIGATION -->
<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#administration">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<!-- BANNER -->
<div class="banner">
    <div>
        <h2>Welcome to Spice Garden!</h2>
        <p>Delicious food made with love.</p>
        <p>Enjoy 25% OFF on selected dishes this weekend!</p>
    </div>
</div>

<!-- HOME SECTION -->
<section>
    <h2 class="heading">Welcome to Our Restaurant</h2>

    <div class="home-cards">

        <div class="home-card">
            <img src="https://images.unsplash.com/photo-1547592180-85f173990554" alt="Special Food">
            <h3>Our Special Menu</h3>
            <p>Enjoy delicious meals prepared with fresh ingredients.</p>
        </div>

        <div class="home-card">
            <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0" alt="Restaurant Dining Table">
            <h3>Book a Table</h3>
            <p>Visit us with your family and friends for a wonderful meal.</p>
        </div>

        <div class="home-card">
            <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de" alt="Restaurant">
            <h3>Opening Hours</h3>
            <p>Monday - Friday: 10 AM - 10 PM</p>
            <p>Saturday - Sunday: 11 AM - 11 PM</p>
        </div>

    </div>
</section>

<!-- MENU SECTION -->
<section id="menu">
    <h2 class="heading">Our Delicious Menu</h2>

    <div class="menu-items">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add" alt="Veg Burger">
            <h3>Veg Burger</h3>
            <p>Fresh and tasty burger.</p>
            <p class="price">₹120</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38" alt="Pizza">
            <h3>Pizza</h3>
            <p>Cheesy Italian pizza.</p>
            <p class="price">₹250</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1" alt="Grilled Chicken">
            <h3>Grilled Chicken</h3>
            <p>Delicious grilled special.</p>
            <p class="price">₹280</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624" alt="Noodles">
            <h3>Noodles</h3>
            <p>Hot and spicy noodles.</p>
            <p class="price">₹150</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1512058564366-18510be2db19" alt="Fried Rice">
            <h3>Fried Rice</h3>
            <p>Fresh vegetable fried rice.</p>
            <p class="price">₹140</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe" alt="Salad">
            <h3>Fresh Salad</h3>
            <p>Healthy and fresh salad.</p>
            <p class="price">₹100</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd" alt="Cheese Burger">
            <h3>Cheese Burger</h3>
            <p>Special cheese burger.</p>
            <p class="price">₹180</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601" alt="Pasta">
            <h3>Pasta</h3>
            <p>Creamy Italian pasta.</p>
            <p class="price">₹200</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8" alt="Paneer Curry">
            <h3>Paneer Curry</h3>
            <p>Rich and tasty paneer curry.</p>
            <p class="price">₹190</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb" alt="Ice Cream">
            <h3>Ice Cream</h3>
            <p>Cold and creamy dessert.</p>
            <p class="price">₹80</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307" alt="Donut">
            <h3>Donut</h3>
            <p>Sweet chocolate donut.</p>
            <p class="price">₹90</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1546173159-315724a31696" alt="Fresh Juice">
            <h3>Fresh Juice</h3>
            <p>Refreshing fruit juice.</p>
            <p class="price">₹70</p>
        </div>

    </div>
</section>

<!-- ADMINISTRATION SECTION -->
<section id="administration">
    <h2 class="heading">Our Administration Team</h2>

    <div class="team">

        <div class="member">
            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Arun Kumar">
            <h3>Arun Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="member">
            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Priya">
            <h3>Priya</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="member">
            <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Rahul">
            <h3>Rahul</h3>
            <p>Head Chef</p>
        </div>

        <div class="member">
            <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Anitha">
            <h3>Anitha</h3>
            <p>Kitchen Supervisor</p>
        </div>

        <div class="member">
            <img src="https://randomuser.me/api/portraits/men/75.jpg" alt="Karthik">
            <h3>Karthik</h3>
            <p>Service Manager</p>
        </div>

        <div class="member">
            <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Divya">
            <h3>Divya</h3>
            <p>Customer Relations Officer</p>
        </div>

    </div>
</section>

<!-- CONTACT SECTION -->
<section id="contact">
    <h2 class="heading">Contact Us</h2>

    <div class="contact-box">

        <h3>Spice Garden Restaurant</h3>

        <p>Address: Chennai, Tamil Nadu, India</p>

        <p>Phone: +91 98765 43210</p>

        <p>Email: spicegarden@gmail.com</p>

        <p>Opening Hours: 10 AM - 10 PM</p>

    </div>
</section>

<!-- FOOTER -->
<footer>

    <h3>SPICE GARDEN</h3>

    <p>Thank you for visiting our restaurant!</p>

    <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>

    <p><strong>Designed and Developed by Rishwanth SB</strong></p>

</footer>

</body>
</html>


## OUTPUT:


<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/9545d68d-6f16-4c17-b61f-716131127554" />

<img width="1917" height="1013" alt="image" src="https://github.com/user-attachments/assets/9b42dc36-ca5b-4c13-8b59-1aa735829d58" />

<img width="1915" height="1015" alt="image" src="https://github.com/user-attachments/assets/3161cb78-a5f9-4bfe-9854-b51ff3b4bf5b" />

<img width="1916" height="961" alt="image" src="https://github.com/user-attachments/assets/a8800aae-232a-4e39-8519-7c461bf44185" />

<img width="1912" height="986" alt="image" src="https://github.com/user-attachments/assets/9f9bf44f-1aa1-49ad-b95a-639c2e487db9" />

<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/6570517e-f34e-44b9-a896-235500ad4a5b" />








## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
