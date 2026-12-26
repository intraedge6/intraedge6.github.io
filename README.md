# intraedge6.github.io
Intraday Stock Market Intelligence Platform – INTRAEDGE

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INTRAEDGE | Market Intelligence</title>
<style>
:root {
  --bg:#080d16;
  --panel:#111a28;
  --panel2:#162235;
  --line:#263449;
  --text:#edf3fc;
  --muted:#8291a8;
  --green:#20d69a;
  --red:#ff6478;
  --blue:#5798ff;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--bg);color:var(--text);
 font-family:Arial,sans-serif;font-size:14px;
}
header{
 height:66px;background:#0c1421;border-bottom:1px solid var(--line);
 display:flex;align-items:center;justify-content:space-between;
 padding:0 22px;position:sticky;top:0;z-index:5;
}
.logo{font-size:22px;font-weight:800;letter-spacing:2px}
.logo span{color:var(--green)}
.live{color:var(--green);font-size:11px}
.layout{display:flex;min-height:calc(100vh - 66px)}
nav{
 width:205px;background:#0c1421;border-right:1px solid var(--line);
 padding:22px 12px;flex-shrink:0;
}
.nav-title{font-size:10px;color:var(--muted);padding:8px}
.nav-btn{
 width:100%;text-align:left;padding:13px 12px;margin:3px 0;
 border:0;border-radius:7px;background:transparent;color:#9eacc0;
 cursor:pointer;font-size:13px;
}
.nav-btn.active,.nav-btn:hover{
 background:#1b2b40;color:var(--green);
}
main{flex:1;padding:24px;min-width:0;max-width:1500px}
.page{display:none}
.page.active{display:block}
h1{font-size:23px;margin:0 0 7px}
.sub{color:var(--muted);margin-bottom:22px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:13px}
.card{
 background:var(--panel);border:1px solid var(--line);
 border-radius:10px;padding:16px;min-width:0;
}
.card small{color:var(--muted)}
.value{font-size:23px;font-weight:700;margin:12px 0 5px}
.up{color:var(--green)}
.down{color:var(--red)}
.neutral{color:var(--muted)}
.section-title{font-size:16px;font-weight:bold;margin:26px 0 13px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:14px}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th,td{padding:13px 10px;border-bottom:1px solid var(--line);text-align:left}
th{font-size:11px;color:var(--muted)}
td{font-size:12px}
.table-wrap{overflow-x:auto}
.signal{
 display:inline-block;padding:5px 9px;border-radius:5px;
 font-size:10px;font-weight:bold;background:#153b31;color:var(--green)
}
.sell{background:#3b202a;color:var(--red)}
.heatmap{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.heat{
 background:#153b31;border:1px solid #235342;
 padding:12px 8px;border-radius:7px;text-align:center;
 font-size:11px;
}
.heat.negative{background:#3b202a;border-color:#66313c}
.heat.flat{background:#202b3b;border-color:#344359}
.heat strong{display:block;margin-top:7px;font-size:13px}
.btn{
 background:#1c2e45;color:var(--text);border:1px solid var(--line);
 border-radius:6px;padding:9px 13px;cursor:pointer;
}
.btn.selected{border-color:var(--green);color:var(--green)}
.search{
 background:#0b1320;color:white;border:1px solid var(--line);
 padding:11px;border-radius:6px;width:100%;margin-bottom:12px;
}
.footer{color:var(--muted);font-size:10px;margin-top:30px}
.lock{text-align:center;padding:45px 15px}
.lock-icon{font-size:36px;color:var(--green)}
@media(max-width:850px){
 .layout{display:block}
 nav{
  width:100%;display:flex;overflow-x:auto;padding:7px;
  position:sticky;top:66px;z-index:4;border-right:0;
  border-bottom:1px solid var(--line);
 }
 .nav-title{display:none}
 .nav-btn{white-space:nowrap;width:auto;flex-shrink:0}
 main{padding:17px 12px}
 .grid{grid-template-columns:repeat(2,minmax(0,1fr))}
 .two{grid-template-columns:1fr}
 .heatmap{grid-template-columns:repeat(3,1fr)}
}
@media(max-width:380px){
 .heatmap{grid-template-columns:repeat(2,1fr)}
}
</style>
</head>
<body>

<header>
 <div class="logo">INTRA<span>EDGE</span></div>
 <div class="live">● MARKET TERMINAL</div>
</header>

<div class="layout">
<nav>
 <div class="nav-title">MARKET INTELLIGENCE</div>
 <button class="nav-btn active" onclick="showPage('overview',this)">▦ Market Overview</button>
 <button class="nav-btn" onclick="showPage('scanner',this)">⌕ Stock Scanner</button>
 <button class="nav-btn" onclick="showPage('indicators',this)">✦ INTRAEDGE Indicators</button>
 <button class="nav-btn" onclick="showPage('sector',this)">▥ Sector Intelligence</button>
 <button class="nav-btn" onclick="showPage('oi',this)">◈ OI Intelligence</button>
</nav>

<main>

<section id="overview" class="page active">
 <h1>Market Overview</h1>
 <div class="sub">Indian Equity Market | Intraday Intelligence</div>

 <div class="grid">
  <div class="card">
   <small>NIFTY 50</small>
   <div class="value">24,850.00</div>
   <span class="up">▲ 0.65%</span>
  </div>
  <div class="card">
   <small>BANK NIFTY</small>
   <div class="value">58,420.00</div>
   <span class="up">▲ 0.42%</span>
  </div>
  <div class="card">
   <small>INDIA VIX</small>
   <div class="value">13.85</div>
   <span class="down">▼ 1.20%</span>
  </div>
  <div class="card">
   <small>MARKET BREADTH</small>
   <div class="value">62 : 38</div>
   <span class="up">Positive bias</span>
  </div>
 </div>

 <div class="section-title">Market Direction</div>
 <div class="two">
  <div class="card">
   <small>ADVANCE / DECLINE</small>
   <div class="value up">62% Advancing</div>
   <p class="sub">Illustrative market breadth</p>
  </div>
  <div class="card">
   <small>INTRADAY MARKET BIAS</small>
   <div class="value up">BULLISH</div>
   <p class="sub">Illustrative market assessment</p>
  </div>
 </div>

 <div class="section-title">Today's Opportunities</div>
 <div class="two">
  <div class="card">
   <span class="signal">BUY SIDE</span>
   <div class="value up">12 Stocks</div>
   <small>Illustrative bullish opportunities</small>
  </div>
  <div class="card">
   <span class="signal sell">SELL SIDE</span>
   <div class="value down">08 Stocks</div>
   <small>Illustrative bearish opportunities</small>
  </div>
 </div>
</section>

<section id="scanner" class="page">
 <h1>Stock Scanner</h1>
 <div class="sub">F&O Universe | Intraday Stock Intelligence</div>
 <div class="card">
  <button class="btn selected" onclick="filterStocks('ALL',this)">ALL</button>
  <button class="btn" onclick="filterStocks('BUY',this)">BUY</button>
  <button class="btn" onclick="filterStocks('SELL',this)">SELL</button>
  <input class="search" style="margin-top:15px" id="search" placeholder="Search stock..." oninput="searchStocks()">
  <div class="table-wrap">
   <table>
    <thead><tr><th>STOCK</th><th>PRICE</th><th>CHANGE</th><th>SIGNAL</th><th>RATING</th></tr></thead>
    <tbody id="stockRows">
     <tr data-side="BUY"><td>RELIANCE</td><td>1,420</td><td class="up">+1.25%</td><td><span class="signal">BUY</span></td><td>★★★★</td></tr>
     <tr data-side="BUY"><td>HDFCBANK</td><td>1,980</td><td class="up">+0.85%</td><td><span class="signal">BUY</span></td><td>★★★</td></tr>
     <tr data-side="BUY"><td>ICICIBANK</td><td>1,350</td><td class="up">+1.10%</td><td><span class="signal">BUY</span></td><td>★★★★</td></tr>
     <tr data-side="BUY"><td>SBIN</td><td>810</td><td class="up">+0.75%</td><td><span class="signal">BUY</span></td><td>★★★</td></tr>
     <tr data-side="SELL"><td>CONCOR</td><td>390</td><td class="down">-1.35%</td><td><span class="signal sell">SELL</span></td><td>★★★★</td></tr>
     <tr data-side="SELL"><td>CUMMINS</td><td>4,220</td><td class="down">-0.90%</td><td><span class="signal sell">SELL</span></td><td>★★★</td></tr>
     <tr data-side="SELL"><td>TATASTEEL</td><td>165</td><td class="down">-0.65%</td><td><span class="signal sell">SELL</span></td><td>★★★</td></tr>
    </tbody>
   </table>
  </div>
 </div>
 <p class="footer">Demonstration stocks and prices only. Not live market data.</p>
</section>

<section id="indicators" class="page">
 <h1>INTRAEDGE Indicators</h1>
 <div class="sub">Premium Market Intelligence</div>
 <div class="card lock">
  <div class="lock-icon">✦</div>
  <h2>Premium Access</h2>
  <p class="sub">Unlock advanced INTRAEDGE market signals and intelligence.</p>
  <button class="btn selected">COMING SOON</button>
 </div>
</section>

<section id="sector" class="page">
 <h1>Sector Intelligence</h1>
 <div class="sub">Sector strength and market participation</div>
 <div class="two">
  <div class="card">
   <small>TOP BUYING SECTOR</small>
   <div class="value up">AUTO</div>
  </div>
  <div class="card">
   <small>TOP SELLING SECTOR</small>
   <div class="value down">METAL</div>
  </div>
 </div>
 <div class="section-title">Sector Heatmap</div>
 <div class="heatmap" id="heatmap"></div>
</section>

<section id="oi" class="page">
 <h1>OI Intelligence</h1>
 <div class="sub">Open Interest Market Analysis</div>
 <div class="grid">
  <div class="card"><small>CALL OI</small><div class="value">--</div><small>Awaiting data</small></div>
  <div class="card"><small>PUT OI</small><div class="value">--</div><small>Awaiting data</small></div>
  <div class="card"><small>PUT-CALL RATIO</small><div class="value">--</div><small>Awaiting data</small></div>
  <div class="card"><small>OI BIAS</small><div class="value neutral">--</div><small>Awaiting data</small></div>
 </div>
 <div class="section-title">OI Analysis</div>
 <div class="card">
  <p class="sub">Live options-chain data integration will be added in a future version.</p>
  <span class="signal">DATA CONNECTION PENDING</span>
 </div>
</section>

<div class="footer">
 INTRAEDGE © 2026 | INTRADAY MARKET INTELLIGENCE
 <br><br>Prototype only. Not investment advice.
</div>
</main>
</div>

<script>
function showPage(id,btn){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
 btn.classList.add('active');
}
function filterStocks(side,btn){
 document.querySelectorAll('#scanner .btn').forEach(b=>b.classList.remove('selected'));
 btn.classList.add('selected');
 document.querySelectorAll('#stockRows tr').forEach(row=>{
 row.style.display=(side==='ALL'||row.dataset.side===side)?'':'none';
 });
}
function searchStocks(){
 const q=document.getElementById('search').value.toUpperCase();
 document.querySelectorAll('#stockRows tr').forEach(row=>{
 row.style.display=row.innerText.toUpperCase().includes(q)?'':'none';
 });
}
const sectors=[
 ['AUTO','+1.4','up'],['BANK','+0.8','up'],
 ['FINANCIAL','+0.6','up'],['FMCG','+0.3','up'],
 ['IT','-0.4','negative'],['MEDIA','-0.7','negative'],
 ['METAL','-1.2','negative'],['PHARMA','+0.5','up'],
 ['PSU BANK','+0.9','up'],['PRIVATE BANK','+0.7','up'],
 ['REALTY','-0.5','negative'],['HEALTHCARE','+0.4','up'],
 ['CONSUMER DURABLES','+0.2','up'],['OIL & GAS','-0.3','negative'],
 ['CHEMICALS','+0.1','up'],['CAPITAL MARKETS','+0.6','up'],
 ['DEFENCE','+0.8','up'],['DIGITAL','+0.4','up'],
 ['MANUFACTURING','+0.5','up'],['TOURISM','-0.2','negative'],
 ['CONSUMPTION','+0.3','up'],['INFRASTRUCTURE','+0.6','up'],
 ['SERVICES','+0.2','up'],['MNC','+0.1','up'],
 ['CORPORATE GROUPS','+0.4','up'],['EV & MOBILITY','+0.5','up'],
 ['MIDSMALL FINANCIAL','+0.3','up'],['MIDSMALL HEALTHCARE','+0.2','up'],
 ['MIDSMALL IT','-0.2','negative'],['MIDSMALL CONSUMPTION','+0.1','up'],
 ['MIDSMALL DEFENCE','+0.4','up'],['MIDSMALL MANUFACTURING','+0.3','up'],
 ['MIDSMALL TOURISM','-0.1','negative'],['OTHER INDUSTRIES','0.0','flat']
];
document.getElementById('heatmap').innerHTML=sectors.map(s=>
 `<div class="heat ${s[2]}">${s[0]}<strong>${s[1]}%</strong></div>`
).join('');
</script>
</body>
</html>
