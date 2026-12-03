# A-c-ur-ouvert---
Application communautaire d'écoute et de partage 

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#563B78">
<title>À Cœur Ouvert</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f7f4fa;color:#292438}
header{background:linear-gradient(135deg,#563B78,#9565a8);color:white;padding:27px 20px 35px;border-radius:0 0 28px 28px}
header h1{font-size:29px;margin:0 0 8px}
header p{line-height:1.5;margin:0}
nav{display:flex;justify-content:space-around;gap:5px;background:white;padding:13px 5px;position:sticky;top:0;z-index:5;box-shadow:0 2px 8px #0001}
nav button{border:0;background:none;color:#604579;font-size:12px;font-weight:bold;cursor:pointer}
main{max-width:650px;margin:auto;padding:18px}
section{display:none}
section.active{display:block}
.card{background:white;padding:18px;margin:14px 0;border-radius:17px;box-shadow:0 3px 12px #34204b12}
h2{color:#63447d;font-size:21px}
h3{margin:5px 0;color:#563B78}
p{line-height:1.55}
.hero{text-align:center;background:linear-gradient(140deg,#eee4f5,#fff);padding:25px 17px;border-radius:20px}
.verse{font-style:italic;color:#674c7d;background:#f5effa;padding:14px;border-radius:12px;margin-top:14px}
input,textarea,select{width:100%;padding:13px;border:1px solid #ddd2e7;border-radius:10px;margin:7px 0;font-size:15px}
button.action{background:#674781;color:white;border:0;padding:12px 17px;border-radius:10px;font-weight:bold;cursor:pointer;margin-top:7px}
button.secondary{background:#eee6f4;color:#563B78}
.avatar{font-size:35px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid .card{margin:0}
.music{display:flex;align-items:center;gap:12px}
.music span{font-size:27px}
footer{text-align:center;color:#897b91;padding:25px;font-size:12px}
.small{font-size:13px;color:#766a7e}
.post{border-left:3px solid #9672ae;padding-left:12px}
</style>
</head>
<body>

<header>
<h1>❤️ À Cœur Ouvert</h1>
<p>Un espace pour parler, écouter, partager et se soutenir, sans jugement et sans distinction.</p>
</header>

<nav>
<button onclick="show('accueil')">🏠 Accueil</button>
<button onclick="show('communaute')">👥 Communauté</button>
<button onclick="show('musique')">🎵 Musique</button>
<button onclick="show('profil')">😊 Profil</button>
</nav>

<main>

<section id="accueil" class="active">
<div class="hero">
<div style="font-size:48px">🤝❤️</div>
<h2>Bienvenue dans ton espace de liberté</h2>
<p>Ici, chaque personne a le droit d'être écoutée. Peu importe ta religion, tes origines ou ton histoire, tu as ta place parmi nous.</p>
<button class="action" onclick="show('communaute')">Rejoindre la communauté</button>
</div>

<div class="card">
<h3>🌍 Une communauté pour tous</h3>
<p>Chrétiens, musulmans, croyants d'autres traditions et personnes sans religion : nous partageons un même espace de respect et de fraternité.</p>
</div>

<div class="card">
<h3>📖 Une parole pour nourrir l'espoir</h3>
<p><b>Bible :</b> « Aime ton prochain comme toi-même. » — Matthieu 22:39</p>
<div class="verse">« Entraidez-vous dans l'accomplissement des bonnes œuvres et de la piété. » — Coran 5:2</div>
</div>

<div class="card">
<h3>💬 Tu as quelque chose sur le cœur ?</h3>
<p>Tu peux partager tes pensées, tes difficultés et tes joies avec la communauté.</p>
<button class="action" onclick="show('partage')">Prendre la parole</button>
</div>

<div class="grid">
<div class="card" onclick="show('cercles')">
<div class="avatar">🫂</div><h3>Cercles de parole</h3>
<p class="small">Échanger librement</p>
</div>
<div class="card" onclick="show('musique')">
<div class="avatar">🎶</div><h3>Espace musique</h3>
<p class="small">Se ressourcer</p>
</div>
</div>
</section>

<section id="communaute">
<div class="card">
<h2>👥 Notre communauté</h2>
<p>Un lieu où chacun peut être lui-même, dans le respect et la bienveillance.</p>
<div class="post">
<h3>La bienveillance avant tout</h3>
<p>Écoutons sans condamner. Soutenons sans juger. Respectons nos différences.</p>
</div>
<button class="action" onclick="show('cercles')">Découvrir les cercles</button>
<button class="action secondary" onclick="show('partage')">Partager un message</button>
</div>
</section>

<section id="cercles">
<div class="card">
<h2>🫂 Cercles de parole</h2>
<p>Des espaces mixtes pour discuter et s'entraider.</p>
<div class="card">
<h3>❤️ Le cœur blessé</h3>
<p>Parler de ses douleurs et trouver une oreille attentive.</p>
<button class="action" onclick="join('Le cœur blessé')">Rejoindre</button>
</div>
<div class="card">
<h3>🌱 Espoir et avenir</h3>
<p>Partager ses projets, ses rêves et ses difficultés.</p>
<button class="action" onclick="join('Espoir et avenir')">Rejoindre</button>
</div>
<div class="card">
<h3>🤝 Amitié et fraternité</h3>
<p>Créer des liens et faire de nouvelles rencontres.</p>
<button class="action" onclick="join('Amitié et fraternité')">Rejoindre</button>
</div>
<div class="card">
<h3>🕊️ Spiritualité et paix</h3>
<p>Partager ses réflexions spirituelles dans le respect de toutes les convictions.</p>
<button class="action" onclick="join('Spiritualité et paix')">Rejoindre</button>
</div>
<p id="joinMessage" class="small"></p>
</div>
</section>

<section id="partage">
<div class="card">
<h2>💬 Prendre la parole</h2>
<p>Exprime-toi librement. Tu peux utiliser ton pseudonyme.</p>
<input id="pseudoPost" placeholder="Ton pseudonyme">
<textarea id="message" rows="5" placeholder="Qu'as-tu sur le cœur ?"></textarea>
<button class="action" onclick="publish()">Publier mon message</button>
<p class="small">Les messages de cette première version sont enregistrés uniquement sur cet appareil.</p>
</div>
<div id="posts"></div>
</section>

<section id="musique">
<div class="card">
<h2>🎵 Espace musique</h2>
<p>La musique peut accompagner nos émotions, apaiser nos cœurs et redonner de l'espoir.</p>
<div class="music">
<span>🎤</span>
<div><h3>Musique africaine</h3><p class="small">Floby, zouglou et autres découvertes</p></div>
</div>
<div class="music">
<span>🙏</span>
<div><h3>Musique religieuse</h3><p class="small">Louange, gospel et chants spirituels</p></div>
</div>
<div class="music">
<span>🎧</span>
<div><h3>Musique inspirante</h3><p class="small">Marius Splamist, Grand Corps Malade et autres artistes</p></div>
</div>
<p>La bibliothèque musicale et la lecture des morceaux seront intégrées dans une prochaine étape, avec des liens vers des plateformes autorisées.</p>
</div>
</section>

<section id="profil">
<div class="card">
<h2>😊 Mon profil</h2>
<p>Crée ton identité au sein de la communauté.</p>
<div class="avatar" id="avatarPreview">😊</div>
<input id="pseudo" placeholder="Choisis ton pseudonyme">
<label>Choisis ton avatar</label>
<select id="avatar" onchange="document.getElementById('avatarPreview').textContent=this.value">
<option>😊</option>
<option>🌻</option>
<option>🦋</option>
<option>🌟</option>
<option>🕊️</option>
<option>❤️</option>
<option>🌈</option>
</select>
<button class="action" onclick="saveProfile()">Enregistrer mon profil</button>
<p id="profileMessage" class="small"></p>
<p class="small">Ta photo réelle est facultative. Ton identité publique repose sur ton pseudonyme et ton avatar.</p>
</div>
</section>

</main>

<footer>
❤️ À Cœur Ouvert — Ensemble dans le respect et la fraternité.
<br>Une communauté, plusieurs convictions, un même cœur.
</footer>

<script>
function show(id){
document.querySelectorAll('main section').forEach(s=>s.classList.remove('active'));
document.getElementById(id).classList.add('active');
window.scrollTo(0,0);
}
function join(name){
document.getElementById('joinMessage').textContent=
"Tu as choisi le cercle : "+name+". L'inscription réelle sera activée avec la communauté en ligne.";
}
function saveProfile(){
let p=document.getElementById('pseudo').value.trim();
let a=document.getElementById('avatar').value;
if(!p){alert("Choisis d'abord un pseudonyme.");return;}
localStorage.setItem('aco_pseudo',p);
localStorage.setItem('aco_avatar',a);
document.getElementById('profileMessage').textContent="Bienvenue "+p+" ! Ton profil est enregistré sur cet appareil.";
}
function publish(){
let p=document.getElementById('pseudoPost').value.trim()||localStorage.getItem('aco_pseudo')||"Anonyme";
let m=document.getElementById('message').value.trim();
if(!m){alert("Écris ton message avant de publier.");return;}
let posts=JSON.parse(localStorage.getItem('aco_posts')||"[]");
posts.unshift({p,m});
localStorage.setItem('aco_posts',JSON.stringify(posts));
document.getElementById('message').value="";
renderPosts();
}
function renderPosts(){
let posts=JSON.parse(localStorage.getItem('aco_posts')||"[]");
document.getElementById('posts').innerHTML=posts.map(x=>
'<div class="card"><h3>💬 '+escapeHTML(x.p)+'</h3><p>'+escapeHTML(x.m).replace(/\n/g,'<br>')+'</p></div>'
).join('');
}
function escapeHTML(s){
return s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
renderPosts();
</script>
</body>
</html>
