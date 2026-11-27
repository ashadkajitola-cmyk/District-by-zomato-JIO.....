<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Prepaid Calendar App - Clean Large QR</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }
    body { background: #0f172a; color: #f8fafc; min-height: 100vh; display: flex; justify-content: center; align-items: center; padding: 16px; }
    .app-container { width: 100%; max-width: 420px; background: #1e293b; border-radius: 20px; padding: 20px; box-shadow: 0 20px 40px rgba(0,0,0,0.5); border: 1px solid #334155; }
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; padding-bottom: 12px; border-bottom: 1px solid #334155; }
    .header h2 { font-size: 20px; color: #38bdf8; }
    .status-badge { padding: 5px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; }
    .locked-badge { background: rgba(239,68,68,0.2); color: #f87171; border: 1px solid #ef4444; }
    .unlocked-badge { background: rgba(34,197,94,0.2); color: #4ade80; border: 1px solid #22c55e; }

    /* Message Box (Green / Red) */
    .message-box { display: none; padding: 14px; border-radius: 12px; text-align: center; font-weight: 700; font-size: 16px; margin-bottom: 16px; animation: fadeIn 0.25s ease; }
    .msg-success { display: block; background: #14532d; color: #4ade80; border: 2px solid #22c55e; }
    .msg-failed { display: block; background: #7f1d1d; color: #fca5a5; border: 2px solid #ef4444; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Calendar */
    .calendar-wrapper { position: relative; background: #0f172a; border-radius: 16px; padding: 16px; margin-bottom: 18px; border: 1px solid #334155; overflow: hidden; }
    .calendar-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
    .calendar-header button { background: #1e293b; color: #fff; border: 1px solid #475569; padding: 6px 12px; border-radius: 8px; cursor: pointer; }
    .weekdays, .days-grid { display: grid; grid-template-columns: repeat(7, 1fr); text-align: center; gap: 6px; }
    .weekdays div { font-size: 12px; color: #94a3b8; font-weight: 600; padding-bottom: 6px; }
    .days-grid div { padding: 10px 0; background: #1e293b; border-radius: 8px; font-size: 14px; font-weight: 600; }
    .days-grid div.today { background: #0284c7; color: #fff; }
    .days-grid div.empty { background: transparent; }

    .lock-overlay { position: absolute; inset: 0; background: rgba(15,23,42,0.92); backdrop-filter: blur(6px); display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 20px; z-index: 10; }
    .lock-icon { font-size: 40px; margin-bottom: 8px; }
    .validity-bar { background: #0f172a; padding: 10px 14px; border-radius: 10px; font-size: 13px; color: #4ade80; margin-bottom: 16px; border: 1px solid #166534; display: none; justify-content: space-between; }

    /* Plans */
    .section-title { font-size: 15px; font-weight: 700; margin-bottom: 10px; color: #e2e8f0; }
    .plans-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 16px; }
    .plan-card { background: #0f172a; border: 2px solid #334155; border-radius: 14px; padding: 14px 8px; text-align: center; cursor: pointer; }
    .plan-card.selected { border-color: #38bdf8; background: rgba(56,189,248,0.12); }
    .plan-price { font-size: 20px; font-weight: 800; color: #38bdf8; margin-bottom: 4px; }
    .plan-days { font-size: 12px; color: #cbd5e1; }

    .btn { width: 100%; padding: 14px; border: none; border-radius: 12px; font-size: 15px; font-weight: 700; cursor: pointer; margin-top: 8px; }
    .btn-primary { background: #0284c7; color: #fff; }
    .btn-qr { background: #7c3aed; color: #fff; }
    .btn-success { background: #16a34a; color: #fff; }
    .btn-success:disabled { background: #334155; color: #64748b; cursor: not-allowed; }

    .step-box { display: none; background: #0f172a; border: 1px solid #334155; border-radius: 14px; padding: 16px; margin-top: 14px; }
    .step-box.active { display: block; }
    .detail-row { display: flex; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid #1e293b; font-size: 14px; gap: 8px; }
    .detail-row span:first-child { color: #94a3b8; }
    .detail-row span:last-child { font-weight: 700; text-align: right; word-break: break-all; }

    .upi-options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 14px 0; }
    .upi-item { background: #1e293b; border: 2px solid #334155; border-radius: 12px; padding: 12px; text-align: center; cursor: pointer; font-weight: 700; font-size: 14px; }
    .upi-item.selected { border-color: #22c55e; background: rgba(34,197,94,0.15); color: #4ade80; }
    .app-not-installed-note { font-size: 12px; color: #f87171; text-align: center; margin-bottom: 10px; display: none; }

    /* Clean Large QR Screen (Reference Layout) */
    .qr-screen { display: none; background: #ffffff; color: #0f172a; border-radius: 18px; padding: 18px 16px; margin-top: 14px; box-shadow: 0 16px 36px rgba(0,0,0,0.45); }
    .qr-screen.active { display: block; }
    .qr-top-bar { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
    .qr-back-btn { background: transparent; border: none; font-size: 20px; font-weight: 700; color: #0f172a; cursor: pointer; padding: 4px 8px; border-radius: 8px; }
    .qr-top-title { font-size: 18px; font-weight: 700; color: #0f172a; }
    .qr-payable { font-size: 16px; font-weight: 600; color: #1e293b; margin-left: 34px; margin-bottom: 14px; }
    .qr-payable b { font-weight: 800; color: #0f172a; }
    .qr-big-frame { width: 100%; max-width: 290px; aspect-ratio: 1 / 1; margin: 0 auto 12px; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 14px; padding: 10px; display: flex; align-items: center; justify-content: center; }
    .qr-big-frame img { width: 100%; height: 100%; object-fit: contain; display: block; }
    .qr-share-wrap { display: flex; justify-content: center; margin-bottom: 10px; }
    .qr-share-btn { width: 42px; height: 42px; border-radius: 50%; border: 1px solid #cbd5e1; background: #f8fafc; color: #2563eb; font-size: 18px; font-weight: 700; cursor: pointer; display: flex; align-items: center; justify-content: center; }
    .qr-fetch-row { display: flex; justify-content: center; align-items: center; gap: 10px; font-size: 14px; font-weight: 600; color: #1e293b; margin-bottom: 16px; }
    .qr-spinner { width: 18px; height: 18px; border: 2.5px solid #cbd5e1; border-top-color: #2563eb; border-radius: 50%; animation: spin 0.9s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .qr-scan-caption { text-align: center; font-size: 14px; font-weight: 600; color: #334155; margin-bottom: 12px; }
    .qr-apps-row { display: flex; justify-content: center; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
    .qr-app-pill { width: 32px; height: 32px; border-radius: 50%; border: 1px solid #e2e8f0; background: #f8fafc; font-size: 10px; font-weight: 800; display: flex; align-items: center; justify-content: center; color: #0f172a; }
    .qr-more-text { text-align: center; font-size: 12px; color: #64748b; margin-bottom: 14px; }
    .qr-secure-text { text-align: center; font-size: 13px; font-weight: 700; color: #16a34a; margin-bottom: 6px; }
    .qr-meta-sub { text-align: center; font-size: 11px; color: #64748b; margin-bottom: 12px; word-break: break-all; }

    .upload-box { display: none; background: #0f172a; border: 1px solid #38bdf8; border-radius: 14px; padding: 16px; margin-top: 14px; }
    .upload-box.active { display: block; }
    .file-input { width: 100%; padding: 10px; background: #1e293b; border: 1px dashed #38bdf8; border-radius: 10px; color: #e2e8f0; margin: 10px 0; font-size: 13px; }
    .preview-img { width: 100%; max-height: 190px; object-fit: contain; border-radius: 10px; margin-top: 6px; display: none; border: 1px solid #334155; }
    .checklist { margin-top: 10px; font-size: 12px; color: #94a3b8; line-height: 1.6; background: #1e293b; padding: 10px; border-radius: 10px; }
    .checklist div.pass { color: #4ade80; font-weight: 600; }
    .checklist div.fail { color: #f87171; font-weight: 600; }
  </style>
</head>
<body>

<div class="app-container">
  <div class="header">
    <h2>📅 Prepaid Calendar</h2>
    <span id="statusBadge" class="status-badge locked-badge">LOCKED</span>
  </div>

  <!-- Green / Red Message Box -->
  <div id="messageBox" class="message-box"></div>

  <!-- Validity Bar -->
  <div id="validityBar" class="validity-bar">
    <span>✅ Calendar Unlocked</span>
    <span id="expiryText"></span>
  </div>

  <!-- Calendar -->
  <div class="calendar-wrapper">
    <div id="lockOverlay" class="lock-overlay">
      <div class="lock-icon">🔒</div>
      <h3>Calendar Locked Hai</h3>
      <p style="font-size:13px;color:#94a3b8;margin-top:4px;">Unlock karne ke liye prepaid recharge karein</p>
    </div>
    <div class="calendar-header">
      <button onclick="changeMonth(-1)">◀</button>
      <strong id="monthYear"></strong>
      <button onclick="changeMonth(1)">▶</button>
    </div>
    <div class="weekdays">
      <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
    </div>
    <div id="daysGrid" class="days-grid"></div>
  </div>

  <!-- Step 1: Select Plan -->
  <div class="section-title">1. Prepaid Recharge Plan Chunein:</div>
  <div class="plans-grid">
    <div class="plan-card" onclick="selectPlan(44, 3, this)">
      <div class="plan-price">₹44</div>
      <div class="plan-days">3 Days Validity</div>
    </div>
    <div class="plan-card" onclick="selectPlan(66, 6, this)">
      <div class="plan-price">₹66</div>
      <div class="plan-days">6 Days Validity</div>
    </div>
    <div class="plan-card" onclick="selectPlan(155, 15, this)">
      <div class="plan-price">₹155</div>
      <div class="plan-days">15 Days Validity</div>
    </div>
    <div class="plan-card" onclick="selectPlan(300, 72, this)">
      <div class="plan-price">₹300</div>
      <div class="plan-days">72 Days Validity</div>
    </div>
  </div>
  <button class="btn btn-primary" onclick="showPaymentDetails()">Payment</button>

  <!-- Step 2: Details & Mode -->
  <div id="detailsBox" class="step-box">
    <div class="section-title">2. Recharge Details:</div>
    <div class="detail-row"><span>Order ID:</span><span id="detailOrderId">-</span></div>
    <div class="detail-row"><span>Recharge Purpose Tag:</span><span id="detailPurposeTag">-</span></div>
    <div class="detail-row"><span>Amount (Fixed):</span><span id="detailAmount">-</span></div>
    <div class="detail-row"><span>Validity:</span><span id="detailValidity">-</span></div>
    <div class="detail-row"><span>Merchant Number:</span><span>9696898751</span></div>
    <div class="detail-row"><span>UPI ID:</span><span>Q955492157@ybl</span></div>

    <button class="btn btn-primary" onclick="openSelfPay()">Apne Aap Payment Karein</button>
    <button class="btn btn-qr" onclick="openQrPay()">Pay via QR (Kisi Aur Se Karwayein)</button>
  </div>

  <!-- Step 3A: Self Pay UPI App Selection -->
  <div id="upiBox" class="step-box">
    <div class="section-title">3. Payment App Chunein:</div>
    <div class="upi-options">
      <div class="upi-item" onclick="selectUpiApp('phonepe', this)">PhonePe</div>
      <div class="upi-item" onclick="selectUpiApp('paytm', this)">Paytm</div>
      <div class="upi-item" onclick="selectUpiApp('gpay', this)">G Pay</div>
      <div class="upi-item" onclick="selectUpiApp('navi', this)">Navi UPI</div>
    </div>
    <div id="notInstalledNote" class="app-not-installed-note">
      ⚠️ Ye app aapke phone me download nahi hai, isliye button kaam nahi karega.
    </div>
    <button id="doneBtn" class="btn btn-success" disabled onclick="startSelfUpiPayment()">Done</button>
  </div>

  <!-- Step 3B: Clean Large Pay via QR Screen -->
  <div id="qrScreen" class="qr-screen">
    <div class="qr-top-bar">
      <button class="qr-back-btn" onclick="closeQrScreen()">&lt;</button>
      <div class="qr-top-title">Payment</div>
    </div>
    <div class="qr-payable">Amount payable: <b id="qrPayableAmount">₹0</b></div>

    <div class="qr-big-frame">
      <img id="qrCodeImg" alt="Payment QR Code" />
    </div>

    <div class="qr-share-wrap">
      <button class="qr-share-btn" title="Share QR / Order" onclick="shareQrOrder()">⇪</button>
    </div>

    <div class="qr-fetch-row">
      <span>Fetching your payment status</span>
      <span class="qr-spinner"></span>
    </div>

    <div class="qr-scan-caption">Scan QR code with any UPI app to pay</div>
    <div class="qr-apps-row">
      <div class="qr-app-pill">CRED</div>
      <div class="qr-app-pill">GPay</div>
      <div class="qr-app-pill">Pay</div>
      <div class="qr-app-pill">HDFC</div>
      <div class="qr-app-pill">BHIM</div>
      <div class="qr-app-pill">Paytm</div>
      <div class="qr-app-pill">UPI</div>
    </div>
    <div class="qr-more-text">&amp; more</div>

    <div class="qr-secure-text">100% Secure &amp; Encrypted</div>
    <div class="qr-meta-sub">UPI: Q955492157@ybl • No: 9696898751 • Order: <span id="qrOrderIdText">-</span></div>

    <button class="btn btn-success" onclick="openScreenshotUpload()">Payment Ho Gaya — Screenshot Upload Karein</button>
  </div>

  <!-- Step 4: Upload Screenshot & Auto OCR Check -->
  <div id="uploadBox" class="upload-box">
    <div class="section-title">4. Payment Screenshot Upload Karein:</div>
    <p style="font-size:12px;color:#94a3b8;">
      Active Order: <b id="uploadOrderLabel" style="color:#38bdf8;">-</b><br/>
      System check karega: Sahi Jagah (`Q955492157@ybl` / `9696898751`), Sahi Amount, Recharge Purpose (`CALRECHARGE`), aur Duplicate Screenshot.
    </p>
    <input type="file" id="screenshotInput" class="file-input" accept="image/*" onchange="handleScreenshotSelected(event)" />
    <img id="screenshotPreview" class="preview-img" alt="Screenshot Preview" />
    <button id="scanBtn" class="btn btn-success" disabled onclick="analyzeAndVerifyScreenshot()">Screenshot Check Karein & Unlock</button>
    <div id="checkResults" class="checklist" style="display:none;"></div>
  </div>
</div>

<script>
  const UPI_ID = "Q955492157@ybl";
  const MERCHANT_PHONE = "9696898751";
  const PAYEE_NAME = "Prepaid Calendar";

  let selectedAmount = null;
  let selectedDays = null;
  let selectedApp = null;
  let activeOrderId = null;
  let paymentAttempted = false;
  let appLeftForPayment = false;
  let currentDate = new Date();

  window.onload = function () {
    renderCalendar();
    checkUnlockStatus();
  };

  function renderCalendar() {
    const year = currentDate.getFullYear();
    const month = currentDate.getMonth();
    const monthNames = ["January","February","March","April","May","June","July","August","September","October","November","December"];
    document.getElementById("monthYear").innerText = `${monthNames[month]} ${year}`;
    const firstDay = new Date(year, month, 1).getDay();
    const daysInMonth = new Date(year, month + 1, 0).getDate();
    const today = new Date();
    const grid = document.getElementById("daysGrid");
    grid.innerHTML = "";

    for (let i = 0; i < firstDay; i++) {
      const empty = document.createElement("div");
      empty.className = "empty";
      grid.appendChild(empty);
    }
    for (let day = 1; day <= daysInMonth; day++) {
      const cell = document.createElement("div");
      cell.innerText = day;
      if (day === today.getDate() && month === today.getMonth() && year === today.getFullYear()) {
        cell.classList.add("today");
      }
      grid.appendChild(cell);
    }
  }

  function changeMonth(step) {
    currentDate.setMonth(currentDate.getMonth() + step);
    renderCalendar();
  }

  function checkUnlockStatus() {
    const expiryTime = localStorage.getItem("calendar_unlock_expiry");
    if (expiryTime && Date.now() < parseInt(expiryTime)) {
      document.getElementById("lockOverlay").style.display = "none";
      document.getElementById("statusBadge").innerText = "UNLOCKED";
      document.getElementById("statusBadge").className = "status-badge unlocked-badge";
      document.getElementById("validityBar").style.display = "flex";
      const expDate = new Date(parseInt(expiryTime));
      document.getElementById("expiryText").innerText = "Valid till: " + expDate.toLocaleDateString();
    } else {
      localStorage.removeItem("calendar_unlock_expiry");
      document.getElementById("lockOverlay").style.display = "flex";
      document.getElementById("statusBadge").innerText = "LOCKED";
      document.getElementById("statusBadge").className = "status-badge locked-badge";
      document.getElementById("validityBar").style.display = "none";
    }
  }

  function generateOrderId(amount) {
    const issued = JSON.parse(localStorage.getItem("issued_order_ids") || "[]");
    const used = JSON.parse(localStorage.getItem("used_order_ids") || "[]");
    let id = "";
    do {
      const rnd = Math.floor(10000 + Math.random() * 90000);
      const t = Date.now().toString().slice(-4);
      id = `CALRECHARGE-${amount}-${t}${rnd}`;
    } while (issued.includes(id) || used.includes(id));
    return id;
  }

  function recordIssuedOrder(orderId) {
    const issued = JSON.parse(localStorage.getItem("issued_order_ids") || "[]");
    if (!issued.includes(orderId)) {
      issued.push(orderId);
      localStorage.setItem("issued_order_ids", JSON.stringify(issued));
    }
  }

  function selectPlan(amount, days, el) {
    selectedAmount = amount;
    selectedDays = days;
    activeOrderId = null;
    document.querySelectorAll(".plan-card").forEach(c => c.classList.remove("selected"));
    el.classList.add("selected");
    document.getElementById("detailsBox").classList.remove("active");
    document.getElementById("upiBox").classList.remove("active");
    document.getElementById("qrScreen").classList.remove("active");
    document.getElementById("uploadBox").classList.remove("active");
  }

  function showPaymentDetails() {
    if (!selectedAmount) return alert("Pahle recharge plan select karein!");
    activeOrderId = generateOrderId(selectedAmount);
    document.getElementById("detailOrderId").innerText = activeOrderId;
    document.getElementById("detailPurposeTag").innerText = "CALRECHARGE (Fixed Purpose)";
    document.getElementById("detailAmount").innerText = `₹${selectedAmount}.00 (Fixed)`;
    document.getElementById("detailValidity").innerText = `${selectedDays} Days`;
    document.getElementById("detailsBox").classList.add("active");
    document.getElementById("upiBox").classList.remove("active");
    document.getElementById("qrScreen").classList.remove("active");
    document.getElementById("uploadBox").classList.remove("active");
  }

  function buildUpiParams(orderId) {
    const amt = selectedAmount.toFixed(2);
    return `pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(PAYEE_NAME)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(orderId)}&cu=INR&tn=${encodeURIComponent(orderId)}`;
  }

  function openSelfPay() {
    if (!activeOrderId) return;
    recordIssuedOrder(activeOrderId);
    selectedApp = null;
    document.querySelectorAll(".upi-item").forEach(i => i.classList.remove("selected"));
    document.getElementById("doneBtn").disabled = true;
    document.getElementById("notInstalledNote").style.display = "none";
    document.getElementById("qrScreen").classList.remove("active");
    document.getElementById("upiBox").classList.add("active");
  }

  function openQrPay() {
    if (!activeOrderId) return;
    recordIssuedOrder(activeOrderId);
    const upiIntent = `upi://pay?${buildUpiParams(activeOrderId)}`;
    document.getElementById("qrPayableAmount").innerText = `₹${selectedAmount}`;
    document.getElementById("qrOrderIdText").innerText = activeOrderId;
    document.getElementById("qrCodeImg").src = `https://api.qrserver.com/v1/create-qr-code/?size=360x360&margin=12&data=${encodeURIComponent(upiIntent)}`;
    document.getElementById("upiBox").classList.remove("active");
    document.getElementById("qrScreen").classList.add("active");
    document.getElementById("qrScreen").scrollIntoView({ behavior: "smooth", block: "start" });
  }

  function closeQrScreen() {
    document.getElementById("qrScreen").classList.remove("active");
  }

  async function shareQrOrder() {
    if (!activeOrderId || !selectedAmount) return;
    const upiIntent = `upi://pay?${buildUpiParams(activeOrderId)}`;
    const shareText = `Pay ₹${selectedAmount} to ${UPI_ID} (${MERCHANT_PHONE}) | Order: ${activeOrderId}\n${upiIntent}`;
    if (navigator.share) {
      try {
        await navigator.share({ title: "Prepaid Calendar QR", text: shareText });
        return;
      } catch (e) {}
    }
    navigator.clipboard?.writeText(shareText).catch(() => {});
    alert("Payment details copy ho gayi hain.");
  }

  function isMobileDevice() {
    return /Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
  }

  function selectUpiApp(app, el) {
    selectedApp = app;
    document.querySelectorAll(".upi-item").forEach(i => i.classList.remove("selected"));
    el.classList.add("selected");
    const doneBtn = document.getElementById("doneBtn");
    const note = document.getElementById("notInstalledNote");

    if (!isMobileDevice()) {
      doneBtn.disabled = true;
      note.style.display = "block";
    } else {
      doneBtn.disabled = false;
      note.style.display = "none";
    }
  }

  function getUpiDeepLink(app, orderId) {
    const params = buildUpiParams(orderId);
    if (app === "phonepe") return `phonepe://pay?${params}`;
    if (app === "paytm") return `paytmmp://pay?${params}`;
    if (app === "gpay") return `tez://upi/pay?${params}`;
    if (app === "navi") return `navi://upi/pay?${params}`;
    return `upi://pay?${params}`;
  }

  function startSelfUpiPayment() {
    if (!selectedApp || !selectedAmount || !activeOrderId) return;
    recordIssuedOrder(activeOrderId);
    const url = getUpiDeepLink(selectedApp, activeOrderId);
    const doneBtn = document.getElementById("doneBtn");
    const note = document.getElementById("notInstalledNote");

    appLeftForPayment = false;
    paymentAttempted = true;

    const onVis = () => { if (document.hidden) appLeftForPayment = true; };
    document.addEventListener("visibilitychange", onVis);

    window.location.href = url;

    setTimeout(() => {
      document.removeEventListener("visibilitychange", onVis);
      if (!appLeftForPayment && !document.hidden) {
        doneBtn.disabled = true;
        note.style.display = "block";
        paymentAttempted = false;
      }
    }, 1800);
  }

  document.addEventListener("visibilitychange", function () {
    if (!document.hidden && paymentAttempted && appLeftForPayment) {
      paymentAttempted = false;
      appLeftForPayment = false;
      openScreenshotUpload();
    }
  });

  function openScreenshotUpload() {
    document.getElementById("uploadOrderLabel").innerText = activeOrderId || "-";
    document.getElementById("uploadBox").classList.add("active");
    document.getElementById("uploadBox").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function handleScreenshotSelected(event) {
    const file = event.target.files[0];
    const preview = document.getElementById("screenshotPreview");
    const scanBtn = document.getElementById("scanBtn");
    if (!file) {
      preview.style.display = "none";
      scanBtn.disabled = true;
      return;
    }
    const reader = new FileReader();
    reader.onload = function (e) {
      preview.src = e.target.result;
      preview.style.display = "block";
      scanBtn.disabled = false;
    };
    reader.readAsDataURL(file);
  }

  async function getVisualHash(file) {
    const dataUrl = await new Promise((resolve, reject) => {
      const r = new FileReader();
      r.onload = () => resolve(r.result);
      r.onerror = reject;
      r.readAsDataURL(file);
    });
    const img = await new Promise((resolve, reject) => {
      const i = new Image();
      i.onload = () => resolve(i);
      i.onerror = reject;
      i.src = dataUrl;
    });
    const canvas = document.createElement("canvas");
    canvas.width = 16;
    canvas.height = 16;
    const ctx = canvas.getContext("2d");
    ctx.drawImage(img, 0, 0, 16, 16);
    const data = ctx.getImageData(0, 0, 16, 16).data;
    let hash = "";
    for (let i = 0; i < data.length; i += 4) {
      const gray = (data[i] + data[i + 1] + data[i + 2]) / 3;
      hash += gray > 128 ? "1" : "0";
    }
    return `${file.size}_${hash}`;
  }

  function renderCheckReport(items) {
    const box = document.getElementById("checkResults");
    box.style.display = "block";
    box.innerHTML = items.map(it =>
      `<div class="${it.ok ? 'pass' : 'fail'}">${it.ok ? '✅' : '❌'} ${it.label}</div>`
    ).join("");
  }

  async function analyzeAndVerifyScreenshot() {
    const fileInput = document.getElementById("screenshotInput");
    const scanBtn = document.getElementById("scanBtn");
    const msgBox = document.getElementById("messageBox");
    const file = fileInput.files[0];

    if (!file || !activeOrderId || !selectedAmount) {
      msgBox.className = "message-box msg-failed";
      msgBox.innerText = "Recharge faild rha";
      return;
    }

    scanBtn.disabled = true;
    scanBtn.innerText = "Screenshot Scan Ho Raha Hai...";

    const issuedOrders = JSON.parse(localStorage.getItem("issued_order_ids") || "[]");
    const usedOrders = JSON.parse(localStorage.getItem("used_order_ids") || "[]");
    const usedHashes = JSON.parse(localStorage.getItem("used_screenshot_hashes") || "[]");
    const usedUtrs = JSON.parse(localStorage.getItem("used_utr_ids") || "[]");

    try {
      const imgHash = await getVisualHash(file);
      const isUniqueImage = !usedHashes.includes(imgHash);

      const ocr = await Tesseract.recognize(file, "eng");
      const rawText = (ocr.data.text || "").toUpperCase();
      const cleanText = rawText.replace(/[^A-Z0-9@.]/g, "");

      const receiverOk =
        cleanText.includes("Q955492157@YBL") ||
        cleanText.includes("Q955492157") ||
        cleanText.includes(MERCHANT_PHONE) ||
        cleanText.includes("PREPAIDCALENDAR");

      const statusOk = /(PAID|SUCCESS|SUCCESSFUL|COMPLETED|SENT|DONE)/.test(rawText);

      const amountRegex = new RegExp(`(?:₹|RS\\.?|INR)?\\s*${selectedAmount}(?:\\.00)?\\b`);
      const amountOk = amountRegex.test(rawText) || cleanText.includes(String(selectedAmount));

      const compactOrder = activeOrderId.replace(/[^A-Z0-9]/g, "");
      const orderIdOk =
        issuedOrders.includes(activeOrderId) &&
        !usedOrders.includes(activeOrderId) &&
        (cleanText.includes(compactOrder) || cleanText.includes("CALRECHARGE"));

      const utrMatch = rawText.match(/\b\d{12}\b/);
      const extractedUtr = utrMatch ? utrMatch[0] : null;
      const utrUniqueOk = !extractedUtr || !usedUtrs.includes(extractedUtr);

      renderCheckReport([
        { ok: isUniqueImage, label: "Naya Screenshot (Duplicate Nahi Hai)" },
        { ok: receiverOk, label: "Sahi Jagah Payment (Q955492157@ybl / 9696898751)" },
        { ok: statusOk && amountOk, label: `Payment Success & Exact Amount (₹${selectedAmount})` },
        { ok: orderIdOk && utrUniqueOk, label: `Recharge Purpose & Unique Order (${activeOrderId})` }
      ]);

      if (isUniqueImage && receiverOk && statusOk && amountOk && orderIdOk && utrUniqueOk) {
        usedHashes.push(imgHash);
        usedOrders.push(activeOrderId);
        if (extractedUtr) usedUtrs.push(extractedUtr);

        localStorage.setItem("used_screenshot_hashes", JSON.stringify(usedHashes));
        localStorage.setItem("used_order_ids", JSON.stringify(usedOrders));
        localStorage.setItem("used_utr_ids", JSON.stringify(usedUtrs));

        const durationMs = selectedDays * 24 * 60 * 60 * 1000;
        const currentExpiry = parseInt(localStorage.getItem("calendar_unlock_expiry") || "0");
        const baseTime = currentExpiry > Date.now() ? currentExpiry : Date.now();
        localStorage.setItem("calendar_unlock_expiry", (baseTime + durationMs).toString());

        msgBox.className = "message-box msg-success";
        msgBox.innerText = "Recharge safal rha";
        activeOrderId = null;
        document.getElementById("qrScreen").classList.remove("active");
        checkUnlockStatus();
      } else {
        msgBox.className = "message-box msg-failed";
        msgBox.innerText = "Recharge faild rha";
      }
    } catch (err) {
      msgBox.className = "message-box msg-failed";
      msgBox.innerText = "Recharge faild rha";
    }

    scanBtn.disabled = false;
    scanBtn.innerText = "Screenshot Check Karein & Unlock";
  }
</script>

</body>
</html>


