<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>即時叫號看板</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0f172a; color: #f8fafc; text-align: center; margin: 0; padding: 20px; }
    .card { background: #1e293b; border-radius: 20px; padding: 28px 24px; max-width: 420px; margin: 20px auto; box-shadow: 0 20px 40px rgba(0,0,0,0.4); }
    .badge { display: inline-block; padding: 6px 14px; border-radius: 99px; font-size: 14px; font-weight: 700; margin-bottom: 12px; }
    .open { background: rgba(16,185,129,0.2); color: #34d399; }
    .closed { background: rgba(239,68,68,0.2); color: #f87171; }
    .num { font-size: 100px; font-weight: 800; color: #10b981; line-height: 1.05; margin: 8px 0; }
    .info { color: #94a3b8; font-size: 16px; margin-bottom: 16px; }
    button { padding: 12px 16px; font-size: 16px; font-weight: 700; border: none; border-radius: 10px; cursor: pointer; color: #fff; margin: 4px; }
    .btn-next { background: #10b981; width: 100%; font-size: 20px; padding: 16px; }
    .btn-toggle { background: #f59e0b; width: 47%; }
    .btn-reset { background: #ef4444; width: 47%; }
    .btn-login { background: #2563eb; width: 100%; }
    input { padding: 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #fff; width: 92%; margin: 6px 0; font-size: 15px; }
    .admin-box { display: none; margin-top: 20px; padding-top: 16px; border-top: 1px solid #334155; }
  </style>
</head>
<body>
  <div class="card">
    <div id="badge" class="badge closed">連線中...</div>
    <div style="color:#94a3b8;">目前叫號</div>
    <div id="current" class="num">--</div>
    <div class="info">已抽到：<strong id="last">--</strong> 號 ｜ 等待 <strong id="wait">--</strong> 組</div>

    <!-- 管理員區 -->
    <div id="loginBox">
      <button style="background:#334155; font-size:13px;" onclick="document.getElementById('loginForm').style.display='block'">管理員登入控號</button>
      <div id="loginForm" style="display:none; margin-top:10px;">
        <input type="email" id="email" placeholder="管理員 Email">
        <input type="password" id="password" placeholder="密碼">
        <button class="btn-login" onclick="adminLogin()">登入</button>
      </div>
    </div>

    <div id="adminBox" class="admin-box">
      <button class="btn-next" onclick="nextNum()">叫下一號 (+1)</button>
      <div style="margin-top:8px;">
        <button class="btn-toggle" onclick="toggleOpen()">開關抽號</button>
        <button class="btn-reset" onclick="resetAll()">歸零重設</button>
      </div>
      <div style="margin-top:12px;">
        <input type="number" id="setCur" placeholder="指定目前叫號" style="width:55%;">
        <button style="background:#2563eb;" onclick="setCurrent()">設定</button>
      </div>
      <button style="background:#475569; font-size:13px; margin-top:12px;" onclick="adminLogout()">登出管理員</button>
    </div>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getDatabase, ref, onValue, set, update } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";
    import { getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

    // ▼▼ 把這裡換成步驟 2 複製的 firebaseConfig ▼▼
    const firebaseConfig = {
      apiKey: "填入你的_API_KEY",
      authDomain: "你的專案.firebaseapp.com",
      databaseURL: "https://你的專案-default-rtdb.asia-southeast1.firebasedatabase.app",
      projectId: "你的專案ID"
    };
    // ▲▲ 只需改上面這一段 ▲▲

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);
    const auth = getAuth(app);
    const queueRef = ref(db, 'queue');
    let state = { current: 0, last: 0, isOpen: true };

    onValue(queueRef, (snap) => {
      if (!snap.exists()) return;
      state = snap.val();
      document.getElementById('current').textContent = String(state.current || 0).padStart(2, '0');
      document.getElementById('last').textContent = state.last || 0;
      document.getElementById('wait').textContent = Math.max(0, (state.last || 0) - (state.current || 0));
      const badge = document.getElementById('badge');
      badge.textContent = state.isOpen ? '● 開放抽號中' : '● 目前暫停抽號';
      badge.className = 'badge ' + (state.isOpen ? 'open' : 'closed');
    });

    onAuthStateChanged(auth, (user) => {
      document.getElementById('loginBox').style.display = user ? 'none' : 'block';
      document.getElementById('adminBox').style.display = user ? 'block' : 'none';
    });

    window.adminLogin = async () => {
      try {
        await signInWithEmailAndPassword(auth, document.getElementById('email').value, document.getElementById('password').value);
      } catch (e) { alert('登入失敗：' + e.message); }
    };
    window.adminLogout = () => signOut(auth);
    window.nextNum = () => update(queueRef, { current: (state.current || 0) + 1 });
    window.toggleOpen = () => update(queueRef, { isOpen: !state.isOpen });
    window.setCurrent = () => {
      const v = parseInt(document.getElementById('setCur').value, 10);
      if (!isNaN(v) && v >= 0) update(queueRef, { current: v });
    };
    window.resetAll = () => {
      if (confirm('確定要將目前叫號與已抽到號碼歸零？')) set(queueRef, { current: 0, last: 0, isOpen: state.isOpen });
    };
  </script>
</body>
</html>
