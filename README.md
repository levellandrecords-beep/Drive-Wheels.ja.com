<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drive-Wheels Car Rentals & Private Tours</title>

<style>

body{
font-family: Arial, sans-serif;
margin:0;
background:#f4f4f4;
}

header{
background:#000;
color:white;
padding:20px;
text-align:center;
}

header h1{
margin:0;
}

.container{
width:90%;
max-width:1100px;
margin:auto;
padding:20px;
}

.section{
background:white;
padding:20px;
margin-bottom:20px;
border-radius:8px;
box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

.vehicle{
border-bottom:1px solid #ddd;
padding:10px 0;
}

.vehicle:last-child{
border:none;
}

button{
background:#25D366;
color:white;
border:none;
padding:12px 20px;
border-radius:5px;
cursor:pointer;
}

button:hover{
opacity:0.9;
}

input, select{
width:100%;
padding:10px;
margin:10px 0;
border-radius:5px;
border:1px solid #ccc;
}

footer{
text-align:center;
padding:20px;
background:#000;
color:white;
}

.whatsapp{
display:inline-block;
margin-top:10px;
background:#25D366;
padding:12px 20px;
color:white;
text-decoration:none;
border-radius:5px;
}

</style>

</head>

<body>

<header>
<h1>Drive-Wheels Car Rentals & Private Tours</h1>
<p>Drive the Island Your Way</p>
</header>

<div class="container">

<div class="section">
<h2>Available Vehicles</h2>

<div class="vehicle">
<h3>Toyota Axio</h3>
<p>Price: JMD $9,000 / day</p>
</div>

<div class="vehicle">
<h3>Toyota Isis</h3>
<p>Price: JMD $15,000 / day</p>
</div>

</div>


<div class="section">
<h2>Rental Requirements</h2>
<ul>
<li>Minimum 3 years valid driver's license</li>
<li>Security deposit: JMD $15,000</li>
<li>Valid government ID</li>
</ul>
</div>


<div class="section">
<h2>Book Your Vehicle</h2>

<form>

<label>Name</label>
<input type="text" value="Kevin Bryan" required>

<label>Phone</label>
<input type="tel" value="8765049803" required>

<label>Select Vehicle</label>
<select>
<option>Toyota Axio - $9,000</option>
<option>Toyota Isis - $15,000</option>
</select>

<label>Pickup Date</label>
<input type="date" value="2026-03-10">

<label>Return Date</label>
<input type="date" value="2026-03-17">

<label>Upload Driver License</label>
<input type="file">

<button type="submit">Confirm Booking</button>

</form>

</div>


<div class="section">
<h2>Payment</h2>
<p>Pay deposit securely (Stripe / PayPal integration coming soon)</p>

<button>Pay Deposit</button>
</div>


<div class="section">
<h2>Contact Us</h2>

<p>Book instantly on WhatsApp</p>

<a class="whatsapp"
href="https://wa.me/1876363843"
target="_blank">
Chat on WhatsApp: 876-363-843
</a>

</div>

</div>

<footer>
<p>© 2026 Drive-Wheels Car Rentals & Private Tours</p>
</footer>

</body>
</html>
