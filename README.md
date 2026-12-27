<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>旅途分帳手帳</title>

  <!-- 手機加入主畫面 (PWA / Web App) Meta 標籤 -->
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="旅途分帳手帳" />
  <meta name="theme-color" content="#f5efe4" />

  <!-- Tailwind CSS 與 html2canvas -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet" />

  <style>
    :root {
      --paper: #f5efe4;
      --card: #fffdf8;
      --ink: #2b2623;
      --ink-muted: #6b625a;
      --sage: #c9dec1;
      --butter: #f3df9e;
      --mist: #c5d6e6;
      --rose: #f0c9c4;
      --sand: #e8dfd0;
    }

    * {
      -webkit-tap-highlight-color: transparent;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', 'Noto Sans TC', system-ui, -apple-system, sans-serif;
      background-color: var(--paper);
      color: var(--ink);
      min-height: 100vh;
      /* 細微暖米紙張紋理感 */
      background-image:
        radial-gradient(rgba(43, 38, 35, 0.045) 1px, transparent 0),
        radial-gradient(rgba(43, 38, 35, 0.025) 1px, transparent 0);
      background-size: 22px 22px;
      background-position: 0 0, 11px 11px;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .journal-border {
      border: 2px solid var(--ink);
    }

    .journal-card {
      background-color: var(--card);
      border: 2px solid var(--ink);
      border-radius: 1.25rem;
      box-shadow: 0 3px 0 0 rgba(43, 38, 35, 0.14);
    }

    .pill-btn {
      border: 2px solid var(--ink);
      border-radius: 9999px;
      transition: transform 0.08s ease, filter 0.12s ease;
    }

    .pill-btn:active {
      transform: translateY(1px);
    }

    .journal-input {
      background-color: var(--card);
      border: 2px solid var(--ink);
      border-radius: 0.9rem;
      color: var(--ink);
    }

    .journal-input:focus {
      outline: none;
      box-shadow: 0 0 0 3px rgba(243, 223, 158, 0.75);
    }

    /* 隱藏橫向捲動軸 */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* PDF 列印樣式：只列印報表區塊並保留背景色 */
    @media print {
      * {
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      body {
        background: #f5efe4 !important;
        background-image: none !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      header,
      main,
      footer,
      .modal-layer,
      #toast {
        display: none !important;
      }
      #printReportRoot {
        display: block !important;
        position: static !important;
        left: 0 !important;
        top: 0 !important;
        width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      #exportSheetCard {
        width: 100% !important;
        border: none !important;
        border-radius: 0 !important;
        box-shadow: none !important;
      }
      tr, .avoid-break {
        break-inside: avoid;
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body class="flex flex-col">

  <!-- 頂部固定列：旅程切換、匯出按鈕與膠囊分頁 -->
  <header class="sticky top-0 z-30 bg-[#f5efe4]/95 backdrop-blur-sm border-b-2 border-[#2b2623]">
    <div class="max-w-xl mx-auto px-4 pt-3 pb-2.5 space-y-2.5">
      <!-- 第一列：旅程切換 + 匯出 PNG/PDF + 管理/備份 -->
      <div class="flex items-center justify-between gap-2">
        <button id="openTripModalBtn" type="button" class="pill-btn bg-[#fffdf8] px-3.5 py-1.5 flex items-center gap-2 min-w-0 max-w-[54%] hover:bg-[#e8dfd0]/60">
          <span class="w-2.5 h-2.5 rounded-full bg-[#f3df9e] border border-[#2b2623] shrink-0"></span>
          <span id="headerTripName" class="text-sm font-bold truncate">載入中...</span>
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
          </svg>
        </button>

        <div class="flex items-center gap-1.5 shrink-0">
          <button id="headerExportPngBtn" type="button" title="匯出圖片 (PNG)" class="pill-btn bg-[#c9dec1] hover:brightness-95 px-2.5 py-1.5 text-xs font-bold flex items-center gap-1">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909M3.75 21h16.5A2.25 2.25 0 0022.5 18.75V5.25A2.25 2.25 0 0020.25 3H3.75A2.25 2.25 0 001.5 5.25v13.5A2.25 2.25 0 003.75 21z" />
            </svg>
            <span>圖片</span>
          </button>
          <button id="headerExportPdfBtn" type="button" title="匯出 PDF" class="pill-btn bg-[#f3df9e] hover:brightness-95 px-2.5 py-1.5 text-xs font-bold flex items-center gap-1">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" />
            </svg>
            <span>PDF</span>
          </button>
          <button id="openBackupModalBtn" type="button" title="JSON 備份與匯入" class="pill-btn bg-[#fffdf8] hover:bg-[#e8dfd0] w-8 h-8 flex items-center justify-center shrink-0">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.5 6h9.75M10.5 6a1.5 1.5 0 11-3 0m3 0a1.5 1.5 0 10-3 0M3.75 6H7.5m3 12h9.75m-9.75 0a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m-3.75 0H7.5m9-6h3.75m-3.75 0a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m-9.75 0h9.75" />
            </svg>
          </button>
        </div>
      </div>

      <!-- 第二列：橫向可滑動膠囊分頁 (Pill Tabs) -->
      <nav id="mainTabs" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5" aria-label="主要分頁">
        <button type="button" data-tab="overview" class="pill-btn px-4 py-1.5 text-sm font-bold whitespace-nowrap shrink-0 bg-[#f3df9e]">總覽</button>
        <button type="button" data-tab="expenses" class="pill-btn px-4 py-1.5 text-sm font-bold whitespace-nowrap shrink-0 bg-[#fffdf8]">記帳</button>
        <button type="button" data-tab="settlement" class="pill-btn px-4 py-1.5 text-sm font-bold whitespace-nowrap shrink-0 bg-[#fffdf8]">結算</button>
        <button type="button" data-tab="rates" class="pill-btn px-4 py-1.5 text-sm font-bold whitespace-nowrap shrink-0 bg-[#fffdf8]">匯率</button>
        <button type="button" data-tab="members" class="pill-btn px-4 py-1.5 text-sm font-bold whitespace-nowrap shrink-0 bg-[#fffdf8]">成員</button>
      </nav>
    </div>
  </header>

  <!-- 主要內容區 -->
  <main class="max-w-xl w-full mx-auto px-4 py-5 flex-1 space-y-5">

    <!-- 分頁 1：總覽 -->
    <section id="tab-overview" class="space-y-4">
      <div class="journal-card p-5 space-y-4">
        <div class="flex items-start justify-between gap-2">
          <div>
            <span class="inline-block pill-btn bg-[#c5d6e6] px-3 py-0.5 text-xs font-bold mb-2">旅行總覽</span>
            <h1 id="overviewTripTitle" class="text-xl font-bold leading-snug">2026 釜山小旅行</h1>
          </div>
          <span id="overviewCurrencyTag" class="pill-btn bg-[#e8dfd0] px-3 py-1 text-xs font-bold shrink-0">HKD</span>
        </div>

        <div class="grid grid-cols-2 gap-3 pt-1">
          <div class="bg-[#f5efe4] journal-border rounded-2xl p-3">
            <p class="text-xs font-medium text-[#6b625a]">總花費（主幣別）</p>
            <p id="overviewTotalSpent" class="text-lg font-bold tabular-nums mt-0.5">$0.00</p>
          </div>
          <div class="bg-[#f5efe4] journal-border rounded-2xl p-3">
            <p class="text-xs font-medium text-[#6b625a]">紀錄筆數 / 人數</p>
            <p id="overviewCountMeta" class="text-lg font-bold tabular-nums mt-0.5">0 筆 · 0 人</p>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <button id="overviewQuickAddBtn" type="button" class="pill-btn bg-[#c9dec1] hover:brightness-95 py-2.5 text-sm font-bold flex items-center justify-center gap-1.5">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
            </svg>
            <span>新增花費</span>
          </button>
          <button id="overviewExportBtn" type="button" class="pill-btn bg-[#f3df9e] hover:brightness-95 py-2.5 text-sm font-bold flex items-center justify-center gap-1.5">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3" />
            </svg>
            <span>匯出報表</span>
          </button>
        </div>
      </div>

      <!-- 每人淨餘額 -->
      <div class="space-y-2.5">
        <span class="inline-block pill-btn bg-[#c5d6e6] px-3 py-0.5 text-xs font-bold">每人淨餘額</span>
        <div id="overviewBalanceList" class="journal-card divide-y-2 divide-[#2b2623]/15 px-4 py-1"></div>
      </div>

      <!-- 最少轉帳結算 -->
      <div class="space-y-2.5">
        <span class="inline-block pill-btn bg-[#f3df9e] px-3 py-0.5 text-xs font-bold">最少轉帳結算</span>
        <div id="overviewTransferList" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- 分頁 2：記帳 -->
    <section id="tab-expenses" class="hidden space-y-4">
      <div class="flex items-center justify-between gap-3">
        <span class="text-sm font-bold text-[#6b625a]" id="expensesCountLabel">共 0 筆花費</span>
        <button id="expensesAddBtn" type="button" class="pill-btn bg-[#c9dec1] hover:brightness-95 px-4 py-2 text-sm font-bold flex items-center gap-1.5 shrink-0">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
          </svg>
          <span>記一筆</span>
        </button>
      </div>

      <!-- 分類篩選膠囊 -->
      <div id="categoryFilterBar" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5"></div>

      <!-- 花費卡片列表 -->
      <div id="expenseCardsContainer" class="space-y-4"></div>
    </section>

    <!-- 分頁 3：結算 -->
    <section id="tab-settlement" class="hidden space-y-4">
      <div class="journal-card p-5 space-y-3">
        <div class="flex items-center justify-between">
          <span class="inline-block pill-btn bg-[#c5d6e6] px-3 py-0.5 text-xs font-bold">收支明細表</span>
          <span id="settlementBaseLabel" class="text-xs font-bold text-[#6b625a]">單位：HKD</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-sm text-left">
            <thead>
              <tr class="border-b-2 border-[#2b2623] text-xs font-bold text-[#6b625a]">
                <th class="py-2">成員</th>
                <th class="py-2 text-right">已墊付</th>
                <th class="py-2 text-right">應負擔</th>
                <th class="py-2 text-right">淨餘額</th>
              </tr>
            </thead>
            <tbody id="settlementTableBody" class="divide-y divide-[#2b2623]/15 tabular-nums"></tbody>
          </table>
        </div>
      </div>

      <div class="space-y-2.5">
        <span class="inline-block pill-btn bg-[#f3df9e] px-3 py-0.5 text-xs font-bold">建議轉帳方案</span>
        <div id="settlementTransferCards" class="space-y-2.5"></div>
      </div>

      <!-- 結算頁專屬雙匯出按鈕 -->
      <div class="grid grid-cols-2 gap-2.5 pt-1">
        <button id="settlementExportPngBtn" type="button" class="pill-btn bg-[#c9dec1] hover:brightness-95 py-2.5 text-sm font-bold flex items-center justify-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909M3.75 21h16.5A2.25 2.25 0 0022.5 18.75V5.25A2.25 2.25 0 0020.25 3H3.75A2.25 2.25 0 001.5 5.25v13.5A2.25 2.25 0 003.75 21z" />
          </svg>
          <span>匯出圖片 (PNG)</span>
        </button>
        <button id="settlementExportPdfBtn" type="button" class="pill-btn bg-[#f3df9e] hover:brightness-95 py-2.5 text-sm font-bold flex items-center justify-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" />
          </svg>
          <span>匯出 PDF</span>
        </button>
      </div>
    </section>

    <!-- 分頁 4：匯率 -->
    <section id="tab-rates" class="hidden space-y-4">
      <div class="journal-card p-5 space-y-4">
        <div>
          <span class="inline-block pill-btn bg-[#c5d6e6] px-3 py-0.5 text-xs font-bold mb-2">主幣別設定</span>
          <p class="text-xs text-[#6b625a]">最後結算與總覽金額將自動換算為此幣別。</p>
        </div>
        <select id="baseCurrencySelect" class="journal-input w-full px-3 py-2 text-sm font-bold bg-[#fffdf8]">
          <option value="HKD">HKD（港幣）</option>
          <option value="TWD">TWD（新台幣）</option>
          <option value="KRW">KRW（韓元）</option>
          <option value="JPY">JPY（日圓）</option>
          <option value="USD">USD（美元）</option>
          <option value="EUR">EUR（歐元）</option>
          <option value="THB">THB（泰銖）</option>
        </select>
      </div>

      <div class="journal-card p-5 space-y-4">
        <div>
          <span class="inline-block pill-btn bg-[#f3df9e] px-3 py-0.5 text-xs font-bold mb-2">外幣匯率表</span>
          <p class="text-xs text-[#6b625a]">格式：<strong>1 外幣 = ? 主幣別</strong>（記帳時自動帶入，也可單筆微調）</p>
        </div>

        <form id="addRateForm" class="flex items-center gap-2">
          <input id="rateCodeInput" type="text" maxlength="5" placeholder="如 KRW" required class="journal-input w-24 px-3 py-2 text-sm font-bold uppercase" />
          <input id="rateValueInput" type="number" step="any" min="0.00001" placeholder="匯率" required class="journal-input flex-1 min-w-0 px-3 py-2 text-sm tabular-nums" />
          <button type="submit" class="pill-btn bg-[#c9dec1] hover:brightness-95 px-4 py-2 text-sm font-bold shrink-0">儲存</button>
        </form>

        <div id="ratesList" class="space-y-2"></div>
      </div>
    </section>

    <!-- 分頁 5：成員 -->
    <section id="tab-members" class="hidden space-y-4">
      <div class="journal-card p-5 space-y-4">
        <div>
          <span class="inline-block pill-btn bg-[#c5d6e6] px-3 py-0.5 text-xs font-bold mb-2">旅行成員名單</span>
          <p class="text-xs text-[#6b625a]">自由新增或移除這趟旅行的分帳成員。</p>
        </div>

        <form id="addMemberForm" class="flex items-center gap-2">
          <input id="memberNameInput" type="text" placeholder="輸入成員暱稱" required class="journal-input flex-1 min-w-0 px-3.5 py-2 text-sm font-medium" />
          <button type="submit" class="pill-btn bg-[#c9dec1] hover:brightness-95 px-4 py-2 text-sm font-bold shrink-0">新增</button>
        </form>

        <div id="membersList" class="space-y-2"></div>
      </div>
    </section>

  </main>

  <!-- 手帳頁尾 -->
  <footer class="max-w-xl w-full mx-auto px-4 pt-4 pb-10 text-center space-y-2">
    <svg class="w-36 h-7 mx-auto" viewBox="0 0 140 28" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path d="M58 10C60 5 64 5 66 10C68 5 72 5 74 10" stroke="#2b2623" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
      <path d="M12 20C22 14 32 26 42 20C52 14 62 26 72 20C82 14 92 26 102 20C112 14 122 26 128 20" stroke="#8ab0c4" stroke-width="3" stroke-linecap="round" />
    </svg>
    <p class="text-xs font-medium text-[#6b625a]">所有資料僅儲存在本機，點右上角設定可備份／還原 JSON</p>
  </footer>

  <!-- 彈窗：切換與管理旅行帳本 -->
  <div id="tripModal" class="modal-layer hidden fixed inset-0 z-50 bg-[#2b2623]/45 backdrop-blur-[2px] flex items-end sm:items-center justify-center p-3 sm:p-4">
    <div class="journal-card w-full max-w-md max-h-[85vh] overflow-y-auto p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-bold">切換與管理旅行帳本</h2>
        <button type="button" id="closeTripModalBtn" class="pill-btn bg-[#e8dfd0] w-8 h-8 flex items-center justify-center text-base font-bold">&times;</button>
      </div>

      <div id="tripModalList" class="space-y-2"></div>

      <div class="pt-3 border-t-2 border-[#2b2623]/15 space-y-2.5">
        <p class="text-xs font-bold text-[#6b625a]">目前帳本設定</p>
        <div class="flex items-center gap-2">
          <input id="renameTripInput" type="text" class="journal-input flex-1 min-w-0 px-3 py-2 text-sm font-medium" placeholder="修改旅程名稱" />
          <button type="button" id="renameTripBtn" class="pill-btn bg-[#f3df9e] px-3.5 py-2 text-xs font-bold shrink-0">改名</button>
        </div>
        <button type="button" id="deleteCurrentTripBtn" class="w-full pill-btn bg-[#f0c9c4] hover:brightness-95 py-2 text-xs font-bold">刪除此旅程帳本</button>
      </div>

      <form id="createTripForm" class="pt-3 border-t-2 border-[#2b2623]/15 space-y-2.5">
        <p class="text-xs font-bold text-[#6b625a]">新增獨立旅行帳本</p>
        <input id="newTripNameInput" type="text" required placeholder="例如：2027 東京賞櫻" class="journal-input w-full px-3 py-2 text-sm font-medium" />
        <div class="grid grid-cols-2 gap-2">
          <select id="newTripBaseInput" class="journal-input px-3 py-2 text-sm font-bold bg-[#fffdf8]">
            <option value="HKD">主幣別：HKD</option>
            <option value="TWD">主幣別：TWD</option>
            <option value="JPY">主幣別：JPY</option>
            <option value="KRW">主幣別：KRW</option>
            <option value="USD">主幣別：USD</option>
          </select>
          <input id="newTripMembersInput" type="text" value="我, 小明, 小美" placeholder="成員（逗號分隔）" class="journal-input px-3 py-2 text-sm" />
        </div>
        <button type="submit" class="w-full pill-btn bg-[#c9dec1] hover:brightness-95 py-2.5 text-sm font-bold">建立新帳本</button>
      </form>
    </div>
  </div>

  <!-- 彈窗：新增 / 編輯花費 -->
  <div id="expenseModal" class="modal-layer hidden fixed inset-0 z-50 bg-[#2b2623]/45 backdrop-blur-[2px] flex items-end sm:items-center justify-center p-3 sm:p-4">
    <div class="journal-card w-full max-w-md max-h-[90vh] overflow-y-auto p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h2 id="expenseModalTitle" class="text-base font-bold">新增花費</h2>
        <button type="button" id="closeExpenseModalBtn" class="pill-btn bg-[#e8dfd0] w-8 h-8 flex items-center justify-center text-base font-bold">&times;</button>
      </div>

      <form id="expenseForm" class="space-y-3.5">
        <div>
          <label for="expTitle" class="block text-xs font-bold mb-1">項目名稱</label>
          <input id="expTitle" type="text" required placeholder="例如：廣安里海邊咖啡廳" class="journal-input w-full px-3.5 py-2 text-sm" />
        </div>

        <div>
          <label class="block text-xs font-bold mb-1">分類</label>
          <div id="expCategoryPills" class="flex flex-wrap gap-1.5"></div>
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label for="expAmount" class="block text-xs font-bold mb-1">金額</label>
            <input id="expAmount" type="number" step="any" min="0.01" required placeholder="0.00" class="journal-input w-full px-3 py-2 text-sm tabular-nums" />
          </div>
          <div>
            <label for="expCurrency" class="block text-xs font-bold mb-1">幣別</label>
            <select id="expCurrency" class="journal-input w-full px-3 py-2 text-sm font-bold bg-[#fffdf8]"></select>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2.5 items-end">
          <div>
            <label for="expRate" class="block text-xs font-bold mb-1">匯率（1 原幣 = 主幣）</label>
            <input id="expRate" type="number" step="any" min="0.00001" required class="journal-input w-full px-3 py-2 text-sm tabular-nums" />
          </div>
          <div class="bg-[#f5efe4] journal-border rounded-xl px-3 py-1.5 text-right">
            <span class="block text-[11px] font-medium text-[#6b625a]">換算主幣別</span>
            <span id="expBasePreview" class="text-sm font-bold tabular-nums">$0.00</span>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label for="expPaidBy" class="block text-xs font-bold mb-1">付款人（誰先墊）</label>
            <select id="expPaidBy" class="journal-input w-full px-3 py-2 text-sm font-bold bg-[#fffdf8]"></select>
          </div>
          <div>
            <label for="expDate" class="block text-xs font-bold mb-1">日期</label>
            <input id="expDate" type="date" class="journal-input w-full px-3 py-2 text-sm tabular-nums bg-[#fffdf8]" />
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label class="text-xs font-bold">分攤成員</label>
            <div class="flex items-center gap-1.5">
              <button type="button" id="expSelectAllBtn" class="pill-btn bg-[#e8dfd0] px-2.5 py-0.5 text-[11px] font-bold">全選</button>
              <button type="button" id="expClearAllBtn" class="pill-btn bg-[#fffdf8] px-2.5 py-0.5 text-[11px] font-bold">取消全選</button>
            </div>
          </div>
          <div id="expSplitPills" class="flex flex-wrap gap-2"></div>
        </div>

        <div>
          <label for="expNote" class="block text-xs font-bold mb-1">備註（選填）</label>
          <input id="expNote" type="text" placeholder="例如：刷信用卡、含服務費" class="journal-input w-full px-3.5 py-2 text-sm" />
        </div>

        <div class="grid grid-cols-2 gap-2.5 pt-2">
          <button type="button" id="cancelExpenseModalBtn" class="pill-btn bg-[#fffdf8] py-2.5 text-sm font-bold">取消</button>
          <button type="submit" class="pill-btn bg-[#c9dec1] hover:brightness-95 py-2.5 text-sm font-bold">儲存花費</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 彈窗：匯出與 JSON 備份 -->
  <div id="backupModal" class="modal-layer hidden fixed inset-0 z-50 bg-[#2b2623]/45 backdrop-blur-[2px] flex items-end sm:items-center justify-center p-3 sm:p-4">
    <div class="journal-card w-full max-w-sm p-5 space-y-3.5">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-base font-bold">匯出報表與備份</h2>
          <p class="text-[11px] text-[#6b625a]">圖片 / PDF 用於對帳分享；JSON 用於換機還原</p>
        </div>
        <button type="button" id="closeBackupModalBtn" class="pill-btn bg-[#e8dfd0] w-8 h-8 flex items-center justify-center text-base font-bold">&times;</button>
      </div>

      <button type="button" id="modalExportPngBtn" class="w-full journal-border rounded-2xl bg-[#c9dec1] hover:brightness-95 px-4 py-3 text-left flex items-center gap-3">
        <span class="w-10 h-10 rounded-full bg-[#fffdf8] journal-border flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909M3.75 21h16.5A2.25 2.25 0 0022.5 18.75V5.25A2.25 2.25 0 0020.25 3H3.75A2.25 2.25 0 001.5 5.25v13.5A2.25 2.25 0 003.75 21z" />
          </svg>
        </span>
        <div>
          <div class="text-sm font-bold">匯出圖片 (PNG)</div>
          <div class="text-[11px] text-[#2b2623]/75">高清 2x 報表長圖，提供預覽長按儲存相簿</div>
        </div>
      </button>

      <button type="button" id="modalExportPdfBtn" class="w-full journal-border rounded-2xl bg-[#f3df9e] hover:brightness-95 px-4 py-3 text-left flex items-center gap-3">
        <span class="w-10 h-10 rounded-full bg-[#fffdf8] journal-border flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" />
          </svg>
        </span>
        <div>
          <div class="text-sm font-bold">匯出 PDF</div>
          <div class="text-[11px] text-[#2b2623]/75">清晰向量排版，iPhone 可選「列印 → 儲存為 PDF」</div>
        </div>
      </button>

      <div class="pt-2 border-t-2 border-[#2b2623]/15">
        <p class="text-[11px] font-bold text-[#6b625a] mb-2">JSON 檔案備份 / 還原</p>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" id="exportJsonBtn" class="pill-btn bg-[#fffdf8] hover:bg-[#e8dfd0] py-2 text-xs font-bold">匯出 JSON</button>
          <button type="button" id="importJsonBtn" class="pill-btn bg-[#fffdf8] hover:bg-[#e8dfd0] py-2 text-xs font-bold">匯入 JSON</button>
        </div>
        <input id="importFileInput" type="file" accept=".json,application/json" class="hidden" />
      </div>
    </div>
  </div>

  <!-- 彈窗：PNG 報表預覽（方便手機長按儲存相簿） -->
  <div id="pngPreviewModal" class="modal-layer hidden fixed inset-0 z-50 bg-[#2b2623]/60 backdrop-blur-[2px] flex items-center justify-center p-3 sm:p-4">
    <div class="journal-card w-full max-w-md max-h-[90vh] flex flex-col p-4 space-y-3">
      <div class="flex items-center justify-between shrink-0">
        <div>
          <h2 class="text-base font-bold">報表圖片預覽</h2>
          <p class="text-[11px] text-[#6b625a]">手機可<strong>長按圖片</strong>儲存至相簿，或點下方按鈕</p>
        </div>
        <button type="button" id="closePngPreviewBtn" class="pill-btn bg-[#e8dfd0] w-8 h-8 flex items-center justify-center text-base font-bold">&times;</button>
      </div>

      <div class="flex-1 overflow-y-auto bg-[#e8dfd0]/60 journal-border rounded-2xl p-2 flex items-start justify-center">
        <img id="pngPreviewImg" alt="旅途分帳報表 PNG 預覽" class="w-full h-auto rounded-xl border border-[#2b2623]/20" />
      </div>

      <div class="grid grid-cols-2 gap-2 shrink-0">
        <button type="button" id="pngDownloadBtn" class="pill-btn bg-[#c9dec1] hover:brightness-95 py-2.5 text-sm font-bold">下載 PNG</button>
        <button type="button" id="pngShareBtn" class="pill-btn bg-[#f3df9e] hover:brightness-95 py-2.5 text-sm font-bold">分享圖片</button>
      </div>
    </div>
  </div>

  <!-- 自訂確認視窗（不使用 window.confirm） -->
  <div id="confirmModal" class="modal-layer hidden fixed inset-0 z-50 bg-[#2b2623]/45 backdrop-blur-[2px] flex items-center justify-center p-4">
    <div class="journal-card w-full max-w-xs p-5 space-y-4">
      <h3 id="confirmTitle" class="text-base font-bold">確認操作</h3>
      <p id="confirmMessage" class="text-sm text-[#6b625a] leading-relaxed"></p>
      <div class="grid grid-cols-2 gap-2">
        <button type="button" id="confirmCancelBtn" class="pill-btn bg-[#fffdf8] py-2 text-sm font-bold">取消</button>
        <button type="button" id="confirmOkBtn" class="pill-btn bg-[#f0c9c4] py-2 text-sm font-bold">確定</button>
      </div>
    </div>
  </div>

  <!-- 匯出報表容器（平時隱藏，匯出 PNG/PDF 時渲染） -->
  <div id="printReportRoot" class="hidden"></div>

  <!-- 提示訊息 Toast -->
  <div id="toast" class="pointer-events-none opacity-0 transition-opacity duration-200 fixed bottom-6 left-1/2 -translate-x-1/2 z-50 pill-btn bg-[#2b2623] text-[#fffdf8] px-4 py-2 text-xs font-bold whitespace-nowrap shadow-md"></div>

  <script>
    const STORAGE_KEY = 'journal_split_notebook_v2';
    const CATEGORIES = ['餐飲', '交通', '住宿', '購物', '其他'];

    let activeTab = 'overview';
    let activeCategoryFilter = '全部';
    let editingExpenseId = null;
    let selectedModalCategory = '餐飲';
    let confirmHandler = null;
    let latestPngBlob = null;
    let latestPngFilename = 'trip-report.png';

    function todayISO() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function createDefaultState() {
      const sampleId = 'trip-busan-2026';
      return {
        activeTripId: sampleId,
        trips: [
          {
            id: sampleId,
            name: '2026 釜山小旅行',
            baseCurrency: 'HKD',
            members: ['我', '朋友A', '朋友B'],
            currencies: {
              HKD: 1,
              KRW: 0.0056,
              TWD: 0.24
            },
            expenses: [
              {
                id: 'exp-b1',
                title: '海雲台豬肉湯飯晚餐',
                category: '餐飲',
                amount: 36000,
                currency: 'KRW',
                rateToBase: 0.0056,
                paidBy: '我',
                splitBetween: ['我', '朋友A', '朋友B'],
                date: '2026-12-25',
                note: '含小菜與飲料',
                createdAt: Date.now() - 86400000 * 2
              },
              {
                id: 'exp-b2',
                title: '廣安里海景民宿訂金',
                category: '住宿',
                amount: 1200,
                currency: 'HKD',
                rateToBase: 1,
                paidBy: '朋友A',
                splitBetween: ['我', '朋友A', '朋友B'],
                date: '2026-12-26',
                note: '兩晚訂金先墊',
                createdAt: Date.now() - 86400000
              },
              {
                id: 'exp-b3',
                title: '機場巴士與 T-money 儲值',
                category: '交通',
                amount: 45000,
                currency: 'KRW',
                rateToBase: 0.0056,
                paidBy: '朋友B',
                splitBetween: ['我', '朋友A', '朋友B'],
                date: '2026-12-27',
                note: '',
                createdAt: Date.now() - 3600000 * 4
              }
            ]
          }
        ]
      };
    }

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        if (!parsed || !Array.isArray(parsed.trips) || parsed.trips.length === 0) {
          return createDefaultState();
        }
        return parsed;
      } catch (e) {
        return createDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('本機儲存空間已滿，建議匯出 JSON 備份');
      }
    }

    function getActiveTrip() {
      return state.trips.find(t => t.id === state.activeTripId) || state.trips[0];
    }

    function fmtMoney(val) {
      return '$' + Number(val || 0).toLocaleString('en-US', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    }

    function fmtNum(val) {
      return Number(val || 0).toLocaleString('en-US', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    }

    function esc(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('opacity-0');
      el.classList.add('opacity-100');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.remove('opacity-100');
        el.classList.add('opacity-0');
      }, 2400);
    }

    function openConfirm(title, message, onOk) {
      document.getElementById('confirmTitle').textContent = title;
      document.getElementById('confirmMessage').textContent = message;
      confirmHandler = onOk;
      document.getElementById('confirmModal').classList.remove('hidden');
    }

    function closeConfirm() {
      document.getElementById('confirmModal').classList.add('hidden');
      confirmHandler = null;
    }

    // 計算結算結果與最少轉帳次數
    function computeSettlement(trip) {
      const paid = {};
      const owed = {};
      const net = {};

      trip.members.forEach(m => {
        paid[m] = 0;
        owed[m] = 0;
        net[m] = 0;
      });

      let totalSpent = 0;

      trip.expenses.forEach(exp => {
        const baseAmt = Number(exp.amount) * Number(exp.rateToBase);
        totalSpent += baseAmt;

        if (paid[exp.paidBy] === undefined) paid[exp.paidBy] = 0;
        paid[exp.paidBy] += baseAmt;

        const targets = exp.splitBetween && exp.splitBetween.length > 0 ? exp.splitBetween : trip.members;
        const share = baseAmt / targets.length;
        targets.forEach(p => {
          if (owed[p] === undefined) owed[p] = 0;
          owed[p] += share;
        });
      });

      const people = Array.from(new Set([...trip.members, ...Object.keys(paid), ...Object.keys(owed)]));
      people.forEach(p => {
        net[p] = (paid[p] || 0) - (owed[p] || 0);
      });

      const debtors = [];
      const creditors = [];
      people.forEach(p => {
        const rounded = Math.round(net[p] * 100) / 100;
        if (rounded < -0.009) debtors.push({ name: p, amount: -rounded });
        else if (rounded > 0.009) creditors.push({ name: p, amount: rounded });
      });

      debtors.sort((a, b) => b.amount - a.amount);
      creditors.sort((a, b) => b.amount - a.amount);

      const transfers = [];
      let i = 0, j = 0;
      while (i < debtors.length && j < creditors.length) {
        const amt = Math.min(debtors[i].amount, creditors[j].amount);
        if (amt > 0.009) {
          transfers.push({ from: debtors[i].name, to: creditors[j].name, amount: amt });
        }
        debtors[i].amount -= amt;
        creditors[j].amount -= amt;
        if (debtors[i].amount <= 0.009) i++;
        if (creditors[j].amount <= 0.009) j++;
      }

      return { totalSpent, people, paid, owed, net, transfers };
    }

    function switchTab(tab) {
      activeTab = tab;
      document.querySelectorAll('#mainTabs button').forEach(btn => {
        const isCurrent = btn.dataset.tab === tab;
        btn.classList.toggle('bg-[#f3df9e]', isCurrent);
        btn.classList.toggle('bg-[#fffdf8]', !isCurrent);
      });
      ['overview', 'expenses', 'settlement', 'rates', 'members'].forEach(id => {
        document.getElementById(`tab-${id}`).classList.toggle('hidden', id !== tab);
      });
      renderAll();
    }

    function renderOverview(trip, settlement) {
      document.getElementById('overviewTripTitle').textContent = trip.name;
      document.getElementById('overviewCurrencyTag').textContent = trip.baseCurrency;
      document.getElementById('overviewTotalSpent').textContent = `${fmtMoney(settlement.totalSpent)} ${trip.baseCurrency}`;
      document.getElementById('overviewCountMeta').textContent = `${trip.expenses.length} 筆 · ${trip.members.length} 人`;

      const balList = document.getElementById('overviewBalanceList');
      balList.innerHTML = '';
      settlement.people.forEach(p => {
        const v = settlement.net[p] || 0;
        const pos = v > 0.009;
        const neg = v < -0.009;
        const badge = pos
          ? `<span class="text-xs font-bold text-[#2e6f40]">應收 +${fmtMoney(v)}</span>`
          : neg
            ? `<span class="text-xs font-bold text-[#a83c32]">應付 -${fmtMoney(Math.abs(v))}</span>`
            : `<span class="text-xs font-bold text-[#6b625a]">已結清</span>`;
        const row = document.createElement('div');
        row.className = 'py-2.5 flex items-center justify-between tabular-nums';
        row.innerHTML = `<span class="text-sm font-bold">${esc(p)}</span>${badge}`;
        balList.appendChild(row);
      });

      const trList = document.getElementById('overviewTransferList');
      trList.innerHTML = '';
      if (settlement.transfers.length === 0) {
        trList.innerHTML = `<div class="journal-card p-4 text-center text-sm font-bold text-[#2e6f40] bg-[#e9f2e4]">目前帳務已結清，無需轉帳！</div>`;
      } else {
        settlement.transfers.forEach(t => {
          const card = document.createElement('div');
          card.className = 'journal-card px-4 py-3 flex items-center justify-between gap-2';
          card.innerHTML = `
            <div class="text-sm font-bold min-w-0 truncate">
              <span class="text-[#a83c32]">${esc(t.from)}</span>
              <span class="text-[#6b625a] font-normal mx-1.5">→</span>
              <span class="text-[#2e6f40]">${esc(t.to)}</span>
            </div>
            <span class="pill-btn bg-[#f3df9e] px-3 py-1 text-xs font-bold tabular-nums shrink-0">${fmtMoney(t.amount)} ${esc(trip.baseCurrency)}</span>
          `;
          trList.appendChild(card);
        });
      }
    }

    function renderExpenses(trip) {
      const filterBar = document.getElementById('categoryFilterBar');
      filterBar.innerHTML = '';
      ['全部', ...CATEGORIES].forEach(cat => {
        const isCurrent = activeCategoryFilter === cat;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `pill-btn px-3.5 py-1 text-xs font-bold whitespace-nowrap shrink-0 ${isCurrent ? 'bg-[#c5d6e6]' : 'bg-[#fffdf8]'}`;
        btn.textContent = cat;
        btn.addEventListener('click', () => {
          activeCategoryFilter = cat;
          renderExpenses(trip);
        });
        filterBar.appendChild(btn);
      });

      const list = activeCategoryFilter === '全部'
        ? trip.expenses
        : trip.expenses.filter(e => (e.category || '其他') === activeCategoryFilter);

      document.getElementById('expensesCountLabel').textContent = `顯示 ${list.length} / ${trip.expenses.length} 筆花費`;

      const container = document.getElementById('expenseCardsContainer');
      container.innerHTML = '';

      if (list.length === 0) {
        container.innerHTML = `<div class="journal-card p-8 text-center text-sm font-medium text-[#6b625a]">此分類目前沒有花費紀錄，點右上角「記一筆」開始吧！</div>`;
        return;
      }

      const sorted = [...list].sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
      sorted.forEach(exp => {
        const baseAmt = Number(exp.amount) * Number(exp.rateToBase);
        const isForeign = exp.currency !== trip.baseCurrency;
        const card = document.createElement('article');
        card.className = 'journal-card p-4 space-y-3';
        card.innerHTML = `
          <div class="flex items-start justify-between gap-3">
            <div class="space-y-1.5 min-w-0">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="inline-block pill-btn bg-[#c5d6e6] px-2.5 py-0.5 text-[11px] font-bold">${esc(exp.category || '其他')}</span>
                ${exp.date ? `<span class="text-[11px] font-semibold text-[#6b625a] tabular-nums">${esc(exp.date)}</span>` : ''}
              </div>
              <h3 class="text-base font-bold leading-snug break-words">${esc(exp.title)}</h3>
            </div>
            <div class="text-right tabular-nums shrink-0">
              <div class="text-base font-bold">${fmtMoney(baseAmt)} <span class="text-xs font-medium text-[#6b625a]">${esc(trip.baseCurrency)}</span></div>
              ${isForeign ? `<div class="text-xs text-[#6b625a] font-medium">${Number(exp.amount).toLocaleString()} ${esc(exp.currency)}</div>` : ''}
            </div>
          </div>

          <div class="text-xs text-[#6b625a] space-y-1 bg-[#f5efe4] rounded-xl p-2.5 border border-[#2b2623]/20">
            <p><strong class="text-[#2b2623]">付款：</strong>${esc(exp.paidBy)}</p>
            <p><strong class="text-[#2b2623]">分攤：</strong>${esc((exp.splitBetween || []).join('、'))}</p>
            ${isForeign ? `<p class="tabular-nums"><strong class="text-[#2b2623]">匯率：</strong>1 ${esc(exp.currency)} = ${exp.rateToBase} ${esc(trip.baseCurrency)}</p>` : ''}
            ${exp.note ? `<p><strong class="text-[#2b2623]">備註：</strong>${esc(exp.note)}</p>` : ''}
          </div>

          <div class="grid grid-cols-2 gap-2.5 pt-0.5">
            <button type="button" data-action="edit" class="pill-btn bg-[#c9dec1] hover:brightness-95 py-1.5 text-xs font-bold">編輯</button>
            <button type="button" data-action="delete" class="pill-btn bg-[#f0c9c4] hover:brightness-95 py-1.5 text-xs font-bold">刪除</button>
          </div>
        `;
        card.querySelector('[data-action="edit"]').addEventListener('click', () => openExpenseModal(exp));
        card.querySelector('[data-action="delete"]').addEventListener('click', () => {
          openConfirm('刪除花費紀錄', `確定要刪除「${exp.title}」嗎？`, () => {
            trip.expenses = trip.expenses.filter(x => x.id !== exp.id);
            saveState();
            renderAll();
            showToast('已刪除花費');
          });
        });
        container.appendChild(card);
      });
    }

    function renderSettlement(trip, settlement) {
      document.getElementById('settlementBaseLabel').textContent = `單位：${trip.baseCurrency}`;
      const tbody = document.getElementById('settlementTableBody');
      tbody.innerHTML = '';

      settlement.people.forEach(p => {
        const val = settlement.net[p] || 0;
        const pos = val > 0.009;
        const neg = val < -0.009;
        const color = pos ? 'text-[#2e6f40]' : neg ? 'text-[#a83c32]' : 'text-[#6b625a]';
        const prefix = pos ? '+' : neg ? '-' : '';
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td class="py-2.5 font-bold">${esc(p)}</td>
          <td class="py-2.5 text-right text-[#6b625a]">${fmtMoney(settlement.paid[p] || 0)}</td>
          <td class="py-2.5 text-right text-[#6b625a]">${fmtMoney(settlement.owed[p] || 0)}</td>
          <td class="py-2.5 text-right font-bold ${color}">${prefix}${fmtMoney(Math.abs(val))}</td>
        `;
        tbody.appendChild(tr);
      });

      const cards = document.getElementById('settlementTransferCards');
      cards.innerHTML = '';
      if (settlement.transfers.length === 0) {
        cards.innerHTML = `<div class="journal-card p-5 text-center text-sm font-bold text-[#2e6f40] bg-[#e9f2e4]">不需要轉帳，大家都已結清！</div>`;
      } else {
        settlement.transfers.forEach((t, idx) => {
          const el = document.createElement('div');
          el.className = 'journal-card p-4 flex items-center justify-between gap-2';
          el.innerHTML = `
            <div class="space-y-0.5 min-w-0">
              <span class="text-[11px] font-bold text-[#6b625a]">轉帳 ${idx + 1}</span>
              <p class="text-sm font-bold truncate">
                <span class="text-[#a83c32]">${esc(t.from)}</span> → <span class="text-[#2e6f40]">${esc(t.to)}</span>
              </p>
            </div>
            <span class="pill-btn bg-[#f3df9e] px-3.5 py-1 text-sm font-bold tabular-nums shrink-0">${fmtMoney(t.amount)} ${esc(trip.baseCurrency)}</span>
          `;
          cards.appendChild(el);
        });
      }
    }

    function renderRates(trip) {
      document.getElementById('baseCurrencySelect').value = trip.baseCurrency;
      const list = document.getElementById('ratesList');
      list.innerHTML = '';
      Object.entries(trip.currencies).forEach(([code, rate]) => {
        const isBase = code === trip.baseCurrency;
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-2 bg-[#f5efe4] journal-border rounded-2xl px-3.5 py-2.5';
        row.innerHTML = `
          <div class="flex items-center gap-2">
            <span class="text-sm font-bold">${esc(code)}</span>
            ${isBase ? `<span class="pill-btn bg-[#c5d6e6] px-2 py-0.5 text-[10px] font-bold">主幣別</span>` : ''}
          </div>
          <div class="flex items-center gap-2">
            <span class="text-xs font-bold tabular-nums">1 ${esc(code)} = ${rate} ${esc(trip.baseCurrency)}</span>
            ${isBase ? '' : `<button type="button" class="pill-btn bg-[#f0c9c4] w-7 h-7 flex items-center justify-center text-sm font-bold" title="移除">&times;</button>`}
          </div>
        `;
        if (!isBase) {
          row.querySelector('button').addEventListener('click', () => {
            delete trip.currencies[code];
            saveState();
            renderAll();
            showToast(`已移除 ${code}`);
          });
        }
        list.appendChild(row);
      });
    }

    function renderMembers(trip) {
      const list = document.getElementById('membersList');
      list.innerHTML = '';
      trip.members.forEach(m => {
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between bg-[#f5efe4] journal-border rounded-2xl px-4 py-2.5';
        row.innerHTML = `
          <span class="text-sm font-bold">${esc(m)}</span>
          <button type="button" class="pill-btn bg-[#f0c9c4] px-3 py-1 text-xs font-bold">移除</button>
        `;
        row.querySelector('button').addEventListener('click', () => {
          if (trip.members.length <= 1) {
            showToast('至少需要保留一位成員');
            return;
          }
          trip.members = trip.members.filter(x => x !== m);
          saveState();
          renderAll();
          showToast(`已移除「${m}」`);
        });
        list.appendChild(row);
      });
    }

    function renderAll() {
      const trip = getActiveTrip();
      if (!trip) return;
      document.getElementById('headerTripName').textContent = trip.name;

      const settlement = computeSettlement(trip);
      renderOverview(trip, settlement);
      renderExpenses(trip);
      renderSettlement(trip, settlement);
      renderRates(trip);
      renderMembers(trip);
    }

    // 旅程彈窗控制
    function openTripModal() {
      const trip = getActiveTrip();
      document.getElementById('renameTripInput').value = trip.name;
      const list = document.getElementById('tripModalList');
      list.innerHTML = '';
      state.trips.forEach(t => {
        const active = t.id === trip.id;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `w-full text-left px-3.5 py-2.5 journal-border rounded-2xl flex items-center justify-between transition ${active ? 'bg-[#f3df9e]' : 'bg-[#fffdf8] hover:bg-[#e8dfd0]/60'}`;
        btn.innerHTML = `
          <div class="min-w-0">
            <div class="text-sm font-bold truncate">${esc(t.name)}</div>
            <div class="text-[11px] font-medium text-[#6b625a]">${t.members.length} 人 · ${t.expenses.length} 筆 · ${esc(t.baseCurrency)}</div>
          </div>
          ${active ? '<span class="text-xs font-bold">使用中</span>' : ''}
        `;
        btn.addEventListener('click', () => {
          state.activeTripId = t.id;
          activeCategoryFilter = '全部';
          saveState();
          document.getElementById('tripModal').classList.add('hidden');
          renderAll();
          showToast(`已切換至「${t.name}」`);
        });
        list.appendChild(btn);
      });
      document.getElementById('tripModal').classList.remove('hidden');
    }

    // 花費彈窗控制
    function renderModalCategoryPills() {
      const wrap = document.getElementById('expCategoryPills');
      wrap.innerHTML = '';
      CATEGORIES.forEach(cat => {
        const active = selectedModalCategory === cat;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `pill-btn px-3 py-1 text-xs font-bold ${active ? 'bg-[#c5d6e6]' : 'bg-[#fffdf8]'}`;
        btn.textContent = cat;
        btn.addEventListener('click', () => {
          selectedModalCategory = cat;
          renderModalCategoryPills();
        });
        wrap.appendChild(btn);
      });
    }

    function updateExpenseBasePreview() {
      const trip = getActiveTrip();
      const amt = parseFloat(document.getElementById('expAmount').value) || 0;
      const rate = parseFloat(document.getElementById('expRate').value) || 0;
      document.getElementById('expBasePreview').textContent = `${fmtMoney(amt * rate)} ${trip.baseCurrency}`;
    }

    function openExpenseModal(existing = null) {
      const trip = getActiveTrip();
      editingExpenseId = existing ? existing.id : null;
      document.getElementById('expenseModalTitle').textContent = existing ? '編輯花費' : '新增花費';

      document.getElementById('expTitle').value = existing ? existing.title : '';
      document.getElementById('expAmount').value = existing ? existing.amount : '';
      document.getElementById('expDate').value = existing && existing.date ? existing.date : todayISO();
      document.getElementById('expNote').value = existing && existing.note ? existing.note : '';
      selectedModalCategory = existing ? (existing.category || '其他') : '餐飲';
      renderModalCategoryPills();

      const currSel = document.getElementById('expCurrency');
      currSel.innerHTML = '';
      Object.keys(trip.currencies).forEach(code => {
        const opt = document.createElement('option');
        opt.value = code;
        opt.textContent = code === trip.baseCurrency ? `${code} (主)` : code;
        currSel.appendChild(opt);
      });
      if (existing && !trip.currencies[existing.currency]) {
        const extra = document.createElement('option');
        extra.value = existing.currency;
        extra.textContent = existing.currency;
        currSel.appendChild(extra);
      }
      currSel.value = existing ? existing.currency : trip.baseCurrency;
      document.getElementById('expRate').value = existing ? existing.rateToBase : (trip.currencies[currSel.value] ?? 1);
      updateExpenseBasePreview();

      const paidSel = document.getElementById('expPaidBy');
      paidSel.innerHTML = '';
      trip.members.forEach(m => {
        const opt = document.createElement('option');
        opt.value = m;
        opt.textContent = m;
        paidSel.appendChild(opt);
      });
      if (existing && trip.members.includes(existing.paidBy)) {
        paidSel.value = existing.paidBy;
      }

      const splitWrap = document.getElementById('expSplitPills');
      splitWrap.innerHTML = '';
      const checkedSet = new Set(existing ? existing.splitBetween : trip.members);
      trip.members.forEach(m => {
        const label = document.createElement('label');
        label.className = 'pill-btn bg-[#f5efe4] px-3 py-1.5 text-xs font-bold inline-flex items-center gap-1.5 cursor-pointer select-none';
        label.innerHTML = `
          <input type="checkbox" name="modalSplit" value="${esc(m)}" ${checkedSet.has(m) ? 'checked' : ''} class="accent-[#2b2623]" />
          <span>${esc(m)}</span>
        `;
        splitWrap.appendChild(label);
      });

      document.getElementById('expenseModal').classList.remove('hidden');
    }

    function closeExpenseModal() {
      document.getElementById('expenseModal').classList.add('hidden');
      editingExpenseId = null;
    }

    // 報表 HTML 生成（手帳風格，同時供 PNG 截圖與 PDF 列印使用）
    function getSafeFilename(trip) {
      return trip.name.replace(/[\\/:*?"<>|\s]+/g, '-').replace(/^-|-$/g, '') || 'trip';
    }

    function buildExportReportHTML(trip, settlement) {
      const base = trip.baseCurrency;
      const expenses = [...trip.expenses].sort((a, b) => (a.createdAt || 0) - (b.createdAt || 0));
      const rateInfo = Object.entries(trip.currencies)
        .filter(([code]) => code !== base)
        .map(([code, r]) => `1 ${esc(code)} = ${r} ${esc(base)}`)
        .join(' · ') || '僅使用主幣別';

      const expenseRows = expenses.length === 0
        ? `<tr><td colspan="5" style="padding:14px;text-align:center;color:#6b625a;">目前沒有記帳紀錄</td></tr>`
        : expenses.map(exp => {
            const converted = Number(exp.amount) * Number(exp.rateToBase);
            return `
              <tr style="border-bottom:1px solid #d9d0c1;">
                <td style="padding:8px 6px;vertical-align:top;">
                  <div style="font-weight:700;color:#2b2623;">${esc(exp.title)}</div>
                  <div style="font-size:11px;color:#6b625a;margin-top:2px;">
                    <span style="display:inline-block;background:#c5d6e6;border:1px solid #2b2623;border-radius:999px;padding:0 7px;font-weight:700;margin-right:4px;">${esc(exp.category || '其他')}</span>
                    ${exp.date ? esc(exp.date) : ''}
                    ${exp.note ? ` · ${esc(exp.note)}` : ''}
                  </div>
                </td>
                <td style="padding:8px 6px;text-align:right;vertical-align:top;font-variant-numeric:tabular-nums;white-space:nowrap;">${esc(exp.currency)} ${fmtNum(exp.amount)}</td>
                <td style="padding:8px 6px;text-align:right;vertical-align:top;font-variant-numeric:tabular-nums;font-weight:700;white-space:nowrap;">${fmtNum(converted)}</td>
                <td style="padding:8px 6px;text-align:center;vertical-align:top;white-space:nowrap;">${esc(exp.paidBy)}</td>
                <td style="padding:8px 6px;vertical-align:top;font-size:12px;">${esc((exp.splitBetween || trip.members).join('、'))}</td>
              </tr>
            `;
          }).join('');

      const settlementRows = settlement.people.map(p => {
        const val = settlement.net[p] || 0;
        const pos = val > 0.009;
        const neg = val < -0.009;
        const color = pos ? '#2e6f40' : neg ? '#a83c32' : '#6b625a';
        const prefix = pos ? '+' : neg ? '-' : '';
        return `
          <tr style="border-bottom:1px solid #d9d0c1;">
            <td style="padding:8px;font-weight:700;">${esc(p)}</td>
            <td style="padding:8px;text-align:right;font-variant-numeric:tabular-nums;">${fmtNum(settlement.paid[p] || 0)}</td>
            <td style="padding:8px;text-align:right;font-variant-numeric:tabular-nums;">${fmtNum(settlement.owed[p] || 0)}</td>
            <td style="padding:8px;text-align:right;font-weight:700;font-variant-numeric:tabular-nums;color:${color};">${prefix}${fmtNum(Math.abs(val))}</td>
          </tr>
        `;
      }).join('');

      const transfersHtml = settlement.transfers.length === 0
        ? `<div style="text-align:center;font-weight:700;color:#2e6f40;padding:8px;">目前帳目已結清，無需轉帳！</div>`
        : settlement.transfers.map((t, idx) => `
            <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 10px;border-bottom:${idx < settlement.transfers.length - 1 ? '1px dashed #c8bfb0' : 'none'};">
              <div style="font-size:14px;font-weight:700;">
                <span style="color:#6b625a;margin-right:6px;">#${idx + 1}</span>
                <span style="color:#a83c32;">${esc(t.from)}</span>
                <span style="color:#6b625a;font-weight:500;margin:0 6px;">→ 支付給</span>
                <span style="color:#2e6f40;">${esc(t.to)}</span>
              </div>
              <div style="background:#f3df9e;border:2px solid #2b2623;border-radius:999px;padding:2px 12px;font-size:13px;font-weight:700;font-variant-numeric:tabular-nums;">
                ${esc(base)} ${fmtNum(t.amount)}
              </div>
            </div>
          `).join('');

      return `
        <div id="exportSheetCard" style="width:760px;background:#f5efe4;color:#2b2623;padding:28px;font-family:'Inter','Noto Sans TC',system-ui,sans-serif;border:2px solid #2b2623;border-radius:20px;">
          <!-- 報表表頭 -->
          <div class="avoid-break" style="background:#fffdf8;border:2px solid #2b2623;border-radius:16px;padding:18px 20px;margin-bottom:20px;display:flex;justify-content:space-between;align-items:flex-end;gap:12px;">
            <div>
              <span style="display:inline-block;background:#f3df9e;border:2px solid #2b2623;border-radius:999px;padding:2px 12px;font-size:11px;font-weight:700;margin-bottom:6px;">旅途分帳手帳 · 結算報表</span>
              <h1 style="font-size:24px;font-weight:800;margin:0;line-height:1.25;">${esc(trip.name)}</h1>
              <div style="font-size:12px;color:#6b625a;margin-top:6px;">成員：${esc(trip.members.join('、'))} · 主幣別：${esc(base)}</div>
              <div style="font-size:12px;color:#6b625a;margin-top:2px;">匯率：${rateInfo}</div>
            </div>
            <div style="text-align:right;white-space:nowrap;">
              <div style="font-size:12px;color:#6b625a;font-weight:600;">總花費金額</div>
              <div style="font-size:24px;font-weight:800;font-variant-numeric:tabular-nums;">${esc(base)} ${fmtNum(settlement.totalSpent)}</div>
              <div style="font-size:11px;color:#6b625a;margin-top:2px;">匯出日期：${todayISO()}</div>
            </div>
          </div>

          <!-- 一、記帳明細表格 -->
          <div style="margin-bottom:20px;">
            <div style="display:inline-block;background:#c5d6e6;border:2px solid #2b2623;border-radius:999px;padding:2px 12px;font-size:12px;font-weight:700;margin-bottom:8px;">一、記帳明細（共 ${expenses.length} 筆）</div>
            <div style="background:#fffdf8;border:2px solid #2b2623;border-radius:14px;overflow:hidden;">
              <table style="width:100%;border-collapse:collapse;font-size:13px;">
                <thead>
                  <tr style="background:#e8dfd0;border-bottom:2px solid #2b2623;">
                    <th style="padding:8px 6px;text-align:left;">項目</th>
                    <th style="padding:8px 6px;text-align:right;white-space:nowrap;">原幣金額</th>
                    <th style="padding:8px 6px;text-align:right;white-space:nowrap;">折合 ${esc(base)}</th>
                    <th style="padding:8px 6px;text-align:center;white-space:nowrap;">付款人</th>
                    <th style="padding:8px 6px;text-align:left;">分攤人</th>
                  </tr>
                </thead>
                <tbody>${expenseRows}</tbody>
              </table>
            </div>
          </div>

          <!-- 二、成員結算總覽表格 -->
          <div class="avoid-break" style="margin-bottom:20px;">
            <div style="display:inline-block;background:#c9dec1;border:2px solid #2b2623;border-radius:999px;padding:2px 12px;font-size:12px;font-weight:700;margin-bottom:8px;">二、成員結算總覽</div>
            <div style="background:#fffdf8;border:2px solid #2b2623;border-radius:14px;overflow:hidden;">
              <table style="width:100%;border-collapse:collapse;font-size:13px;">
                <thead>
                  <tr style="background:#e8dfd0;border-bottom:2px solid #2b2623;">
                    <th style="padding:8px;text-align:left;">成員</th>
                    <th style="padding:8px;text-align:right;">已墊付 (${esc(base)})</th>
                    <th style="padding:8px;text-align:right;">應負擔 (${esc(base)})</th>
                    <th style="padding:8px;text-align:right;">淨餘額 (${esc(base)})</th>
                  </tr>
                </thead>
                <tbody>${settlementRows}</tbody>
              </table>
            </div>
          </div>

          <!-- 三、最少轉帳建議 -->
          <div class="avoid-break">
            <div style="display:inline-block;background:#f3df9e;border:2px solid #2b2623;border-radius:999px;padding:2px 12px;font-size:12px;font-weight:700;margin-bottom:8px;">三、建議轉帳方式（最少次數）</div>
            <div style="background:#fffdf8;border:2px solid #2b2623;border-radius:14px;padding:6px 12px;">
              ${transfersHtml}
            </div>
          </div>
        </div>
      `;
    }

    // 匯出圖片 (PNG)：scale: 2 高清渲染 + 自動下載 + 彈窗預覽供手機長按儲存
    async function exportAsPng() {
      const trip = getActiveTrip();
      const settlement = computeSettlement(trip);
      latestPngFilename = `${getSafeFilename(trip)}-分帳報表.png`;

      const root = document.getElementById('printReportRoot');
      root.innerHTML = buildExportReportHTML(trip, settlement);
      root.classList.remove('hidden');
      root.style.position = 'fixed';
      root.style.left = '-9999px';
      root.style.top = '0';

      document.getElementById('backupModal').classList.add('hidden');
      showToast('正在產生高清報表圖片...');

      try {
        const target = root.querySelector('#exportSheetCard');
        const canvas = await html2canvas(target, {
          scale: 2,
          backgroundColor: '#f5efe4',
          useCORS: true
        });
        const dataUrl = canvas.toDataURL('image/png');
        latestPngBlob = await new Promise(resolve => canvas.toBlob(resolve, 'image/png'));

        // 先顯示預覽彈窗（解決手機直接下載無反應的問題）
        document.getElementById('pngPreviewImg').src = dataUrl;
        document.getElementById('pngPreviewModal').classList.remove('hidden');

        // 同時嘗試觸發下載
        const a = document.createElement('a');
        a.href = dataUrl;
        a.download = latestPngFilename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        showToast('圖片已產生！手機亦可長按預覽圖儲存');
      } catch (err) {
        showToast('產生圖片失敗，請改用「匯出 PDF」');
      } finally {
        root.classList.add('hidden');
        root.style.position = '';
        root.style.left = '';
        root.style.top = '';
      }
    }

    // 匯出 PDF：透過 @media print 樣式呼叫瀏覽器列印
    function exportAsPdf() {
      const trip = getActiveTrip();
      const settlement = computeSettlement(trip);
      const root = document.getElementById('printReportRoot');
      root.innerHTML = buildExportReportHTML(trip, settlement);
      document.getElementById('backupModal').classList.add('hidden');
      showToast('開啟列印視圖，請選「儲存為 PDF」');
      setTimeout(() => {
        window.print();
      }, 150);
    }

    // 匯出 JSON 備份
    function exportAsJson() {
      const trip = getActiveTrip();
      const safeName = getSafeFilename(trip);
      const blob = new Blob([JSON.stringify(trip, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `${safeName}.json`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
      showToast(`已匯出 ${safeName}.json`);
    }

    // 事件綁定
    document.querySelectorAll('#mainTabs button').forEach(btn => {
      btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });

    document.getElementById('headerExportPngBtn').addEventListener('click', exportAsPng);
    document.getElementById('headerExportPdfBtn').addEventListener('click', exportAsPdf);
    document.getElementById('settlementExportPngBtn').addEventListener('click', exportAsPng);
    document.getElementById('settlementExportPdfBtn').addEventListener('click', exportAsPdf);
    document.getElementById('modalExportPngBtn').addEventListener('click', exportAsPng);
    document.getElementById('modalExportPdfBtn').addEventListener('click', exportAsPdf);

    document.getElementById('overviewExportBtn').addEventListener('click', () => {
      document.getElementById('backupModal').classList.remove('hidden');
    });
    document.getElementById('openBackupModalBtn').addEventListener('click', () => {
      document.getElementById('backupModal').classList.remove('hidden');
    });
    document.getElementById('closeBackupModalBtn').addEventListener('click', () => {
      document.getElementById('backupModal').classList.add('hidden');
    });

    document.getElementById('closePngPreviewBtn').addEventListener('click', () => {
      document.getElementById('pngPreviewModal').classList.add('hidden');
    });
    document.getElementById('pngDownloadBtn').addEventListener('click', () => {
      const src = document.getElementById('pngPreviewImg').src;
      if (!src) return;
      const a = document.createElement('a');
      a.href = src;
      a.download = latestPngFilename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      showToast(`已下載 ${latestPngFilename}`);
    });
    document.getElementById('pngShareBtn').addEventListener('click', async () => {
      if (latestPngBlob && navigator.canShare) {
        const file = new File([latestPngBlob], latestPngFilename, { type: 'image/png' });
        if (navigator.canShare({ files: [file] })) {
          try {
            await navigator.share({
              files: [file],
              title: getActiveTrip().name,
              text: '旅途分帳手帳結算報表'
            });
            return;
          } catch (e) {}
        }
      }
      showToast('請長按上方圖片儲存至相簿，或點「下載 PNG」');
    });

    document.getElementById('exportJsonBtn').addEventListener('click', () => {
      document.getElementById('backupModal').classList.add('hidden');
      exportAsJson();
    });
    document.getElementById('importJsonBtn').addEventListener('click', () => {
      document.getElementById('backupModal').classList.add('hidden');
      document.getElementById('importFileInput').click();
    });

    document.getElementById('importFileInput').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const data = JSON.parse(String(reader.result));
          if (!data || !data.name || !Array.isArray(data.members) || !Array.isArray(data.expenses)) {
            showToast('JSON 格式不符，請選擇由本手帳匯出的檔案');
            return;
          }
          const importedTrip = {
            ...data,
            id: 'trip-' + Date.now()
          };
          state.trips.push(importedTrip);
          state.activeTripId = importedTrip.id;
          activeCategoryFilter = '全部';
          saveState();
          renderAll();
          showToast(`已匯入「${importedTrip.name}」`);
        } catch (err) {
          showToast('讀取檔案失敗，請確認是否為有效 JSON');
        }
      };
      reader.readAsText(file);
      e.target.value = '';
    });

    document.getElementById('openTripModalBtn').addEventListener('click', openTripModal);
    document.getElementById('closeTripModalBtn').addEventListener('click', () => document.getElementById('tripModal').classList.add('hidden'));

    document.getElementById('renameTripBtn').addEventListener('click', () => {
      const val = document.getElementById('renameTripInput').value.trim();
      if (!val) return;
      getActiveTrip().name = val;
      saveState();
      renderAll();
      openTripModal();
      showToast('已更新旅程名稱');
    });

    document.getElementById('deleteCurrentTripBtn').addEventListener('click', () => {
      if (state.trips.length <= 1) {
        showToast('至少需要保留一個旅程帳本');
        return;
      }
      const trip = getActiveTrip();
      openConfirm('刪除旅程帳本', `確定要永久刪除「${trip.name}」？建議先匯出 JSON 備份。`, () => {
        state.trips = state.trips.filter(t => t.id !== trip.id);
        state.activeTripId = state.trips[0].id;
        saveState();
        document.getElementById('tripModal').classList.add('hidden');
        renderAll();
        showToast('已刪除旅程帳本');
      });
    });

    document.getElementById('createTripForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('newTripNameInput').value.trim();
      const baseCurrency = document.getElementById('newTripBaseInput').value;
      const membersRaw = document.getElementById('newTripMembersInput').value;
      const members = Array.from(new Set(membersRaw.split(/[,，]/).map(s => s.trim()).filter(Boolean)));
      if (!name || members.length === 0) {
        showToast('請填寫旅程名稱與至少一位成員');
        return;
      }
      const currencies = { [baseCurrency]: 1 };
      if (baseCurrency !== 'HKD') currencies.HKD = 1;
      const newTrip = {
        id: 'trip-' + Date.now(),
        name,
        baseCurrency,
        members,
        currencies,
        expenses: []
      };
      state.trips.push(newTrip);
      state.activeTripId = newTrip.id;
      activeCategoryFilter = '全部';
      document.getElementById('newTripNameInput').value = '';
      saveState();
      document.getElementById('tripModal').classList.add('hidden');
      renderAll();
      showToast(`已建立「${name}」`);
    });

    document.getElementById('overviewQuickAddBtn').addEventListener('click', () => openExpenseModal());
    document.getElementById('expensesAddBtn').addEventListener('click', () => openExpenseModal());
    document.getElementById('closeExpenseModalBtn').addEventListener('click', closeExpenseModal);
    document.getElementById('cancelExpenseModalBtn').addEventListener('click', closeExpenseModal);

    document.getElementById('expCurrency').addEventListener('change', (e) => {
      const trip = getActiveTrip();
      document.getElementById('expRate').value = trip.currencies[e.target.value] ?? 1;
      updateExpenseBasePreview();
    });
    document.getElementById('expAmount').addEventListener('input', updateExpenseBasePreview);
    document.getElementById('expRate').addEventListener('input', updateExpenseBasePreview);

    document.getElementById('expSelectAllBtn').addEventListener('click', () => {
      document.querySelectorAll('input[name="modalSplit"]').forEach(cb => cb.checked = true);
    });
    document.getElementById('expClearAllBtn').addEventListener('click', () => {
      document.querySelectorAll('input[name="modalSplit"]').forEach(cb => cb.checked = false);
    });

    document.getElementById('expenseForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const trip = getActiveTrip();
      const title = document.getElementById('expTitle').value.trim();
      const amount = parseFloat(document.getElementById('expAmount').value);
      const currency = document.getElementById('expCurrency').value;
      const rateToBase = parseFloat(document.getElementById('expRate').value);
      const paidBy = document.getElementById('expPaidBy').value;
      const date = document.getElementById('expDate').value || todayISO();
      const note = document.getElementById('expNote').value.trim();
      const splitBetween = Array.from(document.querySelectorAll('input[name="modalSplit"]:checked')).map(cb => cb.value);

      if (!title || isNaN(amount) || amount <= 0 || isNaN(rateToBase) || rateToBase <= 0) {
        showToast('請填寫有效的金額與匯率');
        return;
      }
      if (splitBetween.length === 0) {
        showToast('請至少選擇一位分攤成員');
        return;
      }

      if (editingExpenseId) {
        const idx = trip.expenses.findIndex(x => x.id === editingExpenseId);
        if (idx !== -1) {
          trip.expenses[idx] = {
            ...trip.expenses[idx],
            title,
            category: selectedModalCategory,
            amount,
            currency,
            rateToBase,
            paidBy,
            splitBetween,
            date,
            note
          };
        }
        showToast('已更新花費紀錄');
      } else {
        trip.expenses.push({
          id: 'exp-' + Date.now(),
          title,
          category: selectedModalCategory,
          amount,
          currency,
          rateToBase,
          paidBy,
          splitBetween,
          date,
          note,
          createdAt: Date.now()
        });
        showToast('已新增花費');
      }

      saveState();
      closeExpenseModal();
      renderAll();
    });

    document.getElementById('baseCurrencySelect').addEventListener('change', (e) => {
      const trip = getActiveTrip();
      trip.baseCurrency = e.target.value;
      trip.currencies[e.target.value] = 1;
      saveState();
      renderAll();
      showToast(`已切換主幣別為 ${trip.baseCurrency}`);
    });

    document.getElementById('addRateForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const code = document.getElementById('rateCodeInput').value.trim().toUpperCase();
      const rate = parseFloat(document.getElementById('rateValueInput').value);
      if (!code || isNaN(rate) || rate <= 0) return;
      const trip = getActiveTrip();
      trip.currencies[code] = rate;
      document.getElementById('rateCodeInput').value = '';
      document.getElementById('rateValueInput').value = '';
      saveState();
      renderAll();
      showToast(`已更新 ${code} 匯率`);
    });

    document.getElementById('addMemberForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('memberNameInput').value.trim();
      if (!name) return;
      const trip = getActiveTrip();
      if (trip.members.includes(name)) {
        showToast('成員名稱已存在');
        return;
      }
      trip.members.push(name);
      document.getElementById('memberNameInput').value = '';
      saveState();
      renderAll();
      showToast(`已新增「${name}」`);
    });

    document.getElementById('confirmCancelBtn').addEventListener('click', closeConfirm);
    document.getElementById('confirmOkBtn').addEventListener('click', () => {
      if (confirmHandler) confirmHandler();
      closeConfirm();
    });

    // 初始化渲染
    renderAll();
  </script>
</body>
</html>