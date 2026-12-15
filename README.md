<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Трекер подписок</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
[hidden]{display:none!important}
body{--bg:linear-gradient(150deg,#e0e7ff,#ede9fe 55%,#fae8ff);--tx:#1e1b4b;--card:rgba(255,255,255,.9);--bd:rgba(255,255,255,.2);--bl:12px;--a1:#6366f1;--a2:#a855f7;
margin:0;font-family:-apple-system,system-ui,'Segoe UI',sans-serif;color:var(--tx);background:var(--bg);background-attachment:fixed;min-height:100vh}
body.an{background-size:400% 400%;animation:grad 12s ease infinite}
main{max-width:560px;margin:0 auto;padding:18px 16px 120px;position:relative;z-index:1}
h1{margin:0;font-size:34px;letter-spacing:-.5px}h2{margin:2px 0}h3{margin:18px 4px 8px}
small{opacity:.7}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px}
.card{background:var(--card);-webkit-backdrop-filter:blur(var(--bl)) saturate(1.6);backdrop-filter:blur(var(--bl)) saturate(1.6);border:1px solid var(--bd);border-radius:28px;padding:18px;margin-bottom:14px;box-shadow:0 12px 32px rgba(0,0,0,.16),inset 0 1px 0 rgba(255,255,255,.4)}
.hero{display:flex;align-items:center;gap:18px;background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff;border-radius:32px;box-shadow:0 18px 40px rgba(0,0,0,.3),inset 0 1px 0 rgba(255,255,255,.4)}
.ring{position:relative;width:120px;height:120px;flex:none}
.ring svg{transform:rotate(-90deg)}
.ring b{position:absolute;inset:0;display:grid;place-content:center;text-align:center;font-size:38px;line-height:1}
.ring b small{font-size:12px;font-weight:400}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.stats .card{padding:12px;border-radius:22px;text-align:center;margin:0}
.stats b{display:block;font-size:18px;margin-top:2px;word-break:break-word}
.stats{margin-bottom:14px}
.scroll{display:flex;gap:8px;overflow-x:auto;padding:4px 2px 10px;scrollbar-width:none}
.pill{flex:none;border:0;border-radius:999px;padding:9px 15px;font:inherit;background:var(--card);color:var(--tx);cursor:pointer;box-shadow:0 4px 12px rgba(0,0,0,.12);transition:transform .2s}
.pill:hover{transform:translateY(-2px)}
.pill.on{background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff}
input,select,textarea{font:inherit;padding:12px;border-radius:16px;border:2px solid transparent;background:rgba(255,255,255,.93);color:#111;width:100%;box-shadow:inset 0 1px 3px rgba(0,0,0,.1)}
input:focus,select:focus,textarea:focus{outline:0;border-color:var(--a1)}
.stack{display:grid;gap:10px}.row{display:flex;gap:8px;align-items:center}.row>*{min-width:0}
.chk{display:flex;gap:8px;align-items:center}
.go{font:inherit;padding:13px 16px;border-radius:16px;border:0;background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff;font-weight:700;cursor:pointer;box-shadow:0 8px 20px rgba(0,0,0,.25);transition:transform .15s}
.go:active{transform:scale(.95)}
.go.alt{background:rgba(120,120,120,.55)}
.item,.pop{animation:in .45s backwards;animation-delay:calc(var(--i,0)*50ms)}
.item{display:flex;align-items:center;gap:12px;transition:transform .2s}
.item:hover{transform:translateY(-3px)}
.item.out{animation:out .3s forwards}
.em{font-size:28px;width:54px;height:54px;display:grid;place-items:center;border-radius:18px;background:linear-gradient(135deg,var(--a1),var(--a2));flex:none;box-shadow:0 6px 14px rgba(0,0,0,.25)}
.info{flex:1;min-width:0}
.badge{font-size:12px;padding:2px 9px;border-radius:999px;color:#fff}
.ic{border:0;background:none;font-size:22px;cursor:pointer;color:inherit;transition:transform .2s}
.ic:hover{transform:scale(1.25) rotate(8deg)}
.cat{max-height:300px;overflow-y:auto;display:grid;gap:6px;margin:8px 0;padding-right:4px;scroll-snap-type:y proximity;-webkit-overflow-scrolling:touch}
.ci{display:flex;align-items:center;gap:12px;text-align:left;border:0;border-radius:18px;padding:8px 10px;font:inherit;background:rgba(128,128,128,.14);color:var(--tx);cursor:pointer;scroll-snap-align:start}
.ci:hover{background:rgba(128,128,128,.28)}
.ci .e{font-size:24px;width:40px;text-align:center}
.ci span:last-child{display:grid}
.bar{height:12px;border-radius:99px;background:rgba(128,128,128,.25);overflow:hidden;margin:10px 0}
.bar i{display:block;height:100%;border-radius:99px;background:linear-gradient(90deg,var(--a1),var(--a2));transition:width .8s}
.tg{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.tt{border:0;border-radius:24px;padding:12px 6px;min-height:104px;display:grid;place-items:center;gap:2px;font:inherit;cursor:pointer;box-shadow:0 10px 22px rgba(0,0,0,.25),inset 0 1px 0 rgba(255,255,255,.4);transition:transform .2s}
.tt:hover{transform:translateY(-3px) scale(1.03)}
.tt span{font-size:26px}.tt small{opacity:1;font-weight:600;font-size:12px}
.tt i{width:70%;height:14px;border-radius:8px;border:1px solid rgba(255,255,255,.5)}
.tt.on{outline:3px solid #fff;outline-offset:2px}
.avs{display:flex;flex-wrap:wrap;gap:6px}
.av{border:0;font-size:24px;width:46px;height:46px;border-radius:16px;background:rgba(128,128,128,.18);cursor:pointer}
.av.on{background:linear-gradient(135deg,var(--a1),var(--a2))}
#topav{font-size:26px;width:52px;height:52px;border-radius:20px;border:1px solid var(--bd);background:var(--card);box-shadow:0 8px 18px rgba(0,0,0,.2);cursor:pointer}
.big{font-size:60px;text-align:center}
.sk{display:flex;align-items:center;gap:8px;padding:8px 0;border-top:1px solid rgba(128,128,128,.25)}.sk span{flex:1}
details summary{cursor:pointer;list-style:none}
.fs{padding:7px 0;border-top:1px solid rgba(128,128,128,.25)}
#nav{position:fixed;left:50%;bottom:12px;transform:translateX(-50%);width:calc(100% - 24px);max-width:540px;display:flex;gap:2px;padding:6px;border-radius:30px;z-index:20;background:var(--card);-webkit-backdrop-filter:blur(var(--bl)) saturate(1.6);backdrop-filter:blur(var(--bl)) saturate(1.6);border:1px solid var(--bd);box-shadow:0 14px 34px rgba(0,0,0,.3)}
#nav button{flex:1;border:0;border-radius:24px;padding:7px 0;background:none;color:var(--tx);font:inherit;font-size:11px;cursor:pointer;transition:.25s}
#nav button i{display:block;font-style:normal;font-size:20px}
#nav button.on{background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff;box-shadow:0 6px 14px rgba(0,0,0,.25)}
#fx{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0}
#fx span{position:absolute;top:-40px;animation:fall linear infinite}
#toast{position:fixed;left:50%;bottom:96px;transform:translate(-50%,80px);opacity:0;background:#111;color:#fff;padding:10px 18px;border-radius:999px;transition:.3s;z-index:100;pointer-events:none}
#toast.on{transform:translate(-50%,0);opacity:1}
@keyframes in{from{opacity:0;transform:translateY(20px) scale(.95)}}
@keyframes out{to{opacity:0;transform:translateX(80px) scale(.8)}}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg)}}
@keyframes grad{50%{background-position:100% 50%}}
@media(prefers-reduced-motion:reduce){*{animation:none!important}}
</style>
</head>
<body>
<div id="fx"></div>
<main>
<div class="top">
  <div><small id="hi"></small><h1>Подписки</h1></div>
  <div class="row"><select id="main" style="width:84px"></select><button id="topav" type="button"></button></div>
</div>

<section id="s-home">
  <div class="card hero" id="hero"></div>
  <div class="stats">
    <div class="card"><small>В месяц</small><b id="sum">0</b></div>
    <div class="card"><small>В год</small><b id="year">0</b></div>
    <div class="card"><small>Подписок</small><b id="cnt">0</b></div>
  </div>
  <div id="list"></div>
</section>

<section id="s-add" hidden>
  <div class="card">
    <input id="q" placeholder="🔍 Поиск: Telegram, Discord, Spotify…">
    <div class="scroll" id="cats" style="margin-top:8px"></div>
    <div class="cat" id="cat"></div>
    <small id="ccount"></small>
  </div>
  <form id="form" class="card stack">
    <b>Новая подписка</b>
    <input id="name" placeholder="Название" required maxlength="40">
    <div id="prows" class="stack"></div>
    <button type="button" class="pill" id="addp">➕ Ещё цена</button>
    <div class="row">
      <select id="cur" style="width:90px"></select>
      <select id="period"><option value="month">В месяц</option><option value="year">В год</option><option value="week">В неделю</option></select>
    </div>
    <input id="date" type="date" required>
    <label class="chk"><input type="checkbox" id="pub" style="width:auto"> 🌍 Показывать друзьям</label>
    <button class="go" type="submit" id="addbtn">Добавить ✨</button>
  </form>
</section>

<section id="s-goals" hidden>
  <div class="card stack">
    <b>💼 Бюджет на подписки в месяц</b>
    <input id="bl" type="number" min="0" placeholder="Лимит (в валюте отчёта)">
    <div class="bar"><i id="bb" style="width:0"></i></div>
    <small id="bt"></small>
  </div>
  <form id="gform" class="card stack">
    <b>🎯 Новая цель</b>
    <div class="row"><select id="ge" style="width:80px"></select><input id="gname" placeholder="Например: яхта" required maxlength="30"></div>
    <div class="row"><input id="gt" type="number" min="1" step="0.01" placeholder="Сколько нужно" required><select id="gc" style="width:90px"></select></div>
    <label>Срок (необязательно)<input id="gd" type="date"></label>
    <button class="go" type="submit">Создать цель</button>
  </form>
  <div id="glist"></div>
</section>

<section id="s-friends" hidden>
  <div class="card stack">
    <b>➕ Добавить друга</b>
    <textarea id="fcode" rows="3" placeholder="Вставьте код друга"></textarea>
    <button class="go" id="af" type="button">Добавить</button>
  </div>
  <div id="fr"></div>
</section>

<section id="s-themes" hidden></section>

<section id="s-me" hidden>
  <div class="card stack">
    <div class="big" id="pav"></div>
    <div class="avs" id="avs"></div>
    <input id="nick" placeholder="Ник" maxlength="20">
    <input id="stat" placeholder="Статус" maxlength="40">
    <button class="go" id="mk" type="button">📤 Мой код для друга</button>
    <textarea id="mycode" rows="4" readonly hidden></textarea>
    <small>В коде только подписки с 🌍. Личные 🔒 никто не увидит.</small>
  </div>
  <div class="card stack">
    <b>👥 Аккаунты на этом устройстве</b>
    <div id="plist"></div>
    <div class="row"><input id="pnew" placeholder="Имя нового аккаунта" maxlength="20"><button class="go" id="newp" type="button">➕</button></div>
    <small>Данные каждого аккаунта хранятся отдельно в этом браузере.</small>
  </div>
</section>
</main>

<nav id="nav">
  <button data-t="home" class="on"><i>🏠</i>Главная</button>
  <button data-t="add"><i>➕</i>Добавить</button>
  <button data-t="goals"><i>🎯</i>Цели</button>
  <button data-t="friends"><i>👥</i>Друзья</button>
  <button data-t="themes"><i>🎨</i>Темы</button>
  <button data-t="me"><i>👤</i>Профиль</button>
</nav>
<div id="toast"></div>

<script>
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)],pick=a=>a[Math.floor(Math.random()*a.length)];
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const has=(o,k)=>Object.prototype.hasOwnProperty.call(o,k);
const L=(k,d)=>{try{const v=JSON.parse(localStorage.getItem(k));return v==null?d:v}catch(e){return d}};
const S=(k,v)=>localStorage.setItem(k,JSON.stringify(v));

