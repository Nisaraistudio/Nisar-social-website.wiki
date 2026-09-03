https://github.com/Nisaraistudio/Nisar-social-website.wiki.gitfrom pathlib import Path
import zipfile, textwrap, os

root = Path("/mnt/data/nisar-social")
root.mkdir(parents=True, exist_ok=True)

files = {
"index.html": r"""<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nisar Social — Home</title><meta name="description" content="Nisar Social — connect, publish, create and discover.">
<link rel="stylesheet" href="assets/style.css">
</head>
<body>
<div id="app"></div>
<script src="assets/app.js"></script>
</body></html>""",

"about.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>About — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="about"</script><script src="assets/app.js"></script></body></html>""",

"articles.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Articles — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="articles"</script><script src="assets/app.js"></script></body></html>""",

"publish.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Publish Article — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="publish"</script><script src="assets/app.js"></script></body></html>""",

"profile.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Professional Profile — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="profile"</script><script src="assets/app.js"></script></body></html>""",

"affiliate.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Affiliate Hub — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="affiliate"</script><script src="assets/app.js"></script></body></html>""",

"vibe.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Vibe — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="vibe"</script><script src="assets/app.js"></script></body></html>""",

"create.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Create — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="create"</script><script src="assets/app.js"></script></body></html>""",

"website.html": r"""<!doctype html><html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Website Builder — Nisar Social</title><link rel="stylesheet" href="assets/style.css"></head><body>
<div id="app"></div><script>window.NS_PAGE="website"</script><script src="assets/app.js"></script></body></html>""",

"assets/style.css": r"""
:root{--bg:#07111f;--panel:#0d1b2e;--panel2:#10243b;--text:#eef6ff;--muted:#9db0c7;--line:#203650;--brand:#38bdf8;--brand2:#8b5cf6;--good:#34d399;--danger:#fb7185;--radius:20px;--shadow:0 18px 55px #0005}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(circle at 20% 0,#123354 0,transparent 34%),var(--bg);color:var(--text);font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,sans-serif}a{color:inherit;text-decoration:none}button,input,textarea,select{font:inherit}
.top{position:sticky;top:0;z-index:20;background:#07111fcc;backdrop-filter:blur(18px);border-bottom:1px solid var(--line)}.nav{max-width:1180px;margin:auto;min-height:70px;display:flex;align-items:center;gap:20px;padding:0 18px}.logo{font-weight:900;font-size:21px;letter-spacing:-.7px;white-space:nowrap}.logo span{color:var(--brand)}.navlinks{display:flex;gap:5px;flex:1;justify-content:center}.navlinks a,.mobile-nav a{padding:9px 11px;border-radius:11px;color:var(--muted);font-size:14px}.navlinks a:hover,.navlinks .active,.mobile-nav a.active{background:#ffffff0c;color:#fff}.actions{display:flex;gap:8px}.btn{border:1px solid var(--line);background:#ffffff08;color:#fff;padding:10px 15px;border-radius:12px;cursor:pointer;font-weight:700}.btn:hover{transform:translateY(-1px);border-color:#3b6389}.btn.primary{border:0;background:linear-gradient(135deg,var(--brand),var(--brand2));color:#03111d}.btn.small{padding:7px 10px;font-size:13px}.container{max-width:1180px;margin:auto;padding:42px 18px 80px}.hero{display:grid;grid-template-columns:1.3fr .7fr;gap:22px;align-items:stretch}.hero-main,.card{background:linear-gradient(180deg,#10243bdd,#0b1728dd);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow)}.hero-main{padding:52px}.eyebrow{color:var(--brand);font-weight:800;text-transform:uppercase;letter-spacing:1.5px;font-size:12px}.hero h1{font-size:clamp(42px,7vw,78px);line-height:.95;margin:16px 0}.hero p{font-size:18px;color:var(--muted);max-width:690px;line-height:1.7}.gradient{background:linear-gradient(90deg,#fff,var(--brand));-webkit-background-clip:text;background-clip:text;color:transparent}.hero-card{padding:28px;display:flex;flex-direction:column;justify-content:space-between}.orb{height:220px;border-radius:28px;background:radial-gradient(circle at 30% 25%,#38bdf899,transparent 28%),radial-gradient(circle at 75% 65%,#8b5cf699,transparent 30%),#0a1627;display:grid;place-items:center;font-size:62px;border:1px solid #ffffff18}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.section{margin-top:32px}.section h2{font-size:28px;margin:0 0 16px}.card{padding:22px}.card h3{margin:8px 0}.muted{color:var(--muted);line-height:1.65}.tag{display:inline-block;padding:6px 9px;border-radius:999px;background:#ffffff0b;color:#a9dfff;font-size:12px;margin:3px}.post{display:grid;grid-template-columns:auto 1fr;gap:14px}.avatar{width:46px;height:46px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,var(--brand2),var(--brand));color:#06101c;font-weight:900}.post-actions{display:flex;gap:8px;margin-top:13px}.input,.editor{width:100%;border:1px solid var(--line);background:#071321;color:#fff;border-radius:13px;padding:13px;outline:none}.input:focus,.editor:focus{border-color:var(--brand)}.editor{min-height:230px;resize:vertical}.form{display:grid;gap:14px}.split{display:grid;grid-template-columns:1fr 1fr;gap:14px}.stat{font-size:32px;font-weight:900}.notice{padding:13px;border-radius:12px;background:#34d39912;border:1px solid #34d39944;color:#b8ffe2}.footer{border-top:1px solid var(--line);padding:30px 18px;color:var(--muted)}.footer-inner{max-width:1180px;margin:auto;display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}.mobile-nav{display:none}.toast{position:fixed;right:18px;bottom:18px;background:#14283f;border:1px solid var(--line);padding:13px 16px;border-radius:13px;box-shadow:var(--shadow);z-index:99}.builder-preview{min-height:360px;border:1px dashed #3b6389;border-radius:18px;padding:30px;background:linear-gradient(135deg,#081423,#10243b)}.preview-title{font-size:42px;font-weight:900}.kpi{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}.kpi .card{padding:17px}.price{font-size:34px;font-weight:900}.link-row{display:flex;align-items:center;justify-content:space-between;padding:13px 0;border-bottom:1px solid var(--line)}.link-row:last-child{border:0}
@media(max-width:900px){.hero{grid-template-columns:1fr}.grid{grid-template-columns:1fr 1fr}.navlinks{display:none}.mobile-nav{display:flex;overflow:auto;gap:3px;padding:8px 12px;border-top:1px solid var(--line)}.mobile-nav a{white-space:nowrap}.hero-main{padding:32px}.actions .btn:first-child{display:none}}
@media(max-width:600px){.grid,.split,.kpi{grid-template-columns:1fr}.container{padding-top:25px}.hero h1{font-size:47px}.hero-card{display:none}.nav{padding:0 12px}.actions{margin-left:auto}}
""",

"assets/app.js": r"""
const page=window.NS_PAGE||"home";
const nav=[
["Home","index.html","home"],["Vibe","vibe.html","vibe"],["Articles","articles.html","articles"],
["Create","create.html","create"],["Profile","profile.html","profile"],["Affiliate","affiliate.html","affiliate"]
];
const esc=s=>String(s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[c]));
function shell(content){
 const links=nav.map(n=>`<a class="${page===n[2]?'active':''}" href="${n[1]}">${n[0]}</a>`).join("");
 return `<header class="top"><nav class="nav"><a class="logo" href="index.html">Nisar<span>Social</span></a><div class="navlinks">${links}</div><div class="actions"><a class="btn small" href="publish.html">Publish</a><a class="btn primary small" href="create.html">Create</a></div></nav><div class="mobile-nav">${links}</div></header><main class="container">${content}</main><footer class="footer"><div class="footer-inner"><span>© 2026 Nisar Social</span><span>Connect · Create · Publish · Grow</span></div></footer>`;
}
function toast(msg){const d=document.createElement("div");d.className="toast";d.textContent=msg;document.body.appendChild(d);setTimeout(()=>d.remove(),2200)}
function home(){
return shell(`<section class="hero"><div class="hero-main"><div class="eyebrow">Next-generation social platform</div><h1>Build your <span class="gradient">digital world.</span></h1><p>Nisar Social brings your profile, community, articles, creator tools and affiliate growth into one clean workspace.</p><div class="actions"><a class="btn primary" href="create.html">Start Creating</a><a class="btn" href="vibe.html">Explore Vibe</a></div></div><div class="hero-card"><div class="orb">✦</div><div><h3>One identity. Many possibilities.</h3><p class="muted">A responsive social experience designed for creators, professionals and builders.</p></div></div></section>
<section class="section"><div class="grid">
${["Vibe Feed|Discover posts, ideas and conversations in a fast social feed.|vibe.html","Publish Articles|Write long-form stories with a focused publishing workflow.|publish.html","Professional Profile|Showcase your work, skills, links and achievements.|profile.html","Affiliate Hub|Organize transparent affiliate links and track clicks.|affiliate.html","Create Studio|Turn an idea into a post, article or campaign.|create.html","Website Builder|Create a lightweight public website from one dashboard.|website.html"].map(x=>{let [a,b,c]=x.split("|");return `<a class="card" href="${c}"><span class="tag">NISAR</span><h3>${a}</h3><p class="muted">${b}</p></a>`}).join("")}</div></section>`);
}
function vibe(){
return shell(`<section class="section"><div class="eyebrow">Social feed</div><h1>Vibe</h1><p class="muted">A responsive community stream for ideas, updates and creator conversations.</p></section>
<section class="grid"><div class="card" style="grid-column:span 2"><div class="post"><div class="avatar">MN</div><div><b>Muhammad Nisar</b><div class="muted">Creator · just now</div><p>Building a cleaner home for creators: publish, collaborate and grow without the clutter.</p><span class="tag">AI</span><span class="tag">BUILD IN PUBLIC</span><div class="post-actions"><button class="btn small" onclick="toast('Liked')">♡ Like</button><button class="btn small" onclick="toast('Comment box ready')">Comment</button><button class="btn small" onclick="toast('Post shared')">Share</button></div></div></div></div>
<div class="card"><h3>Trending</h3><p class="muted">#AIStudio<br>#BuildInPublic<br>#Creators<br>#WebDevelopment</p></div></section>`);
}
function articles(){
const articles=JSON.parse(localStorage.getItem("ns_articles")||"[]");
return shell(`<section class="section"><div class="eyebrow">Knowledge hub</div><h1>Articles</h1><p class="muted">Long-form ideas, tutorials and creator stories.</p><a class="btn primary" href="publish.html">Publish New Article</a></section>
<section class="section grid">${(articles.length?articles:[
{title:"Welcome to Nisar Social",body:"A modern social workspace for creators, professionals and builders.",author:"Nisar Team"},
{title:"Building a Better Creator Workflow",body:"Plan, create, publish and measure your content from one focused dashboard.",author:"Nisar Team"}]).map(a=>`<article class="card"><span class="tag">ARTICLE</span><h3>${esc(a.title)}</h3><p class="muted">${esc(a.body).slice(0,220)}</p><small class="muted">By ${esc(a.author||"Creator")}</small></article>`).join("")}</section>`);
}
function publish(){
return shell(`<section class="section"><div class="eyebrow">Creator publishing</div><h1>Publish Article</h1><div class="card"><form id="publishForm" class="form"><input id="title" class="input" required placeholder="Article title"><input id="author" class="input" placeholder="Author name"><textarea id="body" class="editor" required placeholder="Write your article..."></textarea><div><button class="btn primary">Publish Article</button> <a class="btn" href="articles.html">View Articles</a></div></form></div></section>`);
}
function profile(){
return shell(`<section class="card" style="padding:32px"><div class="post"><div class="avatar" style="width:72px;height:72px">MN</div><div><span class="tag">PROFESSIONAL</span><h1 style="margin:8px 0">Muhammad Nisar</h1><p class="muted">AI · Web · Digital Creator</p><p>Building useful digital products, creator tools and automation systems.</p></div></div></section><section class="section kpi"><div class="card"><div class="stat">120+</div><span class="muted">Posts</span></div><div class="card"><div class="stat">48</div><span class="muted">Articles</span></div><div class="card"><div class="stat">9.8K</div><span class="muted">Reach</span></div></section>`);
}
function affiliate(){
return shell(`<section class="section"><div class="eyebrow">Creator monetization</div><h1>Affiliate Hub</h1><p class="muted">Store affiliate destinations with clear disclosure and simple click tracking.</p><div class="notice">Disclosure: Affiliate links can earn a commission when a qualifying purchase is made.</div></section><section class="section card">${["AI Tools","Web Hosting","Creator Software","Productivity Tools"].map((x,i)=>`<div class="link-row"><span><b>${x}</b><br><small class="muted">Your affiliate destination</small></span><button class="btn small" onclick="toast('Affiliate link ${i+1} copied')">Copy Link</button></div>`).join("")}</section>`);
}
function create(){
return shell(`<section class="section"><div class="eyebrow">Creation studio</div><h1>Create</h1><div class="grid"><div class="card"><h3>Social Post</h3><p class="muted">Draft a short update for your Vibe feed.</p><textarea class="editor" id="quickPost" placeholder="What's your idea?"></textarea><button class="btn primary" onclick="toast('Draft saved locally')">Save Draft</button></div><div class="card"><h3>Article</h3><p class="muted">Create a detailed article with title and body.</p><a class="btn primary" href="publish.html">Open Publisher</a></div><div class="card"><h3>Website</h3><p class="muted">Build a simple landing page with live preview.</p><a class="btn primary" href="website.html">Open Builder</a></div></div></section>`);
}
function website(){
return shell(`<section class="section"><div class="eyebrow">No-code starter</div><h1>Website Builder</h1><div class="split"><div class="card"><form id="siteForm" class="form"><input id="siteTitle" class="input" value="Nisar Studio" placeholder="Website title"><input id="siteSubtitle" class="input" value="Build something useful." placeholder="Subtitle"><input id="siteCta" class="input" value="Get Started" placeholder="Button text"><button class="btn primary" type="submit">Update Preview</button></form></div><div class="builder-preview" id="preview"><div class="eyebrow">YOUR SITE</div><div class="preview-title">Nisar Studio</div><p class="muted">Build something useful.</p><button class="btn primary">Get Started</button></div></div></section>`);
}
function about(){
return shell(`<section class="section card"><div class="eyebrow">About Nisar Social</div><h1>People first. Technology second.</h1><p class="muted">Nisar Social is a modular social-media concept combining community, publishing, professional identity, creator tools and monetization in one responsive interface.</p><div class="grid"><div><h3>Mission</h3><p class="muted">Make digital publishing and community building simpler.</p></div><div><h3>Principles</h3><p class="muted">Privacy-aware design, transparent monetization and accessible UX.</p></div><div><h3>Built to grow</h3><p class="muted">The static prototype can later connect to Firebase Auth, Firestore, Storage and Cloud Functions.</p></div></div></section>`);
}
function init(){
document.getElementById("app").innerHTML={home,about,articles,publish,profile,affiliate,vibe,create,website}[page]();
if(page==="publish") document.getElementById("publishForm").onsubmit=e=>{e.preventDefault();let arr=JSON.parse(localStorage.getItem("ns_articles")||"[]");arr.unshift({title:title.value,author:author.value||"Nisar Creator",body:body.value});localStorage.setItem("ns_articles",JSON.stringify(arr));toast("Article published locally");setTimeout(()=>location.href="articles.html",500)};
if(page==="website") document.getElementById("siteForm").onsubmit=e=>{e.preventDefault();preview.innerHTML=`<div class="eyebrow">YOUR SITE</div><div class="preview-title">${esc(siteTitle.value)}</div><p class="muted">${esc(siteSubtitle.value)}</p><button class="btn primary">${esc(siteCta.value)}</button>`};
}
init();
"""
}

for rel, data in files.items():
    p=root/rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(textwrap.dedent(data).strip()+"\n", encoding="utf-8")

readme = """# Nisar Social Website

Static multi-page responsive website built with HTML, CSS and vanilla JavaScript.

Pages:
- Home
- About Us
- Vibe social feed
- Articles
- Publish Article
- Professional Profile
- Affiliate Hub
- Create Studio
- Website Builder

Run locally:
python -m http.server 8080

Then open:
http://localhost:8080

Data:
Article drafts/posts are stored in browser localStorage for this prototype.

Production upgrade:
Connect Firebase Auth + Firestore + Storage + Cloud Functions, add server-side validation, rate limiting, security rules, moderation and analytics.
"""
(root/"README.md").write_text(readme, encoding="utf-8")

zip_path=Path("/mnt/data/Nisar-Social-Website.zip")
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))
print(f"Created: {zip_path}")
print(f"Files: {len([p for p in root.rglob('*') if p.is_file()])}")
