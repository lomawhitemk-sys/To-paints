/* ── HELPERS ─────────────────────────────────────────── */
function nav(p,x={}){
  S.page=p;
  if(x.pid)S.pid=x.pid;
  if(x.cat)S.catF=x.cat;
  if(x.q!==undefined)S.searchQ=x.q;
  if(x.brand!==undefined)S.selBrand=x.brand;
  if(p==='product'){S.sSize=0;S.sColor=0;S.qty=1;}
  // Stop hero rotator when leaving home
  if(typeof _heroTimer!=='undefined'&&_heroTimer){clearInterval(_heroTimer);_heroTimer=null;}
  closeSearch();
  render();
  window.scrollTo({top:0,behavior:'smooth'});
}
function cc(){return S.cart.reduce((s,i)=>s+i.qty,0)}
function cs(){return S.cart.reduce((s,i)=>s+i.price*i.qty,0)}
function ub(){const n=cc();const b=document.getElementById('cbadge');if(b){b.textContent=n;b.style.display=n>0?'flex':'none';}}
function addCart(p){const si=p.sizes[S.sSize];const key=p.id+'_'+S.sSize;const ex=S.cart.find(i=>i.key===key);if(ex)ex.qty+=S.qty;else S.cart.push({key,id:p.id,name:p.name,brand:p.brand,price:si.p,size:si.l,qty:S.qty,img:p.img});ub();}
function remCart(k){S.cart=S.cart.filter(i=>i.k!==k);S.cart=S.cart.filter(i=>i.key!==k);ub();renderCart();}
function updQty(k,d){const i=S.cart.find(x=>x.key===k);if(i){i.qty+=d;if(i.qty<=0)S.cart=S.cart.filter(x=>x.key!==k);}ub();renderCart();}
function st(r){return'★'.repeat(Math.round(r))+'☆'.repeat(5-Math.round(r))}

/* ── LOGO SVG ────────────────────────────────────────── */
const LOGO_SVG=`<img src="data:image/png;base64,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" alt="To-Paints Logo" class="logo-svg" style="width:46px;height:46px;object-fit:contain;border-radius:50%;filter:drop-shadow(0 2px 8px rgba(244,123,32,.3));transition:transform .3s">`;

/* ── HEADER ──────────────────────────────────────────── */
function hdr(){return`
<div class="topbar"><span>📍 Rama 2, Bangkok &nbsp;|&nbsp; Mon–Sat 8:30–18:00</span><span>📞 083-239-3626 &nbsp;|&nbsp; 💬 LINE: @topaints</span></div>
<header id="mainheader">
  <button class="logo-btn" onclick="nav('home')">${LOGO_SVG}<div class="logo-text-wrap"><div class="logo-name">To-Paints</div><div class="logo-sub">ที่เดียวจบครบทุกสี</div></div></button>
  <div class="search-wrap" style="position:relative">
  <input id="globalSearch" placeholder="Search products, brands, categories..." 
    oninput="handleSearch(this.value)" 
    onkeydown="if(event.key===\'Enter\'){nav(\'search\',{q:this.value})};if(event.key===\'Escape\')closeSearch()"
    autocomplete="off">
  <button class="sb" onclick="nav(\'search\',{q:document.getElementById(\'globalSearch\').value})">🔍</button>
  <div id="searchDropdown" style="display:none;position:absolute;top:calc(100% + 8px);left:0;right:0;background:#fff;border-radius:16px;border:2px solid var(--border2);box-shadow:0 16px 48px rgba(0,0,0,.15);z-index:999;overflow:hidden;max-height:480px;overflow-y:auto"></div>
</div>
  <nav>
    <button class="nb ${S.page==='home'?'active':''}" onclick="nav('home')">Home</button>
    <button class="nb ${S.page==='categories'?'active':''}" onclick="nav('categories')">Products</button>
    <button class="nb ${S.page==='services'?'active':''}" onclick="nav('services')">Services</button>
    <button class="nb ${S.page==='about'?'active':''}" onclick="nav('about')">About</button>
    <button class="nb ${S.page==='contact'?'active':''}" onclick="nav('contact')">Contact</button>
  </nav>
  <button class="cart-btn" onclick="nav('cart')" aria-label="Cart"><span class="cart-ic">🛒</span><span class="cbadge" id="cbadge">0</span></button>
</header>`;}

/* ── FOOTER ──────────────────────────────────────────── */
function ftr(){return`<div class="sdiv"></div><footer>
<div class="fgrid">
  <div>
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px">${`<img src="data:image/png;base64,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" alt="To-Paints Logo" style="width:38px;height:38px;object-fit:contain;border-radius:50%">`}<div><div class="fn">To-Paints</div><div class="ftag">ที่เดียวจบครบทุกสี</div></div></div>
    <div class="fd">Thailand's trusted paint & coatings specialist. Authorized dealer for TOA, JOTUN, CHUGOKU, Nippon, Beger and more. Serving engineers, contractors, and homeowners since 2010.</div>
    <div class="fcerts"><span class="fcert">RoHS</span><span class="fcert">CE</span><span class="fcert">ISO9001</span></div>
  </div>
  <div><div class="fh">Products</div>${['Decorative Paints','Industrial Coatings','Marine Paints','Floor & Epoxy','Wood Finishes','Specialty Coatings'].map(l=>`<button class="fl2" onclick="nav('categories')">${l}</button>`).join('')}</div>
  <div><div class="fh">Company</div><button class="fl2" onclick="nav('about')">About Us</button><button class="fl2" onclick="nav('services')">Our Services</button><button class="fl2" onclick="nav('contact')">Contact</button></div>
  <div><div class="fh">Contact</div><div class="fco">📞<span>083-239-3626</span></div><div class="fco">📞<span>083-239-6466</span></div><div class="fco">💬<span>LINE: @topaints</span></div><div class="fco">✉️<span>topaints@gmail.com</span></div><div class="fco">📍<span>Rama 2, Bangkok</span></div></div>
</div>
<div class="fbot" style="margin-top:28px"><span>© 2025 To-Paints (Tosomboon Group). All rights reserved.</span><span>TOA · JOTUN · CHUGOKU · Nippon · Beger · Dyno · Rust-OLEUM · Kansai</span></div>
</footer>`;}

/* ── PRODUCT CARD ──────────────────────────────────────── */
function pcard(p){
  const cols=p.colors?p.colors.slice(0,5).map(c=>`<div class="dot" style="background:${c.h}" title="${c.n}"></div>`).join(''):'';
  return`<div class="pcard fade-up" onclick="nav('product',{pid:'${p.id}'})">
  <div class="pimg-wrap ${p.imgBg}">
    <img src="${p.img}" alt="${p.name}" loading="lazy">
    ${p.badge?`<div class="pbadge">${p.badge}</div>`:''}
    <div class="pbrand-pill">${p.brand}</div>
    <button class="pwish" onclick="event.stopPropagation()" title="Wishlist">♡</button>
  </div>
  <div class="pbody">
    <div class="psub">${p.sub}</div>
    <div class="pname">${p.name}</div>
    <div class="pstars">${st(p.rating)}<span style="color:var(--muted);font-size:11px;margin-left:5px;font-weight:400">${p.rating} (${p.reviews})</span></div>
    ${cols?`<div class="rdots">${cols}</div>`:''}
    <div class="pprice">฿${p.sizes[0].p.toLocaleString()}<span class="pprice-sub"> / ${p.sizes[0].l}</span></div>
    <button class="btn-buy" onclick="event.stopPropagation();nav('product',{pid:'${p.id}'})">View & Buy →</button>
  </div></div>`;}