// Курсы к рублю — примерные, меняйте
const RATES={'₽':1,'$':90,'€':100,'£':115,'¥':0.6,'₴':2.2,'₸':0.18};
const FACT={week:52/12,month:1,year:1/12};
const PER={week:'в неделю',month:'в месяц',year:'в год'};
const AV=['😎','🦊','🐱','🐼','🦄','🤖','👾','🐸','🐯','🦁','🐵','🐧','🦉','🐙','🦋','🐲','👑','🚀','⛵','🎧'];
const GE=['🎯','⛵','🏠','🚗','✈️','💻','📱','🎓','💍','🏖️','🎮','💰'];

// Каталог: эмодзи|название|цена+валюта (y = в год). Цены ПРИМЕРНЫЕ, проверяйте.
const RAW={
'Видео и ТВ':'🎬|Netflix|9.99$;▶️|YouTube Premium|13.99$;🏰|Disney+|9.99$;🎞️|Max|9.99$;📦|Amazon Prime Video|8.99$;🍎|Apple TV+|9.99$;🟢|Hulu|7.99$;⛰️|Paramount+|7.99$;🍥|Crunchyroll|7.99$;🟣|Twitch|4.99$;🎥|Кинопоиск|399₽;🎬|Okko|399₽;📺|IVI|399₽;📡|Wink|299₽;🔴|KION|299₽;🎭|Premier|299₽;🎦|START|399₽;🍿|more.tv|299₽;🟡|Яндекс Плюс|399₽;💚|СберПрайм|399₽;📺|Триколор ТВ|',
'Музыка и книги':'🎧|Spotify|11.99$;🍎|Apple Music|10.99$;🎵|YouTube Music|10.99$;🎵|VK Музыка|299₽;🎶|Яндекс Музыка|299₽;🔊|Звук|299₽;🎼|Deezer|10.99$;🌊|Tidal|10.99$;🎶|Amazon Music|9.99$;☁️|SoundCloud Go|9.99$;💥|Boom|299₽;🎧|Audible|14.95$;📚|Литрес|399₽;📖|Яндекс Книги|399₽;📕|Storytel|599₽;📚|Kindle Unlimited|11.99$;📖|Everand|11.99$;📰|The New York Times|17$',
'Общение и соцсети':'✈️|Telegram Premium|4.99$;🎮|Discord Nitro|9.99$;🎮|Discord Nitro Basic|2.99$;✖️|X Premium|8$;💼|LinkedIn Premium|29.99$;👻|Snapchat+|3.99$;🤖|Reddit Premium|5.99$;💬|Slack|8.75$;🎥|Zoom|15.99$;💙|VK Combo|299₽;🚀|Boosty|;🧡|Patreon|5$;🔥|Tinder|29.99$;🐝|Bumble|24.99$;📝|Medium|5$;📸|Instagram Verified|14.99$',
'ИИ':'🤖|ChatGPT Plus|20$;🤖|ChatGPT Pro|200$;🧠|Claude Pro|20$;💎|Google AI Pro|19.99$;🔍|Perplexity Pro|20$;🎨|Midjourney|10$;🐙|GitHub Copilot|10$;🖱️|Cursor|20$;🅧|SuperGrok|30$;📝|Notion AI|10$;🎨|Canva Pro|12.99$;✍️|Grammarly|12$;🌐|DeepL|8.74$;🎙️|ElevenLabs|5$;🎬|Runway|12$;🧪|Poe|19.99$',
'Облако и софт':'☁️|iCloud+|0.99$;🔵|Google One|1.99$;📦|Dropbox|11.99$;🪟|Microsoft 365|99.99$y;🅰️|Adobe Creative Cloud|59.99$;📝|Notion|10$;🐘|Evernote|14.99$;🎯|Figma|15$;🧩|JetBrains|16.9$;☁️|Яндекс 360|299₽;☁️|Облако Mail|69₽;📂|Setapp|9.99$;🔑|1Password|2.99$;🛡️|Bitwarden|10$y;🛡️|NordVPN|12.99$;🔒|ExpressVPN|12.95$;🟣|Proton|4$;🦈|Surfshark|2.49$;🌐|Домен и хостинг|;🍏|Apple One|19.95$;📱|Apple Developer|99$y;🤖|Google Play Pass|4.99$',
'Игры':'🎮|Xbox Game Pass|14.99$;🕹️|PlayStation Plus|9.99$;🍄|Nintendo Switch Online|3.99$;🏀|EA Play|4.99$;🗡️|Ubisoft+|17.99$;🍏|Apple Arcade|6.99$;🟩|GeForce NOW|9.99$;🧱|Roblox Premium|4.99$;⛏️|Minecraft Realms|7.99$;🐉|World of Warcraft|14.99$;🪂|Fortnite Crew|11.99$;🎯|Steam Deck Cloud|;🎲|Genshin Благословение|4.99$;🏆|Brawl Pass|;🔫|Battle Pass|9.99$;🎰|Twitch Prime|',
'Образование':'🦉|Duolingo Super|83.99$y;🎓|Coursera Plus|59$;🎬|MasterClass|120$y;🧠|Brilliant|24.99$;🗣️|Babbel|13.95$;🇬🇧|Skyeng|;🎓|Яндекс Практикум|;📚|Skillbox|;🎹|Simply Piano|19.99$;🗂️|Quizlet|7.99$',
'Здоровье и спорт':'🏃|Strava|11.99$;🧘|Headspace|12.99$;🌿|Calm|14.99$;🥗|MyFitnessPal|19.99$;🏋️|Apple Fitness+|9.99$;🏋️|Спортзал|;🧖|Бассейн и спа|;💊|Аптечная подписка|',
'Еда, транспорт, покупки':'📦|Amazon Prime|14.99$;🔵|Ozon Premium|199₽;🟣|Wildberries Клуб|;🚗|Uber One|9.99$;🥡|DoorDash DashPass|9.99$;🍔|Яндекс Еда Плюс|;🟡|Т-Банк Pro|199₽;🛒|Самокат Плюс|;🚲|Каршеринг/самокаты|;🅿️|Парковка|',
'Жизнь и услуги':'🌐|Интернет дома|;📱|Мобильная связь|;🏠|Аренда жилья|;🛡️|Страховка|;💳|Кредит|;🎓|Курсы|;🐶|Корм и ветеринар|;🧺|Прачечная|;🎁|Подписочный бокс|;📺|Телевидение|'
};
const CAT=[];for(const k in RAW)RAW[k].split(';').forEach(x=>{const [e,n,p]=x.split('|');const m=/^([\d.]+)(\D)(y|w)?$/.exec(p||'');CAT.push({k,e,n,p:m?+m[1]:0,c:m?m[2]:'₽',t:m&&m[3]==='y'?'year':m&&m[3]==='w'?'week':'month'})});

