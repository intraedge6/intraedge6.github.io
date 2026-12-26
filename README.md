
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080e18">
<title>INTRAEDGE | Institutional Market Intelligence</title>
<style>
:root{
--bg:#080e18;--sidebar:#0c1523;--panel:#111d2d;
--panel2:#17263a;--border:#26364b;
--text:#edf3fc;--muted:#8999b0;
--green:#20d6a0;--red:#ff6378;--blue:#65a5ff;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);
font-family:Arial,Helvetica,sans-serif;font-size:13px}
button,input{font:inherit}
.header{
height:64px;background:#0b1421;border-bottom:1px solid var(--border);
display:flex;align-items:center;justify-content:space-between;
padding:0 22px;position:sticky;top:0;z-index:10
}
.logo{font-size:23px;font-weight:800;letter-spacing:2px}
.logo span{color:var(--green)}
.header-right{display:flex;align-items:center;gap:17px;color:var(--muted)}
.live{color:var(--green);font-size:11px}
.layout{display:flex;min-height:calc(100vh - 64px)}
.sidebar{
width:215px;background:var(--sidebar);
border-right:1px solid var(--border);
padding:20px 12px;flex-shrink:0
}
.nav-label{font-size:10px;letter-spacing:1.5px;
color:var(--muted);padding:9px 12px}
.nav{
display:block;width:100%;padding:13px 12px;
margin:3px 0;background:transparent;border:0;
border-radius:6px;text-align:left;color:#a6b4c8;
cursor:pointer;font-size:12px
}
.nav:hover,.nav.active{background:#1a2c42;color:var(--green)}
.nav-icon{display:inline-block;width:25px}
main{flex:1;min-width:0;max-width:1600px;padding:24px}
.page{display:none}.page.active{display:block}
.heading{
display:flex;justify-content:space-between;align-items:center;
flex-wrap:wrap;gap:12px;margin-bottom:22px
}
h1{font-size:23px;margin:0 0 6px}
.subtitle{font-size:11px;color:var(--muted)}
.tag{
font-size:10px;padding:7px 10px;border-radius:4px;
border:1px solid var(--border);color:var(--muted)
}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.three{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.card{
background:var(--panel);border:1px solid var(--border);
border-radius:8px;padding:15px;min-width:0
}
.label{font-size:10px;letter-spacing:.8px;color:var(--muted)}
.value{font-size:23px;font-weight:700;margin:12px 0 6px}
.green{color:var(--green)}.red{color:var(--red)}
.muted{color:var(--muted)}
.section{
display:flex;justify-content:space-between;align-items:center;
gap:10px;margin:25px 0 12px
}
.section h2{font-size:15px;margin:0}
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th{
font-size:10px;color:var(--muted);letter-spacing:.7px;
text-align:left;padding:13px 10px;border-bottom:1px solid var(--border)
}
td{padding:13px 10px;border-bottom:1px solid #1e2b3d;font-size:12px}
tbody tr:hover{background:#17263a}
.pill{
display:inline-block;padding:5px 9px;border-radius:4px;
font-size:10px;font-weight:bold
}
.buy{background:#123c31;color:var(--green)}
.sell{background:#40212c;color:var(--red)}
.neutral{background:#27354a;color:#b9c7d9}
.tabs{display:flex;gap:7px;flex-wrap:wrap}
.tab{
background:#111d2d;color:var(--muted);
border:1px solid var(--border);border-radius:5px;
padding:8px 13px;cursor:pointer
}
.tab.active{color:var(--green);border-color:var(--green)}
.search{
width:100%;max-width:270px;padding:10px;
border:1px solid var(--border);border-radius:5px;
background:#0b1421;color:white;outline:none
}
.heatmap{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:9px}
.heat{
padding:12px 10px;border-radius:6px;
background:#12372e;border:1px solid #245442
}
.heat.negative{background:#39212b;border-color:#60313e}
.heat.flat{background:#202d40;border-color:#34445a}
.heat strong{display:block;font-size:14px;margin-top:8px}
.heat small{font-size:10px;color:#c0cede}
.trend{
display:flex;justify-content:space-between;align-items:center;
padding:12px 0;border-bottom:1px solid var(--border)
}
.bar{height:7px;background:#29384b;border-radius:10px;overflow:hidden}
.bar span{height:100%;display:block;background:var(--green)}
.lock{text-align:center;padding:45px 15px}
.lock-icon{font-size:38px;color:var(--green)}
.footer{
margin-top:32px;padding:17px 0;
border-top:1px solid var(--border);
color:var(--muted);font-size:10px
}
.note{font-size:10px;color:var(--muted);margin-top:16px}
@media(max-width:900px){
.sidebar{width:180px}
.grid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:650px){
.header{height:57px;padding:0 13px}
.logo{font-size:19px}
.layout{display:block}
.sidebar{
width:100%;display:flex;overflow-x:auto;
padding:6px;position:sticky;top:57px;z-index:8;
border-right:0;border-bottom:1px solid var(--border)
}
.nav-label{display:none}
.nav{width:auto;white-space:nowrap;flex-shrink:0;padding:11px}
.nav-icon{width:auto;margin-right:5px}
main{padding:17px 11px}
.grid{gap:8px}
.card{padding:12px}
.value{font-size:19px}
.two{grid-template-columns:1fr}
.heatmap{grid-template-columns:repeat(2,minmax(0,1fr))}
}
</style>
</head>
<body>

<header class="header">
 <div class="logo">INTRA<span>EDGE</span></div>
 <div class="header-right">
  <span class="live">● TERMINAL</span>
  <span>NSE | INDIA</span>
 </div>
</header>

<div class="layout">

<aside class="sidebar">
 <div class="nav-label">MARKET INTELLIGENCE</div>
 <button class="nav active" onclick="showPage('overview',this)">
  <span class="nav-icon">▦</span>Market Overview
 </button>
 <button class="nav" onclick="showPage('scanner',this)">
  <span class="nav-icon">⌕</span>Stock Scanner
 </button>
 <button class="nav" onclick="showPage('indicators',this)">
  <span class="nav-icon">✦</span>INTRAEDGE Indicators
 </button>
 <button class="nav" onclick="showPage('sector',this)">
  <span class="nav-icon">▥</span>Sector Intelligence
 </button>
 <button class="nav" onclick="showPage('oi',this)">
  <span class="nav-icon">◈</span>OI Intelligence
 </button>
</aside>

<main>

<!-- MARKET OVERVIEW -->
<section id="overview" class="page active">
 <div class="heading">
  <div>
   <h1>Market Overview</h1>
   <div class="subtitle">Indian Equity Market | Intraday Intelligence</div>
  </div>
  <span class="tag">DEMO DATA · NOT LIVE</span>
 </div>

 <div class="grid">
  <div class="card">
   <div class="label">NIFTY 50</div>
   <div class="value">24,850.00</div>
   <span class="green">▲ 0.65%</span>
  </div>
  <div class="card">
   <div class="label">BANK NIFTY</div>
   <div class="value">58,420.00</div>
   <span class="green">▲ 0.42%</span>
  </div>
  <div class="card">
   <div class="label">INDIA VIX</div>
   <div class="value">13.85</div>
   <span class="red">▼ 1.20%</span>
  </div>
  <div class="card">
   <div class="label">MARKET BREADTH</div>
   <div class="value">62 : 38</div>
   <span class="green">Positive bias</span>
  </div>
 </div>

 <div class="section"><h2>Market Participation</h2><span class="tag">ILLUSTRATIVE</span></div>
 <div class="two">
  <div class="card">
   <div class="label">ADVANCES</div>
   <div class="value green">62%</div>
   <div class="bar"><span style="width:62%"></span></div>
  </div>
  <div class="card">
   <div class="label">DECLINES</div>
   <div class="value red">38%</div>
   <div class="bar"><span style="width:38%;background:var(--red)"></span></div>
  </div>
 </div>

 <div class="section">
  <h2>Sector of the Day</h2>
  <span class="tag">TOP 2 BUYING / SELLING</span>
 </div>
 <div class="two">
  <div class="card">
   <div class="label green">TOP BUYING SECTORS</div>
   <div class="trend"><b>AUTO</b><span class="green">+1.40%</span></div>
   <div class="trend"><b>BANK</b><span class="green">+0.85%</span></div>
  </div>
  <div class="card">
   <div class="label red">TOP SELLING SECTORS</div>
   <div class="trend"><b>METAL</b><span class="red">-1.20%</span></div>
   <div class="trend"><b>IT</b><span class="red">-0.75%</span></div>
  </div>
 </div>

 <div class="section"><h2>Market Opportunities</h2></div>
 <div class="two">
  <div class="card">
   <span class="pill buy">BUY SIDE</span>
   <div class="value green">12 Stocks</div>
   <span class="muted">Illustrative signals</span>
  </div>
  <div class="card">
   <span class="pill sell">SELL SIDE</span>
   <div class="value red">08 Stocks</div>
   <span class="muted">Illustrative signals</span>
  </div>
 </div>
</section>

<!-- STOCK SCANNER -->
<section id="scanner" class="page">
 <div class="heading">
  <div>
   <h1>Stock Scanner</h1>
   <div class="subtitle">F&O Universe | Intraday Opportunities</div>
  </div>
  <span class="tag">DEMO DATA</span>
 </div>

 <div class="card">
  <div class="tabs" id="filters">
   <button class="tab active" onclick="filterStocks('ALL',this)">ALL</button>
   <button class="tab" onclick="filterStocks('BUY',this)">BUY</button>
   <button class="tab" onclick="filterStocks('SELL',this)">SELL</button>
  </div>

  <div style="margin:15px 0">
   <input class="search" id="stockSearch"
    placeholder="Search stock..." oninput="searchStocks()">
  </div>

  <div class="table-wrap">
   <table>
    <thead>
     <tr>
      <th>STOCK</th><th>PRICE</th><th>CHANGE</th>
      <th>SIGNAL</th><th>STRENGTH</th>
     </tr>
    </thead>
    <tbody id="stocks">
     <tr data-side="BUY"><td>RELIANCE</td><td>1,420.00</td><td class="green">+1.25%</td><td><span class="pill buy">BUY</span></td><td>★★★★</td></tr>
     <tr data-side="BUY"><td>HDFCBANK</td><td>1,980.00</td><td class="green">+0.85%</td><td><span class="pill buy">BUY</span></td><td>★★★★</td></tr>
     <tr data-side="BUY"><td>ICICIBANK</td><td>1,350.00</td><td class="green">+1.10%</td><td><span class="pill buy">BUY</span></td><td>★★★★</td></tr>
     <tr data-side="BUY"><td>SBIN</td><td>810.00</td><td class="green">+0.75%</td><td><span class="pill buy">BUY</span></td><td>★★★</td></tr>
     <tr data-side="SELL"><td>CONCOR</td><td>390.00</td><td class="red">-1.35%</td><td><span class="pill sell">SELL</span></td><td>★★★★</td></tr>
     <tr data-side="SELL"><td>CUMMINS</td><td>4,220.00</td><td class="red">-0.90%</td><td><span class="pill sell">SELL</span></td><td>★★★</td></tr>
     <tr data-side="SELL"><td>TATASTEEL</td><td>165.00</td><td class="red">-0.65%</td><td><span class="pill sell">SELL</span></td><td>★★★</td></tr>
    </tbody>
   </table>
  </div>
 </div>

 <div class="section"><h2>Multi-Timeframe Trend</h2></div>
 <div class="card">
  <div class="trend"><b>3 MIN</b><span class="pill buy">BULLISH</span></div>
  <div class="trend"><b>5 MIN</b><span class="pill buy">BULLISH</span></div>
  <div class="trend"><b>15 MIN</b><span class="pill buy">BULLISH</span></div>
  <div class="trend"><b>30 MIN</b><span class="pill neutral">NEUTRAL</span></div>
  <div class="trend"><b>1 HOUR</b><span class="pill neutral">NEUTRAL</span></div>
 </div>
 <p class="note">Sample data only. Live market integration is pending.</p>
</section>

<!-- PREMIUM INDICATORS -->
<section id="indicators" class="page">
 <div class="heading">
  <div>
   <h1>INTRAEDGE Indicators</h1>
   <div class="subtitle">Proprietary Market Intelligence</div>
  </div>
  <span class="tag">PREMIUM</span>
 </div>
 <div class="card lock">
  <div class="lock-icon">✦</div>
  <h2>INTRAEDGE Premium</h2>
  <p class="muted">Advanced market signals and intelligence.</p>
  <span class="pill neutral">COMING SOON</span>
 </div>
</section>

<!-- SECTOR INTELLIGENCE -->
<section id="sector" class="page">
 <div class="heading">
  <div>
   <h1>Sector Intelligence</h1>
   <div class="subtitle">Sector Performance | Market Participation</div>
  </div>
  <span class="tag">34 INDICES · DEMO DATA</span>
 </div>

 <div class="section"><h2>Sector Heatmap</h2></div>
 <div class="heatmap" id="heatmap"></div>
 <p class="note">Illustrative performance values. Official index membership and names should be verified before live integration.</p>
</section>

<!-- OI INTELLIGENCE -->
<section id="oi" class="page">
 <div class="heading">
  <div>
   <h1>OI Intelligence</h1>
   <div class="subtitle">Options Market Positioning</div>
  </div>
  <span class="tag">DATA CONNECTION PENDING</span>
 </div>

 <div class="grid">
  <div class="card"><div class="label">CALL OI</div><div class="value">--</div><small class="muted">Awaiting data</small></div>
  <div class="card"><div class="label">PUT OI</div><div class="value">--</div><small class="muted">Awaiting data</small></div>
  <div class="card"><div class="label">PUT-CALL RATIO</div><div class="value">--</div><small class="muted">Awaiting data</small></div>
  <div class="card"><div class="label">OI BIAS</div><div class="value muted">--</div><small class="muted">Awaiting data</small></div>
 </div>

 <div class="section"><h2>Options Chain Intelligence</h2></div>
 <div class="card">
  <p class="muted">Live options-chain data integration will be added in a future release.</p>
  <span class="pill neutral">AWAITING DATA CONNECTION</span>
 </div>
</section>

<footer class="footer">
 <b>INTRAEDGE</b> | INTRADAY MARKET INTELLIGENCE
 <p>Prototype interface. Sample figures are not live market data or trading recommendations.</p>
</footer>

</main>
</div>

<script>
function showPage(id,button){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.nav').forEach(b=>b.classList.remove('active'));
 button.classList.add('active');
 window.scrollTo(0,0);
}

let currentFilter='ALL';

function filterStocks(side,button){
 currentFilter=side;
 document.querySelectorAll('#filters .tab').forEach(b=>b.classList.remove('active'));
 button.classList.add('active');
 searchStocks();
}

function searchStocks(){
 const q=document.getElementById('stockSearch').value.toUpperCase();
 document.querySelectorAll('#stocks tr').forEach(row=>{
  const sideMatch=currentFilter==='ALL'||row.dataset.side===currentFilter;
  const textMatch=row.innerText.toUpperCase().includes(q);
  row.style.display=sideMatch&&textMatch?'':'none';
 });
}

const sectors=[
['Auto','+1.40','up'],
['Bank','+0.85','up'],
['Capital Goods','+0.55','up'],
['Cement','+0.20','up'],
['Chemicals','-0.35','down'],
['Commercial Services','+0.25','up'],
['Construction','+0.45','up'],
['Consumer Durables','+0.30','up'],
['Consumer Services','-0.20','down'],
['Financial Services','+0.65','up'],
['Financial Services 25/50','+0.50','up'],
['Financial Services Ex Bank','+0.40','up'],
['FMCG','+0.15','up'],
['Healthcare','+0.35','up'],
['Hospitals','+0.25','up'],
['Housing Finance','-0.15','down'],
['Insurance','+0.20','up'],
['IT','-0.75','down'],
['Media','-0.45','down'],
['Metal','-1.20','down'],
['NBFC','+0.30','up'],
['Oil and Gas','-0.25','down'],
['Pharma','+0.40','up'],
['Power','+0.55','up'],
['Private Bank','+0.70','up'],
['PSU Bank','+0.35','up'],
['Realty','-0.40','down'],
['REITs and Realty','-0.10','down'],
['Retail','+0.20','up'],
['Telecommunications','+0.45','up'],
['Nifty500 Healthcare','+0.30','up'],
['MidSmall Financial Services','+0.25','up'],
['MidSmall Healthcare','-0.15','down'],
['MidSmall IT and Telecom','-0.35','down']
];

document.getElementById('heatmap').innerHTML=sectors.map(s=>
 `<div class="heat ${s[2]==='down'?'negative':'flat'}">
 <small>${s[0]}</small>
 <strong class="${s[2]==='down'?'red':'green'}">${s[1]}%</strong>
 </div>`
).join('');
</script>
</body>
</html>
