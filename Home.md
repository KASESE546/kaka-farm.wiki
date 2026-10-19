<html>
<body>
<!--StartFragment-->
<!DOCTYPE html>
--
<html lang="sw">
 
<head>
 

 
<meta name="viewport"
content="width=device-width,initial-scale=1">
 
<title>Admin officer Dashboard</title>
 
<style>
 
* {
box-sizing:border-box;
}
 
body {
margin:0;
font-family:Arial;
background:#f3f6f3;
}
 
.sidebar {
position:fixed;
width:240px;
height:100vh;
background:#145a25;
color:white;
padding:20px;
}
 
.sidebar h2 {
text-align:center;
margin-bottom:25px;
}
 
.sidebar button {
display:block;
width:100%;
background:transparent;
color:white;
border:0;
padding:13px;
text-align:left;
cursor:pointer;
border-radius:5px;
}
 
.sidebar button:hover {
background:#207536;
}
 
.main {
margin-left:240px;
padding:25px;
}
 
.cards {
display:grid;
grid-template-columns:
repeat(auto-fit,minmax(180px,1fr));
gap:15px;
}
 
.card {
background:white;
padding:20px;
border-radius:10px;
box-shadow:
0 3px 10px #ddd;
}
 
.card h3 {
color:#666;
}
 
.number {
font-size:28px;
font-weight:bold;
color:#145a25;
}
 
.panel {
background:white;
margin-top:25px;
padding:20px;
border-radius:10px;
overflow:auto;
}
 
table {
width:100%;
border-collapse:collapse;
}
 
th,td {
padding:12px;
border-bottom:1px solid #ddd;
}
 
button.action {
background:#176b2c;
color:white;
border:0;
padding:8px 12px;
border-radius:5px;
}
 
#profile {
display:none;
}
 
.profile {
background:#145a25;
color:white;
padding:20px;
border-radius:10px;
}
 
.logout {
background:#a51d1d !important;
}
 
@media(max-width:700px) {
 
.sidebar {
position:relative;
width:100%;
height:auto;
}
 
.main {
margin-left:0;
}
 
}
 
</style>
 
</head>
 
<body>
 
 
<div class="sidebar">
 
<h2>🐐 SHAMBA</h2>
 
<button onclick="showDashboard()">
📊 Dashboard
</button>
 
<button onclick="showCustomers()">
👥 Wateja
</button>
 
<button onclick="alert('Tumia sehemu ya Wateja kuona mbuzi')">
🐐 Mbuzi
</button>
 
<button onclick="alert('Malipo yanaonekana kwenye profile ya mteja')">
💰 Malipo
</button>
 
<button onclick="alert('Matunzo yanaonekana kwenye profile')">
🌱 Matunzo
</button>
 
<button onclick="alert('Vipimo vinaonekana kwenye profile')">
🔬 Vipimo
</button>
 
<button onclick="alert('Matibabu yanaonekana kwenye profile')">
💊 Matibabu
</button>
 
<button
class="logout"
onclick="logout()">
 
🚪 Logout
 
</button>
 
</div>
 
 
<div class="main">
 
 
<div id="dashboard">
 
<h1>
📊 Admin Dashboard
</h1>
 
 
<div class="cards">
 
<div class="card">
<h3>👥 Wateja</h3>
<div
class="number"
id="customers">
0
</div>
</div>
 
 
<div class="card">
<h3>🐐 Mbuzi</h3>
<div
class="number"
id="goats">
0
</div>
</div>
 
 
<div class="card">
<h3>💰 Malipo</h3>
<div
class="number"
id="payments">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>🌱 Matunzo</h3>
<div
class="number"
id="maintenance">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>🔬 Vipimo</h3>
<div
class="number"
id="tests">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>💊 Matibabu</h3>
<div
class="number"
id="treatments">
TZS 0
</div>
</div>
 
</div>
 
 
<div class="panel">
 
<h2>👥 Wateja</h2>
 
<table>
 
<thead>
 
<tr>
<th>ID</th>
<th>Jina</th>
<th>Simu</th>
<th>Mbuzi</th>
<th>Malipo</th>
<th></th>
</tr>
 
</thead>
 
<tbody id="customerTable">
</tbody>
 
</table>
 
</div>
 
</div>
 
 
<div id="profile">
 
<button
onclick="showDashboard()">
 
← Rudi Dashboard
 
</button>
 
<br><br>
 
<div class="profile">
 
<h1 id="customerName">
Mteja
</h1>
 
<p id="customerPhone"></p>
 