/* ── HOME ──────────────────────────────────────────────── */
function renderHome(){
  const feat=PRODUCTS.filter(p=>p.badge);
  document.getElementById('root').innerHTML=hdr()+`<main>
<section class="hero">
  <div class="hero-bg-orbs"><div class="orb orb1"></div><div class="orb orb2"></div><div class="orb orb3"></div></div>
  <div class="hero-inner">
    <div class="fade-up">
      <div class="hero-pill">🏆 Thailand's #1 Paint Distributor — Rama 2</div>
      <h1><span class="hl1">Premium Paints</span><span class="hl2">For Every Surface</span></h1>
      <p>Authorized dealer for TOA, JOTUN, CHUGOKU, Nippon & more. Serving engineers, contractors, shipyards, and homeowners. Expert consultation always free.</p>
      <div class="hero-btns">
        <button class="btn-hero-main" onclick="nav('categories')">Shop All Products →</button>
        <button class="btn-hero-out" onclick="nav('contact')">Get a Free Quote</button>
      </div>
      <div class="hero-stats">
        <div class="hstat"><div class="n">10+</div><div class="l">Years Experience</div></div>
        <div class="hstat"><div class="n">9+</div><div class="l">Top Brands</div></div>
        <div class="hstat"><div class="n">5K+</div><div class="l">Happy Clients</div></div>
        <div class="hstat"><div class="n">77</div><div class="l">Provinces</div></div>
      </div>
    </div>
    <div class="hero-right fade-up-2" style="display:flex;flex-direction:column;align-items:center">
      <div class="hero-float-cards" id="heroFloatCards">
        <div class="hfc hfc1" id="hfc1">🏆 Best Seller<br><span style="font-size:10px;color:rgba(255,255,255,.65)">TOA Super Shield</span></div>
        <div class="hfc hfc2" id="hfc2">⚓ Marine Grade<br><span style="font-size:10px;color:rgba(255,255,255,.65)">CHUGOKU Seaguard</span></div>
        <div class="hfc hfc3" id="hfc3">✅ ISO9001 Certified<br><span style="font-size:10px;color:rgba(255,255,255,.65)">All products</span></div>
      </div>
      <div class="hero-prod-main" id="heroProdCard" onclick="nav('product',{pid:PRODUCTS[_heroIdx].id})" style="cursor:pointer">
        <div style="position:absolute;top:10px;right:10px;background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.25);border-radius:50px;padding:3px 10px;font-size:10px;font-weight:600;color:rgba(255,255,255,.8);backdrop-filter:blur(8px)">Featured</div>
        <img class="hero-prod-img" id="heroProdImg" src="${PRODUCTS[0].img}" alt="TOA Paint" style="transition:opacity .4s,transform .4s">
        <div class="hero-prod-label" id="heroProdLabel" style="transition:opacity .4s">${PRODUCTS[0].name}</div>
        <div class="hero-prod-brand" id="heroProdPrice" style="transition:opacity .4s">Starting ฿${PRODUCTS[0].sizes[0].p.toLocaleString()}</div>
        <div style="margin-top:10px;background:linear-gradient(135deg,var(--orange),var(--orange2));color:#fff;padding:7px 20px;border-radius:50px;font-size:12px;font-weight:700;letter-spacing:.3px;box-shadow:0 4px 14px rgba(244,123,32,.4);transition:transform .2s" id="heroCta">View Product →</div>
      </div>
      <!-- Timer bar outside card, between card and dots -->
      <div id="heroTimerOuter" style="width:220px;margin:10px auto 0;background:rgba(255,255,255,.1);border-radius:50px;height:5px;overflow:hidden;position:relative">
        <div id="heroTimerOuterFill" style="position:absolute;top:0;left:0;height:100%;width:100%;background:linear-gradient(90deg,var(--orange),var(--orange2),#FFD080);border-radius:50px"></div>
      </div>
      <!-- Dots outside card, below timer bar -->
      <div id="heroDots" style="display:flex;gap:6px;justify-content:center;margin-top:10px"></div>
    </div>
  </div>
</section>

<div class="trust-bar">
  <div class="ti">✅ RoHS · CE · ISO9001 Certified</div>
  <div class="ti">🚚 Nationwide Delivery</div>
  <div class="ti">💬 Free Expert Consultation</div>
  <div class="ti">🔒 100% Genuine Products</div>
  <div class="ti">💰 Best Bulk Pricing</div>
</div>

<div class="sec-white"><div class="sec-inner">
  <div style="text-align:center;margin-bottom:28px"><div class="sec-label" style="justify-content:center">Browse by Type</div><div class="sec-title">Product Categories</div><div class="sec-sub">Find exactly what your project needs</div></div>
  <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:14px">
    ${CATS.filter(c=>c.id!=='all').map(c=>`<div class="ccat" onclick="nav('categories',{cat:'${c.id}'})"><div class="ccat-ic">${c.ic}</div><div style="position:relative"><div class="ccat-name">${c.l}</div><div class="ccat-desc">${c.d||'Explore →'}</div></div><div class="ccat-arr">→</div></div>`).join('')}
  </div>
</div></div>

<div class="sdiv"></div>
<div style="padding:64px 28px;background:var(--bg)">
  <div style="max-width:1160px;margin:0 auto">
    <div style="display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:28px">
      <div><div class="sec-label">Recommended</div><div class="sec-title">Featured Products</div></div>
      <button onclick="nav('categories')" style="background:var(--orange-light);border:2px solid var(--border2);color:var(--orange);padding:10px 20px;border-radius:50px;font-size:13px;font-weight:700;cursor:pointer;font-family:Poppins,sans-serif;transition:all .2s" onmouseover="this.style.background='var(--orange)';this.style.color='#fff'" onmouseout="this.style.background='var(--orange-light)';this.style.color='var(--orange)'">View All Products →</button>
    </div>
    <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:16px">${feat.map(p=>pcard(p)).join('')}</div>
  </div>
</div>

<div class="sec-white"><div class="sec-inner" style="text-align:center">
  <div class="sec-label" style="justify-content:center">Authorized Dealer For</div>
  <div class="sec-title" style="margin-bottom:6px">World-Class Brands</div>
  <div class="sec-sub">Genuine products directly from manufacturers</div>
  <div class="brow">${BLIST.map(b=>`<div class="bpill">${b}</div>`).join('')}</div>
</div></div>

<div style="padding:64px 28px;background:var(--bg)">
  <div style="max-width:1160px;margin:0 auto">
    <div style="text-align:center;margin-bottom:32px"><div class="sec-label" style="justify-content:center">Why To-Paints</div><div class="sec-title">Trusted by Professionals</div><div class="sec-sub">Over 10 years serving Thailand's most demanding projects</div></div>
    <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:16px">
      <div class="wcard"><span class="wic">🏆</span><div class="wtitle">Certified Quality</div><div class="wdesc">RoHS, CE & ISO9001 certified. 100% genuine factory goods, never counterfeit.</div></div>
      <div class="wcard"><span class="wic">👷</span><div class="wtitle">Expert Guidance</div><div class="wdesc">Free technical consultation on product selection, application, and surface prep.</div></div>
      <div class="wcard"><span class="wic">🚢</span><div class="wtitle">All Sectors</div><div class="wdesc">From home walls to ship hulls and power plants. Residential, commercial, industrial.</div></div>
      <div class="wcard"><span class="wic">💎</span><div class="wtitle">Best Value</div><div class="wdesc">Competitive retail & bulk pricing. Special rates for contractors & developers.</div></div>
    </div>
  </div>
</div>

<div class="cta-wrap">
  <h2>Ready to Start Your Project?</h2>
  <p>Tell us your surface, area size, and environment — our specialists will recommend the exact right product and give you the best price.</p>
  <div class="cta-btns">
    <button class="btn-hero-main" onclick="nav('contact')">Request a Free Quote →</button>
    <button class="btn-hero-out" onclick="nav('contact')">💬 Chat on LINE</button>
  </div>
</div>
</main>`+ftr();ub();addScrollEffect();
}


/* ── HERO PRODUCT ROTATOR ────────────────────────────── */
let _heroIdx = 0;
let _heroTimer = null;
// Fisher-Yates shuffle utility
function shuffleArray(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// Pick exactly 1 random product per brand (9 brands → 9 dots)
// Order of brands is also randomised. New picks on every page load / refresh.
(function buildHeroProducts() {
  const brandOrder = shuffleArray(BLIST);  // random brand order each time
  const picked = brandOrder.map(brand => {
    const brandProds = PRODUCTS.filter(p => p.brand === brand);
    return brandProds[Math.floor(Math.random() * brandProds.length)];
  });
  window._HERO_PRODUCTS = picked;
})();
const HERO_PRODUCTS = window._HERO_PRODUCTS;

const HERO_FLOAT_CONTENT = [
  {ic:'🏆', label:'Best Seller', sub:'TOA Super Shield'},
  {ic:'⚓', label:'Marine Grade', sub:'CHUGOKU Seaguard'},
  {ic:'✅', label:'ISO9001 Certified', sub:'All products'},
  {ic:'🏭', label:'Industrial Grade', sub:'JOTUN Hardtop XP'},
  {ic:'🎨', label:'Designer Pick', sub:'Modern Master'},
  {ic:'🔲', label:'Pro Epoxy', sub:'Dyno Floor Coat'},
  {ic:'🌿', label:'Eco Friendly', sub:'Beger Shield'},
  {ic:'🪵', label:'Wood Expert', sub:'Kansai Stain'},
  {ic:'🛡️', label:'Rust Protection', sub:'Rust-OLEUM'},
];

let _heroPaused = false;
let _heroPauseTimer = null;
const HERO_DURATION = 10000;   // normal interval ms
const HERO_PAUSE_AFTER_CLICK = 15000; // pause ms after manual dot click

function initHeroRotator() {
  const card = document.getElementById('heroProdCard');
  const dots = document.getElementById('heroDots');
  if (!card || !dots) return;

  // Build dot strip
  dots.innerHTML = HERO_PRODUCTS.map((_, i) =>
    `<div class="hdot${i===0?' active':''}" id="hdot${i}"
       style="--dot-dur:${HERO_DURATION}ms"
       onclick="event.stopPropagation();userPickedProduct(${i})">
       <div class="hdot-fill" id="hdotfill${i}"></div>
     </div>`
  ).join('');

  // Add pause badge to card
  if (!card.querySelector('.hero-paused-badge')) {
    const badge = document.createElement('div');
    badge.className = 'hero-paused-badge';
    badge.textContent = '⏸ Paused';
    badge.title = 'Click to resume';
    badge.addEventListener('mouseenter', () => { badge.textContent = '▶ Resume'; });
    badge.addEventListener('mouseleave', () => { badge.textContent = '⏸ Paused'; });
    badge.addEventListener('click', (e) => {
      e.stopPropagation();
      heroUnpause();
    });
    card.appendChild(badge);
  }

  startHeroTimer();
}

function kickOuterTimerBar(paused) {
  const fill = document.getElementById('heroTimerOuterFill');
  if (!fill) return;
  if (paused) {
    // freeze at current position
    const outer = document.getElementById('heroTimerOuter');
    if (outer) {
      const w = window.getComputedStyle(fill).width;
      const pw = outer.offsetWidth;
      const pct = pw > 0 ? (parseFloat(w) / pw * 100).toFixed(1) + '%' : '100%';
      fill.style.transition = 'none';
      fill.style.width = pct;
    }
  } else {
    fill.style.transition = 'none';
    fill.style.width = '100%';
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        fill.style.transition = 'width ' + HERO_DURATION + 'ms linear';
        fill.style.width = '0%';
      });
    });
  }
}

