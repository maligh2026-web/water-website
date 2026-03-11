<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AquaPure Premium Water</title>

<style>

body{
margin:0;
font-family:Arial, Helvetica, sans-serif;
background:#f4f9ff;
color:#333;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 60px;
background:#0077ff;
color:white;
}

header h1{
margin:0;
font-size:28px;
}

nav a{
color:white;
margin-left:25px;
text-decoration:none;
font-weight:bold;
}

.hero{
background:linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.4)),
url("https://images.unsplash.com/photo-1564419320461-6870880221ad");
background-size:cover;
background-position:center;
height:80vh;
display:flex;
align-items:center;
justify-content:center;
flex-direction:column;
color:white;
text-align:center;
}

.hero h2{
font-size:50px;
margin:0;
}

.hero p{
font-size:20px;
margin:10px 0 20px;
}

.btn{
background:#00c2ff;
border:none;
padding:14px 28px;
color:white;
font-size:16px;
border-radius:6px;
cursor:pointer;
}

.section{
padding:70px 40px;
text-align:center;
}

.products{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:30px;
}

.card{
background:white;
width:260px;
padding:20px;
border-radius:12px;
box-shadow:0 6px 15px rgba(0,0,0,.1);
}

.card img{
width:100%;
}

.card button{
margin-top:10px;
background:#0077ff;
color:white;
border:none;
padding:10px 20px;
border-radius:5px;
cursor:pointer;
}

.about{
background:#eaf3ff;
}

.order-form{
max-width:500px;
margin:auto;
text-align:left;
}

.order-form input,
.order-form select,
.order-form textarea{
width:100%;
padding:12px;
margin:8px 0;
border-radius:5px;
border:1px solid #ccc;
}

.order-form button{
width:100%;
background:#0077ff;
color:white;
border:none;
padding:14px;
font-size:16px;
border-radius:6px;
}

.payment{
display:flex;
justify-content:center;
gap:30px;
flex-wrap:wrap;
margin-top:20px;
}

.payment div{
background:white;
padding:15px 30px;
border-radius:8px;
box-shadow:0 4px 10px rgba(0,0,0,.1);
}

footer{
background:#0077ff;
color:white;
text-align:center;
padding:25px;
margin-top:40px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:15px 20px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
}

</style>
</head>

<body>

<header>

<h1>💧 AquaPure</h1>

<nav>
<a href="#">Home</a>
<a href="#products">Products</a>
<a href="#about">About</a>
<a href="#order">Order</a>
</nav>

</header>

<section class="hero">

<h2>Premium Purified Water</h2>
<p>Clean • Fresh • Safe Drinking Water</p>
<button class="btn" onclick="document.getElementById('order').scrollIntoView()">Order Now</button>

</section>

<section class="section" id="products">

<h2>Our Products</h2>

<div class="products">

<div class="card">
<img src="https://cdn-icons-png.flaticon.com/512/728/728093.png">
<h3>500ml Bottle</h3>
<p>Best for travel</p>
<button onclick="orderProduct('500ml Bottle')">Order</button>
</div>

<div class="card">
<img src="https://cdn-icons-png.flaticon.com/512/728/728093.png">
<h3>1.5L Bottle</h3>
<p>Perfect daily hydration</p>
<button onclick="orderProduct('1.5L Bottle')">Order</button>
</div>

<div class="card">
<img src="https://cdn-icons-png.flaticon.com/512/728/728093.png">
<h3>19L Water Can</h3>
<p>Home & office supply</p>
<button onclick="orderProduct('19L Water Can')">Order</button>
</div>

</div>

</section>

<section class="section about" id="about">

<h2>About AquaPure</h2>

<p>
AquaPure delivers premium purified water using modern filtration and mineral balancing technology.
Our mission is to provide healthy, safe and refreshing water for homes and offices.
</p>

</section>

<section class="section" id="order">

<h2>Place Your Order</h2>

<div class="order-form">

<input type="text" placeholder="Your Name">

<input type="tel" placeholder="Phone Number">

<select id="product">
<option>500ml Bottle</<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/b862435d-a0b9-40ab-8cdf-d0e65e29620c" />
>
<option>1.5L Bottle</<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/6d95e7d7-8d19-4870-b6ec-6340bf83aaa4" />
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/00e94ff6-30f9-4831-a94d-9828789d4186" />
>
<option>19L Water Can</![Uploading image.png…]()
>
</select>

<input type="number" placeholder="Quantity">

<textarea placeholder="Delivery Address"></textarea>

<button>Submit Order</button>

</div>

</section>

<section class="section">

<h2>Payment Methods</h2>

<div class="payment">

<div>💳 Bank Transfer</divxyz>
<div>📱 Easypaisa</03479276675>
<div>📲 JazzCash</03295136358>
<div>💵 Cash on Delivery</div>

</div>

</section>

<footer>

<p>© 2026 AquaPure Premium Water</p>
<p>Sialkot Pakistan | Phone: +92 3295136358</p>

</footer>

<a class="whatsapp" href="https://wa.me/923000000000">WhatsApp Order</a>

<script>

function orderProduct(product){
document.getElementById("product").value = product;
document.getElementById("order").scrollIntoView();
}

</script>

</body>
</html>
