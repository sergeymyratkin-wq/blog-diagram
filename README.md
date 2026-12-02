<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Редактор блочных диаграмм</title>

<!-- ===== CSS диаграммы: этот блок целиком уходит в экспортируемый файл ===== -->
<style id="dg-css">
  :root{ --arrow:#4472C4; --step:24pt; --gap:8pt; --ink:#000; }
  *{box-sizing:border-box}
  body{
    margin:0; padding:32px 24px 48px; background:#fff; color:var(--ink);
    font:16px/1.3 Georgia,"Times New Roman",serif;
  }
  .wrap{max-width:688px;margin:0 auto}
  header{margin:0 0 24px}
  h1{font-size:15pt;margin:0 0 4px;font-weight:700}
  .src{margin:0;font-size:10pt;color:#333;line-height:1.45}
  .dg{position:relative;margin:0 0 8px;padding:6px 0 6px 64px}
  .row{margin:0 0 var(--gap)}
  .row[data-lv="1"]{margin-left:calc(var(--step)*1)}
  .row[data-lv="2"]{margin-left:calc(var(--step)*2)}
  .row[data-lv="3"]{margin-left:calc(var(--step)*3)}
  .row[data-lv="4"]{margin-left:calc(var(--step)*4)}
  .row[data-lv="5"]{margin-left:calc(var(--step)*5)}
  .row[data-lv="6"]{margin-left:calc(var(--step)*6)}
  .blk{display:inline-block;padding:0 2px}
  .blk.boxed{border:1px solid var(--arrow);border-radius:3px;padding:2px 10px;line-height:1.55}
  b{font-weight:700}
  .arrows{position:absolute;left:0;top:0;overflow:visible;pointer-events:none}
  .cap{font-size:9pt;color:#666;margin:2px 0 0;line-height:1.4}
  @page{margin:14mm}
  @media print{
    body{padding:0}
    .row{page-break-inside:avoid}
    .dg{break-inside:avoid}
  }
</style>

<!-- ===== CSS интерфейса редактора (в экспорт не попадает) ===== -->
<style>
  body.ui{margin:0;padding:0;background:#f4f5f7;font:13px/1.45 system-ui,"Segoe UI",Roboto,sans-serif;color:#1b1d21;overflow:hidden}
  #app{display:flex;height:100vh}
  #panel{width:400px;min-width:400px;height:100vh;overflow:auto;background:#fff;border-right:1px solid #d7dae0;padding:14px}
  #stage{flex:1;height:100vh;overflow:auto;padding:14px 18px 60px}
  h2{font-size:13px;text-transform:uppercase;letter-spacing:.04em;color:#6a7381;margin:16px 0 6px}
  h2:first-child{margin-top:0}
  label{display:block;font-size:12px;color:#4a5261;margin:10px 0 4px}
  input[type=text],textarea{width:100%;font:13px/1.45 Georgia,"Times New Roman",serif;color:#111;background:#fff;border:1px solid #c9ced6;border-radius:6px;padding:8px}
  textarea{resize:vertical}
  #src{height:220px}
  #cap{height:90px}
  .btn{display:inline-flex;align-items:center;gap:6px;font:13px/1 system-ui,"Segoe UI",sans-serif;background:#fff;color:#1b1d21;border:1px solid #c3c9d2;border-radius:6px;padding:7px 10px;cursor:pointer}
  .btn:hover{background:#f0f2f5}
  .btn:active{background:#e6e9ee}
  .btn.primary{background:#4472C4;border-color:#3a63ad;color:#fff}
  .btn.primary:hover{background:#3c66b4}
  .btn.danger{color:#a4342f;border-color:#dcb4b1}
  .btn.on{background:#dbe6f8;border-color:#8fb0e2}
  .row-btns{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
  #toolbar{position:sticky;top:0;z-index:5;background:#f4f5f7;padding:6px 0 10px;display:flex;flex-wrap:wrap;gap:8px;align-items:center}
  #steps{display:flex;gap:10px;flex-wrap:wrap;margin:0 0 10px;font-size:12px;color:#4a5261}
  #steps div{background:#fff;border:1px solid #d7dae0;border-radius:6px;padding:6px 10px}
  #steps b{color:#4472C4}
  #hint{min-height:20px;font-size:12px;color:#8a5a00;background:#fff5da;border:1px solid #f0dfae;border-radius:6px;padding:4px 8px;margin:0 0 8px;visibility:hidden}
  #hint.show{visibility:visible}
  #canvas{background:#fff;border:1px solid #d7dae0;border-radius:8px;padding:18px;min-height:200px}
  /* превью обязано рисоваться тем же шрифтом, что и экспорт, иначе геометрия стрелок врёт */
  #canvas .wrap{font:16px/1.3 Georgia,"Times New Roman",serif;color:#000;background:#fff}
  #checks{margin-top:12px;background:#fff;border:1px solid #d7dae0;border-radius:8px;padding:10px 12px;display:none}
  #checks.show{display:block}
  #checks ul{margin:6px 0 0;padding-left:18px}
  #checks li{margin:2px 0}
  .ok{color:#24682f}
  .bad{color:#a4342f}
  .info{color:#5a6270}
  small.k{background:#eef1f5;border:1px solid #d7dae0;border-radius:4px;padding:0 4px;font:11px/1.5 ui-monospace,Consolas,monospace}
  #legend{font-size:12px;color:#5a6270}
  #legend code{background:#eef1f5;border-radius:4px;padding:1px 4px;font-size:11px}

  /* --- служебные стили, видные только в редакторе --- */
  body.arm #dg{cursor:crosshair}
  #dg .blk{outline:0;min-height:1em}
  #dg .blk.sel{background:#eaf1fd;box-shadow:0 0 0 1px #b9cdf0}
  #dg .blk:empty{background:#ffe8e8}
  #dg .w{background:#dff0d8;border-bottom:1px dashed #6a9c56}
  body.show-links #dg .w{outline:1px dashed #6a9c56}
</style>

<!-- ===== канонический скрипт стрелок (вставляется в экспорт как есть) ===== -->
<script type="text/plain" id="engine-src">
(function () {
  const NS = "http://www.w3.org/2000/svg";
  document.querySelectorAll(".dg").forEach(function (dg) {
    const links = JSON.parse(dg.dataset.links || "[]");
    if (!links.length) return;
    const svg = document.createElementNS(NS, "svg");
    svg.setAttribute("class", "arrows");
    dg.prepend(svg);
    const box = dg.getBoundingClientRect();
    const el = id => dg.querySelector('[data-id="' + id + '"]');
    /* габариты всех строк — чтобы не вести линию сквозь чужой текст */
    const rows = [].slice.call(dg.querySelectorAll(".row")).map(function (rw) {
      const r = rw.getBoundingClientRect();
      return { top: r.top - box.top, bottom: r.bottom - box.top,
               left: r.left - box.left, right: r.right - box.left };
    });
    /* габариты рамок: к их бортам линию не прижимаем — слилась бы с бортом */
    const frames = [].slice.call(dg.querySelectorAll(".blk.boxed")).map(function (b) {
      const r = b.getBoundingClientRect();
      return { top: r.top - box.top, bottom: r.bottom - box.top,
               left: r.left - box.left, right: r.right - box.left };
    });
    const used = [];                       /* уже нарисованные стволы */
    svg.setAttribute("width", dg.scrollWidth);
    svg.setAttribute("height", dg.scrollHeight);

    /* 1. Разбор ссылок: габариты, направление, сторона цели */
    const items = [];
    links.forEach(function (pair) {
      const A = el(pair[0]);               /* подчинённый блок */
      const Z = el(pair[1]);               /* главный блок или слово */
      if (!A || !Z) return;
      const dx = pair[2] || 0;
      const a = A.getBoundingClientRect();
      const z = Z.getBoundingClientRect();
      const aRow = A.closest(".row").getBoundingClientRect();
      const zRow = Z.closest(".row").getBoundingClientRect();
      const up = zRow.top < aRow.top;
      items.push({
        a: a, dx: dx,
        base: a.left - box.left - 9,                     /* край подчинённого блока */
        nat: z.left - box.left - 9 - dx,                 /* у главного слова */
        up: up,
        y1: (up ? aRow.top : aRow.bottom) - box.top,
        y2: (up ? zRow.bottom + 5 : zRow.top - 5) - box.top,
        key: pair[1] + (up ? "^" : "v")                  /* одна цель + одна сторона */
      });
    });

    /* 2. Группировка: одна цель + одна сторона = одна вертикаль (общий ствол) */
    const groups = [];
    items.forEach(function (it) {
      const g = groups.filter(function (g) { return g.key === it.key; })[0];
      if (g) g.items.push(it); else groups.push({ key: it.key, items: [it] });
    });

    groups.forEach(function (g) {
      const ys = g.items.map(function (it) { return it.y1; })
                        .concat(g.items.map(function (it) { return it.y2; }));
      let top = Math.min.apply(null, ys), bot = Math.max.apply(null, ys);
      const anchor = g.items[0];
      const inside = rows.filter(function (r) { return r.top > top + 1 && r.bottom < bot - 1; });
      const crosses = function (x) {       /* линия не должна идти сквозь текст */
        return inside.some(function (r) { return x > r.left - 3 && x < r.right + 3; });
      };
      const merges = function (x) {        /* стволы не сливаются между собой */
        return used.some(function (u) {
          return Math.abs(u.x - x) < 10 && u.top < bot && u.bot > top;
        });
      };
      const ok = function (x) {
        return x > 1 && x < dg.scrollWidth - 2 && !crosses(x) && !merges(x) && !hugs(x);
      };
      const hugs = function (x) {          /* ствол не должен идти по борту рамки */
        return frames.some(function (f) {
          return f.top < bot && f.bottom > top &&
                 (Math.abs(x - f.left) < 10 || Math.abs(x - f.right) < 10);
        });
      };
      /* кандидаты: у главного слова, затем левее/правее, затем по краям чужих строк */
      const cands = [anchor.nat, anchor.nat - 12, anchor.nat + 12, anchor.nat - 24, anchor.nat + 24,
                     anchor.nat - 36, anchor.nat + 36, anchor.nat - 48, anchor.nat + 48];
      const pad = [6, 20, 34, 48, 62];
      inside.forEach(function (r) {
        pad.forEach(function (d) { cands.push(r.left - d); cands.push(r.right + d); });
      });
      let x = anchor.nat;
      for (let i = 0; i < cands.length; i++) {
        if (ok(cands[i])) { x = cands[i]; break; }
      }
      used.push({ x: x, top: top, bot: bot });

      /* блок стоит слева от ствола — подключаем отрезком от середины его строки;
         если ствол проходит над/под блоком (внутри его ширины) — по краю строки,
         иначе отрезок пошёл бы сквозь текст */
      g.items.forEach(function (it) {
        if (x < it.a.left - box.left - 4) {
          it.y1 = it.a.top + it.a.height / 2 - box.top;
        }
      });
      const ys2 = g.items.map(function (it) { return it.y1; })
                        .concat(g.items.map(function (it) { return it.y2; }));
      top = Math.min.apply(null, ys2); bot = Math.max.apply(null, ys2);

      const up = anchor.up;
      const yA = up ? bot : top;           /* начало ствола — у подчинённого */
      const yZ = up ? top : bot;           /* конец ствола — у цели */
      /* если ствол уведён в сторону, к слову ведёт горизонталь на уровне цели */
      const xHead = Math.abs(x - anchor.nat) > 4 ? anchor.nat : x;
      const gEl = document.createElementNS(NS, "g");
      const ln = document.createElementNS(NS, "line");
      ln.setAttribute("x1", x); ln.setAttribute("x2", x);
      ln.setAttribute("y1", yA); ln.setAttribute("y2", yZ);
      ln.setAttribute("stroke", "#4472C4"); ln.setAttribute("stroke-width", "1.33");
      gEl.append(ln);
      if (xHead !== x) {
        const el2 = document.createElementNS(NS, "line");
        el2.setAttribute("x1", x); el2.setAttribute("x2", xHead);
        el2.setAttribute("y1", yZ); el2.setAttribute("y2", yZ);
        el2.setAttribute("stroke", "#4472C4"); el2.setAttribute("stroke-width", "1.33");
        gEl.append(el2);
      }
      /* отрезок к блоку нужен, только если ствол стоит вне его ширины:
         внутри ширины вертикаль и так начинается на краю строки блока */
      g.items.forEach(function (it) {
        const al = it.a.left - box.left, ar = it.a.right - box.left;
        const x0 = x < al - 2 ? al - 2 : (x > ar + 2 ? ar + 2 : null);
        if (x0 !== null) {
          const hz = document.createElementNS(NS, "line");
          hz.setAttribute("x1", x0); hz.setAttribute("x2", x);
          hz.setAttribute("y1", it.y1); hz.setAttribute("y2", it.y1);
          hz.setAttribute("stroke", "#4472C4"); hz.setAttribute("stroke-width", "1.33");
          gEl.append(hz);
        }
      });
      const ah = document.createElementNS(NS, "path");
      const s = up ? 1 : -1;
      ah.setAttribute("d", "M" + xHead + "," + yZ + " l-2.6," + (3 * s) + " l5.2,0 z");
      ah.setAttribute("fill", "#4472C4");
      gEl.append(ah);
      svg.append(gEl);
    });
  });
})();
</script>
</head>

<body class="ui">
<div id="app">

  <aside id="panel">
    <h2>Текст</h2>
    <label for="title">Заголовок</label>
    <input type="text" id="title" placeholder="Колоссянам 1:9–14">
    <label for="src">Исходный текст (вставьте как есть)</label>
    <textarea id="src" placeholder="Вставьте стих…"></textarea>
    <div class="row-btns" style="margin-top:8px">
      <button class="btn primary" id="btn-parse">Разобрать</button>
      <button class="btn" id="btn-one">Одним блоком</button>
      <label style="display:inline-flex;align-items:center;gap:6px;margin:0"><input type="checkbox" id="by-punct" checked> по пунктуации</label>
    </div>

    <h2>Подпись под диаграммой</h2>
    <textarea id="cap" placeholder="Подпись (не обязательно)"></textarea>

    <h2>Файл</h2>
    <div class="row-btns">
      <button class="btn" id="btn-import">Импорт…</button>
      <button class="btn" id="btn-export">Скачать HTML</button>
      <button class="btn" id="btn-print">Печать / PDF</button>
      <input type="file" id="file" accept=".html,.htm" style="display:none">
    </div>

    <h2>Правила</h2>
    <div id="legend">
      <div>Текст не теряется: удаления блока нет, только «склеить».</div>
      <div>Порядок слов сохраняется: блоки только разделяются и склеиваются.</div>
      <div>Жирный — только подлежащее и сказуемое.</div>
      <div>Стрелка идёт от подчинённого к главному слову.</div>
      <div style="margin-top:6px"><small class="k">Enter</small> разделить, <small class="k">Alt+←/→</small> уровень, <small class="k">Ctrl+B</small> жирный, <small class="k">Ctrl+Z</small> отмена</div>
    </div>
  </aside>

  <main id="stage">
    <div id="steps">
      <div><b>1</b> Разделите на блоки</div>
      <div><b>2</b> Свяжите подчинённое с главным</div>
      <div><b>3</b> Проверьте и скачайте</div>
    </div>

    <div id="toolbar">
      <button class="btn" id="btn-split" title="Enter">✂ Разделить</button>
      <button class="btn" id="btn-merge" title="Склеить с блоком выше">⤴ Склеить с верхним</button>
      <button class="btn" id="btn-level-down" title="Alt+←">← Левее</button>
      <button class="btn" id="btn-level-up" title="Alt+→">Правее →</button>
      <button class="btn" id="btn-bold" title="Ctrl+B">Ж Жирный</button>
      <button class="btn" id="btn-word" title="выделите слово">🎯 Слово-цель</button>
      <button class="btn" id="btn-link" title="нажмите, затем кликните цель">🔗 Связать</button>
      <button class="btn" id="btn-unlink">✖ Убрать связь</button>
      <span style="flex:1"></span>
      <button class="btn" id="btn-undo" title="Ctrl+Z">↶ Отменить</button>
      <button class="btn" id="btn-redo">↷ Вернуть</button>
      <button class="btn" id="btn-linksview">Связи видны</button>
      <button class="btn" id="btn-check">✔ Проверить</button>
      <button class="btn danger" id="btn-reset">⟲ Начать заново</button>
    </div>

    <div id="hint"></div>

    <div id="canvas">
      <div class="wrap" id="wrap">
        <header>
          <h1 id="pv-title"></h1>
          <p class="src" id="pv-src"></p>
        </header>
        <div class="dg" id="dg" data-links="[]"></div>
        <p class="cap" id="pv-cap"></p>
      </div>
    </div>

    <div id="checks"></div>
  </main>
</div>

<script>
(function () {
  'use strict';

  var $ = function (s) { return document.querySelector(s); };
  var dg = $('#dg');
  var engineSrc = document.getElementById('engine-src').textContent;
  var runEngine;
  try { runEngine = new Function(engineSrc); } catch (e) { console.error('engine', e); }

  var STORE = 'dg-editor-v1';
  var state = { title: '', src: '', caption: '', blocks: [], links: [], sel: null, focus: null, caret: null, arm: null };
  var history = [], future = [], timer = null, timerSave = null;

  /* ================= утилиты ================= */

  function esc(s) {
    return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }

  var TR = { 'а':'a','б':'b','в':'v','г':'g','д':'d','е':'e','ё':'e','ж':'zh','з':'z','и':'i','й':'y','к':'k','л':'l','м':'m','н':'n','о':'o','п':'p','р':'r','с':'s','т':'t','у':'u','ф':'f','х':'h','ц':'c','ч':'ch','ш':'sh','щ':'sch','ъ':'','ы':'y','ь':'','э':'e','ю':'yu','я':'ya' };
  function slug(s) {
    var out = '', i, ch, low = String(s).toLowerCase();
    for (i = 0; i < low.length; i++) {
      ch = low.charAt(i);
      out += (TR[ch] !== undefined) ? TR[ch] : (/[a-z0-9]/.test(ch) ? ch : '');
    }
    return out.slice(0, 24) || 'slovo';
  }
  function hasId(id) {
    if (state.links.some(function (l) { return l[0] === id || l[1] === id; })) return true;
    return state.blocks.some(function (b) {
      if (b.id === id) return true;
      return b.runs.some(function (r) { return r.w === id; });
    });
  }
  function newBlockId() {
    var i = 1, id;
    do { id = 'b' + i; i++; } while (hasId(id));
    return id;
  }
  function newWordId(text) {
    var base = 'w-' + slug(text), id = base, i = 2;
    while (hasId(id)) { id = base + '-' + i; i++; }
    return id;
  }

  function hint(msg) {
    var h = $('#hint');
    h.textContent = msg;
    h.classList.add('show');
    clearTimeout(h._t);
    h._t = setTimeout(function () { h.classList.remove('show'); }, 4000);
  }

  function byId(id) {
    for (var i = 0; i < state.blocks.length; i++) if (state.blocks[i].id === id) return state.blocks[i];
    return null;
  }
  function cur() { return byId(state.sel); }

  /* блок, в котором стоит курсор (надёжнее, чем «последний клик») */
  function activeBlock() {
    var sel = window.getSelection();
    if (sel && sel.rangeCount) {
      var node = sel.getRangeAt(0).startContainer;
      var el = node.nodeType === 1 ? node : node.parentNode;
      if (el && el.closest) {
        var blk = el.closest('.blk');
        if (blk) { state.sel = blk.getAttribute('data-id'); return byId(state.sel); }
      }
    }
    return cur();
  }
  function plainLen(runs) { return runs.reduce(function (n, r) { return n + r.t.length; }, 0); }
  function runsText(runs) { return runs.map(function (r) { return r.t; }).join(''); }

  function trimRuns(runs) {
    var out = runs.map(function (r) { return { t: r.t, b: !!r.b, w: r.w || false }; });
    if (out.length) {
      out[0].t = out[0].t.replace(/^\s+/, '');
      out[out.length - 1].t = out[out.length - 1].t.replace(/\s+$/, '');
    }
    return out.filter(function (r) { return r.t.length; });
  }

  /* ================= модель <- DOM ================= */

  function getRuns(el) {
    var runs = [];
    (function walk(node, bold, word) {
      var kids = node.childNodes, i, n;
      for (i = 0; i < kids.length; i++) {
        n = kids[i];
        if (n.nodeType === 3) {
          if (n.nodeValue) runs.push({ t: n.nodeValue.replace(/\s+/g, ' '), b: bold, w: word });
        } else if (n.nodeType === 1) {
          if (n.tagName === 'BR') { runs.push({ t: ' ', b: bold, w: word }); continue; }
          var isB = bold || n.tagName === 'B' || n.tagName === 'STRONG';
          var isW = (n.classList && n.classList.contains('w')) ? (n.getAttribute('data-id') || true) : word;
          walk(n, isB, isW);
        }
      }
    })(el, false, false);
    var out = [], i, last;
    for (i = 0; i < runs.length; i++) {
      last = out[out.length - 1];
      if (last && last.b === runs[i].b && last.w === runs[i].w) last.t += runs[i].t;
      else out.push({ t: runs[i].t, b: runs[i].b, w: runs[i].w });
    }
    if (out.length) {
      out[0].t = out[0].t.replace(/^\s+/, '');
      out[out.length - 1].t = out[out.length - 1].t.replace(/\s+$/, '');
    }
    return out.filter(function (r) { return r.t.length; });
  }

  function runsToHtml(runs) {
    return runs.map(function (r) {
      var h = esc(r.t);
      if (r.b) h = '<b>' + h + '</b>';
      if (r.w) h = '<span class="w" data-id="' + esc(r.w) + '">' + h + '</span>';
      return h;
    }).join('');
  }

  function caretOffset(el) {
    var sel = window.getSelection();
    if (!sel || !sel.rangeCount) return null;
    var r = sel.getRangeAt(0);
    if (!el.contains(r.startContainer)) return null;
    var pre = document.createRange();
    pre.selectNodeContents(el);
    pre.setEnd(r.startContainer, r.startOffset);
    return pre.toString().length;
  }

  function selRange(el) {
    var sel = window.getSelection();
    if (!sel || !sel.rangeCount) return null;
    var r = sel.getRangeAt(0);
    if (!el.contains(r.startContainer) || !el.contains(r.endContainer)) return null;
    var pre = document.createRange();
    pre.selectNodeContents(el);
    pre.setEnd(r.startContainer, r.startOffset);
    var a = pre.toString().length;
    pre.setEnd(r.endContainer, r.endOffset);
    var b = pre.toString().length;
    return { start: Math.min(a, b), end: Math.max(a, b) };
  }

  function setSelOffsets(el, a, b) {
    var range = document.createRange();
    var walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT, null);
    var acc = 0, node, sa = null, sb = null;
    while ((node = walker.nextNode())) {
      var len = node.nodeValue.length;
      if (sa === null && acc + len >= a) { range.setStart(node, Math.max(0, a - acc)); sa = true; }
      if (sb === null && acc + len >= b) { range.setEnd(node, Math.max(0, b - acc)); sb = true; break; }
      acc += len;
    }
    if (sa === null) { range.selectNodeContents(el); range.collapse(false); }
    else if (sb === null) { range.setEnd(el, el.childNodes.length); }
    var sel = window.getSelection();
    sel.removeAllRanges();
    sel.addRange(range);
  }

  /* ================= операции над runs ================= */

  function splitRunsAt(runs, off) {
    var out = [], n = 0;
    runs.forEach(function (r) {
      var s = n, e = n + r.t.length;
      n = e;
      if (off > s && off < e) {
        var k = off - s;
        out.push({ t: r.t.slice(0, k), b: r.b, w: r.w });
        out.push({ t: r.t.slice(k), b: r.b, w: r.w });
      } else out.push({ t: r.t, b: r.b, w: r.w });
    });
    return out;
  }

  function applyRange(runs, a, b, fn) {
    runs = splitRunsAt(runs, a);
    runs = splitRunsAt(runs, b);
    var n = 0;
    return runs.map(function (r) {
      var s = n, e = n + r.t.length;
      n = e;
      return (s >= a && e <= b) ? fn({ t: r.t, b: r.b, w: r.w }) : r;
    });
  }

  function runsInside(runs, a, b) {
    var n = 0, out = [];
    runs.forEach(function (r) {
      var s = n, e = n + r.t.length;
      n = e;
      if (e > a && s < b) out.push(r);
    });
    return out;
  }

  function sliceRuns(runs, a, b) {
    var n = 0, out = '';
    runs.forEach(function (r) {
      var s = n, e = n + r.t.length;
      n = e;
      var from = Math.max(a, s), to = Math.min(b, e);
      if (to > from) out += r.t.slice(from - s, to - s);
    });
    return out;
  }

  function splitRuns(runs, off) {
    var a = [], b = [], n = 0;
    runs.forEach(function (r) {
      var s = n, e = n + r.t.length;
      n = e;
      if (e <= off) a.push({ t: r.t, b: r.b, w: r.w });
      else if (s >= off) b.push({ t: r.t, b: r.b, w: r.w });
      else {
        var k = off - s;
        a.push({ t: r.t.slice(0, k), b: r.b, w: r.w });
        b.push({ t: r.t.slice(k), b: r.b, w: r.w });
      }
    });
    return [a, b];
  }

  /* ================= отрисовка ================= */

  function draw() {
    var old = dg.querySelectorAll('svg.arrows'), i;
    for (i = 0; i < old.length; i++) old[i].remove();
    dg.setAttribute('data-links', JSON.stringify(state.links));
    if (runEngine) { try { runEngine(); } catch (e) { console.warn('arrows', e); } }
  }

  function render() {
    dg.setAttribute('data-links', JSON.stringify(state.links));
    dg.innerHTML = state.blocks.map(function (b) {
      return '<div class="row" data-lv="' + b.lv + '"><span class="blk' + (b.id === state.sel ? ' sel' : '') +
             '" data-id="' + b.id + '" contenteditable="true" spellcheck="false">' + runsToHtml(b.runs) + '</span></div>';
    }).join('');
    $('#pv-title').textContent = state.title;
    $('#pv-src').textContent = state.src ? '«' + state.src + '»' : '';
    $('#pv-cap').textContent = state.caption;
    draw();
    if (state.focus) {
      var el = dg.querySelector('[data-id="' + state.focus + '"]');
      if (el) { el.focus(); if (state.caret !== null) setSelOffsets(el, state.caret, state.caret); }
    }
  }

  function markSel() {
    var els = dg.querySelectorAll('.blk'), i;
    for (i = 0; i < els.length; i++) els[i].classList.toggle('sel', els[i].getAttribute('data-id') === state.sel);
  }

  function scheduleDraw() { clearTimeout(timer); timer = setTimeout(draw, 250); }

  /* ================= история ================= */

  function snap() {
    return JSON.stringify({ title: state.title, src: state.src, caption: state.caption, blocks: state.blocks, links: state.links });
  }
  function push() {
    history.push(snap());
    if (history.length > 200) history.shift();
    future.length = 0;
  }
  function applySnapshot(s) {
    var o = JSON.parse(s);
    state.title = o.title; state.src = o.src; state.caption = o.caption;
    state.blocks = o.blocks; state.links = o.links;
    state.sel = state.focus = null; state.caret = null;
    $('#title').value = state.title; $('#src').value = state.src; $('#cap').value = state.caption;
    render(); save();
  }
  function undo() { if (!history.length) return hint('Отменять нечего.'); future.push(snap()); applySnapshot(history.pop()); }
  function redo() { if (!future.length) return hint('Возвращать нечего.'); history.push(snap()); applySnapshot(future.pop()); }

  /* ================= разбор текста ================= */

  function parseText(t, byPunct) {
    t = String(t).replace(/\s+/g, ' ').trim();
    t = t.replace(/^[«"']+/, '').replace(/[»"']+$/, '').trim();
    if (!byPunct) return [t];
    var parts = [], cur = '', i, ch;
    for (i = 0; i < t.length; i++) {
      ch = t.charAt(i);
      cur += ch;
      if (ch === '.' || ch === ',' || ch === ';' || ch === ':') { parts.push(cur.trim()); cur = ''; }
    }
    if (cur.trim()) parts.push(cur.trim());
    return parts.filter(function (s) { return s.length; });
  }

  function rebuild(byPunct) {
    var text = $('#src').value;
    if (!text.trim()) return hint('Сначала вставьте текст в поле слева.');
    push();
    state.src = String(text).replace(/^[«"']+/, '').replace(/[»"']+$/, '').trim();
    state.blocks = [];
    state.links = [];
    parseText(text, byPunct).forEach(function (t) {
      state.blocks.push({ id: newBlockId(), lv: 0, runs: [{ t: t, b: false, w: false }] });
    });
    state.sel = state.focus = state.blocks.length ? state.blocks[0].id : null;
    state.caret = null;
    render(); save();
    hint('Готово: блоков ' + state.blocks.length + '. Дальше — уровни и стрелки.');
  }

  /* ================= правки ================= */

  function focusBlock(id, caret) {
    state.sel = state.focus = id;
    state.caret = (caret === undefined ? null : caret);
  }

  function splitBlock() {
    var b = activeBlock();
    if (!b) return hint('Кликните по блоку, который надо разделить.');
    var el = dg.querySelector('[data-id="' + b.id + '"]');
    var off = caretOffset(el);
    if (off === null) return hint('Поставьте курсор в текст блока.');
    if (off <= 0 || off >= plainLen(b.runs)) return hint('Курсор должен стоять внутри текста (не в начале и не в конце).');
    push();
    var parts = splitRuns(b.runs, off);
    b.runs = trimRuns(parts[0]);
    var nb = { id: newBlockId(), lv: b.lv, runs: trimRuns(parts[1]) };
    state.blocks.splice(state.blocks.indexOf(b) + 1, 0, nb);
    focusBlock(nb.id, 0);
    render(); save();
  }

  function mergePrev() {
    var b = activeBlock();
    if (!b) return hint('Кликните по блоку.');
    var i = state.blocks.indexOf(b);
    if (i <= 0) return hint('Это первый блок — склеивать не с чем.');
    push();
    var p = state.blocks[i - 1];
    var last = p.runs[p.runs.length - 1], first = b.runs[0];
    if (last && first && !/\s$/.test(last.t) && !/^\s/.test(first.t)) last.t += ' ';
    p.runs = p.runs.concat(b.runs);
    state.links = state.links.map(function (l) { return [l[0] === b.id ? p.id : l[0], l[1]]; })
                             .filter(function (l) { return l[0] !== l[1]; });
    state.blocks.splice(i, 1);
    focusBlock(p.id, null);
    render(); save();
  }

  function level(d) {
    var b = activeBlock();
    if (!b) return hint('Кликните по блоку.');
    var nl = Math.max(0, Math.min(6, b.lv + d));
    if (nl === b.lv) return hint(nl === 0 ? 'Ниже нуля нельзя.' : 'Выше шестого уровня не нужно.');
    push();
    b.lv = nl;
    focusBlock(b.id, state.caret);
    render(); save();
  }

  function toggleBold() {
    var b = activeBlock();
    if (!b) return hint('Кликните по блоку.');
    var el = dg.querySelector('[data-id="' + b.id + '"]');
    var r = selRange(el);
    if (!r || r.start === r.end) return hint('Выделите слово (слова) внутри блока — мышью или Shift+стрелками.');
    push();
    var inside = runsInside(b.runs, r.start, r.end);
    var allBold = inside.length > 0 && inside.every(function (x) { return x.b; });
    b.runs = applyRange(b.runs, r.start, r.end, function (x) { x.b = !allBold; return x; });
    focusBlock(b.id, r.end);
    render();
    setSelOffsets(dg.querySelector('[data-id="' + b.id + '"]'), r.start, r.end);
    save();
  }

  function markWord() {
    var b = activeBlock();
    if (!b) return hint('Кликните по блоку.');
    var el = dg.querySelector('[data-id="' + b.id + '"]');
    var r = selRange(el);
    if (!r || r.start === r.end) return hint('Выделите слово, к которому должна вести стрелка.');
    push();
    var inside = runsInside(b.runs, r.start, r.end);
    var allMarked = inside.length > 0 && inside.every(function (x) { return x.w; });
    var ids = inside.map(function (x) { return x.w; }).filter(Boolean);
    var id = allMarked ? false : newWordId(sliceRuns(b.runs, r.start, r.end));
    b.runs = applyRange(b.runs, r.start, r.end, function (x) { x.w = id; return x; });
    if (allMarked) state.links = state.links.filter(function (l) { return ids.indexOf(l[1]) < 0; });
    focusBlock(b.id, r.end);
    render();
    setSelOffsets(dg.querySelector('[data-id="' + b.id + '"]'), r.start, r.end);
    save();
  }

  function clearArm() {
    state.arm = null;
    document.body.classList.remove('arm');
    $('#btn-link').classList.remove('on');
  }

  function setArm(id) {
    if (!id) return hint('Сначала кликните по подчинённому блоку.');
    if (state.arm === id) { clearArm(); return; }
    state.arm = id;
    document.body.classList.add('arm');
    $('#btn-link').classList.add('on');
    hint('Связываем блок ' + id + ': теперь кликните по главному блоку или слову-цели.');
  }

  function addLink(from, to) {
    if (from === to) return hint('Блок не может ссылаться сам на себя.');
    if (state.links.some(function (l) { return l[0] === from && l[1] === to; })) return hint('Такая связь уже есть.');
    push();
    state.links.push([from, to]);
    render(); save();
    hint('Связь ' + from + ' → ' + to + ' добавлена.');
  }

  function unlink() {
    var b = cur();
    if (!b) return hint('Кликните по подчинённому блоку.');
    if (!state.links.some(function (l) { return l[0] === b.id; })) return hint('У блока нет исходящих стрелок.');
    push();
    state.links = state.links.filter(function (l) { return l[0] !== b.id; });
    render(); save();
  }

  /* ================= проверки ================= */

  function normCheck(s) {
    return String(s)
      .replace(/[«»"']/g, '')
      .replace(/\s+/g, ' ')
      .replace(/\s+([,.;:!?])/g, '$1')
      .trim()
      .replace(/(^|\s)\d{1,2}(?=\s)/g, '$1')
      .replace(/\s+/g, ' ')
      .trim();
  }

  function uniq(a) { return a.filter(function (v, i) { return a.indexOf(v) === i; }); }

  function check() {
    var msgs = [];
    if (!state.blocks.length) { showCheck([{ ok: false, m: 'Блоков нет — нажмите «Разобрать».' }]); return; }

    var got = normCheck(state.blocks.map(function (b) { return runsText(b.runs); }).join(' '));
    var want = normCheck(state.src);
    if (got !== want) {
      var i = 0;
      var n = Math.max(got.length, want.length);
      while (i < n && got.charAt(i) === want.charAt(i)) i++;
      msgs.push({ ok: false, m: 'Текст блоков не совпадает с исходником (позиция ' + i + '):<br>в блоках: «' + esc(got.substr(Math.max(0, i - 30), 60)) + '»<br>в источнике: «' + esc(want.substr(Math.max(0, i - 30), 60)) + '»' });
    } else msgs.push({ ok: true, m: 'Текст блоков совпадает с исходным — пропусков нет.' });

    var ell = state.blocks.filter(function (b) { return /…|\.\.\./.test(runsText(b.runs)); });
    msgs.push(ell.length ? { ok: false, m: 'Многоточие в блоках: ' + ell.map(function (b) { return b.id; }).join(', ') + ' — запрещено.' }
                         : { ok: true, m: 'Многоточий нет.' });

    var empty = state.blocks.filter(function (b) { return !runsText(b.runs).trim(); });
    msgs.push(empty.length ? { ok: false, m: 'Пустые блоки: ' + empty.map(function (b) { return b.id; }).join(', ') + ' — текст потерян.' }
                           : { ok: true, m: 'Пустых блоков нет.' });

    var orphan = state.links.filter(function (l) { return !dg.querySelector('[data-id="' + l[1] + '"]'); });
    msgs.push(orphan.length ? { ok: false, m: 'Стрелки без цели: ' + JSON.stringify(orphan) }
                            : { ok: true, m: 'У каждой стрелки цель на месте.' });

    if (state.arm) msgs.push({ ok: false, m: 'Режим связи не завершён: выберите цель или нажмите «Связать» снова.' });

    /* геометрия стрелок */
    var svg = dg.querySelector('svg.arrows');
    var lines = svg ? [].slice.call(svg.querySelectorAll('line')) : [];
    var heads = svg ? [].slice.call(svg.querySelectorAll('path')) : [];
    var box = dg.getBoundingClientRect();
    var rects = [].slice.call(dg.querySelectorAll('.blk')).map(function (el) {
      var r = el.getBoundingClientRect();
      return { id: el.getAttribute('data-id'), l: r.left - box.left, t: r.top - box.top, r: r.right - box.left, b: r.bottom - box.top };
    });
    var words = [].slice.call(dg.querySelectorAll('.w')).map(function (el) {
      var r = el.getBoundingClientRect();
      return { id: el.getAttribute('data-id'), l: r.left - box.left };
    });

    if (state.links.length && !lines.length) msgs.push({ ok: false, m: 'Стрелки не отрисованы (скрипт стрелок не сработал).' });

    var cross = [];
    lines.forEach(function (ln) {
      var x1 = +ln.getAttribute('x1'), y1 = +ln.getAttribute('y1'), x2 = +ln.getAttribute('x2'), y2 = +ln.getAttribute('y2');
      rects.forEach(function (b) {
        if (Math.abs(x1 - x2) < 0.01) {
          if (x1 > b.l + 2 && x1 < b.r - 2 && Math.min(y1, y2) < b.b - 2 && Math.max(y1, y2) > b.t + 2) cross.push(b.id);
        } else if (Math.abs(y1 - y2) < 0.01) {
          if (y1 > b.t + 2 && y1 < b.b - 2 && Math.min(x1, x2) < b.r - 2 && Math.max(x1, x2) > b.l + 2) cross.push(b.id);
        }
      });
    });
    msgs.push(cross.length ? { ok: false, m: 'Стрелки задевают блоки: ' + uniq(cross).join(', ') + ' (проверьте уровни — возможно, дело в них).' }
                           : { ok: true, m: 'Стрелки не пересекают блоки.' });

    var misses = [];
    heads.forEach(function (p) {
      var m = /M(-?[\d.]+),(-?[\d.]+)/.exec(p.getAttribute('d') || '');
      if (!m) return;
      var hx = +m[1];
      if (!words.some(function (w) { return Math.abs(hx - (w.l - 9)) < 1.5; })) misses.push(hx.toFixed(1));
    });
    if (state.links.length) {
      msgs.push(misses.length ? { ok: false, m: 'Наконечники не у слов-целей (x = ' + uniq(misses).join(', ') + ').' }
                              : { ok: true, m: 'Все наконечники упираются в слова-цели.' });
    }

    var noLink = state.blocks.length > 1 ? state.blocks.filter(function (b) {
      return !state.links.some(function (l) { return l[0] === b.id; }) && b.lv > 0;
    }) : [];
    if (noLink.length) msgs.push({ ok: true, info: true, m: 'Без исходящей стрелки: ' + noLink.map(function (b) { return b.id; }).join(', ') + '. Это нормально, если блок — продолжение верхнего.' });

    showCheck(msgs);
  }

  function showCheck(msgs) {
    var box = $('#checks');
    box.classList.add('show');
    box.innerHTML = '<b>Проверка</b><ul>' + msgs.map(function (x) {
      var cls = x.info ? 'info' : (x.ok ? 'ok' : 'bad');
      var mark = x.info ? '• ' : (x.ok ? '✓ ' : '⚠ ');
      return '<li class="' + cls + '">' + mark + x.m + '</li>';
    }).join('') + '</ul>';
  }

  /* ================= экспорт / импорт / сохранение ================= */

  function toHtml() {
    var css = document.getElementById('dg-css').textContent;
    var rows = state.blocks.map(function (b) {
      return '    <div class="row" data-lv="' + b.lv + '"><span class="blk" data-id="' + b.id + '">' + runsToHtml(b.runs) + '</span></div>';
    }).join('\n');
    var src = state.src ? '    <p class="src">«' + esc(state.src) + '»</p>\n' : '';
    var cap = state.caption ? '  <p class="cap">' + esc(state.caption) + '</p>\n' : '';
    return '<!doctype html>\n<html lang="ru">\n<head>\n<meta charset="utf-8">\n' +
      '<title>' + esc(state.title || 'Блочная диаграмма') + ' — блочная диаграмма</title>\n<style>' + css + '\n</style>\n</head>\n<body>\n<div class="wrap">\n\n' +
      '  <header>\n    <h1>' + esc(state.title || '') + '</h1>\n' + src + '  </header>\n\n' +
      '  <div class="dg" data-links=\'' + JSON.stringify(state.links) + '\'>\n' + rows + '\n  </div>\n' + cap +
      '\n</div>\n\n<' + 'script>\n' + engineSrc + '\n<\/script>\n</body>\n</html>\n';
  }

  function download() {
    if (!state.blocks.length) return hint('Нечего сохранять: сначала «Разобрать».');
    var blob = new Blob([toHtml()], { type: 'text/html;charset=utf-8' });
    var a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = (state.title || 'диаграмма').replace(/[\\/:*?"<>|]/g, ' ') + '-диаграмма.html';
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(function () { URL.revokeObjectURL(a.href); }, 2000);
    hint('Файл сохранён. Его можно положить в папку «разборы».');
  }

  function importHtml(text) {
    var doc = new DOMParser().parseFromString(text, 'text/html');
    var d = doc.querySelector('.dg');
    if (!d) throw new Error('в файле нет блока .dg');
    var links = [];
    try { links = JSON.parse(d.getAttribute('data-links') || '[]'); } catch (e) { links = []; }
    var blocks = [].slice.call(d.querySelectorAll('.row')).map(function (rw) {
      var blk = rw.querySelector('.blk');
      return { id: blk.getAttribute('data-id') || '', lv: parseInt(rw.getAttribute('data-lv') || '0', 10) || 0, runs: getRuns(blk) };
    }).filter(function (b) { return b.id; });
    if (!blocks.length) throw new Error('в файле не нашлось блоков');
    push();
    state.blocks = blocks;
    state.links = links.filter(function (l) { return l.length === 2; });
    var h1 = doc.querySelector('h1'), srcEl = doc.querySelector('.src'), capEl = doc.querySelector('.cap');
    state.title = h1 ? h1.textContent.trim() : '';
    state.src = srcEl ? srcEl.textContent.trim().replace(/^[«"']+/, '').replace(/[»"']+$/, '').trim() : '';
    state.caption = capEl ? capEl.textContent.trim() : '';
    state.sel = state.focus = blocks[0].id;
    state.caret = null;
    $('#title').value = state.title; $('#src').value = state.src; $('#cap').value = state.caption;
    render(); save();
    hint('Импортировано: блоков ' + blocks.length + ', стрелок ' + state.links.length + '.');
  }

  function save() {
    clearTimeout(timerSave);
    timerSave = setTimeout(function () {
      try { localStorage.setItem(STORE, JSON.stringify({ title: state.title, src: state.src, caption: state.caption, blocks: state.blocks, links: state.links })); }
      catch (e) { /* приватный режим — просто не сохраняем */ }
    }, 300);
  }

  function load() {
    var raw = null;
    try { raw = localStorage.getItem(STORE); } catch (e) { raw = null; }
    if (raw) {
      try {
        var o = JSON.parse(raw);
        state.title = o.title || ''; state.src = o.src || ''; state.caption = o.caption || '';
        state.blocks = o.blocks || []; state.links = o.links || [];
        $('#title').value = state.title; $('#src').value = state.src; $('#cap').value = state.caption;
        render();
        hint('Черновик восстановлен. «Начать заново» — очистить.');
        return;
      } catch (e) { /* игнорируем битый черновик */ }
    }
    $('#title').value = state.title = 'Колоссянам 1:9–14';
    render();
  }

  /* ================= события ================= */

  dg.addEventListener('mousedown', function (e) {
    var blk = e.target.closest ? e.target.closest('.blk') : null;
    var row = e.target.closest ? e.target.closest('.row') : null;
    if (state.arm) {
      e.preventDefault();
      var w = e.target.closest ? e.target.closest('.w') : null;
      var target = null;
      if (w && blk && blk.getAttribute('data-id') !== state.arm) target = w.getAttribute('data-id');
      else if (blk && blk.getAttribute('data-id') !== state.arm) target = blk.getAttribute('data-id');
      if (!target) { hint('Цель должна быть в другом блоке (или это слово-цель).'); return; }
      addLink(state.arm, target);
      clearArm();
      return;
    }
    if (blk) { state.sel = blk.getAttribute('data-id'); markSel(); }
    else if (row && row.querySelector('.blk')) { state.sel = row.querySelector('.blk').getAttribute('data-id'); markSel(); e.preventDefault(); }
  });

  dg.addEventListener('input', function (e) {
    var el = e.target.closest ? e.target.closest('.blk') : null;
    if (!el) return;
    var b = byId(el.getAttribute('data-id'));
    if (!b) return;
    b.runs = getRuns(el);
    state.sel = state.focus = b.id;
    state.caret = caretOffset(el);
    scheduleDraw(); save();
  });

  dg.addEventListener('paste', function (e) {
    e.preventDefault();
    var t = (e.clipboardData || window.clipboardData).getData('text') || '';
    document.execCommand('insertText', false, t.replace(/\s+/g, ' '));
  });

  dg.addEventListener('keydown', function (e) {
    var k = e.key;
    if (k === 'Enter') { e.preventDefault(); splitBlock(); return; }
    if (k === 'ArrowLeft' && e.altKey) { e.preventDefault(); level(-1); return; }
    if (k === 'ArrowRight' && e.altKey) { e.preventDefault(); level(1); return; }
    if ((k === 'b' || k === 'B' || k === 'и' || k === 'И') && (e.ctrlKey || e.metaKey)) { e.preventDefault(); toggleBold(); return; }
    if ((k === 'z' || k === 'Z' || k === 'я' || k === 'Я') && (e.ctrlKey || e.metaKey)) { e.preventDefault(); if (e.shiftKey) redo(); else undo(); return; }
    if (k === 'Escape' && state.arm) { e.preventDefault(); clearArm(); }
  });

  /* клик по кнопке тулбара не должен отбирать фокус и гасить выделение в блоке */
  $('#toolbar').addEventListener('mousedown', function (e) {
    if (e.target.closest && e.target.closest('button')) e.preventDefault();
  });

  /* запоминаем последний блок, в котором было выделение: так «Связать» и «Жирный»
     работают, даже если фокус формально уже ушёл с блока */
  document.addEventListener('selectionchange', function () {
    var sel = window.getSelection();
    if (!sel || !sel.rangeCount) return;
    var node = sel.getRangeAt(0).startContainer;
    var el = node.nodeType === 1 ? node : node.parentNode;
    if (!el || !el.closest) return;
    var blk = el.closest('.blk');
    if (!blk || !dg.contains(blk)) return;
    var id = blk.getAttribute('data-id');
    if (id && id !== state.sel) { state.sel = id; markSel(); }
  });

  $('#btn-split').onclick = splitBlock;
  $('#btn-merge').onclick = mergePrev;
  $('#btn-level-down').onclick = function () { level(-1); };
  $('#btn-level-up').onclick = function () { level(1); };
  $('#btn-bold').onclick = toggleBold;
  $('#btn-word').onclick = markWord;
  $('#btn-link').onclick = function () {
    var b = activeBlock();
    setArm(b ? b.id : state.sel);
  };
  $('#btn-unlink').onclick = unlink;
  $('#btn-undo').onclick = undo;
  $('#btn-redo').onclick = redo;
  $('#btn-check').onclick = check;
  $('#btn-export').onclick = download;
  $('#btn-print').onclick = function () { window.print(); };

  $('#btn-linksview').onclick = function () {
    document.body.classList.toggle('show-links');
    this.classList.toggle('on', document.body.classList.contains('show-links'));
  };

  $('#btn-parse').onclick = function () { rebuild($('#by-punct').checked); };
  $('#btn-one').onclick = function () { rebuild(false); };

  $('#btn-reset').onclick = function () {
    if (!confirm('Очистить всё и начать заново?')) return;
    push();
    state.blocks = []; state.links = []; state.sel = state.focus = null; state.caret = null;
    state.title = ''; state.caption = '';
    $('#title').value = ''; $('#cap').value = '';
    render(); save();
  };

  $('#btn-import').onclick = function () { $('#file').click(); };
  $('#file').onchange = function (e) {
    var f = e.target.files[0];
    if (!f) return;
    var fr = new FileReader();
    fr.onload = function () {
      try { importHtml(String(fr.result)); }
      catch (err) { hint('Не получилось импортировать: ' + err.message); }
      e.target.value = '';
    };
    fr.readAsText(f, 'utf-8');
  };

  $('#title').oninput = function () { state.title = this.value; $('#pv-title').textContent = state.title; save(); };
  $('#cap').oninput = function () { state.caption = this.value; $('#pv-cap').textContent = state.caption; save(); };
  $('#src').oninput = function () {
    state.src = this.value.replace(/^[«"']+/, '').replace(/[»"']+$/, '').trim();
    $('#pv-src').textContent = state.src ? '«' + state.src + '»' : '';
    save();
  };

  window.addEventListener('resize', function () { clearTimeout(timer); timer = setTimeout(draw, 150); });

  load();
  if (!state.blocks.length) hint('Вставьте текст слева и нажмите «Разобрать».');

  /* отладочный доступ для автотестов и ручной консоли */
  window.__editor = {
    state: state, render: render, draw: draw, rebuild: rebuild, toHtml: toHtml, check: check,
    undo: undo, redo: redo, splitBlock: splitBlock, mergePrev: mergePrev, level: level,
    toggleBold: toggleBold, markWord: markWord, addLink: addLink, unlink: unlink, save: save
  };
})();
</script>
</body>
</html>
