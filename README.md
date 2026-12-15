<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>대피소 식량 보관소 · 관리자 배급 알림</title>
<style>
  :root {
    --bg: #f3f5f2;
    --card: #ffffff;
    --ink: #1b241e;
    --muted: #5d6b62;
    --line: #d3ddd5;
    --accent: #256d45;
    --accent-soft: #e3f1e8;
    --warn: #a86208;
    --warn-soft: #fdf2e1;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "Noto Sans KR", "Apple SD Gothic Neo", sans-serif;
    line-height: 1.5;
  }
  .wrap { max-width: 600px; margin: 0 auto; padding: 24px 16px 60px; }
  h1 { margin: 0 0 4px; font-size: 1.45rem; }
  h2 { margin: 20px 0 10px; font-size: 1rem; color: var(--muted); }
  .sub { margin: 0 0 18px; color: var(--muted); font-size: .9rem; }

  .card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 16px;
    margin-bottom: 12px;
  }
  .row { display: flex; gap: 8px; flex-wrap: wrap; }
  input, select {
    font: inherit;
    padding: 10px 12px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: var(--bg);
    color: var(--ink);
  }
  input[type="text"] { flex: 1; min-width: 160px; text-transform: uppercase; font-weight: 600; }
  input[type="number"] { width: 84px; }

  button {
    font: inherit;
    font-weight: 700;
    padding: 10px 16px;
    border: 0;
    border-radius: 8px;
    cursor: pointer;
  }
  .btn-go { background: var(--accent); color: #fff; }
  .btn-ghost { background: transparent; color: var(--muted); border: 1px solid var(--line); }
  .btn-del { background: transparent; color: #a83226; border: 1px solid #e6b8b3; padding: 6px 10px; font-size: .82rem; }

  .alert {
    margin-top: 12px;
    padding: 11px 13px;
    border-radius: 8px;
    background: var(--accent-soft);
    border: 1px solid var(--accent);
    font-size: .9rem;
  }
  .alert.dup {
    background: var(--warn-soft);
    border-color: var(--warn);
    color: var(--warn);
  }

  .list { list-style: none; margin: 0; padding: 0; display: grid; gap: 8px; }
  .item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 10px 12px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: var(--bg);
    font-size: .9rem;
  }
  .item small { color: var(--muted); display: block; font-size: .8rem; }

  .stock-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
  .stock-box {
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 10px 12px;
    background: var(--bg);
    display: flex;
    justify-content: space-between;
    font-size: .9rem;
  }
  .foot { display: flex; justify-content: space-between; align-items: center; margin-top: 12px; }
  .muted { color: var(--muted); font-size: .84rem; }
</style>
</head>
<body>
<div class="wrap">
  <h1>식량 보관소 · 배급 알림</h1>
  <p class="sub">대피자 코드를 입력해 배급 여부를 확인하고 배급 완료를 알립니다.</p>

  <form class="card" id="dispatchForm">
    <div class="row">
      <input type="text" id="residentCode" placeholder="대피자 코드 (예: A-101)" required autocomplete="off">
      <select id="cropSelect" aria-label="배급 작물"></select>
      <input type="number" id="qtyInput" min="1" max="20" value="1" aria-label="수량">
      <button type="submit" class="btn-go">배급 알리기</button>
    </div>
    <div id="alertArea"></div>
  </form>

  <h2>최근 배급 알림</h2>
  <div class="card">
    <ul class="list" id="logList"></ul>
  </div>

  <h2>보관소 남은 재고</h2>
  <div class="card">
    <div class="stock-grid" id="stockGrid"></div>
    <div class="foot">
      <span class="muted" id="summaryText">총 0건 배급</span>
      <button type="button" class="btn-ghost" id="clearBtn">기록 초기화</button>
    </div>
  </div>
</div>

<script>
const STORAGE_KEY = "shelter_admin_notices_v1";
const INITIAL_STOCK = {
  "방울토마토": 68,
  "케일": 52,
  "콩": 82,
  "브로콜리": 70,
  "당근": 42,
  "방울토마토": 70,
  "청경채": 69,
  "시금치": 56,
};

let logs = [];
try {
  logs = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
} catch {
  logs = [];
}

const $ = (id) => document.getElementById(id);

function saveLogs() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));
  } catch {}
}

function usedByCrop() {
  const used = {};
  for (const item of logs) {
    used[item.crop] = (used[item.crop] || 0) + item.qty;
  }
  return used;
}

function formatTime(ts) {
  return new Date(ts).toLocaleTimeString("ko-KR", { hour: "2-digit", minute: "2-digit" });
}

function renderSelect() {
  $("cropSelect").innerHTML = Object.keys(INITIAL_STOCK)
    .map((name) => `<option value="${name}">${name}</option>`)
    .join("");
}

function renderAll() {
  const used = usedByCrop();

  $("stockGrid").innerHTML = Object.entries(INITIAL_STOCK).map(([name, total]) => {
    const left = Math.max(0, total - (used[name] || 0));
    return `<div class="stock-box"><span>${name}</span><strong>${left} / ${total}</strong></div>`;
  }).join("");

  $("summaryText").textContent = `총 ${logs.length}건 배급 완료`;

  if (!logs.length) {
    $("logList").innerHTML = `<li class="item"><span class="muted">아직 등록된 배급 알림이 없습니다.</span></li>`;
    return;
  }

  $("logList").innerHTML = logs.map((entry, idx) => `
    <li class="item">
      <div>
        <strong>코드 ${entry.code}</strong> · ${entry.crop} ${entry.qty}인분 배급 알림
        <small>${formatTime(entry.at)} 기록</small>
      </div>
      <button type="button" class="btn-del" data-idx="${idx}">취소</button>
    </li>
  `).join("");
}

function showNotice(html, isDup = false) {
  $("alertArea").innerHTML = `<div class="alert${isDup ? " dup" : ""}">${html}</div>`;
}

$("dispatchForm").addEventListener("submit", (e) => {
  e.preventDefault();
  const code = $("residentCode").value.trim().toUpperCase();
  const crop = $("cropSelect").value;
  const qty = Math.max(1, parseInt($("qtyInput").value, 10) || 1);
  if (!code) return;

  const used = usedByCrop();
  const left = Math.max(0, INITIAL_STOCK[crop] - (used[crop] || 0));
  if (qty > left) {
    showNotice(`<strong>${crop} 재고 부족</strong> — 현재 남은 재고는 ${left}인분입니다.`, true);
    return;
  }

  const already = logs.find((item) => item.code === code);
  logs.unshift({ code, crop, qty, at: Date.now() });
  saveLogs();
  renderAll();

  if (already) {
    showNotice(
      `<strong>중복 배급 알림 (${code})</strong> — ${formatTime(already.at)}에 이미 배급된 코드입니다. 이번에 ${crop} ${qty}인분을 추가 기록했습니다.`,
      true
    );
  } else {
    showNotice(`<strong>배급 알림 전송됨 (${code})</strong> — ${crop} ${qty}인분 배급이 기록되었습니다.`);
  }

  $("residentCode").value = "";
  $("residentCode").focus();
});

$("logList").addEventListener("click", (e) => {
  const btn = e.target.closest("button[data-idx]");
  if (!btn) return;
  const idx = Number(btn.dataset.idx);
  logs.splice(idx, 1);
  saveLogs();
  renderAll();
});

$("clearBtn").addEventListener("click", () => {
  if (!logs.length) return;
  logs = [];
  saveLogs();
  $("alertArea").innerHTML = "";
  renderAll();
});

renderSelect();
renderAll();
</script>
</body>
</html>