// Особые фоны для узоров
const SP={
'Леопард':'radial-gradient(circle at 25% 30%,transparent 0 5px,#4a2a0a 6px 9px,transparent 10px) 0 0/70px 70px,radial-gradient(circle at 75% 75%,transparent 0 4px,#3b2208 5px 8px,transparent 9px) 0 0/90px 90px,#e8b65c',
'Горошек':'radial-gradient(rgba(255,255,255,.7) 3px,transparent 4px) 0 0/28px 28px,#fb7185',
'Зебра':'repeating-linear-gradient(60deg,#f1f5f9 0 16px,#cbd5e1 16px 32px)',
'Клетка':'linear-gradient(rgba(255,255,255,.35) 1px,transparent 1px) 0 0/24px 24px,linear-gradient(90deg,rgba(255,255,255,.35) 1px,transparent 1px) 0 0/24px 24px,#60a5fa',
'Радуга':'linear-gradient(120deg,#ff6b6b,#feca57,#48dbfb,#ff9ff3,#54a0ff)'
};
// Темы: группа, эмодзи, название, 3 цвета фона, 2 цвета акцента, тёмная?, стекло?, частицы
const TH=[
['Классика','🎨','Классика',['#e0e7ff','#ede9fe','#fae8ff'],['#6366f1','#a855f7'],0,0,''],
['Классика','🥇','Золото',['#fef3c7','#fde68a','#fbbf24'],['#d97706','#b45309'],0,0,'✨'],
['Классика','🥈','Серебро',['#f1f5f9','#e2e8f0','#cbd5e1'],['#64748b','#334155'],0,0,''],
['Классика','🥉','Бронза',['#fed7aa','#d6a77a','#a16207'],['#a16207','#78350f'],0,0,''],
['Классика','⚫','Графит',['#27272a','#18181b','#09090b'],['#a1a1aa','#52525b'],1,0,''],
['Классика','⚪','Минимал',['#ffffff','#f8fafc','#f1f5f9'],['#0f172a','#475569'],0,0,''],
['Сезоны','🎄','Новый год',['#0b1d4d','#1e3a8a','#0f766e'],['#ef4444','#16a34a'],1,0,'❄️ ✨'],
['Сезоны','⛄','Зима',['#dbeafe','#bfdbfe','#e0e7ff'],['#3b82f6','#6366f1'],0,0,'❄️'],
['Сезоны','🌸','Весна',['#fce7f3','#fbcfe8','#d9f99d'],['#ec4899','#65a30d'],0,0,'🌸 🌷'],
['Сезоны','☀️','Лето',['#fde047','#fb923c','#22d3ee'],['#f97316','#06b6d4'],0,0,'☀️ 🌴'],
['Сезоны','🍂','Осень',['#fed7aa','#fb923c','#c2410c'],['#c2410c','#92400e'],0,0,'🍂 🍁'],
['Сезоны','🎃','Хэллоуин',['#1c1917','#431407','#7c2d12'],['#f97316','#a855f7'],1,0,'🎃 🦇'],
['Сезоны','💘','Любовь',['#ffe4e6','#fecdd3','#fda4af'],['#e11d48','#f43f5e'],0,0,'💖'],
['Сезоны','🌧️','Дождь',['#cbd5e1','#94a3b8','#64748b'],['#0ea5e9','#475569'],0,0,'💧'],
['Природа','🌊','Океан',['#0369a1','#06b6d4','#a5f3fc'],['#0284c7','#0d9488'],1,0,'🫧 🐠'],
['Природа','🌲','Лес',['#14532d','#166534','#4d7c0f'],['#22c55e','#84cc16'],1,0,'🍃'],
['Природа','🏜️','Пустыня',['#fde68a','#f59e0b','#b45309'],['#b45309','#92400e'],0,0,''],
['Природа','⛰️','Горы',['#e0f2fe','#94a3b8','#334155'],['#0ea5e9','#334155'],0,0,''],
['Природа','🌅','Закат',['#fb923c','#ec4899','#7c3aed'],['#f43f5e','#8b5cf6'],1,0,''],
['Природа','🌄','Рассвет',['#fde68a','#fda4af','#a5b4fc'],['#f97316','#8b5cf6'],0,0,''],
['Природа','🌌','Сияние',['#052e16','#0f766e','#4c1d95'],['#2dd4bf','#a78bfa'],1,0,'✨'],
['Природа','🌴','Тропики',['#a7f3d0','#fde047','#fb7185'],['#10b981','#f43f5e'],0,0,'🌴'],
['Тёмные','🌙','Ночь',['#0f172a','#1e1b4b','#312e81'],['#6366f1','#8b5cf6'],1,0,'✨'],
['Тёмные','🚀','Космос',['#020617','#1e1b4b','#581c87'],['#8b5cf6','#ec4899'],1,0,'⭐'],
['Тёмные','🌃','Неон',['#0b0b1e','#1a0b2e','#2d0b4e'],['#f0abfc','#22d3ee'],1,0,''],
['Тёмные','🤖','Киберпанк',['#0f0a1f','#3b0764','#be185d'],['#facc15','#ec4899'],1,0,''],
['Тёмные','🕶️','Уголь',['#171717','#262626','#404040'],['#f97316','#ef4444'],1,0,''],
['Тёмные','🔵','Полночь',['#020617','#0c1e4a','#1d4ed8'],['#38bdf8','#6366f1'],1,0,''],
['Тёмные','🌋','Вулкан',['#1c0a00','#7f1d1d','#ea580c'],['#f97316','#facc15'],1,0,'🔥'],
['Тёмные','🟩','Матрица',['#001a0a','#022c22','#064e3b'],['#22c55e','#4ade80'],1,0,''],
['Яркие','🌈','Радуга',['#ff6b6b','#feca57','#48dbfb'],['#8b5cf6','#ec4899'],0,0,'✨ 🎈'],
['Яркие','🍬','Конфетти',['#fbcfe8','#bae6fd','#fef08a'],['#ec4899','#06b6d4'],0,0,'🎉'],
['Яркие','🩷','Жвачка',['#fbcfe8','#f9a8d4','#f472b6'],['#db2777','#9d174d'],0,0,'💖'],
['Яркие','🍋','Лимонад',['#fef9c3','#fde047','#a3e635'],['#ca8a04','#65a30d'],0,0,'🍋'],
['Яркие','🍉','Арбуз',['#fecdd3','#fb7185','#4ade80'],['#e11d48','#16a34a'],0,0,'🍉'],
['Яркие','🍓','Фрукты',['#fecaca','#fdba74','#d9f99d'],['#ef4444','#f97316'],0,0,'🍓'],
['Яркие','⚡','Электро',['#312e81','#6d28d9','#06b6d4'],['#facc15','#22d3ee'],1,0,'⚡'],
['Яркие','🔥','Тёплая',['#fb923c','#ef4444','#f59e0b'],['#dc2626','#ea580c'],1,0,''],
['Стекло','🧊','Лёд',['#67e8f9','#818cf8','#f0abfc'],['#0ea5e9','#6366f1'],1,1,'❄️'],
['Стекло','✨','Аврора',['#34d399','#6366f1','#f472b6'],['#10b981','#8b5cf6'],1,1,''],
['Стекло','🌫️','Туман',['#cbd5e1','#e2e8f0','#bfdbfe'],['#64748b','#3b82f6'],0,1,''],
['Стекло','🩷','Розовое',['#f9a8d4','#fda4af','#c4b5fd'],['#ec4899','#a855f7'],0,1,'💖'],
['Стекло','💜','Лаванда',['#c4b5fd','#a78bfa','#f0abfc'],['#7c3aed','#c026d3'],1,1,''],
['Стекло','🍃','Мята',['#6ee7b7','#a7f3d0','#67e8f9'],['#059669','#0891b2'],0,1,'🍃'],
['Стекло','☁️','Небо',['#7dd3fc','#bae6fd','#e0f2fe'],['#0284c7','#6366f1'],0,1,'☁️'],
['Стекло','🍑','Персик',['#fdba74','#fda4af','#fde68a'],['#f97316','#f43f5e'],0,1,''],
['Стекло','🐚','Жемчуг',['#fbcfe8','#bfdbfe','#fde68a'],['#ec4899','#3b82f6'],0,1,''],
['Стекло','🪟','Дымка',['#94a3b8','#cbd5e1','#a5b4fc'],['#475569','#6366f1'],0,1,''],
['Стекло','💎','Кристалл',['#22d3ee','#a78bfa','#f472b6'],['#06b6d4','#d946ef'],1,1,'✨'],
['Стекло','🌙','Ночное стекло',['#4c1d95','#1e3a8a','#be185d'],['#a78bfa','#38bdf8'],1,1,'⭐'],
['Узоры','🐆','Леопард',['#e8b65c','#e8b65c','#e8b65c'],['#b45309','#78350f'],0,0,'🐾'],
['Узоры','⚪','Горошек',['#fb7185','#fb7185','#fb7185'],['#e11d48','#be123c'],1,0,''],
['Узоры','🦓','Зебра',['#f1f5f9','#cbd5e1','#94a3b8'],['#334155','#64748b'],0,0,''],
['Узоры','🏁','Клетка',['#60a5fa','#60a5fa','#60a5fa'],['#1d4ed8','#6366f1'],1,0,'']
].map(([g,e,n,c,a,d,gl,fx],id)=>({id,g,e,n,a,d,gl,fx:fx?fx.split(' '):[],
 bg:SP[n]||(gl?`radial-gradient(at 15% 15%,${c[0]},transparent 55%),radial-gradient(at 85% 25%,${c[1]},transparent 55%),radial-gradient(at 50% 95%,${c[2]},transparent 60%),${c[1]}`:`linear-gradient(150deg,${c[0]},${c[1]} 55%,${c[2]})`),
 tx:d?'#fff':'#1e1b4b',
 card:gl?(d?'rgba(255,255,255,.14)':'rgba(255,255,255,.4)'):(d?'rgba(15,15,35,.62)':'rgba(255,255,255,.9)'),
 bd:gl?(d?'rgba(255,255,255,.32)':'rgba(255,255,255,.75)'):'rgba(255,255,255,.2)'}));

