# NESTY

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b35">
<title>NEST PASS | STUDENTOWER</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%23101b35'/%3E%3Cpath d='M25 75V25L75 75V25' fill='none' stroke='%234bd7f5' stroke-width='12' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E">
<style>
:root{--navy:#101b35;--blue:#2563eb;--cyan:#4bd7f5;--bg:#f3f6fc;--text:#17233d;--muted:#75819a;--white:#fff;--line:#e7ebf3;--green:#16a36a;--red:#e44d61}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,Arial,sans-serif;background:var(--bg);color:var(--text)}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
.app{min-height:100vh;display:flex}
.sidebar{width:245px;background:var(--navy);color:white;padding:25px 16px;position:fixed;inset:0 auto 0 0;display:flex;flex-direction:column;z-index:5}
.brand{display:flex;align-items:center;gap:12px;padding:0 10px 32px}
.logo{width:43px;height:43px;border-radius:14px;background:linear-gradient(135deg,#4bd7f5,#2871ee);display:grid;place-items:center;font-size:27px;font-weight:900;color:white}
.brand strong{font-size:18px;letter-spacing:1px}
.brand small{display:block;color:#aab8d2;font-size:10px;letter-spacing:2px;margin-top:3px}
.nav-label{font-size:10px;color:#8291ad;letter-spacing:2px;padding:12px}
.nav button{width:100%;border:0;background:transparent;color:#bac6db;text-align:left;padding:13px 14px;border-radius:11px;margin:3px 0;font-size:14px;display:flex;gap:12px;align-items:center}
.nav button:hover,.nav button.active{background:#263858;color:white}
.nav button.active{box-shadow:inset 3px 0 var(--cyan)}
.side-bottom{margin-top:auto;color:#8291ad;font-size:11px;padding:15px}
.main{margin-left:245px;width:calc(100% - 245px);padding:30px 4%;max-width:1600px}
.topbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:28px;gap:15px}
.topbar h1{font-size:25px;margin:0}
.topbar p{color:var(--muted);margin:6px 0 0;font-size:13px}
.avatar{width:42px;height:42px;border-radius:50%;background:#dff7ff;color:#176b9b;display:grid;place-items:center;font-weight:800}
.page{display:none}.page.active{display:block}
.grid{display:grid;grid-template-columns:repeat(12,1fr);gap:17px}
.card{background:white;border:1px solid var(--line);border-radius:17px;padding:21px;box-shadow:0 5px 20px #162b4b08}
.span-12{grid-column:span 12}.span-8{grid-column:span 8}.span-6{grid-column:span 6}.span-4{grid-column:span 4}
.hero{background:linear-gradient(120deg,#142443,#2455a1);color:white;border:0;position:relative;overflow:hidden;padding:32px}
.hero:after{content:"N";position:absolute;right:35px;top:-40px;font-size:210px;font-weight:900;color:#ffffff0b}
.hero h2{font-size:28px;margin:0 0 10px}.hero p{color:#d5e4ff;max-width:490px;line-height:1.6}
.btn{border:0;border-radius:10px;padding:11px 16px;background:var(--blue);color:white;font-weight:650;font-size:13px}
.btn:hover{filter:brightness(1.08);transform:translateY(-1px)}
.btn.light{background:white;color:var(--navy)}
.btn.soft{background:#eaf1ff;color:#2455a1}
.btn.red{background:#fff0f1;color:var(--red)}
.btn.green{background:#e5f8ef;color:#168457}
.btn.small{padding:7px 10px;font-size:12px}
.section-title{font-size:17px;margin:0 0 16px}
.stat{display:flex;align-items:center;justify-content:space-between}
.stat small{color:var(--muted)}.stat strong{font-size:28px;display:block;margin-top:8px}
.stat-icon{width:43px;height:43px;border-radius:13px;background:#edf5ff;display:grid;place-items:center;font-size:20px}
.muted{color:var(--muted);font-size:13px}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.field{margin:13px 0}.field label{display:block;font-size:12px;font-weight:700;margin-bottom:7px}
.field input,.field select,.field textarea{width:100%;padding:12px;border:1px solid #dfe5ef;border-radius:9px;background:#fff;outline:none;color:var(--text)}
.field input:focus,.field select:focus,.field textarea:focus{border-color:var(--blue)}
.field textarea{min-height:95px;resize:vertical}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:0 14px}
.item{padding:14px 0;border-bottom:1px solid var(--line)}
.item:last-child{border:0}
.tag{display:inline-block;padding:5px 9px;border-radius:20px;background:#eaf2ff;color:#285bb3;font-size:11px;font-weight:700}
.tag.green{background:#e3f7ed;color:#168457}.tag.orange{background:#fff4df;color:#a66b08}.tag.red{background:#fff0f1;color:#d34859}
.empty{text-align:center;padding:35px 10px;color:var(--muted)}
.empty b{display:block;color:var(--text);margin-bottom:7px}
.points{font-size:42px;font-weight:850;color:#2455a1}
.progress{height:9px;border-radius:20px;background:#e8edf5;overflow:hidden;margin:12px 0}
.progress div{height:100%;background:linear-gradient(90deg,#4bd7f5,#2871ee);width:35%}
.space{height:10px}
.mobile-head{display:none}
.toast{position:fixed;bottom:22px;right:22px;background:#142443;color:white;padding:13px 18px;border-radius:12px;box-shadow:0 8px 30px #0002;z-index:20;opacity:0;transform:translateY(12px);transition:.25s;pointer-events:none}
.toast.show{opacity:1;transform:translateY(0)}
@media(max-width:850px){.sidebar{width:70px;padding:18px 8px}.brand{padding:0 5px 25px}.brand div:last-child,.nav-label,.nav button span,.side-bottom{display:none}.nav button{justify-content:center;padding:14px 5px;font-size:19px}.main{margin-left:70px;width:calc(100% - 70px);padding:22px 18px}.span-8,.span-6,.span-4{grid-column:span 12}}
@media(max-width:520px){.main{padding:17px 12px}.topbar h1{font-size:21px}.hero{padding:23px}.hero h2{font-size:23px}.form-grid{grid-template-columns:1fr}.sidebar{width:58px}.main{margin-left:58px;width:calc(100% - 58px)}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
 <div class="brand"><div class="logo">N</div><div><strong>NEST PASS</strong><small>STUDENTOWER</small></div></div>
 <div class="nav-label">MENU PRINCIPAL</div>
 <nav class="nav">
  <button class="active" data-page="home"><span>⌂</span><span>Accueil</span></button>
  <button data-page="badge"><span>▣</span><span>Mon badge</span></button>
  <button data-page="bookings"><span>▦</span><span>Réservations</span></button>
  <button data-page="points"><span>★</span><span>NEST Points</span></button>
  <button data-page="reports"><span>⚑</span><span>Signalements</span></button>
  <button data-page="groups"><span>♧</span><span>Groupes</span></button>
  <button data-page="profile"><span>♙</span><span>Mon profil</span></button>
 </nav>
 <div class="side-bottom">NEST PASS • Version démo<br>© STUDENTOWER</div>
</aside>
<main class="main">
<header class="topbar"><div><h1 id="pageTitle">Bienvenue sur NEST PASS</h1><p id="pageSub">Ton espace étudiant, tout simplement.</p></div><div class="avatar" id="avatar">E</div></header>

<section class="page active" id="home">
 <div class="grid">
  <div class="card hero span-12">
   <h2>Bienvenue chez toi 👋</h2>
   <p>Ton logement, tes activités et ta vie étudiante réunis dans une seule application. Bienvenue dans l'expérience STUDENTOWER.</p>
   <button class="btn light" onclick="showPage('bookings')">Réserver un espace →</button>
  </div>
  <div class="card span-4"><div class="stat"><div><small>Mes réservations</small><strong id="homeBookings">0</strong></div><div class="stat-icon">▦</div></div></div>
  <div class="card span-4"><div class="stat"><div><small>Mes NEST Points</small><strong id="homePoints">120</strong></div><div class="stat-icon">★</div></div></div>
  <div class="card span-4"><div class="stat"><div><small>Mon badge</small><strong style="font-size:19px" id="homeBadge">Actif</strong></div><div class="stat-icon">▣</div></div></div>
  <div class="card span-6"><h3 class="section-title">Accès rapides</h3>
   <div class="item row"><div><b>Réserver un espace</b><div class="muted">PC Zone, salle de sport...</div></div><button class="btn soft small" onclick="showPage('bookings')">Ouvrir</button></div>
   <div class="item row"><div><b>Signaler un problème</b><div class="muted">Une anomalie dans la résidence ?</div></div><button class="btn soft small" onclick="showPage('reports')">Signaler</button></div>
   <div class="item row"><div><b>Rejoindre un groupe</b><div class="muted">Rencontrer d'autres étudiants.</div></div><button class="btn soft small" onclick="showPage('groups')">Découvrir</button></div>
  </div>
  <div class="card span-6"><h3 class="section-title">Mon activité récente</h3><div id="activity"><div class="empty"><b>Tout est calme !</b>Tes activités apparaîtront ici.</div></div></div>
 </div>
</section>

<section class="page" id="badge">
 <div class="grid">
  <div class="card span-6">
   <h3 class="section-title">Mon badge NEST</h3>
   <div style="background:linear-gradient(135deg,#142443,#2862b2);color:white;border-radius:17px;padding:25px;margin:15px 0">
    <div class="row"><b style="letter-spacing:2px">STUDENTOWER</b><span style="font-size:24px">▣</span></div>
    <div style="font-size:28px;font-weight:800;margin:32px 0 8px" id="badgeName">ÉTUDIANT</div>
    <div class="row"><small>NEST PASS</small><small>MEMBER CARD</small></div>
   </div>
   <div class="row"><div><b>Statut du badge</b><div class="muted">Activation de démonstration</div></div><span class="tag green" id="badgeStatus">ACTIF</span></div>
   <div class="space"></div><button class="btn soft" onclick="toggleBadge()">Activer / désactiver le badge</button>
  </div>
  <div class="card span-6"><h3 class="section-title">À quoi sert mon badge ?</h3>
   <div class="item"><b>🚪 Accès à la résidence</b><p class="muted">Badge prévu pour les accès aux espaces autorisés.</p></div>
   <div class="item"><b>🧺 Laverie</b><p class="muted">Identification lors de l'utilisation des machines.</p></div>
   <div class="item"><b>★ NEST Points</b><p class="muted">Identification pour cumuler des points après un achat.</p></div>
   <p class="muted">Version démo : ce badge ne commande aucun vrai accès.</p>
  </div>
 </div>
</section>

<section class="page" id="bookings">
 <div class="grid">
  <div class="card span-6">
   <h3 class="section-title">Nouvelle réservation</h3>
   <form id="bookingForm">
    <div class="field"><label>Espace à réserver</label><select id="space" required><option>PC Zone</option><option>Salle de sport</option><option>Social Lounge</option><option>Studentower Café</option><option>Salle de travail</option></select></div>
    <div class="form-grid">
     <div class="field"><label>Date</label><input id="bookDate" type="date" required></div>
     <div class="field"><label>Heure</label><input id="bookTime" type="time" required></div>
    </div>
    <div class="field"><label>Durée</label><select id="duration"><option value="30">30 minutes</option><option value="60" selected>1 heure</option><option value="90">1 h 30</option><option value="120">2 heures</option></select></div>
    <button class="btn" type="submit">Confirmer la réservation</button>
   </form>
  </div>
  <div class="card span-6"><h3 class="section-title">Mes réservations</h3><div id="bookingList"></div></div>
 </div>
</section>

<section class="page" id="points">
 <div class="grid">
  <div class="card span-6"><small class="muted">MON SOLDE</small><div class="points"><span id="pointBalance">120</span> ★</div><p class="muted">Tes points NEST accumulés.</p><div class="progress"><div id="pointProgress"></div></div><p class="muted">Cumule des points grâce à tes achats et à ta participation à la vie de la résidence.</p><button class="btn soft" onclick="earnPoints()">+10 points (simulation)</button></div>
  <div class="card span-6"><h3 class="section-title">Récompenses</h3><div id="rewards"></div></div>
  <div class="card span-12"><h3 class="section-title">Historique des points</h3><div id="pointHistory"></div></div>
 </div>
</section>

<section class="page" id="reports">
 <div class="grid">
  <div class="card span-6"><h3 class="section-title">Nouveau signalement</h3>
   <form id="reportForm">
    <div class="field"><label>Type de problème</label><select id="reportType"><option>Propreté</option><option>Équipement défectueux</option><option>Problème technique</option><option>Bruit</option><option>Sécurité</option><option>Autre</option></select></div>
    <div class="field"><label>Lieu concerné</label><input id="reportPlace" placeholder="Ex : PC Zone, étage 2..." required></div>
    <div class="field"><label>Description</label><textarea id="reportText" placeholder="Explique le problème..." required></textarea></div>
    <button class="btn" type="submit">Envoyer le signalement</button>
   </form>
  </div>
  <div class="card span-6"><h3 class="section-title">Mes signalements envoyés</h3><div id="reportList"></div></div>
 </div>
</section>

<section class="page" id="groups">
 <div class="grid">
  <div class="card span-12"><h3 class="section-title">Les groupes de la résidence</h3><p class="muted">Trouve des étudiants qui partagent tes centres d'intérêt.</p><div id="groupList"></div></div>
 </div>
</section>

<section class="page" id="profile">
 <div class="grid">
  <div class="card span-6"><h3 class="section-title">Mon profil étudiant</h3>
   <form id="profileForm">
    <div class="field"><label>Prénom et nom</label><input id="profileName" placeholder="Ton nom" required></div>
    <div class="field"><label>Adresse e-mail</label><input id="profileEmail" type="email" placeholder="prenom@email.com"></div>
    <div class="field"><label>Logement / chambre</label><input id="profileRoom" placeholder="Ex : Bâtiment A - 204"></div>
    <button class="btn" type="submit">Enregistrer mon profil</button>
   </form>
  </div>
  <div class="card span-6"><h3 class="section-title">Paramètres</h3><p class="muted">Les données de cette démonstration sont enregistrées dans ton navigateur.</p><button class="btn red" onclick="resetData()">Réinitialiser les données de démo</button></div>
 </div>
</section>
</main>
</div>
<div class="toast" id="toast"></div>
<script>
const $=id=>document.getElementById(id);
const read=(key,fallback)=>{try{return JSON.parse(localStorage.getItem("nest_"+key))??fallback}catch{return fallback}};
const save=(key,value)=>localStorage.setItem("nest_"+key,JSON.stringify(value));
let bookings=read("bookings",[]),reports=read("reports",[]),points=read("points",120),history=read("history",[]),joined=read("joined",[]),badge=read("badge",true),profile=read("profile",{name:"Étudiant",email:"",room:""}),activity=read("activity",[]);
const titles={home:["Bienvenue sur NEST PASS","Ton espace étudiant, tout simplement."],badge:["Mon badge","Ton badge étudiant."],bookings:["Réservations","Réserve les espaces de la résidence."],points:["NEST Points","Tes points et tes récompenses."],reports:["Signalements","Fais remonter les problèmes."],groups:["Groupes","La vie étudiante commence ici."],profile:["Mon profil","Tes informations personnelles."]};
function toast(message){const t=$("toast");t.textContent=message;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),2600)}
function log(message){activity.unshift({message,date:new Date().toLocaleString("fr-FR")});activity=activity.slice(0,8);save("activity",activity);renderActivity()}
function showPage(id){document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));$(id).classList.add("active");document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));$("pageTitle").textContent=titles[id][0];$("pageSub").textContent=titles[id][1];renderAll();window.scrollTo(0,0)}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));
function toggleBadge(){badge=!badge;save("badge",badge);renderAll();toast(badge?"Badge activé (démo)":"Badge désactivé (démo)")}
function renderBookings(){const el=$("bookingList");$("homeBookings").textContent=bookings.length;if(!bookings.length){el.innerHTML='<div class="empty"><b>Aucune réservation</b>Tu n’as encore rien réservé.</div>';return}el.innerHTML=bookings.map((b,i)=>`<div class="item"><div class="row"><b>${escapeHTML(b.space)}</b><span class="tag green">Confirmée</span></div><p class="muted">${escapeHTML(b.date)} à ${escapeHTML(b.time)} · ${b.duration} min</p><button class="btn red small" onclick="cancelBooking(${i})">Annuler</button></div>`).join("")}
function cancelBooking(i){bookings.splice(i,1);save("bookings",bookings);log("Réservation annulée");renderAll();toast("Réservation annulée")}
$("bookingForm").addEventListener("submit",e=>{e.preventDefault();const b={space:$("space").value,date:$("bookDate").value,time:$("bookTime").value,duration:Number($("duration").value)};if(new Date(b.date+"T"+b.time)<new Date()){toast("Choisis une date et une heure futures.");return}const start=new Date(b.date+"T"+b.time).getTime(),end=start+b.duration*60000;const conflict=bookings.some(x=>{if(x.date!==b.date||x.space!==b.space)return false;const s=new Date(x.date+"T"+x.time).getTime(),z=s+x.duration*60000;return start<z&&end>s});if(conflict){toast("Tu as déjà une réservation qui chevauche cet horaire.");return}bookings.push(b);save("bookings",bookings);log("Réservation créée : "+b.space);e.target.reset();$("bookDate").value=new Date().toISOString().slice(0,10);renderAll();toast("Réservation enregistrée !")});
function addPoints(amount,reason){points+=amount;save("points",points);history.unshift({amount,reason,date:new Date().toLocaleDateString("fr-FR")});save("history",history);log(reason);renderAll()}
function earnPoints(){addPoints(10,"Points de démonstration ajoutés");toast("+10 points ajoutés !")}
const rewards=[{name:"Boisson au Café",cost:50},{name:"Snack",cost:80},{name:"Bon d'achat de 2 €",cost:150}];
function redeem(i){const r=rewards[i];if(points<r.cost){toast("Tu n'as pas assez de points.");return}if(!confirm("Échanger "+r.cost+" points contre : "+r.name+" ?"))return;addPoints(-r.cost,"Récompense : "+r.name);toast("Récompense échangée (démo)")}
function renderPoints(){$("pointBalance").textContent=points;$("homePoints").textContent=points;$("pointProgress").style.width=Math.min(100,points%200/2)+"%";$("rewards").innerHTML=rewards.map((r,i)=>`<div class="item row"><div><b>${r.name}</b><div class="muted">${r.cost} points</div></div><button class="btn soft small" onclick="redeem(${i})">Échanger</button></div>`).join("");$("pointHistory").innerHTML=history.length?history.map(h=>`<div class="item row"><div><b>${escapeHTML(h.reason)}</b><div class="muted">${h.date}</div></div><b style="color:${h.amount>=0?'#168457':'#d34859'}">${h.amount>0?'+':''}${h.amount} ★</b></div>`).join(""):'<div class="empty">Aucun mouvement pour le moment.</div>'}
$("reportForm").addEventListener("submit",e=>{e.preventDefault();reports.unshift({type:$("reportType").value,place:$("reportPlace").value,description:$("reportText").value,date:new Date().toLocaleString("fr-FR"),status:"Envoyé"});save("reports",reports);log("Signalement envoyé : "+$("reportType").value);e.target.reset();renderReports();toast("Signalement envoyé !")});
function deleteReport(i){if(!confirm("Supprimer ce signalement de la démo ?"))return;reports.splice(i,1);save("reports",reports);renderReports();toast("Signalement supprimé")}
function renderReports(){$("reportList").innerHTML=reports.length?reports.map((r,i)=>`<div class="item"><div class="row"><b>${escapeHTML(r.type)}</b><span class="tag orange">${escapeHTML(r.status)}</span></div><p class="muted">${escapeHTML(r.place)} · ${r.date}</p><p>${escapeHTML(r.description)}</p><button class="btn red small" onclick="deleteReport(${i})">Supprimer</button></div>`).join(""):'<div class="empty"><b>Aucun signalement</b>Tes signalements apparaîtront ici.</div>'}
const groups=[{name:"Sport & Fitness",desc:"Entraînements, sport et défis.",icon:"⚽"},{name:"Gaming Club",desc:"Jeux vidéo, tournois et rencontres.",icon:"🎮"},{name:"Study Together",desc:"Révisions et sessions de travail.",icon:"📚"},{name:"Sorties & Rencontres",desc:"Découvrir la ville ensemble.",icon:"🌆"},{name:"Musique & Créativité",desc:"Musique, dessin et projets.",icon:"🎨"}];
function toggleGroup(i){joined=joined.includes(i)?joined.filter(x=>x!==i):[...joined,i];save("joined",joined);log((joined.includes(i)?"Groupe rejoint : ":"Groupe quitté : ")+groups[i].name);renderGroups();toast(joined.includes(i)?"Tu as rejoint le groupe !":"Tu as quitté le groupe.")}
function renderGroups(){$("groupList").innerHTML=groups.map((g,i)=>`<div class="item row"><div style="display:flex;align-items:center;gap:13px"><div class="stat-icon">${g.icon}</div><div><b>${g.name}</b><div class="muted">${g.desc}</div></div></div><button class="btn ${joined.includes(i)?'green':'soft'} small" onclick="toggleGroup(${i})">${joined.includes(i)?"✓ Rejoint":"Rejoindre"}</button></div>`).join("")}
$("profileForm").addEventListener("submit",e=>{e.preventDefault();profile={name:$("profileName").value,email:$("profileEmail").value,room:$("profileRoom").value};save("profile",profile);log("Profil mis à jour");renderProfile();toast("Profil enregistré !")});
function renderProfile(){$("profileName").value=profile.name;$("profileEmail").value=profile.email;$("profileRoom").value=profile.room;$("avatar").textContent=(profile.name||"E").trim().charAt(0).toUpperCase();$("badgeName").textContent=(profile.name||"ÉTUDIANT").toUpperCase();$("homeBadge").textContent=badge?"Actif":"Inactif";$("badgeStatus").textContent=badge?"ACTIF":"INACTIF";$("badgeStatus").className=badge?"tag green":"tag red"}
function renderActivity(){$("activity").innerHTML=activity.length?activity.slice(0,5).map(a=>`<div class="item"><b>${escapeHTML(a.message)}</b><div class="muted">${a.date}</div></div>`).join(""):'<div class="empty"><b>Tout est calme !</b>Tes activités apparaîtront ici.</div>'}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function resetData(){if(!confirm("Effacer toutes les données de démonstration ?"))return;["bookings","reports","points","history","joined","badge","profile","activity"].forEach(k=>localStorage.removeItem("nest_"+k));bookings=[];reports=[];points=120;history=[];joined=[];badge=true;profile={name:"Étudiant",email:"",room:""};activity=[];renderAll();toast("Données réinitialisées")}
function renderAll(){renderBookings();renderPoints();renderReports();renderGroups();renderProfile();renderActivity()}
$("bookDate").value=new Date().toISOString().slice(0,10);
renderAll();
</script>
</body>
</html>
