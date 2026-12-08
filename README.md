<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nafisa uchun</title>
<meta name="claude:search" content="Romantik sahifa: ekranda katta yurak turadi. Yurakni bosganda Nafisa ismi chiqadi, yana bosganda uch tilda (o’zbek, rus, ingliz) sevgi izhori ko’rinadi. Qizil va pushti ranglarda, telefon va kompyuterda ishlaydi.">
<style>
:root{
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  --bg:#fff1f3; --bg2:#ffd9e0; --ink:#5a1126; --soft:#a8435f; --heart:#e11d48; --heart2:#be123c;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg:#2a0a14; --bg2:#4a1024; --ink:#ffe4ea; --soft:#f4a3b6; --heart:#fb3d6a; --heart2:#e11d48;}
}
:root[data-theme="dark"]{--bg:#2a0a14; --bg2:#4a1024; --ink:#ffe4ea; --soft:#f4a3b6; --heart:#fb3d6a; --heart2:#e11d48;}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{
  margin:0;height:100%;background:var(--bg);
  background-image:radial-gradient(circle at 50% 40%,var(--bg2),var(--bg) 70%);
  color:var(--ink);font-family:Georgia,"Times New Roman",serif;
  display:flex;text-align:center;
}
main{width:100%;max-width:560px;margin:auto;padding:24px;display:flex;flex-direction:column;align-items:center;gap:20px}
button.heart{
  all:unset;cursor:pointer;display:block;width:min(62vw,260px);aspect-ratio:1;
  animation:beat 1.6s ease-in-out infinite;transition:transform .2s;
}
button.heart:focus-visible{outline:3px solid var(--ink);outline-offset:8px;border-radius:50%}
button.heart svg{width:100%;height:100%;display:block;filter:drop-shadow(0 12px 24px rgba(225,29,72,.35))}
button.heart:active{transform:scale(.92)}
@keyframes beat{0%,100%{transform:scale(1)}15%{transform:scale(1.08)}30%{transform:scale(1)}45%{transform:scale(1.05)}}
.hint{margin:0;color:var(--soft);font-size:1.05rem;font-style:italic;min-height:1.5em}
.name{margin:0;font-size:clamp(2.6rem,12vw,4.5rem);font-weight:400;letter-spacing:.02em;min-height:1.2em}
.love{margin:0;display:grid;gap:22px;font-size:clamp(1.05rem,4.2vw,1.3rem);line-height:1.45}
.love b{display:block;font-size:1.25em;font-weight:400;margin-bottom:4px}
.love span{display:block;opacity:0;transform:translateY(8px);transition:opacity .6s,transform .6s}
.love span.on{opacity:1;transform:none}
.love small{display:block;color:var(--soft);font-size:.7em;font-style:italic}
.pop{animation:pop .5s ease-out}
@keyframes pop{from{opacity:0;transform:scale(.8)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:reduce){button.heart,.pop{animation:none}.love span{transition:none}}
</style>
</head>
<body>
<main>
  <button class="heart" id="heart" aria-label="Bir marta bosing">
    <svg viewBox="0 0 100 90" aria-hidden="true">
      <path d="M50 86C20 62 4 46 4 28 4 14 15 4 28 4c9 0 18 5 22 13C54 9 63 4 72 4c13 0 24 10 24 24 0 18-16 34-46 58z" fill="var(--heart)"/>
      <path d="M50 86C20 62 4 46 4 28 4 14 15 4 28 4" fill="none" stroke="var(--heart2)" stroke-width="0" />
      <ellipse cx="28" cy="24" rx="9" ry="5" transform="rotate(-35 28 24)" fill="#fff" opacity=".28"/>
    </svg>
  </button>
  <h1 class="name" id="name" aria-live="polite"></h1>
  <p class="love" id="love" aria-live="polite"></p>
  <p class="hint" id="hint">Bir marta bosing</p>
</main>
<script>
(function(){
  var step=0;
  var heart=document.getElementById('heart');
  var nameEl=document.getElementById('name');
  var loveEl=document.getElementById('love');
  var hint=document.getElementById('hint');
  heart.addEventListener('click',function(){
    if(step===0){
      nameEl.textContent='Nafisa';
      nameEl.className='name pop';
      hint.textContent='Bir marta bosing';
      step=1;
    }else if(step===1){
      nameEl.style.display='none';
      loveEl.innerHTML=
        '<span><small>O’zbekcha</small><b>Men seni yaxshi ko’raman, Nafisa.</b>Sen mening hayotimdagi eng go’zal tuyg’usan. Sen bilan har bir kunim yorug’ va ma’noli bo’lib ketadi. Doim yonimda bo’l, men ham seni hech qachon yolg’iz qoldirmayman.</span>'+
        '<span><small>Русский</small><b>Я тебя люблю, Нафиса.</b>Ты — самое прекрасное чувство в моей жизни. С тобой каждый мой день становится светлее и наполняется смыслом. Будь рядом, а я никогда тебя не оставлю.</span>'+
        '<span><small>English</small><b>I love you, Nafisa.</b>You are the most beautiful feeling in my life. With you, every day of mine becomes brighter and full of meaning. Stay by my side, and I will never leave you alone.</span>';
      var items=loveEl.querySelectorAll('span');
      for(var i=0;i<items.length;i++){(function(el,d){setTimeout(function(){el.className='on'},d)})(items[i],200+i*450);}
      hint.textContent='Bir marta bosing';
      step=2;
    }else if(step===2){
      var a=document.createElement('a');
      a.href='https://www.instagram.com/ahmadbee_1544/';
      a.target='_blank';
      a.rel='noopener noreferrer';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    }
  });
})();
</script>
</body>
</html># nafisa-svg.github.io