<p id="customerEmail"></p>
 
</div>
 
 
<div class="panel">
 
<h2>🐐 Mbuzi</h2>
 
<table>
 
<thead>
 
<tr>
<th>ID</th>
<th>Jina</th>
<th>Jinsia</th>
<th>Aina</th>
<th>Uzito</th>
</tr>
 
</thead>
 
<tbody id="goatTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>💰 Malipo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Aina</th>
<th>Kiasi</th>
<th>Njia</th>
<th>Tarehe</th>
</tr>
 
</thead>
 
<tbody id="paymentTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>🌱 Matunzo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Huduma</th>
<th>Kiasi</th>
<th>Tarehe</th>
</tr>
 
</thead>
 
<tbody id="maintenanceTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>🔬 Vipimo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Kipimo</th>
<th>Matokeo</th>
<th>Kiasi</th>
</tr>
 
</thead>
 
<tbody id="testTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>💊 Matibabu</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Diagnosis</th>
<th>Dawa</th>
<th>Kiasi</th>
</tr>
 
</thead>
 
<tbody id="treatmentTable">
</tbody>
 
</table>
 
</div>
 
</div>
 
</div>
 
 
<script>
 
function money(value) {
 
return "TZS " +
Number(value \|\| 0)
.toLocaleString();
 
}
 
 
// =============================
// DASHBOARD
// =============================
 
async function loadDashboard() {
 
const response =
await fetch(
"/api/admin/dashboard"
);
 
 
if(response.status === 401) {
 
location.href =
"/admin-login.html";
 
return;
 
}
 
 
const data =
await response.json();
 
 
document.getElementById(
"customers"
).textContent =
data.customers;
 
 
document.getElementById(
"goats"
).textContent =
data.goats;
 
 
document.getElementById(
"payments"
).textContent =
money(data.payments);
 
 
document.getElementById(
"maintenance"
).textContent =
money(data.maintenance);
 
 
document.getElementById(
"tests"
).textContent =
money(data.tests);
 
 
document.getElementById(
"treatments"
).textContent =
money(data.treatments);
 
}
 
 
// =============================
// CUSTOMERS
// =============================
 
async function showCustomers() {
 
document.getElementById(
"dashboard"
).style.display="block";
 
document.getElementById(
"profile"
).style.display="none";
 
 
const response =
await fetch(
"/api/admin/customers"
);
 
 
if(response.status === 401) {
 
location.href =
"/admin-login.html";
 
return;
 
}
 
 
const data =
await response.json();
 
 
const table =
document.getElementById(
"customerTable"
);
 
 
table.innerHTML="";
 
 
data.forEach(c => {
 
table.innerHTML += `
 
<tr>
 
<td>
${c.customer_code}
</td>
 
<td>
${c.full_name}
</td>
 
<td>
${c.phone \|\| ""}
</td>
 
<td>
${c.goat_count}
</td>
 
<td>
${money(c.total_payments)}
</td>
 
<td>
 
<button
class="action"
onclick="openCustomer(${c.id})">
 
Angalia
 
</button>
 
</td>
 
</tr>
 
`;
 
});
 
}
 
 
// =============================
// CUSTOMER PROFILE
// =============================
 
