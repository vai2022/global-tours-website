<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Global Tours & Travel</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <nav>
        <h1>Global Tours</h1>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#domestic">Domestic</a></li>
            <li><a href="#international">International</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section id="home" class="hero">
    <h2>Explore The World With Us</h2>
    <p>Best Domestic & International Tour Packages</p>
    <button>Book Now</button>
</section>

<section id="domestic">
    <h2>Domestic Tours</h2>
    <div class="cards">
        <div class="card">
            <h3>Goa</h3>
            <p>3 Nights / 4 Days</p>
            <p>Starting ₹9,999</p>
        </div>
        <div class="card">
            <h3>Manali</h3>
            <p>4 Nights / 5 Days</p>
            <p>Starting ₹12,999</p>
        </div>
    </div>
</section>

<section id="international">
    <h2>International Tours</h2>
    <div class="cards">
        <div class="card">
            <h3>Dubai</h3>
            <p>5 Nights / 6 Days</p>
            <p>Starting ₹49,999</p>
        </div>
        <div class="card">
            <h3>Singapore</h3>
            <p>4 Nights / 5 Days</p>
            <p>Starting ₹59,999</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: info@globaltours.com</p>
    <p>Phone: +91 9876543210</p>
</section>

<footer>
    <p>© 2026 Global Tours & Travel. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>
</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
}

header {
    background: #0d3b66;
    color: white;
    padding: 15px 50px;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav ul {
    list-style: none;
    display: flex;
    gap: 20px;
}

nav ul li a {
    color: white;
    text-decoration: none;
}

.hero {
    background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e');
    background-size: cover;
    color: white;
    text-align: center;
    padding: 150px 20px;
}

.hero button {
    padding: 10px 20px;
    background: #f4a261;
    border: none;
    cursor: pointer;
}

section {
    padding: 60px 50px;
    text-align: center;
}

.cards {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.card {
    background: #f1f1f1;
    padding: 20px;
    width: 250px;
    border-radius: 10px;
}

footer {
    background: #0d3b66;
    color: white;
    text-align: center;
    padding: 15px;
}document.querySelector("button").addEventListener("click", function(){
    alert("Thank you for choosing Global Tours!");
});
