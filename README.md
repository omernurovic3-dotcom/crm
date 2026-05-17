# crm<!DOCTYPE html>
<html lang="sr">
<head>
<meta charset="UTF-8">
<title>GAZIPLAST CRM</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
body { font-family: Arial; margin:0; background:#111; color:#eee; }
input, select, button { padding:6px; margin:3px 0; width:100%; border-radius:5px; border:none; }
table { width:100%; border-collapse: collapse; margin-top:10px; }
td, th { border:1px solid #333; padding:5px; text-align:center; }
canvas { background:#000; border-radius:6px; }
button { cursor:pointer; background:#00aa66; color:#fff; }
h2 { color:#00ff88; }

.panel { background:#1a1a1a; padding:10px; border-radius:8px; margin-bottom:20px; }

.layout { display:flex; gap:20px; padding:10px; }
.left { width:30%; background:#1a1a1a; padding:10px; border-radius:10px; height:95vh; overflow:auto; }
.right { width:70%; }

.toggleBtn {
background:#222;
border:1px solid #00ff88;
margin-bottom:10px;
}
</style>
</head>

<body>

<div class="layout">

<!-- LEVO -->
<div class="left">
<h3>📂 Ponude</h3>
<button onclick="novaPonuda()">+ Nova ponuda</button>
<div id="listaPonuda"></div>
</div>

<!-- DESNO -->
<div class="right">

<h2>GAZIPLAST CRM</h2>

<!-- TOGGLE BUTTON -->
<button class="toggleBtn" onclick="toggleCenovnik()">⚙️ Prikaži / Sakrij cenovnik</button>

<!-- CENOVNIK -->
<div id="cenovnikPanel" class="panel" style="display:none;">

<b>PROZORI (€/m²)</b>
<label>Profil 82</label>
<input id="c_prozor82" value="120">

<label>Profil 92</label>
<input id="c_prozor92" value="150">

<label>Dodatak troslojno staklo</label>
<input id="c_staklo3" value="20">

<hr>

<b>VRATA (€/m²)</b>
<label>Ulazna vrata</label>
<input id="c_vrata_ulazna" value="300">

<label>Skriveno krilo</label>
<input id="c_vrata_skriveno" value="250">

<hr>

<b>ROLETNE (€/m²)</b>
<label>Spoljašnja roletna</label>
<input id="c_roletna_spoljna" value="45">

<label>Unutrašnja roletna</label>
<input id="c_roletna_unutra" value="35">

<hr>

<b>KOMARNICI (€/m²)</b>
<label>Komarnik</label>
<input id="c_komarnik" value="25">

<hr>

<b>KLIZNI SISTEMI (€/m²)</b>
<label>PSK sistem</label>
<input id="c_psk" value="200">

<label>HST sistem</label>
<input id="c_hst" value="350">

<hr>

<b>BOJE (dodatak €/m²)</b>
<label>Antracit</label>
<input id="c_antracit" value="30">

<label>Hrast</label>
<input id="c_hrast" value="40">

<label>Mix boja</label>
<input id="c_mix" value="50">

</div>

<input id="klijent" placeholder="Klijent" oninput="izracunaj()">
<input id="telefon" placeholder="Telefon" oninput="izracunaj()">
<input id="popust" value="0" placeholder="Popust %" oninput="izracunaj()">

<button onclick="dodajProzor()">+ Prozor</button>
<button onclick="dodajVrata()">+ Vrata</button>
<button onclick="dodajRoletnu()">+ Roletna</button>
<button onclick="dodajKomarnik()">+ Komarnik</button>
<button onclick="dodajKlizni()">+ Klizni</button>

<table id="tabela">
<tr>
<th>Tip</th><th>Š</th><th>V</th><th>Profil</th><th>Otv</th><th>Opcije</th><th>Boja</th><th>Prikaz</th><th>X</th>
</tr>
</table>

<h2 id="rezultat">0 €</h2>

<button onclick="napraviPDF()">📄 PDF</button>

</div>
</div>

<script>

// TOGGLE
function toggleCenovnik(){
let panel=document.getElementById("cenovnikPanel");
panel.style.display = (panel.style.display=="none") ? "block" : "none";
}

let counter=0;
let ukupno=0;

let svePonude = JSON.parse(localStorage.getItem("svePonude")) || [];
let aktivnaPonuda = null;

// NOVA
function novaPonuda(){
document.getElementById("tabela").innerHTML=`
<tr><th>Tip</th><th>Š</th><th>V</th><th>Profil</th><th>Otv</th><th>Opcije</th><th>Boja</th><th>Prikaz</th><th>X</th></tr>`;
klijent.value="";
telefon.value="";
popust.value=0;

aktivnaPonuda = {
id: Date.now(),
broj: String(svePonude.length+1).padStart(3,'0'),
datum: new Date().toLocaleDateString(),
stavke: []
};

izracunaj();
renderLista();
}

// DODAVANJE
function dodajProzor(){ dodajRed("Prozor"); }
function dodajVrata(){ dodajRed("Vrata"); }
function dodajRoletnu(){ dodajRed("Roletna"); }
function dodajKomarnik(){ dodajRed("Komarnik"); }
function dodajKlizni(){ dodajRed("Klizni"); }

function dodajRed(tip){

let t=document.getElementById("tabela");
let row=t.insertRow();
let id="c"+counter++;

let profil = (tip=="Prozor") ? `
<select class="opt" onchange="update('${id}', this)">
<option value="82">82</option>
<option value="92">92</option>
</select>` : "-";

let opcija="";

if(tip=="Prozor"){
opcija=`
<select class="staklo" onchange="update('${id}', this)">
<option value="2">dvo</option>
<option value="3">tro</option>
</select>`;
}

if(tip=="Vrata"){
opcija=`<select class="vrata" onchange="update('${id}', this)">
<option value="ulazna">ulazna</option>
<option value="skriveno">skriveno</option>
</select>`;
}

if(tip=="Roletna"){
opcija=`<select class="roletna" onchange="update('${id}', this)">
<option value="spoljna">spoljna</option>
<option value="unutrasnja">unutra</option>
</select>`;
}

if(tip=="Klizni"){
opcija=`
<select class="klizni" onchange="update('${id}', this)">
<option value="psk">psk</option>
<option value="hst">hst</option>
</select>

<select class="staklo" onchange="update('${id}', this)">
<option value="2">dvo</option>
<option value="3">tro</option>
</select>`;
}

let boja=(tip!="Komarnik")?`
<select class="boja" onchange="update('${id}', this)">
<option value="bela">bela</option>
<option value="antracit">antracit</option>
<option value="hrast">hrast</option>
<option value="mix">mix</option>
</select>`:"-";

row.innerHTML=`
<td>${tip}</td>
<td><input class="s" oninput="update('${id}', this)"></td>
<td><input class="v" oninput="update('${id}', this)"></td>
<td>${profil}</td>
<td>
<select onchange="update('${id}', this)">
<option value="levo">levo</option>
<option value="desno">desno</option>
</select>
</td>
<td>${opcija}</td>
<td>${boja}</td>
<td><canvas id="${id}" width="140" height="90"></canvas></td>
<td><button onclick="this.parentElement.parentElement.remove(); izracunaj();">X</button></td>
`;
}

// CRTANJE
function crtaj(id,el){
let row=el.closest("tr");
let s=row.querySelector(".s").value;
let v=row.querySelector(".v").value;
let c=document.getElementById(id);
let ctx=c.getContext("2d");
ctx.clearRect(0,0,140,90);
if(!s||!v) return;
ctx.strokeStyle="#0f8";
ctx.strokeRect(10,10,100,60);
}

// UPDATE
function update(id,el){
crtaj(id,el);
izracunaj();
}

// RACUN
function izracunaj(){

let r=document.querySelectorAll("#tabela tr:not(:first-child)");
ukupno=0;

r.forEach(x=>{

let tip=x.cells[0].innerText;
let s=x.querySelector(".s").value;
let v=x.querySelector(".v").value;
if(!s||!v) return;

let m=(s/100)*(v/100);
let cena=0;

if(tip=="Prozor"){
let opt=x.querySelector(".opt").value;
let st=x.querySelector(".staklo").value;
let boja=x.querySelector(".boja").value;
let base=(opt=="82"?c_prozor82.value:c_prozor92.value);
let staklo=(st=="3"?c_staklo3.value:0);
let bojaC=(boja=="bela"?0:boja=="antracit"?c_antracit.value:boja=="hrast"?c_hrast.value:c_mix.value);
cena=(+base + +staklo + +bojaC)*m;
}

if(tip=="Vrata"){
let vr=x.querySelector(".vrata").value;
let boja=x.querySelector(".boja").value;
let base=(vr=="ulazna"?c_vrata_ulazna.value:c_vrata_skriveno.value);
let bojaC=(boja=="bela"?0:boja=="antracit"?c_antracit.value:boja=="hrast"?c_hrast.value:c_mix.value);
cena=(+base + +bojaC)*m;
}

if(tip=="Roletna"){
let vr=x.querySelector(".roletna").value;
let boja=x.querySelector(".boja").value;
let base=(vr=="spoljna"?c_roletna_spoljna.value:c_roletna_unutra.value);
let bojaC=(boja=="antracit"?10:boja=="hrast"?15:0);
cena=(+base + +bojaC)*m;
}

if(tip=="Komarnik"){
cena=c_komarnik.value*m;
}

if(tip=="Klizni"){
let vr=x.querySelector(".klizni").value;
let st=x.querySelector(".staklo").value;
let boja=x.querySelector(".boja").value;
let base=(vr=="psk"?c_psk.value:c_hst.value);
let staklo=(st=="3"?c_staklo3.value:0);
let bojaC=(boja=="bela"?0:boja=="antracit"?c_antracit.value:boja=="hrast"?c_hrast.value:c_mix.value);
cena=(+base + +staklo + +bojaC)*m;
}

ukupno+=cena;

});

let pop=parseFloat(popust.value)||0;
ukupno-=ukupno*(pop/100);

rezultat.innerText=ukupno.toFixed(2)+" €";

autosave();
}

// AUTOSAVE
function autosave(){

if(!aktivnaPonuda) return;

let data=[];

document.querySelectorAll("#tabela tr:not(:first-child)").forEach(row=>{
data.push({
tip: row.cells[0].innerText,
s: row.querySelector(".s")?.value,
v: row.querySelector(".v")?.value,
opt: row.querySelector(".opt")?.value,
staklo: row.querySelector(".staklo")?.value,
vrata: row.querySelector(".vrata")?.value,
roletna: row.querySelector(".roletna")?.value,
klizni: row.querySelector(".klizni")?.value,
boja: row.querySelector(".boja")?.value
});
});

aktivnaPonuda.klijent=klijent.value;
aktivnaPonuda.telefon=telefon.value;
aktivnaPonuda.popust=popust.value;
aktivnaPonuda.ukupno=rezultat.innerText;
aktivnaPonuda.stavke=data;

let i=svePonude.findIndex(p=>p.id==aktivnaPonuda.id);

if(i>-1) svePonude[i]=aktivnaPonuda;
else svePonude.push(aktivnaPonuda);

localStorage.setItem("svePonude", JSON.stringify(svePonude));

renderLista();
}

// LISTA
function renderLista(){
let div=document.getElementById("listaPonuda");
div.innerHTML="";
svePonude.forEach(p=>{
div.innerHTML+=`
<div style="border-bottom:1px solid #333; padding:5px;">
<b>#${p.broj}</b> ${p.klijent || "bez imena"}<br>
<small>${p.datum}</small><br>
<button onclick="ucitajPonudu(${p.id})">Učitaj</button>
<button onclick="obrisiPonudu(${p.id})">X</button>
</div>`;
});
}

// UCITAJ
function ucitajPonudu(id){
let p=svePonude.find(x=>x.id==id);
if(!p) return;
aktivnaPonuda=p;

klijent.value=p.klijent;
telefon.value=p.telefon;
popust.value=p.popust;

document.getElementById("tabela").innerHTML=`
<tr><th>Tip</th><th>Š</th><th>V</th><th>Profil</th><th>Otv</th><th>Opcije</th><th>Boja</th><th>Prikaz</th><th>X</th></tr>`;

p.stavke.forEach(item=>{
dodajRed(item.tip);
let row=document.querySelector("#tabela tr:last-child");
row.querySelector(".s").value=item.s;
row.querySelector(".v").value=item.v;

if(item.opt && row.querySelector(".opt")) row.querySelector(".opt").value=item.opt;
if(item.staklo && row.querySelector(".staklo")) row.querySelector(".staklo").value=item.staklo;
if(item.vrata && row.querySelector(".vrata")) row.querySelector(".vrata").value=item.vrata;
if(item.roletna && row.querySelector(".roletna")) row.querySelector(".roletna").value=item.roletna;
if(item.klizni && row.querySelector(".klizni")) row.querySelector(".klizni").value=item.klizni;
if(item.boja && row.querySelector(".boja")) row.querySelector(".boja").value=item.boja;
});

izracunaj();
}

// BRISI
function obrisiPonudu(id){
if(!confirm("Obrisati?")) return;
svePonude = svePonude.filter(p=>p.id!=id);
localStorage.setItem("svePonude", JSON.stringify(svePonude));
renderLista();
}

// PDF
function napraviPDF(){
const { jsPDF } = window.jspdf;
let doc=new jsPDF();
let y=10;

doc.text("GAZIPLAST PONUDA",10,y); y+=10;

let r=document.querySelectorAll("#tabela tr:not(:first-child)");

r.forEach((x,i)=>{
let s=x.querySelector(".s").value;
let v=x.querySelector(".v").value;
let tip=x.cells[0].innerText;
if(!s||!v) return;

if(y>240){doc.addPage();y=10;}

doc.text(`${i+1}. ${tip} ${s}x${v}`,10,y); y+=5;

let img=x.querySelector("canvas").toDataURL();
doc.addImage(img,"PNG",10,y,60,40);

y+=45;
});

doc.text("UKUPNO: "+rezultat.innerText,10,y);
doc.save("ponuda.pdf");
}

// INIT
renderLista();

</script>

</body>
</html>