async function openCustomer(id) {
 
const response =
await fetch(
"/api/admin/customers/" + id
);
 
 
const data =
await response.json();
 
 
document.getElementById(
"dashboard"
).style.display="none";
 
 
document.getElementById(
"profile"
).style.display="block";
 
 
document.getElementById(
"customerName"
).textContent =
data.customer.full_name;
 
 
document.getElementById(
"customerPhone"
).textContent =
"📞 " +
(data.customer.phone \|\| "");
 
 
document.getElementById(
"customerEmail"
).textContent =
"📧 " +
(data.customer.email \|\| "");
 
 
// GOATS
 
const goats =
document.getElementById(
"goatTable"
);
 
goats.innerHTML="";
 
 
data.goats.forEach(g => {
 
goats.innerHTML += `
 
<tr>
 
<td>${g.goat_code}</td>
 
<td>${g.goat_name \|\| ""}</td>
 
<td>${g.gender \|\| ""}</td>
 
<td>${g.breed \|\| ""}</td>
 
<td>${g.weight \|\| 0} KG</td>
 
</tr>
 
`;
 
});
 
 
// PAYMENTS
 
const payments =
document.getElementById(
"paymentTable"
);
 
payments.innerHTML="";
 
 
data.payments.forEach(p => {
 
payments.innerHTML += `
 
<tr>
 
<td>
${p.goat_code \|\| "-"}
</td>
 
<td>
${p.payment_type}
</td>
 
<td>
${money(p.amount)}
</td>
 
<td>
${p.payment_method}
</td>
 
<td>
${p.payment_date \|\| ""}
</td>
 
</tr>
 
`;
 
});
 
 
// MAINTENANCE
 
const maintenance =
document.getElementById(
"maintenanceTable"
);
 
maintenance.innerHTML="";
 
 
data.maintenance.forEach(m => {
 
maintenance.innerHTML += `
 
<tr>
 
<td>${m.goat_code}</td>
 
<td>${m.description}</td>
 
<td>${money(m.amount)}</td>
 
<td>${m.service_date}</td>
 
</tr>
 
`;
 
});
 
 
// TESTS
 
const tests =
document.getElementById(
"testTable"
);
 
tests.innerHTML="";
 
 
data.tests.forEach(t => {
 
tests.innerHTML += `
 
<tr>
 
<td>${t.goat_code}</td>
 
<td>${t.test_name}</td>
 
<td>${t.result}</td>
 
<td>${money(t.amount)}</td>
 
</tr>
 
`;
 
});
 
 
// TREATMENTS
 
const treatments =
document.getElementById(
"treatmentTable"
);
 
treatments.innerHTML="";
 
 
data.treatments.forEach(t => {
 
treatments.innerHTML += `
 
<tr>
 
<td>${t.goat_code}</td>
 
<td>${t.diagnosis}</td>
 
<td>${t.medicine}</td>
 
<td>${money(t.amount)}</td>
 
</tr>
 
`;
 
});
 
}
 
 
// =============================
// SHOW DASHBOARD
// =============================
 
function showDashboard() {
 
document.getElementById(
"dashboard"
).style.display="block";
 
document.getElementById(
"profile"
).style.display="none";
 
}
 
 
// =============================
// LOGOUT
// =============================
 
async function logout() {
 
await fetch(
"/api/admin/logout",
{
method:"POST"
}
);
 
location.href =
"/admin-login.html";
 
}
 
 
// =============================
// START
// =============================
 
loadDashboard();
 
showCustomers();
 
</script>
 
</body>
</html>
 

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->
<!DOCTYPE html>
--
<html lang="sw">
 
<head>
 

 
<meta name="viewport"
content="width=device-width,initial-scale=1">
 
<title>Admin Dashboard</title>
 
<style>
 
* {
box-sizing:border-box;
}
 
body {
margin:0;
font-family:Arial;
background:#f3f6f3;
}
 
.sidebar {
position:fixed;
width:240px;
height:100vh;
background:#145a25;
color:white;
padding:20px;
}
 
.sidebar h2 {
text-align:center;
margin-bottom:25px;
}
 
.sidebar button {
display:block;
width:100%;
background:transparent;
color:white;
border:0;
padding:13px;
text-align:left;
cursor:pointer;
border-radius:5px;
}
 
.sidebar button:hover {
background:#207536;
}
 
.main {
margin-left:240px;
padding:25px;
}
 
.cards {
display:grid;
grid-template-columns:
repeat(auto-fit,minmax(180px,1fr));
gap:15px;
}
 
.card {
background:white;
padding:20px;
border-radius:10px;
box-shadow:
0 3px 10px #ddd;
}
 
.card h3 {
color:#666;
}
 
.number {
font-size:28px;
font-weight:bold;
color:#145a25;
}
 
.panel {
background:white;
margin-top:25px;
padding:20px;
border-radius:10px;
overflow:auto;
}
 
table {
width:100%;
border-collapse:collapse;
}
 
th,td {
padding:12px;
border-bottom:1px solid #ddd;
}
 
button.action {
background:#176b2c;
color:white;
border:0;
padding:8px 12px;
border-radius:5px;
}
 
#profile {
display:none;
}
 
.profile {
background:#145a25;
color:white;
padding:20px;
border-radius:10px;
}
 
.logout {
background:#a51d1d !important;
}
 
@media(max-width:700px) {
 
.sidebar {
position:relative;
width:100%;
height:auto;
}
 
.main {
margin-left:0;
}
 
}
 
</style>
 
</head>
 
<body>
 
 
<div class="sidebar">
 
<h2>🐐 SHAMBA</h2>
 
<button onclick="showDashboard()">
📊 Dashboard
</button>
 
<button onclick="showCustomers()">
👥 Wateja
</button>
 
<button onclick="alert('Tumia sehemu ya Wateja kuona mbuzi')">
🐐 Mbuzi
</button>
 
