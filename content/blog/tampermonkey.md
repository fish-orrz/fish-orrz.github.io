---
date: '2026-12-03T07:21:55+08:00'
draft: false
title: 'Tampermonkey'
---

## 利用 js 竄改網頁畫面

https://www.tampermonkey.net/

### 連點

https://coddy.tech/tools/cps-test

```bash
// ==UserScript==
// @name         Simple Auto Clicker (CPS test)
// @match        https://coddy.tech/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==
(function () {
  console.log('[AC] loaded');
  let x = 0, y = 0, timer = null, cps = 10, n = 0;
  window.addEventListener('mousemove', e => { x = e.clientX; y = e.clientY; }, true);

  function fire() {
    const el = document.elementFromPoint(x, y);
    if (!el) return;
    if (n++ < 3) console.log('[AC] target:', el);
    const o = { bubbles: true, cancelable: true, clientX: x, clientY: y, button: 0, pointerId: 1, pointerType: 'mouse', isPrimary: true };
    el.dispatchEvent(new PointerEvent('pointerdown', o));
    el.dispatchEvent(new MouseEvent('mousedown', o));
    el.dispatchEvent(new PointerEvent('pointerup', o));
    el.dispatchEvent(new MouseEvent('mouseup', o));
    el.dispatchEvent(new MouseEvent('click', o));
  }

  window.addEventListener('keydown', e => {
    if (e.key === '=') {
      if (timer) { clearInterval(timer); timer = null; console.log('[AC] stop'); }
      else { n = 0; timer = setInterval(fire, 1000 / cps); console.log('[AC] start', cps); }
    }
    if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
      cps = Math.max(1, Math.min(100, cps + (e.key === 'ArrowUp' ? 5 : -5)));
      if (timer) { clearInterval(timer); timer = setInterval(fire, 1000 / cps); }
      console.log('[AC] cps', cps);
    }
  }, true);
})();
```

### 改變字體顯示

https://myrddev.deltaww.com

```bash
// ==UserScript==
// @name         Workplace Blink
// @version      1.0
// @description  toggle blink on Workplace label with "=" key
// @match        https://myrddev.deltaww.com*
// @run-at       document-idle
// @grant        GM_addStyle
// ==/UserScript==
(function () {
  GM_addStyle(`
    @keyframes ac-blink { 0%,100% {opacity:1} 50% {opacity:0} }
    body.ac-blink a[href="https://ddp.deltaww.com"] span {
      animation: ac-blink 0.6s infinite;
      color: red !important;
    }
  `);

  addEventListener('keydown', e => {
    if (e.key === '=') {
      const on = document.body.classList.toggle('ac-blink');
      console.log('[AC] blink', on ? 'ON' : 'OFF');
    }
    if (e.key === 'Escape') document.body.classList.remove('ac-blink');
  }, true);
})();
```

### 資料彙整以及畫面清潔

https://www.daybuy.tw/

