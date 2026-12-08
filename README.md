
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LOCAL RIKSA</title>
<style>
body{font-family:Arial;background:#f3f5f7;text-align:center;margin:0}
header{background:#087d43;color:white;padding:25px}
.card{background:white;margin:20px;padding:20px;border-radius:12px}
button{background:#087d43;color:white;border:0;padding:14px 25px;border-radius:8px;font-size:16px}
select,input{padding:12px;margin:8px;width:85%;border:1px solid #ccc;border-radius:6px}
</style>
</head>
<body>
<header>
<h1>LOCAL RIKSA</h1>
<p>Your Local Ride Booking App</p>
</header>
<div class="card">
<h2>Book Your Ride</h2>
<input id="pickup" placeholder="Pickup Location">
<input id="drop" placeholder="Drop Location">
<select id="vehicle">
<option>Bike</option>
<option>Auto Rickshaw</option>
<option>E-Rickshaw</option>
</select>
<button onclick="bookRide()">Book Ride</button>
<p id="result"></p>
</div>
<script>
function bookRide(){
let p=document.getElementById('pickup').value;
let d=document.getElementById('drop').value;
let v=document.getElementById('vehicle').value;
if(!p||!d){alert('Enter pickup and drop location');return;}
document.getElementById('result').innerText=
'Ride Request: '+v+' | '+p+' to '+d;
}
</script>
</body>
</html>
# local-riksa
LOCAL RIKSA Booking App