// ---- аккаунты и данные ----
let profiles=L('profiles',null),pid=L('pid','a1');
if(!profiles){
  const m=L('me',{});profiles=[{id:'a1',nick:m.nick||'Я',ava:m.ava||'😎',st:''}];pid='a1';S('profiles',profiles);S('pid',pid);
  ['subs','friends','main'].forEach(k=>{const v=L(k,null);if(v!=null)S('p_a1_'+k,v)});
}
let subs,friends,goals,budget,main,emoji='📦',shown=0,theme=L('theme',0);
if(typeof theme!=='number')theme=0;
const K=k=>'p_'+pid+'_'+k,P=()=>profiles.find(p=>p.id===pid)||profiles[0];
function loadP(){
  subs=L(K('subs'),[]).map((s,i)=>({id:s.id||Date.now()+i,name:s.name||'?',emoji:s.emoji||'📦',cur:has(RATES,s.cur)?s.cur:'₽',period:has(FACT,s.period)?s.period:'month',date:s.date,pub:!!s.pub,prices:Array.isArray(s.prices)?s.prices:[{l:'Цена',a:+s.price||0}]}));
  friends=L(K('friends'),[]);goals=L(K('goals'),[]);budget=L(K('budget'),0);main=L(K('main'),'₽');
  if(!has(RATES,main))main='₽';
}
loadP();