<button onclick="alert('Malipo yanaonekana kwenye profile ya mteja')">
💰 Malipo
</button>
 
<button onclick="alert('Matunzo yanaonekana kwenye profile')">
🌱 Matunzo
</button>
 
<button onclick="alert('Vipimo vinaonekana kwenye profile')">
🔬 Vipimo
</button>
 
<button onclick="alert('Matibabu yanaonekana kwenye profile')">
💊 Matibabu
</button>
 
<button
class="logout"
onclick="logout()">
 
🚪 Logout
 
</button>
 
</div>
 
 
<div class="main">
 
 
<div id="dashboard">
 
<h1>
📊 Admin Dashboard
</h1>
 
 
<div class="cards">
 
<div class="card">
<h3>👥 Wateja</h3>
<div
class="number"
id="customers">
0
</div>
</div>
 
 
<div class="card">
<h3>🐐 Mbuzi</h3>
<div
class="number"
id="goats">
0
</div>
</div>
 
 
<div class="card">
<h3>💰 Malipo</h3>
<div
class="number"
id="payments">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>🌱 Matunzo</h3>
<div
class="number"
id="maintenance">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>🔬 Vipimo</h3>
<div
class="number"
id="tests">
TZS 0
</div>
</div>
 
 
<div class="card">
<h3>💊 Matibabu</h3>
<div
class="number"
id="treatments">
TZS 0
</div>
</div>
 
</div>
 
 
<div class="panel">
 
<h2>👥 Wateja</h2>
 
<table>
 
<thead>
 
<tr>
<th>ID</th>
<th>Jina</th>
<th>Simu</th>
<th>Mbuzi</th>
<th>Malipo</th>
<th></th>
</tr>
 
</thead>
 
<tbody id="customerTable">
</tbody>
 
</table>
 
</div>
 
</div>
 
 
<div id="profile">
 
<button
onclick="showDashboard()">
 
← Rudi Dashboard
 
</button>
 
<br><br>
 
<div class="profile">
 
<h1 id="customerName">
Mteja
</h1>
 
<p id="customerPhone"></p>
 
<p id="customerEmail"></p>
 
</div>
 
 
<div class="panel">
 
<h2>🐐 Mbuzi</h2>
 
<table>
 
<thead>
 
<tr>
<th>ID</th>
<th>Jina</th>
<th>Jinsia</th>
<th>Aina</th>
<th>Uzito</th>
</tr>
 
</thead>
 
<tbody id="goatTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>💰 Malipo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Aina</th>
<th>Kiasi</th>
<th>Njia</th>
<th>Tarehe</th>
</tr>
 
</thead>
 
<tbody id="paymentTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>🌱 Matunzo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Huduma</th>
<th>Kiasi</th>
<th>Tarehe</th>
</tr>
 
</thead>
 
<tbody id="maintenanceTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>🔬 Vipimo</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Kipimo</th>
<th>Matokeo</th>
<th>Kiasi</th>
</tr>
 
</thead>
 
<tbody id="testTable">
</tbody>
 
</table>
 
</div>
 
 
<div class="panel">
 
<h2>💊 Matibabu</h2>
 
<table>
 
<thead>
 
<tr>
<th>Mbuzi</th>
<th>Diagnosis</th>
<th>Dawa</th>
<th>Kiasi</th>
</tr>
 
</thead>
 
<tbody id="treatmentTable">
</tbody>
 
</table>
 
</div>
 
</div>
 
</div>
 
 
<script>
 
function money(value) {
 
return "TZS " +
Number(value \|\| 0)
.toLocaleString();
 
}
 
 
// =============================
// DASHBOARD
// =============================
 
async function loadDashboard() {
 
const response =
await fetch(
"/api/admin/dashboard"
);
 
 
if(response.status === 401) {
 
location.href =
"/admin-login.html";
 
return;
 
}
 
 
const data =
await response.json();
 
 
document.getElementById(
"customers"
).textContent =
data.customers;
 
 
document.getElementById(
"goats"
).textContent =
data.goats;
 
 
document.getElementById(
"payments"
).textContent =
money(data.payments);
 
 
document.getElementById(
"maintenance"
).textContent =
money(data.maintenance);
 
 
document.getElementById(
"tests"
).textContent =
money(data.tests);
 
 
document.getElementById(
"treatments"
).textContent =
money(data.treatments);
 
}
 
 
// =============================
// CUSTOMERS
// =============================
 