function startHeroTimer() {
  if (_heroTimer) clearInterval(_heroTimer);
  _heroTimer = setInterval(() => {
    if (!_heroPaused) {
      setHeroProduct((_heroIdx + 1) % HERO_PRODUCTS.length, false);
    }
  }, HERO_DURATION);
}

function userPickedProduct(idx) {
  // Pause auto-rotation for 15s after manual selection
  _heroPaused = true;
  const card = document.getElementById('heroProdCard');
  if (card) card.classList.add('hero-paused');

  // Pause the active dot fill animation
  pauseDotAnimation();

  if (_heroPauseTimer) clearTimeout(_heroPauseTimer);
  _heroPauseTimer = setTimeout(() => {
    _heroPaused = false;
    if (card) card.classList.remove('hero-paused');
    // Resume from next product after the pause
    startHeroTimer();
  }, HERO_PAUSE_AFTER_CLICK);

  setHeroProduct(idx, false);
}

function heroUnpause() {
  if (!_heroPaused) return;
  _heroPaused = false;

  // Clear the 15s pause timer
  if (_heroPauseTimer) { clearTimeout(_heroPauseTimer); _heroPauseTimer = null; }

  // Hide the paused badge
  const card = document.getElementById('heroProdCard');
  if (card) card.classList.remove('hero-paused');

  // Resume the active dot fill
  HERO_PRODUCTS.forEach((_, i) => {
    const fill = document.getElementById('hdotfill' + i);
    const dot  = document.getElementById('hdot' + i);
    if (fill && dot && dot.classList.contains('active')) {
      // Get how much time is left proportionally from current fill width
      const currentPct = parseFloat(fill.style.width) || 0;
      const remaining  = HERO_DURATION * (1 - currentPct / 100);
      fill.style.animation = 'none';
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          dot.style.setProperty('--dot-dur', remaining + 'ms');
          fill.style.animation = 'dotDrain ' + remaining + 'ms linear forwards';
        });
      });
    }
  });

  // Resume outer timer bar from where it was frozen
  const outerFill = document.getElementById('heroTimerOuterFill');
  if (outerFill) {
    const outer = document.getElementById('heroTimerOuter');
    const currentPct = parseFloat(outerFill.style.width) || 100;
    const remaining  = HERO_DURATION * (currentPct / 100);
    outerFill.style.transition = 'none';
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        outerFill.style.transition = 'width ' + remaining + 'ms linear';
        outerFill.style.width = '0%';
      });
    });
  }

  // Restart the auto-advance timer from remaining time
  if (_heroTimer) clearInterval(_heroTimer);
  const outerFill2 = document.getElementById('heroTimerOuterFill');
  const pct = outerFill2 ? parseFloat(outerFill2.style.width) || 100 : 100;
  const remaining = HERO_DURATION * (pct / 100);
  setTimeout(() => {
    if (!_heroPaused) {
      setHeroProduct((_heroIdx + 1) % HERO_PRODUCTS.length, false);
      startHeroTimer();
    }
  }, remaining);
}

function pauseDotAnimation() {
  HERO_PRODUCTS.forEach((_, i) => {
    const fill = document.getElementById('hdotfill' + i);
    const dot  = document.getElementById('hdot' + i);
    if (fill && dot && dot.classList.contains('active')) {
      const computed = window.getComputedStyle(fill).width;
      const parentW  = dot.offsetWidth;
      const pct = parentW > 0 ? (parseFloat(computed) / parentW * 100).toFixed(1) + '%' : '0%';
      fill.style.animation = 'none';
      fill.style.width = pct;
    }
  });
  // Also freeze the outer timer bar
  kickOuterTimerBar(true);
}

function setHeroProduct(idx, skipAnim) {
  const img   = document.getElementById('heroProdImg');
  const label = document.getElementById('heroProdLabel');
  const price = document.getElementById('heroProdPrice');
  const card  = document.getElementById('heroProdCard');
  const hfc1  = document.getElementById('hfc1');
  const hfc2  = document.getElementById('hfc2');
  const hfc3  = document.getElementById('hfc3');
  if (!img || !label || !price) return;

  const p = HERO_PRODUCTS[idx];
  _heroIdx = idx;

  // Fade out content
  img.style.opacity   = '0';
  img.style.transform = 'scale(0.88) translateY(8px)';
  label.style.opacity = '0';
  price.style.opacity = '0';

  setTimeout(() => {
    img.src  = p.img;
    img.alt  = p.name;
    label.textContent = p.name;
    price.textContent = 'Starting \u0E3F' + p.sizes[0].p.toLocaleString();

    // Card click → product page
    if (card) card.onclick = () => nav('product', {pid: p.id});

    // Float chips
    const fc = HERO_FLOAT_CONTENT;
    const fi = (idx * 3) % fc.length;
    [hfc1,hfc2,hfc3].forEach((el,k) => {
      if (!el) return;
      const item = fc[(fi+k)%fc.length];
      el.innerHTML = item.ic + ' ' + item.label +
        '<br><span style="font-size:10px;color:rgba(255,255,255,.65)">' + item.sub + '</span>';
    });

    // Fade in
    setTimeout(() => {
      img.style.opacity   = '1';
      img.style.transform = 'scale(1) translateY(0)';
      label.style.opacity = '1';
      price.style.opacity = '1';
    }, 60);

    // ── Update dot strip ──────────────────────────────
    HERO_PRODUCTS.forEach((_, i) => {
      const dot  = document.getElementById('hdot'     + i);
      const fill = document.getElementById('hdotfill' + i);
      if (!dot || !fill) return;

      if (i === idx) {
        dot.classList.add('active');
        // Restart fill animation only if NOT paused
        fill.style.animation = 'none';
        fill.style.width = '0%';
        if (!_heroPaused) {
          requestAnimationFrame(() => {
            requestAnimationFrame(() => {
              fill.style.animation = '';
              dot.style.setProperty('--dot-dur', HERO_DURATION + 'ms');
            });
          });
        }
      } else {
        dot.classList.remove('active');
        fill.style.animation = 'none';
        fill.style.width = '0%';
      }
    });

    // ── Reset outer timer bar ──
    if (!_heroPaused) kickOuterTimerBar(false);
  }, 380);
}

// Progress ring CSS for timer countdown
function addHeroProgressStyle() {
  if (document.getElementById('heroTimerStyle')) return;
  const style = document.createElement('style');
  style.id = 'heroTimerStyle';
  style.textContent = `
    #heroProdCard { position: relative; overflow: hidden; }
    #heroProdCard:hover #heroCta { transform: translateY(-2px) scale(1.04); }

    /* ── OUTER TIMER BAR (between card and dots) ── */
    /* Handled inline on #heroTimerOuter — no extra CSS needed */

    /* ── DOT STRIP BELOW CARD ── */
    #heroDots {
      display: flex;
      gap: 6px;
      justify-content: center;
      margin-top: 14px;
    }
    .hdot {
      height: 8px;
      border-radius: 50px;
      background: rgba(255,255,255,.22);
      cursor: pointer;
      transition: all .4s cubic-bezier(.4,0,.2,1);
      flex-shrink: 0;
      position: relative;
      overflow: hidden;
    }
    .hdot.active {
      background: rgba(255,255,255,.22);
      width: 28px !important;
    }
    .hdot:not(.active) { width: 8px; }
    /* inner fill that drains left→right for active dot */
    .hdot-fill {
      position: absolute;
      top: 0; left: 0;
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--orange), var(--orange2));
      border-radius: 50px;
      transition: none;
    }
    .hdot.active .hdot-fill {
      animation: dotDrain var(--dot-dur, 10s) linear forwards;
    }
    .hdot.active.paused .hdot-fill {
      animation-play-state: paused;
    }
    @keyframes dotDrain {
      from { width: 0% }
      to   { width: 100% }
    }

    #heroProdImg   { transition: opacity .38s ease, transform .38s ease !important; }
    #heroProdLabel { transition: opacity .38s ease !important; }
    #heroProdPrice { transition: opacity .38s ease !important; }

    /* pause indicator — clickable to unpause */
    .hero-paused-badge {
      position: absolute;
      top: 10px; left: 10px;
      background: rgba(0,0,0,.55);
      border: 1px solid rgba(255,255,255,.25);
      color: #fff;
      font-size: 10px;
      font-weight: 700;
      padding: 4px 11px;
      border-radius: 50px;
      backdrop-filter: blur(8px);
      opacity: 0;
      transition: opacity .3s, background .2s, transform .15s;
      pointer-events: none;
      cursor: pointer;
      z-index: 10;
      user-select: none;
    }
    #heroProdCard.hero-paused .hero-paused-badge {
      opacity: 1;
      pointer-events: all;
    }
    .hero-paused-badge:hover {
      background: var(--orange) !important;
      transform: scale(1.06);
    }
    .hero-paused-badge:active {
      transform: scale(0.96);
    }
  `;
  document.head.appendChild(style);
}