const today=()=>{const d=new Date();d.setHours(0,0,0,0);return d};
const iso=()=>new Date(Date.now()-new Date().getTimezoneOffset()*6e4).toISOString().slice(0,10);
const fmt=(n,c)=>(Math.round(n*100)/100).toLocaleString('ru-RU')+' '+c;
const conv=(v,f,t)=>v*(RATES[f]||1)/(RATES[t]||1);
const tot=s=>s.prices.reduce((a,p)=>a+(+p.a||0),0);
const monthTot=()=>subs.reduce((a,s)=>a+conv(tot(s)*FACT[s.period],s.cur,main),0);

function nextDate(str,p){
  const a=new Date(str+'T00:00:00');if(isNaN(a))return today();
  const t=today();let d=new Date(a),k=0;
  while(d<t&&k<5000){k++;d=new Date(a);
    if(p==='week')d.setDate(a.getDate()+7*k);
    else{d.setMonth(a.getMonth()+(p==='year'?12:1)*k);if(d.getDate()!==a.getDate())d.setDate(0)}}
  return d;
}
function toast(m){const t=$('#toast');t.textContent=m;t.classList.add('on');clearTimeout(toast.t);toast.t=setTimeout(()=>t.classList.remove('on'),2200)}
function burst(x,y){
  for(let i=0;i<22;i++){
    const s=document.createElement('span');s.textContent=pick(['🎉','✨','💸','⭐','🎊']);
    s.style.cssText=`position:fixed;left:${x}px;top:${y}px;font-size:20px;pointer-events:none;z-index:99`;document.body.append(s);
    const a=Math.random()*6.28,d=60+Math.random()*120;
    s.animate([{transform:'translate(0,0) scale(1)',opacity:1},{transform:`translate(${Math.cos(a)*d}px,${Math.sin(a)*d+60}px) scale(.4) rotate(${Math.random()*360}deg)`,opacity:0}],{duration:900,easing:'ease-out'}).onfinish=()=>s.remove();
  }
}
function copy(t,el){el.hidden=false;el.value=t;el.select();try{document.execCommand('copy');toast('Код скопирован ✅')}catch(e){toast('Скопируйте код вручную')}}