```bash
// ==UserScript==
// @name         Daybuy Hide Ads
// @version      1.0
// @description  hide ads, toggle with "=", pick-to-hide with "-"
// @match        https://www.daybuy.tw/*
// @run-at       document-start
// @grant        GM_addStyle
// @grant        GM_getValue
// @grant        GM_setValue
// ==/UserScript==
(function () {
  // 1) 通用廣告選擇器
  const BASE = [
    'ins.adsbygoogle',
    '.adsbygoogle',
    'iframe[id^="google_ads"]',
    'iframe[src*="doubleclick"]',
    'iframe[src*="googlesyndication"]',
    'div[id^="aswift"]',
    'div[id^="google_ads"]',
    '.google-auto-placed',
    '[class*="ad-slot"]', '[id*="ad-slot"]',
    '[class*="advert"]'
  ];
  // 2) 你自己點選加入的(跨頁保存)
  let custom = GM_getValue('custom', []);
  let on = true;

  const css = () => `${[...BASE, ...custom].join(',')}{display:none !important;}`;
  const style = GM_addStyle(css());
  const apply = () => { style.textContent = on ? css() : ''; };

  // 3) 開關:= 切換顯示/隱藏廣告
  addEventListener('keydown', e => {
    if (e.key === '=') { on = !on; apply(); console.log('[AC] hide ads', on); }
    if (e.key === '-') pick();
  }, true);

  // 4) 點選模式:按 - 後點要隱藏的元素,自動產生選擇器
  function pick() {
    console.log('[AC] 點選要隱藏的元素(Esc 取消)');
    const hi = document.createElement('div');
    hi.style.cssText = 'position:fixed;pointer-events:none;border:2px solid red;z-index:2147483647;';
    document.body.appendChild(hi);
    const mv = e => {
      const r = e.target.getBoundingClientRect();
      Object.assign(hi.style, { left: r.left + 'px', top: r.top + 'px', width: r.width + 'px', height: r.height + 'px' });
    };
    const done = () => { hi.remove(); removeEventListener('mousemove', mv, true); removeEventListener('click', ck, true); removeEventListener('keydown', esc, true); };
    const ck = e => {
      e.preventDefault(); e.stopPropagation();
      const sel = selectorOf(e.target);
      custom = [...new Set([...custom, sel])]; GM_setValue('custom', custom); apply();
      console.log('[AC] 已加入', sel); done();
    };
    const esc = e => { if (e.key === 'Escape') done(); };
    addEventListener('mousemove', mv, true); addEventListener('click', ck, true); addEventListener('keydown', esc, true);
  }

  function selectorOf(el) {
    if (el.id) return '#' + CSS.escape(el.id);
    const parts = [];
    while (el && el.nodeType === 1 && el !== document.body && parts.length < 4) {
      let s = el.tagName.toLowerCase();
      if (el.classList.length) s += '.' + [...el.classList].slice(0, 2).map(CSS.escape).join('.');
      parts.unshift(s); el = el.parentElement;
    }
    return parts.join(' > ');
  }
})();

// 整理資料並存成 csv
// ==UserScript==
// @name         Daybuy Home → CSV
// @version      1.2
// @description  auto-scroll + survive page navigation, "=" to start/stop
// @match        https://www.daybuy.tw/
// @match        https://www.daybuy.tw/page/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==
(function () {
  const CFG = { maxItems: 300, waitMs: 1500, idleRounds: 4, requireCats: true,
                titleSel: 'h2 a[href*="/costco/"]' };
  const K_ITEMS = 'ac_items', K_RUN = 'ac_run', K_IDLE = 'ac_idle';
  console.log('[AC] loaded', location.href);

  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const clean = s => (s || '').replace(/\s+/g, ' ').trim();
  const DATE = /\d{4}-\d{2}-\d{2}/;

  const items = new Map(JSON.parse(sessionStorage.getItem(K_ITEMS) || '[]'));
  const persist = () => sessionStorage.setItem(K_ITEMS, JSON.stringify([...items]));

  function cardOf(a) {
    let el = a;
    while (el.parentElement && el.parentElement.querySelectorAll(CFG.titleSel).length === 1) el = el.parentElement;
    return el;
  }

  function parse(a) {
    const card = cardOf(a), url = a.href, title = clean(a.textContent);
    const cats = [...card.querySelectorAll('a[href*="/costco/"]')]
      .filter(x => x.href !== url && !x.closest('h2') && !x.href.includes('/author/'))
      .map(x => clean(x.textContent)).filter(Boolean);
    const author = clean(card.querySelector('a[href*="/author/"]')?.textContent);
    const date = (card.innerText.match(DATE) || [''])[0];
    const desc = card.innerText.split('\n').map(clean).filter(Boolean)
      .filter(l => l !== title && !DATE.test(l) && l !== author && !cats.includes(l) && !l.startsWith('by '))
      .sort((x, y) => y.length - x.length)[0] || '';
    return { title, url, cats: [...new Set(cats)].join(' / '), author, date, desc, card };
  }

  let warned = false;
  function collect() {
    const links = document.querySelectorAll(CFG.titleSel);
    let added = 0;
    links.forEach(a => {
      if (items.has(a.href)) return;
      const r = parse(a);
      if (CFG.requireCats && !r.cats) {
        if (!warned) { warned = true; console.warn('[AC] 無分類標籤,略過。卡片範例:', r.card.outerHTML.slice(0, 1500)); }
        return;
      }
      const { card, ...row } = r; items.set(a.href, row); added++;
    });
    persist();
    console.log(`[AC] titles on page=${links.length}, added=${added}, total=${items.size}`);
  }

  let running = false;
  async function run() {
    if (running) return;
    running = true; sessionStorage.setItem(K_RUN, '1');
    let idle = +sessionStorage.getItem(K_IDLE) || 0;
    while (sessionStorage.getItem(K_RUN) === '1' && items.size < CFG.maxItems && idle < CFG.idleRounds) {
      const before = items.size;
      collect();
      scrollTo(0, document.documentElement.scrollHeight);
      await sleep(CFG.waitMs);
      collect();
      idle = items.size === before ? idle + 1 : 0;
      sessionStorage.setItem(K_IDLE, idle);
      btn.textContent = `抓取中 ${items.size} 筆(= 停止)`;
    }
    running = false;
    sessionStorage.setItem(K_RUN, '0'); sessionStorage.setItem(K_IDLE, 0);
    btn.textContent = '抓取並匯出 CSV (=)';
    save([...items.values()]);
  }

  function stop() { sessionStorage.setItem(K_RUN, '0'); }   // 迴圈下一輪會結束並匯出

  function save(list) {
    console.log('[AC] save called, items =', list.length);
    if (!list.length) return alert('沒抓到資料,請看 Console 的 [AC] 訊息');
    const esc = v => `"${String(v).replace(/"/g, '""')}"`;
    const rows = [['標題','連結','分類','作者','日期','說明'], ...list.map(r => [r.title, r.url, r.cats, r.author, r.date, r.desc])];
    const csv = '\ufeff' + rows.map(r => r.map(esc).join(',')).join('\r\n');
    const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8' }));
    const a = document.createElement('a');
    a.href = url; a.download = `daybuy_${Date.now()}.csv`; a.style.display = 'none';
    document.body.appendChild(a); a.click();
    setTimeout(() => { a.remove(); URL.revokeObjectURL(url); }, 10000);
    sessionStorage.removeItem(K_ITEMS); items.clear();
  }

  const btn = document.createElement('button');
  btn.textContent = '抓取並匯出 CSV (=)';
  btn.style.cssText = 'position:fixed;right:12px;bottom:12px;z-index:2147483647;padding:8px 12px;cursor:pointer;';
  const toggle = () => (sessionStorage.getItem(K_RUN) === '1' ? stop() : run());
  btn.onclick = toggle;
  document.body.appendChild(btn);
  addEventListener('keydown', e => { if (e.key === '=') toggle(); }, true);

  // 換頁後自動接續
  if (sessionStorage.getItem(K_RUN) === '1') { console.log('[AC] resume after navigation'); setTimeout(run, 1500); }
})();


