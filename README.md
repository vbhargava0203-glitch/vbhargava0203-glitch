<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Bhargava Vagathuri | ML and AI engineering</title>
<meta name="description" content="Computer Science undergraduate building reproducible ML experiments, analytics apps and data pipelines.">
<style>
:root{--bg:#f5f5f7;--card:#fff;--ink:#1d1d1f;--mute:#5f5f66;--line:#d8d8de;--blue:#0066cc;--on:#fff;--glass:rgba(245,245,247,.75);color-scheme:light}
:root[data-theme=dark]{--bg:#000;--card:#161618;--ink:#f5f5f7;--mute:#a1a1a8;--line:#333338;--blue:#4ea3ff;--on:#000;--glass:rgba(0,0,0,.7);color-scheme:dark}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{background:var(--bg);color:var(--ink);font:17px/1.55 -apple-system,BlinkMacSystemFont,"SF Pro Text","Segoe UI",Roboto,sans-serif;overflow-x:hidden}
a{color:var(--blue)}
:focus-visible{outline:3px solid var(--blue);outline-offset:3px}
.skip{position:absolute;left:-999px}.skip:focus{left:12px;top:12px;z-index:20;background:var(--card);padding:10px}
header{position:sticky;top:12px;z-index:10;width:min(980px,94%);margin:12px auto 0;border:1px solid var(--line);border-radius:28px;background:var(--glass);backdrop-filter:blur(20px) saturate(1.6);-webkit-backdrop-filter:blur(20px) saturate(1.6)}
nav{display:flex;align-items:center;gap:8px;padding:8px 14px;font-size:14px}
nav b{margin-right:auto}
#menu a{color:var(--mute);text-decoration:none;padding:6px 10px;border-radius:20px}
#menu a[aria-current]{color:var(--ink);background:var(--line)}
button,.btn{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:30px;padding:8px 16px;text-decoration:none;display:inline-block;transition:transform .2s}
.btn:hover,button:hover{transform:translateY(-2px)}
.primary{background:var(--blue);border-color:var(--blue);color:var(--on)}
#burger{display:none}
section{width:min(1080px,90%);margin:auto;padding:110px 0 0}
h1{font-size:clamp(3.2rem,11vw,8.5rem);line-height:.95;letter-spacing:-.05em;background:linear-gradient(175deg,var(--ink) 40%,#85858f);-webkit-background-clip:text;background-clip:text;color:transparent;padding-bottom:.08em;transition:filter .1s}
h2{font-size:clamp(2.2rem,5vw,3.8rem);line-height:1.05;letter-spacing:-.035em;margin-bottom:32px}
h3{font-size:1.4rem;letter-spacing:-.02em;margin-bottom:8px}
p,.mute{color:var(--mute)}
.hero{text-align:center;position:relative;padding-top:90px}
.hero::before{content:"";position:absolute;inset:0 10% auto;height:420px;background:radial-gradient(closest-side,rgba(0,122,255,.22),transparent);z-index:-1;animation:drift 12s ease-in-out infinite alternate}
@keyframes drift{to{transform:translate(8%,30px)}}
.lead{font-size:clamp(1.2rem,2.5vw,1.6rem);max-width:700px;margin:20px auto}
.rise{animation:rise .9s both}@keyframes rise{from{opacity:0;transform:translateY(24px)}}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.hero .row{justify-content:center}
.stress{margin:36px auto 0;max-width:420px;font-size:14px}
input[type=range]{width:100%;accent-color:var(--blue)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,340px),1fr));gap:18px}
.card{background:var(--card);border-radius:28px;padding:30px;box-shadow:0 10px 30px rgba(0,0,0,.05);transition:transform .3s}
.card:hover{transform:translateY(-4px)}
.big{font-size:clamp(1.4rem,3vw,2.1rem);line-height:1.35;letter-spacing:-.02em;color:var(--ink);max-width:860px;margin-bottom:28px}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin:16px 0;padding:0;list-style:none}
.tags li{border:1px solid var(--line);border-radius:20px;padding:3px 12px;font-size:14px}
.feature{grid-column:1/-1;background:linear-gradient(135deg,#101014,#242b38);color:#f5f5f7;padding:clamp(28px,6vw,64px)}
.feature h3{font-size:clamp(2rem,5vw,3.5rem)}.feature p{color:#c5c7d0;max-width:680px}.feature a{color:#7dbbff}
.filters{margin-bottom:20px}[aria-pressed=true]{background:var(--ink);color:var(--bg)}
[hidden]{display:none!important}
.time{list-style:none;padding:0}
.time li{display:grid;grid-template-columns:190px 1fr;gap:20px;border-top:1px solid var(--line);padding:24px 0}
.contact{text-align:center;padding-bottom:40px}.contact .row{justify-content:center;margin-top:28px}
footer{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;width:min(1080px,90%);margin:60px auto 0;padding:24px 0;border-top:1px solid var(--line);font-size:14px}
.reveal{opacity:0;transform:translateY(20px);transition:.7s}.reveal.in{opacity:1;transform:none}
@media(max-width:760px){#burger{display:block}#menu{display:none;position:absolute;top:60px;left:0;right:0;background:var(--card);border-radius:24px;padding:12px;border:1px solid var(--line)}#menu.open{display:grid;gap:4px}.time li{grid-template-columns:1fr;gap:4px}}
@media(prefers-reduced-motion:reduce){*,*::before{animation:none!important;transition:none!important;scroll-behavior:auto!important}.reveal{opacity:1;transform:none}}
</style>
</head>
<body>
<a class="skip" href="#main">Skip to content</a>
<header><nav aria-label="Main">
<b>Bhargava</b>
<div id="menu"><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#github">GitHub</a><a href="#journey">Journey</a><a href="#learning">Learning</a><a href="#contact">Contact</a></div>
<button id="theme" aria-label="Toggle dark mode">◐</button>
<button id="burger" aria-expanded="false" aria-controls="menu">Menu</button>
</nav></header>
<main id="main">
<section class="hero">
<p id="avail" hidden></p>
<h1 id="name" class="rise">Bhargava<br>Vagathuri</h1>
<p class="lead rise">Machine learning, AI engineering and applied research. I build experiments and data systems, then test how far they can be trusted.</p>
<div class="row rise"><a class="btn primary" href="#projects">View projects</a><a class="btn" data-l="github">GitHub</a><a class="btn" data-l="linkedin">LinkedIn</a></div>
<div class="stress"><label for="noise">Stress-test my name with blur</label><input id="noise" type="range" min="0" max="12" step=".5" value="0"><p>Model reliability starts with asking what happens when inputs get worse.</p></div>
</section>

<section id="about"><h2>About me</h2>
<p class="big">I’m a Computer Science undergraduate at Sai University, Chennai, building reproducible ML experiments, predictive analytics applications and data pipelines.</p>
<div class="grid"><div><h3>What I focus on</h3><p>Model reliability, evaluation, uncertainty and calibration, backed by solid data engineering.</p></div>
<div><h3>Where I’m heading</h3><p>Deeper work in applied AI research.</p></div></div></section>

<section id="skills"><h2>Technology stack</h2><div class="grid" id="stack"></div></section>

<section id="projects"><h2>Featured projects</h2><div class="row filters" id="filters" role="group" aria-label="Filter projects"></div><div class="grid" id="list"></div></section>

<section id="github"><h2>On GitHub</h2><p id="status" role="status">Loading public repositories…</p><div class="grid" id="repos"></div><p style="margin-top:20px"><a data-l="github">See my GitHub profile</a></p></section>

<section id="journey"><h2>Experience and education</h2><ol class="time">
<li><span class="mute">Jun to Aug 2026</span><div><h3>Internship Studio</h3><p>Parallel internships in Web Design &amp; Development and Ethical Hacking, covering website development and security fundamentals.</p></div></li>
<li><span class="mute">2025 to 2029 (expected)</span><div><h3>B.Tech, Computer Science &amp; Engineering</h3><p>Sai University, Chennai</p></div></li>
<li><span class="mute">2026</span><div><h3>Training</h3><p>Sai University MANTRA 2026: Generative &amp; Responsible AI; n8n &amp; Agentic AI; Data Analytics &amp; Power BI.<br>LinkedIn Learning: Data Engineering Foundations.</p></div></li>
</ol></section>

<section id="learning"><h2>Currently learning</h2><div class="grid">
<div class="card"><h3>ML reliability</h3><p>Extending my NeuralShift Lab study beyond the initial five-seed pilot.</p></div>
<div class="card"><h3>Coursework</h3><p>Linear Algebra, Data Engineering, and Design and Analysis of Algorithms.</p></div></div></section>

<section id="contact" class="contact"><h2>Let’s build something<br>worth trusting.</h2><p>Write to me about ML research, data projects or opportunities.</p>
<div class="row"><a class="btn primary" data-l="email">Email me</a><a class="btn" data-l="github">GitHub</a><a class="btn" data-l="linkedin">LinkedIn</a><a class="btn" data-l="coffee">☕ Buy me a coffee</a></div>
<p style="margin-top:16px">vbhargava0203@gmail.com</p></section>
</main>
<footer><span>Bhargava Vagathuri, Chennai, India</span><a href="#main">Back to top</a></footer>
<script>
// ===== EDIT HERE =====
const USER="vbhargava0203-glitch";
const CONFIG={
  availability:"", // e.g. "Open to ML internships"; hidden while empty
  github:"https://github.com/"+USER,
  linkedin:"https://www.linkedin.com/in/bhargava-vagathuri202529/",
  email:"mailto:vbhargava0203@gmail.com",
  coffee:"https://buymeacoffee.com/bhargavavagathuri"
};
const SKILLS={
  "Languages":["Python","SQL","C","C++","JavaScript","TypeScript"],
  "Frameworks and libraries":["PyTorch","scikit-learn","Pandas","NumPy","Streamlit","Matplotlib"],
  "Tools":["PostgreSQL","Git","GitHub","Power BI","n8n"],
  "Areas of interest":["Classification","Uncertainty estimation","Model calibration","ETL","Applied AI research"]
};
// Add repo and demo URLs to each project when you have them
const PROJECTS=[
 {t:"NeuralShift Lab",c:"ML",d:"Independent reliability research (2026). A PyTorch pipeline that tests image classifiers under noise, blur and brightness or contrast shifts, comparing confidence, calibration and error detection. Includes a documented five-seed Fashion-MNIST pilot with temperature scaling and MC dropout. The broader study is ongoing.",g:["PyTorch","Calibration","MC dropout"],repo:"",demo:""},
 {t:"AI Engineering Intelligence",c:"Data",d:"GitHub API pipeline for commits, contributors, issues and pull requests, with ML repository risk classification and an interactive dashboard.",g:["Python","scikit-learn","PostgreSQL","Streamlit"],repo:"",demo:""},
 {t:"Titanic Survival Prediction",c:"ML",d:"Compared five classifiers on accuracy, precision, recall, F1 and ROC-AUC, with predictions in an interactive dashboard.",g:["Python","scikit-learn","Streamlit"],repo:"",demo:""},
 {t:"Chennai Weather & Air Quality ETL",c:"Data",d:"Extracts, validates and stores hourly weather and PM2.5 data for two Chennai-area locations, then analyses it in SQL.",g:["Python","PostgreSQL","Open-Meteo"],repo:"",demo:""}
];
// ===== END EDIT =====
const $=s=>document.querySelector(s), $$=s=>document.querySelectorAll(s);
function el(tag,text,cls){const e=document.createElement(tag);if(text)e.textContent=text;if(cls)e.className=cls;return e}
function tags(list){const u=el("ul","","tags");list.forEach(x=>u.append(el("li",x)));return u}
function link(text,href){const a=el("a",text);a.href=href;return a}
$$("[data-l]").forEach(a=>a.href=CONFIG[a.dataset.l]);
if(CONFIG.availability){$("#avail").textContent="● "+CONFIG.availability;$("#avail").hidden=false}
for(const[k,v]of Object.entries(SKILLS)){const c=el("div","","card");c.append(el("h3",k),tags(v));$("#stack").append(c)}
PROJECTS.forEach((p,i)=>{
  const c=el("article","","card"+(i?"":" feature"));c.dataset.c=p.c;
  const r=el("div","","row");
  r.append(link(p.repo?"View code":"Browse my repositories",p.repo||CONFIG.github+"?tab=repositories"));
  if(p.demo)r.append(link("Live demo",p.demo));
  c.append(el("h3",p.t),el("p",p.d),tags(p.g),r);$("#list").append(c);
});
["All","ML","Data"].forEach((f,i)=>{
  const b=el("button",f);b.setAttribute("aria-pressed",!i);
  b.onclick=()=>{$$("#filters button").forEach(x=>x.setAttribute("aria-pressed",x===b));$$("#list article").forEach(c=>c.hidden=f!=="All"&&c.dataset.c!==f)};
  $("#filters").append(b);
});
// GitHub: real public data only
fetch(`https://api.github.com/users/${USER}/repos?sort=updated&per_page=30`)
.then(r=>{if(!r.ok)throw 0;return r.json()})
.then(data=>{
  const own=data.filter(r=>!r.fork).slice(0,6);
  $("#status").textContent=own.length?"Recently updated public repositories":"No public repositories to show yet.";
  own.forEach(r=>{const c=el("article","","card"),h=el("h3");h.append(link(r.name,r.html_url));c.append(h,el("p",r.description||"No description yet."),el("p",r.language||""));$("#repos").append(c)});
}).catch(()=>$("#status").textContent="Repositories couldn’t be loaded. Open my GitHub profile below.");
// Theme
const root=document.documentElement;
let saved;try{saved=localStorage.getItem("theme")}catch(e){}
root.dataset.theme=saved||(matchMedia("(prefers-color-scheme: dark)").matches?"dark":"light");
$("#theme").onclick=()=>{const t=root.dataset.theme==="dark"?"light":"dark";root.dataset.theme=t;try{localStorage.setItem("theme",t)}catch(e){}};
// Menu
const menu=$("#menu"),burger=$("#burger");
const setMenu=o=>{menu.classList.toggle("open",o);burger.setAttribute("aria-expanded",o)};
burger.onclick=()=>setMenu(!menu.classList.contains("open"));
menu.onclick=()=>setMenu(false);
addEventListener("keydown",e=>{if(e.key==="Escape")setMenu(false)});
$("#noise").oninput=e=>$("#name").style.filter=`blur(${e.target.value}px)`;
// Reveal and active section
if("IntersectionObserver"in window){
  const rv=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");rv.unobserve(e.target)}}));
  $$("main h2").forEach(h=>{h.classList.add("reveal");rv.observe(h)});
  const act=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting)$$("#menu a").forEach(a=>a.hash==="#"+e.target.id?a.setAttribute("aria-current","true"):a.removeAttribute("aria-current"))}),{rootMargin:"-40% 0px -55%"});
  $$("main section").forEach(s=>act.observe(s));
}
</script>
</body>
</html>