// ---- темы ----
function fx(t){
  const box=$('#fx');box.innerHTML='';if(!t.fx.length)return;
  for(let i=0;i<16;i++){const s=document.createElement('span');s.textContent=pick(t.fx);
    s.style.cssText=`left:${Math.random()*100}%;font-size:${14+Math.random()*16}px;animation-duration:${6+Math.random()*8}s;animation-delay:${-Math.random()*12}s;opacity:.8`;box.append(s)}
}
function applyTheme(id){
  const t=TH[id]||TH[0];theme=t.id;S('theme',theme);
  const b=document.body,st=b.style;
  st.setProperty('--bg',t.bg);st.setProperty('--tx',t.tx);st.setProperty('--card',t.card);st.setProperty('--bd',t.bd);
  st.setProperty('--bl',t.gl?'30px':'12px');st.setProperty('--a1',t.a[0]);st.setProperty('--a2',t.a[1]);
  b.classList.toggle('an',t.n==='Радуга');
  fx(t);$$('.tt').forEach(x=>x.classList.toggle('on',+x.dataset.id===theme));
}
function renderThemes(){
  const g={};TH.forEach(t=>(g[t.g]=g[t.g]||[]).push(t));
  $('#s-themes').innerHTML=Object.keys(g).map(k=>`<h3>${k}</h3><div class="tg">${g[k].map(t=>`<button class="tt${t.id===theme?' on':''}" data-id="${t.id}" style="background:${t.bg};color:${t.tx}"><span>${t.e}</span><small>${t.n}</small><i style="background:${t.card}"></i></button>`).join('')}</div>`).join('')+`<p><small>Тем: ${TH.length}</small></p>`;
}
$('#s-themes').onclick=e=>{const b=e.target.closest('.tt');if(b)applyTheme(+b.dataset.id)};

// ---- главная ----
function countUp(to){
  const from=shown,t0=performance.now();
  (function f(t){const k=Math.min(1,(t-t0)/700);shown=from+(to-from)*(1-Math.pow(1-k,3));$('#sum').textContent=fmt(shown,main);if(k<1)requestAnimationFrame(f)})(t0);
}
function renderHome(){
  const rows=subs.map(s=>{const d=nextDate(s.date,s.period);return{s,d,n:Math.round((d-today())/864e5)}}).sort((a,b)=>a.d-b.d);
  const mt=monthTot();countUp(mt);
  $('#year').textContent=fmt(mt*12,main);$('#cnt').textContent=subs.length;
  const f=rows[0];
  if(f){
    const pd={week:7,month:30,year:365}[f.s.period],fr=Math.max(0,Math.min(1,1-f.n/pd));
    $('#hero').innerHTML=`<div class="ring"><svg width="120" height="120" viewBox="0 0 120 120"><circle cx="60" cy="60" r="52" fill="none" stroke="rgba(255,255,255,.28)" stroke-width="10"/><circle id="rg" cx="60" cy="60" r="52" fill="none" stroke="#fff" stroke-width="10" stroke-linecap="round" stroke-dasharray="327" stroke-dashoffset="327" style="transition:stroke-dashoffset 1s"/></svg><b>${Math.max(0,f.n)}<small>дн.</small></b></div>
    <div><small>Ближайшее списание</small><h2>${esc(f.s.emoji)} ${esc(f.s.name)}</h2><div style="font-size:22px;font-weight:700">${fmt(tot(f.s),f.s.cur)}</div><small>${f.d.toLocaleDateString('ru-RU',{day:'numeric',month:'long'})}</small></div>`;
    setTimeout(()=>{const r=$('#rg');if(r)r.style.strokeDashoffset=327*(1-fr)},60);
  }else $('#hero').innerHTML='<div style="text-align:center;width:100%"><h2>Пока пусто 🫥</h2><small>Откройте «Добавить» и выберите сервис</small></div>';
  $('#list').innerHTML=rows.map(({s,d,n},i)=>{
    const label=n<=0?'сегодня':n===1?'завтра':`через ${n} дн. · ${d.toLocaleDateString('ru-RU',{day:'numeric',month:'long'})}`;
    const col=n<=3?'#ef4444':n<=7?'#f59e0b':'#22c55e';
    const br=s.prices.length>1?'<br><small>'+s.prices.map(p=>esc(p.l)+' '+p.a).join(' + ')+'</small>':'';
    return `<div class="card item" style="--i:${i}" data-id="${s.id}"><div class="em">${esc(s.emoji)}</div>
    <div class="info"><b>${esc(s.name)}</b><br><small>${fmt(tot(s),s.cur)} ${PER[s.period]}</small>${br}<br><span class="badge" style="background:${col}">${label}</span></div>
    <button class="ic" data-act="pub">${s.pub?'🌍':'🔒'}</button><button class="ic" data-act="del">🗑️</button></div>`}).join('');
}
$('#list').onclick=e=>{
  const b=e.target.closest('button');if(!b)return;
  const item=b.closest('.item'),id=+item.dataset.id,s=subs.find(x=>x.id===id);
  if(b.dataset.act==='pub'){s.pub=!s.pub;b.textContent=s.pub?'🌍':'🔒';S(K('subs'),subs);toast(s.pub?'Видно друзьям 🌍':'Личная 🔒')}
  if(b.dataset.act==='del'){item.classList.add('out');setTimeout(()=>{subs=subs.filter(x=>x.id!==id);S(K('subs'),subs);renderHome()},300)}
};

