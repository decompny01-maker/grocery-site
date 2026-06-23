# grocery-site
create repo
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>HM STORE</title>

<style>
body{font-family:Arial;margin:0;background:#f5f5f5}

header{
background:green;color:white;text-align:center;
padding:15px;font-size:26px;font-weight:bold;
}

.sub{text-align:center;background:#0a7a0a;color:white;padding:5px}

.container{display:flex;flex-wrap:wrap;justify-content:center;padding:10px}

.card{
background:white;width:200px;margin:10px;
border-radius:10px;overflow:hidden;
box-shadow:0 0 6px gray;text-align:center;
}

.card img{width:100%;height:120px;object-fit:cover}

button{
background:green;color:white;border:none;
padding:8px;width:100%;cursor:pointer;
}

.cart{
position:fixed;right:10px;top:100px;
background:white;width:260px;padding:10px;
box-shadow:0 0 10px gray;border-radius:10px;
}

.admin{
position:fixed;left:10px;top:100px;
background:white;width:220px;padding:10px;
box-shadow:0 0 10px gray;border-radius:10px;
}

input{width:90%;padding:5px;margin:5px}

</style>
</head>

<body>

<header>🛒 HM STORE</header>
<div class="sub">🚚 Delivery in 15 Minutes</div>

<!-- ADMIN PANEL -->
<div class="admin">
<h3>Admin Panel</h3>
<input id="name" placeholder="Item Name">
<input id="price" placeholder="Price">
<input id="img" placeholder="Image URL">
<button onclick="addProduct()">Add Product</button>
</div>

<!-- CART -->
<div class="cart">
<h3>Cart</h3>
<div id="cart"></div>
<h4 id="total">₹0</h4>

<button onclick="payUPI()">Pay via UPI</button>
</div>

<!-- PRODUCTS -->
<div class="container" id="products"></div>

<script>

let phone="9211617940"; // WhatsApp

let products=[
{name:"Rice",price:60,img:"https://images.unsplash.com/photo-1604908176997"},
{name:"Milk",price:30,img:"https://images.unsplash.com/photo-1563636619"},
{name:"Oil",price:150,img:"https://images.unsplash.com/photo-1600180758890"}
];

let cart=[];

function render(){
let html="";
products.forEach((p,i)=>{
html+=`
<div class="card">
<img src="${p.img}">
<h3>${p.name}</h3>
<p>₹${p.price}</p>
<button onclick="add(${i})">Add</button>
</div>`;
});
document.getElementById("products").innerHTML=html;
}
render();

function add(i){
cart.push(products[i]);
updateCart();
}

function updateCart(){
let html="";
let total=0;

cart.forEach(c=>{
html+=`<p>${c.name} - ₹${c.price}</p>`;
total+=c.price;
});

document.getElementById("cart").innerHTML=html;
document.getElementById("total").innerText="₹"+total;
}

// 💳 UPI PAYMENT (YOUR NUMBER FIXED)
function payUPI(){
let total=cart.reduce((a,b)=>a+b.price,0);

let upiID="9211617940@paytm"; // 👉 CHANGE THIS IF NEEDED
let name="HM STORE";

let url=`upi://pay?pa=${upiID}&pn=${name}&am=${total}&cu=INR`;
window.open(url);
}

// ➕ ADMIN ADD PRODUCT
function addProduct(){
let n=document.getElementById("name").value;
let p=+document.getElementById("price").value;
let i=document.getElementById("img").value;

products.push({name:n,price:p,img:i});
render();
}

</script>

</body>
</html>
