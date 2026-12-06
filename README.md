# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
home
<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Unavagam </title>

    <style>
        body {
            background-image: url("https://images.unsplash.com/photo-1414235077428-338989a2e8c0");
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            background-repeat: no-repeat;
            font-family: Arial, sans-serif;
            margin: 0;
        }

        header {
            background-color: rgba(48, 48, 48, 0.95);
            color: white;
            text-align: center;
            padding: 25px;
        }

        header h1 {
            margin: 0;
            font-size: 35px;
        }

        nav {
            background-color: rgba(48, 48, 48, 0.95);
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-weight: bold;
        }

        nav a:hover {
            color: #858379;
        }

        main {
            background-color: rgba(255, 253, 231, 0.93);
            margin: 30px;
            padding: 30px;
            border-radius: 10px;
        }

        h2 {
            color: #303030;
            text-align: center;
            border-bottom: 2px solid #f5d900;
            padding-bottom: 10px;
        }

        p {
            font-size: 17px;
            line-height: 1.7;
            text-align: justify;
        }

        ul {
            font-size: 17px;
            line-height: 2;
        }

        .welcome {
            text-align: center;
            font-size: 20px;
            font-weight: bold;
        }

        footer {
            background-color: rgba(48, 48, 48, 0.97);
            color: white;
            text-align: center;
            padding: 15px;
        }

        footer p {
            text-align: center;
            margin: 5px;
        }
    </style>
</head>

<body>

    <header>
        <h1>SAVEETHA UNAVAGAM</h1>
        <p class="welcome">Good Food, Great Memories!</p>
    </header>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>

    <main>

        <h2>WELCOME TO SAVEETHA UNAVAGAM</h2>

        <p>
            Welcome to Saveetha Unavagam! We are a restaurant created with
            the aim of providing delicious, fresh and quality food to
            everyone. We believe that food brings people together and
            creates wonderful memories.
        </p>

        <h2>ABOUT OUR HOTEL</h2>

        <p>
            Saveetha Unavagam offers a wide range of traditional South
            Indian and popular Indian dishes. Our menu includes idly,
            dosa, parotta, chapati, biriyani, chicken rice, chicken 65,
            mandhi rice and delicious desserts.
        </p>

        <p>
            We focus on food quality, cleanliness, customer satisfaction
            and friendly service. Our goal is to provide a comfortable
            dining experience for students, families and food lovers.
        </p>

        <h2>OUR ACHIEVEMENTS</h2>

        <ul>
            <li>Recognised for maintaining good food quality.</li>
            <li>Appreciated for friendly customer service.</li>
            <li>Known for offering a variety of Indian dishes.</li>
            <li>Committed to maintaining cleanliness and hygiene.</li>
            <li>Focused on customer satisfaction and continuous improvement.</li>
        </ul>

        <h2>OUR SPECIALITIES</h2>

        <ul>
            <li>Traditional South Indian food.</li>
            <li>Freshly prepared biriyani and chicken dishes.</li>
            <li>Affordable meals for students and families.</li>
            <li>Comfortable dining environment.</li>
            <li>Quality ingredients and friendly service.</li>
        </ul>

        <h2>OUR VISION</h2>

        <p>
            Our vision is to become a trusted restaurant known for
            delicious food, excellent service and customer satisfaction.
            We aim to continuously improve and serve our customers
            with care.
        </p>

    </main>

    <footer>
        <p>Designed by M. LITHISH ADITHYA</p>
        <p>&copy; 2026 SAVEETHA UNAVAGAM</p>
    </footer>

</body>
</html>