// ---- добавление ----
let cq='',ck='';
function renderCat(){
  const q=cq.trim().toLowerCase();
  const a=CAT.filter(x=>(!ck||x.k===ck)&&(!q||x.n.toLowerCase().includes(q)));
  $('#cat').innerHTML=(a.map(x=>`<button type="button" class="ci" data-n="${CAT.indexOf(x)}"><span class="e">${esc(x.e)}</span><span><b>${esc(x.n)}</b><small>${esc(x.k)}${x.p?' · ≈ '+x.p+' '+x.c:''}</small></span></button>`).join('')+(q?`<button type="button" class="ci" data-own="1"><span class="e">➕</span><span><b>Добавить «${esc(cq.trim())}» как свою</b></span></button>`:''))||'<small>Ничего не найдено</small>';
  $('#ccount').textContent='Показано '+a.length+' из '+CAT.length+' · цены примерные';
}
function renderCats(){$('#cats').innerHTML=['',...Object.keys(RAW)].map(k=>`<button type="button" class="pill${k===ck?' on':''}" data-k="${esc(k)}">${k||'Все'}</button>`).join('')}
$('#cats').onclick=e=>{const b=e.target.closest('button');if(!b)return;ck=b.dataset.k;renderCats();renderCat()};
$('#q').oninput=e=>{cq=e.target.value;renderCat()};
function prow(l,a){
  const d=document.createElement('div');d.className='row pr';
  d.innerHTML=`<input class="pl" placeholder="Что за цена" value="${esc(l||'')}" maxlength="24"><input class="pa" type="number" step="0.01" min="0" placeholder="Сумма" value="${esc(a||'')}" style="width:110px"><button type="button" class="ic" data-x>✕</button>`;
  $('#prows').append(d);
}
$('#prows').onclick=e=>{const b=e.target.closest('[data-x]');if(b&&$$('.pr').length>1)b.closest('.pr').remove()};
$('#addp').onclick=()=>prow('Ещё цена','');
$('#cat').onclick=e=>{
  const b=e.target.closest('button');if(!b)return;
  if(b.dataset.own){emoji='📦';$('#name').value=cq.trim();$('#prows').innerHTML='';prow('Цена','')}
  else{const x=CAT[+b.dataset.n];emoji=x.e;$('#name').value=x.n;$('#cur').value=x.c;$('#period').value=x.t;$('#prows').innerHTML='';prow('Цена',x.p||'')}
  $('#name').scrollIntoView({behavior:'smooth',block:'center'});toast('Проверьте цену и нажмите «Добавить»');
};
const opts=Object.keys(RATES).map(c=>`<option>${c}</option>`).join('');
$('#cur').innerHTML=opts;$('#gc').innerHTML=opts;$('#main').innerHTML=opts;
$('#main').onchange=e=>{main=e.target.value;S(K('main'),main);renderHome();renderGoals();renderFriends()};
$('#form').onsubmit=e=>{
  e.preventDefault();
  const prices=$$('.pr').map(r=>({l:r.querySelector('.pl').value.trim()||'Цена',a:+r.querySelector('.pa').value})).filter(p=>p.a>0);
  if(!prices.length){toast('Укажите хотя бы одну цену');return}
  subs.push({id:Date.now(),name:$('#name').value.trim(),emoji,prices,cur:$('#cur').value,period:$('#period').value,date:$('#date').value,pub:$('#pub').checked});
  S(K('subs'),subs);
  const r=$('#addbtn').getBoundingClientRect();burst(r.left+r.width/2,r.top);
  e.target.reset();$('#date').value=iso();$('#prows').innerHTML='';prow('Цена','');emoji='📦';
  setTimeout(()=>go('home'),500);
};

// ---- цели и бюджет ----
function renderBud(){
  const mt=monthTot(),over=budget>0&&mt>budget;
  $('#bl').value=budget||'';
  $('#bb').style.width=(budget>0?Math.min(100,mt/budget*100):0)+'%';
  $('#bb').style.background=over?'#ef4444':'';
  $('#bt').textContent=budget>0?(over?'⚠️ Превышение на '+fmt(mt-budget,main):'Осталось '+fmt(budget-mt,main))+' · тратите '+fmt(mt,main):'Задайте лимит, и я покажу, укладываетесь ли вы';
}
$('#bl').onchange=e=>{budget=+e.target.value||0;S(K('budget'),budget);renderBud()};
$('#ge').innerHTML=GE.map(x=>`<option>${x}</option>`).join('');
function renderGoals(){
  renderBud();
  $('#glist').innerHTML=goals.map(g=>{
    const p=Math.min(100,g.saved/g.target*100),left=Math.max(0,g.target-g.saved);
    let hint='';if(g.date&&left>0){const mo=Math.max(1,(new Date(g.date)-today())/(30.4*864e5));hint='Откладывать ≈ '+fmt(left/mo,g.cur)+'/мес'}
    return `<div class="card stack" data-id="${g.id}"><div class="row"><span class="em">${esc(g.e)}</span><div class="info"><b>${esc(g.name)}</b><br><small>${fmt(g.saved,g.cur)} из ${fmt(g.target,g.cur)} · ${Math.round(p)}%</small></div><button class="ic" data-gd>🗑️</button></div>
    <div class="bar"><i style="width:${p}%"></i></div><small>${hint}${p>=100?'🎉 Цель достигнута!':''}</small>
    <div class="row"><input class="ga" type="number" min="0" placeholder="Сумма"><button class="go" data-g="+">➕</button><button class="go alt" data-g="-">➖</button></div></div>`}).join('');
}
$('#gform').onsubmit=e=>{
  e.preventDefault();
  goals.push({id:Date.now(),name:$('#gname').value.trim(),e:$('#ge').value,target:+$('#gt').value,saved:0,cur:$('#gc').value,date:$('#gd').value});
  S(K('goals'),goals);e.target.reset();renderGoals();toast('Цель создана 🎯');
};
$('#glist').onclick=e=>{
  const c=e.target.closest('[data-id]');if(!c)return;const g=goals.find(x=>x.id===+c.dataset.id);
  if(e.target.closest('[data-gd]')){goals=goals.filter(x=>x!==g)}
  const b=e.target.closest('[data-g]');
  if(b){const v=+c.querySelector('.ga').value||0;g.saved=Math.max(0,g.saved+(b.dataset.g==='+'?v:-v));if(g.saved>=g.target&&b.dataset.g==='+')burst(e.clientX,e.clientY)}
  S(K('goals'),goals);renderGoals();
};

