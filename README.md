
<!DOCTYPE html>
<html>
<head>
<title>STAYEASE - Hotel Booking</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body { margin:0; font-family:Arial; background:#FF4400; display:flex; justify-content:center; align-items:center; min-height:100vh; }
.card { background:white; width:340px; padding:25px; border-radius:15px; box-shadow:0 5px 20px rgba(0,0,0,0.2); }
h2 { color:#FF4400; text-align:center; }
input { width:94%; padding:12px; margin:8px 0; border-radius:8px; border:1px solid #ccc; }
.btn { width:100%; padding:13px; background:#FF4400; color:white; border:none; border-radius:8px; font-weight:bold; font-size:16px; cursor:pointer; margin-top:10px; }
.btn-green { background:green; }
.hotel-box { border:1px solid #ddd; padding:12px; border-radius:10px; margin:10px 0; background:#FFF8F0; }
.hidden { display:none; }
</style>
</head>
<body>

<div class="card">
<h2>STAYEASE</h2>

<!-- PAGE 1 LOGIN -->
<div id="page1">
<input type="text" placeholder="EMAIL" id="email">
<input type="password" placeholder="PASSWORD" id="password">
<button class="btn" onclick="login()">LOGIN</button>
</div>

<!-- PAGE 2 HOTELS -->
<div id="page2" class="hidden">
<h3>Hotels in Guntur</h3>
<div class="hotel-box">
<b>HOTEL TAJ, GUNTUR</b><br>
Rs.2500 / night - тнР 4.2<br>
<button class="btn" onclick="book('HOTEL TAJ - Rs.2500')">BOOK NOW</button>
</div>
<div class="hotel-box">
<b>HOTEL PARADISE</b><br>
Rs.4000 / night - тнР 4.5<br>
<button class="btn" onclick="book('HOTEL PARADISE - Rs.4000')">BOOK NOW</button>
</div>
<div class="hotel-box">
<b>HAI TULIPS</b><br>
Rs.3500 / night - тнР 4.3<br>
<button class="btn" onclick="book('HAI TULIPS - Rs.3500')">BOOK NOW</button>
</div>
</div>

<!-- PAGE 3 PAYMENT -->
<div id="page3" class="hidden">
<h3>PAYMENT</h3>
<p>Booking: <b id="hotelName"></b></p>
<input type="text" placeholder="Enter UPI ID (example: 9700000000@ybl)">
<button class="btn btn-green" onclick="pay()">PAY NOW WITH GPAY</button>
</div>

<!-- PAGE 4 SUCCESS -->
<div id="page4" class="hidden">
<h2 style="color:green">BOOKING CONFIRMED! ЁЯОЙ</h2>
<p id="confirmText" style="text-align:center"></p>
<p style="text-align:center">GPay Payment Successful!</p>
<button class="btn" onclick="location.reload()">BOOK AGAIN</button>
</div>

</div>

<script>
function login(){
  var e = document.getElementById('email').value;
  if(e == ""){ alert("Please enter Email"); return; }
  document.getElementById('page1').classList.add('hidden');
  document.getElementById('page2').classList.remove('hidden');
}
function book(name){
  document.getElementById('hotelName').innerText = name;
  document.getElementById('page2').classList.add('hidden');
  document.getElementById('page3').classList.remove('hidden');
}
function pay(){
  var h = document.getElementById('hotelName').innerText;
  document.getElementById('confirmText').innerText = h + " is booked!";
  document.getElementById('page3').classList.add('hidden');
  document.getElementById('page4').classList.remove('hidden');
}
</script>

</body>
</html>