menu
<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Unavagam - Menu</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #fc7034;
        }

        header {
            background-color: #e96965ae;
            text-align: center;
            padding: 12px;
            font-size: 25px;
            font-weight: bold;ss
        }

        nav {
            background-color:black
            padding: 20px;
            text-align : center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        h2 {
            text-align: center;
            color: #333;
            margin-top: 25px;
        }

        .menu {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 38px;
            padding: 20px 26px;
        }

        .food {
            background-color: #e9e8d9;
            padding: 15px;
            text-align: center;
            border-radius: 5px;
            box-shadow: 0 3px 8px #c4b000;
        }

        .food img {
            width: 100%;
            height: 118px;
            object-fit: cover;
            border-radius: 5px;
        }

        .food h3 {
            color: #333;
            font-size: 16px;
        }

        .food p {
            font-weight: bold;
        }

        footer {
            background-color: #303030;
            color: white;
            text-align: center;
            padding: 15px;
        }

        @media (max-width: 900px) {
            .menu {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 500px) {
            .menu {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

    <header>
        SAVEETHA UNAVAGAM
    </header>

    <nav>
        <a href="foodweb.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <h2>OUR FOOD MENU</h2>

    <div class="menu">

        <div class="food">
            <img src="images/homemade-ice-cream-recipe.jpg">
            <h3>ICE CREAM</h3>
            <p>₹140</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1512058564366-18510be2db19?w=400">
            <h3>CHICKEN RICE</h3>
            <p>₹990</p>
        </div>

        <div class="food">
            <img src=images/biriyani.jpg>
            <h3>BIRIYANI</h3>
            <p>₹1100</p>
        </div>

        <div class="food">
            <img src="images/chapathi.jpg">
            <h3>CHAPATI</h3>
            <p>₹200</p>
        </div>

        <div class="food">
            <img src="images/chicken 65.jpg">
            <h3>CHICKEN 65</h3>
            <p>₹800</p>
        </div>

        <div class="food">
            <img src="images/momos.jpg">
            <h3>MOMOS</h3>
            <p>₹250</p>
        </div>

        <div class="food">
            <img src="images/pizza.jpg">
            <h3>PIZZAS</h3>
            <p>₹450</p>
        </div>

        <div class="food">
            <img src="images/parotta.jpg">
            <h3>PAROTTA</h3>
            <p>₹100</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=400">
            <h3>IDLY</h3>
            <p>₹50</p>
        </div>

        <div class="food">
            <img src="images/dosa.jpg">
            <h3>DOSAI</h3>
            <p>₹80</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=400">
            <h3>SAMOSA</h3>
            <p>₹40</p>
        </div>

        <div class="food">
            <img src="images/burger.jpg">
            <h3>BURGER</h3>
            <p>₹180</p>
        </div>

    </div>

    <footer>
        <p>Designed by M. LITHISH ADITHYA</p>
        <p>© 2026 SAVEETHA UNAVAGAM</p>
    </footer>

</body>
</html>
administration
<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Unavagam - Administration</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #f58300;
        }

        header {
            background-color: #f54a00;
            text-align: center;
            padding: 12px;
            font-size: 25px;
            font-weight: bold;
        }

        nav {
            background-color: #303030;
            padding: 20px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        h2 {
            text-align: center;
            color: #333;
            margin-top: 25px;
        }

        .team {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
            padding: 25px;
        }

        .person {
            background-color: #e9e8d9;
            padding: 15px;
            text-align: center;
            border-radius: 5px;
            box-shadow: 0 3px 8px #c4b000;
        }

        .person img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 5px;
        }

        .person h3 {
            color: #333;
        }

        .person p {
            font-weight: bold;
        }

        footer {
            background-color: #303030;
            color: white;
            text-align: center;
            padding: 15px;
        }

        @media (max-width: 700px) {
            .team {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>

<body>

    <header>
        SAVEETHA UNAVAGAM
    </header>

    <nav>
        <a href="foodweb.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
        <a href="register.html">Register</a>
    </nav>

    <h2>OUR ADMINISTRATION</h2>

    <div class="team">

        <div class="person">
            <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=400">
            <h3>chris</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="person">
            <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?w=400">
            <h3>steve</h3>
            <p>Head Chef</p>
        </div>

        <div class="person">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?w=400">
            <h3>anne</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="person">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=400">
            <h3>ali</h3>
            <p>Accounts Manager</p>
        </div>

        <div class="person">
            <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?w=400">
            <h3>david</h3>
            <p>Human Resources Manager</p>
        </div>

        <div class="person">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=400">
            <h3>tony</h3>
            <p>Customer Relations Manager</p>
        </div>

    </div>

    <footer>
        <p>Designed by M. LITHISH ADITHYA</p>
        <p>© 2026 SAVEETHA UNAVAGAM</p>
    </footer>

</body>
</html>

contact

<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Unavagam - Contact Us</title>

    <style>
        body {
            background-color: #f57f00;
            font-family: Arial, sans-serif;
            margin: 0;
        }

        header {
            background-color: #303030;
            color: white;
            text-align: center;
            padding: 25px;
        }

        header h1 {
            margin: 0;
            font-size: 35px;
        }

        nav {
            background-color: #303030;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f5d900;
        }

        .contact-container {
            background-color: #fffde7;
            margin: 40px auto;
            padding: 35px;
            width: 75%;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: #303030;
        }

        .contact-details {
            font-size: 18px;
            line-height: 2.2;
        }

        .contact-details strong {
            color: #303030;
        }

        footer {
            background-color: #303030;
            color: white;
            text-align: center;
            padding: 15px;
        }

        footer p {
            margin: 5px;
        }
    </style>
</head>

<body>

    <header>
        <h1>SAVEETHA UNAVAGAM</h1>
        <p>Good Food, Great Memories!</p>
    </header>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
        <a href="register.html">REGISTER</a>
    </nav>

    <div class="contact-container">

        <h2>CONTACT US</h2>

        <p>
            We are happy to hear from you! Contact Saveetha Unavagam
            for reservations, enquiries, feedback and suggestions.
        </p>

        <div class="contact-details">

            <p>
                <strong>Restaurant Name:</strong>
                Saveetha Unavagam
            </p>

            <p>
                <strong>Address:</strong>
                Saveetha Unavagam, Saveetha Engineering College,
                Chennai, Tamil Nadu, India.
            </p>

            <p>
                <strong>Phone:</strong>
                +91 98765 43210
            </p>

            <p>
                <strong>Email:</strong>
                saveethaunavagam@example.com
            </p>

            <p>
                <strong>Opening Hours:</strong>
                Monday - Sunday: 9:00 AM - 10:00 PM
            </p>

        </div>

    </div>

    <footer>
        <p>Designed by M. LITHISH ADITHYA</p>
        <p>&copy; 2026 SAVEETHA UNAVAGAM</p>
    </footer>

</body>
</html>


# OUTPUT:
<img width="1917" height="1077" alt="home" src="https://github.com/user-attachments/assets/182b84b5-f57a-40c3-aa5c-5f92637243ba" />
<img width="1917" height="1077" alt="menu" src="https://github.com/user-attachments/assets/5baff64e-279d-40d6-88dc-e2d51d9f6133" />
<img width="1917" height="1076" alt="adminisdtration" src="https://github.com/user-attachments/assets/e01846a1-38fb-4242-a6f9-861f967d2af6" />
<img width="1917" height="1077" alt="contact us" src="https://github.com/user-attachments/assets/ddea232d-e8eb-4af0-a007-7c8e8ad81ef5" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
