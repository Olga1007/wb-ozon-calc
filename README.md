<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0b1220">
<title>Калькулятор юнит-экономики WB и Ozon</title>
<style>
:root{
  --bg:#0b1220;
  --bg2:#111a2e;
  --card:#151f36;
  --card2:#1a2742;
  --line:#24324f;
  --txt:#e8eefc;
  --muted:#8fa0c4;
  --accent:#7c5cff;
  --accent2:#5b8cff;
  --green:#22c55e;
  --yellow:#f59e0b;
  --red:#ef4444;
  --radius:16px;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0}
body{
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,Arial,sans-serif;
  background:radial-gradient(1200px 600px at 50% -100px,#1b2a4d 0%,var(--bg) 60%);
  color:var(--txt);
  min-height:100vh;
  padding-bottom:260px;
}
.wrap{max-width:520px;margin:0 auto;padding:12px 12px 260px}

/* ---------- Header ---------- */
header{
  display:flex;align-items:center;justify-content:space-between;
  padding:10px 4px 14px;
}
.logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:16px;letter-spacing:.2px}
.logo .dot{
  width:34px;height:34px;border-radius:11px;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  display:flex;align-items:center;justify-content:center;font-size:17px;
  box-shadow:0 6px 18px rgba(124,92,255,.35);
}
.pro-badge{
  font-size:11px;font-weight:800;letter-spacing:.6px;
  padding:6px 10px;border-radius:999px;
  border:1px solid var(--line);color:var(--muted);
  background:rgba(255,255,255,.03);
  transition:.2s;
}
.pro-badge.on{
  color:#0b1220;background:linear-gradient(135deg,#ffd76a,#ffb020);
  border-color:transparent;box-shadow:0 6px 18px rgba(255,176,32,.35);
}

/* ---------- Разделы приложения ---------- */
.section-switch{
  display:grid;grid-template-columns:1fr 1fr;gap:8px;
  background:var(--bg2);padding:6px;border-radius:16px;
  border:1px solid var(--line);
  margin-bottom:12px;
  position:sticky;top:8px;z-index:30;
  backdrop-filter:blur(8px);
}
.section-switch button{
  border:0;background:transparent;color:var(--muted);
  font-weight:800;font-size:13px;padding:11px 6px;border-radius:12px;
  cursor:pointer;transition:.18s;display:flex;align-items:center;justify-content:center;gap:6px;
}
.section-switch button.active{
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  color:#fff;box-shadow:0 6px 18px rgba(124,92,255,.32);
}

/* ---------- Tabs (платформы) ---------- */
.tabs{
  display:grid;grid-template-columns:1fr 1fr;gap:8px;
  background:var(--bg2);padding:6px;border-radius:16px;
  border:1px solid var(--line);
  position:sticky;top:62px;z-index:20;
  backdrop-filter:blur(8px);
}
.tab{
  display:flex;align-items:center;justify-content:center;gap:8px;
  padding:12px 8px;border-radius:12px;cursor:pointer;
  font-weight:700;font-size:14px;color:var(--muted);
  transition:.18s;user-select:none;
}
.tab.active{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;box-shadow:0 6px 18px rgba(124,92,255,.32)}
.tab .lock{font-size:13px;opacity:.9}