// 精簡頁面
// ==UserScript==
// @name         Daybuy Titles Only
// @version      1.1
// @description  "=" toggle titles-only; manual "load next" button; optional auto-load
// @match        https://www.daybuy.tw/
// @match        https://www.daybuy.tw/page/*
// @run-at       document-idle
// @grant        GM_addStyle
// ==/UserScript==
(function () {
  console.log('[AC] titles-only v1.1 loaded', location.href);
  const TITLE_SEL = 'h2 a[href*="/costco/"]';
  const REQUIRE_CATS = true;
  const KEY = 'ac_titles_on';
  let auto = false;                       // 自動載入,預設關閉

  GM_addStyle(`
    body.ac-only > *:not(#ac-box):not(#ac-bar) { opacity:0 !important; pointer-events:none !important; }
    #ac-box { display:none; position:fixed; inset:0; z-index:2147483646; background:#fff; color:#111;
              overflow:auto; padding:56px 24px 72px; font:15px/1.5 sans-serif; box-sizing:border-box; }
    body.ac-only #ac-box { display:block; }
    #ac-box .it { padding:6px 0; border-bottom:1px solid #eee; }
    #ac-box .it a.t { font-weight:600; color:#0645ad; text-decoration:none; }
    #ac-box .it small { display:block; color:#888; word-break:break-all; }
    #ac-bar { position:fixed; right:12px; bottom:12px; z-index:2147483647; display:flex; gap:6px; }
    #ac-bar button { padding:8px 12px; cursor:pointer; }
    #ac-bar .more, #ac-bar .auto { display:none; }
    body.ac-only #ac-bar .more, body.ac-only #ac-bar .auto { display:inline-block; }
  `);

  const box = document.createElement('div'); box.id = 'ac-box';
  const bar = document.createElement('div'); bar.id = 'ac-bar';
  const mk = (cls, fn) => { const b = document.createElement('button'); b.className = cls; b.onclick = fn; bar.appendChild(b); return b; };
  const bMore = mk('more', loadMore);
  const bAuto = mk('auto', () => { auto = !auto; label(); });
  const bTog  = mk('tog', () => toggle());
  document.body.append(box, bar);

  function label() {
    const on = document.body.classList.contains('ac-only');
    bMore.textContent = '載入下一批 (])';
    bAuto.textContent = '自動載入:' + (auto ? '開' : '關');
    bTog.textContent  = on ? '還原頁面 (=)' : '只顯示標題+連結 (=)';
  }

  const hasCats = a => {
    let el = a;
    while (el.parentElement && el.parentElement.querySelectorAll(TITLE_SEL).length === 1) el = el.parentElement;
    return [...el.querySelectorAll('a[href*="/costco/"]')].some(x => x.href !== a.href && !x.closest('h2') && !x.href.includes('/author/'));
  };

  function render() {
    const keep = box.scrollTop;
    const seen = new Set(), out = [];
    document.querySelectorAll(TITLE_SEL).forEach(a => {
      if (seen.has(a.href)) return;
      if (REQUIRE_CATS && !hasCats(a)) return;
      seen.add(a.href);
      out.push(`<div class="it"><a class="t" href="${a.href}" target="_blank">${a.textContent.trim().replace(/</g, '&lt;')}</a><small>${a.href}</small></div>`);
    });
    box.innerHTML = `<b>共 ${out.length} 筆</b>` + out.join('');
    box.scrollTop = keep;                 // 更新清單時不跳回頂端
  }

  // 手動載入:捲動原頁面到底觸發下一批
  function loadMore() {
    scrollTo(0, document.documentElement.scrollHeight);
    console.log('[AC] load next requested');
  }

  // 自動模式:清單捲到底才載入
  box.addEventListener('scroll', () => {
    if (auto && box.scrollTop + box.clientHeight >= box.scrollHeight - 80) loadMore();
  });

  let t; new MutationObserver(() => {
    if (!document.body.classList.contains('ac-only')) return;
    clearTimeout(t); t = setTimeout(render, 300);
  }).observe(document.body, { childList: true, subtree: true });

  function set(on) {
    document.body.classList.toggle('ac-only', on);
    sessionStorage.setItem(KEY, on ? '1' : '0');
    if (on) render();
    label();
  }
  const toggle = () => set(!document.body.classList.contains('ac-only'));

  addEventListener('keydown', e => {
    if (e.key === '=') toggle();
    if (e.key === ']' && document.body.classList.contains('ac-only')) loadMore();
  }, true);

  set(sessionStorage.getItem(KEY) === '1');
})();
```