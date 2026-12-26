<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#07111f">
<title>INTRAEDGE | Intraday Intelligence Terminal</title>
<style>
:root{--bg:#07111f;--panel:#0d1a2b;--panel2:#122238;--line:#20344d;--text:#e8f0fb;--muted:#8fa3bd;--green:#20d39a;--red:#ff647c;--blue:#6ba8ff;--amber:#f4bd55}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:14px/1.45 Inter,system-ui,Segoe UI,Arial,sans-serif}
button,input{font:inherit}button{cursor:pointer}.app{min-height:100vh;display:grid;grid-template-columns:225px 1fr}
aside{background:#091625;border-right:1px solid var(--line);padding:22px 14px;display:flex;flex-direction:column;gap:22px}
.brand{padding:0 10px}.brand strong{font-size:20px;letter-spacing:1.5px}.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:1.4px;margin-top:3px}
nav{display:grid;gap:7px}nav button{border:1px solid transparent;background:transparent;color:var(--muted);text-align:left;padding:11px 12px;border-radius:9px}
nav button.active,nav button:hover{background:#142943;color:#fff;border-color:#29486b}
.aside-note{margin-top:auto;color:var(--muted);font-size:11px;padding:10px;line-height:1.6}
main{min-width:0;padding:22px 24px 40px;max-width:1600px;width:100%;margin:auto}
.top{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;margin-bottom:20px}
h1{font-size:21px;margin:0}h2{font-size:15px;margin:0 0 12px}.sub{color:var(--muted);font-size:12px}
.pill{border:1px solid var(--line);padding:6px 10px;border-radius:20px;color:var(--muted);font-size:11px}
.grid{display:grid;gap:14px}.metrics{grid-template-columns:repeat(4,minmax(0,1fr));margin:14px 0}
.card,.panel{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:15px;min-width:0}
.metric-label{font-size:11px;color:var(--muted)}.metric-value{font-size:23px;font-weight:750;margin-top:5px}
.two{grid-template-columns:1.25fr .75fr}.three{grid-template-columns:repeat(3,minmax(0,1fr))}
.table-wrap{overflow:auto}table{width:100%;border-collapse:collapse;white-space:nowrap;font-size:12px}
th,td{padding:11px 9px;border-bottom:1px solid var(--line);text-align:left}th{color:var(--muted);font-weight:600;font-size:11px}
.stock-link{border:0;background:none;color:#dceaff;padding:0;font-weight:700;text-decoration:underline;text-decoration-color:#46698f;text-underline-offset:3px}
.stock-link:hover{color:var(--blue)}.buy{color:var(--green)}.sell{color:var(--red)}.neutral{color:var(--muted)}
.tag{display:inline-block;border-radius:6px;padding:4px 8px;font-size:10px;font-weight:800;background:#17372f;color:var(--green)}
.tag.selltag{background:#3b202b;color:var(--red)}.tag.reject{background:#3a2e1c;color:var(--amber)}
.toolbar{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.filter{background:var(--panel2);border:1px solid var(--line);color:var(--text);padding:8px 11px;border-radius:8px}
.search{min-width:190px;flex:1}
.action{background:#1c3b5d;color:#eaf3ff;border:1px solid #31577e;padding:8px 12px;border-radius:8px}
.action.active{background:#254f7b}.empty{padding:25px;text-align:center;color:var(--muted)}
.sector-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:8px}
.sector{padding:12px;border:1px solid var(--line);border-radius:9px;background:var(--panel2);font-size:11px}
.sector b{display:block;font-size:12px;margin-bottom:5px}
.note{border-left:3px solid var(--amber);padding:10px 12px;background:#282316;color:#ead9ad;border-radius:5px;font-size:11px;margin-top:12px}
.page{display:none}.page.active{display:block}
.overlay{display:none;position:fixed;inset:0;background:#020812d9;z-index:20;align-items:center;justify-content:center;padding:16px}
.overlay.open{display:flex}.modal{width:min(650px,100%);max-height:92vh;overflow:auto;background:#0d1a2b;border:1px solid #34506f;border-radius:16px;padding:20px;box-shadow:0 25px 90px #0009}
.modal-head{display:flex;justify-content:space-between;gap:12px;align-items:flex-start}
.close{background:#1b2c41;color:#fff;border:1px solid var(--line);border-radius:8px;padding:7px 11px}
.modal-price{font-size:23px;font-weight:800;margin:9px 0 2px}.scoreline{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:18px 0 10px}
.score{font-size:20px;font-weight:800}.checks{display:grid;gap:8px}
.check{display:flex;align-items:center;justify-content:space-between;background:var(--panel2);border:1px solid var(--line);border-radius:9px;padding:11px 13px}
.check-left{display:flex;align-items:center;gap:10px}.mark{font-size:18px;font-weight:900;width:22px;text-align:center}
.pass .mark{color:var(--green)}.fail .mark{color:var(--red)}
.result-box{margin-top:14px;padding:13px;border-radius:10px;border:1px solid var(--line);background:#101f31}
.result-title{font-weight:800;font-size:14px}.result-detail{font-size:11px;color:var(--muted);margin-top:4px}
footer{color:var(--muted);font-size:10px;margin-top:22px}
@media(max-width:900px){.app{grid-template-columns:1fr}aside{padding:12px 14px;border-right:0;border-bottom:1px solid var(--line);gap:12px}.brand{padding:0 4px}nav{display:flex;overflow:auto}nav button{white-space:nowrap;padding:9px}.aside-note{display:none}main{padding:16px}.two{grid-template-columns:1fr}}
@media(max-width:600px){.metrics{grid-template-columns:repeat(2,minmax(0,1fr))}.three{grid-template-columns:1fr}.sector-grid{grid-template-columns:repeat(2,minmax(0,1fr))}h1{font-size:18px}.modal{padding:15px}}
</style>
</head>
<body>
<div class="app">
<aside>
  <div class="brand"><strong>INTRAEDGE</strong><small>INTRADAY MARKET INTELLIGENCE</small></div>
  <nav id="nav">
    <button class="active" data-page="overview">Market Overview</button>
    <button data-page="scanner">Stock Scanner</button>
    <button data-page="indicators">INTRAEDGE Indicators</button>
    <button data-page="sectors">Sector Intelligence</button>
    <button data-page="oi">OI Intelligence</button>
  </nav>
  <div class="aside-note">NSE · F&amp;O Universe<br>Prototype interface · Demo data only</div>
</aside>
<main>
  <div class="top">
    <div><h1 id="pageTitle">Market Overview</h1><div class="sub">Intraday signals and market structure</div></div>
    <div class="pill">● DEMO DATA · NOT LIVE</div>
  </div>

  <section id="overview" class="page active">
    <div class="grid metrics">
      <div class="card"><div class="metric-label">Market Bias</div><div class="metric-value buy">Positive</div></div>
      <div class="card"><div class="metric-label">BUY Candidates</div><div class="metric-value" id="buyCount">—</div></div>
      <div class="card"><div class="metric-label">SELL Candidates</div><div class="metric-value" id="sellCount">—</div></div>
      <div class="card"><div class="metric-label">Trend-Aligned Stocks</div><div class="metric-value" id="alignedCount">—</div></div>
    </div>
    <div class="grid two">
      <div class="panel">
        <h2>Trading Opportunities</h2><div class="sub">Select any stock to inspect its five-timeframe trend validation.</div>
        <div class="table-wrap"><table><thead><tr><th>Stock</th><th>Price</th><th>Change</th><th>Signal</th><th>Trend</th></tr></thead><tbody id="overviewRows"></tbody></table></div>
      </div>
      <div class="panel">
        <h2>Sector of the Day</h2><div class="sub">Top buying and selling sectors · illustrative values</div>
        <div class="grid" style="grid-template-columns:1fr 1fr;margin-top:12px">
          <div><div class="buy" style="font-weight:800;margin-bottom:8px">TOP BUYING</div><div class="sub">Nifty Bank<br>Nifty Financial Services</div></div>
          <div><div class="sell" style="font-weight:800;margin-bottom:8px">TOP SELLING</div><div class="sub">Nifty IT<br>Nifty Media</div></div>
        </div>
        <div class="note">All prices, market readings and sample signals on this prototype are illustrative, not live exchange data.</div>
      </div>
    </div>
  </section>

  <section id="scanner" class="page">
    <div class="panel">
      <h2>Stock Scanner</h2><div class="sub">Tap a stock name to open the detailed eligibility panel.</div>
      <div class="toolbar">
        <button class="action active" data-filter="ALL">ALL</button>
        <button class="action" data-filter="BUY">BUY</button>
        <button class="action" data-filter="SELL">SELL</button>
        <input class="filter search" id="search" placeholder="Search stock symbol…">
      </div>
      <div class="table-wrap"><table><thead><tr><th>Stock</th><th>LTP</th><th>Change</th><th>Signal</th><th>Trend alignment</th><th>Eligibility</th></tr></thead><tbody id="scannerRows"></tbody></table></div>
    </div>
    <div class="note">A 5/5 trend match is mandatory. Trend alignment alone does not create a trade signal; the stock must also pass the platform's remaining signal qualification checks.</div>
  </section>

  <section id="indicators" class="page">
    <div class="panel"><h2>INTRAEDGE Indicators</h2><div class="sub">Premium access area</div><div class="empty">Indicator workspace will be available after data and access integration.</div></div>
  </section>

  <section id="sectors" class="page">
    <div class="panel"><h2>Sector Intelligence</h2><div class="sub">Sector heatmap workspace · values shown here are illustrative placeholders.</div><div class="sector-grid" id="sectorGrid"></div></div>
  </section>

  <section id="oi" class="page">
    <div class="panel"><h2>OI Intelligence</h2><div class="sub">Options open-interest analysis workspace</div><div class="empty">OI data connection is not configured in this prototype.</div></div>
  </section>

  <footer>Prototype only. No broker connection, live market feed, trade execution or investment recommendation is provided. Connect and validate a trusted market-data source before using signals in real trading.</footer>
</main>
</div>

<div class="overlay" id="stockOverlay" role="dialog" aria-modal="true" aria-labelledby="modalStock">
 <div class="modal">
  <div class="modal-head">
   <div><div class="sub">STOCK VALIDATION</div><h2 id="modalStock" style="font-size:20px;margin:3px 0">—</h2></div>
   <button class="close" id="closeModal" aria-label="Close">✕</button>
  </div>
  <div class="modal-price" id="modalPrice">—</div><div class="sub" id="modalChange">—</div>
  <div class="scoreline"><div><div class="sub">TIMEFRAME ALIGNMENT SCORE</div><div class="score" id="modalScore">—</div></div><div id="modalSide"></div></div>
  <div class="checks" id="timeframeChecks"></div>
  <div class="result-box"><div class="result-title" id="eligibilityTitle">—</div><div class="result-detail" id="eligibilityDetail">—</div></div>
  <div class="note">The panel displays trend direction only. Proprietary indicator calculations, parameters and screening thresholds are intentionally hidden.</div>
 </div>
</div>

<script>
const timeframes=["3m","5m","15m","30m","1D"];
// Illustrative sample records. Replace with validated market-data/API output before production.
const stocks=[
 {symbol:"RELIANCE",price:2948.4,change:1.62,signal:"BUY",basePass:true,trends:["Bullish","Bullish","Bullish","Bullish","Bullish"]},
 {symbol:"HDFCBANK",price:1678.45,change:1.28,signal:"BUY",basePass:true,trends:["Bullish","Bullish","Bullish","Bullish","Neutral"]},
 {symbol:"ICICIBANK",price:1236.5,change:1.45,signal:"BUY",basePass:true,trends:["Bullish","Bullish","Bullish","Bullish","Bullish"]},
 {symbol:"SBIN",price:842.3,change:0.94,signal:"BUY",basePass:true,trends:["Bullish","Bullish","Bullish","Neutral","Bullish"]},
 {symbol:"BHARTIARTL",price:1842.6,change:0.76,signal:"BUY",basePass:true,trends:["Bullish","Bullish","Bullish","Bullish","Bullish"]},
 {symbol:"CONCOR",price:387.0,change:-1.35,signal:"SELL",basePass:true,trends:["Bearish","Bearish","Bearish","Bearish","Bearish"]},
 {symbol:"CUMMINS",price:4197.0,change:-0.82,signal:"SELL",basePass:true,trends:["Bearish","Bearish","Bearish","Bearish","Neutral"]},
 {symbol:"TATASTEEL",price:164.2,change:-1.12,signal:"SELL",basePass:true,trends:["Bearish","Bearish","Bearish","Bearish","Bearish"]},
 {symbol:"INFY",price:1592.8,change:-0.72,signal:"SELL",basePass:true,trends:["Bearish","Bearish","Neutral","Bearish","Bearish"]},
 {symbol:"LT",price:3625.0,change:-0.44,signal:"SELL",basePass:true,trends:["Bearish","Bearish","Bearish","Bearish","Bearish"]}
];
let activeFilter="ALL";
const $=id=>document.getElementById(id);
function aligned(s){const required=s.signal==="BUY"?"Bullish":"Bearish";return s.trends.filter(t=>t===required).length;}
function eligible(s){return aligned(s)===5 && s.basePass===true;}
function eligibilityText(s){if(aligned(s)!==5)return "REJECTED — TREND MISMATCH";if(!s.basePass)return "REJECTED — SIGNAL CHECKS NOT PASSED";return s.signal+" ELIGIBLE";}
function fmt(n){return "₹"+Number(n).toLocaleString("en-IN",{minimumFractionDigits:2,maximumFractionDigits:2});}
function stockButton(s){return `<button class="stock-link" data-stock="${s.symbol}">${s.symbol}</button>`;}
function renderRows(){
 const filtered=stocks.filter(s=>(activeFilter==="ALL"||s.signal===activeFilter)&&s.symbol.includes($("search")?.value.toUpperCase()||""));
 const rows=filtered.map(s=>`<tr><td>${stockButton(s)}</td><td>${fmt(s.price)}</td><td class="${s.change>=0?"buy":"sell"}">${s.change>0?"+":""}${s.change.toFixed(2)}%</td><td><span class="tag ${s.signal==="SELL"?"selltag":""}">${s.signal}</span></td><td>${aligned(s)}/5</td><td><span class="tag ${eligible(s)?"": "reject"}">${eligible(s)?"ELIGIBLE":"REJECT"}</span></td></tr>`).join("");
 $("scannerRows").innerHTML=rows||`<tr><td colspan="6" class="empty">No matching stocks.</td></tr>`;
 $("overviewRows").innerHTML=stocks.slice(0,6).map(s=>`<tr><td>${stockButton(s)}</td><td>${fmt(s.price)}</td><td class="${s.change>=0?"buy":"sell"}">${s.change>0?"+":""}${s.change.toFixed(2)}%</td><td><span class="tag ${s.signal==="SELL"?"selltag":""}">${s.signal}</span></td><td>${aligned(s)}/5</td></tr>`).join("");
 document.querySelectorAll("[data-stock]").forEach(b=>b.addEventListener("click",()=>openStock(b.dataset.stock)));
}
function openStock(symbol){
 const s=stocks.find(x=>x.symbol===symbol);if(!s)return;
 const required=s.signal==="BUY"?"Bullish":"Bearish",score=aligned(s);
 $("modalStock").textContent=s.symbol;$("modalPrice").textContent=fmt(s.price);
 $("modalChange").textContent=(s.change>0?"+":"")+s.change.toFixed(2)+"% today · Sample data";
 $("modalScore").textContent=score+"/5";
 $("modalSide").innerHTML=`<span class="tag ${s.signal==="SELL"?"selltag":""}">${s.signal} SETUP</span>`;
 $("timeframeChecks").innerHTML=timeframes.map((tf,i)=>{
   const pass=s.trends[i]===required;
   return `<div class="check ${pass?"pass":"fail"}"><div class="check-left"><span class="mark">${pass?"✓":"✕"}</span><strong>${tf}</strong></div><span class="${pass?(s.signal==="BUY"?"buy":"sell"):"neutral"}">${s.trends[i]}</span></div>`;
 }).join("");
 $("eligibilityTitle").textContent=eligibilityText(s);
 $("eligibilityTitle").className="result-title "+(eligible(s)?(s.signal==="BUY"?"buy":"sell"):"");
 $("eligibilityDetail").textContent=score!==5
  ? `Required: ${required} on all five timeframes. At least one timeframe is mixed or neutral, so this stock is rejected.`
  : (s.basePass?`All five timeframes match ${required}. The sample record also passes the remaining signal qualification flag.`:"Trend alignment passes, but the remaining signal qualification checks do not.");
 $("stockOverlay").classList.add("open");
}
function renderSectors(){
 const names=["Nifty Bank","Nifty Auto","Nifty Financial Services","Nifty IT","Nifty Pharma","Nifty FMCG","Nifty Metal","Nifty Realty","Nifty Energy","Nifty PSU Bank","Nifty Media","Nifty Oil & Gas","Nifty Consumer Durables","Nifty Healthcare","Nifty Chemicals","Nifty Capital Markets","Nifty Infrastructure","Nifty Services Sector","Nifty Commodities","Nifty CPSE","Nifty PSE","Nifty MNC","Nifty India Defence","Nifty India Tourism","Nifty India Manufacturing","Nifty India Digital","Nifty Housing","Nifty Mobility","Nifty Rural","Nifty Transportation & Logistics","Nifty MidSmall Financial Services","Nifty MidSmall Healthcare","Nifty MidSmall IT & Telecom","Nifty MidSmall India Consumption"];
 $("sectorGrid").innerHTML=names.map((n,i)=>`<div class="sector"><b>${n}</b><span class="${i%3===0?"buy":i%3===1?"sell":"neutral"}">${i%3===0?"+0.8%":i%3===1?"−0.4%":"0.0%"}</span><div class="sub">Illustrative</div></div>`).join("");
}
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>{
 document.querySelectorAll("nav button").forEach(x=>x.classList.toggle("active",x===b));
 document.querySelectorAll(".page").forEach(p=>p.classList.toggle("active",p.id===b.dataset.page));
 $("pageTitle").textContent=b.textContent;
}));
document.querySelectorAll("[data-filter]").forEach(b=>b.addEventListener("click",()=>{
 activeFilter=b.dataset.filter;document.querySelectorAll("[data-filter]").forEach(x=>x.classList.toggle("active",x===b));renderRows();
}));
$("search").addEventListener("input",renderRows);
$("closeModal").addEventListener("click",()=>$("stockOverlay").classList.remove("open"));
$("stockOverlay").addEventListener("click",e=>{if(e.target===$("stockOverlay"))$("stockOverlay").classList.remove("open")});
document.addEventListener("keydown",e=>{if(e.key==="Escape")$("stockOverlay").classList.remove("open")});
$("buyCount").textContent=stocks.filter(s=>s.signal==="BUY"&&eligible(s)).length;
$("sellCount").textContent=stocks.filter(s=>s.signal==="SELL"&&eligible(s)).length;
$("alignedCount").textContent=stocks.filter(eligible).length;
renderRows();renderSectors();
</script>
</body>
</html>
