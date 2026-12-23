<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calendar, Weather, Games & Recharge App</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700;800;900&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', 'Segoe UI', sans-serif; }
    body { background: #0f172a; color: #f8fafc; min-height: 100vh; display: flex; justify-content: center; align-items: flex-start; padding: 14px; }
    .app-container { width: 100%; max-width: 440px; background: #1e293b; border-radius: 20px; padding: 16px; box-shadow: 0 20px 40px rgba(0,0,0,0.5); border: 1px solid #334155; }

    /* Rupee Symbol & Number Styling */
    .rs-wrap { display: inline-flex; align-items: baseline; font-family: 'Inter', sans-serif; font-weight: 900; letter-spacing: -0.04em; }
    .rs-sym { font-weight: 900; margin-right: 1px; font-style: normal; }

    /* Login & SIM Purchase Portal */
    .login-card { background: #0f172a; border: 1px solid #334155; border-radius: 16px; padding: 20px; }
    .login-card h2 { font-size: 20px; color: #38bdf8; margin-bottom: 6px; }
    .phone-input, .select-box, .text-input, .idea-textarea { width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid #475569; background: #1e293b; color: #fff; font-size: 14px; font-weight: 600; margin-top: 8px; }
    .idea-textarea { min-height: 92px; resize: vertical; line-height: 1.45; }
    .login-hint-box { margin-top: 12px; padding: 10px 12px; border-radius: 10px; background: rgba(56,189,248,0.08); border: 1px solid rgba(56,189,248,0.28); font-size: 12px; color: #cbd5e1; line-height: 1.5; }
    .sim-portal-card { display: none; background: #0f172a; border: 1.5px solid #38bdf8; border-radius: 16px; padding: 18px; }
    .sim-portal-card.active { display: block; }
    .sim-badge-pill { display: inline-block; background: rgba(34,197,94,0.16); color: #4ade80; border: 1px solid #22c55e; font-size: 11px; font-weight: 800; padding: 4px 10px; border-radius: 999px; margin-bottom: 8px; }
    .sim-toggle-row { display: flex; align-items: center; gap: 8px; margin-top: 10px; padding: 10px 12px; border-radius: 10px; background: #0f172a; border: 1px solid #475569; font-size: 12.5px; font-weight: 700; color: #fde047; }

    /* Top Bar & Tabs */
    .topbar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding-bottom: 10px; margin-bottom: 10px; border-bottom: 1px solid #334155; }
    .topbar h2 { font-size: 18px; color: #38bdf8; }
    .live-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: #22c55e; margin-right: 4px; box-shadow: 0 0 8px #22c55e; }
    .user-identity-wrap { display: flex; flex-direction: column; align-items: flex-end; max-width: 195px; }
    .user-pill { font-size: 11.5px; font-weight: 800; padding: 4px 10px; border-radius: 20px; background: rgba(56,189,248,0.15); color: #38bdf8; border: 1px solid #38bdf8; }
    .vip-pill { background: rgba(250,204,21,0.18); color: #facc15; border-color: #facc15; }
    .user-owner-sub { font-size: 10.5px; font-weight: 700; color: #e2e8f0; margin-top: 3px; padding-right: 2px; text-align: right; word-break: break-all; }
    .user-sms-sub { font-size: 10px; font-weight: 700; color: #7dd3fc; margin-top: 1px; padding-right: 2px; text-align: right; word-break: break-all; }
    .btn-mini { padding: 6px 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #e2e8f0; font-size: 12px; font-weight: 700; cursor: pointer; }

    .nav-tabs { display: grid; grid-template-columns: repeat(6, 1fr); gap: 3px; margin-bottom: 12px; }
    .nav-tabs.vip-has-system { grid-template-columns: repeat(7, 1fr); }
    .nav-tab { padding: 8px 1px; border-radius: 9px; border: 1.5px solid #334155; background: #0f172a; color: #cbd5e1; font-size: 9px; font-weight: 800; cursor: pointer; text-align: center; white-space: nowrap; }
    .nav-tab.active { background: #0284c7; border-color: #38bdf8; color: #fff; }
    .nav-tab.vip-sys-tab { border-color: rgba(250,204,21,0.55); color: #fde047; }
    .nav-tab.vip-sys-tab.active { background: #ca8a04; border-color: #facc15; color: #0f172a; }
    .nav-tab.has-alert { border-color: #facc15; color: #fde047; }

    /* Live System Banner for all Users */
    .live-system-banner {
      display: none;
      background: linear-gradient(135deg, #1e1b4b, #312e81);
      border: 1.5px solid #facc15;
      border-radius: 14px;
      padding: 11px 13px;
      margin-bottom: 12px;
      font-size: 12.5px;
      color: #fef08a;
      line-height: 1.45;
    }
    .live-system-banner.active { display: block; }
    .live-sys-claim-btn {
      margin-top: 8px;
      padding: 7px 12px;
      border: none;
      border-radius: 8px;
      background: #facc15;
      color: #0f172a;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    /* System Tab Panel (VIP Only) */
    .sys-idea-card {
      background: #1e293b;
      border: 1px solid #facc15;
      border-radius: 14px;
      padding: 13px;
      margin-bottom: 12px;
    }
    .sys-chip-row { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
    .sys-example-chip {
      background: #0f172a;
      border: 1px solid #475569;
      color: #cbd5e1;
      padding: 5px 9px;
      border-radius: 999px;
      font-size: 10.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .sys-example-chip:hover { border-color: #facc15; color: #fde047; }
    .sys-log-item {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 10px 12px;
      margin-top: 8px;
      font-size: 12px;
      line-height: 1.45;
    }
    .sys-log-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
    .sys-badge-type { font-size: 10px; font-weight: 900; padding: 2px 7px; border-radius: 999px; background: rgba(250,204,21,0.18); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .sys-preview-box {
      display: none;
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 10px;
      background: rgba(34,197,94,0.12);
      border: 1px solid #22c55e;
      font-size: 12px;
      color: #dcfce7;
      line-height: 1.45;
    }

    /* Message Box */
    .msg-list { display: grid; gap: 12px; margin-top: 8px; }
    .sms-bubble-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 16px;
      padding: 15px 16px;
      color: #1e293b;
      font-size: 14.5px;
      line-height: 1.55;
      box-shadow: 0 4px 14px rgba(0,0,0,0.22);
      position: relative;
    }
    .sms-bubble-card.expired-sms { border-color: #fca5a5; background: #fff8f8; }
    .sms-header-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; padding-bottom: 6px; border-bottom: 1px solid #e2e8f0; font-size: 12px; color: #475569; font-weight: 700; }
    .sms-del-mini { background: #f1f5f9; color: #334155; border: 1px solid #cbd5e1; border-radius: 6px; padding: 3px 8px; font-size: 11px; font-weight: 700; cursor: pointer; }
    .msg-continue-btn { width: 100%; margin-top: 10px; padding: 10px 12px; border: none; border-radius: 10px; background: #2563eb; color: #ffffff; font-size: 13px; font-weight: 800; cursor: pointer; }

    .section-card { display: none; background: #0f172a; border: 1px solid #334155; border-radius: 16px; padding: 14px; margin-bottom: 14px; position: relative; }
    .section-card.active-view { display: block; }
    .section-title { font-size: 15px; font-weight: 700; color: #e2e8f0; margin-bottom: 8px; }
    .muted { font-size: 12px; color: #94a3b8; line-height: 1.45; }

    /* Lock Overlay */
    .module-lock { position: absolute; inset: 0; background: rgba(15,23,42,0.95); backdrop-filter: blur(5px); border-radius: 16px; display: none; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; z-index: 8; }
    .module-lock.active { display: flex; }

    /* Calendar */
    .cal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .cal-head button { background: #1e293b; color: #fff; border: 1px solid #475569; padding: 6px 12px; border-radius: 8px; cursor: pointer; }
    .weekdays, .days-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 5px; text-align: center; }
    .weekdays div { font-size: 11px; color: #94a3b8; font-weight: 700; padding-bottom: 4px; }
    .days-grid div { padding: 10px 0; background: #1e293b; border-radius: 8px; font-size: 13px; font-weight: 600; }
    .days-grid div.today { background: #0284c7; color: #fff; }
    .days-grid div.empty { background: transparent; }

    /* Weather */
    .place-chips { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 10px; }
    .place-chip { background: #1e293b; border: 1px solid #475569; color: #e2e8f0; padding: 7px 11px; border-radius: 20px; font-size: 12px; font-weight: 700; cursor: pointer; }
    .place-chip.active { background: #0284c7; border-color: #38bdf8; color: #fff; }
    .forecast-list { margin-top: 12px; display: grid; gap: 8px; }
    .forecast-item { display: flex; justify-content: space-between; align-items: center; background: #1e293b; border: 1px solid #334155; border-radius: 10px; padding: 10px 12px; font-size: 13px; }
    .temp-badge { font-weight: 800; color: #38bdf8; }

    /* Game Switcher & Arrow Escape + Bloxorz Game */
    .game-selector-bar { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .game-sel-btn { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12px; font-weight: 800; cursor: pointer; }
    .game-sel-btn.active { background: #0284c7; color: #ffffff; }

    .arrow-game-hud { display: flex; justify-content: space-between; align-items: center; gap: 6px; background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 10px 12px; margin-bottom: 10px; }
    .ag-stat { font-size: 12px; font-weight: 800; color: #e2e8f0; }
    .ag-stat span { color: #38bdf8; font-size: 14px; font-weight: 900; }
    .ag-diff-badge { font-size: 10.5px; font-weight: 800; padding: 3px 8px; border-radius: 999px; background: rgba(250,204,21,0.16); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .arrow-canvas-wrap { position: relative; background: #ffffff; border-radius: 14px; padding: 8px; border: 2px solid #cbd5e1; box-shadow: inset 0 2px 8px rgba(0,0,0,0.08); display: flex; justify-content: center; align-items: center; overflow: hidden; }
    #arrowPuzzleCanvas { width: 100%; max-width: 368px; aspect-ratio: 1 / 1; display: block; touch-action: manipulation; cursor: pointer; }
    .ag-win-overlay { display: none; position: absolute; inset: 0; background: rgba(15,23,42,0.92); flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; border-radius: 12px; z-index: 4; }
    .ag-win-overlay.active { display: flex; }
    .ag-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }

    /* Bloxorz Isometric Block Roll Game */
    .blox-canvas-wrap { position: relative; background: linear-gradient(180deg, #9a2408 0%, #c2410c 45%, #3b0d06 100%); border-radius: 14px; padding: 4px; border: 2px solid #ea580c; box-shadow: 0 8px 20px rgba(0,0,0,0.4); overflow: hidden; }
    #bloxorzCanvas { width: 100%; aspect-ratio: 4 / 3; display: block; touch-action: none; cursor: pointer; border-radius: 10px; }
    .blox-dpad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 7px; max-width: 240px; margin: 12px auto 4px; }
    .blox-btn { padding: 13px 0; border-radius: 12px; border: 1.5px solid #475569; background: #1e293b; color: #f8fafc; font-size: 16px; font-weight: 900; cursor: pointer; user-select: none; }
    .blox-btn:active { background: #0284c7; border-color: #38bdf8; transform: scale(0.96); }
    .blox-legend { display: flex; justify-content: space-around; flex-wrap: wrap; gap: 6px; margin-top: 8px; font-size: 11px; color: #cbd5e1; background: #1e293b; padding: 7px 10px; border-radius: 10px; border: 1px solid #334155; }

    /* Sub-tabs inside Recharge */
    .recharge-subtabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .r-subtab { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12.5px; font-weight: 800; cursor: pointer; }
    .r-subtab.active { background: #1d4ed8; color: #ffffff; }

    /* Plans List */
    .plans-stack { display: grid; gap: 14px; }
    .plan-card-row { background: #ffffff; color: #0f172a; border-radius: 18px; padding: 14px 16px 16px; border: 1px solid #e2e8f0; box-shadow: 0 6px 18px rgba(0,0,0,0.18); }
    .plan-top-strip { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 10px; }
    .plan-tag-pill { display: inline-block; background: #f97316; color: #ffffff; font-size: 10px; font-weight: 900; padding: 4px 10px; border-radius: 6px; letter-spacing: 0.3px; text-transform: uppercase; }
    .plan-tag-datapack { background: #0284c7; color: #ffffff; }
    .plan-net-badge { font-size: 11px; font-weight: 900; color: #e11d48; letter-spacing: 0.5px; text-transform: uppercase; font-style: italic; }
    .plan-net-badge.net-4g { color: #1d4ed8; font-style: normal; }
    .plan-main-line { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .plan-price-big { font-size: 29px; font-weight: 900; color: #0f172a; letter-spacing: -0.04em; line-height: 1; }
    .plan-specs-group { display: flex; gap: 12px; align-items: flex-start; flex: 1; justify-content: flex-end; margin-right: 4px; }
    .plan-spec-col { font-size: 11.5px; line-height: 1.35; color: #475569; }
    .plan-spec-lbl { color: #64748b; font-weight: 600; font-size: 10.5px; }
    .plan-spec-val { color: #0f172a; font-weight: 800; font-size: 12px; margin-top: 2px; }
    .buy-pill-btn { background: #1d4ed8; color: #ffffff; border: none; border-radius: 999px; padding: 10px 20px; font-size: 14px; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .plan-sub-footer { margin-top: 10px; padding-top: 8px; border-top: 1px solid #f1f5f9; display: flex; justify-content: space-between; align-items: center; font-size: 11.5px; color: #475569; font-weight: 700; }
    .vip-card-controls { display: flex; gap: 8px; margin-top: 10px; padding-top: 8px; border-top: 1px solid #f1f5f9; }
    .btn-sm { padding: 6px 10px; border-radius: 8px; border: none; font-size: 12px; font-weight: 700; cursor: pointer; }
    .btn-edit { background: #eab308; color: #0f172a; }
    .btn-del { background: #ef4444; color: #fff; }

    /* Plan Details Sheet */
    .details-sheet { display: none; background: #ffffff; color: #0f172a; border-radius: 22px; padding: 16px 16px 20px; margin-top: 6px; border: 1px solid #e2e8f0; }
    .details-sheet.active { display: block; }
    .ds-nav-bar { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
    .ds-back-arrow { background: transparent; border: none; font-size: 22px; font-weight: 800; color: #0f172a; cursor: pointer; line-height: 1; padding: 2px 4px; }
    .ds-nav-title { font-size: 16px; font-weight: 800; color: #0f172a; line-height: 1.2; }
    .ds-nav-phone { font-size: 14px; font-weight: 600; color: #475569; margin-top: 1px; }
    .ds-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .ds-price { font-size: 38px; font-weight: 900; color: #0f172a; letter-spacing: -0.04em; line-height: 1; }
    .ds-change-link { background: transparent; border: none; font-size: 14px; font-weight: 800; color: #1d4ed8; cursor: pointer; }
    .ds-badge { display: inline-block; background: #f97316; color: #ffffff; font-size: 11px; font-weight: 900; padding: 5px 10px; border-radius: 6px; margin-bottom: 16px; text-transform: uppercase; letter-spacing: 0.3px; }
    .ds-badge.is-dp { background: #0284c7; }
    .ds-title-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ds-section-heading { font-size: 16px; font-weight: 800; color: #0f172a; }
    .ds-true-5g { font-size: 12px; font-weight: 900; color: #e11d48; font-style: italic; letter-spacing: 0.4px; }
    .ds-true-4g { font-size: 12px; font-weight: 900; color: #1d4ed8; letter-spacing: 0.4px; }
    .ds-grid { display: grid; grid-template-columns: 1fr 1fr; border: 1px solid #e2e8f0; border-radius: 14px; overflow: hidden; background: #f8fafc; margin-bottom: 16px; }
    .ds-cell { padding: 13px 14px; border-bottom: 1px solid #e2e8f0; font-size: 13.5px; display: flex; align-items: center; }
    .ds-cell.lbl { color: #475569; font-weight: 600; border-right: 1.5px solid #cbd5e1; background: #f8fafc; }
    .ds-cell.val { color: #0f172a; font-weight: 800; background: #ffffff; justify-content: flex-start; word-break: break-word; }
    .ds-grid .ds-cell:nth-last-child(1), .ds-grid .ds-cell:nth-last-child(2) { border-bottom: none; }
    .no-plan-warning { display: none; background: #fee2e2; border: 1px solid #ef4444; color: #991b1b; border-radius: 12px; padding: 10px 12px; font-size: 12.5px; font-weight: 800; margin-bottom: 12px; text-align: center; }
    .pay-cta-btn { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #1d4ed8; color: #ffffff; font-size: 17px; font-weight: 800; cursor: pointer; }
    .pay-cta-btn:disabled { background: #94a3b8; color: #f1f5f9; cursor: not-allowed; opacity: 0.75; }

    /* Payment Options Box */
    .pay-methods-box { display: none; background: #f8fafc; color: #0f172a; border-radius: 18px; padding: 16px; margin-top: 14px; border: 1px solid #cbd5e1; }
    .pay-methods-box.active { display: block; }
    .pm-section-lbl { font-size: 14px; font-weight: 800; color: #0f172a; margin-bottom: 10px; }
    .pay-qr-row { display: flex; align-items: center; justify-content: space-between; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 14px; padding: 13px 14px; cursor: pointer; margin-bottom: 14px; }
    .pay-qr-left { display: flex; align-items: center; gap: 12px; font-size: 15px; font-weight: 700; color: #0f172a; }
    .qr-glyph { width: 34px; height: 34px; border-radius: 10px; background: #eff6ff; color: #1d4ed8; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: 900; border: 1px solid #bfdbfe; }
    .upi-apps-list { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .upi-choice-btn { display: flex; align-items: center; justify-content: center; gap: 8px; padding: 12px 10px; border-radius: 12px; background: #ffffff; border: 1.5px solid #cbd5e1; color: #0f172a; font-size: 13px; font-weight: 800; cursor: pointer; }
    .upi-logo-dot { width: 22px; height: 22px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 900; color: #fff; }
    .dot-phonepe { background: #5f259f; }
    .dot-paytm { background: #00baf2; }
    .dot-gpay { background: #1a73e8; }
    .dot-navi { background: #00b894; }
    .not-installed-banner { display: none; margin-top: 10px; padding: 10px; border-radius: 10px; background: #fee2e2; border: 1px solid #ef4444; color: #991b1b; font-size: 13px; font-weight: 800; text-align: center; }
    .pending-4hr-note { display: none; margin-top: 10px; padding: 10px; border-radius: 10px; background: #eff6ff; border: 1px solid #93c5fd; color: #1e3a8a; font-size: 12px; font-weight: 700; }

    /* My Plan Card + Live Data / MB Meter */
    .myplan-card { background: #1d4ed8; color: #ffffff; border-radius: 18px; overflow: hidden; margin-bottom: 12px; box-shadow: 0 10px 24px rgba(29,78,216,0.35); }
    .myplan-top { padding: 16px; }
    .myplan-num-row { display: flex; justify-content: space-between; align-items: flex-start; font-size: 15px; font-weight: 700; margin-bottom: 10px; }
    .myplan-owner-tag { font-size: 12px; font-weight: 700; color: #bfdbfe; margin-top: 2px; }
    .myplan-sms-tag { font-size: 12px; font-weight: 700; color: #e0f2fe; margin-top: 2px; word-break: break-all; }
    .myplan-crown-line { font-size: 13px; font-weight: 700; color: #fde047; margin-bottom: 6px; }
    .myplan-big-days { font-size: 32px; font-weight: 900; line-height: 1.1; }
    .myplan-sub-row { display: flex; justify-content: space-between; font-size: 12px; color: #dbeafe; margin-top: 8px; }
    .myplan-bottom { background: #ffffff; color: #0f172a; padding: 14px 16px; }
    .myplan-meta-grid { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
    .myplan-label { font-size: 11px; color: #64748b; font-weight: 700; }
    .myplan-val { font-size: 17px; font-weight: 900; color: #0f172a; margin-top: 2px; }
    .myplan-val-red { font-size: 16px; font-weight: 900; color: #dc2626; margin-top: 2px; }
    .upcoming-badge { display: inline-block; margin-left: 6px; background: #dbeafe; color: #1d4ed8; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 999px; }
    .myplan-benefits-box { margin-top: 10px; padding-top: 10px; border-top: 1px solid #e2e8f0; font-size: 12px; font-weight: 700; color: #1e293b; }

    /* Live Data Balance Box inside My Plan */
    .data-meter-card { margin-top: 12px; background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 14px; padding: 12px; }
    .data-meter-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
    .data-meter-title { font-size: 12px; font-weight: 800; color: #475569; text-transform: uppercase; }
    .data-meter-big { font-size: 22px; font-weight: 900; color: #1d4ed8; }
    .data-meter-big.is-zero { color: #dc2626; }
    .data-bar-bg { width: 100%; height: 9px; background: #e2e8f0; border-radius: 999px; overflow: hidden; margin: 6px 0 8px; }
    .data-bar-fill { height: 100%; background: #16a34a; border-radius: 999px; transition: width 0.4s ease; }
    .data-breakdown-row { display: flex; justify-content: space-between; font-size: 11.5px; font-weight: 700; color: #334155; }
    .upcoming-info-note { margin-top: 8px; font-size: 11px; font-weight: 700; color: #0369a1; background: #f0f9ff; border: 1px solid #bae6fd; border-radius: 8px; padding: 7px 9px; }
    .repeat-plan-btn { width: 100%; margin-top: 10px; padding: 10px 12px; border: none; border-radius: 10px; background: #1d4ed8; color: #ffffff; font-size: 13px; font-weight: 800; cursor: pointer; }

    /* VIP Boxes */
    .vip-free-box { display: none; background: #1e293b; border: 1px solid #facc15; border-radius: 14px; padding: 12px; margin-bottom: 14px; }
    .vip-active-offer-bar { background: rgba(250,204,21,0.12); border: 1px dashed #facc15; border-radius: 10px; padding: 10px; margin-top: 10px; }
    .vip-admin-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 10px; }
    .vip-admin-tab-btn { padding: 8px 6px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #cbd5e1; font-size: 11.5px; font-weight: 800; cursor: pointer; }
    .vip-admin-tab-btn.active { background: #facc15; color: #0f172a; border-color: #facc15; }

    .btn { width: 100%; padding: 12px; border: none; border-radius: 12px; font-size: 14px; font-weight: 700; cursor: pointer; margin-top: 8px; }
    .btn-success { background: #16a34a; color: #fff; }
    .btn-success:disabled { background: #334155; color: #64748b; cursor: not-allowed; }
    .btn-danger { background: #dc2626; color: #fff; }
    .btn-cam { background: #0284c7; color: #fff; }

    /* Fullscreen QR Modal */
    .full-qr-modal { display: none; position: fixed; inset: 0; background: #ffffff; color: #0f172a; z-index: 999; overflow-y: auto; padding: 10px 12px 28px; }
    .full-qr-modal.active { display: block; }
    .fqr-inner { max-width: 420px; margin: 0 auto; }
    .fqr-header { display: flex; align-items: center; gap: 10px; margin-bottom: 2px; }
    .fqr-back { background: transparent; border: none; font-size: 24px; font-weight: 700; color: #0f172a; cursor: pointer; padding: 2px 6px; }
    .fqr-title { font-size: 20px; font-weight: 700; color: #0f172a; }
    .fqr-payable { font-size: 17px; font-weight: 600; color: #1e293b; margin-left: 36px; margin-bottom: 10px; }
    .fqr-payable b { font-weight: 800; color: #0f172a; }
    .fqr-paying-for { text-align: center; font-size: 15px; font-weight: 600; color: #334155; margin-bottom: 8px; }
    .fqr-paying-for b { font-weight: 800; color: #0f172a; }
    .fqr-card-shell { background: #ffffff; padding: 8px 4px 12px; margin-bottom: 10px; }
    .fqr-card-amt { text-align: center; font-size: 24px; font-weight: 900; color: #0f172a; margin-bottom: 10px; }
    .fqr-box { width: 320px; height: 320px; max-width: 92vw; max-height: 92vw; margin: 0 auto 14px; background: #ffffff; display: flex; align-items: center; justify-content: center; }
    .fqr-box canvas, .fqr-box img { width: 316px !important; height: 316px !important; display: block; image-rendering: pixelated; }
    .fqr-share-row { display: flex; justify-content: center; margin-bottom: 10px; }
    .fqr-share-btn { width: 46px; height: 46px; border-radius: 50%; border: 1px solid #e2e8f0; background: #ffffff; color: #1d4ed8; display: inline-flex; align-items: center; justify-content: center; cursor: pointer; }
    .fqr-status { display: flex; justify-content: center; align-items: center; gap: 10px; font-size: 16px; font-weight: 700; color: #0f172a; }
    .fqr-spin { width: 22px; height: 22px; border: 3px solid #cbd5e1; border-top-color: #2563eb; border-radius: 50%; animation: spin 0.9s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .fqr-scan-lbl { text-align: center; font-size: 15px; font-weight: 700; color: #1e293b; margin-bottom: 10px; }
    .fqr-icons { display: flex; justify-content: center; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
    .fqr-icon { width: 36px; height: 36px; border-radius: 50%; border: 1px solid #e2e8f0; background: #ffffff; font-size: 10px; font-weight: 800; display: flex; align-items: center; justify-content: center; color: #0f172a; }
    .fqr-more { text-align: center; font-size: 12px; color: #64748b; margin-bottom: 10px; }
    .fqr-powered { text-align: center; font-size: 14px; color: #0f172a; font-weight: 700; margin-bottom: 14px; }

    .qr-ss-panel { display: none; background: #0f172a; color: #f8fafc; border-radius: 14px; padding: 14px; margin-top: 14px; border: 1px solid #334155; }
    .qr-ss-panel.active { display: block; }
    .upload-mode-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .file-input { width: 100%; padding: 10px; background: #1e293b; border: 1px dashed #38bdf8; border-radius: 10px; color: #e2e8f0; margin: 8px 0; font-size: 12px; }
    .preview-img { width: 100%; max-height: 190px; object-fit: contain; border-radius: 10px; margin-top: 6px; display: none; }
    .checklist { margin-top: 8px; font-size: 12px; line-height: 1.55; background: #1e293b; padding: 10px; border-radius: 10px; }
    .pass { color: #4ade80; font-weight: 600; }
    .fail { color: #f87171; font-weight: 600; }

    /* Payment Result Card */
    .result-card-view { display: none; border-radius: 18px; padding: 20px 16px 22px; margin-bottom: 14px; flex-direction: column; justify-content: space-between; gap: 14px; }
    .result-card-view.active { display: flex; }
    .result-card-failed { background: #ffffff; color: #1e293b; border: 1.5px solid #fecdd3; }
    .result-card-success { background: #ffffff; color: #1e293b; border: 1.5px solid #bbf7d0; }
    .result-preview-box { background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 14px; padding: 15px 16px; text-align: left; font-size: 14.5px; line-height: 1.55; color: #1e293b; }
    .res-title-green { color: #16a34a; font-size: 19px; font-weight: 800; margin-bottom: 4px; }
    .res-title-red { color: #dc2626; font-size: 19px; font-weight: 800; margin-bottom: 4px; }
    .msg-blue-hl { color: #1d4ed8; text-decoration: underline; font-weight: 500; word-break: break-all; }
    .result-btn-confirm { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #16a34a; color: #ffffff; font-size: 16px; font-weight: 800; cursor: pointer; }
    .result-btn-confirm.is-failed { background: #dc2626; }
  </style>
</head>
<body>

<div class="app-container">
  <!-- Login Gate (State + 10-Digit Number) -->
  <div id="loginScreen" class="login-card">
    <h2>📱 Number Login</h2>
    <p class="muted">Login karte samay apna <b>State</b> aur <b>10-Digit Number</b> daalein.</p>

    <select id="loginStateSelect" class="select-box">
      <option value="">-- Apna State Chunein --</option>
    </select>

    <input type="tel" id="loginPhoneInput" class="phone-input" maxlength="10" placeholder="10-Digit Active Phone Number" oninput="onLoginPhoneTyping()" />

    <button class="btn" style="background:#0284c7;color:#fff;" onclick="loginWithPhone()">Login &amp; Start</button>

    <div id="loginSimHintBox" class="login-hint-box">
      🆕 Naya SIM / 10-Digit Number lene ke liye <b>9696898751</b> daal kar login karein.
    </div>
  </div>

  <!-- SIM Number Purchase Portal (9696898751) -->
  <div id="simPurchasePortal" class="sim-portal-card">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
      <span class="sim-badge-pill">🆕 NEW NUMBER REGISTRATION PORTAL</span>
      <button class="btn-mini" onclick="exitSimPurchasePortal()">← Back to Login</button>
    </div>
    <h2 style="font-size:19px;color:#38bdf8;margin-bottom:6px;">Apna Pasandida Number Lein</h2>
    <p id="simPortalSubtitle" class="muted" style="margin-bottom:10px;">Owner Name, State aur apni marzi ka 10-digit number daalein.</p>

    <label class="muted" style="font-weight:700;color:#e2e8f0;">1. Owner Name:</label>
    <input type="text" id="simOwnerNameInput" class="text-input" placeholder="e.g. Rahul Kumar" />

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">2. State Chunein:</label>
    <select id="simStateSelect" class="select-box">
      <option value="">-- State Select Karein --</option>
    </select>

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">3. Apni Marzi ka 10-Digit Number Likhein:</label>
    <input type="tel" id="simDesiredNumberInput" class="phone-input" maxlength="10" placeholder="10-Digit Choice Number (e.g. 9876543210)" />

    <button id="simActionBtn" class="btn btn-success" style="margin-top:14px;" onclick="startSimRegistrationPayment()">Register &amp; Pay ₹5</button>

    <div id="simPayMethodsBox" class="pay-methods-box">
      <div id="simPayTitleLbl" class="pm-section-lbl">₹5 Registration Payment — UPI</div>
      <div class="pay-qr-row" onclick="openSimPurchaseQrModal()">
        <div class="pay-qr-left">
          <div class="qr-glyph">▦</div>
          <span id="simQrRowText">Pay ₹5 via QR (Scan &amp; Pay)</span>
        </div>
        <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
      </div>

      <div class="pm-section-lbl">UPI Apps</div>
      <div class="upi-apps-list">
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('phonepe')"><span class="upi-logo-dot dot-phonepe">Pe</span><span>PhonePe</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('paytm')"><span class="upi-logo-dot dot-paytm">Pt</span><span>Paytm</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('gpay')"><span class="upi-logo-dot dot-gpay">G</span><span>Google Pay</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('navi')"><span class="upi-logo-dot dot-navi">Nv</span><span>Navi</span></button>
      </div>

      <div id="simAppNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>
      <button class="btn" style="background:#1d4ed8;color:#fff;margin-top:12px;" onclick="openSimProofDirectly()">Payment Screenshot / Photo Upload Karein</button>
    </div>

    <div id="simSuccessBox" style="display:none;margin-top:14px;background:#052e16;border:1.5px solid #22c55e;border-radius:14px;padding:14px;color:#dcfce7;">
      <div style="font-size:16px;font-weight:900;color:#4ade80;margin-bottom:6px;">✅ Number Active Ho Gaya Hai!</div>
      <div id="simSuccessSummary" style="font-size:13px;line-height:1.55;"></div>
      <button class="btn btn-success" style="margin-top:10px;" onclick="loginWithNewlyPurchasedSim()">Abhi Login Karein ▶</button>
    </div>
  </div>

  <!-- Main App -->
  <div id="mainApp" style="display:none;">
    <div class="topbar">
      <h2><span class="live-dot" title="Live Database Connected"></span>Prepaid App</h2>
      <div style="display:flex;align-items:center;gap:6px;">
        <div class="user-identity-wrap">
          <span id="userBadge" class="user-pill">-</span>
          <span id="userOwnerNameSub" class="user-owner-sub"></span>
          <span id="userSmsTargetSub" class="user-sms-sub"></span>
        </div>
        <button class="btn-mini" onclick="logoutUser()">Logout</button>
      </div>
    </div>

    <!-- Live System Idea Banner -->
    <div id="liveSystemBanner" class="live-system-banner">
      <div id="liveSystemBannerText"></div>
      <button id="liveSystemClaimBtn" class="live-sys-claim-btn" style="display:none;" onclick="claimLiveSystemBonusData()">🎁 Free Data Claim Karein</button>
    </div>

    <div id="mainNavTabs" class="nav-tabs">
      <button id="tabCalendar" class="nav-tab active" onclick="switchMainTab('calendar')">Calendar</button>
      <button id="tabWeather" class="nav-tab" onclick="switchMainTab('weather')">Weather</button>
      <button id="tabGame" class="nav-tab" onclick="switchMainTab('game')">Game</button>
      <button id="tabRecharge" class="nav-tab" onclick="switchMainTab('recharge')">Recharge</button>
      <button id="tabMyPlan" class="nav-tab" onclick="switchMainTab('myplan')">My Plan</button>
      <button id="tabMessage" class="nav-tab" onclick="switchMainTab('message')">Message</button>
      <button id="tabSystem" class="nav-tab vip-sys-tab" style="display:none;" onclick="switchMainTab('system')">System</button>
    </div>

    <!-- Payment Result Card -->
    <div id="paymentResultCard" class="result-card-view">
      <div id="resMessagePreview" class="result-preview-box"></div>
      <button id="resConfirmBtn" class="result-btn-confirm" onclick="onConfirmResultAction()">Confirm</button>
    </div>

    <!-- Tab 1: Calendar -->
    <div id="viewCalendar" class="section-card active-view">
      <div id="calendarLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="calLockTitle" style="font-weight:800;font-size:15px;">Calendar Locked Hai</div>
        <p id="calLockDesc" class="muted" style="margin-top:4px;">Recharge tab se plan lein ya agar MB khatam ho gaya hai to Data Pack lein.</p>
      </div>
      <div class="section-title">📅 Calendar <span id="calExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
      <div class="cal-head">
        <button onclick="changeMonth(-1)">◀</button>
        <strong id="monthYear"></strong>
        <button onclick="changeMonth(1)">▶</button>
      </div>
      <div class="weekdays"><div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div></div>
      <div id="daysGrid" class="days-grid"></div>
    </div>

    <!-- Tab 2: India 7-Day Real Weather -->
    <div id="viewWeather" class="section-card">
      <div id="weatherLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="weaLockTitle" style="font-weight:800;font-size:15px;">Weather Locked Hai</div>
        <p id="weaLockDesc" class="muted" style="margin-top:4px;">Recharge tab se plan lein ya agar MB khatam ho gaya hai to Data Pack lein.</p>
      </div>
      <div class="section-title">🌦️ India 7-Day Real Weather <span id="weatherExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
      <label class="muted">Rajya (State) Chunein:</label>
      <select id="stateSelect" class="select-box" onchange="onStateChange()"><option value="">-- Rajya Select Karein --</option></select>
      <div id="placesContainer" style="display:none;margin-top:10px;">
        <div class="muted">Is rajya ke Jile aur Kasbe (Click karke 7-day weather dekhein):</div>
        <div id="placeChips" class="place-chips"></div>
        <input type="text" id="customTownInput" class="text-input" placeholder="Koi aur jila ya kasba search karein..." onkeydown="if(event.key==='Enter') searchCustomTown()" />
        <button class="btn-mini" style="margin-top:6px;" onclick="searchCustomTown()">Search Jila / Kasba</button>
      </div>
      <div id="weatherResult" class="forecast-list"></div>
    </div>

    <!-- Tab 3: Unlimited Games -->
    <div id="viewGame" class="section-card">
      <div id="gameLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="gameLockTitle" style="font-weight:800;font-size:15px;">Games Locked Hain</div>
        <p id="gameLockDesc" class="muted" style="margin-top:4px;max-width:290px;">Khelne ke liye Recharge tab se plan lein. VIP number (9120468311) ke liye hamesha free hai.</p>
        <button class="btn" style="background:#0284c7;color:#fff;max-width:220px;margin-top:12px;" onclick="switchMainTab('recharge')">Recharge Karein</button>
      </div>

      <div class="game-selector-bar">
        <button id="selBloxorzGameBtn" class="game-sel-btn active" onclick="switchActiveGame('BLOXORZ')">🧱 Bloxorz (3D Block)</button>
        <button id="selArrowGameBtn" class="game-sel-btn" onclick="switchActiveGame('ARROW')">🏹 Arrow Escape</button>
      </div>

      <div id="bloxorzGameContainer">
        <div class="section-title">🧱 Bloxorz — Rolling Block Puzzle <span id="gameExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
        <p class="muted" style="margin-bottom:8px;">Block ko roll karke seedha karke <b>Square Hole</b> me girayein!</p>
        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="bxLevelNum">1</span></div>
          <div class="ag-stat">Moves: <span id="bxMovesCount">0</span></div>
          <div id="bxDiffLabel" class="ag-diff-badge">Stage 1 • Easy</div>
        </div>
        <div class="blox-canvas-wrap">
          <canvas id="bloxorzCanvas" width="760" height="570"></canvas>
          <div id="bxWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🏆</div>
            <div id="bxWinTitle" style="font-size:18px;font-weight:900;color:#4ade80;">Bloxorz Level 1 Clear!</div>
            <p id="bxWinSub" class="muted" style="color:#e2e8f0;margin-top:4px;">Agla level aur zyada kathin hoga!</p>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextBloxorzLevel()">Next Level ▶</button>
          </div>
        </div>
        <div class="blox-legend">
          <span>⬜ Normal Tile</span>
          <span style="color:#fdba74;">🟧 Fragile</span>
          <span style="color:#7dd3fc;">🔘 Switch</span>
        </div>
        <div class="blox-dpad">
          <div></div><button class="blox-btn" onclick="moveBloxorz('UP')">▲</button><div></div>
          <button class="blox-btn" onclick="moveBloxorz('LEFT')">◀</button>
          <button class="blox-btn" style="font-size:12px;" onclick="resetCurrentBloxorzLevel()">↻</button>
          <button class="blox-btn" onclick="moveBloxorz('RIGHT')">▶</button>
          <div></div><button class="blox-btn" onclick="moveBloxorz('DOWN')">▼</button><div></div>
        </div>
        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;font-size:12.5px;" onclick="resetCurrentBloxorzLevel()">↻ Restart Level</button>
          <button class="btn-mini" style="padding:10px;font-size:12.5px;background:#7c2d12;border-color:#ea580c;" onclick="regenerateDifferentBloxorzMap()">🎲 New Puzzle Map</button>
        </div>
      </div>

      <div id="arrowGameContainer" style="display:none;">
        <div class="section-title">🏹 Arrow Escape Puzzle <span id="arrowExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
        <p class="muted" style="margin-bottom:8px;">Jis teer ka rasta khula hai us par tap karke bahar nikalein.</p>
        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="agLevelNum">1</span></div>
          <div class="ag-stat">Arrows Left: <span id="agArrowsLeft">0</span></div>
          <div id="agDifficultyLabel" class="ag-diff-badge">Easy • 6×6</div>
        </div>
        <div class="arrow-canvas-wrap">
          <canvas id="arrowPuzzleCanvas" width="720" height="720"></canvas>
          <div id="agWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🎉</div>
            <div id="agWinTitle" style="font-size:18px;font-weight:900;color:#4ade80;">Level 1 Complete!</div>
            <p class="muted" style="color:#e2e8f0;margin-top:4px;">Agla level aur zyada kathin hoga!</p>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextArrowLevel()">Next Level ▶</button>
          </div>
        </div>
        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;font-size:12.5px;" onclick="resetCurrentArrowLevel()">↻ Restart Level</button>
          <button class="btn-mini" style="padding:10px;font-size:12.5px;background:#1e3a8a;border-color:#3b82f6;" onclick="showArrowHint()">💡 Hint (Free Path)</button>
        </div>
      </div>
    </div>

    <!-- Tab 4: Recharge Plans & Data Packs -->
    <div id="viewRecharge" class="section-card">
      <div id="vipPlanManager" style="display:none;background:#1e293b;border:1px solid #facc15;border-radius:14px;padding:12px;margin-bottom:14px;">
        <div class="section-title" style="color:#facc15;">👑 Live VIP Admin Manager (9120468311)</div>
        <div class="vip-admin-tabs">
          <button id="vipModePlanBtn" class="vip-admin-tab-btn active" onclick="switchVipCreatorMode('PLAN')">+ Create Plan</button>
          <button id="vipModeDpBtn" class="vip-admin-tab-btn" onclick="switchVipCreatorMode('DATAPACK')">+ Create Data Pack</button>
        </div>

        <div id="vipRegularPlanForm">
          <input type="hidden" id="editPlanId" />
          <input type="number" id="planPriceInput" class="text-input" placeholder="Plan Price (₹ me, e.g. 349)" />
          <input type="number" id="planValidityInput" class="text-input" placeholder="Validity (Days me, e.g. 28)" />
          <select id="planBenefitInput" class="select-box">
            <option value="ALL">Teeno Open Honge (Calendar + Weather + Games)</option>
            <option value="BOTH">Calendar + Weather Open Honge</option>
            <option value="GAME_ONLY">Keval Games Open Honge (Bloxorz + Arrow)</option>
            <option value="CALENDAR_ONLY">Keval Calendar Open Hoga</option>
            <option value="WEATHER_ONLY">Keval Weather Open Hoga</option>
          </select>
          <select id="planNetworkInput" class="select-box" onchange="onPlanNetworkTypeChange()">
            <option value="4G">4G Network (Total Data + Per Day GB)</option>
            <option value="5G">5G Network (Unlimited Data)</option>
          </select>
          <div id="plan4gDataFields">
            <input type="number" step="0.1" id="planTotalGbInput" class="text-input" placeholder="Total Data (GB me, e.g. 50)" />
            <input type="number" step="0.1" id="planPerDayGbInput" class="text-input" placeholder="Per Day Data (GB/Day me, e.g. 1.5)" />
          </div>
          <div id="plan5gUnlimitedNote" style="display:none;margin-top:8px;padding:8px 10px;border-radius:8px;background:rgba(225,29,72,0.16);border:1px solid #fb7185;color:#fecdd3;font-size:12px;font-weight:700;">
            ⚡ TRUE 5G Unlimited Data select hai.
          </div>
          <button id="savePlanBtn" class="btn btn-success" onclick="saveVipPlan()">Plan Create &amp; Live Sync Karein</button>
          <button id="cancelEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetPlanForm()">Cancel Edit</button>
        </div>

        <div id="vipDataPackForm" style="display:none;">
          <input type="hidden" id="editDpId" />
          <input type="number" id="dpPriceInput" class="text-input" placeholder="Data Pack Price (₹ me, e.g. 19)" />
          <input type="number" id="dpValidityInput" class="text-input" placeholder="Data Pack Validity (Days me, e.g. 1)" />
          <input type="number" step="0.1" id="dpTotalGbInput" class="text-input" placeholder="Kul Data (Total GB me, e.g. 1)" />
          <input type="number" step="0.1" id="dpPerDayGbInput" class="text-input" placeholder="Per Day GB (e.g. 1 GB/Day)" />
          <button id="saveDpBtn" class="btn btn-success" onclick="saveVipDataPack()">Data Pack Create &amp; Live Sync Karein</button>
          <button id="cancelDpEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetDpForm()">Cancel Edit</button>
        </div>

        <div style="margin-top:12px;padding-top:10px;border-top:1px dashed #475569;">
          <div style="font-size:12px;font-weight:800;color:#fde047;">⚙️ Per Minute Kitni MB Kharch Hogi:</div>
          <div style="display:flex;gap:8px;align-items:center;margin-top:6px;">
            <input type="number" step="1" min="1" id="adminMbRateInput" class="text-input" style="margin-top:0;" placeholder="MB per minute (Default: 5)" />
            <button class="btn-mini" style="background:#facc15;color:#0f172a;padding:11px 14px;white-space:nowrap;" onclick="saveAdminMbRate()">Set MB/Min</button>
          </div>
          <div id="currentMbRateInfo" class="muted" style="margin-top:4px;color:#cbd5e1;">Abhi rate: 5 MB / minute</div>
        </div>
      </div>

      <div id="pending4hrBanner" class="pending-4hr-note">
        ⏳ 4-Hour Pending Order Active: <span id="pending4hrText"></span>
        <button class="btn-mini" style="margin-top:6px;display:block;" onclick="reopenPending4hrOrder()">Screenshot / Photo Upload Karein</button>
      </div>

      <div id="plansListSection">
        <div class="recharge-subtabs">
          <button id="subTabPlansBtn" class="r-subtab active" onclick="switchRechargeCategory('PLAN')">Recharge Plans</button>
          <button id="subTabDataPacksBtn" class="r-subtab" onclick="switchRechargeCategory('DATAPACK')">Data Packs (Add-on)</button>
        </div>
        <div id="regularPlansWrapper">
          <div class="section-title">Recharge Plans <span style="font-size:11px;color:#4ade80;font-weight:600;">• Live Synced</span></div>
          <div id="plansList" class="plans-stack"></div>
        </div>
        <div id="dataPacksWrapper" style="display:none;">
          <div class="section-title">Data Packs (Add-on MB/GB) <span style="font-size:11px;color:#38bdf8;font-weight:600;">• Active Plan Zaruri</span></div>
          <div id="dataPacksList" class="plans-stack"></div>
        </div>
      </div>

      <div id="planDetailsSheet" class="details-sheet">
        <div class="ds-nav-bar">
          <button class="ds-back-arrow" onclick="backToPlansList()">&lt;</button>
          <div>
            <div class="ds-nav-title">Recharge</div>
            <div class="ds-nav-phone" id="dsTopPhone">9120468311</div>
          </div>
        </div>
        <div class="ds-head">
          <div class="ds-price" id="dsPrice"><span class="rs-wrap"><span class="rs-sym">₹</span>0</span></div>
          <button class="ds-change-link" onclick="backToPlansList()">Change plan</button>
        </div>
        <div class="ds-badge" id="dsBadge">PLAN DETAILS</div>
        <div class="ds-title-row">
          <div class="ds-section-heading">Plan details</div>
          <div class="ds-true-5g" id="dsNetworkBadge">TRUE 5G</div>
        </div>
        <div class="ds-grid" id="dsGridContainer"></div>
        <div id="noActivePlanDataPackWarning" class="no-plan-warning">⚠️ Aapke paas abhi koi active base plan nahi hai. Pehle Recharge Plan lein.</div>
        <button id="dsPayBtn" class="pay-cta-btn" onclick="openPayMethodsAfterPayClick()">Pay ₹0</button>
      </div>

      <div id="payMethodsBox" class="pay-methods-box">
        <div class="pm-section-lbl">UPI</div>
        <div class="pay-qr-row" onclick="openFullScreenQr()">
          <div class="pay-qr-left"><div class="qr-glyph">▦</div><span>Pay via QR (Scan &amp; Pay)</span></div>
          <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
        </div>
        <div class="pm-section-lbl">UPI Apps</div>
        <div class="upi-apps-list">
          <button class="upi-choice-btn" onclick="openUpiAppDirect('phonepe')"><span class="upi-logo-dot dot-phonepe">Pe</span><span>PhonePe</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('paytm')"><span class="upi-logo-dot dot-paytm">Pt</span><span>Paytm</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('navi')"><span class="upi-logo-dot dot-navi">Nv</span><span>Navi</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('gpay')"><span class="upi-logo-dot dot-gpay">G</span><span>Google Pay</span></button>
        </div>
        <div id="appNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>
      </div>
    </div>

    <!-- Tab 5: My Plan -->
    <div id="viewMyPlan" class="section-card">
      <div id="vipFreeOfferCreator" class="vip-free-box">
        <div class="section-title" style="color:#facc15;">👑 Live VIP Free Offer Control (9120468311)</div>
        <input type="text" id="freeOfferNameInput" class="text-input" placeholder="Free Offer Ka Naam (e.g. Maha Diwali Free Pass)" />
        <input type="number" id="freeOfferDaysInput" class="text-input" placeholder="Kitne Din Tak Free (Days, e.g. 7)" />
        <select id="freeOfferScopeInput" class="select-box">
          <option value="ALL">Free Me Kya Chalega: Calendar + Weather + Games (Teeno)</option>
          <option value="BOTH">Free Me Kya Chalega: Calendar + 7-Day Weather</option>
          <option value="GAME_ONLY">Free Me Kya Chalega: Keval Games (Bloxorz + Arrow)</option>
          <option value="CALENDAR_ONLY">Keval Calendar</option>
          <option value="WEATHER_ONLY">Keval 7-Day Weather</option>
        </select>
        <button class="btn btn-success" onclick="publishGlobalFreeOffer()">Done (Sabhi Phone Me Live Karein)</button>
        <div id="vipActiveFreeOfferPanel" class="vip-active-offer-bar" style="display:none;">
          <div id="vipActiveFreeOfferText" style="font-size:12px;font-weight:700;color:#fde047;"></div>
          <button class="btn btn-danger" style="padding:9px;font-size:12px;" onclick="removeGlobalFreeOfferByVip()">Sabhi User Se Free Offer Hatayein</button>
        </div>
      </div>
      <div class="section-title">My Plan</div>
      <div id="myPlanContent"></div>
    </div>

    <!-- Tab 6: Message Box Tab -->
    <div id="viewMessage" class="section-card">
      <div class="section-title">📩 Message Box</div>
      <div id="activeSmsTargetBadge" class="muted" style="margin-bottom:8px;color:#38bdf8;font-weight:700;"></div>
      <div id="messageList" class="msg-list"></div>
      <div id="noMessageHint" class="muted">Abhi koi message nahi hai.</div>
    </div>

    <!-- Tab 7: VIP SYSTEM TAB (Operator SIM Price, Free Toggle, Bonus Recharge & Ideas) -->
    <div id="viewSystem" class="section-card">
      <div class="sys-idea-card">
        <div class="section-title" style="color:#facc15;">📡 Operator SIM Price &amp; New SIM Bonus Config</div>
        <p class="muted" style="color:#cbd5e1;margin-bottom:6px;">
          Yaha set karein ki naya SIM kitne ka milega (ya <b>Free SIM</b>) aur naye SIM par kitne wala recharge bonus milega.
        </p>

        <label class="muted" style="font-weight:700;color:#e2e8f0;">SIM Registration Price (₹ me, 0 = Free):</label>
        <input type="number" min="0" id="adminSimPriceInput" class="text-input" placeholder="e.g. 5 ya 0" />

        <label class="sim-toggle-row">
          <input type="checkbox" id="adminSimFreeCheckbox" onchange="onAdminSimFreeToggle()" />
          <span>SIM Free Mode (Free ho to user State + Name dale aur Done dabaye)</span>
        </label>

        <div style="margin-top:10px;padding-top:10px;border-top:1px dashed #475569;">
          <div style="font-size:12.5px;font-weight:800;color:#38bdf8;margin-bottom:4px;">🎁 New SIM Welcome Recharge Bonus Config:</div>
          <input type="number" min="0" id="adminBonusPriceInput" class="text-input" placeholder="Bonus Plan Price (₹ me, e.g. 1 ya 99)" />
          <input type="number" min="1" id="adminBonusDaysInput" class="text-input" placeholder="Bonus Validity (Days, e.g. 1 ya 7)" />
          <select id="adminBonusBenefitInput" class="select-box">
            <option value="BOTH">Calendar + 7-Day Weather</option>
            <option value="ALL">Calendar + Weather + Games (Teeno)</option>
            <option value="GAME_ONLY">Keval Games (Bloxorz + Arrow)</option>
            <option value="CALENDAR_ONLY">Keval Calendar</option>
            <option value="WEATHER_ONLY">Keval Weather</option>
          </select>
          <select id="adminBonusNetworkInput" class="select-box" onchange="onAdminBonusNetworkChange()">
            <option value="4G">4G Data (Total GB + Per Day GB)</option>
            <option value="5G">5G Unlimited Data</option>
          </select>
          <div id="adminBonus4gFields">
            <input type="number" step="0.1" min="0.1" id="adminBonusTotalGbInput" class="text-input" placeholder="Bonus Total Data (GB, e.g. 1)" />
            <input type="number" step="0.1" min="0.1" id="adminBonusPerDayGbInput" class="text-input" placeholder="Bonus Per Day GB (e.g. 1)" />
          </div>
        </div>

        <button class="btn btn-success" style="margin-top:10px;" onclick="saveOperatorSimConfig()">Save SIM &amp; Bonus Config (Live Sync)</button>
        <div id="adminSimConfigStatus" class="muted" style="margin-top:6px;color:#4ade80;"></div>
      </div>

      <div class="sys-idea-card">
        <div class="section-title" style="color:#facc15;">⚙️ System Command Center (VIP Only)</div>
        <p class="muted" style="color:#cbd5e1;">
          Naya offer, plan, data pack, MB rate, SIM price/free mode ya bonus ka idea likhein.
        </p>
        <textarea id="vipSystemIdeaInput" class="idea-textarea" placeholder="e.g. sim free kar do aur 99 ka 7 din bonus do, ya Diwali offer 5 din free all..."></textarea>
        <div class="sys-chip-row">
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('sim free kar do aur 99 ka 7 din bonus do')">+ Free SIM + Bonus</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('sim price 5 kar do aur 1 ka 1 din bonus do')">+ ₹5 SIM + ₹1 Bonus</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Diwali Free Pass 5 din free all')">+ Free Pass Idea</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Sabko 500 MB free data bonus 2 din')">+ Free Data Bonus</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('₹199 ka 14 din 1.5gb/day all plan banao')">+ New Plan Idea</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('mb rate 2 per minute kar do')">+ Change MB Rate</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Sabhi free offer band karo')">+ Stop Free Offer</span>
        </div>
        <button class="btn" style="background:#facc15;color:#0f172a;font-weight:900;margin-top:10px;" onclick="executeVipSystemIdea()">🚀 System Me Idea Activate Karein</button>
        <div id="sysIdeaResultPreview" class="sys-preview-box"></div>
      </div>

      <div class="section-title" style="color:#fde047;">📌 Active System Ideas &amp; Live Status</div>
      <div id="sysActiveIdeasList" class="muted">Abhi koi custom system idea active nahi hai.</div>
    </div>
  </div>
</div>

<!-- Full Screen QR Modal -->
<div id="fullQrModal" class="full-qr-modal">
  <div class="fqr-inner">
    <div class="fqr-header">
      <button class="fqr-back" onclick="closeFullScreenQr()">&lt;</button>
      <div class="fqr-title">Payment</div>
    </div>
    <div class="fqr-payable">Amount payable: <b id="fqrAmount">₹0</b></div>
    <div class="fqr-paying-for">Paying for: <b id="fqrPayingFor">-</b></div>
    <div class="fqr-card-shell">
      <div class="fqr-card-amt" id="fqrCardAmt">₹0</div>
      <div class="fqr-box"><div id="realQrCodeContainer"></div></div>
      <div class="fqr-share-row">
        <button class="fqr-share-btn" onclick="shareFullQr()" aria-label="Share QR">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="18" cy="5" r="3"></circle><circle cx="6" cy="12" r="3"></circle><circle cx="18" cy="19" r="3"></circle>
            <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line>
          </svg>
        </button>
      </div>
      <div class="fqr-status"><span>Fetching your payment status</span><span class="fqr-spin"></span></div>
    </div>
    <div class="fqr-scan-lbl">Is QR ko UPI app se scan karke pay karein</div>
    <div class="fqr-icons">
      <div class="fqr-icon">CRED</div><div class="fqr-icon">GPay</div><div class="fqr-icon">Pay</div>
      <div class="fqr-icon">HDFC</div><div class="fqr-icon">BHIM</div><div class="fqr-icon">Paytm</div><div class="fqr-icon">UPI</div>
    </div>
    <div class="fqr-more">&amp; more</div>
    <div class="fqr-powered">Powered by <b>7355055313@ibl</b> • <span id="fqrOrder">4-Hr Valid</span></div>
    <button class="btn btn-success" onclick="revealScreenshotInsideQr()">Payment Ho Gaya — Screen Photo / Screenshot Upload Karein</button>
    <div id="qrScreenshotBox" class="qr-ss-panel">
      <div class="section-title" style="margin-bottom:4px;">Payment Screen Photo / Screenshot Upload Karein</div>
      <p class="muted">Target Number: <b id="qrSsPhoneLabel" style="color:#4ade80;">-</b> | Session: <b id="qrSsOrderLabel" style="color:#38bdf8;">-</b></p>
      <div class="upload-mode-grid">
        <button type="button" class="btn btn-cam" style="margin-top:0;padding:10px 8px;font-size:12px;" onclick="triggerCameraCapture()">📷 Camera se Photo Lein</button>
        <button type="button" class="btn" style="margin-top:0;padding:10px 8px;font-size:12px;background:#334155;color:#fff;" onclick="triggerGalleryPick()">🖼️ Gallery se Chunein</button>
      </div>
      <input type="file" id="ssCameraInput" accept="image/*" capture="environment" style="display:none;" onchange="onScreenshotChange(event)" />
      <input type="file" id="ssInput" class="file-input" accept="image/*" onchange="onScreenshotChange(event)" />
      <img id="ssPreview" class="preview-img" alt="Payment Proof Preview" />
      <button id="verifySsBtn" class="btn btn-success" disabled onclick="verifyScreenshotAndUnlock()">Verify Payment &amp; Activate</button>
      <div id="ssReport" class="checklist" style="display:none;"></div>
    </div>
  </div>
</div>

<script>
  const LIVE_DB_URL = "https://prepaid-live-sync-default-rtdb.firebaseio.com/app_v1";

  const VIP_PHONE = "9120468311";
  const SIM_PORTAL_TRIGGER_PHONE = "9696898751";
  const PREACTIVE_ASJAD_PHONE = "9569981484";
  const DEFAULT_SIM_PRICE = 5;

  const UPI_ID = "7355055313@ibl";
  const MERCHANT_PHONE = "7355055313";
  const PAYEE_NAME = "Sumaiyya Khatoon";
  const FOUR_HOURS_MS = 4 * 60 * 60 * 1000;
  const TEN_HOURS_MS = 10 * 60 * 60 * 1000;
  const TWENTY_FOUR_HOURS_MS = 24 * 60 * 60 * 1000;
  const ONE_HOUR_MS = 60 * 60 * 1000;
  const ONE_MINUTE_MS = 60 * 1000;
  const MB_PER_GB = 1000;

  const DEFAULT_SIM_CONFIG = {
    simPrice: DEFAULT_SIM_PRICE,
    isFree: false,
    bonusPrice: 1,
    bonusDays: 1,
    bonusBenefit: "BOTH",
    bonusNetworkType: "4G",
    bonusTotalGb: 1,
    bonusPerDayGb: 1
  };

  const INDIA_STATES_PLACES = {
    "Uttar Pradesh": ["Lucknow", "Varanasi", "Kanpur", "Agra", "Prayagraj", "Gorakhpur", "Noida", "Barabanki", "Faizabad"],
    "Bihar": ["Patna", "Gaya", "Muzaffarpur", "Bhagalpur", "Darbhanga", "Purnia"],
    "Maharashtra": ["Mumbai", "Pune", "Nagpur", "Nashik", "Aurangabad", "Thane"],
    "Rajasthan": ["Jaipur", "Jodhpur", "Udaipur", "Kota", "Ajmer", "Bikaner"],
    "Madhya Pradesh": ["Bhopal", "Indore", "Jabalpur", "Gwalior", "Ujjain", "Rewa"],
    "Delhi": ["New Delhi", "Dwarka", "Rohini", "Saket", "Shahdara"],
    "Gujarat": ["Ahmedabad", "Surat", "Vadodara", "Rajkot", "Bhavnagar", "Jamnagar"],
    "West Bengal": ["Kolkata", "Howrah", "Siliguri", "Durgapur", "Asansol"],
    "Tamil Nadu": ["Chennai", "Coimbatore", "Madurai", "Tiruchirappalli", "Salem"],
    "Karnataka": ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru", "Belagavi"],
    "Telangana": ["Hyderabad", "Warangal", "Nizamabad", "Karimnagar"],
    "Punjab": ["Chandigarh", "Ludhiana", "Amritsar", "Jalandhar", "Patiala"],
    "Haryana": ["Gurugram", "Faridabad", "Panipat", "Karnal", "Hisar"],
    "Jharkhand": ["Ranchi", "Jamshedpur", "Dhanbad", "Bokaro"],
    "Chhattisgarh": ["Raipur", "Bhilai", "Bilaspur", "Korba"],
    "Odisha": ["Bhubaneswar", "Cuttack", "Rourkela", "Puri"],
    "Assam": ["Guwahati", "Dibrugarh", "Silchar", "Jorhat"],
    "Uttarakhand": ["Dehradun", "Haridwar", "Haldwani", "Nainital"],
    "Himachal Pradesh": ["Shimla", "Manali", "Dharamshala", "Mandi"],
    "Kerala": ["Kochi", "Thiruvananthapuram", "Kozhikode", "Thrissur"]
  };

  const DEFAULT_PLANS = [
    { id: "p_4g_44", kind: "PLAN", price: 44, days: 3, benefit: "CALENDAR_ONLY", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "4G CALENDAR PACK" },
    { id: "p_4g_99", kind: "PLAN", price: 99, days: 7, benefit: "GAME_ONLY", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "4G GAMES PACK (BLOXORZ + ARROW)" },
    { id: "p_4g_155", kind: "PLAN", price: 155, days: 15, benefit: "ALL", networkType: "4G", totalGb: 15, perDayGb: 1, tag: "4G ALL-IN-ONE PACK" },
    { id: "p_5g_349", kind: "PLAN", price: 349, days: 28, benefit: "ALL", networkType: "5G", totalGb: 0, perDayGb: 0, tag: "5G + UNLIMITED DATA" },
    { id: "p_4g_399", kind: "PLAN", price: 399, days: 22, benefit: "BOTH", networkType: "4G", totalGb: 22, perDayGb: 1, tag: "4G 22 GB • CALENDAR + 7-DAY WEATHER" }
  ];

  const DEFAULT_DATA_PACKS = [
    { id: "dp_19", kind: "DATAPACK", price: 19, days: 1, benefit: "DATA_ADDON", networkType: "4G", totalGb: 1, perDayGb: 1, tag: "DATA PACK • 1 GB" },
    { id: "dp_49", kind: "DATAPACK", price: 49, days: 3, benefit: "DATA_ADDON", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "DATA PACK • 3 GB" },
    { id: "dp_99", kind: "DATAPACK", price: 99, days: 7, benefit: "DATA_ADDON", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "DATA PACK • 7 GB" }
  ];

  let currentUserPhone = null;
  let currentUserOwnerName = "";
  let currentUserState = "";
  let pendingConfirmationPayload = null;
  let selectedPlan = null;
  let activeSessionId = null;
  let activePaymentChannel = "QR";
  let selectedProofFile = null;
  let calDate = new Date();
  let lastResultWasSuccess = false;
  let activeRechargeCategory = "PLAN";
  let activeGameMode = "BLOXORZ";

  let pendingSimPurchase = null;
  let registeredNumbersCache = {};

  let livePlansCache = [...DEFAULT_PLANS];
  let liveDataPacksCache = [...DEFAULT_DATA_PACKS];
  let liveFreeOfferCache = null;
  let liveMbPerMinute = 5;
  let liveSystemIdeasCache = [];
  let liveBonusDataOfferCache = null;
  let liveSimConfigCache = { ...DEFAULT_SIM_CONFIG };

  function formatRupeeHtml(amount) {
    return `<span class="rs-wrap"><span class="rs-sym">₹</span>${amount}</span>`;
  }

  function formatMbOrGb(mbValue) {
    const cleanMb = Math.max(0, Math.round(mbValue));
    if (cleanMb >= MB_PER_GB) {
      const gb = cleanMb / MB_PER_GB;
      const formatted = Number.isInteger(gb) ? gb.toString() : gb.toFixed(2).replace(/\.?0+$/, "");
      return `${formatted} GB`;
    }
    return `${cleanMb} MB`;
  }

  function getTodayDateKey() {
    const d = new Date();
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
  }

  async function dbGet(path) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json?t=${Date.now()}`, { cache: "no-store" });
      if (!res.ok) return null;
      return await res.json();
    } catch (e) {
      return null;
    }
  }

  async function dbPut(path, data) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data)
      });
      return res.ok;
    } catch (e) {
      return false;
    }
  }

  function getEffectiveSimConfig() {
    const cfg = { ...DEFAULT_SIM_CONFIG, ...(liveSimConfigCache || {}) };
    cfg.simPrice = Math.max(0, parseInt(cfg.simPrice ?? DEFAULT_SIM_PRICE, 10) || 0);
    cfg.isFree = Boolean(cfg.isFree) || cfg.simPrice === 0;
    cfg.bonusPrice = Math.max(0, parseInt(cfg.bonusPrice ?? 1, 10) || 0);
    cfg.bonusDays = Math.max(1, parseInt(cfg.bonusDays ?? 1, 10) || 1);
    cfg.bonusBenefit = cfg.bonusBenefit || "BOTH";
    cfg.bonusNetworkType = cfg.bonusNetworkType === "5G" ? "5G" : "4G";
    cfg.bonusTotalGb = Math.max(0, parseFloat(cfg.bonusTotalGb ?? 1) || 0);
    cfg.bonusPerDayGb = Math.max(0, parseFloat(cfg.bonusPerDayGb ?? 1) || 0);
    return cfg;
  }

  function formatBonusSummaryText(cfg) {
    const netText = cfg.bonusNetworkType === "5G"
      ? "Unlimited 5G"
      : `${cfg.bonusTotalGb} GB (${cfg.bonusPerDayGb} GB/Day)`;
    return `₹${cfg.bonusPrice} Recharge (${cfg.bonusDays} Day • ${netText} • ${benefitText(cfg.bonusBenefit)})`;
  }

  function syncSimPortalUiWithConfig() {
    const cfg = getEffectiveSimConfig();
    const hintBox = document.getElementById("loginSimHintBox");
    const subtitle = document.getElementById("simPortalSubtitle");
    const actionBtn = document.getElementById("simActionBtn");
    const payTitleLbl = document.getElementById("simPayTitleLbl");
    const qrRowText = document.getElementById("simQrRowText");

    const simPriceLabel = cfg.isFree ? "FREE (₹0)" : `₹${cfg.simPrice}`;
    const bonusSummary = formatBonusSummaryText(cfg);

    if (hintBox) {
      hintBox.innerHTML = `🆕 Naya SIM / 10-Digit Number lene ke liye <b>9696898751</b> daal kar login karein (${simPriceLabel} fee). Naye number par <b>${bonusSummary}</b> bonus milega!`;
    }
    if (subtitle) {
      subtitle.innerHTML = cfg.isFree
        ? `Abhi <b>FREE SIM</b> mode active hai! Apna <b>Owner Name</b>, <b>State</b> aur <b>10-digit number</b> daalein aur <b>Done</b> dabayein. Bonus: <b>${bonusSummary}</b>.`
        : `Owner Name, State aur apni marzi ka 10-digit number daalein. Fee: <b>₹${cfg.simPrice}</b>. Bonus: <b>${bonusSummary}</b>.`;
    }
    if (actionBtn) {
      actionBtn.innerText = cfg.isFree ? "Done (Free Number Lein)" : `Register & Pay ₹${cfg.simPrice}`;
    }
    if (payTitleLbl) payTitleLbl.innerText = `₹${cfg.simPrice} Registration Payment — UPI`;
    if (qrRowText) qrRowText.innerText = `Pay ₹${cfg.simPrice} via QR (Scan & Pay)`;
  }

  function populateAdminSimConfigForm() {
    const cfg = getEffectiveSimConfig();
    const priceEl = document.getElementById("adminSimPriceInput");
    const freeEl = document.getElementById("adminSimFreeCheckbox");
    const bPriceEl = document.getElementById("adminBonusPriceInput");
    const bDaysEl = document.getElementById("adminBonusDaysInput");
    const bBenEl = document.getElementById("adminBonusBenefitInput");
    const bNetEl = document.getElementById("adminBonusNetworkInput");
    const bTotEl = document.getElementById("adminBonusTotalGbInput");
    const bDayEl = document.getElementById("adminBonusPerDayGbInput");
    const statusEl = document.getElementById("adminSimConfigStatus");

    if (priceEl) priceEl.value = cfg.simPrice;
    if (freeEl) freeEl.checked = cfg.isFree;
    if (bPriceEl) bPriceEl.value = cfg.bonusPrice;
    if (bDaysEl) bDaysEl.value = cfg.bonusDays;
    if (bBenEl) bBenEl.value = cfg.bonusBenefit;
    if (bNetEl) bNetEl.value = cfg.bonusNetworkType;
    if (bTotEl) bTotEl.value = cfg.bonusTotalGb;
    if (bDayEl) bDayEl.value = cfg.bonusPerDayGb;
    onAdminBonusNetworkChange();

    if (statusEl) {
      statusEl.innerText = `Active: SIM ${cfg.isFree ? "FREE (₹0)" : "₹" + cfg.simPrice} | Bonus: ${formatBonusSummaryText(cfg)}`;
    }
  }

  function onAdminSimFreeToggle() {
    const isFree = document.getElementById("adminSimFreeCheckbox").checked;
    const priceEl = document.getElementById("adminSimPriceInput");
    if (isFree && priceEl) priceEl.value = "0";
  }

  function onAdminBonusNetworkChange() {
    const net = document.getElementById("adminBonusNetworkInput").value;
    const fields = document.getElementById("adminBonus4gFields");
    if (fields) fields.style.display = net === "5G" ? "none" : "block";
  }

  async function saveOperatorSimConfig() {
    if (!isVipUser()) return;
    const isFree = document.getElementById("adminSimFreeCheckbox").checked;
    let simPrice = parseInt(document.getElementById("adminSimPriceInput").value, 10);
    if (Number.isNaN(simPrice) || simPrice < 0) simPrice = 0;
    if (isFree) simPrice = 0;

    const bonusPrice = Math.max(0, parseInt(document.getElementById("adminBonusPriceInput").value, 10) || 0);
    const bonusDays = Math.max(1, parseInt(document.getElementById("adminBonusDaysInput").value, 10) || 1);
    const bonusBenefit = document.getElementById("adminBonusBenefitInput").value || "BOTH";
    const bonusNetworkType = document.getElementById("adminBonusNetworkInput").value === "5G" ? "5G" : "4G";
    const bonusTotalGb = bonusNetworkType === "5G" ? 0 : Math.max(0.1, parseFloat(document.getElementById("adminBonusTotalGbInput").value || "1") || 1);
    const bonusPerDayGb = bonusNetworkType === "5G" ? 0 : Math.max(0.1, parseFloat(document.getElementById("adminBonusPerDayGbInput").value || "1") || 1);

    const cfg = {
      simPrice,
      isFree: isFree || simPrice === 0,
      bonusPrice,
      bonusDays,
      bonusBenefit,
      bonusNetworkType,
      bonusTotalGb,
      bonusPerDayGb
    };

    liveSimConfigCache = cfg;
    localStorage.setItem("operator_sim_config_v1", JSON.stringify(cfg));
    await dbPut("sim_config", cfg);

    syncSimPortalUiWithConfig();
    populateAdminSimConfigForm();
    alert(`SIM & Bonus Config live save ho gaya! SIM: ${cfg.isFree ? "FREE" : "₹" + cfg.simPrice} • Bonus: ${formatBonusSummaryText(cfg)}`);
  }

  /* =========================================================================
     VIP SYSTEM IDEA ENGINE (ADMIN 9120468311)
     ========================================================================= */
  function fillSystemIdeaExample(text) {
    const inp = document.getElementById("vipSystemIdeaInput");
    if (inp) inp.value = text;
  }

  async function executeVipSystemIdea() {
    if (!isVipUser()) return;
    const rawText = (document.getElementById("vipSystemIdeaInput").value || "").trim();
    if (!rawText) {
      alert("Pehle apna offer ya system idea likhein!");
      return;
    }

    const lower = rawText.toLowerCase();
    const previewBox = document.getElementById("sysIdeaResultPreview");
    const now = Date.now();
    let resultMsg = "";
    let ideaType = "ANNOUNCEMENT";

    const priceMatch = rawText.match(/(?:₹|rs\.?|rupee|price)\s*(\d+)/i);
    const daysMatch = rawText.match(/(\d+)\s*(?:din|day|days)/i);
    const gbMatch = rawText.match(/(\d+(?:\.\d+)?)\s*gb(?!\/)/i);
    const mbMatch = rawText.match(/(\d+)\s*mb/i);
    const perDayGbMatch = rawText.match(/(\d+(?:\.\d+)?)\s*gb\s*(?:\/|per)\s*day/i);

    const parsedDays = daysMatch ? Math.max(1, parseInt(daysMatch[1], 10)) : 3;
    const parsedPrice = priceMatch ? Math.max(1, parseInt(priceMatch[1], 10)) : null;

    const wantsStopOffer = /(band|hata|stop|remove|off|delete).*(offer|pass|free|banner|announcement)/.test(lower) ||
      /(offer|pass|free|banner|announcement).*(band|hata|stop|remove|off|delete)/.test(lower);
    const wantsSimConfig = /\bsim\b/.test(lower) && /(free|muft|price|rs|₹|bonus|\d+)/.test(lower);
    const wantsMbRate = /(mb\s*rate|rate\s*mb|per\s*minute|\/min)/.test(lower) && /\d+/.test(lower);
    const wantsDataPack = /(data\s*pack|addon|add-on|booster)/.test(lower) && parsedPrice !== null;
    const wantsNewPlan = /(plan|recharge)/.test(lower) && parsedPrice !== null && !wantsDataPack && !wantsSimConfig;
    const wantsBonusData = /(free|bonus|gift|extra|sabko)/.test(lower) && (mbMatch || gbMatch) && !wantsNewPlan && !wantsDataPack && !wantsSimConfig;
    const wantsFreePass = /(free|pass|offer|muft)/.test(lower) && !wantsStopOffer && !wantsBonusData && !wantsNewPlan && !wantsDataPack && !wantsSimConfig;

    if (wantsStopOffer) {
      ideaType = "STOP_OFFER";
      liveFreeOfferCache = null;
      liveBonusDataOfferCache = null;
      liveSystemIdeasCache = [];
      localStorage.removeItem("global_vip_free_offer_v1");
      localStorage.removeItem("global_bonus_data_offer_v1");
      localStorage.setItem("global_system_ideas_v1", "[]");
      await Promise.all([dbPut("free_offer", null), dbPut("bonus_data_offer", null), dbPut("system_ideas", [])]);
      resultMsg = `✅ Sabhi free offers, bonus data offers aur live system banners band kar diye gaye hain.`;
    } else if (wantsSimConfig) {
      ideaType = "SIM_CONFIG";
      const cfg = getEffectiveSimConfig();
      if (lower.includes("free") || lower.includes("muft")) {
        cfg.isFree = true;
        cfg.simPrice = 0;
      } else if (priceMatch) {
        cfg.simPrice = Math.max(0, parseInt(priceMatch[1], 10));
        cfg.isFree = cfg.simPrice === 0;
      }
      const bonusNumMatch = rawText.match(/(?:bonus|ka)\s*(\d+)/i) || priceMatch;
      if (bonusNumMatch) cfg.bonusPrice = Math.max(0, parseInt(bonusNumMatch[1], 10));
      if (daysMatch) cfg.bonusDays = parsedDays;
      if (gbMatch) {
        cfg.bonusTotalGb = parseFloat(gbMatch[1]);
        cfg.bonusPerDayGb = perDayGbMatch ? parseFloat(perDayGbMatch[1]) : cfg.bonusTotalGb;
      }
      liveSimConfigCache = cfg;
      localStorage.setItem("operator_sim_config_v1", JSON.stringify(cfg));
      await dbPut("sim_config", cfg);
      syncSimPortalUiWithConfig();
      populateAdminSimConfigForm();
      resultMsg = `✅ SIM Config update: <b>${cfg.isFree ? "FREE SIM" : "₹" + cfg.simPrice}</b> • Bonus: <b>${formatBonusSummaryText(cfg)}</b>.`;
    } else if (wantsMbRate) {
      ideaType = "MB_RATE";
      const rateMatch = rawText.match(/(\d+(?:\.\d+)?)/);
      const newRate = rateMatch ? Math.max(1, parseFloat(rateMatch[1])) : 5;
      liveMbPerMinute = newRate;
      localStorage.setItem("admin_mb_per_min_v1", String(newRate));
      await dbPut("mb_per_minute", newRate);
      updateAdminMbRateUi();
      resultMsg = `✅ Per minute MB deduction rate update ho gaya: <b>${newRate} MB / minute</b>.`;
    } else if (wantsDataPack) {
      ideaType = "NEW_DATAPACK";
      const totalGb = gbMatch ? parseFloat(gbMatch[1]) : (mbMatch ? parseFloat((parseInt(mbMatch[1], 10) / MB_PER_GB).toFixed(2)) : 1);
      const perDayGb = perDayGbMatch ? parseFloat(perDayGbMatch[1]) : totalGb;
      const newDp = { id: "dp_sys_" + now, kind: "DATAPACK", price: parsedPrice, days: parsedDays, benefit: "DATA_ADDON", networkType: "4G", totalGb, perDayGb, tag: `DATA PACK • ${totalGb} GB` };
      const packs = [...getDataPacks(), newDp];
      liveDataPacksCache = packs;
      localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs));
      await dbPut("data_packs", packs);
      renderDataPacks();
      resultMsg = `✅ Naya Data Pack live ho gaya: <b>₹${parsedPrice} • ${totalGb} GB • ${parsedDays} Days</b>.`;
    } else if (wantsNewPlan) {
      ideaType = "NEW_PLAN";
      const is5g = lower.includes("5g") || lower.includes("unlimited");
      const benefit = lower.includes("game") && !lower.includes("all") && !lower.includes("teen") ? "GAME_ONLY" : "ALL";
      const totalGb = is5g ? 0 : (gbMatch ? parseFloat(gbMatch[1]) : parsedDays);
      const perDayGb = is5g ? 0 : (perDayGbMatch ? parseFloat(perDayGbMatch[1]) : 1);
      const newPlan = { id: "plan_sys_" + now, kind: "PLAN", price: parsedPrice, days: parsedDays, benefit, networkType: is5g ? "5G" : "4G", totalGb, perDayGb, tag: is5g ? "5G + UNLIMITED" : `4G ${totalGb} GB` };
      const plans = [...getPlans(), newPlan];
      livePlansCache = plans;
      localStorage.setItem("custom_plans_v5", JSON.stringify(plans));
      await dbPut("plans", plans);
      renderPlans();
      resultMsg = `✅ Naya Recharge Plan live ho gaya: <b>₹${parsedPrice} • ${parsedDays} Days</b>.`;
    } else if (wantsBonusData) {
      ideaType = "BONUS_DATA";
      const bonusMb = gbMatch ? Math.round(parseFloat(gbMatch[1]) * MB_PER_GB) : (mbMatch ? parseInt(mbMatch[1], 10) : 500);
      const bonusOffer = { id: "bonus_" + now, title: rawText.slice(0, 60), bonusMb, days: parsedDays, expiresAt: now + parsedDays * 24 * 60 * 60 * 1000 };
      liveBonusDataOfferCache = bonusOffer;
      localStorage.setItem("global_bonus_data_offer_v1", JSON.stringify(bonusOffer));
      await dbPut("bonus_data_offer", bonusOffer);
      resultMsg = `✅ Sabhi users ke liye <b>${formatMbOrGb(bonusMb)} Free Data Bonus</b> live ho gaya!`;
    } else if (wantsFreePass) {
      ideaType = "FREE_OFFER";
      const scope = lower.includes("game") ? "GAME_ONLY" : "ALL";
      const cleanName = rawText.replace(/\d+\s*(?:din|day|days)/ig, "").trim().slice(0, 42) || "VIP Special Free Offer";
      const offer = { id: "free_sys_" + now, name: cleanName, days: parsedDays, scope, expiresAt: now + parsedDays * 24 * 60 * 60 * 1000 };
      liveFreeOfferCache = offer;
      localStorage.setItem("global_vip_free_offer_v1", JSON.stringify(offer));
      await dbPut("free_offer", offer);
      resultMsg = `✅ Free Offer sabhi phones me ACTIVE ho gaya: <b>"${escapeHtmlText(cleanName)}" (${parsedDays} Days)</b>.`;
    } else {
      ideaType = "ANNOUNCEMENT";
      resultMsg = `✅ Aapka System Idea live announcement banner ke roop me ACTIVE ho gaya hai.`;
    }

    if (ideaType !== "STOP_OFFER") {
      const ideaEntry = { id: "idea_" + now, type: ideaType, text: rawText, summary: resultMsg.replace(/<[^>]+>/g, ""), createdAt: now, active: true };
      liveSystemIdeasCache = [ideaEntry, ...liveSystemIdeasCache.filter(x => x && x.active)].slice(0, 12);
      localStorage.setItem("global_system_ideas_v1", JSON.stringify(liveSystemIdeasCache));
      await dbPut("system_ideas", liveSystemIdeasCache);
    }

    document.getElementById("vipSystemIdeaInput").value = "";
    previewBox.innerHTML = resultMsg;
    previewBox.style.display = "block";
    renderSystemIdeasList();
    renderLiveSystemBanner();
    refreshModuleLocks();
  }

  async function removeSystemIdeaById(id) {
    if (!isVipUser()) return;
    liveSystemIdeasCache = liveSystemIdeasCache.filter(x => x.id !== id);
    localStorage.setItem("global_system_ideas_v1", JSON.stringify(liveSystemIdeasCache));
    await dbPut("system_ideas", liveSystemIdeasCache);
    renderSystemIdeasList();
    renderLiveSystemBanner();
  }

  function renderSystemIdeasList() {
    const host = document.getElementById("sysActiveIdeasList");
    if (!host) return;
    if (!liveSystemIdeasCache || !liveSystemIdeasCache.length) {
      host.innerHTML = `<div class="muted">Abhi koi custom system idea active nahi hai.</div>`;
      return;
    }
    host.innerHTML = liveSystemIdeasCache.map(item => `
      <div class="sys-log-item">
        <div class="sys-log-head">
          <span class="sys-badge-type">${escapeHtmlText(item.type)}</span>
          <button class="sms-del-mini" onclick="removeSystemIdeaById('${item.id}')">Remove</button>
        </div>
        <div style="color:#f8fafc;font-weight:700;">"${escapeHtmlText(item.text)}"</div>
        <div style="color:#94a3b8;font-size:11px;margin-top:3px;">${escapeHtmlText(item.summary || "")} • ${formatImageMessageDateTime(item.createdAt)}</div>
      </div>
    `).join("");
  }

  function renderLiveSystemBanner() {
    const banner = document.getElementById("liveSystemBanner");
    const txtEl = document.getElementById("liveSystemBannerText");
    const claimBtn = document.getElementById("liveSystemClaimBtn");
    if (!banner || !txtEl || !claimBtn) return;

    const bonus = liveBonusDataOfferCache;
    const bonusActive = bonus && bonus.expiresAt && Date.now() < bonus.expiresAt;
    const claimedKey = bonusActive ? `claimed_bonus_${currentUserPhone}_${bonus.id}` : "";
    const alreadyClaimed = bonusActive && localStorage.getItem(claimedKey) === "1";
    const latestAnn = (liveSystemIdeasCache || []).find(x => x.type === "ANNOUNCEMENT" && x.active);

    if (bonusActive && !alreadyClaimed && !isVipUser()) {
      txtEl.innerHTML = `🎁 <b>VIP Live Offer:</b> ${escapeHtmlText(bonus.title)} — <b>${formatMbOrGb(bonus.bonusMb)} Free Data</b> (${bonus.days} Days)`;
      claimBtn.style.display = "inline-block";
      banner.classList.add("active");
    } else if (latestAnn) {
      txtEl.innerHTML = `📢 <b>Admin System Update:</b> ${escapeHtmlText(latestAnn.text)}`;
      claimBtn.style.display = "none";
      banner.classList.add("active");
    } else {
      banner.classList.remove("active");
    }
  }

  function claimLiveSystemBonusData() {
    const bonus = liveBonusDataOfferCache;
    if (!bonus || !currentUserPhone || isVipUser()) return;
    const claimedKey = `claimed_bonus_${currentUserPhone}_${bonus.id}`;
    if (localStorage.getItem(claimedKey) === "1") return;

    const now = Date.now();
    const cur = getUserAccountData();
    const addMb = Math.max(50, bonus.bonusMb || 500);
    const expiresAt = now + (bonus.days || 2) * 24 * 60 * 60 * 1000;

    if (cur.activeDataPack && cur.activeDataPack.expiresAt > now) {
      cur.activeDataPack.totalRemainingMb += addMb;
      cur.activeDataPack.todayRemainingMb += addMb;
      cur.activeDataPack.expiresAt = Math.max(cur.activeDataPack.expiresAt, expiresAt);
    } else {
      cur.activeDataPack = {
        id: bonus.id, price: 0, days: bonus.days || 2,
        totalGb: +(addMb / MB_PER_GB).toFixed(2), perDayGb: +(addMb / MB_PER_GB).toFixed(2),
        totalRemainingMb: addMb, todayRemainingMb: addMb, lastResetDate: getTodayDateKey(), expiresAt
      };
    }
    cur.lastMbTickAt = now;
    saveUserAccountData(cur);
    localStorage.setItem(claimedKey, "1");
    alert(`🎉 ${formatMbOrGb(addMb)} Free Bonus Data add ho gaya!`);
    renderLiveSystemBanner();
    refreshModuleLocks();
    renderMyPlanTab();
  }

  /* =========================================================================
     MESSAGE & SMS DISPATCH
     ========================================================================= */
  function escapeHtmlText(str) {
    return String(str || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
  }

  function syncProfileSmsDisplay() {
    const targetNum = currentUserPhone || "-";
    const smsSub = document.getElementById("userSmsTargetSub");
    const badge = document.getElementById("activeSmsTargetBadge");
    if (smsSub) smsSub.innerText = `💬 SMS: ${targetNum}`;
    if (badge) badge.innerText = `💬 SMS Number: ${targetNum}`;
  }

  function formatImageMessageDateTime(ts) {
    const d = new Date(ts || Date.now());
    const months = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
    return `${months[d.getMonth()]} ${d.getDate()}, ${String(d.getHours()).padStart(2,"0")}:${String(d.getMinutes()).padStart(2,"0")}`;
  }

  function getExactImagePlainText(m) {
    const isSuccess = m.type === "SUCCESS";
    const is5g = m.networkType === "5G";
    const dataSummary = is5g ? "Unlimited 5G Data" : `${m.totalGb || 1}GB (${m.perDayGb || 1}GB/Day 4G Data)`;
    const benefitLabel = m.kind === "DATAPACK" ? "Data Add-on Pack Open" : benefitText(m.benefit);
    const txId = m.utr || ("BR" + String(m.rechargedAt || Date.now()).slice(-10));
    return [
      isSuccess ? "Recharge Successful !" : "Recharge Failed !",
      `Plan Name : ${Number(m.price || 0).toFixed(1)}`,
      `Jio Number : ${m.phone || currentUserPhone || "-"}`,
      `Entitlement :`,
      `Benefits: ${benefitLabel} | Data: ${dataSummary}. Validity - ${m.days || 1} Days`,
      `Transaction ID : ${txId}`,
      `View plan details - http://tiny.jio.com/dmyjioplans`,
      `You can check usage details for this recharge by clicking`
    ].join("\n");
  }

  function buildExactImageTemplateHtml(m, inlineStyleMode = false) {
    const isSuccess = m.type === "SUCCESS";
    const titleText = isSuccess ? "Recharge Successful !" : "Recharge Failed !";
    const phoneNum = escapeHtmlText(m.phone || currentUserPhone || "-");
    const is5g = m.networkType === "5G";
    const benefitLabel = escapeHtmlText(m.kind === "DATAPACK" ? "Data Add-on Pack Open" : benefitText(m.benefit));
    const txId = escapeHtmlText(m.utr || ("BR" + String(m.rechargedAt || Date.now()).slice(-10)));
    const blueStyle = inlineStyleMode ? `style="color:#1d4ed8;text-decoration:underline;font-weight:500;"` : `class="msg-blue-hl"`;
    const dataLineHtml = is5g
      ? `Data: <span ${blueStyle}>Unlimited 5G</span> Data`
      : `Data: <span ${blueStyle}>${escapeHtmlText(m.totalGb || 1)}GB</span> (<span ${blueStyle}>${escapeHtmlText(m.perDayGb || 1)}GB</span>/Day 4G Data)`;
    return `
      <div>
        <div class="${isSuccess ? "res-title-green" : "res-title-red"}">${titleText}</div>
        <div>Plan Name : ${escapeHtmlText(Number(m.price || 0).toFixed(1))}</div>
        <div>Jio Number : <span ${blueStyle}>${phoneNum}</span></div>
        <div>Entitlement :</div>
        <div>Benefits: <span ${blueStyle}>${benefitLabel}</span> | ${dataLineHtml}. Validity - ${escapeHtmlText(m.days || 1)} Days</div>
        <div>Transaction ID : <span ${blueStyle}>${txId}</span></div>
        <div>View plan details - <span ${blueStyle}>http://tiny.jio.com/dmyjioplans</span></div>
        <div>You can check usage details for this recharge by clicking</div>
      </div>`;
  }

  async function dispatchMessageToSmsApp(record) {
    const targetNum = String(record.phone || currentUserPhone || "").replace(/\D/g, "");
    if (!targetNum) return;
    const bodyText = getExactImagePlainText(record);
    try { await navigator.clipboard.writeText(bodyText); } catch (e) {}
    const sep = /iPhone|iPad|iPod/i.test(navigator.userAgent) ? "&" : "?";
    const link = document.createElement("a");
    link.href = `sms:${encodeURIComponent(targetNum)}${sep}body=${encodeURIComponent(bodyText)}`;
    document.body.appendChild(link);
    link.click();
    setTimeout(() => link.remove(), 250);
  }

  /* =========================================================================
     REGISTERED NUMBERS + CONFIGURABLE WELCOME BONUS
     ========================================================================= */
  function getLocalRegisteredNumbers() { return JSON.parse(localStorage.getItem("registered_sim_numbers_v1") || "{}"); }
  function saveLocalRegisteredNumbers(mapObj) { localStorage.setItem("registered_sim_numbers_v1", JSON.stringify(mapObj)); }

  function ensurePreActiveAsjadAccount() {
    const regMap = getLocalRegisteredNumbers();
    if (!regMap[PREACTIVE_ASJAD_PHONE]) {
      regMap[PREACTIVE_ASJAD_PHONE] = { phone: PREACTIVE_ASJAD_PHONE, ownerName: "Asjad", state: "ANY", active: true, welcomeClaimed: true, registeredAt: Date.now() };
      saveLocalRegisteredNumbers(regMap);
    }
    const asjadKey = `user_access_${PREACTIVE_ASJAD_PHONE}`;
    const existingParsed = JSON.parse(localStorage.getItem(asjadKey) || "null");
    if (!existingParsed || !existingParsed.activePlanRecord || existingParsed.activePlanRecord.id !== "pre_asjad_399_22gb") {
      const now = Date.now();
      const expiresAt = now + 22 * 24 * 60 * 60 * 1000;
      const asjadPlanRecord = { type: "SUCCESS", kind: "PLAN", id: "pre_asjad_399_22gb", phone: PREACTIVE_ASJAD_PHONE, price: 399, days: 22, benefit: "BOTH", networkType: "4G", totalGb: 22, perDayGb: 1, utr: "BR000GHK130H", rechargedAt: now, expiresAt };
      localStorage.setItem(asjadKey, JSON.stringify({
        calendarUntil: expiresAt, weatherUntil: expiresAt, gameUntil: 0, lastPlan: asjadPlanRecord, activePlanRecord: asjadPlanRecord,
        upcomingPlan: null, expiredNoticePlan: null,
        basePlanData: { networkType: "4G", totalGb: 22, perDayGb: 1, totalRemainingMb: 22000, todayRemainingMb: 1000, lastResetDate: getTodayDateKey() },
        activeDataPack: null, lastMbTickAt: now
      }));
    }
  }

  async function syncRegisteredNumbersFromDb() {
    ensurePreActiveAsjadAccount();
    const localMap = getLocalRegisteredNumbers();
    const remoteMap = await dbGet("registered_numbers");
    if (remoteMap && typeof remoteMap === "object") {
      registeredNumbersCache = { ...localMap, ...remoteMap };
      saveLocalRegisteredNumbers(registeredNumbersCache);
    } else {
      registeredNumbersCache = localMap;
      await dbPut("registered_numbers", localMap);
    }
  }

  function grantWelcomeBonusPlanIfEligible(phone) {
    if (phone === VIP_PHONE || phone === PREACTIVE_ASJAD_PHONE) return;
    const regMap = getLocalRegisteredNumbers();
    const record = regMap[phone];
    if (!record || record.welcomeClaimed) return;

    const cfg = getEffectiveSimConfig();
    const now = Date.now();
    const expiresAt = now + cfg.bonusDays * 24 * 60 * 60 * 1000;
    const is5g = cfg.bonusNetworkType === "5G";
    const totalMb = is5g ? 0 : Math.round(cfg.bonusTotalGb * MB_PER_GB);
    const dailyMb = is5g ? 0 : Math.min(totalMb, Math.round(cfg.bonusPerDayGb * MB_PER_GB));
    const utr = "BR" + String(now).slice(-10);

    const welcomePlanRecord = {
      type: "SUCCESS", kind: "PLAN", id: "welcome_bonus_plan", phone,
      price: cfg.bonusPrice, days: cfg.bonusDays, benefit: cfg.bonusBenefit,
      networkType: cfg.bonusNetworkType, totalGb: cfg.bonusTotalGb, perDayGb: cfg.bonusPerDayGb,
      utr, rechargedAt: now, expiresAt
    };

    const userKey = `user_access_${phone}`;
    const cur = JSON.parse(localStorage.getItem(userKey) || "{}");
    applyBenefitExpiry(cur, cfg.bonusBenefit, expiresAt);
    cur.lastPlan = welcomePlanRecord;
    cur.activePlanRecord = welcomePlanRecord;
    cur.upcomingPlan = null;
    cur.expiredNoticePlan = null;
    cur.basePlanData = { networkType: cfg.bonusNetworkType, totalGb: cfg.bonusTotalGb, perDayGb: cfg.bonusPerDayGb, totalRemainingMb: totalMb, todayRemainingMb: dailyMb, lastResetDate: getTodayDateKey() };
    cur.activeDataPack = null;
    cur.lastMbTickAt = now;
    localStorage.setItem(userKey, JSON.stringify(cur));

    const msgKey = `inbox_messages_${phone}`;
    const msgs = JSON.parse(localStorage.getItem(msgKey) || "[]");
    msgs.unshift({ ...welcomePlanRecord, id: "msg_welcome_" + now });
    localStorage.setItem(msgKey, JSON.stringify(msgs));

    record.welcomeClaimed = true;
    regMap[phone] = record;
    registeredNumbersCache[phone] = record;
    saveLocalRegisteredNumbers(regMap);
    dbPut(`registered_numbers/${phone}`, record);
  }

  async function syncFromLiveDatabase() {
    await syncRegisteredNumbersFromDb();

    const remoteSimCfg = await dbGet("sim_config");
    if (remoteSimCfg && typeof remoteSimCfg === "object") {
      liveSimConfigCache = { ...DEFAULT_SIM_CONFIG, ...remoteSimCfg };
      localStorage.setItem("operator_sim_config_v1", JSON.stringify(liveSimConfigCache));
    } else {
      const localCfg = JSON.parse(localStorage.getItem("operator_sim_config_v1") || "null");
      if (localCfg) liveSimConfigCache = { ...DEFAULT_SIM_CONFIG, ...localCfg };
    }
    syncSimPortalUiWithConfig();

    const remotePlans = await dbGet("plans");
    if (Array.isArray(remotePlans) && remotePlans.length > 0) {
      livePlansCache = remotePlans;
      localStorage.setItem("custom_plans_v5", JSON.stringify(remotePlans));
    }
    const remoteDataPacks = await dbGet("data_packs");
    if (Array.isArray(remoteDataPacks) && remoteDataPacks.length > 0) {
      liveDataPacksCache = remoteDataPacks;
      localStorage.setItem("custom_datapacks_v5", JSON.stringify(remoteDataPacks));
    }
    const remoteMbRate = await dbGet("mb_per_minute");
    if (typeof remoteMbRate === "number" && remoteMbRate > 0) {
      liveMbPerMinute = remoteMbRate;
      localStorage.setItem("admin_mb_per_min_v1", String(remoteMbRate));
    }
    updateAdminMbRateUi();

    const remoteOffer = await dbGet("free_offer");
    liveFreeOfferCache = (remoteOffer && remoteOffer.expiresAt && Date.now() < remoteOffer.expiresAt) ? remoteOffer : null;

    const remoteSysIdeas = await dbGet("system_ideas");
    if (Array.isArray(remoteSysIdeas)) liveSystemIdeasCache = remoteSysIdeas;

    const remoteBonus = await dbGet("bonus_data_offer");
    liveBonusDataOfferCache = (remoteBonus && remoteBonus.expiresAt && Date.now() < remoteBonus.expiresAt) ? remoteBonus : null;

    if (currentUserPhone) {
      syncProfileSmsDisplay();
      renderPlans();
      renderDataPacks();
      refreshModuleLocks();
      renderLiveSystemBanner();
      if (isVipUser()) {
        renderSystemIdeasList();
        populateAdminSimConfigForm();
      }
      if (document.getElementById("viewMyPlan").classList.contains("active-view")) renderMyPlanTab();
    }
  }

  function updateAdminMbRateUi() {
    const info = document.getElementById("currentMbRateInfo");
    if (info) info.innerText = `Abhi rate: ${liveMbPerMinute} MB / minute (1 GB = 1000 MB)`;
  }

  async function saveAdminMbRate() {
    if (!isVipUser()) return;
    const val = parseFloat(document.getElementById("adminMbRateInput").value);
    if (!val || val <= 0) return alert("Sahi MB per minute rate daalein.");
    liveMbPerMinute = val;
    localStorage.setItem("admin_mb_per_min_v1", String(val));
    await dbPut("mb_per_minute", val);
    document.getElementById("adminMbRateInput").value = "";
    updateAdminMbRateUi();
    alert(`Sabhi users ke liye ab per minute ${val} MB kategi.`);
  }

  async function checkAndReserveGlobalScreenshot(hashKey, utrNumber) {
    const safeHashKey = hashKey.replace(/[^a-zA-Z0-9_]/g, "").slice(0, 80);
    const localHashes = JSON.parse(localStorage.getItem("used_ss_hashes_v10") || "[]");
    const localUtrs = JSON.parse(localStorage.getItem("used_utr_numbers_v10") || "[]");
    if (localHashes.includes(safeHashKey) || localUtrs.includes(utrNumber)) {
      return { ok: false, reason: "Yeh photo/screenshot ya UTR pehle hi use ho chuka hai." };
    }
    const [existingHash, existingUtr] = await Promise.all([dbGet(`used_hashes/${safeHashKey}`), dbGet(`used_utrs/${utrNumber}`)]);
    if (existingHash || existingUtr) {
      return { ok: false, reason: "Yeh photo/screenshot ya UTR pehle hi kisi dusre phone par use ho chuka hai!" };
    }
    return { ok: true, safeHashKey };
  }

  async function commitGlobalScreenshotLock(safeHashKey, utrNumber, phone, amount) {
    const record = { usedBy: phone, amount, utr: utrNumber, usedAt: Date.now() };
    const localHashes = JSON.parse(localStorage.getItem("used_ss_hashes_v10") || "[]");
    const localUtrs = JSON.parse(localStorage.getItem("used_utr_numbers_v10") || "[]");
    if (!localHashes.includes(safeHashKey)) localHashes.push(safeHashKey);
    if (!localUtrs.includes(utrNumber)) localUtrs.push(utrNumber);
    localStorage.setItem("used_ss_hashes_v10", JSON.stringify(localHashes));
    localStorage.setItem("used_utr_numbers_v10", JSON.stringify(localUtrs));
    await Promise.all([dbPut(`used_hashes/${safeHashKey}`, record), dbPut(`used_utrs/${utrNumber}`, record)]);
  }

  window.onload = async function () {
    populateStates();
    renderCalendar();
    ensureDefaultPlansAndPacks();
    ensurePreActiveAsjadAccount();
    initArrowPuzzleGameEvents();
    initBloxorzGameEvents();
    await syncFromLiveDatabase();

    const savedPhone = localStorage.getItem("logged_in_phone");
    const savedState = localStorage.getItem("logged_in_state") || "";
    if (savedPhone && /^\d{10}$/.test(savedPhone)) {
      const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
      if (savedPhone === VIP_PHONE || (regMap[savedPhone] && regMap[savedPhone].active)) {
        activateSession(savedPhone, savedState);
      }
    }

    setInterval(() => {
      if (currentUserPhone) {
        consumePerMinuteMbTick();
        processUpcomingQueueIfExpired();
        checkAndTriggerExpiryMessage();
        refreshModuleLocks();
        if (document.getElementById("viewMyPlan").classList.contains("active-view")) renderMyPlanTab();
      }
    }, 5000);

    setInterval(async () => { await syncFromLiveDatabase(); }, 6000);
  };

  function getMessagesKey() { return `inbox_messages_${currentUserPhone || "guest"}`; }
  function getUserMessages() { return JSON.parse(localStorage.getItem(getMessagesKey()) || "[]"); }
  function saveUserMessages(msgs) { localStorage.setItem(getMessagesKey(), JSON.stringify(msgs)); }
  function pushUserMessage(msgObj) {
    const msgs = getUserMessages();
    msgs.unshift({ ...msgObj, id: "msg_" + Date.now() + "_" + Math.floor(Math.random() * 1000) });
    saveUserMessages(msgs);
    renderMessageBox();
  }
  function deleteMessageById(msgId) {
    saveUserMessages(getUserMessages().filter(m => m.id !== msgId));
    renderMessageBox();
  }

  function renderMessageBox() {
    const listEl = document.getElementById("messageList");
    const hintEl = document.getElementById("noMessageHint");
    const tabBtn = document.getElementById("tabMessage");
    syncProfileSmsDisplay();
    const msgs = getUserMessages();
    tabBtn.classList.toggle("has-alert", msgs.length > 0);
    if (!msgs.length) { listEl.innerHTML = ""; hintEl.style.display = "block"; return; }
    hintEl.style.display = "none";
    listEl.innerHTML = msgs.map(m => {
      if (m.type === "SUCCESS" || m.type === "FAILED") {
        return `<div class="sms-bubble-card ${m.type === "FAILED" ? "expired-sms" : ""}"><div class="sms-header-bar"><span>JM-JioPay-S • ${formatImageMessageDateTime(m.rechargedAt)}</span><button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button></div><div>${buildExactImageTemplateHtml(m, false)}</div></div>`;
      }
      return `<div class="sms-bubble-card expired-sms"><div class="sms-header-bar"><span>JM-JioPay-S • ${formatImageMessageDateTime(m.expiredAt)}</span><button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button></div><div class="res-title-red">Plan Expired !</div><div>Plan Name : ${Number(m.price || 0).toFixed(1)}</div><div>Jio Number : <span class="msg-blue-hl">${escapeHtmlText(m.phone)}</span></div><button class="msg-continue-btn" onclick="continueWithPlanData(${m.price},${m.days},'${m.benefit}','${m.networkType || "4G"}',${m.totalGb || 0},${m.perDayGb || 0})">Recharge Plan (₹${m.price} • ${m.days} Days)</button></div>`;
    }).join("");
  }

  function continueWithPlanData(price, days, benefit, networkType = "4G", totalGb = 10, perDayGb = 1) {
    const matched = getPlans().find(p => p.price === price && p.days === days && p.benefit === benefit);
    switchMainTab("recharge");
    switchRechargeCategory("PLAN");
    if (matched) onBuyPlanClick(matched.id, "PLAN");
    else {
      selectedPlan = { id: "custom_" + Date.now(), kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb };
      activeSessionId = createSessionRef();
      savePending4HrOrder(activeSessionId, selectedPlan);
      openSelectedPlanDetails(selectedPlan);
    }
  }

  function checkAndTriggerExpiryMessage() {
    if (!currentUserPhone || isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    if (cur.activePlanRecord && maxUntil > 0 && now >= maxUntil && !cur.upcomingPlan) {
      const expiredInfo = { type: "EXPIRED", phone: currentUserPhone, price: cur.activePlanRecord.price, days: cur.activePlanRecord.days, benefit: cur.activePlanRecord.benefit, networkType: cur.activePlanRecord.networkType || "4G", totalGb: cur.activePlanRecord.totalGb || 0, perDayGb: cur.activePlanRecord.perDayGb || 0, expiredAt: maxUntil, id: cur.activePlanRecord.id };
      cur.expiredNoticePlan = expiredInfo;
      cur.activePlanRecord = null;
      cur.basePlanData = null;
      cur.activeDataPack = null;
      saveUserAccountData(cur);
      pushUserMessage(expiredInfo);
    }
  }

  function switchActiveGame(mode) {
    activeGameMode = mode;
    const isBlox = mode === "BLOXORZ";
    document.getElementById("selBloxorzGameBtn").classList.toggle("active", isBlox);
    document.getElementById("selArrowGameBtn").classList.toggle("active", !isBlox);
    document.getElementById("bloxorzGameContainer").style.display = isBlox ? "block" : "none";
    document.getElementById("arrowGameContainer").style.display = !isBlox ? "block" : "none";
    if (isBlox) { ensureBloxorzLevelLoaded(); drawBloxorzBoard(); }
    else { ensureArrowLevelLoaded(); drawArrowPuzzleBoard(); }
  }

  function switchMainTab(tabName) {
    if (tabName === "system" && !isVipUser()) return;
    ["calendar","weather","game","recharge","myplan","message","system"].forEach(t => {
      const tab = document.getElementById("tab" + t.charAt(0).toUpperCase() + t.slice(1));
      const view = document.getElementById("view" + t.charAt(0).toUpperCase() + t.slice(1));
      if (tab) tab.classList.toggle("active", t === tabName);
      if (view) view.classList.toggle("active-view", t === tabName);
    });
    if (currentUserPhone) {
      consumePerMinuteMbTick();
      processUpcomingQueueIfExpired();
      checkAndTriggerExpiryMessage();
      refreshModuleLocks();
      renderMessageBox();
      renderLiveSystemBanner();
    }
    if (tabName === "system" && isVipUser()) {
      renderSystemIdeasList();
      populateAdminSimConfigForm();
    }
    if (tabName === "game") {
      if (activeGameMode === "BLOXORZ") { ensureBloxorzLevelLoaded(); drawBloxorzBoard(); }
      else { ensureArrowLevelLoaded(); drawArrowPuzzleBoard(); }
    }
    if (tabName === "myplan") renderMyPlanTab();
  }

  /* =========================================================================
     LOGIN + SIM PURCHASE FLOW (9696898751) WITH FREE MODE
     ========================================================================= */
  function onLoginPhoneTyping() {
    if (document.getElementById("loginPhoneInput").value.replace(/\D/g, "") === SIM_PORTAL_TRIGGER_PHONE) {
      openSimPurchasePortal();
    }
  }

  function openSimPurchasePortal() {
    pendingSimPurchase = null;
    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPayMethodsBox").classList.remove("active");
    document.getElementById("simSuccessBox").style.display = "none";
    document.getElementById("simOwnerNameInput").value = "";
    document.getElementById("simStateSelect").value = "";
    document.getElementById("simDesiredNumberInput").value = "";
    syncSimPortalUiWithConfig();
    document.getElementById("simPurchasePortal").classList.add("active");
  }

  function exitSimPurchasePortal() {
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  async function startSimRegistrationPayment() {
    const ownerName = document.getElementById("simOwnerNameInput").value.trim();
    const state = document.getElementById("simStateSelect").value;
    const desiredNumber = document.getElementById("simDesiredNumberInput").value.replace(/\D/g, "");

    if (!ownerName || ownerName.length < 2) return alert("Kripya Owner Name daalein.");
    if (!state) return alert("Kripya apna State chunein.");
    if (!/^\d{10}$/.test(desiredNumber)) return alert("Kripya 10-digit ka number likhein.");
    if (desiredNumber === VIP_PHONE || desiredNumber === SIM_PORTAL_TRIGGER_PHONE) return alert("Yeh system number reserve hai.");

    await syncRegisteredNumbersFromDb();
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    if (regMap[desiredNumber] && regMap[desiredNumber].active) {
      return alert(`Number ${desiredNumber} pehle se active hai.`);
    }

    const cfg = getEffectiveSimConfig();
    pendingSimPurchase = {
      phone: desiredNumber, ownerName, state,
      price: cfg.simPrice, sessionId: createSessionRef(),
      createdAt: Date.now(), expiresAt: Date.now() + FOUR_HOURS_MS
    };

    if (cfg.isFree || cfg.simPrice === 0) {
      const newRecord = {
        phone: desiredNumber, ownerName, state, active: true,
        welcomeClaimed: false, registeredAt: Date.now(), utr: "FREE_SIM"
      };
      regMap[desiredNumber] = newRecord;
      registeredNumbersCache[desiredNumber] = newRecord;
      saveLocalRegisteredNumbers(regMap);
      await dbPut(`registered_numbers/${desiredNumber}`, newRecord);

      document.getElementById("simPayMethodsBox").classList.remove("active");
      document.getElementById("simSuccessSummary").innerHTML = `
        <b>Owner:</b> ${escapeHtmlText(ownerName)}<br/>
        <b>Number:</b> ${desiredNumber}<br/>
        <b>State:</b> ${escapeHtmlText(state)}<br/>
        <b>Fee:</b> FREE (₹0)<br/>
        <b>Welcome Bonus:</b> ${escapeHtmlText(formatBonusSummaryText(cfg))}
      `;
      document.getElementById("simSuccessBox").style.display = "block";
      return;
    }

    document.getElementById("simAppNotInstalledAlert").style.display = "none";
    document.getElementById("simPayMethodsBox").classList.add("active");
  }

  function buildSimPurchaseUpiQuery(refId) {
    const amt = Number(pendingSimPurchase.price).toFixed(2);
    const note = `New SIM ${pendingSimPurchase.phone} ${refId}`;
    return `pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(PAYEE_NAME)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent(note)}&cu=INR`;
  }

  function openSimUpiAppDirect(appKey) {
    if (!pendingSimPurchase) return;
    activePaymentChannel = "DIRECT_APP";
    const alertBox = document.getElementById("simAppNotInstalledAlert");
    alertBox.style.display = "none";
    if (!/Android|iPhone|iPad|iPod/i.test(navigator.userAgent)) { alertBox.style.display = "block"; return; }
    const q = buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId);
    const url = appKey === "phonepe" ? `phonepe://pay?${q}` : appKey === "paytm" ? `paytmmp://pay?${q}` : appKey === "navi" ? `navi://upi/pay?${q}` : `tez://upi/pay?${q}`;
    let leftPage = false;
    const onVis = () => { if (document.hidden) leftPage = true; };
    document.addEventListener("visibilitychange", onVis);
    window.location.href = url;
    setTimeout(() => { document.removeEventListener("visibilitychange", onVis); if (!leftPage && !document.hidden) alertBox.style.display = "block"; }, 1700);
  }

  function openSimPurchaseQrModal() {
    if (!pendingSimPurchase) return;
    activePaymentChannel = "QR";
    selectedProofFile = null;
    const intent = `upi://pay?${buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId)}`;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(pendingSimPurchase.price);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(pendingSimPurchase.price);
    document.getElementById("fqrPayingFor").innerText = `${pendingSimPurchase.phone} (${pendingSimPurchase.ownerName})`;
    document.getElementById("fqrOrder").innerText = `New SIM ₹${pendingSimPurchase.price}`;
    renderSharpScannableQr(intent);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("ssReport").style.display = "none";
    document.getElementById("ssPreview").style.display = "none";
    document.getElementById("verifySsBtn").disabled = true;
    document.getElementById("fullQrModal").classList.add("active");
  }

  function openSimProofDirectly() { if (pendingSimPurchase) { openSimPurchaseQrModal(); revealScreenshotInsideQr(); } }

  function loginWithNewlyPurchasedSim() {
    if (!pendingSimPurchase) return;
    const purchasedPhone = pendingSimPurchase.phone;
    const purchasedState = pendingSimPurchase.state;
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginStateSelect").value = purchasedState;
    document.getElementById("loginPhoneInput").value = purchasedPhone;
    loginWithPhone();
  }

  async function loginWithPhone() {
    const selectedState = document.getElementById("loginStateSelect").value;
    const ph = document.getElementById("loginPhoneInput").value.replace(/\D/g, "");
    if (ph === SIM_PORTAL_TRIGGER_PHONE) return openSimPurchasePortal();
    if (!/^\d{10}$/.test(ph)) return alert("Kripya 10-digit sahi phone number daalein.");
    if (ph === VIP_PHONE) {
      localStorage.setItem("logged_in_phone", ph);
      localStorage.setItem("logged_in_state", selectedState || "Uttar Pradesh");
      return activateSession(ph, selectedState || "Uttar Pradesh");
    }
    await syncRegisteredNumbersFromDb();
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const simRecord = regMap[ph];
    if (!simRecord || !simRecord.active) return alert(`Yeh number (${ph}) active nahi hai! Pehle 9696898751 se number lein.`);
    if (!selectedState) return alert("Login karne ke liye apna State chunna zaruri hai.");
    if (simRecord.state && simRecord.state !== "ANY" && simRecord.state !== selectedState) return alert("State match nahi hua!");
    grantWelcomeBonusPlanIfEligible(ph);
    localStorage.setItem("logged_in_phone", ph);
    localStorage.setItem("logged_in_state", selectedState);
    activateSession(ph, selectedState);
  }

  function logoutUser() {
    localStorage.removeItem("logged_in_phone");
    localStorage.removeItem("logged_in_state");
    currentUserPhone = null; currentUserOwnerName = ""; currentUserState = "";
    pendingConfirmationPayload = null; selectedPlan = null; activeSessionId = null;
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  function activateSession(phone, state = "") {
    currentUserPhone = phone;
    currentUserState = state;
    selectedPlan = null; activeSessionId = null; pendingConfirmationPayload = null;
    const isVip = phone === VIP_PHONE;
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const simRecord = regMap[phone];
    currentUserOwnerName = isVip ? "VIP Admin" : (simRecord?.ownerName || (phone === PREACTIVE_ASJAD_PHONE ? "Asjad" : "Active User"));

    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("mainApp").style.display = "block";
    document.getElementById("paymentResultCard").classList.remove("active");

    const badge = document.getElementById("userBadge");
    badge.innerText = isVip ? `VIP ${phone}` : phone;
    badge.className = isVip ? "user-pill vip-pill" : "user-pill";
    document.getElementById("userOwnerNameSub").innerText = currentUserOwnerName ? `👤 ${currentUserOwnerName}` : "";

    document.getElementById("tabSystem").style.display = isVip ? "block" : "none";
    document.getElementById("mainNavTabs").classList.toggle("vip-has-system", isVip);
    document.getElementById("vipPlanManager").style.display = isVip ? "block" : "none";
    document.getElementById("vipFreeOfferCreator").style.display = isVip ? "block" : "none";

    syncProfileSmsDisplay();
    consumePerMinuteMbTick();
    processUpcomingQueueIfExpired();
    restoreValid4HrPendingOrder();
    renderPlans();
    renderDataPacks();
    refreshModuleLocks();
    renderMyPlanTab();
    checkAndTriggerExpiryMessage();
    renderMessageBox();
    renderLiveSystemBanner();
    if (isVip) { renderSystemIdeasList(); populateAdminSimConfigForm(); }
    loadUserArrowLevelProgress();
    loadUserBloxorzLevelProgress();
    switchMainTab("calendar");
  }

  function isVipUser() { return currentUserPhone === VIP_PHONE; }
  function getUserPassStorageKey() { return `user_access_${currentUserPhone || "guest"}`; }
  function getUserAccountData() {
    const parsed = JSON.parse(localStorage.getItem(getUserPassStorageKey()) || "{}");
    return {
      calendarUntil: parsed.calendarUntil || 0, weatherUntil: parsed.weatherUntil || 0, gameUntil: parsed.gameUntil || 0,
      lastPlan: parsed.lastPlan || null, activePlanRecord: parsed.activePlanRecord || null, upcomingPlan: parsed.upcomingPlan || null,
      expiredNoticePlan: parsed.expiredNoticePlan || null, basePlanData: parsed.basePlanData || null,
      activeDataPack: parsed.activeDataPack || null, lastMbTickAt: parsed.lastMbTickAt || Date.now()
    };
  }
  function saveUserAccountData(data) { localStorage.setItem(getUserPassStorageKey(), JSON.stringify(data)); }
  function applyBenefitExpiry(cur, benefit, expiresAt) {
    cur.calendarUntil = (benefit === "CALENDAR_ONLY" || benefit === "BOTH" || benefit === "ALL") ? expiresAt : 0;
    cur.weatherUntil = (benefit === "WEATHER_ONLY" || benefit === "BOTH" || benefit === "ALL") ? expiresAt : 0;
    cur.gameUntil = (benefit === "GAME_ONLY" || benefit === "ALL") ? expiresAt : 0;
  }

  function refreshDailyDataBucketsIfNewDay(cur) {
    const todayKey = getTodayDateKey();
    let changed = false;
    if (cur.basePlanData && cur.basePlanData.networkType === "4G" && cur.basePlanData.lastResetDate !== todayKey) {
      cur.basePlanData.todayRemainingMb = Math.min(cur.basePlanData.totalRemainingMb, Math.round((cur.basePlanData.perDayGb || 0) * MB_PER_GB));
      cur.basePlanData.lastResetDate = todayKey;
      changed = true;
    }
    if (cur.activeDataPack) {
      if (Date.now() >= cur.activeDataPack.expiresAt || cur.activeDataPack.totalRemainingMb <= 0) { cur.activeDataPack = null; changed = true; }
      else if (cur.activeDataPack.lastResetDate !== todayKey) {
        cur.activeDataPack.todayRemainingMb = Math.min(cur.activeDataPack.totalRemainingMb, Math.round((cur.activeDataPack.perDayGb || 0) * MB_PER_GB));
        cur.activeDataPack.lastResetDate = todayKey;
        changed = true;
      }
    }
    return changed;
  }

  function consumePerMinuteMbTick() {
    if (!currentUserPhone || isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    if (Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0) <= now) return;
    let changed = refreshDailyDataBucketsIfNewDay(cur);
    if (cur.basePlanData && cur.basePlanData.networkType === "5G") { cur.lastMbTickAt = now; if (changed) saveUserAccountData(cur); return; }
    const elapsedMinutes = Math.floor((now - (cur.lastMbTickAt || now)) / ONE_MINUTE_MS);
    if (elapsedMinutes >= 1) {
      let mbToDeduct = elapsedMinutes * liveMbPerMinute;
      if (cur.basePlanData && cur.basePlanData.todayRemainingMb > 0 && cur.basePlanData.totalRemainingMb > 0) {
        const take = Math.min(cur.basePlanData.todayRemainingMb, cur.basePlanData.totalRemainingMb, mbToDeduct);
        cur.basePlanData.todayRemainingMb -= take; cur.basePlanData.totalRemainingMb -= take; mbToDeduct -= take;
      }
      if (mbToDeduct > 0 && cur.activeDataPack && cur.activeDataPack.todayRemainingMb > 0 && cur.activeDataPack.totalRemainingMb > 0) {
        const take = Math.min(cur.activeDataPack.todayRemainingMb, cur.activeDataPack.totalRemainingMb, mbToDeduct);
        cur.activeDataPack.todayRemainingMb -= take; cur.activeDataPack.totalRemainingMb -= take; mbToDeduct -= take;
      }
      cur.lastMbTickAt = (cur.lastMbTickAt || now) + elapsedMinutes * ONE_MINUTE_MS;
      changed = true;
    }
    if (changed) saveUserAccountData(cur);
  }

  function getCombinedDataStatus(cur) {
    if (isVipUser() || (cur.basePlanData && cur.basePlanData.networkType === "5G")) {
      return { isUnlimited: true, totalUsableTodayMb: Infinity, baseTodayMb: Infinity, dpTodayMb: 0, totalPackMb: Infinity };
    }
    const baseTodayMb = cur.basePlanData ? Math.max(0, Math.min(cur.basePlanData.todayRemainingMb || 0, cur.basePlanData.totalRemainingMb || 0)) : 0;
    const baseTotalMb = cur.basePlanData ? Math.max(0, cur.basePlanData.totalRemainingMb || 0) : 0;
    const dpValid = cur.activeDataPack && Date.now() < cur.activeDataPack.expiresAt;
    const dpTodayMb = dpValid ? Math.max(0, Math.min(cur.activeDataPack.todayRemainingMb || 0, cur.activeDataPack.totalRemainingMb || 0)) : 0;
    const dpTotalMb = dpValid ? Math.max(0, cur.activeDataPack.totalRemainingMb || 0) : 0;
    return { isUnlimited: false, totalUsableTodayMb: baseTodayMb + dpTodayMb, baseTodayMb, dpTodayMb, totalPackMb: baseTotalMb + dpTotalMb };
  }

  function hasActiveBasePlanForDataPack() {
    if (isVipUser()) return true;
    const cur = getUserAccountData();
    return Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0) > Date.now() && Boolean(cur.activePlanRecord);
  }

  function processUpcomingQueueIfExpired() {
    if (isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    const currentMaxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    if (cur.upcomingPlan && now >= currentMaxUntil) {
      const up = cur.upcomingPlan;
      const newExpires = now + up.days * 24 * 60 * 60 * 1000;
      applyBenefitExpiry(cur, up.benefit, newExpires);
      const netType = up.networkType || "4G";
      const totalMb = netType === "4G" ? Math.round((up.totalGb || 0) * MB_PER_GB) : 0;
      const dailyMb = netType === "4G" ? Math.min(totalMb, Math.round((up.perDayGb || 0) * MB_PER_GB)) : 0;
      cur.basePlanData = { networkType: netType, totalGb: up.totalGb || 0, perDayGb: up.perDayGb || 0, totalRemainingMb: totalMb, todayRemainingMb: dailyMb, lastResetDate: getTodayDateKey() };
      cur.lastMbTickAt = now;
      const activatedRecord = { type: "SUCCESS", kind: "PLAN", id: up.id, phone: currentUserPhone, price: up.price, days: up.days, benefit: up.benefit, networkType: netType, totalGb: up.totalGb || 0, perDayGb: up.perDayGb || 0, utr: up.utr || ("BR" + String(now).slice(-10)), rechargedAt: now, expiresAt: newExpires };
      cur.lastPlan = activatedRecord; cur.activePlanRecord = activatedRecord; cur.upcomingPlan = null; cur.expiredNoticePlan = null;
      saveUserAccountData(cur);
      pushUserMessage(activatedRecord);
    }
  }

  function getPending4HrKey() { return `pending_4hr_session_${currentUserPhone || "guest"}`; }
  function savePending4HrOrder(sessionId, plan) {
    if (!currentUserPhone) return;
    const payload = { sessionId, targetPhone: currentUserPhone, plan, createdAt: Date.now(), expiresAt: Date.now() + FOUR_HOURS_MS };
    localStorage.setItem(getPending4HrKey(), JSON.stringify(payload));
    renderPending4HrBanner(payload);
  }
  function restoreValid4HrPendingOrder() {
    const raw = localStorage.getItem(getPending4HrKey());
    if (!raw) { renderPending4HrBanner(null); return; }
    const data = JSON.parse(raw);
    if (!data.expiresAt || Date.now() > data.expiresAt || data.targetPhone !== currentUserPhone) { localStorage.removeItem(getPending4HrKey()); renderPending4HrBanner(null); activeSessionId = null; return; }
    activeSessionId = data.sessionId; selectedPlan = data.plan; renderPending4HrBanner(data);
  }
  function renderPending4HrBanner(data) {
    const banner = document.getElementById("pending4hrBanner");
    if (!data || isVipUser() || data.targetPhone !== currentUserPhone) { banner.style.display = "none"; return; }
    const hrsLeft = Math.max(0.1, (data.expiresAt - Date.now()) / ONE_HOUR_MS).toFixed(1);
    document.getElementById("pending4hrText").innerText = `₹${data.plan.price} (${data.plan.days} Days) for ${data.targetPhone} • ${hrsLeft} hr valid`;
    banner.style.display = "block";
  }
  function reopenPending4hrOrder() {
    const data = JSON.parse(localStorage.getItem(getPending4HrKey()) || "null");
    if (!data || Date.now() > data.expiresAt) return;
    activeSessionId = data.sessionId; selectedPlan = data.plan; openFullScreenQr(); revealScreenshotInsideQr();
  }

  function getActiveGlobalFreeOffer() {
    if (liveFreeOfferCache && liveFreeOfferCache.expiresAt && Date.now() < liveFreeOfferCache.expiresAt) return liveFreeOfferCache;
    return null;
  }
  async function publishGlobalFreeOffer() {
    if (!isVipUser()) return;
    const name = document.getElementById("freeOfferNameInput").value.trim();
    const days = parseInt(document.getElementById("freeOfferDaysInput").value, 10);
    const scope = document.getElementById("freeOfferScopeInput").value;
    if (!name || !days || days <= 0) return alert("Offer ka naam aur din daalein.");
    const offer = { id: "free_" + Date.now(), name, days, scope, expiresAt: Date.now() + days * 24 * 60 * 60 * 1000 };
    liveFreeOfferCache = offer;
    await dbPut("free_offer", offer);
    document.getElementById("freeOfferNameInput").value = ""; document.getElementById("freeOfferDaysInput").value = "";
    refreshModuleLocks(); renderMyPlanTab();
  }
  async function removeGlobalFreeOfferByVip() {
    if (!isVipUser()) return;
    liveFreeOfferCache = null;
    await dbPut("free_offer", null);
    refreshModuleLocks(); renderMyPlanTab();
  }

  function getEffectiveAccess() {
    consumePerMinuteMbTick(); processUpcomingQueueIfExpired();
    const now = Date.now();
    if (isVipUser()) return { calActive: true, weaActive: true, gameActive: true, mbExhausted: false, source: "VIP (9120468311)" };
    const userAcc = getUserAccountData();
    let calUntil = userAcc.calendarUntil || 0, weaUntil = userAcc.weatherUntil || 0, gameUntil = userAcc.gameUntil || 0;
    const dataStatus = getCombinedDataStatus(userAcc);
    const hasPaidTime = (calUntil > now || weaUntil > now || gameUntil > now);
    const mbExhausted = hasPaidTime && !dataStatus.isUnlimited && dataStatus.totalUsableTodayMb <= 0;
    let freeCal = false, freeWea = false, freeGame = false;
    const freeOffer = getActiveGlobalFreeOffer();
    if (freeOffer) {
      if (freeOffer.scope === "CALENDAR_ONLY" || freeOffer.scope === "BOTH" || freeOffer.scope === "ALL") { calUntil = Math.max(calUntil, freeOffer.expiresAt); freeCal = true; }
      if (freeOffer.scope === "WEATHER_ONLY" || freeOffer.scope === "BOTH" || freeOffer.scope === "ALL") { weaUntil = Math.max(weaUntil, freeOffer.expiresAt); freeWea = true; }
      if (freeOffer.scope === "GAME_ONLY" || freeOffer.scope === "ALL") { gameUntil = Math.max(gameUntil, freeOffer.expiresAt); freeGame = true; }
    }
    return {
      calActive: freeCal || (now < (userAcc.calendarUntil || 0) && !mbExhausted),
      weaActive: freeWea || (now < (userAcc.weatherUntil || 0) && !mbExhausted),
      gameActive: freeGame || (now < (userAcc.gameUntil || 0) && !mbExhausted),
      calUntil, weaUntil, gameUntil, mbExhausted, dataStatus,
      lastPlan: userAcc.lastPlan, upcomingPlan: userAcc.upcomingPlan,
      source: (hasPaidTime ? "Paid Recharge" : "") + (freeOffer ? ` + Offer: ${freeOffer.name}` : "") || "None"
    };
  }

  function refreshModuleLocks() {
    const acc = getEffectiveAccess();
    document.getElementById("calendarLock").classList.toggle("active", !acc.calActive);
    document.getElementById("weatherLock").classList.toggle("active", !acc.weaActive);
    document.getElementById("gameLock").classList.toggle("active", !acc.gameActive);
    if (isVipUser()) {
      ["calExpiryTag","weatherExpiryTag","gameExpiryTag","arrowExpiryTag"].forEach(id => { const el = document.getElementById(id); if (el) el.innerText = "• VIP Free"; });
      return;
    }
    document.getElementById("calExpiryTag").innerText = acc.calActive ? `• Till ${new Date(acc.calUntil).toLocaleDateString()}` : "• Locked";
    document.getElementById("weatherExpiryTag").innerText = acc.weaActive ? `• Till ${new Date(acc.weaUntil).toLocaleDateString()}` : "• Locked";
    const gTxt = acc.gameActive ? `• Till ${new Date(acc.gameUntil).toLocaleDateString()}` : "• Locked";
    document.getElementById("gameExpiryTag").innerText = gTxt;
    document.getElementById("arrowExpiryTag").innerText = gTxt;
  }

  function repeatExpiringPlan() {
    const acc = getEffectiveAccess();
    const targetPlan = acc.lastPlan || getPlans()[0];
    if (!targetPlan) return switchMainTab("recharge");
    switchMainTab("recharge"); switchRechargeCategory("PLAN");
    if (getPlans().some(p => p.id === targetPlan.id)) onBuyPlanClick(targetPlan.id, "PLAN");
    else { selectedPlan = targetPlan; activeSessionId = createSessionRef(); savePending4HrOrder(activeSessionId, targetPlan); openSelectedPlanDetails(targetPlan); }
  }

  function renderMyPlanTab() {
    const wrap = document.getElementById("myPlanContent");
    const now = Date.now();
    const cur = getUserAccountData();
    const acc = getEffectiveAccess();
    const freeOffer = getActiveGlobalFreeOffer();
    const vipOfferBar = document.getElementById("vipActiveFreeOfferPanel");
    if (isVipUser()) {
      if (freeOffer) {
        document.getElementById("vipActiveFreeOfferText").innerText = `Active Free Offer: "${freeOffer.name}" (${benefitText(freeOffer.scope)})`;
        vipOfferBar.style.display = "block";
      } else vipOfferBar.style.display = "none";
      wrap.innerHTML = `<div class="myplan-card"><div class="myplan-top"><div class="myplan-num-row"><div><div>VIP Account ${currentUserPhone}</div><div class="myplan-owner-tag">Owner: ${currentUserOwnerName}</div></div><span>VIP</span></div><div class="myplan-big-days">Unlimited</div></div><div class="myplan-bottom"><div class="myplan-benefits-box">All Features + Operator SIM &amp; System Control Active</div></div></div>`;
      return;
    }
    const maxUntil = Math.max(acc.calUntil || 0, acc.weaUntil || 0, acc.gameUntil || 0);
    if (maxUntil <= now) {
      wrap.innerHTML = `<div class="myplan-card"><div class="myplan-top"><div class="myplan-num-row"><div><div>${currentUserPhone}</div><div class="myplan-owner-tag">👤 ${currentUserOwnerName}</div></div><span>Inactive</span></div></div><div class="myplan-bottom"><div class="muted" style="color:#334155;">Koi active plan nahi hai. Recharge tab se plan chunein.</div></div></div>`;
      return;
    }
    const daysLeft = `${Math.max(1, Math.ceil((maxUntil - now) / (24 * 60 * 60 * 1000)))} Days`;
    const ds = getCombinedDataStatus(cur);
    const dataMeterHtml = ds.isUnlimited
      ? `<div class="data-meter-card"><div class="data-meter-top"><span class="data-meter-title">TRUE 5G DATA</span><span class="data-meter-big" style="color:#16a34a;">Unlimited</span></div></div>`
      : `<div class="data-meter-card"><div class="data-meter-top"><span class="data-meter-title">Bacha Hua Data</span><span class="data-meter-big ${ds.totalUsableTodayMb <= 0 ? "is-zero" : ""}">${formatMbOrGb(ds.totalUsableTodayMb)}</span></div><div class="data-breakdown-row"><span>Plan: <b>${formatMbOrGb(ds.baseTodayMb)}</b></span><span>Total Left: <b>${formatMbOrGb(ds.totalPackMb)}</b></span></div></div>`;
    wrap.innerHTML = `<div class="myplan-card"><div class="myplan-top"><div class="myplan-num-row"><div><div>${currentUserPhone}</div><div class="myplan-owner-tag">👤 ${currentUserOwnerName} • ${currentUserState}</div></div><span>${acc.mbExhausted ? "Data Khatam" : "Active"}</span></div><div class="myplan-big-days">${daysLeft}</div></div><div class="myplan-bottom"><div class="myplan-meta-grid"><div><div class="myplan-label">Plan</div><div class="myplan-val">${acc.lastPlan ? formatRupeeHtml(acc.lastPlan.price) : formatRupeeHtml(0)}</div></div><div style="text-align:right;"><div class="myplan-label">Expires on</div><div class="myplan-val">${new Date(maxUntil).toLocaleDateString("en-IN")}</div></div></div>${dataMeterHtml}</div></div>`;
  }

  /* Calendar & Weather */
  function renderCalendar() {
    const y = calDate.getFullYear(), m = calDate.getMonth();
    const names = ["January","February","March","April","May","June","July","August","September","October","November","December"];
    document.getElementById("monthYear").innerText = `${names[m]} ${y}`;
    const first = new Date(y, m, 1).getDay(), total = new Date(y, m + 1, 0).getDate(), today = new Date();
    const grid = document.getElementById("daysGrid"); grid.innerHTML = "";
    for (let i = 0; i < first; i++) { const e = document.createElement("div"); e.className = "empty"; grid.appendChild(e); }
    for (let d = 1; d <= total; d++) {
      const cell = document.createElement("div"); cell.innerText = d;
      if (d === today.getDate() && m === today.getMonth() && y === today.getFullYear()) cell.classList.add("today");
      grid.appendChild(cell);
    }
  }
  function changeMonth(step) { calDate.setMonth(calDate.getMonth() + step); renderCalendar(); }

  function populateStates() {
    const selects = [document.getElementById("stateSelect"), document.getElementById("loginStateSelect"), document.getElementById("simStateSelect")];
    Object.keys(INDIA_STATES_PLACES).sort().forEach(st => selects.forEach(sel => { if (sel) { const o = document.createElement("option"); o.value = st; o.innerText = st; sel.appendChild(o); } }));
  }

  function onStateChange() {
    const st = document.getElementById("stateSelect").value;
    const container = document.getElementById("placesContainer"), chips = document.getElementById("placeChips");
    document.getElementById("weatherResult").innerHTML = "";
    if (!st) { container.style.display = "none"; return; }
    container.style.display = "block"; chips.innerHTML = "";
    INDIA_STATES_PLACES[st].forEach(place => {
      const btn = document.createElement("button"); btn.className = "place-chip"; btn.innerText = place;
      btn.onclick = () => fetch7DayWeather(`${place}, ${st}, India`, place, btn); chips.appendChild(btn);
    });
  }

  function searchCustomTown() {
    const st = document.getElementById("stateSelect").value, q = document.getElementById("customTownInput").value.trim();
    if (q) fetch7DayWeather(`${q}${st ? ", " + st : ""}, India`, q, null);
  }

  function weatherCodeLabel(code) {
    if (code === 0) return "☀️ Clear Sky";
    if ([1,2,3].includes(code)) return "⛅ Partly Cloudy";
    if ([51,53,55,61,63,65,80,81,82].includes(code)) return "🌧️ Rain";
    if ([95,96,99].includes(code)) return "⛈️ Thunderstorm";
    return "🌤️ Weather";
  }

  async function fetch7DayWeather(queryText, labelTitle, btnEl) {
    if (!getEffectiveAccess().weaActive) return alert("Weather ke liye active plan aur MB zaruri hai.");
    document.querySelectorAll(".place-chip").forEach(c => c.classList.remove("active"));
    if (btnEl) btnEl.classList.add("active");
    const out = document.getElementById("weatherResult");
    out.innerHTML = `<div class="muted">🔍 ${labelTitle} ka 7-day weather load ho raha hai...</div>`;
    try {
      const geo = await (await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(queryText)}&count=1&language=en&format=json`)).json();
      if (!geo.results || !geo.results.length) { out.innerHTML = `<div class="fail">Jila / kasba nahi mila.</div>`; return; }
      const loc = geo.results[0];
      const wx = await (await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${loc.latitude}&longitude=${loc.longitude}&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto&forecast_days=7`)).json();
      let html = `<div style="font-size:13px;font-weight:700;color:#38bdf8;margin-bottom:4px;">📍 ${loc.name} — Next 7 Days</div>`;
      for (let i = 0; i < wx.daily.time.length; i++) {
        const dt = new Date(wx.daily.time[i]).toLocaleDateString("en-IN", { weekday: "short", day: "numeric", month: "short" });
        html += `<div class="forecast-item"><div><b>${dt}</b> • ${weatherCodeLabel(wx.daily.weather_code[i])}</div><div class="temp-badge">${Math.round(wx.daily.temperature_2m_max[i])}°C / ${Math.round(wx.daily.temperature_2m_min[i])}°C</div></div>`;
      }
      out.innerHTML = html;
    } catch (e) { out.innerHTML = `<div class="fail">Weather fetch nahi ho paaya.</div>`; }
  }

  /* =========================================================================
     BLOXORZ & ARROW ESCAPE GAMES
     ========================================================================= */
  let bxLevel = 1, bxMoves = 0, bxMapSeedOffset = 0, bxGrid = [], bxStart = { r: 1, c: 1 }, bxGoal = { r: 4, c: 6 }, bxSwitch = null, bxBridgeActive = false, bxBlock = { r1: 1, c1: 1, r2: 1, c2: 1 }, bxFallingAnim = null;
  function getBloxorzLevelStorageKey() { return `bloxorz_level_${currentUserPhone || "guest"}`; }
  function loadUserBloxorzLevelProgress() { bxLevel = Math.max(1, parseInt(localStorage.getItem(getBloxorzLevelStorageKey()) || "1", 10)); bxMapSeedOffset = 0; generateBloxorzLevel(bxLevel); }
  function saveUserBloxorzLevelProgress() { localStorage.setItem(getBloxorzLevelStorageKey(), String(bxLevel)); }
  function ensureBloxorzLevelLoaded() { if (!bxGrid.length) loadUserBloxorzLevelProgress(); }
  function regenerateDifferentBloxorzMap() { if (getEffectiveAccess().gameActive) { bxMapSeedOffset += 1; generateBloxorzLevel(bxLevel); } }
  function seededRand(seed) { const x = Math.sin(seed * 9999.91 + 17.3) * 10000; return x - Math.floor(x); }

  function getNextBlockCoords(state, dir) {
    const isStanding = state.r1 === state.r2 && state.c1 === state.c2;
    if (isStanding) {
      const r = state.r1, c = state.c1;
      if (dir === "UP") return { r1: r - 2, c1: c, r2: r - 1, c2: c };
      if (dir === "DOWN") return { r1: r + 1, c1: c, r2: r + 2, c2: c };
      if (dir === "LEFT") return { r1: r, c1: c - 2, r2: r, c2: c - 1 };
      return { r1: r, c1: c + 1, r2: r, c2: c + 2 };
    }
    if (state.c1 === state.c2) {
      const rMin = Math.min(state.r1, state.r2), rMax = Math.max(state.r1, state.r2), c = state.c1;
      if (dir === "UP") return { r1: rMin - 1, c1: c, r2: rMin - 1, c2: c };
      if (dir === "DOWN") return { r1: rMax + 1, c1: c, r2: rMax + 1, c2: c };
      if (dir === "LEFT") return { r1: rMin, c1: c - 1, r2: rMax, c2: c - 1 };
      return { r1: rMin, c1: c + 1, r2: rMax, c2: c + 1 };
    }
    const cMin = Math.min(state.c1, state.c2), cMax = Math.max(state.c1, state.c2), r = state.r1;
    if (dir === "UP") return { r1: r - 1, c1: cMin, r2: r - 1, c2: cMax };
    if (dir === "DOWN") return { r1: r + 1, c1: cMin, r2: r + 1, c2: cMax };
    if (dir === "LEFT") return { r1: r, c1: cMin - 1, r2: r, c2: cMin - 1 };
    return { r1: r, c1: cMax + 1, r2: r, c2: cMax + 1 };
  }

  function isCellWalkable(grid, r, c, bridgeOpen) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length) return false;
    const t = grid[r][c];
    return t !== 0 && !(t === 4 && !bridgeOpen);
  }

  function isBlockStateValid(grid, st, goal, bridgeOpen) {
    const standing = st.r1 === st.r2 && st.c1 === st.c2;
    if (standing && st.r1 === goal.r && st.c1 === goal.c) return true;
    if (!isCellWalkable(grid, st.r1, st.c1, bridgeOpen) || !isCellWalkable(grid, st.r2, st.c2, bridgeOpen)) return false;
    return !(standing && grid[st.r1][st.c1] === 2);
  }

  function generateBloxorzLevel(lvl) {
    document.getElementById("bxWinOverlay").classList.remove("active");
    bxFallingAnim = null;
    const rows = Math.min(11, 6 + Math.floor((lvl - 1) / 3));
    const cols = Math.min(14, 8 + Math.floor((lvl - 1) / 2));
    const seedBase = lvl * 131 + bxMapSeedOffset * 37;
    const grid = Array.from({ length: rows }, () => Array(cols).fill(0));
    const startR = 1 + Math.floor(seededRand(seedBase + 1) * (rows - 2));
    bxStart = { r: startR, c: 1 }; grid[startR][1] = 1;
    let cur = { r1: startR, c1: 1, r2: startR, c2: 1 };
    let lastStanding = { r: startR, c: 1 };
    const dirs = ["RIGHT", "UP", "DOWN", "LEFT"];
    for (let step = 0; step < 30 + lvl * 3; step++) {
      const d = dirs[Math.floor(seededRand(seedBase + step * 7) * dirs.length)];
      const nxt = getNextBlockCoords(cur, d);
      if (nxt.r1 >= 1 && nxt.r1 < rows - 1 && nxt.r2 >= 1 && nxt.r2 < rows - 1 && nxt.c1 >= 1 && nxt.c1 < cols - 1 && nxt.c2 >= 1 && nxt.c2 < cols - 1) {
        grid[nxt.r1][nxt.c1] = 1; grid[nxt.r2][nxt.c2] = 1; cur = nxt;
        if (cur.r1 === cur.r2 && cur.c1 === cur.c2) lastStanding = { r: cur.r1, c: cur.c1 };
      }
    }
    bxGoal = { r: lastStanding.r, c: lastStanding.c }; grid[bxGoal.r][bxGoal.c] = 1;
    bxSwitch = null;
    if (lvl >= 4) {
      const swR = Math.max(1, Math.min(rows - 2, startR)), swC = Math.min(cols - 3, 3);
      const brR = Math.max(1, Math.min(rows - 2, bxGoal.r)), brC = Math.max(2, bxGoal.c - 1);
      grid[swR][swC] = 3; grid[brR][brC] = 4; bxSwitch = { r: swR, c: swC };
    }
    bxGrid = grid;
    resetCurrentBloxorzLevel();
  }

  function resetCurrentBloxorzLevel() {
    bxMoves = 0; bxBridgeActive = false; bxFallingAnim = null;
    bxBlock = { r1: bxStart.r, c1: bxStart.c, r2: bxStart.r, c2: bxStart.c };
    document.getElementById("bxWinOverlay").classList.remove("active");
    updateBloxorzHud(); drawBloxorzBoard();
  }
  function advanceToNextBloxorzLevel() { if (getEffectiveAccess().gameActive) { bxLevel += 1; bxMapSeedOffset = 0; saveUserBloxorzLevelProgress(); generateBloxorzLevel(bxLevel); } }
  function updateBloxorzHud() {
    document.getElementById("bxLevelNum").innerText = bxLevel;
    document.getElementById("bxMovesCount").innerText = bxMoves;
    document.getElementById("bxDiffLabel").innerText = `Stage ${bxLevel} • ${bxLevel >= 6 ? "Hard" : bxLevel >= 3 ? "Medium" : "Easy"}`;
  }
  function moveBloxorz(dir) {
    if (!getEffectiveAccess().gameActive) return alert("Game ke liye active recharge zaruri hai.");
    if (bxFallingAnim || document.getElementById("bxWinOverlay").classList.contains("active")) return;
    bxBlock = getNextBlockCoords(bxBlock, dir); bxMoves += 1;
    if (bxSwitch && ((bxBlock.r1 === bxSwitch.r && bxBlock.c1 === bxSwitch.c) || (bxBlock.r2 === bxSwitch.r && bxBlock.c2 === bxSwitch.c))) bxBridgeActive = !bxBridgeActive;
    updateBloxorzHud();
    if (bxBlock.r1 === bxBlock.r2 && bxBlock.c1 === bxBlock.c2 && bxBlock.r1 === bxGoal.r && bxBlock.c1 === bxGoal.c) {
      drawBloxorzBoard(true);
      setTimeout(() => { document.getElementById("bxWinTitle").innerText = `Bloxorz Level ${bxLevel} Clear!`; document.getElementById("bxWinOverlay").classList.add("active"); }, 240);
      return;
    }
    if (!isBlockStateValid(bxGrid, bxBlock, bxGoal, bxBridgeActive)) { bxFallingAnim = { progress: 0 }; drawBloxorzBoard(); setTimeout(resetCurrentBloxorzLevel, 400); return; }
    drawBloxorzBoard();
  }
  function initBloxorzGameEvents() {
    const canvas = document.getElementById("bloxorzCanvas");
    let sx = 0, sy = 0;
    canvas.addEventListener("touchstart", e => { if (e.touches[0]) { sx = e.touches[0].clientX; sy = e.touches[0].clientY; } }, { passive: true });
    canvas.addEventListener("touchend", e => {
      if (!e.changedTouches[0]) return;
      const dx = e.changedTouches[0].clientX - sx, dy = e.changedTouches[0].clientY - sy;
      if (Math.max(Math.abs(dx), Math.abs(dy)) > 22) moveBloxorz(Math.abs(dx) > Math.abs(dy) ? (dx > 0 ? "RIGHT" : "LEFT") : (dy > 0 ? "DOWN" : "UP"));
    });
  }
  function drawBloxorzBoard(sunkInGoal = false) {
    const canvas = document.getElementById("bloxorzCanvas");
    if (!canvas || !bxGrid.length) return;
    const ctx = canvas.getContext("2d"), W = canvas.width, H = canvas.height;
    ctx.clearRect(0, 0, W, H);
    const rows = bxGrid.length, cols = bxGrid[0].length;
    const tileW = Math.min(68, Math.floor((W * 0.86) / ((rows + cols) * 0.52))), tileH = Math.round(tileW * 0.52), tileDepth = Math.round(tileH * 0.42);
    const originX = W / 2 + ((rows - cols) * tileW) / 4, originY = H / 2 - ((rows + cols) * tileH) / 4 + 26;
    const isoPt = (r, c, z = 0) => ({ x: originX + (c - r) * (tileW / 2), y: originY + (c + r) * (tileH / 2) - z });
    for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) {
      const t = bxGrid[r][c]; if (!t || (t === 4 && !bxBridgeActive)) continue;
      const pTop = isoPt(r, c), pRight = isoPt(r, c + 1), pBot = isoPt(r + 1, c + 1), pLeft = isoPt(r + 1, c);
      ctx.beginPath(); ctx.moveTo(pTop.x, pTop.y); ctx.lineTo(pRight.x, pRight.y); ctx.lineTo(pBot.x, pBot.y); ctx.lineTo(pLeft.x, pLeft.y); ctx.closePath();
      ctx.fillStyle = (r === bxGoal.r && c === bxGoal.c) ? "#090d16" : t === 2 ? "#fb923c" : t === 4 ? "#38bdf8" : ((r + c) % 2 ? "#cbd5e1" : "#e2e8f0");
      ctx.fill(); ctx.strokeStyle = "#94a3b8"; ctx.stroke();
      if (t === 3) { const ctr = isoPt(r + 0.5, c + 0.5); ctx.beginPath(); ctx.ellipse(ctr.x, ctr.y, tileW * 0.18, tileH * 0.18, 0, 0, Math.PI * 2); ctx.fillStyle = bxBridgeActive ? "#22c55e" : "#0284c7"; ctx.fill(); }
    }
    const rMin = Math.min(bxBlock.r1, bxBlock.r2), rMax = Math.max(bxBlock.r1, bxBlock.r2) + 1, cMin = Math.min(bxBlock.c1, bxBlock.c2), cMax = Math.max(bxBlock.c1, bxBlock.c2) + 1;
    const h = (bxBlock.r1 === bxBlock.r2 && bxBlock.c1 === bxBlock.c2 ? tileW * 1.02 : tileW * 0.51), zDrop = sunkInGoal ? -h * 0.65 : (bxFallingAnim ? -tileW * 0.85 : 0);
    const tTop = isoPt(rMin, cMin, zDrop + h), tRight = isoPt(rMin, cMax, zDrop + h), tBot = isoPt(rMax, cMax, zDrop + h), tLeft = isoPt(rMax, cMin, zDrop + h);
    ctx.beginPath(); ctx.moveTo(tTop.x, tTop.y); ctx.lineTo(tRight.x, tRight.y); ctx.lineTo(tBot.x, tBot.y); ctx.lineTo(tLeft.x, tLeft.y); ctx.closePath();
    ctx.fillStyle = "#ea580c"; ctx.fill(); ctx.strokeStyle = "#292524"; ctx.lineWidth = 2; ctx.stroke();
  }

  /* Arrow Escape */
  const AG_DIRS = [{ dr: -1, dc: 0 }, { dr: 0, dc: 1 }, { dr: 1, dc: 0 }, { dr: 0, dc: -1 }];
  let agLevel = 1, agGridSize = 6, agArrows = [], agInitialSnapshot = [], agHintArrowId = null, agAnimLoopRunning = false;
  function getArrowLevelStorageKey() { return `arrow_game_level_${currentUserPhone || "guest"}`; }
  function loadUserArrowLevelProgress() { agLevel = Math.max(1, parseInt(localStorage.getItem(getArrowLevelStorageKey()) || "1", 10)); generateArrowLevel(agLevel); }
  function saveUserArrowLevelProgress() { localStorage.setItem(getArrowLevelStorageKey(), String(agLevel)); }
  function ensureArrowLevelLoaded() { if (!agArrows.length && !agInitialSnapshot.length) loadUserArrowLevelProgress(); }
  function isPathClearToEdge(occ, size, headR, headC, dirIdx, selfId) {
    const d = AG_DIRS[dirIdx]; let r = headR + d.dr, c = headC + d.dc;
    while (r >= 0 && r < size && c >= 0 && c < size) { if (occ[r][c] !== null && occ[r][c] !== selfId) return false; r += d.dr; c += d.dc; }
    return true;
  }
  function generateArrowLevel(lvl) {
    const size = Math.min(14, 6 + Math.floor((lvl - 1) / 2)); agGridSize = size; agHintArrowId = null;
    document.getElementById("agWinOverlay").classList.remove("active");
    const occ = Array.from({ length: size }, () => Array(size).fill(null)), generated = [];
    let idCounter = 1;
    for (let a = 0; a < size * size * 8 && generated.length < size * 2 + lvl * 2; a++) {
      const r0 = Math.floor(Math.random() * size), c0 = Math.floor(Math.random() * size);
      if (occ[r0][c0] !== null) continue;
      const dirIdx = Math.floor(Math.random() * 4);
      if (!isPathClearToEdge(occ, size, r0, c0, dirIdx, idCounter)) continue;
      const cells = [[r0, c0]];
      const id = idCounter++; occ[r0][c0] = id;
      generated.push({ id, cells, dirIdx, state: "idle", animOffset: 0, blockTimer: 0 });
    }
    agArrows = generated; agInitialSnapshot = JSON.parse(JSON.stringify(generated));
    updateArrowHud(); drawArrowPuzzleBoard();
  }
  function resetCurrentArrowLevel() { if (getEffectiveAccess().gameActive) { agArrows = JSON.parse(JSON.stringify(agInitialSnapshot)); agHintArrowId = null; document.getElementById("agWinOverlay").classList.remove("active"); updateArrowHud(); drawArrowPuzzleBoard(); } }
  function advanceToNextArrowLevel() { if (getEffectiveAccess().gameActive) { agLevel += 1; saveUserArrowLevelProgress(); generateArrowLevel(agLevel); } }
  function showArrowHint() {
    if (!getEffectiveAccess().gameActive) return;
    const occ = buildCurrentOccupancyGrid();
    const hit = agArrows.find(a => a.state === "idle" && isPathClearToEdge(occ, agGridSize, a.cells[0][0], a.cells[0][1], a.dirIdx, a.id));
    if (hit) { agHintArrowId = hit.id; drawArrowPuzzleBoard(); }
  }
  function buildCurrentOccupancyGrid() {
    const occ = Array.from({ length: agGridSize }, () => Array(agGridSize).fill(null));
    agArrows.forEach(a => { if (a.state !== "exiting") a.cells.forEach(([r, c]) => { occ[r][c] = a.id; }); });
    return occ;
  }
  function updateArrowHud() {
    document.getElementById("agLevelNum").innerText = agLevel;
    document.getElementById("agArrowsLeft").innerText = agArrows.filter(a => a.state !== "exiting").length;
    document.getElementById("agDifficultyLabel").innerText = `${agGridSize}×${agGridSize}`;
  }
  function startArrowAnimLoop() {
    if (agAnimLoopRunning) return; agAnimLoopRunning = true;
    const step = () => {
      let active = false, removed = false;
      for (let i = agArrows.length - 1; i >= 0; i--) {
        const a = agArrows[i];
        if (a.state === "exiting") { a.animOffset += 0.6; active = true; if (a.animOffset > agGridSize + 2) { agArrows.splice(i, 1); removed = true; } }
        else if (a.state === "blocked") { a.blockTimer -= 1; active = true; if (a.blockTimer <= 0) a.state = "idle"; }
      }
      if (removed) { updateArrowHud(); if (!agArrows.length) { document.getElementById("agWinTitle").innerText = `Level ${agLevel} Complete!`; document.getElementById("agWinOverlay").classList.add("active"); } }
      drawArrowPuzzleBoard();
      if (active) requestAnimationFrame(step); else agAnimLoopRunning = false;
    };
    requestAnimationFrame(step);
  }
  function initArrowPuzzleGameEvents() {
    const canvas = document.getElementById("arrowPuzzleCanvas");
    canvas.addEventListener("click", e => {
      if (!getEffectiveAccess().gameActive) return alert("Game ke liye active recharge zaruri hai.");
      const rect = canvas.getBoundingClientRect();
      const px = (e.clientX - rect.left) * (canvas.width / rect.width), py = (e.clientY - rect.top) * (canvas.height / rect.height);
      const pad = 28, cell = (canvas.width - pad * 2) / agGridSize;
      const c = Math.floor((px - pad) / cell), r = Math.floor((py - pad) / cell);
      if (r < 0 || r >= agGridSize || c < 0 || c >= agGridSize) return;
      const occ = buildCurrentOccupancyGrid(), id = occ[r][c]; if (!id) return;
      const arrow = agArrows.find(a => a.id === id && a.state !== "exiting"); if (!arrow) return;
      agHintArrowId = null;
      if (isPathClearToEdge(occ, agGridSize, arrow.cells[0][0], arrow.cells[0][1], arrow.dirIdx, arrow.id)) { arrow.state = "exiting"; arrow.animOffset = 0.25; updateArrowHud(); }
      else { arrow.state = "blocked"; arrow.blockTimer = 24; }
      startArrowAnimLoop();
    });
  }
  function drawArrowPuzzleBoard() {
    const canvas = document.getElementById("arrowPuzzleCanvas"); if (!canvas) return;
    const ctx = canvas.getContext("2d"), W = canvas.width, H = canvas.height, pad = 28, cell = (W - pad * 2) / agGridSize;
    ctx.clearRect(0, 0, W, H); ctx.fillStyle = "#fff"; ctx.fillRect(0, 0, W, H);
    agArrows.forEach(a => {
      const d = AG_DIRS[a.dirIdx], [r, c] = a.cells[0];
      const cx = pad + (c + 0.5 + d.dc * a.animOffset) * cell, cy = pad + (r + 0.5 + d.dr * a.animOffset) * cell;
      ctx.fillStyle = a.state === "blocked" ? "#dc2626" : a.state === "exiting" ? "#16a34a" : agHintArrowId === a.id ? "#2563eb" : "#0f172a";
      ctx.beginPath(); ctx.arc(cx, cy, cell * 0.28, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = "#fff"; ctx.font = `900 ${Math.round(cell * 0.34)}px Inter`; ctx.textAlign = "center"; ctx.textBaseline = "middle";
      ctx.fillText(d.dr === -1 ? "↑" : d.dr === 1 ? "↓" : d.dc === -1 ? "←" : "→", cx, cy);
    });
  }

  /* Plans, Data Packs & Payment */
  function ensureDefaultPlansAndPacks() {
    if (!localStorage.getItem("custom_plans_v5")) localStorage.setItem("custom_plans_v5", JSON.stringify(DEFAULT_PLANS));
    if (!localStorage.getItem("custom_datapacks_v5")) localStorage.setItem("custom_datapacks_v5", JSON.stringify(DEFAULT_DATA_PACKS));
    livePlansCache = JSON.parse(localStorage.getItem("custom_plans_v5") || "[]");
    liveDataPacksCache = JSON.parse(localStorage.getItem("custom_datapacks_v5") || "[]");
  }
  function getPlans() { return livePlansCache.length ? livePlansCache : DEFAULT_PLANS; }
  function getDataPacks() { return liveDataPacksCache.length ? liveDataPacksCache : DEFAULT_DATA_PACKS; }
  function switchVipCreatorMode(mode) {
    document.getElementById("vipModePlanBtn").classList.toggle("active", mode === "PLAN");
    document.getElementById("vipModeDpBtn").classList.toggle("active", mode !== "PLAN");
    document.getElementById("vipRegularPlanForm").style.display = mode === "PLAN" ? "block" : "none";
    document.getElementById("vipDataPackForm").style.display = mode !== "PLAN" ? "block" : "none";
  }
  function onPlanNetworkTypeChange() {
    const is5g = document.getElementById("planNetworkInput").value === "5G";
    document.getElementById("plan4gDataFields").style.display = is5g ? "none" : "block";
    document.getElementById("plan5gUnlimitedNote").style.display = is5g ? "block" : "none";
  }
  function switchRechargeCategory(cat) {
    activeRechargeCategory = cat;
    document.getElementById("subTabPlansBtn").classList.toggle("active", cat === "PLAN");
    document.getElementById("subTabDataPacksBtn").classList.toggle("active", cat !== "PLAN");
    document.getElementById("regularPlansWrapper").style.display = cat === "PLAN" ? "block" : "none";
    document.getElementById("dataPacksWrapper").style.display = cat !== "PLAN" ? "block" : "none";
  }
  function benefitText(code) {
    if (code === "CALENDAR_ONLY") return "Calendar Open";
    if (code === "WEATHER_ONLY") return "7-Day Weather Open";
    if (code === "GAME_ONLY") return "Bloxorz + Arrow Games Open";
    if (code === "ALL") return "Calendar + Weather + Games Open";
    if (code === "DATA_ADDON") return "Data Add-on Pack Open";
    return "Calendar + 7-Day Weather Open";
  }

  function renderPlans() {
    const list = document.getElementById("plansList"); list.innerHTML = "";
    const vip = isVipUser();
    getPlans().forEach(p => {
      const is5g = p.networkType === "5G";
      const card = document.createElement("div"); card.className = "plan-card-row";
      card.innerHTML = `<div class="plan-top-strip"><span class="plan-tag-pill">${p.tag || benefitText(p.benefit)}</span><span class="plan-net-badge ${is5g ? "" : "net-4g"}">${is5g ? "TRUE 5G" : "4G"}</span></div><div class="plan-main-line"><div class="plan-price-big">${formatRupeeHtml(p.price)}</div><div class="plan-specs-group"><div class="plan-spec-col"><div class="plan-spec-lbl">Validity</div><div class="plan-spec-val">${p.days} Days</div></div><div class="plan-spec-col"><div class="plan-spec-lbl">Data</div><div class="plan-spec-val">${is5g ? "Unlimited" : p.perDayGb + " GB/Day"}</div></div></div><button class="buy-pill-btn" onclick="onBuyPlanClick('${p.id}','PLAN')">Buy</button></div>${vip ? `<div class="vip-card-controls"><button class="btn-sm btn-edit" onclick="editVipPlan('${p.id}')">Edit</button><button class="btn-sm btn-del" onclick="deleteVipPlan('${p.id}')">Delete</button></div>` : ""}`;
      list.appendChild(card);
    });
  }

  function renderDataPacks() {
    const list = document.getElementById("dataPacksList"); list.innerHTML = "";
    const vip = isVipUser();
    getDataPacks().forEach(dp => {
      const card = document.createElement("div"); card.className = "plan-card-row";
      card.innerHTML = `<div class="plan-top-strip"><span class="plan-tag-pill plan-tag-datapack">${dp.tag || dp.totalGb + " GB"}</span><span class="plan-net-badge net-4g">ADD-ON</span></div><div class="plan-main-line"><div class="plan-price-big">${formatRupeeHtml(dp.price)}</div><div class="plan-specs-group"><div class="plan-spec-col"><div class="plan-spec-lbl">Validity</div><div class="plan-spec-val">${dp.days} Days</div></div><div class="plan-spec-col"><div class="plan-spec-lbl">Data</div><div class="plan-spec-val">${dp.totalGb} GB</div></div></div><button class="buy-pill-btn" onclick="onBuyPlanClick('${dp.id}','DATAPACK')">Buy</button></div>${vip ? `<div class="vip-card-controls"><button class="btn-sm btn-edit" onclick="editVipDataPack('${dp.id}')">Edit</button><button class="btn-sm btn-del" onclick="deleteVipDataPack('${dp.id}')">Delete</button></div>` : ""}`;
      list.appendChild(card);
    });
  }

  async function saveVipPlan() {
    const price = parseInt(document.getElementById("planPriceInput").value, 10), days = parseInt(document.getElementById("planValidityInput").value, 10);
    const benefit = document.getElementById("planBenefitInput").value, networkType = document.getElementById("planNetworkInput").value;
    const totalGb = networkType === "5G" ? 0 : parseFloat(document.getElementById("planTotalGbInput").value || "0");
    const perDayGb = networkType === "5G" ? 0 : parseFloat(document.getElementById("planPerDayGbInput").value || "0");
    const editId = document.getElementById("editPlanId").value;
    if (!price || !days) return alert("Price aur Validity daalein.");
    let plans = [...getPlans()];
    const entry = { id: editId || ("plan_" + Date.now()), kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb, tag: networkType === "5G" ? "5G + UNLIMITED" : `4G ${totalGb} GB` };
    plans = editId ? plans.map(p => p.id === editId ? entry : p) : [...plans, entry];
    livePlansCache = plans; localStorage.setItem("custom_plans_v5", JSON.stringify(plans)); await dbPut("plans", plans);
    resetPlanForm(); renderPlans();
  }
  function editVipPlan(id) { const p = getPlans().find(x => x.id === id); if (!p) return; switchVipCreatorMode("PLAN"); document.getElementById("editPlanId").value = p.id; document.getElementById("planPriceInput").value = p.price; document.getElementById("planValidityInput").value = p.days; document.getElementById("planBenefitInput").value = p.benefit; document.getElementById("planNetworkInput").value = p.networkType || "4G"; onPlanNetworkTypeChange(); document.getElementById("planTotalGbInput").value = p.totalGb || ""; document.getElementById("planPerDayGbInput").value = p.perDayGb || ""; document.getElementById("cancelEditBtn").style.display = "block"; }
  async function deleteVipPlan(id) { const plans = getPlans().filter(x => x.id !== id); livePlansCache = plans; localStorage.setItem("custom_plans_v5", JSON.stringify(plans)); await dbPut("plans", plans); renderPlans(); }
  function resetPlanForm() { document.getElementById("editPlanId").value = ""; document.getElementById("planPriceInput").value = ""; document.getElementById("planValidityInput").value = ""; document.getElementById("cancelEditBtn").style.display = "none"; }

  async function saveVipDataPack() {
    const price = parseInt(document.getElementById("dpPriceInput").value, 10), days = parseInt(document.getElementById("dpValidityInput").value, 10);
    const totalGb = parseFloat(document.getElementById("dpTotalGbInput").value || "1"), perDayGb = parseFloat(document.getElementById("dpPerDayGbInput").value || "1");
    const editId = document.getElementById("editDpId").value;
    if (!price || !days) return alert("Price aur Validity daalein.");
    let packs = [...getDataPacks()];
    const entry = { id: editId || ("dp_" + Date.now()), kind: "DATAPACK", price, days, benefit: "DATA_ADDON", networkType: "4G", totalGb, perDayGb, tag: `DATA PACK • ${totalGb} GB` };
    packs = editId ? packs.map(d => d.id === editId ? entry : d) : [...packs, entry];
    liveDataPacksCache = packs; localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs)); await dbPut("data_packs", packs);
    resetDpForm(); renderDataPacks();
  }
  function editVipDataPack(id) { const d = getDataPacks().find(x => x.id === id); if (!d) return; switchVipCreatorMode("DATAPACK"); document.getElementById("editDpId").value = d.id; document.getElementById("dpPriceInput").value = d.price; document.getElementById("dpValidityInput").value = d.days; document.getElementById("dpTotalGbInput").value = d.totalGb; document.getElementById("dpPerDayGbInput").value = d.perDayGb; document.getElementById("cancelDpEditBtn").style.display = "block"; }
  async function deleteVipDataPack(id) { const packs = getDataPacks().filter(x => x.id !== id); liveDataPacksCache = packs; localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs)); await dbPut("data_packs", packs); renderDataPacks(); }
  function resetDpForm() { document.getElementById("editDpId").value = ""; document.getElementById("dpPriceInput").value = ""; document.getElementById("dpValidityInput").value = ""; document.getElementById("cancelDpEditBtn").style.display = "none"; }

  function createSessionRef() { return `RECH${Date.now().toString().slice(-4)}${Math.floor(10000 + Math.random() * 90000)}`; }

  function openSelectedPlanDetails(plan) {
    const isDp = plan.kind === "DATAPACK", is5g = plan.networkType === "5G";
    document.getElementById("dsTopPhone").innerText = `${currentUserPhone} (${currentUserOwnerName})`;
    document.getElementById("dsPrice").innerHTML = formatRupeeHtml(plan.price);
    document.getElementById("dsBadge").innerText = (plan.tag || benefitText(plan.benefit)).toUpperCase();
    document.getElementById("dsBadge").className = isDp ? "ds-badge is-dp" : "ds-badge";
    document.getElementById("dsNetworkBadge").innerText = isDp ? "DATA PACK" : is5g ? "TRUE 5G" : "4G";
    document.getElementById("dsGridContainer").innerHTML = `
      <div class="ds-cell lbl">Pack validity</div><div class="ds-cell val">${plan.days} Days</div>
      <div class="ds-cell lbl">Total data</div><div class="ds-cell val">${is5g ? "Unlimited" : (plan.totalGb || 0) + " GB"}</div>
      <div class="ds-cell lbl">Benefits</div><div class="ds-cell val">${isDp ? "Data Add-on" : benefitText(plan.benefit)}</div>
      <div class="ds-cell lbl">Receiver / UPI</div><div class="ds-cell val">${PAYEE_NAME} (${UPI_ID})</div>`;
    const payBtn = document.getElementById("dsPayBtn"), warnBox = document.getElementById("noActivePlanDataPackWarning");
    payBtn.innerHTML = `Pay ${formatRupeeHtml(plan.price)}`;
    const blocked = isDp && !hasActiveBasePlanForDataPack();
    warnBox.style.display = blocked ? "block" : "none"; payBtn.disabled = blocked;
    document.getElementById("plansListSection").style.display = "none";
    document.getElementById("planDetailsSheet").classList.add("active");
    document.getElementById("payMethodsBox").classList.remove("active");
  }

  function onBuyPlanClick(planId, kind = "PLAN") {
    const plan = (kind === "DATAPACK" ? getDataPacks() : getPlans()).find(p => p.id === planId);
    if (!plan) return;
    selectedPlan = { ...plan, kind }; activeSessionId = createSessionRef();
    document.getElementById("paymentResultCard").classList.remove("active");
    if (!(kind === "DATAPACK" && !hasActiveBasePlanForDataPack())) savePending4HrOrder(activeSessionId, selectedPlan);
    openSelectedPlanDetails(selectedPlan);
  }
  function backToPlansList() { document.getElementById("planDetailsSheet").classList.remove("active"); document.getElementById("payMethodsBox").classList.remove("active"); document.getElementById("plansListSection").style.display = "block"; }
  function openPayMethodsAfterPayClick() { if (selectedPlan && activeSessionId) document.getElementById("payMethodsBox").classList.add("active"); }

  function buildUpiQuery(refId) {
    const amt = Number(selectedPlan.price).toFixed(2);
    return `pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(PAYEE_NAME)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent("Recharge " + currentUserPhone + " " + refId)}&cu=INR`;
  }
  function openUpiAppDirect(appKey) {
    if (!selectedPlan || !activeSessionId) return;
    const alertBox = document.getElementById("appNotInstalledAlert"); alertBox.style.display = "none";
    if (!/Android|iPhone|iPad|iPod/i.test(navigator.userAgent)) { alertBox.style.display = "block"; return; }
    const q = buildUpiQuery(activeSessionId);
    window.location.href = appKey === "phonepe" ? `phonepe://pay?${q}` : appKey === "paytm" ? `paytmmp://pay?${q}` : appKey === "navi" ? `navi://upi/pay?${q}` : `tez://upi/pay?${q}`;
  }
  function renderSharpScannableQr(upiIntentString) {
    const host = document.getElementById("realQrCodeContainer"); host.innerHTML = "";
    const temp = document.createElement("div"); document.body.appendChild(temp);
    new QRCode(temp, { text: upiIntentString, width: 316, height: 316, correctLevel: QRCode.CorrectLevel.H });
    const c = temp.querySelector("canvas");
    if (c) { const out = document.createElement("canvas"); out.width = 720; out.height = 720; out.getContext("2d").drawImage(c, 0, 0, 720, 720); host.appendChild(out); }
    temp.remove();
  }
  function openFullScreenQr() {
    if (!selectedPlan || !activeSessionId) return;
    selectedProofFile = null;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrPayingFor").innerText = currentUserPhone;
    renderSharpScannableQr(`upi://pay?${buildUpiQuery(activeSessionId)}`);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("verifySsBtn").disabled = true;
    document.getElementById("fullQrModal").classList.add("active");
  }
  function closeFullScreenQr() { document.getElementById("fullQrModal").classList.remove("active"); }
  function shareFullQr() { alert(`Pay ₹${pendingSimPurchase ? pendingSimPurchase.price : selectedPlan.price} to ${PAYEE_NAME} (${UPI_ID})`); }
  function revealScreenshotInsideQr() {
    document.getElementById("qrSsPhoneLabel").innerText = pendingSimPurchase ? `${pendingSimPurchase.phone} (New SIM)` : currentUserPhone;
    document.getElementById("qrSsOrderLabel").innerText = pendingSimPurchase ? pendingSimPurchase.sessionId : activeSessionId;
    document.getElementById("qrScreenshotBox").classList.add("active");
  }
  function triggerCameraCapture() { document.getElementById("ssCameraInput").click(); }
  function triggerGalleryPick() { document.getElementById("ssInput").click(); }
  function onScreenshotChange(e) {
    const file = e.target.files[0]; if (!file) return;
    selectedProofFile = file;
    const prev = document.getElementById("ssPreview"); prev.src = URL.createObjectURL(file); prev.style.display = "block";
    document.getElementById("verifySsBtn").disabled = false;
  }
  function getFileFingerprint(file) {
    return new Promise(resolve => {
      const r = new FileReader();
      r.onload = async ev => {
        const buf = await crypto.subtle.digest("SHA-256", ev.target.result);
        resolve(Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, "0")).join(""));
      };
      r.readAsArrayBuffer(file);
    });
  }

  function showPaymentResultCard(isSuccess, record) {
    lastResultWasSuccess = isSuccess; pendingConfirmationPayload = record;
    const card = document.getElementById("paymentResultCard");
    card.className = `result-card-view active ${isSuccess ? "result-card-success" : "result-card-failed"}`;
    document.getElementById("resMessagePreview").innerHTML = buildExactImageTemplateHtml(record, false);
    document.getElementById("resConfirmBtn").className = `result-btn-confirm ${isSuccess ? "" : "is-failed"}`;
  }
  async function onConfirmResultAction() {
    if (!pendingConfirmationPayload) return;
    const record = pendingConfirmationPayload;
    pushUserMessage(record); await dispatchMessageToSmsApp(record);
    document.getElementById("paymentResultCard").classList.remove("active"); pendingConfirmationPayload = null;
    if (lastResultWasSuccess) switchMainTab("myplan"); else { switchMainTab("recharge"); openFullScreenQr(); }
  }

  async function verifyScreenshotAndUnlock() {
    if (!selectedProofFile) return;
    const isSim = Boolean(pendingSimPurchase);
    const targetPlan = isSim ? { id: "sim_reg", kind: "SIM_REG", price: pendingSimPurchase.price, days: 1, benefit: "BOTH", networkType: "4G", totalGb: 1, perDayGb: 1 } : selectedPlan;
    const report = document.getElementById("ssReport"); report.style.display = "block"; report.innerHTML = "🔍 Verification chal raha hai...";
    const fileHash = await getFileFingerprint(selectedProofFile);
    const ocrRes = await Tesseract.recognize(selectedProofFile, "eng");
    const rawText = ocrRes.data.text || "", low = rawText.toLowerCase();
    const hasPrice = new RegExp(`(?:₹|rs\\.?|inr|\\s|^)${targetPlan.price}(?:\\.00|\\.0)?(?:\\s|$|[^0-9])`, "i").test(rawText);
    const hasSuccess = /(success|successful|completed|paid|done)/i.test(low);
    const hasReceiver = low.includes("7355055313") || low.includes("sumaiyya") || rawText.replace(/\D/g, "").includes(MERCHANT_PHONE);
    const utr = (rawText.match(/\b\d{12}\b/g) || [])[0] || ("TX" + fileHash.slice(0, 10).toUpperCase());

    if (!hasPrice || !hasSuccess || !hasReceiver) {
      report.innerHTML = `<div class="fail">❌ Payment verification fail hua.</div>`;
      if (!isSim) { closeFullScreenQr(); showPaymentResultCard(false, { type: "FAILED", kind: targetPlan.kind, phone: currentUserPhone, price: targetPlan.price, days: targetPlan.days, benefit: targetPlan.benefit, networkType: targetPlan.networkType, totalGb: targetPlan.totalGb, perDayGb: targetPlan.perDayGb, utr: "FAIL" + Date.now().toString().slice(-6), rechargedAt: Date.now() }); }
      return;
    }

    const globalCheck = await checkAndReserveGlobalScreenshot(fileHash, utr);
    if (!globalCheck.ok) { report.innerHTML = `<div class="fail">❌ ${globalCheck.reason}</div>`; return; }
    await commitGlobalScreenshotLock(globalCheck.safeHashKey, utr, isSim ? pendingSimPurchase.phone : currentUserPhone, targetPlan.price);

    if (isSim) {
      const simInfo = pendingSimPurchase, cfg = getEffectiveSimConfig();
      const newRecord = { phone: simInfo.phone, ownerName: simInfo.ownerName, state: simInfo.state, active: true, welcomeClaimed: false, registeredAt: Date.now(), utr };
      const regMap = getLocalRegisteredNumbers(); regMap[simInfo.phone] = newRecord; registeredNumbersCache[simInfo.phone] = newRecord;
      saveLocalRegisteredNumbers(regMap); await dbPut(`registered_numbers/${simInfo.phone}`, newRecord);
      closeFullScreenQr(); document.getElementById("simPayMethodsBox").classList.remove("active");
      document.getElementById("simSuccessSummary").innerHTML = `<b>Owner:</b> ${escapeHtmlText(simInfo.ownerName)}<br/><b>Number:</b> ${simInfo.phone}<br/><b>State:</b> ${escapeHtmlText(simInfo.state)}<br/><b>Bonus:</b> ${escapeHtmlText(formatBonusSummaryText(cfg))}`;
      document.getElementById("simSuccessBox").style.display = "block";
      return;
    }

    localStorage.removeItem(getPending4HrKey()); renderPending4HrBanner(null);
    const now = Date.now(), cur = getUserAccountData();
    if (targetPlan.kind === "DATAPACK") {
      const dpMb = Math.round((targetPlan.totalGb || 1) * MB_PER_GB);
      cur.activeDataPack = { id: targetPlan.id, price: targetPlan.price, days: targetPlan.days, totalGb: targetPlan.totalGb, perDayGb: targetPlan.perDayGb, totalRemainingMb: (cur.activeDataPack?.totalRemainingMb || 0) + dpMb, todayRemainingMb: (cur.activeDataPack?.todayRemainingMb || 0) + dpMb, lastResetDate: getTodayDateKey(), expiresAt: now + targetPlan.days * 24 * 60 * 60 * 1000 };
      saveUserAccountData(cur);
      closeFullScreenQr(); refreshModuleLocks(); renderMyPlanTab();
      showPaymentResultCard(true, { type: "SUCCESS", kind: "DATAPACK", id: targetPlan.id, phone: currentUserPhone, price: targetPlan.price, days: targetPlan.days, benefit: "DATA_ADDON", networkType: "4G", totalGb: targetPlan.totalGb, perDayGb: targetPlan.perDayGb, utr, rechargedAt: now });
      return;
    }

    const expiresAt = now + targetPlan.days * 24 * 60 * 60 * 1000;
    applyBenefitExpiry(cur, targetPlan.benefit, expiresAt);
    const is5g = targetPlan.networkType === "5G";
    cur.basePlanData = { networkType: targetPlan.networkType || "4G", totalGb: targetPlan.totalGb || 0, perDayGb: targetPlan.perDayGb || 0, totalRemainingMb: is5g ? 0 : Math.round((targetPlan.totalGb || 0) * MB_PER_GB), todayRemainingMb: is5g ? 0 : Math.round((targetPlan.perDayGb || 0) * MB_PER_GB), lastResetDate: getTodayDateKey() };
    cur.lastMbTickAt = now;
    const activatedRecord = { type: "SUCCESS", kind: "PLAN", id: targetPlan.id, phone: currentUserPhone, price: targetPlan.price, days: targetPlan.days, benefit: targetPlan.benefit, networkType: targetPlan.networkType || "4G", totalGb: targetPlan.totalGb || 0, perDayGb: targetPlan.perDayGb || 0, utr, rechargedAt: now, expiresAt };
    cur.lastPlan = activatedRecord; cur.activePlanRecord = activatedRecord;
    saveUserAccountData(cur);
    closeFullScreenQr(); refreshModuleLocks(); renderMyPlanTab(); showPaymentResultCard(true, activatedRecord);
  }
</script>
</body>
</html>
