function addScrollEffect(){
  const h=document.getElementById('mainheader');
  window.onscroll=()=>{if(h)h.classList.toggle('scrolled',window.scrollY>40)};
  document.addEventListener('click',function(e){
    const wrap=document.querySelector('.search-wrap');
    if(wrap&&!wrap.contains(e.target))closeSearch();
  },{once:true});
  // init hero rotator only on home page
  if(S.page==='home'){
    addHeroProgressStyle();
    // Inject curved timer bar
    // Timer bar is now the outer #heroTimerOuter strip (already in HTML template)
    initHeroRotator();
    // Kick off outer timer bar + first dot fill
    requestAnimationFrame(()=>{
      requestAnimationFrame(()=>{
        kickOuterTimerBar();
        const firstFill=document.getElementById('hdotfill0');
        if(firstFill){
          firstFill.style.animation='none';
          firstFill.style.width='0%';
          requestAnimationFrame(()=>{
            requestAnimationFrame(()=>{
              firstFill.style.animation='';
              const firstDot=document.getElementById('hdot0');
              if(firstDot)firstDot.style.setProperty('--dot-dur',HERO_DURATION+'ms');
            });
          });
        }
      });
    });
  }
}

/* ── CATEGORIES ──────────────────────────────────────── */
function renderCategories(){
  let prods=[...PRODUCTS];
  if(S.catF!=='all')prods=prods.filter(p=>p.cat===S.catF);
  if(S.brandF!=='All Brands')prods=prods.filter(p=>p.brand===S.brandF);
  if(S.sort==='price-asc')prods.sort((a,b)=>a.sizes[0].p-b.sizes[0].p);
  else if(S.sort==='price-desc')prods.sort((a,b)=>b.sizes[0].p-a.sizes[0].p);
  else if(S.sort==='rating')prods.sort((a,b)=>b.rating-a.rating);
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="cphero">
  <div class="cphero-inner">
    <div style="font-size:12px;color:rgba(255,255,255,.45);margin-bottom:8px;font-weight:500"><span style="cursor:pointer;color:var(--orange2)" onclick="nav('home')">Home</span> / Products</div>
    <h1 style="font-size:28px;font-weight:900;color:#fff;margin-bottom:12px;letter-spacing:-.5px">All Products</h1>
    <div style="position:relative;max-width:480px">
      <input placeholder="Search products, brands..." style="width:100%;padding:12px 48px 12px 18px;background:rgba(255,255,255,.1);border:2px solid rgba(255,255,255,.2);color:#fff;border-radius:50px;font-size:13px;outline:none;font-family:Poppins,sans-serif" oninput>
      <span style="position:absolute;right:16px;top:50%;transform:translateY(-50%);font-size:15px">🔍</span>
    </div>
  </div>
</div>
<div class="cpwrap">
  <aside class="sidebar">
    <div class="fbox"><div class="flabel">Category</div>${CATS.map(c=>`<button class="fbtn ${S.catF===c.id?'on':''}" onclick="S.catF='${c.id}';renderCategories()">${c.ic} ${c.l}</button>`).join('')}</div>
    <div class="fbox"><div class="flabel">Brand</div>${BRANDS.map(b=>`<button class="fbtn ${S.brandF===b?'on':''}" onclick="S.brandF='${b}';renderCategories()">${b}</button>`).join('')}</div>
  </aside>
  <div class="parea">
    <div class="sbar">
      <span style="font-size:13px;color:var(--muted);font-weight:600">${prods.length} products found</span>
      <select onchange="S.sort=this.value;renderCategories()">
        <option value="popular" ${S.sort==='popular'?'selected':''}>Most Popular</option>
        <option value="rating" ${S.sort==='rating'?'selected':''}>Highest Rated</option>
        <option value="price-asc" ${S.sort==='price-asc'?'selected':''}>Price: Low → High</option>
        <option value="price-desc" ${S.sort==='price-desc'?'selected':''}>Price: High → Low</option>
      </select>
    </div>
    ${prods.length===0?'<div style="text-align:center;padding:64px;color:var(--muted)"><div style="font-size:56px;margin-bottom:16px">🔍</div><div style="font-size:20px;font-weight:700;margin-bottom:8px">No products found</div><div>Try adjusting your filters</div></div>':`<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:16px">${prods.map(p=>pcard(p)).join('')}</div>`}
  </div>
</div>
</main>`+ftr();ub();addScrollEffect();
}

/* ── PRODUCT DETAIL ──────────────────────────────────── */
function ftab(p){return`<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">${p.features.map(f=>`<div class="fitem"><span class="fck">✓</span>${f}</div>`).join('')}</div>`}
function atab(p){return`<div style="display:flex;flex-wrap:wrap;gap:10px">${p.apps.map(a=>`<span class="atag">${a}</span>`).join('')}</div>`}
function stab(p){return`<table style="width:100%;font-size:13px;border-collapse:collapse">${[['Brand',p.brand],['Category',p.sub],['Certifications',p.certs.join(', ')],['Sizes',p.sizes.map(s=>s.l).join(', ')],['In Stock','Yes — Ready to ship'],['Delivery','Nationwide Thailand']].map(([k,v])=>`<tr style="border-bottom:2px solid var(--border2)"><td style="padding:12px 14px;font-weight:700;color:var(--muted);width:38%;font-size:12px;text-transform:uppercase;letter-spacing:.05em">${k}</td><td style="padding:12px 14px;font-weight:600;color:var(--dark)">${v}</td></tr>`).join('')}</table>`}
function swTab(t,pid){
  const p=PRODUCTS.find(x=>x.id===pid);
  document.querySelectorAll('.tbtn2').forEach((b,i)=>b.classList.toggle('on',['features','applications','specs'][i]===t));
  document.getElementById('tbc').innerHTML=t==='features'?ftab(p):t==='applications'?atab(p):stab(p);
}
function updProd(){
  document.querySelectorAll('.sbtn').forEach((b,i)=>b.classList.toggle('on',i===S.sSize));
  document.getElementById('qdsp').textContent=S.qty;
  const p=PRODUCTS.find(x=>x.id===S.pid);
  const sz=p.sizes[S.sSize];
  document.getElementById('bprice').innerHTML=`฿${(sz.p*S.qty).toLocaleString()}<span> / ${sz.l}</span>`;
}

function renderProduct(){
  const p=PRODUCTS.find(x=>x.id===S.pid)||PRODUCTS[0];
  const s=p.sizes[S.sSize];
  const rel=PRODUCTS.filter(x=>x.id!==p.id&&(x.cat===p.cat||x.brand===p.brand)).slice(0,3);
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="bc"><span onclick="nav('home')">Home</span> / <span onclick="nav('categories')">Products</span> / ${p.name}</div>
<div class="ppwrap">
  <div class="pbig-wrap">
    <div class="pbig">
      ${p.badge?`<div class="pbig-badge">${p.badge}</div>`:''}
      <img src="${p.img}" alt="${p.name}" style="width:200px;height:260px;object-fit:contain;filter:drop-shadow(0 16px 40px rgba(0,0,0,.2));animation:float 5s ease-in-out infinite">
    </div>
    <div class="pbig-certs">${p.certs.map(c=>`<span class="cert">${c} ✓</span>`).join('')}</div>
  </div>
  <div>
    <div class="dtags">
      <span class="dtag dtag-org">${p.brand}</span>
      <span class="dtag dtag-blu">${p.sub}</span>
      ${p.badge?`<span class="dtag dtag-grn">${p.badge}</span>`:''}
    </div>
    <div class="dh1">${p.name}</div>
    <div class="dth">${p.th}</div>
    <div style="margin-bottom:14px">${'★'.repeat(Math.round(p.rating))}<span style="font-size:12px;color:var(--muted);margin-left:6px;font-weight:400">${p.rating} (${p.reviews} reviews)</span></div>
    <p style="font-size:14px;color:var(--muted);line-height:1.85;margin-bottom:20px;font-weight:400">${p.desc}</p>

    ${p.colors&&p.colors.length?`<div style="margin-bottom:20px">
      <div style="font-size:12px;font-weight:700;margin-bottom:10px;text-transform:uppercase;letter-spacing:.05em;color:var(--muted)">Color: <span style="color:var(--dark);text-transform:none;letter-spacing:0" id="clbl">${p.colors[S.sColor].n}</span></div>
      <div class="color-row">${p.colors.map((c,i)=>`<button class="cbtn ${S.sColor===i?'on':''}" style="background:${c.h}" title="${c.n}" onclick="S.sColor=${i};document.getElementById('clbl').textContent='${c.n}';document.querySelectorAll('.cbtn').forEach((b,j)=>b.classList.toggle('on',j===${i}))"></button>`).join('')}</div>
    </div>`:''}

    <div style="margin-bottom:20px">
      <div style="font-size:12px;font-weight:700;margin-bottom:10px;text-transform:uppercase;letter-spacing:.05em;color:var(--muted)">Size</div>
      <div class="size-row">${p.sizes.map((sz,i)=>`<button class="sbtn ${S.sSize===i?'on':''}" onclick="S.sSize=${i};updProd()">${sz.l}<span class="sp">฿${sz.p.toLocaleString()}</span></button>`).join('')}</div>
    </div>

    <div class="big-price" id="bprice">฿${(s.p*S.qty).toLocaleString()}<span> / ${s.l}</span></div>

    <div class="qrow" style="margin:16px 0">
      <div class="qctrl"><button onclick="if(S.qty>1)S.qty--;updProd()">−</button><span id="qdsp">${S.qty}</span><button onclick="S.qty++;updProd()">+</button></div>
      <button class="acbtn" id="acb" onclick="addCart(PRODUCTS.find(x=>x.id==='${p.id}'));const b=document.getElementById('acb');b.textContent='✓ Added to Cart!';b.classList.add('done');setTimeout(()=>{b.textContent='Add to Cart →';b.classList.remove('done')},2200)">Add to Cart →</button>
    </div>
    <button class="quote-btn" onclick="nav('contact')">💬 Request Bulk Quote / Invoice</button>
    <div class="quick-info"><span>🚚 Nationwide delivery</span><span>✅ 100% Genuine</span><span>📞 Expert support</span></div>
  </div>
</div>

<div class="tab-container">
  <div class="tbnav2" id="tbnav">
    <button class="tbtn2 on" onclick="swTab('features','${p.id}')">Key Features</button>
    <button class="tbtn2" onclick="swTab('applications','${p.id}')">Applications</button>
    <button class="tbtn2" onclick="swTab('specs','${p.id}')">Specifications</button>
  </div>
  <div class="tab-content" id="tbc">${ftab(p)}</div>
</div>

${rel.length?`<div style="padding:0 28px 40px;max-width:1160px;margin:0 auto">
  <div class="sec-label" style="margin-bottom:8px">You May Also Like</div>
  <div class="sec-title" style="margin-bottom:20px">Related Products</div>
  <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:16px">${rel.map(p=>pcard(p)).join('')}</div>
</div>`:''}
</main>`+ftr();ub();addScrollEffect();
}

/* ── CART ──────────────────────────────────────────────── */
function renderCart(){
  const ship=cs()>3000?0:150;
  const total=cs()+ship;
  document.getElementById('root').innerHTML=hdr()+`<main>
${S.cart.length===0?`<div class="ecart">
  <div style="font-size:80px;margin-bottom:18px;animation:bounce 2s infinite">🛒</div>
  <div style="font-size:26px;font-weight:900;color:var(--dark);letter-spacing:-.5px">Your cart is empty</div>
  <div style="font-size:14px;color:var(--muted);margin-top:6px;font-weight:400">Explore our products and find the perfect paint for your project.</div>
  <button class="btn-hero-main" style="margin-top:20px" onclick="nav('categories')">Browse Products →</button>
</div>`:`<div class="cwrap">
  <div>
    <div style="font-size:24px;font-weight:900;color:var(--dark);margin-bottom:20px;letter-spacing:-.3px">Shopping Cart <span style="font-size:16px;font-weight:400;color:var(--muted)">(${S.cart.length} items)</span></div>
    ${S.cart.map(item=>`<div class="citem">
      <div class="cimg"><img src="${item.img}" alt="${item.name}" style="width:58px;height:58px;object-fit:contain"></div>
      <div style="flex:1"><div class="cbrand">${item.brand}</div><div class="cname">${item.name}</div><div class="cmeta">Size: ${item.size}</div></div>
      <div class="qctrl2"><button onclick="updQty('${item.key}',-1)">−</button><span>${item.qty}</span><button onclick="updQty('${item.key}',1)">+</button></div>
      <div class="ctot">฿${(item.price*item.qty).toLocaleString()}<div style="font-size:11px;font-weight:400;color:var(--muted)">฿${item.price.toLocaleString()} each</div></div>
      <button class="xbtn" onclick="remCart('${item.key}')">✕</button>
    </div>`).join('')}
  </div>
  <div class="osum">
    <div style="font-size:18px;font-weight:800;color:var(--dark);margin-bottom:18px">Order Summary</div>
    <div class="osrow"><span>Subtotal</span><span>฿${cs().toLocaleString()}</span></div>
    <div class="osrow"><span>Shipping</span><span style="color:${ship===0?'var(--green)':'inherit'};font-weight:${ship===0?'700':'400'}">${ship===0?'Free 🎉':'฿'+ship}</span></div>
    ${ship>0?`<div style="font-size:12px;color:var(--green);margin-bottom:10px;font-weight:600;background:var(--green-light);padding:8px 12px;border-radius:8px">🚚 Free shipping on orders over ฿3,000</div>`:''}
    <div class="ostot"><span>Total</span><span>฿${total.toLocaleString()}</span></div>
    <button class="cobtn">Proceed to Checkout →</button>
    <button class="inv-btn" onclick="nav('contact')">💬 Request Invoice / Bulk Quote</button>
    <div style="margin-top:16px;padding:12px;background:var(--orange-light);border-radius:12px;font-size:11px;color:var(--muted);line-height:1.7;border:1px solid rgba(244,123,32,.15)">🔒 Secure checkout &nbsp;·&nbsp; 📞 083-239-3626 &nbsp;·&nbsp; ✅ Genuine certified products</div>
  </div>
</div>`}
</main>`+ftr();ub();addScrollEffect();
}

/* ── ABOUT ──────────────────────────────────────────── */
function renderAbout(){
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="phero"><h1>About To-Paints</h1><p>Thailand's trusted paint specialist — ที่เดียวจบครบทุกสี</p></div>
<div class="abody">
  <div class="fade-up">
    <div class="sec-label">Who We Are</div>
    <div style="font-size:26px;font-weight:800;color:var(--dark);margin-bottom:16px;line-height:1.25;letter-spacing:-.3px">Your Complete<br>Paint Solution</div>
    <p style="font-size:14px;color:var(--muted);line-height:1.9;margin-bottom:12px;font-weight:400">To-Paints is part of Tosomboon Group, an authorized dealer and distributor of premium paint brands in Thailand. Based in Rama 2, Bangkok, we serve thousands of customers — from homeowners and interior designers to engineers, ship builders, and large-scale industrial contractors.</p>
    <p style="font-size:14px;color:var(--muted);line-height:1.9;margin-bottom:24px;font-weight:400">Our promise: <strong style="color:var(--dark)">โตไปด้วยกัน ง่าย สบาย คุ้ม</strong> — grow together, easy, comfortable, value for money.</p>
    <button class="btn-hero-main" onclick="nav('contact')">Contact Our Team</button>
  </div>
  <div class="sgrid fade-up-2">
    <div class="scard"><div style="font-size:36px;margin-bottom:8px">🏆</div><div class="sn">10+</div><div class="sl">Years in Business</div></div>
    <div class="scard"><div style="font-size:36px;margin-bottom:8px">🎨</div><div class="sn">9+</div><div class="sl">Authorized Brands</div></div>
    <div class="scard"><div style="font-size:36px;margin-bottom:8px">👥</div><div class="sn">5,000+</div><div class="sl">Happy Customers</div></div>
    <div class="scard"><div style="font-size:36px;margin-bottom:8px">🚚</div><div class="sn">77</div><div class="sl">Provinces Delivered</div></div>
  </div>
</div>
<div class="csec">
  <div style="font-size:22px;font-weight:800;margin-bottom:8px">Quality Certifications</div>
  <div style="font-size:14px;color:rgba(255,255,255,.6);font-weight:300">All products certified to international standards</div>
  <div class="cgrid">
    <div class="ci"><div style="font-size:36px">🌿</div><div class="cib">RoHS</div><div class="cid">Restriction of Hazardous Substances</div></div>
    <div class="ci"><div style="font-size:36px">🇪🇺</div><div class="cib">CE</div><div class="cid">European Conformity Standard</div></div>
    <div class="ci"><div style="font-size:36px">✅</div><div class="cib">ISO9001</div><div class="cid">Quality Management System</div></div>
    <div class="ci"><div style="font-size:36px">🇹🇭</div><div class="cib">TIS</div><div class="cid">Thai Industrial Standard</div></div>
  </div>
</div>
<div class="vgrid">
  <div class="vcard"><div class="vic">💎</div><div class="vt">Genuine Quality</div><div class="vd">Every product 100% authentic, factory-certified, and legally imported. Never counterfeit.</div></div>
  <div class="vcard"><div class="vic">🤝</div><div class="vt">Customer First</div><div class="vd">From single cans to bulk industrial orders — every customer gets expert care and fair pricing.</div></div>
  <div class="vcard"><div class="vic">🔬</div><div class="vt">Expert Knowledge</div><div class="vd">Deep expertise across decorative, industrial, and marine coatings. Free consultation always.</div></div>
</div>
<div style="padding:0 28px 48px;max-width:1160px;margin:0 auto;text-align:center">
  <div style="background:#fff;border-radius:20px;border:2px solid var(--border2);padding:36px">
    <div class="sec-label" style="justify-content:center;margin-bottom:8px">Authorized Dealer</div>
    <div class="sec-title" style="margin-bottom:20px">World-Class Brands</div>
    <div class="brow">${BLIST.map(b=>`<div class="bpill">${b}</div>`).join('')}</div>
    <div style="margin-top:28px;display:flex;gap:14px;justify-content:center;flex-wrap:wrap">
      <button class="btn-hero-main" onclick="nav('categories')">Browse Products →</button>
      <button class="quote-btn" style="width:auto;padding:12px 24px;margin:0" onclick="nav('contact')">Contact Us</button>
    </div>
  </div>
</div>
</main>`+ftr();ub();addScrollEffect();
}

/* ── CONTACT ──────────────────────────────────────────── */
function renderContact(){
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="phero"><h1>Contact Us</h1><p>Get expert advice, request a quote, or place a bulk order</p></div>
<div class="conwrap">
  <div>
    <div style="font-size:22px;font-weight:800;color:var(--dark);margin-bottom:20px;letter-spacing:-.3px">Get in Touch</div>
    ${[['📞','Phone','083-239-3626','083-239-6466'],['💬','LINE','@topaints','Mon–Sat 8:30–18:00'],['✉️','Email','topaints@gmail.com',''],['📍','Location','Rama 2 Area, Bangkok','Mon–Sat 8:30–18:00']].map(([ic,t,...lines])=>`<div class="cocard"><div class="cotic">${ic}</div><div><div class="cotit">${t}</div>${lines.filter(Boolean).map(l=>`<div class="coline">${l}</div>`).join('')}</div></div>`).join('')}
    <div style="background:linear-gradient(135deg,var(--dark),#3D2200);border-radius:16px;padding:20px;color:#fff;margin-top:4px">
      <div style="font-weight:700;font-size:15px;margin-bottom:8px">🏭 Industrial & Project Clients</div>
      <div style="font-size:13px;color:rgba(255,255,255,.78);line-height:1.8;font-weight:300">For power plants, shipyards, and large construction projects — our industrial team provides site visits, technical datasheets, and competitive bulk pricing for JOTUN, CHUGOKU, and Rust-OLEUM systems.</div>
    </div>
  </div>
  <div class="fcard" id="fc">
    <h2>Send a Message</h2>
    <div class="fg"><label class="fl">Full Name *</label><input id="fn" placeholder="Your full name"></div>
    <div class="f2">
      <div class="fg"><label class="fl">Email *</label><input id="fe" type="email" placeholder="your@email.com"></div>
      <div class="fg"><label class="fl">Phone</label><input id="fp" placeholder="0xx-xxx-xxxx"></div>
    </div>
    <div class="fg"><label class="fl">Inquiry Type</label><select id="ft"><option>General Inquiry</option><option>Request a Quote</option><option>Bulk / Wholesale Order</option><option>Industrial / Project Inquiry</option><option>Technical Consultation</option></select></div>
    <div class="fg"><label class="fl">Message *</label><textarea id="fm" rows="4" placeholder="Describe your project, surface type, area size, or questions..."></textarea></div>
    <button class="btn-hero-main" style="width:100%;padding:14px;font-size:15px;border-radius:14px" onclick="subForm()">Send Message →</button>
  </div>
</div>
</main>`+ftr();ub();addScrollEffect();
}
function subForm(){
  const n=document.getElementById('fn').value;
  if(!n){alert('Please enter your name.');return;}
  document.getElementById('fc').innerHTML=`<div class="succ"><div class="sic">✅</div><div style="font-size:24px;font-weight:900;color:var(--green);margin-bottom:10px;letter-spacing:-.3px">Message Sent!</div><p style="font-size:14px;color:var(--muted);line-height:1.85;font-weight:400">Thank you for contacting To-Paints.<br>Our team will reply within 1 business hour.<br><br>For urgent matters, call <strong style="color:var(--dark)">083-239-3626</strong>.</p><button class="btn-hero-main" style="margin-top:20px" onclick="nav('home')">Back to Home</button></div>`;
}

/* ── SERVICES ──────────────────────────────────────────── */
function renderServices(){
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="phero"><h1>Our Services</h1><p>More than just selling paint — full-service support from start to finish</p></div>
<div class="sgr">
  ${[
    {ic:'🎨',t:'Paint Supply & Distribution',d:'Authorized dealer for TOA, JOTUN, CHUGOKU, Nippon, Beger, Dyno, Rust-OLEUM, Kansai, and Modern Master. Retail, wholesale, and project supply.',fs:['All major brands in stock','Nationwide delivery','Competitive bulk pricing','Custom color mixing']},
    {ic:'🖌️',t:'Professional Painting Service',d:'Skilled painting contractors for residential, commercial, and industrial projects. Surface prep, priming, and finishing to the highest standard.',fs:['Interior & exterior painting','Industrial steel coating','Floor epoxy application','Hifloor industrial flooring']},
    {ic:'🔬',t:'Technical Consultation',d:'Free expert advice on product selection, surface preparation, application methods, and ongoing maintenance — for any scale of project.',fs:['Site assessment visits','Product recommendation','Application guidance','Troubleshooting support']},
    {ic:'🏗️',t:'Project-Based Contracting',d:'End-to-end service for large-scale projects: power plants, industrial facilities, marine vessels, and real estate developments.',fs:['Full project management','JOTUN & CHUGOKU systems','Marine coatings','Industrial specs & TDS']},
    {ic:'🔲',t:'Epoxy Floor Coating',d:'Professional epoxy floor installation for warehouses, factories, car parks, and food processing plants. Anti-slip options available.',fs:['2-component epoxy systems','Chemical resistant grades','Heavy-traffic rated','Anti-slip options']},
    {ic:'🧱',t:'Tiling Services',d:'Professional tile installation by experienced craftsmen. Residential and commercial including bathrooms, kitchens, and patios.',fs:['Floor & wall tiles','Anti-slip bathroom tiles','Natural stone install','Grouting & finishing']},
  ].map(s=>`<div class="svcard"><div class="svic">${s.ic}</div><div class="svt">${s.t}</div><div class="svd">${s.d}</div><div>${s.fs.map(f=>`<div class="svf"><span class="svck">✓</span>${f}</div>`).join('')}</div></div>`).join('')}
</div>
<div style="padding:0 28px;max-width:1160px;margin:0 auto">
  <div style="text-align:center;margin-bottom:20px"><div class="sec-label" style="justify-content:center">Who We Serve</div><div class="sec-title">Every Customer Type</div></div>
</div>
<div class="wgrid">
  ${[['🏠','Homeowners','Interior, exterior, and wood finishes.'],['👷','Contractors','Bulk pricing, project support, TDS.'],['🏭','Industrial Buyers','Power plants, factories, chemicals.'],['⚓','Marine Industry','Shipyards, boats, offshore operators.'],['🏢','Commercial Property','Hotels, offices, retail, condos.'],['🏗️','Real Estate Devs','Large volume for housing projects.'],['🚢','Port & Logistics','Anti-corrosion for cargo & containers.'],['🔧','Maintenance Teams','Ongoing facility supply agreements.']].map(([ic,t,d])=>`<div class="whos"><div class="whic">${ic}</div><div class="wht">${t}</div><div class="whd">${d}</div></div>`).join('')}
</div>
<div style="max-width:1160px;margin:0 auto;padding:0 28px 48px">
  <div class="cta-wrap" style="border-radius:20px">
    <h2>Ready to Start Your Project?</h2>
    <p>Our team is available 6 days a week to discuss your project and recommend the best coating system.</p>
    <div class="cta-btns"><button class="btn-hero-main" onclick="nav('contact')">Request a Free Quote →</button><button class="btn-hero-out" onclick="nav('categories')">Browse Products</button></div>
  </div>
</div>
</main>`+ftr();ub();addScrollEffect();
}

/* ── RENDER ──────────────────────────────────────────── */

/* ── LIVE SEARCH DROPDOWN ────────────────────────────── */
function handleSearch(q){
  const dd=document.getElementById('searchDropdown');
  if(!dd)return;
  const trimmed=q.trim();
  if(!trimmed){dd.style.display='none';return;}
  const ql=trimmed.toLowerCase();
  const BRAND_INFO2={
    'TOA':{ic:'🎨',color:'#F47B20',desc:"Thailand's leading decorative paint"},
    'JOTUN':{ic:'⚙️',color:'#1A5FA8',desc:'Premium industrial & marine coatings'},
    'CHUGOKU':{ic:'⚓',color:'#2D2D6E',desc:'World-class marine anti-corrosion'},
    'Nippon':{ic:'🏗️',color:'#2D9B4E',desc:'High-performance exterior & interior'},
    'Beger':{ic:'🏡',color:'#1A5FA8',desc:'Zero-VOC eco-friendly interior paint'},
    'Dyno':{ic:'🔲',color:'#555555',desc:'Professional epoxy floor systems'},
    'Rust-OLEUM':{ic:'🛡️',color:'#CC2200',desc:'Direct-to-metal & rust prevention'},
    'Kansai':{ic:'🪵',color:'#C04000',desc:'Wood stains, varnish & timber care'},
    'Modern Master':{ic:'✨',color:'#9B2C8A',desc:'Luxury metallic & specialty effects'},
  };
  const matchedBrands=BLIST.filter(b=>b.toLowerCase().includes(ql));
  const productResults=PRODUCTS.filter(p=>
    p.name.toLowerCase().includes(ql)||
    p.brand.toLowerCase().includes(ql)||
    p.sub.toLowerCase().includes(ql)||
    p.cat.toLowerCase().includes(ql)
  );
  let html='';
  if(matchedBrands.length>0){
    html+='<div style="padding:8px 16px 6px;font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);background:#FAFAF8;border-bottom:1px solid var(--border2)">🏷 Brands</div>';
    html+=matchedBrands.map(b=>{
      const info=BRAND_INFO2[b]||{ic:'🎨',color:'var(--orange)',desc:''};
      const bProds=PRODUCTS.filter(p=>p.brand===b);
      const minPrice=Math.min(...bProds.map(p=>p.sizes[0].p));
      return '<div onclick="nav(\'brand\',{brand:\''+b+'\'})" style="display:flex;align-items:center;gap:14px;padding:12px 16px;cursor:pointer;transition:background .15s;border-bottom:1px solid var(--border2)" onmouseover="this.style.background=\'var(--orange-light)\'" onmouseout="this.style.background=\'#fff\'">'
        +'<div style="width:46px;height:46px;flex-shrink:0;background:'+info.color+'18;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:22px;border:1.5px solid '+info.color+'44">'+info.ic+'</div>'
        +'<div style="flex:1;min-width:0">'
          +'<div style="display:flex;align-items:center;gap:7px">'
            +'<span style="font-size:14px;font-weight:800;color:var(--dark)">'+b+'</span>'
            +'<span style="background:'+info.color+'18;color:'+info.color+';font-size:10px;font-weight:700;padding:2px 8px;border-radius:50px;border:1px solid '+info.color+'33">Brand</span>'
          +'</div>'
          +'<div style="font-size:11px;color:var(--muted);margin-top:2px">'+info.desc+'</div>'
        +'</div>'
        +'<div style="text-align:right;flex-shrink:0">'
          +'<div style="font-size:12px;font-weight:800;color:'+info.color+'">'+bProds.length+' product'+(bProds.length!==1?'s':'')+'</div>'
          +'<div style="font-size:11px;color:var(--orange);margin-top:2px">from ฿'+minPrice.toLocaleString()+' →</div>'
        +'</div>'
      +'</div>';
    }).join('');
  }
  const prodSlice=productResults.slice(0,matchedBrands.length>0?3:6);
  if(prodSlice.length>0){
    html+='<div style="padding:8px 16px 6px;font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);background:#FAFAF8;border-bottom:1px solid var(--border2)">🔍 Products</div>';
    html+=prodSlice.map(p=>
      '<div onclick="nav(\'product\',{pid:\''+p.id+'\'})" style="display:flex;align-items:center;gap:14px;padding:11px 16px;cursor:pointer;transition:background .15s;border-bottom:1px solid var(--border2)" onmouseover="this.style.background=\'var(--orange-light)\'" onmouseout="this.style.background=\'#fff\'">'
        +'<div style="width:52px;height:52px;flex-shrink:0;background:linear-gradient(135deg,#FFF4EC,#FFF0E0);border-radius:10px;display:flex;align-items:center;justify-content:center;border:1px solid var(--border2);overflow:hidden">'
          +'<img src="'+p.img+'" alt="'+p.name+'" style="width:44px;height:44px;object-fit:contain">'
        +'</div>'
        +'<div style="flex:1;min-width:0">'
          +'<div style="font-size:13px;font-weight:700;color:var(--dark);white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+p.name+'</div>'
          +'<div style="font-size:11px;color:var(--orange);font-weight:600;margin:1px 0">'+p.brand+' · '+p.sub+'</div>'
          +'<div style="font-size:11px;color:var(--muted)">'+'★'.repeat(Math.round(p.rating))+' '+p.rating+'</div>'
        +'</div>'
        +'<div style="text-align:right;flex-shrink:0">'
          +'<div style="font-size:15px;font-weight:800;color:var(--orange)">฿'+p.sizes[0].p.toLocaleString()+'</div>'
          +'<div style="font-size:10px;color:var(--muted)">/'+p.sizes[0].l+'</div>'
        +'</div>'
      +'</div>'
    ).join('');
  }
  if(productResults.length===0&&matchedBrands.length===0){
    html='<div style="padding:22px 18px;text-align:center;color:var(--muted);font-size:13px">No results for "<strong>'+trimmed+'</strong>"</div>';
  } else if(productResults.length>prodSlice.length){
    html+='<div onclick="nav(\'search\',{q:\''+trimmed+'\'})" style="padding:11px 18px;text-align:center;font-size:13px;font-weight:700;color:var(--orange);cursor:pointer;background:var(--orange-light)" onmouseover="this.style.background=\'#FFE4C8\'" onmouseout="this.style.background=\'var(--orange-light)\'">View all '+productResults.length+' products →</div>';
  }
  dd.innerHTML=html;
  dd.style.display='block';
}
function closeSearch(){
  const dd=document.getElementById('searchDropdown');
  if(dd)dd.style.display='none';
}



/* ── SEARCH RESULTS PAGE ─────────────────────────────── */
function renderSearch(){
  const q=S.searchQ||'';
  const results=q?PRODUCTS.filter(p=>
    p.name.toLowerCase().includes(q.toLowerCase())||
    p.brand.toLowerCase().includes(q.toLowerCase())||
    p.sub.toLowerCase().includes(q.toLowerCase())||
    p.cat.toLowerCase().includes(q.toLowerCase())
  ):[];
  document.getElementById('root').innerHTML=hdr()+`<main>
<div class="cphero">
  <div class="cphero-inner">
    <div style="font-size:12px;color:rgba(255,255,255,.45);margin-bottom:8px;font-weight:500"><span style="cursor:pointer;color:var(--orange2)" onclick="nav('home')">Home</span> / Search Results</div>
    <h1 style="font-size:28px;font-weight:900;color:#fff;margin-bottom:8px;letter-spacing:-.5px">
      ${results.length>0?`${results.length} result${results.length!==1?'s':''} for`:'No results for'}
      <span style="color:var(--orange2)">"${q}"</span>
    </h1>
    <p style="font-size:14px;color:rgba(255,255,255,.6);font-weight:300">
      ${results.length>0?'Showing matching products from our catalog':'Try a different search term or browse all products'}
    </p>
    <div style="position:relative;max-width:480px;margin-top:16px">
      <input value="${q}" placeholder="Search again..." style="width:100%;padding:12px 48px 12px 18px;background:rgba(255,255,255,.1);border:2px solid rgba(255,255,255,.2);color:#fff;border-radius:50px;font-size:13px;outline:none;font-family:Poppins,sans-serif"
        oninput="S.searchQ=this.value"
        onkeydown="if(event.key==='Enter')nav('search',{q:this.value})">
      <button onclick="nav('search',{q:document.querySelector('.cphero input').value})" style="position:absolute;right:6px;top:50%;transform:translateY(-50%);background:var(--orange);border:none;color:#fff;width:36px;height:36px;border-radius:50%;font-size:14px;cursor:pointer">🔍</button>
    </div>
  </div>
</div>
<div style="padding:32px 28px;max-width:1160px;margin:0 auto">
  ${results.length===0?`
    <div style="text-align:center;padding:64px 0">
      <div style="font-size:72px;margin-bottom:20px">🔍</div>
      <div style="font-size:22px;font-weight:800;color:var(--dark);margin-bottom:10px">No products found</div>
      <div style="font-size:14px;color:var(--muted);margin-bottom:28px;font-weight:400">We couldn't find anything matching "<strong>${q}</strong>"</div>
      <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
        <button class="btn-hero-main" onclick="nav('categories')">Browse All Products →</button>
        <button style="background:var(--orange-light);border:2px solid var(--border2);color:var(--orange);padding:12px 24px;border-radius:50px;font-size:14px;font-weight:700;cursor:pointer;font-family:Poppins,sans-serif" onclick="nav('contact')">Ask an Expert</button>
      </div>
      <div style="margin-top:48px">
        <div style="font-size:14px;font-weight:700;color:var(--dark);margin-bottom:16px">Try searching for:</div>
        <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap">
          ${['TOA','JOTUN','Epoxy','Interior','Marine','Wood Stain','Industrial'].map(s=>`<button onclick="nav('search',{q:'${s}'})" style="background:#fff;border:2px solid var(--border2);border-radius:50px;padding:8px 18px;font-size:13px;font-weight:600;color:var(--text);cursor:pointer;font-family:Poppins,sans-serif;transition:all .2s" onmouseover="this.style.borderColor='var(--orange)';this.style.color='var(--orange)'" onmouseout="this.style.borderColor='var(--border2)';this.style.color='var(--text)'">${s}</button>`).join('')}
        </div>
      </div>
    </div>
  `:`
    <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:16px">
      ${results.map(p=>pcard(p)).join('')}
    </div>
    ${results.length<PRODUCTS.length?`
    <div style="margin-top:36px;text-align:center;padding:24px;background:#fff;border-radius:16px;border:2px solid var(--border2)">
      <div style="font-size:14px;color:var(--muted);margin-bottom:14px">Looking for something else?</div>
      <button class="btn-hero-main" onclick="nav('categories')">Browse All ${PRODUCTS.length} Products →</button>
    </div>`:''}`}
</div>
</main>`+ftr();ub();addScrollEffect();
  // Restore search input value
  const si=document.getElementById('globalSearch');
  if(si)si.value=q;
}


/* ── BRAND PAGE ─────────────────────────────────────── */
function renderBrand(){
  const brand = S.selBrand;
  const BRAND_DETAILS={
    'TOA':{ic:'🎨',color:'#F47B20',desc:"Thailand's leading paint brand with over 60 years of innovation. From exterior shields to zero-VOC interiors, TOA covers every surface in every environment.",bg:'linear-gradient(135deg,#2C1000,#3D2000)'},
    'JOTUN':{ic:'⚙️',color:'#1A5FA8',desc:'Norwegian coating giant trusted by power plants, oil platforms, and offshore structures worldwide. The professional benchmark for industrial and marine protection.',bg:'linear-gradient(135deg,#001A33,#002D52)'},
    'CHUGOKU':{ic:'⚓',color:'#2D2D6E',desc:'Japanese precision marine coatings built for the harshest ocean environments. Certified by BV and DNV — the choice for ship hulls and offshore installations.',bg:'linear-gradient(135deg,#0A0A2A,#1A1A4A)'},
    'Nippon':{ic:'🏗️',color:'#2D9B4E',desc:'Asia\'s top paint brand delivering high-performance weatherproofing and flexible coatings for residential and commercial buildings across Thailand.',bg:'linear-gradient(135deg,#001A0A,#002D14)'},
    'Beger':{ic:'🏡',color:'#1A5FA8',desc:'Thai-born brand pioneering zero-VOC, anti-bacterial interior paints safe for nurseries, hospitals, and every home. Fully washable and beautifully smooth.',bg:'linear-gradient(135deg,#001228,#002040)'},
    'Dyno':{ic:'🔲',color:'#555555',desc:'The professional standard for industrial epoxy floor coatings. Trusted by factories, warehouses, and food processing plants across Southeast Asia.',bg:'linear-gradient(135deg,#111111,#2A2A2A)'},
    'Rust-OLEUM':{ic:'🛡️',color:'#CC2200',desc:'American-made rust prevention coating with over 100 years of proven industrial protection. The direct-to-metal professional\'s first choice.',bg:'linear-gradient(135deg,#200000,#380000)'},
    'Kansai':{ic:'🪵',color:'#C04000',desc:'Japanese wood care specialists delivering deep penetrating stains and UV-resistant varnishes that enhance natural grain while providing long-lasting protection.',bg:'linear-gradient(135deg,#1A0800,#2C1400)'},
    'Modern Master':{ic:'✨',color:'#9B2C8A',desc:'American luxury metallic paint brand transforming interiors with true metallic finishes. The designer\'s choice for feature walls, hotel lobbies, and retail spaces.',bg:'linear-gradient(135deg,#1A001A,#2C0028)'},
  };
  const prods = PRODUCTS.filter(p=>p.brand===brand);
  const info = BRAND_DETAILS[brand]||{ic:'🎨',color:'var(--orange)',desc:'',bg:'linear-gradient(135deg,var(--dark),#3D2200)'};
  const avgRating = prods.length ? (prods.reduce((s,p)=>s+p.rating,0)/prods.length).toFixed(1) : '-';
  const minPrice = prods.length ? Math.min(...prods.map(p=>p.sizes[0].p)) : 0;
  const totalReviews = prods.reduce((s,p)=>s+p.reviews,0);

  document.getElementById('root').innerHTML=hdr()+`<main>
<!-- Brand Hero -->
<div style="background:${info.bg};padding:52px 28px 44px;color:#fff;position:relative;overflow:hidden">
  <div style="position:absolute;inset:0;background:radial-gradient(circle at 80% 50%,${info.color}30,transparent 60%);pointer-events:none"></div>
  <div style="max-width:1160px;margin:0 auto;position:relative">
    <div style="font-size:12px;color:rgba(255,255,255,.4);margin-bottom:12px;font-weight:500">
      <span style="cursor:pointer;color:rgba(255,255,255,.7)" onclick="nav('home')">Home</span> /
      <span style="cursor:pointer;color:rgba(255,255,255,.7)" onclick="nav('categories')">Products</span> /
      ${brand}
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:32px;align-items:center">
      <div>
        <div style="display:flex;align-items:center;gap:14px;margin-bottom:16px">
          <div style="width:60px;height:60px;background:${info.color}22;border:2px solid ${info.color}55;border-radius:16px;display:flex;align-items:center;justify-content:center;font-size:30px">${info.ic}</div>
          <div>
            <div style="font-size:32px;font-weight:900;letter-spacing:-.5px">${brand}</div>
            <div style="font-size:13px;color:rgba(255,255,255,.5);font-weight:400;margin-top:2px">Authorized Dealer · To-Paints</div>
          </div>
        </div>
        <p style="font-size:15px;color:rgba(255,255,255,.72);line-height:1.85;max-width:560px;font-weight:300;margin-bottom:24px">${info.desc}</p>
        <div style="display:flex;gap:10px;flex-wrap:wrap">
          <button class="btn-hero-main" onclick="nav('contact')">Request Bulk Quote →</button>
          <button class="btn-hero-out" onclick="nav('contact')">💬 Talk to an Expert</button>
        </div>
      </div>
      <!-- Stats -->
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;min-width:240px">
        ${[
          {n:prods.length,l:'Products'},
          {n:'฿'+minPrice.toLocaleString()+'+',l:'Starting Price'},
          {n:avgRating+'★',l:'Avg Rating'},
          {n:totalReviews,l:'Total Reviews'},
        ].map(s=>`<div style="background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.1);border-radius:14px;padding:16px;text-align:center;backdrop-filter:blur(8px)">
          <div style="font-size:22px;font-weight:900;color:${info.color}">${s.n}</div>
          <div style="font-size:11px;color:rgba(255,255,255,.5);margin-top:3px">${s.l}</div>
        </div>`).join('')}
      </div>
    </div>
  </div>
</div>

<!-- Divider accent -->
<div style="height:4px;background:linear-gradient(90deg,${info.color},${info.color}88,transparent)"></div>

<!-- Products Grid -->
<div style="padding:36px 28px;max-width:1160px;margin:0 auto">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:24px">
    <div>
      <div class="sec-label" style="margin-bottom:6px">${brand} Collection</div>
      <div class="sec-title" style="margin-bottom:0">All ${brand} Products</div>
    </div>
    <div style="font-size:13px;color:var(--muted);background:#fff;border:2px solid var(--border2);padding:8px 16px;border-radius:50px;font-weight:600">${prods.length} product${prods.length!==1?'s':''}</div>
  </div>
  ${prods.length===0
    ? `<div style="text-align:center;padding:64px;color:var(--muted)"><div style="font-size:56px;margin-bottom:16px">${info.ic}</div><div style="font-size:18px;font-weight:700">No products listed yet</div><div style="margin-top:8px">Contact us for ${brand} products</div></div>`
    : `<div style="display:grid;grid-template-columns:repeat(${Math.min(prods.length,4)},1fr);gap:18px">${prods.map(p=>pcard(p)).join('')}</div>`
  }
</div>

<!-- Why this brand -->
<div style="background:#fff;border-top:2px solid var(--border2);padding:44px 28px">
  <div style="max-width:1160px;margin:0 auto;text-align:center">
    <div class="sec-label" style="justify-content:center;margin-bottom:8px">Why Choose ${brand}</div>
    <div class="sec-title" style="margin-bottom:28px">Certified & Guaranteed</div>
    <div style="display:flex;gap:20px;flex-wrap:wrap;justify-content:center">
      ${prods[0]&&prods[0].certs?prods[0].certs.map(c=>`<div style="background:var(--green-light);border:1.5px solid rgba(45,155,78,.2);border-radius:12px;padding:12px 22px;font-size:14px;font-weight:700;color:var(--green)">✓ ${c} Certified</div>`).join(''):''}
      <div style="background:var(--orange-light);border:1.5px solid rgba(244,123,32,.2);border-radius:12px;padding:12px 22px;font-size:14px;font-weight:700;color:var(--orange)">🔒 100% Genuine</div>
      <div style="background:var(--blue-light);border:1.5px solid rgba(26,95,168,.2);border-radius:12px;padding:12px 22px;font-size:14px;font-weight:700;color:var(--blue)">🚚 Nationwide Delivery</div>
    </div>
    <div style="margin-top:28px;display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
      <button class="btn-hero-main" onclick="nav('categories')">Browse All Brands →</button>
      <button class="quote-btn" style="width:auto;padding:12px 24px;margin:0" onclick="nav('contact')">Get a Quote</button>
    </div>
  </div>
</div>
</main>`+ftr();
  ub();addScrollEffect();
  // restore search input
  const si=document.getElementById('globalSearch');
  if(si)si.value=brand;
}

function render(){
  switch(S.page){
    case 'home':renderHome();break;
    case 'categories':renderCategories();break;
    case 'product':renderProduct();break;
    case 'cart':renderCart();break;
    case 'about':renderAbout();break;
    case 'contact':renderContact();break;
    case 'services':renderServices();break;
    case 'search':renderSearch();break;
    case 'brand':renderBrand();break;
  }
}
render();