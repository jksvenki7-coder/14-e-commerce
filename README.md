# 14-e-commerce<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JKS Group of Business - Multi Service</title>
<style>
body{background:#141a24;color:#c8d8e4;font-family:sans-serif;margin:0;}
header{background:#1b375f;color:#79e8d4;padding:16px 0 13px 0;text-align:center;font-size:2em;font-weight:bold;}
nav{display:flex;justify-content:center;gap:13px;padding:13px 0;background:#152435;}
nav button{background:transparent;border:2px solid #8df6e6;color:#96f1ff;font-size:1em;padding:8px 24px;border-radius:7px;cursor:pointer;font-weight:bold;}
nav button.active,nav button:hover{background:#8df6e666; color:#1b375f;}
main{max-width:470px;margin:30px auto;padding:22px 2vw;background:#1a283b;border-radius:14px;min-height:300px;}
.hide{display:none;}
h2{color:#ffd900; margin-bottom:14px; margin-top:0;}
.folder-bar,.subfolder-bar{display:flex;justify-content:center;gap:16px;flex-wrap:wrap;}
.folder-btn,.subfolder-btn{background:#253b5a;border:2px solid #ffd900;border-radius:12px;padding:15px 28px;color:#ffd900;font-weight:700;font-size:1.02em;cursor:pointer;transition:background .2s;}
.folder-btn:hover,.folder-btn.active,.subfolder-btn.active,.subfolder-btn:hover{background:#ffd900;color:#182c30;}
.back-btn{margin:20px 0 3px 0;padding:8px 23px;border-radius:8px;border:none;cursor:pointer;background:#ffd900;color:#182c30;}
#section-title{text-align:center;color:#ffd900; margin:12px 0 4px;}
.products-list .prod-item{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;padding:10px 8px;background:#273d61;border-radius:8px;}
.cart-box{margin-top:30px;background:#203456;padding:19px 16px;border-radius:10px;}
.cart-list{list-style-type:none;margin:0 0 7px 0;padding:0;}
.cart-list li{padding:7px 3px;border-bottom:1px solid #394c6e;}
.remove-btn{background:#ff6a6a;border:none;color:#fff;padding:2px 8px;border-radius:6px;cursor:pointer;margin-left:10px;}
#submit-order-btn{margin-top:14px;padding:9px 22px;font-weight:700;width:100%;border-radius:8px;background:#ffd900;border:none;cursor:pointer;color:#222;}
#submit-order-btn:disabled{opacity:.5;cursor:not-allowed;}
#customer-form{margin-top:15px;background:#294668;padding:15px 12px;border-radius:10px;}
#customer-form label{display:block;font-weight:bold;margin-bottom:3px;}
#customer-form input,#customer-form textarea{width:100%;border-radius:6px;border:none;padding:7px 8px;font-size:1em;margin-bottom:9px;}
#customer-form button{width:100%;background:#ffd900;color:#182c30;padding:9px 0;font-weight:700;border-radius:10px;border:none;cursor:pointer;}
#customer-form button:hover{background:#deb609;}
@media(max-width:480px){main{padding:8px 0;}}
</style>
</head>
<body>
<header>JKS Group of Business</header>
<nav>
  <button id="nav-dashboard" class="active">Dashboard</button>
  <button id="nav-profile">Profile</button>
  <button id="nav-wallet">Wallet</button>
  <button id="nav-camera">Camera</button>
  <button id="nav-maps">Google Maps</button>
</nav>
<main>
  <!-- Dashboard -->
  <section id="dashboard-section">
    <h2>Choose Section</h2>
    <div class="folder-bar">
      <button class="folder-btn" data-folder="E-commerce">E-commerce</button>
      <button class="folder-btn" data-folder="Food">Food</button>
      <button class="folder-btn" data-folder="Pharmacy">Pharmacy</button>
      <button class="folder-btn" data-folder="Others">Others</button>
    </div>
  </section>
  <!-- Folder Section -->
  <section id="folder-section" class="hide">
    <button class="back-btn" id="back-main-btn">Back</button>
    <h2 id="section-title"></h2>
    <div class="subfolder-bar" id="subfolder-bar"></div>
    <div class="products-list" id="products-list"></div>
    <div class="cart-box">
      <h3>Cart</h3>
      <ul class="cart-list" id="cart-list"></ul>
      <button id="submit-order-btn" disabled>Submit Order via WhatsApp</button>
      <form id="customer-form" class="hide">
        <h3>Enter Your Details</h3>
        <label>Name:</label>
        <input type="text" id="cust-name" required>
        <label>Mobile Number:</label>
        <input type="tel" id="cust-mobile" pattern="^\+?\d{10,15}$" placeholder="+919876543210" required>
        <label>Delivery Address:</label>
        <textarea id="cust-address" rows="2" required></textarea>
        <button type="submit">Send Order</button>
      </form>
    </div>
  </section>
  <!-- Others Person Details -->
  <section id="others-section" class="hide">
    <button class="back-btn" id="others-back-btn">Back</button>
    <h2>Custom Order: Person Details</h2>
    <form id="others-form">
      <label>Name:</label><input type="text" id="others-name" required>
      <label>Mobile Number:</label><input type="tel" pattern="^\+?\d{10,15}$" placeholder="+919876543210" id="others-mobile" required>
      <label>Order Details:</label><textarea id="others-order" rows="2" required></textarea>
      <label>Delivery Address:</label><textarea id="others-address" rows="2" required></textarea>
      <button type="submit">Submit Order via WhatsApp</button>
    </form>
  </section>
  <!-- Profile, Wallet, Camera, Maps Demos -->
  <section id="profile-section" class="hide">
    <button class="back-btn" id="back-profile-btn">Back</button>
    <h2>Profile</h2>
    <p><b>Name: </b>John Doe</p>
    <p><b>Mobile: </b>+91 9876543210</p>
  </section>
  <section id="wallet-section" class="hide">
    <button class="back-btn" id="back-wallet-btn">Back</button>
    <h2>Wallet</h2><p>PhonePe payment option simulated here (future integration).</p>
  </section>
  <section id="camera-section" class="hide">
    <button class="back-btn" id="back-camera-btn">Back</button>
    <h2>Camera</h2><p>Camera open here (code sample).</p>
  </section>
  <section id="maps-section" class="hide">
    <button class="back-btn" id="back-maps-btn">Back</button>
    <h2>Google Maps</h2>
    <div id="maps" style="height:230px;background:#203456;border-radius:8px;text-align:center;line-height:230px;">Loading...</div>
  </section>
</main>
<script>
const FOLDERS = {
  "E-commerce": {
    subfolders: ["Groceries","Milk","Meat","Fruits & Vegetables","Flowers","Snacks","Drinks","Others"],
    items: {
      "Groceries": ["Sona Masoori","Basmati Rice"],
      "Milk": ["Milk (liter)","Butter (100g)"],
      "Meat": ["Chicken (kg)","Eggs (dozen)"],
      "Fruits & Vegetables": ["Banana (dozen)","Tomato (kg)"],
      "Flowers": ["Rose (bunch)","Jasmine (bunch)"],
      "Snacks": ["Mixture (pack)","Bajji (plate)"],
      "Drinks": ["Sprite (liter)","Lassi (glass)"]
    }
  },
  "Food": {
    subfolders: ["Tiffins","Biriyani","Starters","Rolls","Kababs","Desserts","Others"],
    items: {
      "Tiffins": ["Idli (plate)","Dosa (plate)"],
      "Biriyani": ["Chicken Biriyani (plate)","Veg Biriyani (plate)"],
      "Starters": ["Paneer 65 (plate)","Gobi 65 (plate)"],
      "Rolls": ["Egg Roll","Paneer Roll"],
      "Kababs": ["Chicken Kabab (plate)","Veg Kabab (plate)"],
      "Desserts": ["Gulab Jamun (cup)","Kheer (cup)"]
    }
  },
  "Pharmacy": {
    subfolders: ["Medicines","Others"],
    items: {
      "Medicines": ["Paracetamol (sheet)","Cough Syrup (bottle)"]
    }
  }
};

let cart=[], currFolder="", currSubfolder="";
function $(id){return document.getElementById(id);}
function showOnly(id){
  ["dashboard-section","folder-section","others-section","profile-section","wallet-section","camera-section","maps-section"].forEach(sec=>$(sec).classList.add("hide"));
  $(id).classList.remove("hide");
}
// Nav bar linking
document.getElementById("nav-dashboard").onclick = ()=>{showOnly("dashboard-section");clearCart();};
document.getElementById("nav-profile").onclick = ()=>showOnly("profile-section");
document.getElementById("nav-wallet").onclick = ()=>showOnly("wallet-section");
document.getElementById("nav-camera").onclick = ()=>showOnly("camera-section");
document.getElementById("nav-maps").onclick = ()=>{showOnly("maps-section");$("maps").textContent="Opening map...";setTimeout(()=>{$("maps").textContent="Geolocation maps sample!";},1000);}
document.getElementById("back-profile-btn").onclick=document.getElementById("back-wallet-btn").onclick=
document.getElementById("back-camera-btn").onclick=document.getElementById("back-maps-btn").onclick=()=>showOnly("dashboard-section");
// Main folders
document.querySelectorAll('.folder-btn').forEach(btn=>{
  btn.onclick = ()=>{
    const folder=btn.dataset.folder;
    currFolder=folder;
    if(folder==="Others"){ showOnly("others-section");return;}
    showOnly("folder-section");
    document.getElementById("section-title").textContent=folder;
    showSubfolders(folder);
    $("products-list").innerHTML='';
    cart=[];
    showCart();
    $("customer-form").classList.add("hide");
  }
});
$("back-main-btn").onclick=()=>{showOnly("dashboard-section");clearCart();};
$("others-back-btn").onclick=()=>showOnly("dashboard-section");
// Subfolder horizontal display
function showSubfolders(folder){
  let bar = $("subfolder-bar");
  bar.innerHTML='';
  (FOLDERS[folder].subfolders||[]).forEach(sub=>{
    let btn = document.createElement("button");
    btn.className="subfolder-btn";
    btn.textContent=sub;
    btn.onclick=()=>openSubfolder(folder,sub);
    bar.appendChild(btn);
  });
}
// Subfolder click logic
function openSubfolder(folder,sub){
  currSubfolder=sub;
  $("products-list").innerHTML='';
  $("customer-form").classList.add("hide");
  // Others subfolder/person details
  if(sub==="Others") { showOnly("others-section");return;}
  let items = (FOLDERS[folder].items&&FOLDERS[folder].items[sub])||(folder==="Pharmacy"&&sub==="Medicines"?["Paracetamol (sheet)"]:[]);
  if(!items) return;
  items.forEach(item=>{
    let div = document.createElement("div");
    div.className='prod-item';
    let unit="Qty";
    if(item.toLowerCase().includes("kg")||item.toLowerCase().includes("liter")) unit = "Kg/Liter";
    else if(item.toLowerCase().includes("plate")) unit="Plates";
    else if(item.toLowerCase().includes("bottle")) unit="Bottles";
    else if(item.toLowerCase().includes("glass")) unit="Glass";
    else if(item.toLowerCase().includes("cup")) unit="Cup";
    else if(item.toLowerCase().includes("sheet")) unit="Sheets";
    let label = document.createElement("span");
    label.textContent=item;
    let input = document.createElement("input");
    input.type="number"; input.min="1"; input.value="1";
    let addBtn = document.createElement("button");
    addBtn.textContent="Add";
    addBtn.className="add-to-cart-btn";
    addBtn.onclick=()=>addToCart(item,parseInt(input.value)||1,unit);
    div.append(label,input,document.createTextNode(" "+unit),addBtn);
    $("products-list").appendChild(div);
  });
}
function addToCart(item,qty,unit){
  if(qty<1){alert("Qty>=1");return;}
  let ix = cart.findIndex(c=>c.item===item && c.unit===unit);
  if(ix>=0) cart[ix].qty += qty; else cart.push({item,qty,unit});
  showCart();
}
function showCart(){
  let ul = $("cart-list");
  ul.innerHTML='';
  cart.forEach((c,ix)=>{
    let li = document.createElement("li");
    li.textContent = `${c.item} - ${c.qty} ${c.unit}`;
    let delbtn = document.createElement("button");
    delbtn.textContent="x";
    delbtn.className="remove-btn";
    delbtn.onclick=()=>{cart.splice(ix,1);showCart();}
    li.appendChild(delbtn);
    ul.appendChild(li);
  });
  $("submit-order-btn").disabled=(cart.length===0);
}
function clearCart(){
  cart=[];showCart();$("customer-form").classList.add("hide");
}
$("submit-order-btn").onclick=()=>{
  $("customer-form").classList.remove("hide");
  $("customer-form").scrollIntoView({behavior:"smooth"});
};
$("customer-form").onsubmit=function(e){
  e.preventDefault();
  const name=$("cust-name").value.trim(), mobile=$("cust-mobile").value.trim(),addr=$("cust-address").value.trim();
  if(!name||!mobile||!addr){alert("Fill all details");return;}
  let text = `Order from: ${name}\nMobile: ${mobile}\nAddress:${addr}\nItems:\n`;
  cart.forEach(c=>{text+=`- ${c.item}: ${c.qty} ${c.unit}\n`;});
  const whatsapp="919877143043";
  window.open("https://wa.me/"+whatsapp+"?text="+encodeURIComponent(text),"_blank");
  alert("Order sent!");
  showOnly("dashboard-section");
  clearCart();
};
// Others main person details form
$("others-form").onsubmit=function(e){
  e.preventDefault();
  const name=$("others-name").value.trim(),mobile=$("others-mobile").value.trim(),det=$("others-order").value.trim(),addr=$("others-address").value.trim();
  if(!name||!mobile||!det||!addr){alert("Fill all fields!");return;}
  let text=`Order from: ${name}\nMobile: ${mobile}\nAddress:${addr}\nOrder Details:\n${det}`;
  window.open("https://wa.me/919877143043?text="+encodeURIComponent(text),"_blank");
  alert("Order sent!");
  showOnly("dashboard-section");
};
showOnly("dashboard-section");
</script>
</body>
</html>