// ---- друзья ----
function myCode(){
  const pub=subs.filter(s=>s.pub).map(s=>({n:s.name,e:s.emoji,p:tot(s),c:s.cur,t:s.period}));
  return btoa(unescape(encodeURIComponent(JSON.stringify({v:2,n:P().nick,a:P().ava,u:P().st||'',s:pub}))));
}
function parseCode(code){
  const o=JSON.parse(decodeURIComponent(escape(atob(code.trim()))));
  if(!o||!Array.isArray(o.s))throw new Error('bad');
  return{nick:String(o.n||'Друг').slice(0,30),ava:String(o.a||'🙂').slice(0,4),st:String(o.u||'').slice(0,40),
    subs:o.s.slice(0,100).map(x=>({name:String(x.n).slice(0,40),emoji:String(x.e||'📦').slice(0,4),price:Math.abs(+x.p)||0,cur:has(RATES,x.c)?x.c:'₽',period:has(FACT,x.t)?x.t:'month'}))};
}
function renderFriends(){
  $('#fr').innerHTML=friends.length?friends.map((f,i)=>{
    const t=f.subs.reduce((a,s)=>a+conv(s.price*FACT[s.period],s.cur,main),0);
    return `<details class="card pop" style="--i:${i}"><summary>${esc(f.ava)} <b>${esc(f.nick)}</b> · 🌍 ${f.subs.length} · ≈ ${fmt(t,main)}/мес${f.st?'<br><small>'+esc(f.st)+'</small>':''}</summary>
    ${f.subs.map(s=>`<div class="fs">${esc(s.emoji)} ${esc(s.name)} — ${fmt(s.price,s.cur)} ${PER[s.period]}</div>`).join('')||'<p>Нет публичных подписок</p>'}
    <button class="ic" data-fdel="${i}">🗑️ Удалить друга</button></details>`}).join(''):'<div class="card" style="text-align:center">Друзей пока нет 🫥</div>';
}
$('#af').onclick=()=>{
  try{const f=parseCode($('#fcode').value);friends=friends.filter(x=>x.nick!==f.nick);friends.push(f);S(K('friends'),friends);$('#fcode').value='';renderFriends();toast('Друг добавлен 🎉')}
  catch(err){toast('Не получилось прочитать код 😕')}
};
$('#fr').onclick=e=>{const b=e.target.closest('[data-fdel]');if(!b)return;friends.splice(+b.dataset.fdel,1);S(K('friends'),friends);renderFriends()};

// ---- профиль ----
function head(){$('#hi').textContent='Привет, '+P().nick+' 👋';$('#topav').textContent=P().ava}
function renderMe(){
  const p=P();$('#pav').textContent=p.ava;$('#nick').value=p.nick;$('#stat').value=p.st||'';
  $('#avs').innerHTML=AV.map(a=>`<button type="button" class="av${a===p.ava?' on':''}">${a}</button>`).join('');
  $('#plist').innerHTML=profiles.map(x=>`<div class="sk"><span>${x.ava} <b>${esc(x.nick)}</b>${x.id===pid?' · активен':''}</span>${x.id===pid?'':`<button type="button" class="pill" data-sw="${x.id}">Войти</button>`}${profiles.length>1?`<button type="button" class="ic" data-pd="${x.id}">🗑️</button>`:''}</div>`).join('');
}
const saveP=()=>S('profiles',profiles);
$('#avs').onclick=e=>{const b=e.target.closest('.av');if(!b)return;P().ava=b.textContent;saveP();renderMe();head()};
$('#nick').oninput=e=>{P().nick=e.target.value.slice(0,20)||'Я';saveP();head()};
$('#stat').oninput=e=>{P().st=e.target.value.slice(0,40);saveP()};
$('#mk').onclick=()=>copy(myCode(),$('#mycode'));
function switchTo(id){pid=id;S('pid',id);loadP();$('#main').value=main;head();renderHome();renderGoals();renderFriends();renderMe()}
$('#plist').onclick=e=>{
  const b=e.target.closest('button');if(!b)return;
  if(b.dataset.sw)switchTo(b.dataset.sw);
  if(b.dataset.pd&&confirm('Удалить аккаунт и все его данные?')){
    const id=b.dataset.pd;Object.keys(localStorage).filter(k=>k.startsWith('p_'+id+'_')).forEach(k=>localStorage.removeItem(k));
    profiles=profiles.filter(x=>x.id!==id);saveP();switchTo(id===pid?profiles[0].id:pid);
  }
};
$('#newp').onclick=()=>{
  const id='a'+Date.now();profiles.push({id,nick:$('#pnew').value.trim()||'Новый',ava:pick(AV),st:''});saveP();$('#pnew').value='';switchTo(id);toast('Аккаунт создан ✅');
};

// ---- навигация ----
function go(t){
  $$('main>section').forEach(s=>s.hidden=s.id!=='s-'+t);
  $$('#nav button').forEach(b=>b.classList.toggle('on',b.dataset.t===t));
  if(t==='home')renderHome();if(t==='goals')renderGoals();if(t==='friends')renderFriends();if(t==='themes')renderThemes();if(t==='me')renderMe();
  window.scrollTo({top:0,behavior:'smooth'});
}
$('#nav').onclick=e=>{const b=e.target.closest('button');if(b)go(b.dataset.t)};
$('#topav').onclick=()=>go('me');

$('#date').value=iso();prow('Цена','');
$('#main').value=main;
renderCats();renderCat();head();applyTheme(theme);renderHome();
</script>
</body>
</html>
