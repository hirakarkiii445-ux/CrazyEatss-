<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Crazy Eatss! 🎀</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 font-family:Poppins,sans-serif;
 color:#713b54;
 background:#fff5f8;
}
:root{
 --pink:#f6c4d7;
 --dark:#a33d68;
 --light:#fff0f5;
 --white:#fffafb;
}
body:before{
 content:"";
 position:fixed;
 inset:0;
 z-index:-2;
 background:
 linear-gradient(#fff4f4c9,#fff4f4d9),
 url("https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=1400")
 center/cover fixed;
}
body:after{
 content:"";
 position:fixed;
 inset:0;
 z-index:-1;
 pointer-events:none;
 background-image:radial-gradient(#d86b9420 1px,transparent 1px);
 background-size:22px 22px;
}
.announcement{
 background:#9d4166;
 color:white;
 text-align:center;
 padding:10px;
 font-size:11px;
 letter-spacing:2px;
}
header{
 position:sticky;
 top:0;
 z-index:10;
 background:#fff8f8ed;
 backdrop-filter:blur(12px);
 padding:15px 5%;
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 border-bottom:1px solid #f4d6e1;
}
.logo{
 font:700 24px 'Playfair Display',serif;
 color:var(--dark);
}
nav{display:flex;gap:18px}
nav a{
 text-decoration:none;
 font-size:12px;
 font-weight:600;
 color:#82445e;
}
.cart-link{
 background:#f5d4e1;
 border-radius:30px;
 padding:10px 13px;
 text-decoration:none;
 color:#963e65;
 font-size:12px;
}
.hero{
 margin:22px auto;
 width:93%;
 min-height:430px;
 border-radius:25px;
 overflow:hidden;
 display:grid;
 grid-template-columns:1fr 1fr;
 background:#f6d6e2;
 box-shadow:0 10px 30px #a33d6815;
}
.hero-text{
 padding:35px;
 align-self:center;
}
.hero-text small{
 letter-spacing:3px;
 font-size:10px;
 color:#a34870;
 font-weight:bold;
}
h1{
 font:700 clamp(38px,6vw,68px)/1.12 'Playfair Display',serif;
 color:#963d64;
 margin:20px 0;
}
h1 em{color:#d76b95}
.hero-text p{
 font-size:13px;
 line-height:1.9;
 margin-bottom:25px;
}
.btn{
 display:inline-block;
 background:#b94e78;
 color:white;
 padding:13px 24px;
 border-radius:30px;
 border:0;
 text-decoration:none;
 font-size:12px;
 font-weight:bold;
}
.hero img{
 width:100%;
 height:100%;
 min-height:430px;
 object-fit:cover;
}
.marquee{
 text-align:center;
 padding:20px 5px;
 font:italic 19px 'Playfair Display',serif;
 color:#ae5278;
}
.section{
 padding:55px 6%;
 text-align:center;
}
.label{
 color:#ce7195;
 font-size:11px;
 letter-spacing:3px;
 font-weight:bold;
}
.section h2{
 font:700 38px 'Playfair Display',serif;
 color:#963d64;
 margin:10px 0;
}
.subtitle{
 font-size:12px;
 color:#946c7e;
 margin-bottom:25px;
}
.filters{
 display:flex;
 flex-wrap:wrap;
 justify-content:center;
 gap:8px;
 margin-bottom:30px;
}
.filters button{
 border:1px solid #edc1d2;
 background:#fffafa;
 color:#974366;
 padding:10px 17px;
 border-radius:30px;
 font-size:11px;
 font-weight:600;
}
.filters button.active,
.filters button:hover{
 background:#b94e78;
 color:white;
}
.food-grid{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:20px;
 text-align:left;
}
.food-card{
 background:#fffdfd;
 border-radius:19px;
 overflow:hidden;
 border:1px solid #f2dce5;
 box-shadow:0 8px 22px #9e486a13;
 transition:.3s;
}
.food-card:hover{transform:translateY(-5px)}
.food-card img{
 width:100%;
 height:185px;
 object-fit:cover;
 display:block;
}
.food-info{padding:16px}
.food-info h3{
 font:600 19px 'Playfair Display',serif;
 color:#87425f;
}
.food-info p{
 font-size:11px;
 color:#987b89;
 line-height:1.7;
 min-height:38px;
 margin-top:6px;
}
.food-bottom{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:5px;
 margin-top:12px;
}
.price{font-weight:bold;color:#bd4f7b}
.add{
 background:#f6dce7;
 color:#943e64;
 border:0;
 padding:10px 13px;
 border-radius:20px;
 font-size:11px;
 font-weight:bold;
}
.add:hover{background:#b94e78;color:white}
.cart-section{
 padding:55px 6%;
 background:#f8dfe9e8;
}
.cart-box{
 max-width:750px;
 margin:auto;
 background:#fffafa;
 border-radius:22px;
 padding:25px;
}
.cart-box h2{
 text-align:center;
 font:700 29px 'Playfair Display',serif;
 color:#963d64;
 margin-bottom:20px;
}
.cart-item{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 padding:13px 0;
 border-bottom:1px solid #f3dce5;
 font-size:12px;
}
.qty{display:flex;align-items:center;gap:8px}
.qty button{
 background:#f5d6e3;
 color:#913d62;
 border:0;
 padding:6px 10px;
 border-radius:8px;
}
.total{
 text-align:right;
 line-height:2.3;
 margin-top:20px;
}
.total h2{font-size:24px}
.clear{
 background:#f8e1e9;
 color:#a34369;
 border:0;
 border-radius:20px;
 padding:10px 15px;
}
.about{
 padding:65px 20px;
 text-align:center;
}
.about p{
 max-width:520px;
 margin:15px auto;
 font-size:13px;
 line-height:2;
 color:#896477;
}
footer{
 background:#914061;
 color:white;
 text-align:center;
 padding:40px 15px;
 line-height:2.2;
}
footer h2{
 font:700 30px 'Playfair Display',serif;
}
@media(max-width:650px){
 header{padding:13px 3%}
 nav{gap:10px}
 nav a{font-size:10px}
 .logo{font-size:18px}
 .hero{grid-template-columns:1fr}
 .hero-text{padding:30px 23px}
 .hero img{height:250px;min-height:250px}
 .food-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
 .food-card img{height:135px}
 .food-info{padding:11px}
 .food-info h3{font-size:16px}
 .food-info p{font-size:10px}
 .add{font-size:9px;padding:8px}
 .price{font-size:13px}
 .section h2{font-size:30px}
}
@media(max-width:350px){
 .food-grid{grid-template-columns:1fr}
}
</style>
</head>

<body>

<div class="announcement">
🎀 PRETTY FOOD • HAPPY MOOD • LOTS OF LOVE ♡
</div>

<header>
<div class="logo">Crazy Eatss! 🎀</div>
<nav>
<a href="#home">Home</a>
<a href="#menu">Menu</a>
<a href="#about">About</a>
</nav>
<a href="#cart" class="cart-link">🛍️ <span id="navCount">0</span></a>
</header>

<section class="hero" id="home">
<div class="hero-text">
<small>WELCOME TO OUR LITTLE FOOD WORLD ♡</small>
<h1>Eat pretty.<br><em>Feel happy.</em></h1>
<p>Life is short, eat something delicious! A little sweetness, a little spice and a whole lot of love.</p>
<a href="#menu" class="btn">EXPLORE MENU ♡</a>
</div>
<img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=900" alt="Delicious burger">
</section>

<div class="marquee">♡ GOOD FOOD IS ALWAYS A GOOD IDEA ♡</div>

<section class="section" id="menu">
<div class="label">MADE WITH LOVE 🎀</div>
<h2>Our Yummy Menu</h2>
<p class="subtitle">Find your favourite little happiness!</p>

<div class="filters" id="filters"></div>
<div class="food-grid" id="foodGrid"></div>
</section>

<section class="cart-section" id="cart">
<div class="cart-box">
<h2>Your Little Shopping Bag 🛍️</h2>
<div id="cartItems">Your bag is waiting for some love! ♡</div>
<div class="total">
<h3>Items: <span id="count">0</span></h3>
<h2>Total: Rs. <span id="total">0</span></h2>
<button class="clear" onclick="clearCart()">Clear Bag ♡</button>
</div>
</div>
</section>

<section class="about" id="about">
<div class="label">A LITTLE ABOUT US</div>
<h2 class="section-title">Made with Love ♡</h2>
<p>Welcome to Crazy Eatss! Your cute little food destination. From cheesy burgers to dreamy desserts and refreshing drinks, there's something for every craving!</p>
</section>

<footer>
<h2>Crazy Eatss! 🎀</h2>
<p>Pretty food. Happy mood. ♡</p>
<p>Thank you for visiting our little world!</p>
<p>© 2026 Crazy Eatss!</p>
</footer>

<script>

const foods = [

{name:"Cheesy Crush",cat:"Burgers",price:250,desc:"Juicy cheesy burger with fresh veggies.",img:"photo-1568901346375-23c9450c58cd"},
{name:"Chicken Love",cat:"Burgers",price:220,desc:"Crispy chicken with yummy sauce.",img:"photo-1550547660-d9450f859349"},
{name:"Double Trouble",cat:"Burgers",price:320,desc:"Double patty, double happiness.",img:"photo-1571091718767-18b5b1457add"},
{name:"Classic Burger",cat:"Burgers",price:200,desc:"Classic burger with fresh lettuce.",img:"photo-1568901346375-23c9450c58cd"},

{name:"Pizza Paradise",cat:"Pizza",price:450,desc:"Cheesy pizza loaded with toppings.",img:"photo-1513104890138-7c749659a591"},
{name:"Cheese Burst",cat:"Pizza",price:500,desc:"Extra cheese for cheese lovers.",img:"photo-1571407970349-bc81e7e96d47"},
{name:"Veggie Pizza",cat:"Pizza",price:350,desc:"Fresh veggies and delicious cheese.",img:"photo-1579751626657-72bc17010498"},
{name:"Little Pizza",cat:"Pizza",price:180,desc:"Small pizza, big happiness.",img:"photo-1565299624946-b28f40a0ae38"},

{name:"Golden Fries",cat:"Snacks",price:150,desc:"Crispy golden potato fries.",img:"photo-1573080496219-bb080dd4f877"},
{name:"Cheese Balls",cat:"Snacks",price:180,desc:"Crunchy cheesy little bites.",img:"photo-1548340748-6d98a0b4b2c3"},
{name:"Chicken Nuggets",cat:"Snacks",price:220,desc:"Golden crispy chicken bites.",img:"photo-1562967914-608f82629710"},
{name:"Onion Rings",cat:"Snacks",price:160,desc:"Crunchy onion rings.",img:"photo-1639024471283-03518883512d"},

{name:"Chocolate Cake",cat:"Desserts",price:250,desc:"Rich chocolate dreamy cake.",img:"photo-1578985545062-69928b1d9587"},
{name:"Strawberry Cake",cat:"Desserts",price:280,desc:"Sweet strawberry cream cake.",img:"photo-1565958011703-44f9829ba187"},
{name:"Brownie Bliss",cat:"Desserts",price:180,desc:"Soft chocolate brownie.",img:"photo-1606313564200-e75d5e30476c"},
{name:"Waffle Love",cat:"Desserts",price:220,desc:"Delicious waffles with toppings.",img:"photo-1562376552-0d160a2f238d"},

{name:"Strawberry Shake",cat:"Drinks",price:180,desc:"Creamy strawberry milkshake.",img:"photo-1572490122747-3968b75cc699"},
{name:"Chocolate Shake",cat:"Drinks",price:200,desc:"Rich and creamy chocolate shake.",img:"photo-1577805947697-89e18249d767"},
{name:"Iced Coffee",cat:"Drinks",price:160,desc:"Chilled coffee for happy days.",img:"photo-1461023058943-07fcbe16d735"},
{name:"Blue Mojito",cat:"Drinks",price:150,desc:"Refreshing blue fruity drink.",img:"photo-1513558161293-cdaf765edfd4"},

{name:"Coca Cola",cat:"Cold Drinks",price:80,desc:"Chilled fizzy cola.",img:"photo-1554866585-cd94860890b7"},
{name:"Orange Fizz",cat:"Cold Drinks",price:80,desc:"Refreshing orange soda.",img:"photo-1621506289937-a8e4df240d0b"},
{name:"Lemon Soda",cat:"Cold Drinks",price:100,desc:"Fresh fizzy lemon drink.",img:"photo-1513558161293-cdaf765edfd4"},
{name:"Sprite",cat:"Cold Drinks",price:80,desc:"Cool refreshing lemon-lime soda.",img:"photo-1625772299848-391b6a87d7b3"}

];

let cart = {};
let categories = ["All","Burgers","Pizza","Snacks","Desserts","Drinks","Cold Drinks"];

function makeFilters(){
 const box=document.getElementById("filters");
 categories.forEach((cat,i)=>{
  const b=document.createElement("button");
  b.textContent=cat==="All"?"All ♡":cat;
  if(i===0)b.classList.add("active");
  b.onclick=()=>{
   document.querySelectorAll(".filters button").forEach(x=>x.classList.remove("active"));
   b.classList.add("active");
   showFoods(cat);
  };
  box.appendChild(b);
 });
}

function showFoods(category="All"){
 const grid=document.getElementById("foodGrid");
 grid.innerHTML="";
 foods.forEach((food,index)=>{
  if(category!=="All" && food.cat!==category)return;
  const card=document.createElement("div");
  card.className="food-card";
  const img=document.createElement("img");
  img.src="https://images.unsplash.com/"+food.img+"?w=600&auto=format&fit=crop";
  img.alt=food.name;
  img.loading="lazy";
  img.onerror=()=>{img.style.display="none";};
  const info=document.createElement("div");
  info.className="food-info";
  const h=document.createElement("h3");
  h.textContent=food.name+" ♡";
  const p=document.createElement("p");
  p.textContent=food.desc;
  const bottom=document.createElement("div");
  bottom.className="food-bottom";
  const price=document.createElement("span");
  price.className="price";
  price.textContent="Rs. "+food.price;
  const button=document.createElement("button");
  button.className="add";
  button.textContent="+ Add to Bag";
  button.onclick=()=>addToCart(index);
  bottom.append(price,button);
  info.append(h,p,bottom);
  card.append(img,info);
  grid.appendChild(card);
 });
}

function addToCart(index){
 const food=foods[index];
 if(cart[index])cart[index].qty++;
 else cart[index]={...food,qty:1};
 updateCart();
}

function changeQty(index,n){
 cart[index].qty+=n;
 if(cart[index].qty<=0)delete cart[index];
 updateCart();
}

function updateCart(){
 const box=document.getElementById("cartItems");
 box.innerHTML="";
 let count=0,total=0;

 Object.keys(cart).forEach(index=>{
  const item=cart[index];
  count+=item.qty;
  total+=item.price*item.qty;

  const row=document.createElement("div");
  row.className="cart-item";

  const name=document.createElement("span");
  name.textContent=item.name+" — Rs. "+item.price;

  const controls=document.createElement("div");
  controls.className="qty";

  const minus=document.createElement("button");
  minus.textContent="−";
  minus.onclick=()=>changeQty(index,-1);

  const quantity=document.createElement("span");
  quantity.textContent=item.qty;

  const plus=document.createElement("button");
  plus.textContent="+";
  plus.onclick=()=>changeQty(index,1);

  controls.append(minus,quantity,plus);
  row.append(name,controls);
  box.appendChild(row);
 });

 if(count===0)box.textContent="Your bag is waiting for some love! ♡";

 document.getElementById("count").textContent=count;
 document.getElementById("total").textContent=total;
 document.getElementById("navCount").textContent=count;
}

function clearCart(){
 cart={};
 updateCart();
}

makeFilters();
showFoods();
updateCart();

</script>
</body>
</html>


