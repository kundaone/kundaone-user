<!DOCTYPE html>
<html lang="kn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KundaFresh - Customer App</title>
  <script src="https://checkout.razorpay.com/v1/checkout.js"></script>
  <style>
    :root { --primary: #0f766e; --primary-dark: #115e59; --accent: #f97316; --bg: #f8fafc; --card: #ffffff; --text: #0f172a; --muted: #64748b; --border: #e2e8f0; --success: #16a34a; --danger: #dc2626; --blue: #0284c7; --purple: #6d28d9; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 100px; }
    header { background: linear-gradient(135deg, #0f766e 0%, #064e3b 100%); color: white; padding: 13px 16px; position: sticky; top: 0; z-index: 120; box-shadow: 0 4px 14px rgba(15,118,110,0.22); }
    .header-inner { max-width: 660px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .brand h1 { font-size: 1.2rem; font-weight: 800; }
    .brand small { font-size: 0.7rem; opacity: 0.92; display: none; margin-top: 2px; }
    .hdr-btns { display: flex; gap: 6px; flex-shrink: 0; }
    .container { max-width: 660px; margin: 0 auto; padding: 14px; }
    .card { background: var(--card); border-radius: 15px; padding: 14px; margin-bottom: 14px; border: 1px solid var(--border); box-shadow: 0 2px 6px rgba(0,0,0,0.03); }

    /* Pure Image & Video Sliding Ad Player */
    .ad-carousel { position: relative; border-radius: 16px; overflow: hidden; margin-bottom: 14px; box-shadow: 0 6px 18px rgba(15,23,42,0.12); background: #0f172a; height: 156px; }
    .ad-slides { display: flex; height: 100%; transition: transform 0.45s ease; }
    .ad-slide { min-width: 100%; height: 100%; position: relative; overflow: hidden; display: flex; align-items: center; justify-content: center; background: #0f172a; }
    .ad-slide img, .ad-slide video { width: 100%; height: 100%; object-fit: cover; display: block; }
    .ad-badge-corner { position: absolute; top: 8px; left: 8px; background: rgba(15,23,42,0.72); color: #fff; font-size: 0.62rem; font-weight: 800; padding: 2px 7px; border-radius: 6px; letter-spacing: 0.4px; pointer-events: none; }
    .ad-dots { position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%); display: flex; gap: 5px; z-index: 5; }
    .ad-dot { width: 7px; height: 7px; border-radius: 50%; background: rgba(255,255,255,0.45); border: none; cursor: pointer; padding: 0; }
    .ad-dot.active { width: 18px; border-radius: 8px; background: #ffffff; }

    label { font-size: 0.78rem; font-weight: 700; color: var(--primary); display: block; margin-top: 8px; margin-bottom: 4px; }
    label:first-child { margin-top: 0; }
    select, input, textarea { width: 100%; padding: 10px 12px; border: 1.5px solid var(--border); border-radius: 10px; font-size: 0.9rem; background: #fff; outline: none; }
    .cat-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 14px; }
    .cat-btn { background: white; border: 1.5px solid var(--border); border-radius: 12px; padding: 10px 4px; text-align: center; font-size: 0.7rem; font-weight: 700; cursor: pointer; position: relative; }
    .cat-btn.active { border-color: var(--primary); background: #f0fdfa; color: var(--primary); }
    .cat-btn.soon { opacity: 0.72; }
    .badge-soon { position: absolute; top: -6px; right: 4px; background: var(--accent); color: white; font-size: 0.54rem; font-weight: 800; padding: 2px 5px; border-radius: 6px; }
    .cat-btn span.ico { font-size: 1.35rem; display: block; margin-bottom: 2px; }

    .shop-strip { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 4px; margin-bottom: 10px; }
    .shop-chip { padding: 6px 11px; border-radius: 999px; border: 1.5px solid var(--border); background: white; font-size: 0.75rem; font-weight: 800; cursor: pointer; white-space: nowrap; display: inline-flex; align-items: center; gap: 5px; }
    .shop-chip.active { border-color: var(--primary); background: #f0fdfa; color: var(--primary-dark); }
    .shop-closed-banner { padding: 9px 12px; border-radius: 11px; background: #fee2e2; color: #991b1b; border: 1px solid #fca5a5; font-size: 0.82rem; font-weight: 800; margin-bottom: 10px; }

    .prod-card { background: white; border-radius: 15px; padding: 12px; margin-bottom: 12px; border: 1px solid var(--border); display: flex; gap: 12px; align-items: flex-start; }
    .prod-card.oos { opacity: 0.72; background: #fffafa; }
    .prod-img-wrap { width: 82px; height: 82px; border-radius: 12px; overflow: hidden; background: #f1f5f9; border: 1px solid #e2e8f0; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 2rem; }
    .prod-img-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .prod-body { flex: 1; min-width: 0; }
    .prod-body h3 { font-size: 0.98rem; font-weight: 800; }
    .wt-pills { display: flex; gap: 6px; margin-top: 8px; flex-wrap: wrap; }
    .wt-pill { border: 1.5px solid var(--border); background: #fff; color: var(--text); padding: 5px 10px; border-radius: 8px; font-size: 0.76rem; font-weight: 700; cursor: pointer; }
    .wt-pill.active { border-color: var(--primary); background: #ccfbf1; color: var(--primary-dark); }
    .cut-row { display: grid; grid-template-columns: 1fr auto; gap: 8px; align-items: center; margin-top: 8px; }
    .cut-row.no-cut { grid-template-columns: 1fr; }
    .kg-stepper { display: inline-flex; align-items: center; gap: 6px; background: #f0fdfa; border: 1px solid #99f6e4; border-radius: 9px; padding: 3px 6px; width: fit-content; }
    .step-btn { width: 26px; height: 26px; border-radius: 7px; border: none; background: var(--primary); color: white; font-weight: 800; font-size: 0.95rem; cursor: pointer; }
    .step-val { font-size: 0.82rem; font-weight: 800; min-width: 56px; text-align: center; color: var(--primary-dark); }
    .price-bar { display: flex; justify-content: space-between; align-items: center; margin-top: 10px; padding-top: 8px; border-top: 1px dashed #e2e8f0; }
    .price-now { font-size: 1.08rem; font-weight: 900; color: var(--primary); }
    .btn { background: var(--primary); color: white; border: none; padding: 9px 14px; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 0.84rem; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 5px; }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .btn-accent { background: var(--accent); }
    .btn-success { background: var(--success); }
    .btn-danger { background: var(--danger); }
    .btn-blue { background: var(--blue); }
    .btn-purple { background: var(--purple); }
    .btn-sm { padding: 6px 10px; font-size: 0.76rem; }
    .cart-float { position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%); width: 93%; max-width: 630px; background: #0f172a; color: white; padding: 13px 16px; border-radius: 15px; display: none; justify-content: space-between; align-items: center; z-index: 200; box-shadow: 0 10px 25px rgba(0,0,0,0.28); }
    .modal { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.65); z-index: 300; align-items: flex-end; justify-content: center; }
    .modal.open { display: flex; }
    .modal-sheet { background: white; width: 100%; max-width: 660px; border-radius: 22px 22px 0 0; padding: 20px; max-height: 92vh; overflow-y: auto; }
    .bill-table { background: #f8fafc; border: 1px solid var(--border); border-radius: 12px; padding: 12px; margin: 10px 0; font-size: 0.88rem; }
    .bill-line { display: flex; justify-content: space-between; margin: 5px 0; }
    .bill-total { display: flex; justify-content: space-between; border-top: 1.5px solid #cbd5e1; padding-top: 8px; margin-top: 8px; font-size: 1.08rem; font-weight: 900; color: var(--primary-dark); }
    .pay-box { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 6px; }
    .pay-card { border: 1.5px solid var(--border); border-radius: 10px; padding: 9px 10px; display: flex; align-items: center; gap: 7px; font-size: 0.8rem; font-weight: 800; cursor: pointer; background: #fff; }
    .pay-card input { width: auto; margin: 0; }
    .toast { position: fixed; top: 72px; left: 50%; transform: translateX(-50%); background: #0f172a; color: white; padding: 9px 16px; border-radius: 22px; font-size: 0.84rem; font-weight: 700; z-index: 500; display: none; }
    .order-card { border: 1px solid var(--border); border-radius: 12px; padding: 11px; margin-top: 8px; background: #f8fafc; font-size: 0.85rem; }
    .order-note { margin-top: 5px; font-size: 0.78rem; color: #9a3412; background: #ffedd5; padding: 4px 8px; border-radius: 7px; display: inline-block; font-weight: 700; }
    .pill { padding: 2px 8px; border-radius: 12px; font-size: 0.7rem; font-weight: 800; background: #fef3c7; color: #92400e; }
    .pill.closed { background: #fee2e2; color: #991b1b; }
    .pill.open { background: #dcfce7; color: #166534; }
    .service-note-box { background: #fffbeb; border: 1px solid #fde68a; color: #92400e; padding: 8px 10px; border-radius: 10px; font-size: 0.76rem; font-weight: 700; margin-top: 8px; }

    /* Account Page Tabs, Wallet & Refer */
    .acc-tabs { display: flex; gap: 6px; overflow-x: auto; margin: 12px 0; padding-bottom: 4px; }
    .acc-tab { padding: 7px 11px; border-radius: 10px; border: 1px solid var(--border); background: #f1f5f9; font-size: 0.74rem; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .acc-tab.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .wallet-box { background: linear-gradient(135deg, #0f766e 0%, #1e1b4b 100%); color: #fff; border-radius: 16px; padding: 16px; margin-bottom: 12px; }
    .wallet-box small { font-size: 0.72rem; opacity: 0.88; display: block; }
    .wallet-box b { font-size: 1.65rem; font-weight: 900; display: block; margin-top: 4px; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .ref-code-box { background: #f0fdfa; border: 1.5px dashed var(--primary); border-radius: 12px; padding: 12px; text-align: center; margin: 10px 0; }
    .ref-code-box b { font-size: 1.25rem; color: var(--primary-dark); letter-spacing: 1px; display: block; margin-top: 4px; }
    .coupon-header-row { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; margin-top: 8px; margin-bottom: 4px; }
    .coupon-header-row label { margin: 0; }
    .coupon-tags-inline { display: flex; gap: 5px; flex-wrap: wrap; }
    .coupon-code-chip { background: #f0fdfa; border: 1px solid #5eead4; color: #115e59; font-size: 0.72rem; font-weight: 800; padding: 2px 8px; border-radius: 999px; cursor: pointer; }
    .coupon-code-chip:hover { background: #ccfbf1; }
    .coupon-row { display: flex; gap: 8px; margin-top: 4px; }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<header>
  <div class="header-inner">
    <div class="brand">
      <h1>🐟 KundaFresh</h1>
      <small id="headerTimeLine"></small>
    </div>
    <div class="hdr-btns">
      <button type="button" class="btn btn-sm btn-accent" onclick="openModal('adInquiryModal')">📢 Ad ತಂದುಕೊಡಿ</button>
      <button type="button" class="btn btn-sm btn-blue" onclick="openAccountModal('profile')">👤 Menu</button>
    </div>
  </div>
</header>

<div class="container">
  <div class="ad-carousel">
    <div class="ad-slides" id="adSlidesTrack"></div>
    <div class="ad-dots" id="adDotsBox"></div>
  </div>

  <div class="card">
    <label>📍 ನಿಮ್ಮ ಡೆಲಿವರಿ / ಸೇವಾ ಝೋನ್ (Zone)</label>
    <select id="zoneSelect" onchange="selectedShopId=''; renderCatalog();"></select>
    <input type="text" id="searchInput" placeholder="🔍 ಮೀನು, ಚಿಕನ್, ದಿನಸಿ, ಹಣ್ಣು, ಫ್ಯಾನ್/ಟ್ಯಾಪ್ ಸೇವೆ ಹುಡುಕಿ..." oninput="renderCatalog()" style="margin-top:10px;">
  </div>

  <div class="cat-grid" id="catGridBox"></div>

  <div id="shopsBarWrap" style="display:none;">
    <div class="shop-strip" id="shopsStrip"></div>
    <div id="shopStatusNotice"></div>
  </div>

  <h2 id="catHeading" style="font-size:1.05rem; margin-bottom:10px;">ಇವತ್ತಿನ ತಾಜಾ ಮೀನು</h2>
  <div id="catalogList"></div>
</div>

<div class="cart-float" id="cartBar">
  <div>
    <strong id="cartSummaryText">0 Items</strong><br>
    <span id="cartPayText" style="color:#5eead4; font-weight:900; font-size:1rem;">₹0</span>
  </div>
  <button type="button" class="btn btn-accent" onclick="openCartModal()">View Cart & Bill ➔</button>
</div>

<!-- User Account Page Modal -->
<div class="modal" id="accountModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>👤 ನನ್ನ ಖಾತೆ</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeModal('accountModal')">✕</button>
    </div>

    <div class="acc-tabs">
      <button type="button" class="acc-tab active" id="atab-profile" onclick="switchAccountTab('profile')">👤 Profile</button>
      <button type="button" class="acc-tab" id="atab-orders" onclick="switchAccountTab('orders')">📦 Orders</button>
      <button type="button" class="acc-tab" id="atab-earnings" onclick="switchAccountTab('earnings')">💰 Earnings</button>
      <button type="button" class="acc-tab" id="atab-refer" onclick="switchAccountTab('refer')">🎁 Refer & Earn</button>
      <button type="button" class="acc-tab" id="atab-share" onclick="switchAccountTab('share')">📤 Share & Help</button>
    </div>

    <!-- 1. User Profile -->
    <div id="apane-profile">
      <label>ನಿಮ್ಮ ಹೆಸರು *</label>
      <input type="text" id="profName" placeholder="ಉದಾ: ರಮೇಶ್ ಶೆಟ್ಟಿ">
      <label>ಮೊಬೈಲ್ ನಂಬರ್ (10 ಅಂಕಿ) *</label>
      <input type="tel" id="profPhone" maxlength="10" placeholder="9876543210">
      <label>ಖಾಯಂ ವಿಳಾಸ / ಲ್ಯಾಂಡ್‌ಮಾರ್ಕ್ *</label>
      <textarea id="profAddr" rows="2" placeholder="ಉದಾ: ಬಗ್ವಾಡಿ ಜಂಕ್ಷನ್"></textarea>
      <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="saveUserProfile()">💾 Save Profile</button>
    </div>

    <!-- 2. Order History -->
    <div id="apane-orders" style="display:none;">
      <div id="myOrdersHistoryBox"></div>
    </div>

    <!-- 3. Earnings (Ad Commission + Refer Earn) & Withdraw -->
    <div id="apane-earnings" style="display:none;">
      <div class="wallet-box">
        <small>Total Available Earnings (Ad + Refer Commission)</small>
        <b id="walletBalanceDisplay">₹0</b>
        <small id="walletBreakdownSub" style="margin-top:4px;">Ad: ₹0 • Refer: ₹0 • Pending Withdraw: ₹0</small>
      </div>

      <label>Withdraw ಮೊತ್ತ (₹) *</label>
      <input type="number" id="wdAmount" min="1" placeholder="ಉದಾ: 200">

      <label>ಪಾವತಿ ವಿಧಾನ (UPI ಅಥವಾ Bank Account) *</label>
      <select id="wdMethod" onchange="toggleWdFields()">
        <option value="UPI">📱 UPI ID (GPay / PhonePe / Paytm / BHIM)</option>
        <option value="BANK">🏦 Bank Account (Account No + IFSC)</option>
      </select>

      <div id="wdUpiBox">
        <label>ನಿಮ್ಮ UPI ID *</label>
        <input type="text" id="wdUpiId" placeholder="ಉದಾ: ramesh@okicici ಅಥವಾ 9876543210@ybl">
      </div>

      <div id="wdBankBox" style="display:none;">
        <label>ಖಾತೆದಾರರ ಹೆಸರು (Account Holder Name) *</label>
        <input type="text" id="wdAccHolder" placeholder="ಬ್ಯಾಂಕ್ ಪಾಸ್‌ಬುಕ್‌ನಲ್ಲಿರುವ ಹೆಸರು">
        <div class="grid-2">
          <div>
            <label>Bank Account Number *</label>
            <input type="text" id="wdAccNo" placeholder="Account Number">
          </div>
          <div>
            <label>IFSC Code *</label>
            <input type="text" id="wdIfsc" placeholder="ಉದಾ: SBIN0001234">
          </div>
        </div>
      </div>

      <button type="button" class="btn btn-purple" style="width:100%; margin-top:12px;" onclick="submitWithdrawRequest()">💸 Request Withdraw</button>

      <div id="myWithdrawListBox" style="margin-top:12px;"></div>
    </div>

    <!-- 4. Refer & Earn -->
    <div id="apane-refer" style="display:none;">
      <div class="card" style="background:#f0fdfa; border-color:#99f6e4; margin-bottom:10px;">
        <h4 style="font-size:1rem; color:var(--primary-dark);">🎁 ಸ್ನೇಹಿತರನ್ನು ರೆಫರ್ ಮಾಡಿ — ಹಣ ಗಳಿಸಿ!</h4>
        <p style="font-size:0.8rem; color:var(--muted); margin-top:4px;">
          ನಿಮ್ಮ Referral Code ಮೂಲಕ ಸ್ನೇಹಿತರು ಆ್ಯಪ್ ಬಳಸಿದಾಗ ಬರುವ ಕಮಿಷನ್ ಹಣ ನೇರವಾಗಿ ನಿಮ್ಮ <b>Earnings</b> ವ್ಯಾಲೆಟ್‌ಗೆ ಸೇರುತ್ತದೆ.
        </p>
        <div class="ref-code-box">
          <small style="color:var(--muted); font-weight:700;">ನಿಮ್ಮ Referral Code</small>
          <b id="myRefCodeDisplay">KF-USER</b>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button type="button" class="btn btn-sm btn-success" style="flex:1;" onclick="shareReferWhatsApp()">📲 WhatsApp Refer</button>
          <button type="button" class="btn btn-sm btn-blue" style="flex:1;" onclick="copyReferCode()">📋 Copy Code</button>
        </div>
      </div>

      <div class="card" style="margin-bottom:0;">
        <h4 style="font-size:0.9rem;">➕ Referral Bonus Claim / Apply Code</h4>
        <small style="color:var(--muted);">ಸ್ನೇಹಿತರ Referral Code ಬಳಸಿದ್ದರೆ ಅಥವಾ ರೆಫರಲ್ ಬೋನಸ್ ದಾಖಲಿಸಲು ಇಲ್ಲಿ ನಮೂದಿಸಿ:</small>
        <input type="text" id="refClaimCodeInput" placeholder="ಉದಾ: KF-9876" style="margin-top:8px;">
        <button type="button" class="btn btn-sm btn-accent" style="width:100%; margin-top:8px;" onclick="claimReferralBonus()">✨ Add ₹50 Refer Bonus to Earnings</button>
      </div>
    </div>

    <!-- 5. Share App & Help -->
    <div id="apane-share" style="display:none;">
      <div class="card" style="background:#f0fdfa; border-color:#99f6e4; text-align:center; margin-bottom:10px;">
        <h4 style="font-size:1rem; color:var(--primary-dark); margin-bottom:6px;">🐟 KundaFresh ಆ್ಯಪ್ ಶೇರ್ ಮಾಡಿ</h4>
        <p style="font-size:0.82rem; color:var(--muted); margin-bottom:12px;">
          ನಿಮ್ಮ ಸ್ನೇಹಿತರು ಮತ್ತು ಕುಟುಂಬದವರೊಂದಿಗೆ KundaFresh ಲಿಂಕ್ ಹಂಚಿಕೊಳ್ಳಿ!
        </p>
        <div style="display:flex; gap:8px; justify-content:center; flex-wrap:wrap;">
          <button type="button" class="btn btn-success" onclick="shareAppWhatsApp()">📲 Share on WhatsApp</button>
          <button type="button" class="btn btn-blue" onclick="copyAppLink()">📋 Copy App Link</button>
        </div>
      </div>

      <div class="card" style="text-align:center; margin-bottom:0;">
        <h4 style="font-size:0.95rem; margin-bottom:6px;">📞 Help & Support</h4>
        <p style="font-size:0.78rem; color:var(--muted); margin-bottom:10px;">
          ಆರ್ಡರ್, ಸೇವೆ ಅಥವಾ Withdraw ಬಗ್ಗೆ ಸಹಾಯ ಬೇಕಿದ್ದರೆ ಸಂಪರ್ಕಿಸಿ:
        </p>
        <div style="display:flex; gap:8px; justify-content:center; flex-wrap:wrap;">
          <a class="btn btn-sm btn-success" href="https://wa.me/919876543210?text=%F0%9F%90%9F%20KundaFresh%20Support" target="_blank" rel="noopener noreferrer">💬 WhatsApp Help</a>
          <a class="btn btn-sm btn-blue" href="tel:9876543210">📞 Call Support</a>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- Ad Inquiry Modal -->
<div class="modal" id="adInquiryModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>📢 Ad ತಂದುಕೊಡಿ — Commission ಪಡೆಯಿರಿ!</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeModal('adInquiryModal')">✕</button>
    </div>
    <label>ಜಾಹೀರಾತು ತಂದ ನಿಮ್ಮ ಹೆಸರು / ಮೊಬೈಲ್ (Earnings ಗೆ) *</label>
    <input type="text" id="inqRefUser" placeholder="ಉದಾ: ಕಿರಣ್ - 9845012345">
    <label>ಅಂಗಡಿ / ಬ್ಯುಸಿನೆಸ್ ಹೆಸರು *</label>
    <input type="text" id="inqBizName" placeholder="ಉದಾ: ಕುಂದಾಪುರ ಜ್ಯುವೆಲರಿ">
    <label>Ad ವಿವರ / Image ಅಥವಾ Video ಲಿಂಕ್</label>
    <input type="text" id="inqOfferText" placeholder="ಉದಾ: Image/Video Ad - 15 ದಿನ">
    <label>ಬ್ಯುಸಿನೆಸ್ ಸಂಪರ್ಕ ಮೊಬೈಲ್ ನಂಬರ್ *</label>
    <input type="tel" id="inqPhone" maxlength="10" placeholder="9876543210">
    <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="submitAdInquiry()">✅ Submit Ad & Add Commission</button>
  </div>
</div>

<!-- Cart Modal -->
<div class="modal" id="cartModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>🛒 Cart, Price Breakup & Address</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeModal('cartModal')">✕</button>
    </div>
    <div id="cartLines" style="margin-top:10px;"></div>

    <div class="coupon-header-row">
      <label>🎟️ Coupon Code (ಐಚ್ಛಿಕ)</label>
      <div class="coupon-tags-inline" id="availableCouponChips"></div>
    </div>
    <div class="coupon-row">
      <input type="text" id="couponCodeInput" placeholder="Coupon Code ಟೈಪ್ ಮಾಡಿ">
      <button type="button" class="btn btn-sm btn-accent" onclick="applyCouponCode()">Apply</button>
    </div>
    <small id="couponStatusMsg" style="color:var(--success); font-weight:700; display:block; margin-top:4px;"></small>

    <div class="bill-table" id="billBreakup"></div>
    <div id="serviceMaterialNote" class="service-note-box" style="display:none;">
      ℹ️ ಗಮನಿಸಿ: ಇದು ಸೇವಾ ಶುಲ್ಕ (Labour / Service Charge) ಮಾತ್ರ. ವೈರ್, ಟ್ಯಾಪ್, ಪೈಪ್ ಮುಂತಾದ ಸಾಮಗ್ರಿಗಳ (Spare Parts) ಬೆಲೆ ಪ್ರತ್ಯೇಕವಾಗಿರುತ್ತದೆ.
    </div>
    <label>ನಿಮ್ಮ ಹೆಸರು *</label>
    <input type="text" id="cName" placeholder="ಉದಾ: ರಮೇಶ್ ಶೆಟ್ಟಿ">
    <label>ಮೊಬೈಲ್ ನಂಬರ್ (10 ಅಂಕಿ) *</label>
    <input type="tel" id="cPhone" maxlength="10" placeholder="9876543210">
    <label>ವಿಳಾಸ / ಲ್ಯಾಂಡ್‌ಮಾರ್ಕ್ *</label>
    <textarea id="cAddr" rows="2" placeholder="ಉದಾ: ಬಗ್ವಾಡಿ ಜಂಕ್ಷನ್"></textarea>
    <label>ಪಾವತಿ ವಿಧಾನ (Payment Method) *</label>
    <div class="pay-box">
      <label class="pay-card">
        <input type="radio" name="userPayMethod" value="COD" checked>
        💵 Cash on Delivery / Service
      </label>
      <label class="pay-card">
        <input type="radio" name="userPayMethod" value="RAZORPAY">
        💳 Online (Razorpay)
      </label>
    </div>
    <label>ವಿಶೇಷ ಸೂಚನೆ / Note (ಐಚ್ಛಿಕ)</label>
    <input type="text" id="cNote" placeholder="ಉದಾ: ಬೆಳಿಗ್ಗೆ 9 ಗಂಟೆಗೆ ಬನ್ನಿ / ಸಣ್ಣ ಪೀಸ್ ಮಾಡಿ...">
    <div style="display:flex; gap:10px; margin-top:14px;">
      <button type="button" class="btn btn-danger" style="flex:1;" onclick="closeModal('cartModal')">Close</button>
      <button type="button" class="btn btn-success" style="flex:2;" onclick="submitOrder()">✅ Confirm Order</button>
    </div>
  </div>
</div>

<script>
  const RAZORPAY_ACCOUNT_ID = "acc_T2ahvqX7PIBkZU";
  const RAZORPAY_MERCHANT_ID = "T2ahvqX7PIBkZU";
  const RAZORPAY_API_KEY_ID = "rzp_live_U8Q4r9KgFVCz3F";

  const RTDB_BASE = "https://hudkoreels-22c3d-default-rtdb.firebaseio.com/kundafresh_rtdb";
  const ORDERS_KEY = "kundafresh_pro_orders_v1";
  const CATALOG_KEY = "kundafresh_pro_catalog_v2";
  const COUPONS_KEY = "kundafresh_master_coupons_v1";
  const ADS_KEY = "kundafresh_media_ads_v1";
  const AD_INQ_KEY = "kundafresh_ad_inquiries_v1";
  const REFER_EARN_KEY = "kundafresh_refer_earnings_v1";
  const WITHDRAW_KEY = "kundafresh_withdraw_requests_v1";
  const PROFILE_KEY = "kundafresh_user_profile_v1";
  const CONFIG_KEY = "kundafresh_master_config_v1";
  const ZONES_KEY = "kundafresh_master_zones_v1";
  const SHOPS_KEY = "kundafresh_master_shops_v1";
  const SHOP_STATUS_KEY = "kundafresh_shop_status_v1";
  const CATS_KEY = "kundafresh_master_cats_v1";

  const DEFAULT_COUPONS = [
    { id: "cpn_fresh25", code: "FRESH25", type: "flat", value: 25, minOrder: 0, active: true },
    { id: "cpn_first50", code: "FIRST50", type: "flat", value: 50, minOrder: 0, active: true }
  ];

  const DEFAULT_ZONES = ["Bagvadi - Hemmadi - Noojadi - Haklady", "Kundapura - Koteshwara - Tekkatte"];
  const DEFAULT_SHOPS = [
    { shopId: "SHOP_FISH_Z1", name: "Fresh Fish - Zone 1", cat: "fish", zone: "Bagvadi - Hemmadi - Noojadi - Haklady" },
    { shopId: "SHOP_CHICKEN_Z1", name: "Chicken - Zone 1", cat: "chicken", zone: "Bagvadi - Hemmadi - Noojadi - Haklady" },
    { shopId: "SHOP_FISH_Z2", name: "Fresh Fish - Zone 2", cat: "fish", zone: "Kundapura - Koteshwara - Tekkatte" },
    { shopId: "SHOP_CHICKEN_Z2", name: "Chicken - Zone 2", cat: "chicken", zone: "Kundapura - Koteshwara - Tekkatte" }
  ];

  const DEFAULT_CATS = [
    { key: "fish", icon: "🐟", label: "Fresh Fish", live: true },
    { key: "chicken", icon: "🍗", label: "Chicken", live: true },
    { key: "grocery", icon: "🛒", label: "Grocery", live: true },
    { key: "fruits", icon: "🍎", label: "Fruits", live: true },
    { key: "masala", icon: "🌶️", label: "Masala", live: true },
    { key: "dairy", icon: "🥛", label: "Dairy Products", live: true },
    { key: "home_products", icon: "🫙", label: "Home Products", live: true },
    { key: "electric", icon: "⚡", label: "Electric Work", live: true },
    { key: "plumbing", icon: "🚰", label: "Plumbing Work", live: true },
    { key: "climber", icon: "🌴", label: "Tree Climber", live: true },
    { key: "grass_cutting", icon: "🌿", label: "Grass Cutting", live: true },
    { key: "bus", icon: "🚌", label: "Bus Info", live: true }
  ];

  const DEFAULT_MEDIA_ADS = [
    { id: "m_ad_1", type: "image", src: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=900&q=80", fee: 1000, durationSec: 4, active: true },
    { id: "m_ad_2", type: "video", src: "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4", fee: 2000, durationSec: 6, active: true }
  ];

  const DEFAULT_CATALOG = [
    { id: "z1_f1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "SHOP_FISH_Z1", cat: "fish", name: "ಬಂಗುಡೆ (Bangude)", pricePer500g: 120, inStock: true, img: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=300&q=75" },
    { id: "z1_f2", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "SHOP_FISH_Z1", cat: "fish", name: "ಅಂಜಲ್ (Anjal / Seer)", pricePer500g: 480, inStock: true, img: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=300&q=75" },
    { id: "z1_c1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "SHOP_CHICKEN_Z1", cat: "chicken", name: "ಬ್ರಾಯ್ಲರ್ ಚಿಕನ್ (Broiler)", pricePer500g: 115, inStock: true, img: "https://images.unsplash.com/photo-1604503468506-a8da13d82571?auto=format&fit=crop&w=300&q=75" },
    { id: "z2_f1", zone: "Kundapura - Koteshwara - Tekkatte", shopId: "SHOP_FISH_Z2", cat: "fish", name: "ಬಂಗುಡೆ (Bangude)", pricePer500g: 125, inStock: true, img: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=300&q=75" },
    { id: "z2_c1", zone: "Kundapura - Koteshwara - Tekkatte", shopId: "SHOP_CHICKEN_Z2", cat: "chicken", name: "ನಾಟಿ ಚಿಕನ್ (Country Chicken)", pricePer500g: 220, inStock: true, img: "https://images.unsplash.com/photo-1587593810167-a84920ea0781?auto=format&fit=crop&w=300&q=75" }
  ];

  const WEIGHT_CATS = ["fish", "chicken", "grocery", "fruits", "masala"];
  const PACKET_CATS = ["dairy", "home_products"];
  const SERVICE_CATS = ["electric", "plumbing", "climber", "grass_cutting"];

  function normalizeCatsList(rawCats) {
    const arr = Array.isArray(rawCats) ? rawCats.filter(Boolean) : [];
    const expanded = [];
    arr.forEach(c => {
      if (c.key === "electric_plumb" || /electric\s*\/\s*plumb/i.test(c.label || "")) {
        if (!expanded.some(x => x.key === "electric")) {
          expanded.push({ key: "electric", icon: "⚡", label: "Electric Work", live: c.live !== false });
        }
        if (!expanded.some(x => x.key === "plumbing")) {
          expanded.push({ key: "plumbing", icon: "🚰", label: "Plumbing Work", live: c.live !== false });
        }
      } else {
        expanded.push({ ...c });
      }
    });
    DEFAULT_CATS.forEach(dc => {
      if (!expanded.some(x => x.key === dc.key)) {
        expanded.push({ ...dc });
      }
    });
    return expanded;
  }

  function inferItemCategory(item) {
    const rawCat = String(item?.cat || "").toLowerCase();
    const nm = String(item?.name || "").toLowerCase();
    if (rawCat === "electric" || rawCat === "plumbing" || rawCat === "climber" || rawCat === "grass_cutting") {
      if (rawCat === "electric" && /(tap|basin|sink|flush|pipe|plumb|tank\s*clean)/i.test(nm)) {
        return "plumbing";
      }
      return rawCat;
    }
    if (rawCat === "electric_plumb") {
      return /(tap|basin|sink|flush|pipe|plumb|tank\s*clean)/i.test(nm) ? "plumbing" : "electric";
    }
    return rawCat || "fish";
  }

  function getBillingType(cat) {
    if (WEIGHT_CATS.includes(cat)) return "weight";
    if (PACKET_CATS.includes(cat)) return "packet";
    if (SERVICE_CATS.includes(cat)) return "service";
    return "packet";
  }

  function isServiceCat(cat) {
    return SERVICE_CATS.includes(cat);
  }

  function formatQtyUnit(cat, qtyOrGrams) {
    if (WEIGHT_CATS.includes(cat)) {
      const g = Number(qtyOrGrams) || 500;
      return g >= 1000 ? `${(g / 1000).toFixed(g % 1000 === 0 ? 0 : 1)} kg` : `${g}g`;
    }
    const q = Math.max(1, Number(qtyOrGrams) || 1);
    if (cat === "climber") return `${q} ಮರ`;
    if (cat === "grass_cutting") return `${q} Hr`;
    if (PACKET_CATS.includes(cat)) return `${q} Packet`;
    return `${q} Service`;
  }

  function getRateSuffix(cat) {
    if (WEIGHT_CATS.includes(cat)) return "500g ಬೆಲೆ";
    if (cat === "climber") return "1 ಮರಕ್ಕೆ ದರ";
    if (cat === "grass_cutting") return "1 ಗಂಟೆಗೆ (Per Hr) ದರ";
    if (PACKET_CATS.includes(cat)) return "1 Packet ಬೆಲೆ";
    return "ಸೇವಾ ದರ (Per Service)";
  }

  function getCutOptions(cat) {
    if (cat === "fish") return ["Whole Fish", "Curry Cut"];
    if (cat === "chicken") return ["Small Pieces", "Medium Pieces"];
    return [];
  }

  let adIndex = 0;
  let adTimer = null;
  let currentCat = "fish";
  let selectedShopId = "";
  let draftState = {};
  let cart = [];
  let appliedDiscount = 0;
  let appliedCouponCode = "";

  function getUserProfile() {
    try { return JSON.parse(localStorage.getItem(PROFILE_KEY) || "{}"); } catch (e) { return {}; }
  }

  function getMyReferralCode() {
    const p = getUserProfile();
    const digits = String(p.phone || "").replace(/\D/g, "");
    if (digits.length >= 4) return "KF-" + digits.slice(-4);
    const cleanName = String(p.name || "USER").replace(/[^a-zA-Z0-9]/g, "").toUpperCase().slice(0, 5);
    return "KF-" + (cleanName || "USER");
  }

  function loadProfileIntoInputs() {
    const p = getUserProfile();
    if (document.getElementById("profName")) document.getElementById("profName").value = p.name || "";
    if (document.getElementById("profPhone")) document.getElementById("profPhone").value = p.phone || "";
    if (document.getElementById("profAddr")) document.getElementById("profAddr").value = p.addr || "";
    if (document.getElementById("myRefCodeDisplay")) document.getElementById("myRefCodeDisplay").textContent = getMyReferralCode();
  }

  function saveUserProfile() {
    const name = (document.getElementById("profName").value || "").trim();
    const phone = (document.getElementById("profPhone").value || "").trim();
    const addr = (document.getElementById("profAddr").value || "").trim();
    if (!name || !/^[6-9][0-9]{9}$/.test(phone) || !addr) {
      toast("ಹೆಸರು, 10 ಅಂಕಿಯ ಫೋನ್ ಮತ್ತು ವಿಳಾಸ ನಮೂದಿಸಿ.");
      return;
    }
    localStorage.setItem(PROFILE_KEY, JSON.stringify({ name, phone, addr }));
    loadProfileIntoInputs();
    toast("Profile ಸೇವ್ ಆಗಿದೆ!");
  }

  function openAccountModal(tabName = "profile") {
    loadProfileIntoInputs();
    switchAccountTab(tabName);
    openModal("accountModal");
  }

  function switchAccountTab(tabName) {
    ["profile", "orders", "earnings", "refer", "share"].forEach(t => {
      document.getElementById("apane-" + t).style.display = t === tabName ? "block" : "none";
      document.getElementById("atab-" + t).classList.toggle("active", t === tabName);
    });
    if (tabName === "orders") renderOrderHistoryModal();
    if (tabName === "earnings") renderEarningsAndWithdraws();
    if (tabName === "refer") loadProfileIntoInputs();
  }

  function getAdInquiries() {
    try { const a = JSON.parse(localStorage.getItem(AD_INQ_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function getReferEarningsList() {
    try { const a = JSON.parse(localStorage.getItem(REFER_EARN_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function getWithdrawRequests() {
    try { const a = JSON.parse(localStorage.getItem(WITHDRAW_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function isSameUser(recordPhone, recordNameOrRef) {
    const prof = getUserProfile();
    const myPhone = String(prof.phone || "").replace(/\D/g, "");
    const myName = String(prof.name || "").trim().toLowerCase();
    const pDigits = String(recordPhone || "").replace(/\D/g, "");
    const sText = String(recordNameOrRef || "").toLowerCase();
    return (myPhone && ((pDigits && pDigits === myPhone) || sText.includes(myPhone))) ||
           (myName && sText.includes(myName));
  }

  function getAdCommissionEarned() {
    return getAdInquiries().reduce((sum, q) => {
      if (!q || !isSameUser(q.phone, q.refUser)) return sum;
      const comm = Number(q.commissionAmount) > 0 ? Number(q.commissionAmount) : 200;
      return sum + comm;
    }, 0);
  }

  function getReferCommissionEarned() {
    return getReferEarningsList().reduce((sum, r) => {
      if (!r || !isSameUser(r.userPhone, r.userName)) return sum;
      return sum + Math.max(0, Number(r.amount) || 0);
    }, 0);
  }

  function getUserWithdrawTotals() {
    let pending = 0;
    let paid = 0;
    getWithdrawRequests().forEach(w => {
      if (!w || w.status === "Rejected" || !isSameUser(w.userPhone, w.userName)) return;
      const amt = Math.max(0, Number(w.amount) || 0);
      if (w.status === "Paid") paid += amt;
      else pending += amt;
    });
    return { pending, paid };
  }

  function renderEarningsAndWithdraws() {
    const adEarned = getAdCommissionEarned();
    const referEarned = getReferCommissionEarned();
    const totalEarned = adEarned + referEarned;
    const { pending, paid } = getUserWithdrawTotals();
    const available = Math.max(0, totalEarned - pending - paid);

    document.getElementById("walletBalanceDisplay").textContent = "₹" + available;
    document.getElementById("walletBreakdownSub").textContent = `Ad: ₹${adEarned} • Refer: ₹${referEarned} • Pending: ₹${pending}`;

    const mineList = getWithdrawRequests().filter(w => w && isSameUser(w.userPhone, w.userName));
    const box = document.getElementById("myWithdrawListBox");
    if (!mineList.length) {
      box.innerHTML = "<small style='color:var(--muted);'>ಇನ್ನೂ ಯಾವುದೇ Withdraw ವಿನಂತಿ ಇಲ್ಲ.</small>";
    } else {
      box.innerHTML = mineList.map(w => {
        const st = w.status || "Pending";
        const cls = st === "Paid" ? "open" : st === "Rejected" ? "closed" : "";
        return `
          <div class="order-card">
            <div style="display:flex; justify-content:space-between;">
              <b>₹${Number(w.amount || 0)} • ${esc(w.method || "UPI")}</b>
              <span class="pill ${cls}">${esc(st)}</span>
            </div>
            <small style="color:var(--muted); display:block; margin-top:3px;">
              ${esc(w.destSummary || "")} • ${esc(w.createdAt || "")}
            </small>
          </div>
        `;
      }).join("");
    }
  }

  function toggleWdFields() {
    const m = document.getElementById("wdMethod").value;
    document.getElementById("wdUpiBox").style.display = m === "UPI" ? "block" : "none";
    document.getElementById("wdBankBox").style.display = m === "BANK" ? "block" : "none";
  }

  async function submitWithdrawRequest() {
    const prof = getUserProfile();
    const amt = Math.round(Number(document.getElementById("wdAmount").value || 0));
    const method = document.getElementById("wdMethod").value;

    const totalEarned = getAdCommissionEarned() + getReferCommissionEarned();
    const { pending, paid } = getUserWithdrawTotals();
    const available = Math.max(0, totalEarned - pending - paid);

    if (amt <= 0) { toast("ಸರಿಯಾದ Withdraw ಮೊತ್ತ (₹) ಹಾಕಿ."); return; }
    if (amt > available) { toast(`ನಿಮ್ಮಲ್ಲಿ ಲಭ್ಯವಿರುವ ಹಣ ₹${available} ಮಾತ್ರ.`); return; }

    let destSummary = "";
    let details = {};

    if (method === "UPI") {
      const upiId = (document.getElementById("wdUpiId").value || "").trim();
      if (!upiId || !upiId.includes("@")) { toast("ಸರಿಯಾದ UPI ID ನಮೂದಿಸಿ (ಉದಾ: name@okicici)."); return; }
      destSummary = `UPI: ${upiId}`;
      details = { upiId };
    } else {
      const holder = (document.getElementById("wdAccHolder").value || "").trim();
      const accNo = (document.getElementById("wdAccNo").value || "").trim();
      const ifsc = (document.getElementById("wdIfsc").value || "").trim().toUpperCase();
      if (!holder || !accNo || !ifsc) { toast("ಖಾತೆದಾರರ ಹೆಸರು, Account No ಮತ್ತು IFSC ಹಾಕಿ."); return; }
      destSummary = `Bank: ${holder} (${accNo} / ${ifsc})`;
      details = { holder, accNo, ifsc };
    }

    const wList = getWithdrawRequests();
    const reqObj = {
      id: "WD-" + Math.floor(1000 + Math.random() * 9000),
      userName: prof.name || "User",
      userPhone: prof.phone || "",
      amount: amt,
      method,
      destSummary,
      details,
      status: "Pending",
      createdAt: new Date().toLocaleString()
    };

    wList.unshift(reqObj);
    localStorage.setItem(WITHDRAW_KEY, JSON.stringify(wList));
    await rtdbPut("withdraw_requests", wList);

    document.getElementById("wdAmount").value = "";
    renderEarningsAndWithdraws();
    toast(`₹${amt} Withdraw ವಿನಂತಿ ಸಲ್ಲಿಕೆಯಾಗಿದೆ!`);
  }

  function shareReferWhatsApp() {
    const code = getMyReferralCode();
    const url = window.location.href;
    const text = encodeURIComponent(`🎁 KundaFresh ಆ್ಯಪ್ ಬಳಸಿ! ನನ್ನ Referral Code: ${code}\nಲಿಂಕ್: ${url}`);
    window.open(`https://wa.me/?text=${text}`, "_blank", "noopener,noreferrer");
  }

  function copyReferCode() {
    const code = getMyReferralCode();
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(code).then(() => toast(`Referral Code ${code} Copy ಆಗಿದೆ!`)).catch(() => toast(code));
    } else {
      toast(code);
    }
  }

  async function claimReferralBonus() {
    const code = (document.getElementById("refClaimCodeInput").value || "").trim().toUpperCase();
    if (!code) { toast("Referral Code ನಮೂದಿಸಿ."); return; }
    const prof = getUserProfile();
    const list = getReferEarningsList();
    const bonus = 50;
    list.unshift({
      id: "REF-" + Math.floor(1000 + Math.random() * 9000),
      userName: prof.name || "User",
      userPhone: prof.phone || "",
      code,
      amount: bonus,
      createdAt: new Date().toLocaleString()
    });
    localStorage.setItem(REFER_EARN_KEY, JSON.stringify(list));
    await rtdbPut("refer_earnings", list);
    document.getElementById("refClaimCodeInput").value = "";
    toast(`₹${bonus} Refer Bonus ನಿಮ್ಮ Earnings ಗೆ ಸೇರಿದೆ!`);
  }

  function shareAppWhatsApp() {
    const url = window.location.href;
    const text = encodeURIComponent(`🐟 KundaFresh — ತಾಜಾ ಮೀನು, ಚಿಕನ್, ದಿನಸಿ, ಹಣ್ಣು ಮತ್ತು ಸ್ಥಳೀಯ ಸೇವೆಗಳ ಆ್ಯಪ್: ${url}`);
    window.open(`https://wa.me/?text=${text}`, "_blank", "noopener,noreferrer");
  }

  function copyAppLink() {
    const url = window.location.href;
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(url).then(() => toast("ಆ್ಯಪ್ ಲಿಂಕ್ Copy ಆಗಿದೆ!")).catch(() => toast(url));
    } else {
      toast(url);
    }
  }

  async function rtdbPut(path, val) {
    try {
      await fetch(`${RTDB_BASE}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(val)
      });
    } catch (e) {}
  }

  async function rtdbGet(path) {
    try {
      const res = await fetch(`${RTDB_BASE}/${path}.json`);
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  async function pullCloudData() {
    const [cloudOrders, cloudCatalog, cloudCoupons, cloudAds, cloudInq, cloudRef, cloudWd, cloudConfig, cloudZones, cloudShops, cloudShopStatus, cloudCats] = await Promise.all([
      rtdbGet("orders"),
      rtdbGet("catalog"),
      rtdbGet("coupons"),
      rtdbGet("ads"),
      rtdbGet("ad_inquiries"),
      rtdbGet("refer_earnings"),
      rtdbGet("withdraw_requests"),
      rtdbGet("config"),
      rtdbGet("zones"),
      rtdbGet("shops"),
      rtdbGet("shop_status"),
      rtdbGet("cats")
    ]);
    if (Array.isArray(cloudOrders)) localStorage.setItem(ORDERS_KEY, JSON.stringify(cloudOrders));
    if (Array.isArray(cloudCatalog) && cloudCatalog.length) localStorage.setItem(CATALOG_KEY, JSON.stringify(cloudCatalog));
    if (Array.isArray(cloudCoupons)) localStorage.setItem(COUPONS_KEY, JSON.stringify(cloudCoupons));
    if (Array.isArray(cloudAds)) localStorage.setItem(ADS_KEY, JSON.stringify(cloudAds));
    if (Array.isArray(cloudInq)) localStorage.setItem(AD_INQ_KEY, JSON.stringify(cloudInq));
    if (Array.isArray(cloudRef)) localStorage.setItem(REFER_EARN_KEY, JSON.stringify(cloudRef));
    if (Array.isArray(cloudWd)) localStorage.setItem(WITHDRAW_KEY, JSON.stringify(cloudWd));
    if (cloudConfig && typeof cloudConfig === "object") localStorage.setItem(CONFIG_KEY, JSON.stringify(cloudConfig));
    if (Array.isArray(cloudZones) && cloudZones.length) localStorage.setItem(ZONES_KEY, JSON.stringify(cloudZones));
    if (Array.isArray(cloudShops) && cloudShops.length) localStorage.setItem(SHOPS_KEY, JSON.stringify(cloudShops));
    if (cloudShopStatus && typeof cloudShopStatus === "object") localStorage.setItem(SHOP_STATUS_KEY, JSON.stringify(cloudShopStatus));
    if (Array.isArray(cloudCats) && cloudCats.length) {
      localStorage.setItem(CATS_KEY, JSON.stringify(normalizeCatsList(cloudCats)));
    }

    syncZoneDropdown();
    renderCategories();
    renderHeaderTimeLine();
    renderSlidingAds();
    renderCatalog();
    if (document.getElementById("accountModal").classList.contains("open")) {
      renderOrderHistoryModal();
      renderEarningsAndWithdraws();
    }
    if (document.getElementById("cartModal").classList.contains("open") && cart.length) {
      renderAvailableCouponChips();
      if (appliedCouponCode) {
        revalidateAppliedCoupon(false);
      }
      renderCartModal();
      syncCartBar();
    }
  }

  function getCats() {
    const raw = localStorage.getItem(CATS_KEY);
    if (!raw) {
      const norm = normalizeCatsList(DEFAULT_CATS);
      localStorage.setItem(CATS_KEY, JSON.stringify(norm));
      return norm;
    }
    try {
      const norm = normalizeCatsList(JSON.parse(raw));
      return norm.length ? norm : normalizeCatsList(DEFAULT_CATS);
    } catch (e) { return normalizeCatsList(DEFAULT_CATS); }
  }

  function renderCategories() {
    const cats = getCats();
    const box = document.getElementById("catGridBox");
    if (!box) return;
    box.innerHTML = cats.map(c => {
      const isLive = c.live !== false;
      const isActive = currentCat === c.key;
      return `
        <div class="cat-btn ${isActive ? "active" : ""} ${!isLive ? "soon" : ""}" onclick="onSelectCategory('${escAttr(c.key)}', ${isLive}, '${escAttr(c.label)}')">
          ${!isLive ? '<span class="badge-soon">SOON</span>' : ''}
          <span class="ico">${esc(c.icon || "📦")}</span>${esc(c.label)}
        </div>
      `;
    }).join("");
  }

  function onSelectCategory(key, isLive, label) {
    if (key === "bus") {
      toast("🚌 ಕುಂದಾಪುರ - ವಂಡ್ಸೆ - ಕೊಲ್ಲೂರು ಬಸ್: 07:15, 08:30, 09:45");
      return;
    }
    if (!isLive) {
      toast(`${label} ಸೇವೆ ಶೀಘ್ರದಲ್ಲೇ ಆರಂಭವಾಗಲಿದೆ!`);
      return;
    }
    currentCat = key;
    selectedShopId = "";
    renderCategories();
    const titles = {
      fish: "ಇವತ್ತಿನ ತಾಜಾ ಮೀನು",
      chicken: "ಇವತ್ತಿನ ಚಿಕನ್",
      grocery: "ದಿನಸಿ (Grocery)",
      fruits: "ತಾಜಾ ಹಣ್ಣುಗಳು (Fruits)",
      masala: "ಮಸಾಲಾ ಪದಾರ್ಥಗಳು (Masala)",
      dairy: "ಹಾಲು & ಡೈರಿ ಉತ್ಪನ್ನಗಳು (Dairy)",
      home_products: "ಮನೆ ಉತ್ಪನ್ನಗಳು — ಉಪ್ಪಿನಕಾಯಿ, ಹಪ್ಪಳ (Home Products)",
      electric: "⚡ Electric Work — ಸೇವೆಗಳ ಪಟ್ಟಿ ಮತ್ತು ದರ",
      plumbing: "🚰 Plumbing Work — ಸೇವೆಗಳ ಪಟ್ಟಿ ಮತ್ತು ದರ",
      climber: "🌴 Tree Climber — ಮರ ಹತ್ತುವ ಸೇವೆ",
      grass_cutting: "🌿 Grass Cutting — ಹುಲ್ಲು ಕತ್ತರಿಸುವ ಸೇವೆ"
    };
    document.getElementById("catHeading").textContent = titles[key] || label;
    renderCatalog();
  }

  function getZones() {
    const raw = localStorage.getItem(ZONES_KEY);
    if (!raw) { localStorage.setItem(ZONES_KEY, JSON.stringify(DEFAULT_ZONES)); return [...DEFAULT_ZONES]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) && a.length ? a : [...DEFAULT_ZONES]; } catch (e) { return [...DEFAULT_ZONES]; }
  }

  function syncZoneDropdown() {
    const sel = document.getElementById("zoneSelect");
    const prev = sel.value;
    const zones = getZones();
    sel.innerHTML = zones.map(z => `<option value="${escAttr(z)}">${esc(z)}</option>`).join("");
    if (prev && [...sel.options].some(op => op.value === prev)) {
      sel.value = prev;
    }
  }

  function getShops() {
    const raw = localStorage.getItem(SHOPS_KEY);
    if (!raw) { localStorage.setItem(SHOPS_KEY, JSON.stringify(DEFAULT_SHOPS)); return [...DEFAULT_SHOPS]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) && a.length ? a : [...DEFAULT_SHOPS]; } catch (e) { return [...DEFAULT_SHOPS]; }
  }

  function getShopStatusMap() {
    try { return JSON.parse(localStorage.getItem(SHOP_STATUS_KEY) || "{}"); } catch (e) { return {}; }
  }

  function isShopOpen(shopId) {
    if (!shopId) return true;
    const map = getShopStatusMap();
    return map[shopId] === undefined ? true : Boolean(map[shopId]);
  }

  function toast(msg) {
    const el = document.getElementById("toast");
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(window._t);
    window._t = setTimeout(() => { el.style.display = "none"; }, 2200);
  }
  function openModal(id) { document.getElementById(id).classList.add("open"); }
  function closeModal(id) { document.getElementById(id).classList.remove("open"); }

  function getConfig() {
    try { return JSON.parse(localStorage.getItem(CONFIG_KEY) || "{}"); } catch (e) { return {}; }
  }

  function getCouponsList() {
    const raw = localStorage.getItem(COUPONS_KEY);
    if (!raw) return [...DEFAULT_COUPONS];
    try {
      const a = JSON.parse(raw);
      return Array.isArray(a) ? a.filter(Boolean) : [...DEFAULT_COUPONS];
    } catch (e) { return [...DEFAULT_COUPONS]; }
  }

  function fillCouponCode(code) {
    const inp = document.getElementById("couponCodeInput");
    if (!inp) return;
    inp.value = String(code || "").toUpperCase();
    inp.focus();
  }

  function renderAvailableCouponChips() {
    const box = document.getElementById("availableCouponChips");
    if (!box) return;
    const activeCoupons = getCouponsList().filter(c => c && c.active !== false && c.code);
    if (!activeCoupons.length) {
      box.innerHTML = "";
      return;
    }
    box.innerHTML = activeCoupons.map(c => {
      const code = String(c.code || "").toUpperCase();
      return `<button type="button" class="coupon-code-chip" onclick="fillCouponCode('${escAttr(code)}')">${esc(code)}</button>`;
    }).join("");
  }

  function renderHeaderTimeLine() {
    const cfg = getConfig();
    const line = (cfg.headerTagline || "").trim();
    const el = document.getElementById("headerTimeLine");
    el.textContent = line;
    el.style.display = line ? "block" : "none";
  }

  function getActiveAds() {
    const raw = localStorage.getItem(ADS_KEY);
    if (!raw) { localStorage.setItem(ADS_KEY, JSON.stringify(DEFAULT_MEDIA_ADS)); return DEFAULT_MEDIA_ADS.filter(a => a.active); }
    try { const a = JSON.parse(raw); return Array.isArray(a) ? a.filter(x => x.active !== false) : DEFAULT_MEDIA_ADS; } catch (e) { return DEFAULT_MEDIA_ADS; }
  }

  function playActiveVideoIfAny(ads, idx) {
    const track = document.getElementById("adSlidesTrack");
    const vids = track.querySelectorAll("video");
    vids.forEach(v => { v.pause(); v.currentTime = 0; });
    const current = ads[idx];
    if (current && current.type === "video" && vids[idx]) {
      vids[idx].play().catch(() => {});
    }
  }

  function scheduleNextSlide(ads) {
    clearTimeout(adTimer);
    if (ads.length <= 1) return;
    const sec = Math.min(60, Math.max(2, Number(ads[adIndex]?.durationSec || 4)));
    adTimer = setTimeout(() => {
      adIndex = (adIndex + 1) % ads.length;
      renderSlidingAds();
    }, sec * 1000);
  }

  function renderSlidingAds() {
    const ads = getActiveAds();
    const track = document.getElementById("adSlidesTrack");
    const dots = document.getElementById("adDotsBox");
    if (!ads.length) { track.innerHTML = ""; dots.innerHTML = ""; return; }
    if (adIndex >= ads.length) adIndex = 0;

    track.innerHTML = ads.map(ad => {
      const mediaTag = ad.type === "video"
        ? `<video src="${escAttr(ad.src)}" autoplay muted loop playsinline></video>`
        : `<img src="${escAttr(ad.src)}" alt="Ad">`;
      return `
        <div class="ad-slide">
          ${mediaTag}
          <span class="ad-badge-corner">${ad.type === "video" ? "VIDEO AD" : "AD"}</span>
        </div>
      `;
    }).join("");

    dots.innerHTML = ads.map((_, idx) => `<button type="button" class="ad-dot ${idx === adIndex ? "active" : ""}" onclick="goToAd(${idx})"></button>`).join("");
    track.style.transform = `translateX(-${adIndex * 100}%)`;
    playActiveVideoIfAny(ads, adIndex);
    scheduleNextSlide(ads);
  }

  function goToAd(idx) {
    adIndex = idx;
    renderSlidingAds();
  }

  async function submitAdInquiry() {
    const refUser = (document.getElementById("inqRefUser").value || "").trim();
    const biz = (document.getElementById("inqBizName").value || "").trim();
    const offer = (document.getElementById("inqOfferText").value || "").trim();
    const phone = (document.getElementById("inqPhone").value || "").trim();
    if (!refUser || !biz || !/^[6-9][0-9]{9}$/.test(phone)) {
      toast("ನಿಮ್ಮ ಹೆಸರು/ಫೋನ್, ಬ್ಯುಸಿನೆಸ್ ಹೆಸರು ಮತ್ತು 10 ಅಂಕಿಯ ಫೋನ್ ಸಂಖ್ಯೆ ಹಾಕಿ.");
      return;
    }
    const list = getAdInquiries();
    const commAmount = 200;
    list.unshift({
      id: "ADINQ-" + Math.floor(1000 + Math.random() * 9000),
      refUser, biz, offer, phone,
      commissionAmount: commAmount,
      commissionStatus: "Credited to Earnings",
      createdAt: new Date().toLocaleString()
    });
    localStorage.setItem(AD_INQ_KEY, JSON.stringify(list));
    await rtdbPut("ad_inquiries", list);
    document.getElementById("inqRefUser").value = "";
    document.getElementById("inqBizName").value = "";
    document.getElementById("inqOfferText").value = "";
    document.getElementById("inqPhone").value = "";
    closeModal("adInquiryModal");
    toast(`Ad ರಿಕ್ವೆಸ್ಟ್ ಸಲ್ಲಿಕೆಯಾಗಿದೆ! ₹${commAmount} Commission ನಿಮ್ಮ Earnings ಗೆ ಸೇರಿದೆ.`);
  }

  function getCatalog() {
    const raw = localStorage.getItem(CATALOG_KEY);
    if (!raw) { localStorage.setItem(CATALOG_KEY, JSON.stringify(DEFAULT_CATALOG)); return [...DEFAULT_CATALOG]; }
    try {
      const a = JSON.parse(raw);
      if (!Array.isArray(a) || !a.length) return [...DEFAULT_CATALOG];
      return a.map(it => ({ ...it, cat: inferItemCategory(it) }));
    } catch (e) { return [...DEFAULT_CATALOG]; }
  }
  function getOrders() {
    try { const a = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }
  async function saveOrders(a) {
    localStorage.setItem(ORDERS_KEY, JSON.stringify(a));
    await rtdbPut("orders", a);
  }

  function selectShopFilter(shopId) {
    selectedShopId = shopId;
    renderCatalog();
  }

  function ensureDraft(prod) {
    if (!draftState[prod.id]) {
      const bType = getBillingType(prod.cat);
      const cuts = getCutOptions(prod.cat);
      draftState[prod.id] = {
        grams: bType === "weight" ? 500 : 1,
        cut: cuts.length ? cuts[0] : ""
      };
    }
    return draftState[prod.id];
  }
  function setPresetWeight(id, g) { ensureDraft(getCatalog().find(p => p.id === id)).grams = g; renderCatalog(); }
  function stepGrams(id, d) {
    const prod = getCatalog().find(p => p.id === id);
    if (!prod) return;
    const dr = ensureDraft(prod);
    const minVal = getBillingType(prod.cat) === "weight" ? 500 : 1;
    dr.grams = Math.max(minVal, dr.grams + d);
    renderCatalog();
  }
  function setCut(id, v) { ensureDraft(getCatalog().find(p => p.id === id)).cut = v; }

  function renderCatalog() {
    const zone = document.getElementById("zoneSelect").value;
    const q = (document.getElementById("searchInput").value || "").trim().toLowerCase();

    const zoneCatShops = getShops().filter(s => s.zone === zone && s.cat === currentCat);
    const shopsWrap = document.getElementById("shopsBarWrap");
    const stripEl = document.getElementById("shopsStrip");
    const noticeEl = document.getElementById("shopStatusNotice");

    if (zoneCatShops.length) {
      if (!selectedShopId || !zoneCatShops.some(s => s.shopId === selectedShopId)) {
        selectedShopId = zoneCatShops[0].shopId;
      }
      shopsWrap.style.display = "block";
      stripEl.innerHTML = zoneCatShops.map(s => {
        const open = isShopOpen(s.shopId);
        return `
          <button type="button" class="shop-chip ${s.shopId === selectedShopId ? "active" : ""}" onclick="selectShopFilter('${escAttr(s.shopId)}')">
            <span>${esc(s.name || s.shopId)}</span>
            <span class="pill ${open ? "open" : "closed"}">${open ? "OPEN" : "CLOSED"}</span>
          </button>
        `;
      }).join("");

      const activeShop = zoneCatShops.find(s => s.shopId === selectedShopId) || zoneCatShops[0];
      const shopIsOpen = isShopOpen(activeShop.shopId);
      noticeEl.innerHTML = shopIsOpen
        ? ""
        : `<div class="shop-closed-banner">🔴 ${esc(activeShop.name || activeShop.shopId)} ಸದ್ಯಕ್ಕೆ CLOSED ಆಗಿದೆ. ಆರ್ಡರ್ ಮಾಡಲು ಸಾಧ್ಯವಿಲ್ಲ.</div>`;
    } else {
      shopsWrap.style.display = "none";
      noticeEl.innerHTML = "";
    }

    const items = getCatalog().filter(p => {
      if (p.zone !== zone || p.cat !== currentCat) return false;
      if (selectedShopId && zoneCatShops.length && p.shopId && p.shopId !== selectedShopId) return false;
      if (q && !p.name.toLowerCase().includes(q)) return false;
      return true;
    });

    const box = document.getElementById("catalogList");
    if (!items.length) {
      box.innerHTML = "<div class='card'>ಈ ಝೋನ್ ಮತ್ತು ವಿಭಾಗದಲ್ಲಿ ಸದ್ಯಕ್ಕೆ ಯಾವುದೇ ಐಟಂ / ಸೇವೆ ಸೇರಿಸಲಾಗಿಲ್ಲ.</div>";
      return;
    }

    box.innerHTML = items.map(p => {
      const d = ensureDraft(p);
      const bType = getBillingType(p.cat);
      const unitMultiplier = bType === "weight" ? (d.grams / 500) : d.grams;
      const stepDelta = bType === "weight" ? 500 : 1;
      const amt = Math.round(Number(p.pricePer500g) * unitMultiplier);
      const cutOpts = getCutOptions(p.cat);
      const inStock = p.inStock !== false;
      const shopOpen = isShopOpen(p.shopId);
      const canAdd = inStock && shopOpen;

      const presetHtml = bType === "weight" ? `
        <div class="wt-pills">
          <button type="button" class="wt-pill ${d.grams === 500 ? "active" : ""}" onclick="setPresetWeight('${p.id}',500)">500g</button>
          <button type="button" class="wt-pill ${d.grams === 1000 ? "active" : ""}" onclick="setPresetWeight('${p.id}',1000)">1 kg</button>
          <button type="button" class="wt-pill ${d.grams === 1500 ? "active" : ""}" onclick="setPresetWeight('${p.id}',1500)">1.5 kg</button>
        </div>
      ` : "";

      const cutSelectHtml = cutOpts.length
        ? `<select onchange="setCut('${p.id}',this.value)">${cutOpts.map(c => `<option value="${escAttr(c)}" ${d.cut === c ? "selected" : ""}>${esc(c)}</option>`).join("")}</select>`
        : "";

      const btnLabel = !inStock
        ? "ಲಭ್ಯವಿಲ್ಲ"
        : !shopOpen
          ? "Shop Closed"
          : (isServiceCat(p.cat) ? "+ Book Service" : "+ Add to Cart");

      return `
        <div class="prod-card ${!inStock ? "oos" : ""}">
          ${p.img ? `<div class="prod-img-wrap"><img src="${escAttr(p.img)}" alt="${escAttr(p.name)}" onerror="this.parentElement.style.display='none';"></div>` : ""}
          <div class="prod-body">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
              <h3>${esc(p.name)}</h3>
              <span class="pill ${inStock ? "open" : "closed"}">${inStock ? "ಲಭ್ಯವಿದೆ" : "ಲಭ್ಯವಿಲ್ಲ"}</span>
            </div>
            <small style="color:var(--muted);">${esc(getRateSuffix(p.cat))}: ₹${Number(p.pricePer500g)}</small>
            ${presetHtml}
            <div class="cut-row ${!cutOpts.length ? "no-cut" : ""}">
              ${cutSelectHtml}
              <div class="kg-stepper">
                <button type="button" class="step-btn" onclick="stepGrams('${p.id}', -${stepDelta})">−</button>
                <span class="step-val">${esc(formatQtyUnit(p.cat, d.grams))}</span>
                <button type="button" class="step-btn" onclick="stepGrams('${p.id}', ${stepDelta})">+</button>
              </div>
            </div>
            <div class="price-bar">
              <span class="price-now">₹${amt}</span>
              <button type="button" class="btn btn-sm" ${!canAdd ? "disabled" : ""} onclick="addToCart('${p.id}')">
                ${btnLabel}
              </button>
            </div>
          </div>
        </div>
      `;
    }).join("");
  }

  function addToCart(prodId) {
    const p = getCatalog().find(x => x.id === prodId);
    if (!p) return;
    if (p.inStock === false) { toast("ಈ ಐಟಂ / ಸೇವೆ ಸದ್ಯಕ್ಕೆ ಲಭ್ಯವಿಲ್ಲ."); return; }
    if (!isShopOpen(p.shopId)) { toast("ಈ ಶಾಪ್ ಸದ್ಯಕ್ಕೆ CLOSED ಆಗಿದೆ."); return; }
    const d = ensureDraft(p);
    const bType = getBillingType(p.cat);
    const unitMultiplier = bType === "weight" ? (d.grams / 500) : d.grams;
    const unitPrice = Math.round(Number(p.pricePer500g) * unitMultiplier);
    const wLabel = formatQtyUnit(p.cat, d.grams);

    const ex = cart.find(c => c.prodId === p.id && c.grams === d.grams && c.cut === d.cut);
    if (ex) ex.qty += 1;
    else cart.push({
      prodId: p.id,
      shopId: p.shopId || `SHOP_${p.cat.toUpperCase()}_Z1`,
      cat: p.cat,
      name: p.name,
      grams: d.grams,
      weightLabel: wLabel,
      cut: d.cut || "",
      unitPrice,
      qty: 1
    });
    if (appliedCouponCode) revalidateAppliedCoupon(false);
    syncCartBar();
    toast(`${p.name} ಸೇರಿಸಲಾಗಿದೆ!`);
  }

  function computeCouponDiscountAmount(coupon, itemsTotal) {
    if (!coupon || itemsTotal <= 0) return 0;
    const minOrder = Number(coupon.minOrder || 0);
    if (minOrder > 0 && itemsTotal < minOrder) return -1;
    const val = Number(coupon.value || 0);
    if (val <= 0) return 0;
    if (coupon.type === "percent") {
      return Math.min(itemsTotal, Math.round((itemsTotal * val) / 100));
    }
    return Math.min(itemsTotal, Math.round(val));
  }

  function revalidateAppliedCoupon(showToastIfRemoved = true) {
    if (!appliedCouponCode) return;
    const itemsTotal = cart.reduce((s, i) => s + i.unitPrice * i.qty, 0);
    const matched = getCouponsList().find(c => c && String(c.code || "").toUpperCase() === appliedCouponCode);
    const statusEl = document.getElementById("couponStatusMsg");

    if (!itemsTotal || !matched || matched.active === false) {
      appliedDiscount = 0;
      appliedCouponCode = "";
      if (statusEl) statusEl.textContent = "";
      if (showToastIfRemoved) toast("ಈ Coupon ಸದ್ಯಕ್ಕೆ Active ಇಲ್ಲ.");
      return;
    }

    const disc = computeCouponDiscountAmount(matched, itemsTotal);
    if (disc < 0) {
      appliedDiscount = 0;
      if (statusEl) statusEl.textContent = `⚠️ Min order ₹${Number(matched.minOrder || 0)} ಅಗತ್ಯವಿದೆ`;
      return;
    }

    appliedDiscount = disc;
    if (statusEl) statusEl.textContent = `✓ Coupon ${appliedCouponCode} Applied (₹${appliedDiscount} OFF)`;
  }

  function applyCouponCode() {
    const code = (document.getElementById("couponCodeInput").value || "").trim().toUpperCase();
    const itemsTotal = cart.reduce((s, i) => s + i.unitPrice * i.qty, 0);
    const statusEl = document.getElementById("couponStatusMsg");

    if (!itemsTotal) { toast("ಮೊದಲು Cart ಗೆ ಐಟಂ ಸೇರಿಸಿ."); return; }
    if (!code) { toast("Coupon Code ನಮೂದಿಸಿ."); return; }

    const coupons = getCouponsList();
    const matched = coupons.find(c => c && String(c.code || "").toUpperCase() === code);

    if (!matched) {
      appliedDiscount = 0;
      appliedCouponCode = "";
      if (statusEl) statusEl.textContent = "";
      toast("ಮಾನ್ಯವಾದ Coupon Code ಅಲ್ಲ.");
      renderCartModal();
      syncCartBar();
      return;
    }

    if (matched.active === false) {
      appliedDiscount = 0;
      appliedCouponCode = "";
      if (statusEl) statusEl.textContent = "";
      toast(`Coupon ${code} ಸದ್ಯಕ್ಕೆ Pause ಆಗಿದೆ.`);
      renderCartModal();
      syncCartBar();
      return;
    }

    const disc = computeCouponDiscountAmount(matched, itemsTotal);
    if (disc < 0) {
      appliedDiscount = 0;
      appliedCouponCode = "";
      if (statusEl) statusEl.textContent = "";
      toast(`ಈ Coupon ಬಳಸಲು ಕನಿಷ್ಠ ಆರ್ಡರ್ ಮೊತ್ತ ₹${Number(matched.minOrder || 0)} ಇರಬೇಕು.`);
      renderCartModal();
      syncCartBar();
      return;
    }

    appliedDiscount = disc;
    appliedCouponCode = code;
    if (statusEl) statusEl.textContent = `✓ Coupon ${code} Applied (₹${appliedDiscount} OFF)`;
    renderCartModal();
    syncCartBar();
    toast(`₹${appliedDiscount} Coupon ರಿಯಾಯಿತಿ ಅನ್ವಯವಾಗಿದೆ!`);
  }

  function getTotals() {
    const cfg = getConfig();
    const packRate = cfg.packingCharge !== undefined ? Number(cfg.packingCharge) : 15;
    const delRate = cfg.deliveryCharge !== undefined ? Number(cfg.deliveryCharge) : 25;
    const visitRate = cfg.serviceVisitCharge !== undefined ? Number(cfg.serviceVisitCharge) : 50;
    const freeAbove = cfg.freeDeliveryAbove !== undefined ? Number(cfg.freeDeliveryAbove) : 499;

    const itemsTotal = cart.reduce((s, i) => s + i.unitPrice * i.qty, 0);
    const totalCount = cart.reduce((s, i) => s + i.qty, 0);
    const hasGoods = cart.some(i => !isServiceCat(i.cat));
    const hasServices = cart.some(i => isServiceCat(i.cat));
    const hasServicesOnly = cart.length > 0 && !hasGoods && hasServices;

    if (!itemsTotal) {
      appliedDiscount = 0;
      appliedCouponCode = "";
    } else if (appliedDiscount > itemsTotal) {
      appliedDiscount = itemsTotal;
    }

    const packingCharge = (itemsTotal > 0 && hasGoods) ? packRate : 0;
    const deliveryCharge = (itemsTotal > 0 && hasGoods)
      ? (itemsTotal >= freeAbove ? 0 : delRate)
      : 0;
    const serviceVisitCharge = (itemsTotal > 0 && hasServices) ? visitRate : 0;

    return {
      itemsTotal,
      totalCount,
      hasGoods,
      hasServices,
      hasServicesOnly,
      packingCharge,
      deliveryCharge,
      serviceVisitCharge,
      discount: appliedDiscount,
      couponCode: appliedCouponCode,
      grandTotal: Math.max(0, itemsTotal + packingCharge + deliveryCharge + serviceVisitCharge - appliedDiscount)
    };
  }

  function syncCartBar() {
    const t = getTotals();
    const bar = document.getElementById("cartBar");
    if (!t.totalCount) { bar.style.display = "none"; return; }
    bar.style.display = "flex";
    const label = t.hasServicesOnly ? `${t.totalCount} Service(s)` : `${t.totalCount} Item(s)`;
    document.getElementById("cartSummaryText").textContent = label;
    document.getElementById("cartPayText").textContent = `₹${t.grandTotal}`;
  }

  function openCartModal() {
    if (!cart.length) return;
    const prof = getUserProfile();
    if (prof.name && !document.getElementById("cName").value) document.getElementById("cName").value = prof.name;
    if (prof.phone && !document.getElementById("cPhone").value) document.getElementById("cPhone").value = prof.phone;
    if (prof.addr && !document.getElementById("cAddr").value) document.getElementById("cAddr").value = prof.addr;
    renderAvailableCouponChips();
    if (appliedCouponCode) revalidateAppliedCoupon(false);
    renderCartModal();
    openModal("cartModal");
  }

  function renderCartModal() {
    const t = getTotals();
    document.getElementById("serviceMaterialNote").style.display = t.hasServices ? "block" : "none";

    document.getElementById("cartLines").innerHTML = cart.map((i, idx) => {
      const meta = i.cut ? `${esc(i.weightLabel)}, ${esc(i.cut)}` : esc(i.weightLabel);
      return `
        <div style="display:flex; justify-content:space-between; padding:6px 0; border-bottom:1px solid #f1f5f9;">
          <div><b>${esc(i.name)}</b> (${meta}) ×${i.qty}</div>
          <b>₹${i.unitPrice * i.qty} <button type="button" class="btn btn-sm btn-danger" onclick="cart.splice(${idx},1); revalidateAppliedCoupon(false); syncCartBar(); renderCartModal();">✕</button></b>
        </div>
      `;
    }).join("");

    const subLabel = t.hasServicesOnly ? "Service Total" : (t.hasServices ? "Items & Service Total" : "Items Total");
    document.getElementById("billBreakup").innerHTML = `
      <div class="bill-line"><span>${subLabel}</span><b>₹${t.itemsTotal}</b></div>
      ${t.packingCharge > 0 ? `<div class="bill-line"><span>Packing</span><b>₹${t.packingCharge}</b></div>` : ""}
      ${t.hasGoods ? `<div class="bill-line"><span>Delivery Charge</span><b>${t.deliveryCharge === 0 ? "FREE" : "₹" + t.deliveryCharge}</b></div>` : ""}
      ${t.hasServices ? `<div class="bill-line"><span>Service Visit Charge</span><b>₹${t.serviceVisitCharge}</b></div>` : ""}
      ${t.discount > 0 ? `<div class="bill-line" style="color:var(--success);"><span>Coupon (${esc(t.couponCode)})</span><b>−₹${t.discount}</b></div>` : ""}
      <div class="bill-total"><span>Grand Total</span><span>₹${t.grandTotal}</span></div>
    `;
  }

  async function saveConfirmedOrder(customerData, paymentDetails) {
    const t = getTotals();
    const orders = getOrders();
    const obj = {
      id: "KF" + Math.floor(1000 + Math.random() * 9000),
      shopId: cart[0].shopId,
      cat: cart[0].cat,
      name: customerData.name,
      phone: customerData.phone,
      addr: customerData.addr,
      note: customerData.note,
      zone: document.getElementById("zoneSelect").value,
      distanceKm: 3.5,
      items: cart.map(i => ({
        name: i.name,
        cat: i.cat,
        cut: i.cut ? `${i.cut} • ${i.weightLabel}` : i.weightLabel,
        qty: i.qty,
        price: i.unitPrice * i.qty
      })),
      deliveryCharge: t.deliveryCharge,
      serviceVisitCharge: t.serviceVisitCharge,
      total: t.grandTotal,
      couponCode: t.couponCode || null,
      discount: t.discount || 0,
      paymentMethod: paymentDetails.method,
      paymentStatus: paymentDetails.status,
      razorpayPaymentId: paymentDetails.razorpayPaymentId || null,
      razorpayAccountId: RAZORPAY_ACCOUNT_ID,
      razorpayMerchantId: RAZORPAY_MERCHANT_ID,
      status: "Pending",
      shopAccepted: false,
      assignedRider: null,
      rejectedBy: [],
      createdAt: new Date().toLocaleString()
    };
    localStorage.setItem(PROFILE_KEY, JSON.stringify({ name: customerData.name, phone: customerData.phone, addr: customerData.addr }));
    orders.unshift(obj);
    await saveOrders(orders);
    cart = [];
    appliedDiscount = 0;
    appliedCouponCode = "";
    document.getElementById("cNote").value = "";
    document.getElementById("couponCodeInput").value = "";
    document.getElementById("couponStatusMsg").textContent = "";
    syncCartBar();
    closeModal("cartModal");
    toast(`ಆರ್ಡರ್ #${obj.id} (${paymentDetails.method}) ಸಲ್ಲಿಕೆಯಾಗಿದೆ!`);
  }

  async function submitOrder() {
    const name = (document.getElementById("cName").value || "").trim();
    const phone = (document.getElementById("cPhone").value || "").trim();
    const addr = (document.getElementById("cAddr").value || "").trim();
    const note = (document.getElementById("cNote").value || "").trim();
    const payMethod = document.querySelector('input[name="userPayMethod"]:checked')?.value || "COD";

    if (!name || !/^[6-9][0-9]{9}$/.test(phone) || !addr) {
      toast("ಹೆಸರು, 10 ಅಂಕಿಯ ಫೋನ್ ಮತ್ತು ವಿಳಾಸ ನಮೂದಿಸಿ.");
      return;
    }

    const t = getTotals();
    if (t.grandTotal <= 0) {
      toast("Cart ಮೊತ್ತ ಶೂನ್ಯವಾಗಿದೆ.");
      return;
    }

    if (payMethod === "COD") {
      await saveConfirmedOrder({ name, phone, addr, note }, { method: "COD", status: "Pending COD" });
      return;
    }

    if (!RAZORPAY_API_KEY_ID || typeof window.Razorpay !== "function") {
      toast("Razorpay ತೆರೆಯಲು ಸಾಧ್ಯವಾಗಲಿಲ್ಲ. ಇಂಟರ್ನೆಟ್ ಪರಿಶೀಲಿಸಿ.");
      return;
    }

    const options = {
      key: RAZORPAY_API_KEY_ID,
      amount: Math.round(t.grandTotal * 100),
      currency: "INR",
      name: "KundaFresh",
      description: `Order • ${document.getElementById("zoneSelect").value}`,
      prefill: { name, contact: phone },
      theme: { color: "#0f766e" },
      handler: async function (response) {
        await saveConfirmedOrder(
          { name, phone, addr, note },
          {
            method: "RAZORPAY",
            status: "Paid Online",
            razorpayPaymentId: response && response.razorpay_payment_id ? response.razorpay_payment_id : "PAID"
          }
        );
      },
      modal: {
        ondismiss: function () {
          toast("Online Payment ರದ್ದಾಗಿದೆ. COD ಆಯ್ಕೆ ಮಾಡಬಹುದು.");
        }
      }
    };

    try {
      const rzp = new window.Razorpay(options);
      rzp.on("payment.failed", function () {
        toast("Payment ವಿಫಲವಾಗಿದೆ. ಮತ್ತೆ ಪ್ರಯತ್ನಿಸಿ ಅಥವಾ COD ಬಳಸಿ.");
      });
      rzp.open();
    } catch (e) {
      toast("Razorpay ತೆರೆಯಲು ಸಾಧ್ಯವಾಗಲಿಲ್ಲ.");
    }
  }

  function renderOrderHistoryModal() {
    const orders = getOrders();
    const box = document.getElementById("myOrdersHistoryBox");
    if (!box) return;
    box.innerHTML = !orders.length
      ? "<p style='color:var(--muted); margin-top:8px;'>ಇನ್ನೂ ಯಾವುದೇ ಆರ್ಡರ್ ಮಾಡಿಲ್ಲ.</p>"
      : orders.map(o => `
          <div class="order-card">
            <div style="display:flex; justify-content:space-between;"><b>#${esc(o.id)} • ₹${Number(o.total || 0)}</b><span class="pill">${esc(o.status)}</span></div>
            <small style="color:var(--muted); display:block; margin-top:3px;">${esc(o.addr)} • ${esc(o.paymentMethod || "COD")} (${esc(o.paymentStatus || "Pending")})</small>
            ${o.note ? `<div class="order-note">📝 Note: ${esc(o.note)}</div>` : ""}
          </div>
        `).join("");
  }

  function esc(s) { return String(s || "").replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m])); }
  function escAttr(s) { return esc(s); }

  syncZoneDropdown();
  renderCategories();
  renderHeaderTimeLine();
  renderSlidingAds();
  renderCatalog();
  loadProfileIntoInputs();
  pullCloudData();
  setInterval(pullCloudData, 5000);
</script>
</body>
</html>
