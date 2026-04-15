# Donmilli<love> <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Don Milli Haircuts</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #0f0f0f;
    color: white;
}

header {
    background: black;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    color: gold;
}

nav a {
    color: white;
    margin: 0 10px;
    text-decoration: none;
}

.hero {
    height: 90vh;
    background: url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70') center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h2 {
    font-size: 40px;
    background: rgba(0,0,0,0.6);
    padding: 20px;
    border-radius: 10px;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 12px 25px;
    background: gold;
    color: black;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
}

.section {
    padding: 50px 20px;
    text-align: center;
}

.pricing {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.card {
    background: #1a1a1a;
    margin: 15px;
    padding: 20px;
    border-radius: 10px;
    width: 250px;
}

.gallery img {
    width: 250px;
    margin: 10px;
    border-radius: 10px;
}

footer {
    background: black;
    padding: 20px;
    text-align: center;
}

/* WhatsApp Floating Button */
.whatsapp {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: green;
    padding: 15px;
    border-radius: 50%;
    color: white;
    font-size: 20px;
    text-decoration: none;
}
</style>
</head>

<body>

<header>
    <h1>Don Milli Haircuts</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <div>
        <h2>Sharp Cuts. Clean Finish.</h2>
        <a href="https://wa.me/2348104486453" class="btn">Book Now</a>
    </div>
</section>

<section class="section" id="services">
    <h2>Our Services</h2>
    <div class="pricing">
        <div class="card">
            <h3>Haircut</h3>
            <p>₦2,000</p>
        </div>
        <div class="card">
            <h3>Haircut + Beard</h3>
            <p>₦3,500</p>
        </div>
        <div class="card">
            <h3>Home Service</h3>
            <p>₦5,000</p>
        </div>
    </div>
</section>

<section class="section gallery" id="gallery">
    <h2>Our Work</h2>
    <img src="https://images.unsplash.com/photo-1599351431202-1e0f0137899a">
    <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438">
    <img src="https://images.unsplash.com/photo-1605497788044-5a32c7078486">
</section>

<section class="section" id="contact">
    <h2>Contact Us</h2>
    <p>📞 +234 810 448 6453</p>
    <p>📍 Lagos, Nigeria</p>
</section>

<footer>
    <p>© 2026 Don Milli Haircuts</p>
</footer>

<a href="https://wa.me/2348104486453" class="whatsapp">💬</a>

</body>
</html>