/* ---------- Cards ---------- */
.card{
  background:linear-gradient(180deg,var(--card),var(--card2));
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:14px 14px 16px;
  margin-top:12px;
  box-shadow:0 10px 30px rgba(0,0,0,.22);
}
.card-title{
  font-size:12px;font-weight:800;letter-spacing:1.1px;
  text-transform:uppercase;color:var(--muted);
  margin:0 0 12px;display:flex;align-items:center;gap:8px;
}
.card-title .pill{
  margin-left:auto;font-size:10px;letter-spacing:.5px;
  background:linear-gradient(135deg,#ffd76a,#ffb020);color:#0b1220;
  padding:4px 8px;border-radius:999px;font-weight:900;
}

/* ---------- Field ---------- */
.field{margin-bottom:16px}
.field:last-child{margin-bottom:0}
.field-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;gap:10px}
.field-label{font-size:13px;font-weight:600;color:#cfdaf3}
.field-label .hint{color:var(--muted);font-weight:500;font-size:11px;display:block;margin-top:2px}

.num-box{
  display:flex;align-items:center;gap:6px;
  background:#0e1729;border:1px solid var(--line);border-radius:11px;
  padding:0 8px;min-width:104px;
}
.num-box input{
  width:100%;background:transparent;border:0;outline:0;color:var(--txt);
  font-size:15px;font-weight:800;text-align:right;padding:9px 2px;
  font-variant-numeric:tabular-nums;
}
.num-box .unit{font-size:12px;color:var(--muted);font-weight:700}

input[type=range]{
  -webkit-appearance:none;appearance:none;width:100%;height:6px;border-radius:99px;
  background:linear-gradient(90deg,var(--accent) 0%,var(--accent2) var(--p,50%),#22314f var(--p,50%));
  outline:none;margin:6px 0 0;
}
input[type=range]::-webkit-slider-thumb{
  -webkit-appearance:none;width:22px;height:22px;border-radius:50%;
  background:#fff;border:4px solid var(--accent);
  box-shadow:0 4px 12px rgba(124,92,255,.5);cursor:pointer;
}
input[type=range]::-moz-range-thumb{
  width:22px;height:22px;border-radius:50%;background:#fff;
  border:4px solid var(--accent);box-shadow:0 4px 12px rgba(124,92,255,.5);cursor:pointer;
}

/* ---------- Segmented (tax) ---------- */
.seg{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;background:#0e1729;padding:5px;border-radius:12px;border:1px solid var(--line)}
.seg button{
  border:0;background:transparent;color:var(--muted);font-weight:800;font-size:12px;
  padding:10px 4px;border-radius:9px;cursor:pointer;transition:.16s;line-height:1.25;
}
.seg button small{display:block;font-weight:600;font-size:10px;opacity:.75;margin-top:2px}
.seg button.active{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;box-shadow:0 5px 14px rgba(124,92,255,.3)}

/* ---------- Locked block ---------- */
.locked{position:relative;overflow:hidden}
.locked .lock-cover{
  position:absolute;inset:0;z-index:5;
  background:linear-gradient(180deg,rgba(11,18,32,.72),rgba(11,18,32,.94));
  backdrop-filter:blur(5px);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  gap:8px;cursor:pointer;text-align:center;padding:16px;
}
.locked .lock-cover .ic{font-size:26px}
.locked .lock-cover .t{font-weight:800;font-size:14px}
.locked .lock-cover .s{font-size:11.5px;color:var(--muted);max-width:260px;line-height:1.4}
.locked.unlocked .lock-cover{display:none}
.locked.unlocked{opacity:1}

/* ---------- Results (sticky) ---------- */
.results-wrap{
  position:fixed;left:0;right:0;bottom:0;z-index:50;
  padding:8px 12px calc(10px + env(safe-area-inset-bottom));
  background:linear-gradient(180deg,rgba(11,18,32,0),rgba(11,18,32,.92) 35%,#0b1220 100%);
  pointer-events:none;
}
.results{
  pointer-events:auto;max-width:520px;margin:0 auto;
  border-radius:18px;border:1px solid var(--line);
  background:linear-gradient(180deg,#16223c,#121b30);
  box-shadow:0 -8px 40px rgba(0,0,0,.5);
  padding:12px 14px 14px;
  transition:background .25s,border-color .25s;
}
.results.red{background:linear-gradient(180deg,#3a1218,#2a0d12);border-color:#7f1d1d}
.results.yellow{background:linear-gradient(180deg,#3a2c10,#2a200c);border-color:#7c5a12}
.results.green{background:linear-gradient(180deg,#0f3320,#0b2418);border-color:#166534}

.res-top{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.signal{
  font-size:11px;font-weight:900;letter-spacing:.4px;padding:5px 9px;border-radius:999px;
  background:rgba(255,255,255,.12);white-space:nowrap;
}
.results.red .signal{background:#ef4444;color:#fff}
.results.yellow .signal{background:#f59e0b;color:#231a00}
.results.green .signal{background:#22c55e;color:#04170b}
.res-top .main-prof{margin-left:auto;text-align:right}
.res-top .main-prof .lbl{font-size:10.5px;color:var(--muted);letter-spacing:.4px;text-transform:uppercase}
.res-top .main-prof .val{font-size:22px;font-weight:900;font-variant-numeric:tabular-nums;line-height:1.1}

.res-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.res-cell{
  background:rgba(255,255,255,.06);border-radius:12px;padding:9px 11px;
}
.res-cell .lbl{font-size:10.5px;color:var(--muted);letter-spacing:.3px;text-transform:uppercase}
.res-cell .val{font-size:16px;font-weight:900;font-variant-numeric:tabular-nums;margin-top:2px}

.btn{
  display:flex;align-items:center;justify-content:center;gap:8px;
  width:100%;border:0;border-radius:13px;padding:13px;
  font-weight:800;font-size:14px;cursor:pointer;transition:.16s;
}
.btn-primary{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;box-shadow:0 8px 22px rgba(124,92,255,.35)}
.btn-primary:active{transform:scale(.98)}
.btn-ghost{background:rgba(255,255,255,.07);color:var(--txt);border:1px solid var(--line)}
.btn-gold{background:linear-gradient(135deg,#ffd76a,#ffb020);color:#231a00;box-shadow:0 8px 22px rgba(255,176,32,.3)}
.btn:disabled{opacity:.45;cursor:not-allowed}

/* ---------- Saved list ---------- */
.saved-item{
  display:flex;align-items:center;gap:10px;
  background:#0e1729;border:1px solid var(--line);border-radius:12px;
  padding:10px 12px;margin-bottom:8px;
}
.saved-item .info{flex:1;min-width:0}
.saved-item .nm{font-size:13px;font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.saved-item .sub{font-size:11px;color:var(--muted);margin-top:2px}
.saved-item .prof{font-size:14px;font-weight:900;font-variant-numeric:tabular-nums}
.saved-item .del{
  background:transparent;border:0;color:var(--muted);font-size:18px;cursor:pointer;padding:4px 6px;
}

/* ---------- Modal ---------- */
.modal-back{
  position:fixed;inset:0;z-index:100;background:rgba(4,8,16,.72);
  backdrop-filter:blur(6px);display:none;align-items:flex-end;justify-content:center;
}
.modal-back.show{display:flex}
.modal{
  width:100%;max-width:520px;
  background:linear-gradient(180deg,#1b2745,#131c32);
  border:1px solid var(--line);border-bottom:0;
  border-radius:22px 22px 0 0;
  padding:18px 16px calc(20px + env(safe-area-inset-bottom));
  animation:up .25s ease;
}
@keyframes up{from{transform:translateY(30px);opacity:.4}to{transform:translateY(0);opacity:1}}
.modal h3{margin:0 0 6px;font-size:18px;font-weight:900}
.modal p{margin:0 0 14px;font-size:13px;color:var(--muted);line-height:1.5}
.modal .close{
  position:absolute;top:14px;right:14px;background:rgba(255,255,255,.08);
  border:0;color:var(--txt);width:32px;height:32px;border-radius:50%;font-size:16px;cursor:pointer;
}
.code-input{
  width:100%;background:#0e1729;border:1px solid var(--line);border-radius:12px;
  padding:14px;color:var(--txt);font-size:16px;font-weight:800;text-align:center;
  letter-spacing:2px;text-transform:uppercase;outline:0;margin-bottom:10px;
}
.code-input:focus{border-color:var(--accent)}
.err{color:#ff8a8a;font-size:12px;font-weight:700;text-align:center;min-height:16px;margin-bottom:6px}
.ok{color:#7dffb0}

.toast{
  position:fixed;left:50%;bottom:150px;transform:translateX(-50%) translateY(20px);
  background:#1b2745;border:1px solid var(--line);color:var(--txt);
  padding:11px 18px;border-radius:999px;font-size:13px;font-weight:700;
  opacity:0;pointer-events:none;transition:.25s;z-index:200;white-space:nowrap;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ---------- Генератор отзывов ---------- */
.stars-row{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.star-btn{
  position:relative;border:1px solid var(--line);background:#0e1729;
  color:var(--txt);font-weight:800;font-size:12.5px;
  padding:12px 6px;border-radius:12px;cursor:pointer;transition:.16s;
  display:flex;flex-direction:column;align-items:center;gap:4px;line-height:1.2;
}
.star-btn small{font-weight:600;font-size:10px;color:var(--muted)}
.star-btn.active{
  background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;border-color:transparent;
  box-shadow:0 6px 18px rgba(124,92,255,.32);
}
.star-btn.active small{color:rgba(255,255,255,.85)}
.star-btn .lk{position:absolute;top:6px;right:8px;font-size:11px;opacity:.8}

.txt-input{
  width:100%;background:#0e1729;border:1px solid var(--line);border-radius:12px;
  padding:12px 14px;color:var(--txt);font-size:14px;font-weight:600;outline:0;
}
.txt-input:focus{border-color:var(--accent)}
.txt-input::placeholder{color:#5b6d8f;font-weight:500}

.tone-row{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;background:#0e1729;padding:5px;border-radius:12px;border:1px solid var(--line)}
.tone-row button{
  border:0;background:transparent;color:var(--muted);font-weight:800;font-size:11.5px;
  padding:10px 4px;border-radius:9px;cursor:pointer;transition:.16s;line-height:1.2;
}
.tone-row button.active{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;box-shadow:0 5px 14px rgba(124,92,255,.3)}

.reply-box{
  background:#0e1729;border:1px solid var(--line);border-radius:14px;
  padding:14px;min-height:120px;font-size:14px;line-height:1.55;
  color:#dbe6fb;white-space:pre-wrap;word-break:break-word;
}
.reply-box.empty{color:var(--muted);font-size:13px}
.reply-actions{display:grid;grid-template-columns:1fr;gap:8px;margin-top:10px}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="logo">
      <div class="dot">📊</div>
      <div>Юнит-экономика<br><span style="font-size:11px;color:var(--muted);font-weight:600">WB &amp; Ozon</span></div>
    </div>
    <div class="pro-badge" id="proBadge">PRO</div>
  </header>

  <!-- ===== ПЕРЕКЛЮЧАТЕЛЬ РАЗДЕЛОВ ===== -->
  <div class="section-switch">
    <button id="secCalc" class="active">🧮 Калькулятор прибыли</button>
    <button id="secReply">💬 Ответы на отзывы</button>
  </div>

  <!-- =========================================================
       РАЗДЕЛ 1: КАЛЬКУЛЯТОР
  ========================================================= -->
  <div id="calcSection">

    <div class="tabs">
      <div class="tab active" id="tabWB">🟣 Wildberries</div>
      <div class="tab" id="tabOZ">🔵 Ozon <span class="lock">🔒</span></div>
    </div>

    <!-- ===== ОСНОВНЫЕ ПОЛЯ ===== -->
    <div class="card">
      <div class="card-title">Параметры товара</div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Закупочная цена с упаковкой</div>
          <div class="num-box"><input type="number" id="cost" value="800" min="0" step="10"><span class="unit">₽</span></div>
        </div>
        <input type="range" id="costR" min="0" max="10000" step="10" value="800">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Цена на витрине до СПП</div>
          <div class="num-box"><input type="number" id="price" value="2500" min="0" step="10"><span class="unit">₽</span></div>
        </div>
        <input type="range" id="priceR" min="0" max="20000" step="10" value="2500">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Скидка постоянного покупателя (СПП)<span class="hint">уменьшает реальную цену продажи</span></div>
          <div class="num-box"><input type="number" id="spp" value="10" min="0" max="50" step="1"><span class="unit">%</span></div>
        </div>
        <input type="range" id="sppR" min="0" max="50" step="1" value="10">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Комиссия маркетплейса</div>
          <div class="num-box"><input type="number" id="comm" value="18" min="0" max="60" step="0.5"><span class="unit">%</span></div>
        </div>
        <input type="range" id="commR" min="0" max="60" step="0.5" value="18">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Логистика до покупателя</div>
          <div class="num-box"><input type="number" id="logi" value="120" min="0" step="10"><span class="unit">₽</span></div>
        </div>
        <input type="range" id="logiR" min="0" max="1500" step="10" value="120">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Расходы на рекламу (ДРР)<span class="hint">% от реальной цены продажи</span></div>
          <div class="num-box"><input type="number" id="drr" value="8" min="0" max="50" step="0.5"><span class="unit">%</span></div>
        </div>
        <input type="range" id="drrR" min="0" max="50" step="0.5" value="8">
      </div>

      <div class="field">
        <div class="field-label" style="margin-bottom:8px">Налог</div>
        <div class="seg" id="taxSeg">
          <button data-tax="4" class="active">4%<small>Самозанятый</small></button>
          <button data-tax="6">6%<small>УСН Доходы</small></button>
          <button data-tax="7">7%<small>УСН + НДС</small></button>
        </div>
      </div>
    </div>

    <!-- ===== PRO: ВЫКУП ===== -->
    <div class="card locked" id="buyoutCard">
      <div class="card-title">Учёт выкупа <span class="pill">PRO</span></div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Процент выкупа товара</div>
          <div class="num-box"><input type="number" id="buyout" value="80" min="20" max="100" step="1"><span class="unit">%</span></div>
        </div>
        <input type="range" id="buyoutR" min="20" max="100" step="1" value="80">
      </div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Обратная логистика возврата<span class="hint">стоимость за 1 возврат</span></div>
          <div class="num-box"><input type="number" id="backLogi" value="100" min="0" step="10"><span class="unit">₽</span></div>
        </div>
        <input type="range" id="backLogiR" min="0" max="1500" step="10" value="100">
      </div>

      <div class="lock-cover" data-lock>
        <div class="ic">🔒</div>
        <div class="t">Доступно в PRO</div>
        <div class="s">Учёт % выкупа и возвратов делает расчёт прибыли реалистичным</div>
      </div>
    </div>

    <!-- ===== PRO: ОБРАТНЫЙ РАСЧЁТ ===== -->
    <div class="card locked" id="reverseCard">
      <div class="card-title">Обратный расчёт цены <span class="pill">PRO</span></div>

      <div class="field">
        <div class="field-head">
          <div class="field-label">Желаемая чистая прибыль с 1 продажи</div>
          <div class="num-box"><input type="number" id="targetProfit" value="300" min="0" step="10"><span class="unit">₽</span></div>
        </div>
        <input type="range" id="targetProfitR" min="0" max="5000" step="10" value="300">
      </div>

      <div id="reverseOut" style="background:#0e1729;border:1px solid var(--line);border-radius:12px;padding:12px;font-size:13px;color:var(--muted);margin-bottom:10px">
        Необходимая цена продажи: <b id="revPrice" style="color:var(--txt);font-size:16px">—</b>
      </div>

      <button class="btn btn-ghost" id="revBtn">Рассчитать цену</button>

      <div class="lock-cover" data-lock>
        <div class="ic">🔒</div>
        <div class="t">Доступно в PRO</div>
        <div class="s">Подбор цены под желаемую прибыль в один клик</div>
      </div>
    </div>

    <!-- ===== СОХРАНЁННЫЕ ===== -->
    <div class="card locked" id="savedCard">
      <div class="card-title">Сохранённые товары <span class="pill">PRO</span></div>
      <div id="savedList"><div style="font-size:12.5px;color:var(--muted)">Пока ничего не сохранено</div></div>
      <div class="lock-cover" data-lock>
        <div class="ic">🔒</div>
        <div class="t">Доступно в PRO</div>
        <div class="s">Сохраняйте расчёты и сравнивайте товары</div>
      </div>
    </div>

    <div style="height:20px"></div>
  </div>

  <!-- =========================================================
       РАЗДЕЛ 2: ГЕНЕРАТОР ОТВЕТОВ
  ========================================================= -->
  <div id="replySection" style="display:none">

    <div class="card">
      <div class="card-title">Оценка покупателя</div>
      <div class="stars-row" id="starsRow">
        <button class="star-btn active" data-stars="5">⭐⭐⭐⭐⭐<small>5 звёзд · бесплатно</small></button>
        <button class="star-btn" data-stars="4">⭐⭐⭐⭐<small>4 звезды · PRO</small><span class="lk">🔒</span></button>
        <button class="star-btn" data-stars="neg">⚠️<small>1–3 звезды · PRO</small><span class="lk">🔒</span></button>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Данные для ответа</div>

      <div class="field">
        <div class="field-label" style="margin-bottom:6px">Имя покупателя <span style="color:var(--muted);font-weight:500">(необязательно)</span></div>
        <input class="txt-input" id="buyerName" placeholder="Например: Анна" maxlength="40">
      </div>

      <div class="field">
        <div class="field-label" style="margin-bottom:6px">Название товара</div>
        <input class="txt-input" id="productName" placeholder="Например: крем, худи, наушники" maxlength="60">
      </div>

      <div class="field">
        <div class="field-label" style="margin-bottom:8px">Тональность</div>
        <div class="tone-row" id="toneRow">
          <button class="active" data-tone="friendly">Дружелюбный</button>
          <button data-tone="business">Деловой</button>
          <button data-tone="warm">Тёплый с заботой</button>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Готовый ответ</div>
      <div class="reply-box empty" id="replyBox">Нажмите «Сгенерировать ответ», чтобы получить текст…</div>
      <div class="reply-actions">
        <button class="btn btn-primary" id="genBtn">✨ Сгенерировать ответ</button>
        <button class="btn btn-ghost" id="copyBtn">📋 Скопировать текст</button>
      </div>
    </div>

    <div style="height:20px"></div>
  </div>

</div>

<!-- ===== ЗАКРЕПЛЁННЫЙ БЛОК ИТОГОВ (только калькулятор) ===== -->
<div class="results-wrap" id="resultsWrap">
  <div class="results green" id="results">
    <div class="res-top">
      <div class="signal" id="signal">✅ Отличная маржа</div>
      <div class="main-prof">
        <div class="lbl">Чистая прибыль</div>
        <div class="val" id="profit">0 ₽</div>
      </div>
    </div>
    <div class="res-grid">
      <div class="res-cell"><div class="lbl">Маржинальность</div><div class="val" id="margin">0%</div></div>
      <div class="res-cell"><div class="lbl">ROI вложений</div><div class="val" id="roi">0%</div></div>
    </div>
    <button class="btn btn-gold" id="saveBtn" style="margin-top:10px">💾 Сохранить товар в список <span style="font-size:11px;opacity:.7">PRO</span></button>
  </div>
</div>

<!-- ===== МОДАЛ PRO ===== -->
<div class="modal-back" id="modalBack">
  <div class="modal" style="position:relative">
    <button class="close" id="modalClose">✕</button>
    <h3>🔓 Откройте PRO-доступ</h3>
    <p>PRO на 1 месяц за <b style="color:#ffd76a">249 ₽</b> — учёт % выкупа, расчёт для Ozon, обратный подбор цены, сохранение товаров и ответы на негатив/4 звезды.</p>

    <a class="btn btn-gold" href="https://yookassa.ru" target="_blank" rel="noopener" style="text-decoration:none;margin-bottom:12px">Оплатить 249 ₽</a>

    <div style="font-size:12px;color:var(--muted);margin-bottom:6px">Введите код активации:</div>
    <input class="code-input" id="codeInput" placeholder="WBJAN27" maxlength="20" autocomplete="off">
    <div class="err" id="codeErr"></div>
    <button class="btn btn-primary" id="activateBtn">Активировать</button>
    <div style="font-size:11px;color:var(--muted);text-align:center;margin-top:10px">Код действует в текущем месяце. При смене месяца потребуется новый код.</div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
/* =========================================================
   СОСТОЯНИЕ
========================================================= */
const $ = id => document.getElementById(id);

const state = {
  section: 'calc',       // calc | reply
  platform: 'wb',        // wb | oz
  tax: 4,
  pro: false,
  fields: {
    cost:800, price:2500, spp:10, comm:18, logi:120, drr:8,
    buyout:80, backLogi:100, targetProfit:300
  },
  reply: {
    stars: '5',          // '5' | '4' | 'neg'
    tone: 'friendly',    // friendly | business | warm
    lastText: ''
  }
};

/* =========================================================
   КОДЫ АКТИВАЦИИ
========================================================= */
const MONTH_CODES = {
  1:'WBJAN27', 2:'WBFEB27', 3:'WBMAR27', 4:'WBAPR27',
  5:'WBMAY27', 6:'WBJUN27', 7:'WBJUL27', 8:'WBAUG27',
  9:'WBSEP27', 10:'WBOCT27', 11:'WBNOV27', 12:'WBDEC27'
};
const VIP_CODE = 'SELLERFAMILY';

function currentMonthCode(){
  const d = new Date();
  if (d.getFullYear() !== 2027) return null;
  return MONTH_CODES[d.getMonth() + 1];
}

function checkCode(raw){
  const code = (raw || '').trim().toUpperCase();
  if (!code) return {ok:false, msg:'Введите код'};
  if (code === VIP_CODE) return {ok:true, msg:'VIP-доступ активирован навсегда!'};
  const mc = currentMonthCode();
  if (!mc) return {ok:false, msg:'Коды действуют только в 2027 году'};
  if (code === mc) return {ok:true, msg:'PRO активирован на текущий месяц!'};
  return {ok:false, msg:'Неверный код для текущего месяца'};
}

/* =========================================================
   ПРО-СТАТУС + СБРОС ПРИ СМЕНЕ МЕСЯЦА
========================================================= */
function loadPro(){
  try{
    const raw = localStorage.getItem('wb_pro_status');
    if (!raw) return;
    const st = JSON.parse(raw);
    const now = new Date();
    const ym = now.getFullYear() + '-' + (now.getMonth()+1);
    if (st.vip === true){ state.pro = true; return; }
    if (st.ym === ym && st.active === true){ state.pro = true; return; }
    localStorage.removeItem('wb_pro_status');
    state.pro = false;
  }catch(e){ state.pro = false; }
}

function savePro(vip){
  const now = new Date();
  const ym = now.getFullYear() + '-' + (now.getMonth()+1);
  localStorage.setItem('wb_pro_status', JSON.stringify({active:true, vip:!!vip, ym}));
}

function applyProUI(){
  $('proBadge').classList.toggle('on', state.pro);
  $('proBadge').textContent = state.pro ? 'PRO ✓' : 'PRO';
  document.querySelectorAll('.locked').forEach(c => c.classList.toggle('unlocked', state.pro));
  $('tabOZ').querySelector('.lock').textContent = state.pro ? '' : '🔒';

  // снимаем замки со звёзд в генераторе отзывов
  document.querySelectorAll('#starsRow .star-btn').forEach(b => {
    const lk = b.querySelector('.lk');
    if (lk) lk.style.display = state.pro ? 'none' : '';
    if (b.dataset.stars !== '5'){
      b.style.opacity = state.pro ? '1' : '0.55';
    }
  });
}

/* =========================================================
   ПЕРЕКЛЮЧАТЕЛЬ РАЗДЕЛОВ
========================================================= */
function switchSection(sec){
  state.section = sec;
  $('secCalc').classList.toggle('active', sec === 'calc');
  $('secReply').classList.toggle('active', sec === 'reply');
  $('calcSection').style.display = sec === 'calc' ? '' : 'none';
  $('replySection').style.display = sec === 'reply' ? '' : 'none';
  $('resultsWrap').style.display = sec === 'calc' ? '' : 'none';
  window.scrollTo({top:0, behavior:'smooth'});
}
$('secCalc').addEventListener('click', () => switchSection('calc'));
$('secReply').addEventListener('click', () => switchSection('reply'));

/* =========================================================
   ПРИВЯЗКА ПОЛЗУНКОВ К ПОЛЯМ
========================================================= */
function bindPair(rangeId, numId, key, decimals){
  const r = $(rangeId), n = $(numId);
  const sync = (val) => {
    let v = parseFloat(String(val).replace(',','.'));
    if (isNaN(v)) v = 0;
    const min = parseFloat(r.min), max = parseFloat(r.max);
    v = Math.min(max, Math.max(min, v));
    state.fields[key] = v;
    r.value = v;
    if (decimals){ n.value = v.toFixed(decimals); }
    else { n.value = Math.round(v); }
    updateRangeFill(r);
    recalc();
  };
  r.addEventListener('input', e => sync(e.target.value));
  n.addEventListener('input', e => {
    state.fields[key] = parseFloat(e.target.value) || 0;
    r.value = state.fields[key];
    updateRangeFill(r);
    recalc();
  });
  n.addEventListener('blur', e => sync(e.target.value));
  sync(state.fields[key]);
}

function updateRangeFill(r){
  const min = +r.min, max = +r.max, v = +r.value;
  const p = ((v - min) / (max - min)) * 100;
  r.style.setProperty('--p', p + '%');
}

/* =========================================================
   НАЛОГ
========================================================= */
$('taxSeg').addEventListener('click', e => {
  const b = e.target.closest('button[data-tax]');
  if (!b) return;
  document.querySelectorAll('#taxSeg button').forEach(x => x.classList.remove('active'));
  b.classList.add('active');
  state.tax = +b.dataset.tax;
  recalc();
});

/* =========================================================
   ПЛОЩАДКИ
========================================================= */
$('tabWB').addEventListener('click', () => {
  state.platform = 'wb';
  $('tabWB').classList.add('active');
  $('tabOZ').classList.remove('active');
  recalc();
});
$('tabOZ').addEventListener('click', () => {
  if (!state.pro){ openModal(); return; }
  state.platform = 'oz';
  $('tabOZ').classList.add('active');
  $('tabWB').classList.remove('active');
  recalc();
});

/* =========================================================
   РАСЧЁТ КАЛЬКУЛЯТОРА
========================================================= */
function calcForPrice(price){
  const f = state.fields;
  const taxRate = state.tax / 100;

  const realPrice = price * (1 - f.spp / 100);
  const commission = realPrice * (f.comm / 100);
  const drr = realPrice * (f.drr / 100);
  const tax = realPrice * taxRate;

  let logistics;
  if (state.pro){
    const buyoutShare = Math.max(0.2, f.buyout / 100);
    const attempts = 1 / buyoutShare;
    const returnsShare = attempts - 1;
    logistics = f.logi * attempts + f.backLogi * returnsShare;
  } else {
    logistics = f.logi;
  }

  const profit = realPrice - f.cost - commission - logistics - tax - drr;
  const margin = realPrice > 0 ? (profit / realPrice) * 100 : 0;
  const investment = f.cost + logistics + commission + tax + drr;
  const roi = investment > 0 ? (profit / investment) * 100 : 0;

  return {realPrice, profit, margin, roi, logistics};
}

function recalc(){
  const f = state.fields;
  const res = calcForPrice(f.price);

  const profitEl = $('profit');
  const marginEl = $('margin');
  const roiEl = $('roi');
  const signalEl = $('signal');
  const box = $('results');

  profitEl.textContent = fmtMoney(res.profit);
  marginEl.textContent = res.margin.toFixed(1) + '%';
  roiEl.textContent = res.roi.toFixed(1) + '%';

  box.classList.remove('red','yellow','green');
  if (res.margin < 15){
    box.classList.add('red');
    signalEl.textContent = '⚠ Риск убытка';
  } else if (res.margin <= 25){
    box.classList.add('yellow');
    signalEl.textContent = '⚡ Средняя маржа';
  } else {
    box.classList.add('green');
    signalEl.textContent = '✅ Отличная маржа';
  }

  if (state.pro) updateReverse();
}

function fmtMoney(v){
  const sign = v < 0 ? '−' : '';
  return sign + Math.abs(Math.round(v)).toLocaleString('ru-RU') + ' ₽';
}

/* =========================================================
   ОБРАТНЫЙ РАСЧЁТ
========================================================= */
function updateReverse(){
  const f = state.fields;
  const target = f.targetProfit;

  let lo = 0, hi = 1000000;
  let best = null;
  for (let i = 0; i < 60; i++){
    const mid = (lo + hi) / 2;
    const r = calcForPrice(mid);
    if (r.profit >= target){ best = mid; hi = mid; }
    else lo = mid;
  }
  if (best === null){
    $('revPrice').textContent = 'невозможно';
  } else {
    $('revPrice').textContent = fmtMoney(best);
  }
}

$('revBtn').addEventListener('click', () => {
  if (!state.pro){ openModal(); return; }
  updateReverse();
  showToast('Цена рассчитана');
});

/* =========================================================
   СОХРАНЕНИЕ ТОВАРОВ
========================================================= */
function getSaved(){
  try{ return JSON.parse(localStorage.getItem('wb_saved') || '[]'); }
  catch(e){ return []; }
}
function setSaved(arr){
  localStorage.setItem('wb_saved', JSON.stringify(arr));
}
function renderSaved(){
  const list = getSaved();
  const box = $('savedList');
  if (!list.length){
    box.innerHTML = '<div style="font-size:12.5px;color:var(--muted)">Пока ничего не сохранено</div>';
    return;
  }
  box.innerHTML = list.map((it, i) => `
    <div class="saved-item">
      <div class="info">
        <div class="nm">${escapeHtml(it.name)}</div>
        <div class="sub">${it.platform === 'wb' ? 'WB' : 'Ozon'} · цена ${fmtMoney(it.price)} · маржа ${it.margin.toFixed(1)}%</div>
      </div>
      <div class="prof" style="color:${it.profit >= 0 ? '#7dffb0' : '#ff8a8a'}">${fmtMoney(it.profit)}</div>
      <button class="del" data-i="${i}" title="Удалить">✕</button>
    </div>
  `).join('');
  box.querySelectorAll('.del').forEach(b => {
    b.addEventListener('click', () => {
      const arr = getSaved();
      arr.splice(+b.dataset.i, 1);
      setSaved(arr);
      renderSaved();
    });
  });
}
function escapeHtml(s){
  return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}

$('saveBtn').addEventListener('click', () => {
  if (!state.pro){ openModal(); return; }
  const f = state.fields;
  const res = calcForPrice(f.price);
  const name = prompt('Название товара:', 'Товар ' + (getSaved().length + 1));
  if (name === null) return;
  const arr = getSaved();
  arr.push({
    name: name.trim() || 'Без названия',
    platform: state.platform,
    price: f.price,
    profit: res.profit,
    margin: res.margin
  });
  setSaved(arr);
  renderSaved();
  showToast('Товар сохранён');
});

/* =========================================================
   ГЕНЕРАТОР ОТВЕТОВ НА ОТЗЫВЫ
========================================================= */

/* Большая база заготовок: приветствия, середина, концовки.
   Каждая заготовка — естественная, живая, без канцелярита. */

const REPLY_DB = {

  /* ---------- ПРИВЕТСТВИЯ ---------- */
  greeting: {
    withName: [
      'Здравствуйте, {name}!',
      'Добрый день, {name}!',
      'Привет, {name}!',
      '{name}, здравствуйте!',
      'Добрый вечер, {name}!',
      'Здравствуйте, {name}, спасибо за отзыв!',
      '{name}, добрый день!',
      'Приветствую, {name}!',
      'Здравствуйте, {name}! Очень приятно, что нашли время написать.',
      'Добрый день, {name}! Рады вашему отзыву.',
      '{name}, здравствуйте! Спасибо, что поделились впечатлением.',
      'Здравствуйте, {name}! Спасибо за обратную связь.',
      'Привет, {name}! Спасибо, что заглянули.',
      '{name}, доброго дня! Благодарим за отзыв.',
      'Здравствуйте, {name}! Очень ценим, что написали.'
    ],
    noName: [
      'Здравствуйте!',
      'Добрый день!',
      'Привет!',
      'Добрый вечер!',
      'Здравствуйте, спасибо за отзыв!',
      'Добрый день! Благодарим за обратную связь.',
      'Приветствую!',
      'Здравствуйте! Очень приятно, что нашли время написать.',
      'Добрый день! Рады вашему отзыву.',
      'Здравствуйте! Спасибо, что поделились впечатлением.',
      'Привет! Спасибо, что заглянули.',
      'Доброго дня! Благодарим за отзыв.',
      'Здравствуйте! Очень ценим, что написали.',
      'Добрый день! Спасибо за ваши слова.',
      'Здравствуйте! Рады, что вы с нами.'
    ]
  },

  /* ---------- СЕРЕДИНА: 5 ЗВЁЗД ---------- */
  middle: {
    '5': [
      'Очень рады, что {product} вам понравился! Приятно, когда вещь приносит удовольствие с первого дня.',
      'Спасибо за высокую оценку {product}! Мы стараемся, чтобы каждая деталь радовала.',
      'Здорово, что {product} оправдал ожидания! Такие отзывы — лучшая награда за наш труд.',
      'Благодарим за тёплые слова о {product}! Очень приятно читать такое.',
      'Рады, что {product} пришёлся по душе! Пусть радует вас каждый день.',
      'Спасибо, что отметили качество {product}! Мы вкладываем в это много сил.',
      'Очень ценно, что {product} вам подошёл! Спасибо за доверие.',
      'Приятно слышать, что {product} вас порадовал! Спасибо за отзыв.',
      'Спасибо за подробный отзыв о {product}! Это помогает и нам, и другим покупателям.',
      'Рады, что {product} оказался именно таким, как вы ожидали!',
      'Благодарим за доверие к нашему {product}! Очень радостно получать такую оценку.',
      'Спасибо! {product} — наш любимый товар, и особенно приятно, когда его выбирают и хвалят.',
      'Очень рады, что {product} вам понравился с первого знакомства!',
      'Спасибо за оценку! Мы правда стараемся, чтобы {product} радовал.',
      'Приятно, что {product} стал вашим любимцем! Спасибо за отзыв.',
      'Благодарим за тёплый отзыв! Очень здорово, что {product} вам подошёл.',
      'Спасибо, что поделились впечатлением о {product}! Это очень важно для нас.',
      'Рады, что {product} вас не разочаровал! Спасибо за доверие.',
      'Очень приятно, что {product} оправдал ваши ожидания!',
      'Спасибо за рекомендацию {product}! Нам это очень ценно.'
    ],
    '4': [
      'Спасибо за отзыв о {product}! Очень ценно, что вы отметили и сильные стороны, и то, над чем нам стоит поработать.',
      'Благодарим за честную оценку {product}! Мы обязательно учтём ваши замечания.',
      'Спасибо, что поделились впечатлением о {product}! Рады, что в целом товар вам подошёл.',
      'Очень ценно, что вы написали подробно о {product}. Мы услышали ваши замечания.',
      'Спасибо за отзыв! Рады, что {product} вам понравился, и обязательно поработаем над деталями.',
      'Благодарим за оценку! Очень приятно, что {product} вас в целом порадовал.',
      'Спасибо, что отметили {product}! Ваши замечания помогут нам стать лучше.',
      'Рады, что {product} вам подошёл! Спасибо за конструктивный отзыв.',
      'Благодарим за обратную связь! {product} стараемся делать ещё лучше с каждым разом.',
      'Спасибо за отзыв! Очень ценно слышать и слова благодарности, и пожелания.',
      'Приятно, что {product} в целом оправдал ожидания! Спасибо за замечания — они очень помогают.',
      'Спасибо, что нашли время написать о {product}! Мы всё услышали.',
      'Благодарим за подробный отзыв! {product} — важный для нас товар, и ваше мнение помогает.',
      'Рады, что {product} вам понравился! Спасибо за честность и конструктив.',
      'Спасибо за оценку! Мы обязательно передадим ваши замечания по {product} команде.',
      'Очень ценно, что вы отметили и плюсы, и минусы {product}. Спасибо!',
      'Благодарим за отзыв! Рады, что {product} вам подошёл, и учтём ваши пожелания.',
      'Спасибо, что поделились! {product} стараемся делать ещё удобнее.',
      'Приятно, что {product} вас в целом порадовал! Спасибо за обратную связь.',
      'Благодарим за отзыв! Ваши слова о {product} очень важны для нас.'
    ],
    'neg': [
      'Спасибо, что написали о {product}! Нам очень жаль, что так получилось, и мы обязательно разберёмся в ситуации.',
      'Благодарим за отзыв! Очень жаль, что {product} не оправдал ваших ожиданий. Мы уже разбираемся.',
      'Спасибо, что сообщили о проблеме с {product}! Это помогает нам стать лучше.',
      'Очень жаль, что {product} вас расстроил. Спасибо, что дали обратную связь — мы всё исправим.',
      'Благодарим за честный отзыв! Нам правда жаль, что {product} не подошёл. Мы на связи.',
      'Спасибо, что написали! Очень жаль, что с {product} так вышло. Мы обязательно учтём.',
      'Благодарим за обратную связь! Жаль, что {product} не порадовал. Мы разберёмся.',
      'Спасибо за отзыв! Нам очень жаль, что {product} вас разочаровал. Это не то, к чему мы стремимся.',
      'Очень ценно, что вы сообщили о проблеме! С {product} так быть не должно — мы уже проверяем.',
      'Благодарим за отзыв! Жаль, что {product} не оправдал ожиданий. Мы хотим всё исправить.',
      'Спасибо, что поделились! Очень жаль, что {product} вас расстроил. Мы обязательно разберёмся.',
      'Благодарим за обратную связь! Нам жаль, что с {product} так получилось. Мы всё исправим.',
      'Спасибо за отзыв! Очень жаль, что {product} не подошёл. Мы хотим помочь.',
      'Благодарим, что написали! Жаль, что {product} вас разочаровал. Мы уже разбираемся.',
      'Спасибо! Очень жаль, что {product} не оправдал ожиданий. Мы обязательно учтём.',
      'Благодарим за отзыв! Жаль, что {product} не порадовал. Мы всё исправим.',
      'Спасибо, что сообщили! Нам жаль, что {product} вас расстроил. Мы на связи.',
      'Благодарим за обратную связь! Жаль, что {product} не подошёл. Мы разберёмся.',
      'Спасибо! Очень жаль, что {product} не оправдал ваших ожиданий. Мы всё исправим.',
      'Благодарим, что поделились! Жаль, что {product} вас разочаровал. Мы обязательно учтём.'
    ]
  },

  /* ---------- КОНЦОВКИ ---------- */
  ending: {
    '5': [
      'Будем рады видеть вас снова!',
      'Ждём вас снова в гостях!',
      'Возвращайтесь — мы всегда рады!',
      'Спасибо, что выбрали нас! Будем рады новым встречам.',
      'Приходите ещё — у нас много интересного!',
      'До новых покупок!',
      'Будем счастливы видеть вас снова!',
      'Ждём вас за новыми покупками!',
      'Спасибо за доверие! Возвращайтесь.',
      'Рады были помочь! Заходите ещё.',
      'До скорой встречи на маркетплейсе!',
      'Будем рады, если заглянете снова.',
      'Спасибо! Ждём вас снова.',
      'Возвращайтесь — будем рады!',
      'До новых встреч! Спасибо, что вы с нами.'
    ],
    '4': [
      'Будем рады видеть вас снова!',
      'Спасибо за доверие! Возвращайтесь.',
      'Ждём вас снова — и постараемся порадовать ещё больше!',
      'До новых покупок! Будем рады, если заглянете.',
      'Спасибо, что выбрали нас! Возвращайтесь.',
      'Будем счастливы видеть вас снова!',
      'Приходите ещё — мы учли ваши замечания.',
      'Ждём вас за новыми покупками!',
      'Спасибо за отзыв! Будем рады новым встречам.',
      'До скорой встречи! Возвращайтесь.',
      'Рады были помочь! Заходите ещё.',
      'Будем рады, если дадите нам ещё шанс порадовать вас.',
      'Спасибо! Ждём вас снова.',
      'Возвращайтесь — будем рады!',
      'До новых встреч! Спасибо, что вы с нами.'
    ],
    'neg': [
      'Мы на связи — если что-то пойдёт не так, обязательно поможем.',
      'Если появятся вопросы — напишите нам, мы всегда рядом.',
      'Будем рады возможности исправить ситуацию.',
      'Спасибо, что помогаете нам становиться лучше.',
      'Мы обязательно учтём ваш отзыв и постараемся, чтобы такое не повторилось.',
      'Если остались вопросы — обращайтесь, мы поможем.',
      'Надеемся, что сможем вернуть ваше доверие.',
      'Спасибо, что написали — это очень важно для нас.',
      'Мы рядом и готовы помочь в любой ситуации.',
      'Будем рады, если дадите нам ещё шанс.',
      'Спасибо за обратную связь! Мы всё исправим.',
      'Если что-то ещё потребуется — пишите, мы на связи.',
      'Надеемся, что следующая покупка вас порадует.',
      'Спасибо, что помогаете нам расти.',
      'Мы на связи и всегда готовы помочь.'
    ]
  }
};

/* ---------- ВЫБОР СЛУЧАЙНОГО ЭЛЕМЕНТА ---------- */
function pick(arr){
  return arr[Math.floor(Math.random() * arr.length)];
}

/* ---------- ПОДСТАНОВКА ПЕРЕМЕННЫХ ---------- */
function fillTemplate(tpl, vars){
  return tpl
    .replace(/\{name\}/g, vars.name)
    .replace(/\{product\}/g, vars.product);
}

/* ---------- ГЕНЕРАЦИЯ ОТВЕТА ---------- */
function generateReply(){
  const stars = state.reply.stars;
  const tone = state.reply.tone;
  const buyer = $('buyerName').value.trim();
  const productRaw = $('productName').value.trim();
  const product = productRaw || 'товар';

  // Приветствие
  let greetPool;
  if (buyer){
    greetPool = REPLY_DB.greeting.withName;
  } else {
    greetPool = REPLY_DB.greeting.noName;
  }
  let greeting = pick(greetPool);
  greeting = fillTemplate(greeting, {name: buyer || 'покупатель', product});

  // Середина
  const middlePool = REPLY_DB.middle[stars] || REPLY_DB.middle['5'];
  let middle = pick(middlePool);
  middle = fillTemplate(middle, {name: buyer || 'покупатель', product});

  // Концовка
  const endingPool = REPLY_DB.ending[stars] || REPLY_DB.ending['5'];
  let ending = pick(endingPool);
  ending = fillTemplate(ending, {name: buyer || 'покупатель', product});

  // Тональность — добавляем лёгкие маркеры
  let prefix = '', suffix = '';
  if (tone === 'friendly'){
    prefix = '';
    suffix = '';
  } else if (tone === 'business'){
    greeting = greeting.replace(/^Привет!?/, 'Добрый день!');
    prefix = '';
    suffix = '';
  } else if (tone === 'warm'){
    prefix = '';
    suffix = ' Спасибо, что вы с нами!';
  }

  let text = `${prefix}${greeting}\n\n${middle}\n\n${ending}${suffix}`;
  text = text.replace(/\s+\n/g, '\n').replace(/\n{3,}/g, '\n\n').trim();

  state.reply.lastText = text;
  const box = $('replyBox');
  box.classList.remove('empty');
  box.textContent = text;
}

/* ---------- ОБРАБОТЧИКИ ГЕНЕРАТОРА ---------- */
$('starsRow').addEventListener('click', e => {
  const b = e.target.closest('.star-btn');
  if (!b) return;
  const val = b.dataset.stars;
  if (val !== '5' && !state.pro){
    openModal();
    return;
  }
  document.querySelectorAll('#starsRow .star-btn').forEach(x => x.classList.remove('active'));
  b.classList.add('active');
  state.reply.stars = val;
});

$('toneRow').addEventListener('click', e => {
  const b = e.target.closest('button[data-tone]');
  if (!b) return;
  document.querySelectorAll('#toneRow button').forEach(x => x.classList.remove('active'));
  b.classList.add('active');
  state.reply.tone = b.dataset.tone;
});

$('genBtn').addEventListener('click', () => {
  generateReply();
  showToast('Ответ готов');
});

$('copyBtn').addEventListener('click', async () => {
  const text = state.reply.lastText;
  if (!text){
    showToast('Сначала сгенерируйте ответ');
    return;
  }
  try{
    await navigator.clipboard.writeText(text);
    showToast('Скопировано!');
  }catch(e){
    // fallback
    const ta = document.createElement('textarea');
    ta.value = text;
    ta.style.position = 'fixed';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    try{
      document.execCommand('copy');
      showToast('Скопировано!');
    }catch(err){
      showToast('Не удалось скопировать');
    }
    document.body.removeChild(ta);
  }
});

/* =========================================================
   МОДАЛ PRO
========================================================= */
function openModal(){
  $('modalBack').classList.add('show');
  $('codeErr').textContent = '';
  $('codeInput').value = '';
  setTimeout(() => $('codeInput').focus(), 150);
}
function closeModal(){
  $('modalBack').classList.remove('show');
}
$('modalClose').addEventListener('click', closeModal);
$('modalBack').addEventListener('click', e => {
  if (e.target === $('modalBack')) closeModal();
});

document.querySelectorAll('[data-lock]').forEach(el => {
  el.addEventListener('click', openModal);
});

$('activateBtn').addEventListener('click', () => {
  const code = $('codeInput').value;
  const r = checkCode(code);
  if (!r.ok){
    $('codeErr').textContent = r.msg;
    $('codeErr').classList.remove('ok');
    return;
  }
  state.pro = true;
  savePro(code.trim().toUpperCase() === VIP_CODE);
  applyProUI();
  $('codeErr').textContent = r.msg;
  $('codeErr').classList.add('ok');
  setTimeout(() => {
    closeModal();
    recalc();
    renderSaved();
    showToast('PRO активен ✓');
  }, 700);
});

/* =========================================================
   TOAST
========================================================= */
let toastTimer;
function showToast(msg){
  const t = $('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 1800);
}

/* =========================================================
   ИНИЦИАЛИЗАЦИЯ
========================================================= */
function init(){
  loadPro();
  applyProUI();

  bindPair('costR','cost','cost',0);
  bindPair('priceR','price','price',0);
  bindPair('sppR','spp','spp',0);
  bindPair('commR','comm','comm',1);
  bindPair('logiR','logi','logi',0);
  bindPair('drrR','drr','drr',1);
  bindPair('buyoutR','buyout','buyout',0);
  bindPair('backLogiR','backLogi','backLogi',0);
  bindPair('targetProfitR','targetProfit','targetProfit',0);

  $('tabWB').classList.add('active');
  renderSaved();
  recalc();
}

document.addEventListener('DOMContentLoaded', init);
</script>
</body>
</html>