async function showCustomers() {
 
document.getElementById(
"dashboard"
).style.display="block";
 
document.getElementById(
"profile"
).style.display="none";
 
 
const response =
await fetch(
"/api/admin/customers"
);
 
 
if(response.status === 401) {
 
location.href =
"/admin-login.html";
 
return;
 
}
 
 
const data =
await response.json();
 
 
const table =
document.getElementById(
"customerTable"
);
 
 
table.innerHTML="";
 
 
data.forEach(c => {
 
table.innerHTML += `
 
<tr>
 
<td>
${c.customer_code}
</td>
 
<td>
${c.full_name}
</td>
 
<td>
${c.phone \|\| ""}
</td>
 
<td>
${c.goat_count}
</td>
 
<td>
${money(c.total_payments)}
</td>
 
<td>
 
<button
class="action"
onclick="openCustomer(${c.id})">
 
Angalia
 
</button>
 
</td>
 
</tr>
 
`;
 
});
 
}
 
 
// =============================
// CUSTOMER PROFILE
// =============================
 
async function openCustomer(id) {
 
const response =
await fetch(
"/api/admin/customers/" + id
);
 
 
const data =
await response.json();
 
 
document.getElementById(
"dashboard"
).style.display="none";
 
 
document.getElementById(
"profile"
).style.display="block";
 
 
document.getElementById(
"customerName"
).textContent =
data.customer.full_name;
 
 
document.getElementById(
"customerPhone"
).textContent =
"📞 " +
(data.customer.phone \|\| "");
 
 
document.getElementById(
"customerEmail"
).textContent =
"📧 " +
(data.customer.email \|\| "");
 
 
// GOATS
 
const goats =
document.getElementById(
"goatTable"
);
 
goats.innerHTML="";
 
 
data.goats.forEach(g => {
 
goats.innerHTML += `
 
<tr>
 
<td>${g.goat_code}</td>
 
<td>${g.goat_name \|\| ""}</td>
 
<td>${g.gender \|\| ""}</td>
 
<td>${g.breed \|\| ""}</td>
 
<td>${g.weight \|\| 0} KG</td>
 
</tr>
 
`;
 
});
 
 
// PAYMENTS
 
const payments =
document.getElementById(
"paymentTable"
);
 
payments.innerHTML="";
 
 
data.payments.forEach(p => {
 
payments.innerHTML += `
 
<tr>
 
<td>
${p.goat_code \|\| "-"}
</td>
 
<td>
${p.payment_type}
</td>
 
<td>
${money(p.amount)}
</td>
 
<td>
${p.payment_method}
</td>
 
<td>
${p.payment_date \|\| ""}
</td>
 
</tr>
 
`;
 
});
 
 
// MAINTENANCE
 
const maintenance =
document.getElementById(
"maintenanceTable"
);
 
maintenance.innerHTML="";
 
 
data.maintenance.forEach(m => {
 
maintenance.innerHTML += `
 
<tr>
 
<td>${m.goat_code}</td>
 
<td>${m.description}</td>
 
<td>${money(m.amount)}</td>
 
<td>${m.service_date}</td>
 
</tr>
 
`;
 
});
 
 
// TESTS
 
const tests =
document.getElementById(
"testTable"
);
 
tests.innerHTML="";
 
 
data.tests.forEach(t => {
 
tests.innerHTML += `
 
<tr>
 
<td>${t.goat_code}</td>
 
<td>${t.test_name}</td>
 
<td>${t.result}</td>
 
<td>${money(t.amount)}</td>
 
</tr>
 
`;
 
});
 
 
// TREATMENTS
 
const treatments =
document.getElementById(
"treatmentTable"
);
 
treatments.innerHTML="";
 
 
data.treatments.forEach(t => {
 
treatments.innerHTML += `
 
<tr>
 
<td>${t.goat_code}</td>
 
<td>${t.diagnosis}</td>
 
<td>${t.medicine}</td>
 
<td>${money(t.amount)}</td>
 
</tr>
 
`;
 
});
 
}
 
 
// =============================
// SHOW DASHBOARD
// =============================
 
function showDashboard() {
 
document.getElementById(
"dashboard"
).style.display="block";
 
document.getElementById(
"profile"
).style.display="none";
 
}
 
 
// =============================
// LOGOUT
// =============================
 
async function logout() {
 
await fetch(
"/api/admin/logout",
{
method:"POST"
}
);
 
location.href =
"/admin-login.html";
 
}
 
 
// =============================
// START
// =============================
 
loadDashboard();
 
showCustomers();
 
</script>
 
</body>
</html>
 

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>