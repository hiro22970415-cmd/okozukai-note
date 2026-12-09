<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>おてつだい＆おこづかい帳</title>
  <!-- Tailwind CSS v3 -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans JP -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Google Identity Services & API Client (for Google Drive Sync) -->
  <script src="https://accounts.google.com/gsi/client" async defer></script>
  <script src="https://apis.google.com/js/api.js" async defer></script>

  <style>
    /* 全要素ボックスサイズ統一と横はみ出し完全防止 */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      overflow-y: auto;
      -webkit-text-size-adjust: 100%;
    }

    body {
      width: 100%;
      max-width: 100%;
      min-height: 100vh;
      min-height: 100dvh;
      overflow-x: hidden;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      margin: 0;
      padding: 0;
      font-family: 'Inter', 'Noto Sans JP', sans-serif;
      background-color: rgba(255, 251, 235, 0.65);
      color: #1e293b;
      -webkit-tap-highlight-color: transparent;
    }

    /* ===================================================================== */
    /* PC表示モード (body.mode-pc) と スマホ表示モード (body.mode-mobile) の比率制御 */
    /* ===================================================================== */
    body.mode-pc .layout-container {
      width: 100%;
      max-width: 64rem; /* 1024px */
      margin-left: auto;
      margin-right: auto;
      padding-left: 1rem;
      padding-right: 1rem;
    }

    body.mode-mobile .layout-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 0.625rem;
      padding-right: 0.625rem;
    }

    .flex-truncate-box {
      min-width: 0;
      flex: 1 1 0%;
    }

    /* タイトルサイズ調整 */
    body.mode-pc .app-title {
      font-size: 1.45rem;
      line-height: 1.25;
    }
    body.mode-mobile .app-title {
      font-size: clamp(0.95rem, 4.1vw, 1.2rem);
      line-height: 1.25;
      overflow-wrap: anywhere;
      word-break: break-word;
    }

    /* 2列均等グリッド（子供タブ・日別お手伝いボタン等） */
    .grid-2col-safe {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      width: 100%;
    }

    /* サマリー金額カードグリッド: PCは横4列、スマホは縦2x2列 */
    body.mode-pc .summary-grid-adaptive {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 0.75rem;
      width: 100%;
    }
    body.mode-mobile .summary-grid-adaptive {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 0.5rem;
      width: 100%;
    }

    /* カレンダー7列均等グリッド */
    .calendar-7col {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      width: 100%;
    }

    body.mode-pc .calendar-cell-height {
      min-height: 98px;
      padding: 0.5rem;
    }
    body.mode-mobile .calendar-cell-height {
      min-height: 66px;
      padding: 0.25rem;
    }

    /* 設定3タブ均等グリッド */
    .settings-3tab-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      width: 100%;
    }

    /* モーダル配置のPC / スマホ適応 */
    body.mode-pc .modal-backdrop {
      padding: 1rem;
      align-items: center;
      justify-content: center;
    }
    body.mode-mobile .modal-backdrop {
      padding: 0;
      align-items: flex-end;
      justify-content: center;
    }

    body.mode-pc .modal-panel {
      width: 100%;
      max-width: 34rem;
      border-radius: 1.5rem;
      max-height: 88vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    body.mode-mobile .modal-panel {
      width: 100%;
      max-width: 100%;
      border-radius: 1.5rem 1.5rem 0 0;
      max-height: 88dvh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .modal-scroll-body {
      flex: 1 1 auto;
      min-height: 0;
      overflow-y: auto;
      overflow-x: hidden;
      -webkit-overflow-scrolling: touch;
    }

    /* モーダル閉じるボタン（36px x 36px 厳密固定） */
    .modal-close-btn {
      width: 36px !important;
      height: 36px !important;
      min-width: 36px !important;
      min-height: 36px !important;
      max-width: 36px !important;
      max-height: 36px !important;
      flex: 0 0 36px !important;
      padding: 0 !important;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    input, select, button {
      max-width: 100%;
    }

    /* 画面モード切替ポップアップ通知アニメーション */
    @keyframes bannerSlideDown {
      0% {
        opacity: 0;
        transform: translate(-50%, -24px);
      }
      100% {
        opacity: 1;
        transform: translate(-50%, 0);
      }
    }
    .animate-banner {
      animation: bannerSlideDown 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* モーダルアニメーション */
    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(14px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-modal {
      animation: fadeInUp 0.18s ease-out forwards;
    }

    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="mode-mobile bg-amber-50/60 text-slate-800 flex flex-col">

  <!-- ===================================================================== -->
  <!-- 画面比率自動切替ポップアップ通知バナー -->
  <!-- ===================================================================== -->
  <div id="deviceSwitchBanner" class="fixed top-3 left-1/2 -translate-x-1/2 z-50 hidden w-[92%] max-w-sm animate-banner">
    <div class="bg-slate-900/95 text-white border border-slate-700 rounded-2xl px-4 py-3 shadow-2xl flex items-center justify-between gap-3 backdrop-blur-md">
      <div class="flex items-center gap-2.5 min-w-0">
        <div id="deviceBannerIconBox" class="w-8 h-8 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
          <i id="deviceBannerIcon" class="fa-solid fa-mobile-screen-button"></i>
        </div>
        <div class="min-w-0">
          <p id="deviceBannerTitle" class="text-xs sm:text-sm font-bold text-white leading-snug">スマートフォン用の画面に切り替えます</p>
          <p id="deviceBannerSub" class="text-[11px] text-slate-300 truncate">縦画面で見やすいレイアウトに自動調整しました</p>
        </div>
      </div>
      <button type="button" onclick="hideDeviceSwitchBanner()" aria-label="通知を閉じる" class="w-7 h-7 rounded-full bg-white/10 hover:bg-white/20 text-slate-300 flex items-center justify-center shrink-0 transition">
        <i class="fa-solid fa-xmark text-xs"></i>
      </button>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- PINロック画面オーバーレイ -->
  <!-- ===================================================================== -->
  <div id="pinLockOverlay" class="fixed inset-0 z-50 bg-slate-900/95 backdrop-blur-sm hidden flex-col items-center justify-center p-4 text-white overflow-y-auto">
    <div class="bg-slate-800 border border-slate-700 rounded-3xl p-5 sm:p-7 w-full max-w-sm shadow-2xl text-center my-auto">
      <div class="w-14 h-14 bg-amber-500/20 text-amber-400 rounded-full flex items-center justify-center mx-auto mb-3 text-xl">
        <i class="fa-solid fa-lock"></i>
      </div>
      <h2 class="text-lg sm:text-xl font-bold mb-1">保護者ロック</h2>
      <p class="text-xs sm:text-sm text-slate-400 mb-5">4桁の暗証番号を入力してください</p>
      
      <div id="pinDots" class="flex justify-center gap-4 mb-5">
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
      </div>
      <p id="pinErrorMsg" class="text-rose-400 text-xs h-4 mb-2 font-medium"></p>

      <div class="grid grid-cols-3 gap-2.5 max-w-[250px] mx-auto">
        <button type="button" onclick="enterPinDigit('1')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">1</button>
        <button type="button" onclick="enterPinDigit('2')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">2</button>
        <button type="button" onclick="enterPinDigit('3')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">3</button>
        <button type="button" onclick="enterPinDigit('4')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">4</button>
        <button type="button" onclick="enterPinDigit('5')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">5</button>
        <button type="button" onclick="enterPinDigit('6')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">6</button>
        <button type="button" onclick="enterPinDigit('7')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">7</button>
        <button type="button" onclick="enterPinDigit('8')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">8</button>
        <button type="button" onclick="enterPinDigit('9')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">9</button>
        <button type="button" onclick="clearPinInput()" class="h-12 sm:h-14 rounded-2xl bg-slate-800 hover:bg-slate-700 text-xs sm:text-sm text-slate-400 font-medium transition">クリア</button>
        <button type="button" onclick="enterPinDigit('0')" class="h-12 sm:h-14 rounded-2xl bg-slate-700/80 hover:bg-slate-600 active:scale-95 text-lg sm:text-xl font-semibold transition">0</button>
        <button type="button" onclick="backspacePinDigit()" class="h-12 sm:h-14 rounded-2xl bg-slate-800 hover:bg-slate-700 text-slate-300 transition flex items-center justify-center"><i class="fa-solid fa-delete-left"></i></button>
      </div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toastContainer" class="fixed bottom-4 left-1/2 -translate-x-1/2 sm:left-auto sm:translate-x-0 sm:right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full px-4 sm:px-0"></div>

  <!-- ===================================================================== -->
  <!-- ヘッダー -->
  <!-- ===================================================================== -->
  <header class="bg-white border-b border-amber-100 sticky top-0 z-30 shadow-sm w-full">
    <div class="layout-container py-2.5 flex items-center justify-between gap-1.5 sm:gap-2">
      <div class="flex items-center gap-2 flex-truncate-box">
        <div class="w-8 h-8 sm:w-10 sm:h-10 rounded-xl sm:rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 text-white flex items-center justify-center shadow-sm text-sm sm:text-lg shrink-0">
          <i class="fa-solid fa-coins"></i>
        </div>
        <div class="flex-truncate-box">
          <h1 class="app-title font-extrabold text-slate-800 truncate">おてつだい＆おこづかい帳</h1>
          <p class="pc-only-sub text-[11px] text-slate-500 hidden truncate">毎日の頑張りを記録して楽しくおこづかい管理</p>
        </div>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <!-- 表示比率手動切替ボタン（スマホ / PC） -->
        <button type="button" id="layoutToggleBtn" onclick="toggleDeviceLayoutManual()" title="画面表示モード切替（スマホ / PC）" class="flex items-center gap-1 px-2 py-2 rounded-xl text-xs font-bold bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200/80 transition shrink-0">
          <i id="layoutToggleIcon" class="fa-solid fa-mobile-screen-button"></i>
          <span id="layoutToggleLabel" class="text-[11px]">スマホ表示</span>
        </button>

        <!-- Google Drive 同期ステータスバッジ -->
        <button type="button" id="headerSyncBtn" onclick="openSettingsModal('sync')" title="データ同期・バックアップ設定" class="flex items-center gap-1.5 px-2.5 py-2 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 text-slate-700 transition shrink-0">
          <i id="syncStatusIcon" class="fa-brands fa-google-drive text-slate-500"></i>
          <span id="syncStatusText" class="pc-only-label hidden">ローカル保存</span>
        </button>

        <!-- ロックボタン（PIN有効時のみ表示） -->
        <button type="button" id="headerLockBtn" onclick="lockApp()" title="画面をロック" class="hidden p-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-700 transition shrink-0">
          <i class="fa-solid fa-lock"></i>
        </button>

        <!-- 設定ボタン -->
        <button type="button" id="headerSettingsBtn" onclick="openSettingsModal('general')" class="flex items-center gap-1 px-2.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold shadow-sm transition shrink-0">
          <i class="fa-solid fa-gear"></i>
          <span>設定</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- メインコンテンツ -->
  <!-- ===================================================================== -->
  <main class="flex-1 layout-container py-3 sm:py-5 space-y-3 sm:space-y-5">

    <!-- 子供切り替えタブ -->
    <section aria-label="子供の選択" class="grid-2col-safe gap-2 sm:gap-3">
      <button type="button" id="childTab0" onclick="selectChild(0)" class="relative flex items-center justify-center gap-1.5 sm:gap-2 py-2.5 px-2 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-sm border-2 min-w-0">
        <span class="w-6 h-6 sm:w-8 sm:h-8 rounded-full flex items-center justify-center text-xs sm:text-sm bg-white/80 shadow-inner shrink-0">
          <i class="fa-solid fa-child-reaching"></i>
        </span>
        <span id="childNameTab0" class="truncate">おにいちゃん</span>
      </button>

      <button type="button" id="childTab1" onclick="selectChild(1)" class="relative flex items-center justify-center gap-1.5 sm:gap-2 py-2.5 px-2 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-sm border-2 min-w-0">
        <span class="w-6 h-6 sm:w-8 sm:h-8 rounded-full flex items-center justify-center text-xs sm:text-sm bg-white/80 shadow-inner shrink-0">
          <i class="fa-solid fa-child-dress"></i>
        </span>
        <span id="childNameTab1" class="truncate">いもうと</span>
      </button>
    </section>

    <!-- 集計サマリーカード（スマホ: 2x2グリッド / PC: 横4列グリッド） -->
    <section id="summarySection" class="rounded-2xl sm:rounded-3xl p-3 sm:p-6 text-white shadow-md transition-colors duration-300">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3 sm:mb-4">
        <div class="flex items-center gap-1.5 sm:gap-2 min-w-0">
          <span id="summaryChildBadge" class="px-2 py-0.5 rounded-full bg-white/20 text-[11px] sm:text-xs font-bold shrink-0">おにいちゃん</span>
          <h2 id="summaryMonthTitle" class="font-bold text-sm sm:text-lg truncate">2026年12月の集計</h2>
        </div>
        <button type="button" onclick="openPayoutModal()" class="flex items-center gap-1.5 bg-white text-slate-800 hover:bg-amber-50 active:scale-95 px-2.5 py-1.5 sm:px-3.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm shadow-sm transition shrink-0">
          <i class="fa-solid fa-hand-holding-dollar text-emerald-600"></i>
          <span>おこづかいを渡す</span>
        </button>
      </div>

      <!-- アダプティブ金額カードグリッド -->
      <div class="summary-grid-adaptive">
        <!-- 今月のお手伝い合計 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20 min-w-0">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1 min-w-0">
            <i class="fa-solid fa-sparkles shrink-0"></i>
            <span class="truncate">今月のおてつだい合計</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthEarnedAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div id="monthTaskCount" class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">合計 0 回</div>
        </div>

        <!-- 今月渡した金額 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20 min-w-0">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1 min-w-0">
            <i class="fa-solid fa-circle-check shrink-0"></i>
            <span class="truncate">今月渡した金額</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthPaidAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div id="monthPayoutCount" class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">支給 0 回</div>
        </div>

        <!-- 今月の残高 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20 min-w-0">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1 min-w-0">
            <i class="fa-solid fa-scale-balanced shrink-0"></i>
            <span class="truncate">今月の残高</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthBalanceAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">今月分 − 支給分</div>
        </div>

        <!-- 通算の未払い残高 -->
        <div class="bg-slate-900/30 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/25 min-w-0">
          <div class="text-[11px] sm:text-xs text-amber-200 font-bold mb-0.5 flex items-center gap-1 min-w-0">
            <i class="fa-solid fa-piggy-bank shrink-0"></i>
            <span class="truncate">通算の未払い残高</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold text-amber-200 tracking-tight truncate">
            <span id="totalUnpaidBalance">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div id="totalStatsSub" class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">累計 0円 / 支給済 0円</div>
        </div>
      </div>
    </section>

    <!-- ビュー切り替えタブ（カレンダー / 渡した履歴一覧） -->
    <div class="flex items-center justify-between bg-white p-1.5 rounded-2xl border border-slate-200/80 shadow-sm">
      <div class="grid-2col-safe sm:flex gap-1.5 sm:w-auto">
        <button type="button" id="viewTabCalendar" onclick="switchView('calendar')" class="flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold transition truncate min-w-0">
          <i class="fa-regular fa-calendar-days shrink-0"></i>
          <span class="truncate">お手伝いカレンダー</span>
        </button>
        <button type="button" id="viewTabHistory" onclick="switchView('history')" class="flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold transition truncate min-w-0">
          <i class="fa-solid fa-clock-rotate-left shrink-0"></i>
          <span class="truncate">渡した履歴一覧</span>
        </button>
      </div>
      <div class="pc-only-hint hidden items-center gap-2 pr-3 text-xs text-slate-500 shrink-0">
        <i class="fa-solid fa-circle-info text-amber-500"></i>
        <span>日付をクリックしてお手伝いを記録できます</span>
      </div>
    </div>

    <!-- =================================================================== -->
    <!-- カレンダービュー -->
    <!-- =================================================================== -->
    <section id="calendarView" class="bg-white rounded-2xl sm:rounded-3xl border border-slate-200/80 shadow-sm overflow-hidden">
      <div class="p-2.5 sm:px-6 sm:py-4 border-b border-slate-100 flex items-center justify-between gap-1.5 bg-slate-50/60">
        <button type="button" onclick="changeMonth(-1)" class="px-2.5 py-2 sm:px-4 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 active:scale-95 text-slate-700 font-medium text-xs sm:text-sm shadow-sm transition flex items-center gap-1 shrink-0">
          <i class="fa-solid fa-chevron-left"></i>
          <span class="pc-only-label hidden">前月</span>
        </button>

        <div class="flex items-center gap-1.5 sm:gap-2 min-w-0">
          <h3 id="calendarMonthLabel" class="text-sm sm:text-xl font-extrabold text-slate-800 whitespace-nowrap">2026年 12月</h3>
          <button type="button" onclick="goToToday()" class="px-2 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-800 text-[11px] sm:text-xs font-bold transition shrink-0">
            今月
          </button>
        </div>

        <button type="button" onclick="changeMonth(1)" class="px-2.5 py-2 sm:px-4 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 active:scale-95 text-slate-700 font-medium text-xs sm:text-sm shadow-sm transition flex items-center gap-1 shrink-0">
          <span class="pc-only-label hidden">翌月</span>
          <i class="fa-solid fa-chevron-right"></i>
        </button>
      </div>

      <!-- 曜日ヘッダー（7列均等） -->
      <div class="calendar-7col border-b border-slate-100 bg-slate-50/40 text-center text-[11px] sm:text-xs font-bold py-2">
        <div class="text-rose-500">日</div>
        <div class="text-slate-600">月</div>
        <div class="text-slate-600">火</div>
        <div class="text-slate-600">水</div>
        <div class="text-slate-600">木</div>
        <div class="text-slate-600">金</div>
        <div class="text-sky-600">土</div>
      </div>

      <!-- カレンダーグリッド（7列均等） -->
      <div id="calendarGrid" class="calendar-7col divide-x divide-y divide-slate-100">
        <!-- JSで動的に生成 -->
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 渡した履歴ビュー -->
    <!-- =================================================================== -->
    <section id="historyView" class="hidden bg-white rounded-2xl sm:rounded-3xl border border-slate-200/80 shadow-sm p-3.5 sm:p-6 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2.5 border-b border-slate-100 pb-3.5">
        <div class="min-w-0">
          <h3 class="text-base sm:text-lg font-bold text-slate-800 flex items-center gap-2 min-w-0">
            <i class="fa-solid fa-wallet text-emerald-500 shrink-0"></i>
            <span class="truncate"><span id="historyChildTitle">おにいちゃん</span>のおこづかい支給履歴</span>
          </h3>
          <p class="text-xs text-slate-500 mt-0.5">これまでに渡したおこづかいの記録です</p>
        </div>
        <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
          <select id="historyFilterSelect" onchange="renderPayoutHistory()" class="rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-2 text-xs sm:text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amber-400">
            <option value="all">すべての期間</option>
            <option value="month">表示中の月のみ</option>
          </select>
          <button type="button" onclick="openPayoutModal()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold shadow-sm transition flex items-center gap-1.5 shrink-0">
            <i class="fa-solid fa-plus"></i>
            <span>記録を追加</span>
          </button>
        </div>
      </div>

      <div id="payoutHistoryList" class="space-y-2.5">
        <!-- JSで動的に生成 -->
      </div>
    </section>

  </main>

  <!-- フッター -->
  <footer class="layout-container py-5 text-center text-[11px] sm:text-xs text-slate-400">
    おてつだい＆おこづかい帳 — データは端末内およびGoogle Driveに保存できます
  </footer>

  <!-- ===================================================================== -->
  <!-- モーダル1: 日別お手伝い登録・編集モーダル -->
  <!-- ===================================================================== -->
  <div id="dayModal" class="modal-backdrop fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden">
    <div class="modal-panel bg-white shadow-2xl animate-modal">
      <div id="dayModalHeader" class="px-4 sm:px-5 py-3.5 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex-truncate-box">
          <div id="dayModalChildName" class="text-xs font-bold opacity-90 truncate">おにいちゃん</div>
          <h3 id="dayModalDateTitle" class="text-base sm:text-xl font-extrabold truncate">2026年12月6日 (日)</h3>
        </div>
        <button type="button" onclick="closeDayModal()" aria-label="閉じる" class="modal-close-btn rounded-full bg-white/20 hover:bg-white/30 text-white transition">
          <i class="fa-solid fa-xmark text-base leading-none"></i>
        </button>
      </div>

      <div class="modal-scroll-body p-4 sm:p-5 space-y-4">
        <div>
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="text-xs font-bold text-slate-500">タップしてお手伝いを追加</span>
            <button type="button" onclick="closeDayModal(); openSettingsModal('chores');" class="text-xs text-amber-600 hover:underline font-bold shrink-0">
              <i class="fa-solid fa-pen-to-square"></i> メニュー編集
            </button>
          </div>
          <div id="choreButtonsGrid" class="grid-2col-safe gap-2"></div>
        </div>

        <div class="border-t border-slate-100 pt-3.5">
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="text-xs font-bold text-slate-500">この日にやったお手伝い</span>
            <span class="text-xs sm:text-sm font-extrabold text-slate-800 shrink-0">
              合計: <span id="dayModalTotalAmount" class="text-amber-600 text-base">0</span> 円
            </span>
          </div>
          <div id="dayRecordedList" class="space-y-2"></div>
        </div>
      </div>

      <div class="px-4 sm:px-5 py-3 bg-slate-50 border-t border-slate-100 flex justify-end shrink-0">
        <button type="button" onclick="closeDayModal()" class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-sm transition">
          完了
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- モーダル2: おこづかいを渡す（支給登録・編集）モーダル -->
  <!-- ===================================================================== -->
  <div id="payoutModal" class="modal-backdrop fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden">
    <div class="modal-panel bg-white shadow-2xl animate-modal">
      <div class="px-4 sm:px-5 py-3.5 bg-emerald-600 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex items-center gap-2 min-w-0">
          <i class="fa-solid fa-hand-holding-dollar text-lg shrink-0"></i>
          <h3 id="payoutModalTitle" class="text-base sm:text-lg font-bold truncate">おこづかいを渡す</h3>
        </div>
        <button type="button" onclick="closePayoutModal()" aria-label="閉じる" class="modal-close-btn rounded-full bg-white/20 hover:bg-white/30 text-white transition">
          <i class="fa-solid fa-xmark text-base leading-none"></i>
        </button>
      </div>

      <form id="payoutForm" onsubmit="savePayout(event)" class="modal-scroll-body p-4 sm:p-5 space-y-3.5">
        <input type="hidden" id="payoutEditId" value="" />
        
        <div class="bg-emerald-50 border border-emerald-100 rounded-2xl p-3 flex items-center justify-between gap-2">
          <span class="text-xs font-bold text-emerald-800">対象のお子さま</span>
          <span id="payoutTargetChildName" class="text-sm font-extrabold text-emerald-700 truncate">おにいちゃん</span>
        </div>

        <div>
          <label for="payoutDate" class="block text-xs font-bold text-slate-600 mb-1">渡した日</label>
          <input type="date" id="payoutDate" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div>
          <div class="flex flex-wrap items-center justify-between gap-1 mb-1">
            <label for="payoutAmount" class="block text-xs font-bold text-slate-600">渡した金額（円）</label>
            <button type="button" onclick="fillUnpaidAmount()" class="text-xs text-emerald-600 hover:underline font-bold">
              未払い残高を入力 (<span id="payoutUnpaidHint">0</span>円)
            </button>
          </div>
          <div class="relative">
            <input type="number" id="payoutAmount" min="1" step="1" required placeholder="例: 300" class="w-full rounded-xl border border-slate-300 pl-3.5 pr-10 py-2.5 text-base font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            <span class="absolute right-3.5 top-1/2 -translate-y-1/2 text-sm font-bold text-slate-400">円</span>
          </div>
        </div>

        <div>
          <label for="payoutMemo" class="block text-xs font-bold text-slate-600 mb-1">メモ（任意）</label>
          <input type="text" id="payoutMemo" placeholder="例: 12月分のおこづかい" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div class="pt-2 flex gap-2.5">
          <button type="button" onclick="closePayoutModal()" class="flex-1 py-2.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-600 font-bold text-sm transition">
            キャンセル
          </button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow transition">
            保存する
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- モーダル3: 設定モーダル -->
  <!-- ===================================================================== -->
  <div id="settingsModal" class="modal-backdrop fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden">
    <div class="modal-panel bg-white shadow-2xl animate-modal">
      <div class="px-4 sm:px-5 py-3.5 bg-slate-800 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex items-center gap-2 min-w-0">
          <i class="fa-solid fa-gear text-amber-400 shrink-0"></i>
          <h3 class="text-base sm:text-lg font-bold truncate">アプリ設定</h3>
        </div>
        <button type="button" onclick="closeSettingsModal()" aria-label="閉じる" class="modal-close-btn rounded-full bg-white/15 hover:bg-white/25 text-white transition">
          <i class="fa-solid fa-xmark text-base leading-none"></i>
        </button>
      </div>

      <div class="settings-3tab-grid border-b border-slate-200 bg-slate-50 px-2 pt-2 gap-1 shrink-0">
        <button type="button" onclick="switchSettingsTab('general')" id="stab-general" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition min-w-0">
          <i class="fa-solid fa-children shrink-0"></i>
          <span class="truncate max-w-full">子供・ロック</span>
        </button>
        <button type="button" onclick="switchSettingsTab('chores')" id="stab-chores" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition min-w-0">
          <i class="fa-solid fa-broom shrink-0"></i>
          <span class="truncate max-w-full">お手伝いメニュー</span>
        </button>
        <button type="button" onclick="switchSettingsTab('sync')" id="stab-sync" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition min-w-0">
          <i class="fa-brands fa-google-drive shrink-0"></i>
          <span class="truncate max-w-full">Drive・保存</span>
        </button>
      </div>

      <div class="modal-scroll-body p-4 sm:p-5 space-y-5">
        <!-- タブ1: 子供の名前・テーマ・PINロック -->
        <div id="scontent-general" class="space-y-5">
          <div class="space-y-3">
            <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2 min-w-0">
              <span class="w-6 h-6 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center text-xs shrink-0"><i class="fa-solid fa-user-pen"></i></span>
              <span class="truncate">お子さまの名前・テーマカラー</span>
            </h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2 min-w-0">
                <label class="block text-xs font-bold text-slate-500">1人目のお名前</label>
                <input type="text" id="settingChildName0" maxlength="12" placeholder="例: おにいちゃん" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-400" />
                <div class="flex items-center gap-2 pt-0.5 min-w-0">
                  <span class="text-xs text-slate-500 shrink-0">カラー:</span>
                  <select id="settingChildColor0" class="flex-truncate-box rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium">
                    <option value="orange">オレンジ（元気）</option>
                    <option value="sky">スカイブルー（さわやか）</option>
                    <option value="emerald">エメラルド（やさしい）</option>
                    <option value="rose">ローズピンク（かわいい）</option>
                    <option value="violet">バイオレット（おしゃれ）</option>
                  </select>
                </div>
              </div>

              <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2 min-w-0">
                <label class="block text-xs font-bold text-slate-500">2人目のお名前</label>
                <input type="text" id="settingChildName1" maxlength="12" placeholder="例: いもうと" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-400" />
                <div class="flex items-center gap-2 pt-0.5 min-w-0">
                  <span class="text-xs text-slate-500 shrink-0">カラー:</span>
                  <select id="settingChildColor1" class="flex-truncate-box rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium">
                    <option value="sky">スカイブルー（さわやか）</option>
                    <option value="orange">オレンジ（元気）</option>
                    <option value="emerald">エメラルド（やさしい）</option>
                    <option value="rose">ローズピンク（かわいい）</option>
                    <option value="violet">バイオレット（おしゃれ）</option>
                  </select>
                </div>
              </div>
            </div>
            <div class="flex justify-end">
              <button type="button" onclick="saveChildrenSettings()" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs sm:text-sm font-bold shadow-sm transition">
                名前とカラーを保存
              </button>
            </div>
          </div>

          <hr class="border-slate-100" />

          <div class="space-y-3">
            <div class="flex items-center justify-between gap-3">
              <div class="flex-truncate-box">
                <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2 min-w-0">
                  <span class="w-6 h-6 rounded-lg bg-slate-200 text-slate-700 flex items-center justify-center text-xs shrink-0"><i class="fa-solid fa-shield-halved"></i></span>
                  <span class="truncate">保護者用4桁PINロック</span>
                </h4>
                <p class="text-xs text-slate-500 mt-0.5">子供が勝手に操作できないよう暗証番号を設定します</p>
              </div>
              <label class="relative inline-flex items-center cursor-pointer shrink-0">
                <input type="checkbox" id="settingPinEnabled" onchange="togglePinSettingUI()" class="sr-only peer" />
                <div class="w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-amber-500"></div>
              </label>
            </div>

            <div id="pinSettingFields" class="hidden p-3.5 rounded-2xl bg-slate-50 border border-slate-200 flex flex-wrap items-end gap-3">
              <div class="flex-truncate-box">
                <label class="block text-xs font-bold text-slate-600 mb-1">4桁の暗証番号（数字のみ）</label>
                <input type="password" id="settingPinCode" inputmode="numeric" pattern="[0-9]{4}" maxlength="4" placeholder="例: 1234" class="w-full max-w-[10rem] rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold tracking-widest focus:outline-none focus:ring-2 focus:ring-amber-400" />
              </div>
              <button type="button" onclick="savePinSettings()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold transition shrink-0">
                PINを保存
              </button>
            </div>
          </div>
        </div>

        <!-- タブ2: お手伝いメニュー管理 -->
        <div id="scontent-chores" class="hidden space-y-4">
          <div>
            <h4 class="font-bold text-sm text-slate-800">お手伝いメニューと金額の設定</h4>
            <p class="text-xs text-slate-500 mt-0.5">よくやるお手伝いの種類や単価を追加・編集・削除できます</p>
          </div>

          <form onsubmit="addOrUpdateChore(event)" class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200/80 space-y-3">
            <input type="hidden" id="editChoreId" value="" />
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
              <div class="sm:col-span-3">
                <label class="block text-[11px] font-bold text-slate-600 mb-1">アイコン</label>
                <select id="choreIconInput" class="w-full rounded-xl border border-slate-300 bg-white px-2.5 py-2 text-sm">
                  <option value="🥢">🥢 お箸・配膳</option>
                  <option value="🧽">🧽 テーブル拭き</option>
                  <option value="🧹">🧹 そうじ</option>
                  <option value="🛁">🛁 風呂掃除</option>
                  <option value="🧺">🧺 洗濯たたみ</option>
                  <option value="🐶">🐶 ペットの世話</option>
                  <option value="🌱">🌱 水やり</option>
                  <option value="👟">👟 靴ならべ</option>
                  <option value="🗑️">🗑️ ゴミ出し</option>
                  <option value="📚">📚 宿題・片付け</option>
                  <option value="⭐">⭐ その他</option>
                </select>
              </div>
              <div class="sm:col-span-5">
                <label class="block text-[11px] font-bold text-slate-600 mb-1">お手伝いの名前</label>
                <input type="text" id="choreNameInput" required maxlength="16" placeholder="例: 箸並べ" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-amber-400" />
              </div>
              <div class="sm:col-span-4">
                <label class="block text-[11px] font-bold text-slate-600 mb-1">金額（円）</label>
                <input type="number" id="chorePriceInput" required min="1" max="10000" step="1" placeholder="20" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-400" />
              </div>
            </div>
            <div class="flex flex-wrap justify-end gap-2">
              <button type="button" id="cancelChoreEditBtn" onclick="resetChoreForm()" class="hidden px-3 py-2 rounded-xl bg-white border border-slate-300 text-xs font-bold text-slate-600">
                キャンセル
              </button>
              <button type="submit" id="submitChoreBtn" class="w-full sm:w-auto px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold shadow-sm transition">
                <i class="fa-solid fa-plus mr-1"></i> メニューに追加
              </button>
            </div>
          </form>

          <div id="settingsChoreList" class="space-y-2"></div>
        </div>

        <!-- タブ3: Google Drive連携 & JSONバックアップ -->
        <div id="scontent-sync" class="hidden space-y-4">
          <div class="p-3.5 sm:p-4 rounded-2xl border border-sky-200 bg-sky-50/50 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-2.5 flex-truncate-box">
                <div class="w-9 h-9 rounded-xl bg-white shadow-sm flex items-center justify-center text-sky-600 text-lg shrink-0">
                  <i class="fa-brands fa-google-drive"></i>
                </div>
                <div class="flex-truncate-box">
                  <h4 class="font-bold text-sm text-slate-800 truncate">Google Drive 複数端末同期</h4>
                  <p class="text-xs text-slate-500">Google Drive専用領域にデータを保存・共有します</p>
                </div>
              </div>
              <span id="gdriveConnectionBadge" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-200 text-slate-600 shrink-0">未接続</span>
            </div>

            <div class="space-y-1.5">
              <label class="block text-xs font-bold text-slate-700">Google OAuth クライアントID（Webアプリケーション）</label>
              <div class="flex flex-col sm:flex-row gap-2">
                <input type="text" id="gdriveClientIdInput" placeholder="xxxxxxxxxxxx-xxxxxxxxxxxxxxxx.apps.googleusercontent.com" class="w-full flex-truncate-box rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-sky-400" />
                <button type="button" onclick="saveGdriveClientId()" class="w-full sm:w-auto px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold whitespace-nowrap transition shrink-0">
                  ID保存
                </button>
              </div>
              <p class="text-[11px] text-slate-500 leading-relaxed break-words">
                ※ 複数端末で同じGoogleアカウントとクライアントIDを使用すると、Google Drive上の <code class="bg-white px-1 rounded border">okozukai_app_data.json</code> を自動で読み書きして共有できます。
              </p>
            </div>

            <div class="flex flex-wrap items-center gap-2 pt-1">
              <button type="button" id="gdriveSignInBtn" onclick="handleGdriveSignIn()" class="w-full sm:w-auto px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold shadow-sm transition flex items-center justify-center gap-1.5">
                <i class="fa-brands fa-google"></i>
                <span>Googleでサインイン</span>
              </button>
              <button type="button" id="gdriveSignOutBtn" onclick="handleGdriveSignOut()" class="hidden px-3.5 py-2 rounded-xl bg-white border border-slate-300 hover:bg-slate-50 text-slate-700 text-xs font-bold transition">
                サインアウト
              </button>
              <button type="button" id="gdrivePullBtn" onclick="syncFromGoogleDrive(true)" class="hidden px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition flex items-center gap-1.5">
                <i class="fa-solid fa-cloud-arrow-down"></i>
                <span>Driveから読込</span>
              </button>
              <button type="button" id="gdrivePushBtn" onclick="syncToGoogleDrive(true)" class="hidden px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold transition flex items-center gap-1.5">
                <i class="fa-solid fa-cloud-arrow-up"></i>
                <span>Driveへ保存</span>
              </button>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-sky-200/70 text-xs">
              <label class="flex items-center gap-2 cursor-pointer font-medium text-slate-700 min-w-0">
                <input type="checkbox" id="gdriveAutoSyncCheck" onchange="toggleGdriveAutoSync()" class="rounded text-sky-600 focus:ring-sky-500 shrink-0" />
                <span class="truncate">変更時に自動でGoogle Driveへ保存する</span>
              </label>
              <span id="gdriveLastSyncLabel" class="text-[11px] text-slate-500 shrink-0">最終同期: なし</span>
            </div>
          </div>

          <div class="p-3.5 sm:p-4 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-3">
            <div>
              <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2 min-w-0">
                <i class="fa-solid fa-file-export text-slate-600 shrink-0"></i>
                <span class="truncate">ファイルでのバックアップ・復元（JSON）</span>
              </h4>
              <p class="text-xs text-slate-500 mt-0.5">別端末にJSONファイルを送ってデータを移行・共有することもできます</p>
            </div>

            <div class="flex flex-col sm:flex-row gap-2">
              <button type="button" onclick="exportJsonData()" class="w-full sm:w-auto flex-1 px-4 py-2.5 rounded-xl bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 text-xs font-bold shadow-sm transition flex items-center justify-center gap-1.5">
                <i class="fa-solid fa-download text-amber-600"></i>
                <span>JSONファイルを書き出し</span>
              </button>

              <label class="w-full sm:w-auto flex-1 px-4 py-2.5 rounded-xl bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 text-xs font-bold shadow-sm transition flex items-center justify-center gap-1.5 cursor-pointer">
                <i class="fa-solid fa-upload text-emerald-600"></i>
                <span>JSONファイルを読み込み</span>
                <input type="file" id="jsonImportInput" accept=".json,application/json" onchange="importJsonData(event)" class="hidden" />
              </label>
            </div>
          </div>
        </div>
      </div>

      <div class="px-4 sm:px-5 py-3 bg-slate-50 border-t border-slate-100 flex justify-end shrink-0">
        <button type="button" onclick="closeSettingsModal()" class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-sm font-bold transition">
          閉じる
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 確認ダイアログモーダル -->
  <!-- ===================================================================== -->
  <div id="confirmModal" class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl w-full max-w-sm p-5 shadow-2xl animate-modal space-y-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-triangle-exclamation"></i>
        </div>
        <h3 id="confirmModalTitle" class="font-bold text-base text-slate-800">確認</h3>
      </div>
      <p id="confirmModalMessage" class="text-sm text-slate-600 leading-relaxed">本当に実行しますか？</p>
      <div class="flex gap-2.5 pt-2">
        <button type="button" id="confirmCancelBtn" class="flex-1 py-2.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-600 text-sm font-bold transition">
          キャンセル
        </button>
        <button type="button" id="confirmOkBtn" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-bold shadow transition">
          削除する
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- アプリケーションロジック (JavaScript) -->
  <!-- ===================================================================== -->
  <script>
    // -------------------------------------------------------------------------
    // 端末判定（PC / スマホ）と画面比率自動切替・ポップアップ通知
    // -------------------------------------------------------------------------
    let currentDeviceMode = 'mobile'; // 'mobile' | 'pc'
    let bannerTimeoutId = null;

    function isMobileDeviceOrViewport() {
      const ua = navigator.userAgent || '';
      const isMobileUA = /iPhone|iPad|iPod|Android|Mobile|Windows Phone/i.test(ua);
      const isNarrowViewport = window.innerWidth < 768;
      return isMobileUA || isNarrowViewport;
    }

    function applyDeviceLayoutMode(mode, showNotification = false) {
      currentDeviceMode = mode;
      const body = document.body;
      const toggleIcon = document.getElementById('layoutToggleIcon');
      const toggleLabel = document.getElementById('layoutToggleLabel');

      if (mode === 'pc') {
        body.classList.remove('mode-mobile');
        body.classList.add('mode-pc');
        document.querySelectorAll('.pc-only-sub, .pc-only-label').forEach((el) => el.classList.remove('hidden'));
        document.querySelectorAll('.pc-only-hint').forEach((el) => {
          el.classList.remove('hidden');
          el.classList.add('flex');
        });
        if (toggleIcon) toggleIcon.className = 'fa-solid fa-desktop';
        if (toggleLabel) toggleLabel.textContent = 'PC表示';
      } else {
        body.classList.remove('mode-pc');
        body.classList.add('mode-mobile');
        document.querySelectorAll('.pc-only-sub, .pc-only-label').forEach((el) => el.classList.add('hidden'));
        document.querySelectorAll('.pc-only-hint').forEach((el) => {
          el.classList.add('hidden');
          el.classList.remove('flex');
        });
        if (toggleIcon) toggleIcon.className = 'fa-solid fa-mobile-screen-button';
        if (toggleLabel) toggleLabel.textContent = 'スマホ表示';
      }

      if (showNotification) {
        showDeviceSwitchBanner(mode);
      }
    }

    function showDeviceSwitchBanner(mode) {
      const banner = document.getElementById('deviceSwitchBanner');
      const iconBox = document.getElementById('deviceBannerIconBox');
      const icon = document.getElementById('deviceBannerIcon');
      const title = document.getElementById('deviceBannerTitle');
      const sub = document.getElementById('deviceBannerSub');

      if (!banner) return;

      if (mode === 'mobile') {
        iconBox.className = 'w-8 h-8 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0';
        icon.className = 'fa-solid fa-mobile-screen-button';
        title.textContent = 'スマートフォン用の画面に切り替えます';
        sub.textContent = '縦画面で見やすいレイアウトに最適化しました';
      } else {
        iconBox.className = 'w-8 h-8 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center shrink-0';
        icon.className = 'fa-solid fa-desktop';
        title.textContent = 'PC用の画面比率に切り替えました';
        sub.textContent = 'ワイド画面で見やすいレイアウトを表示しています';
      }

      banner.classList.remove('hidden');
      if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
      bannerTimeoutId = setTimeout(() => {
        hideDeviceSwitchBanner();
      }, 3800);
    }

    function hideDeviceSwitchBanner() {
      const banner = document.getElementById('deviceSwitchBanner');
      if (banner) banner.classList.add('hidden');
    }

    function toggleDeviceLayoutManual() {
      const nextMode = currentDeviceMode === 'mobile' ? 'pc' : 'mobile';
      applyDeviceLayoutMode(nextMode, true);
      renderAll();
    }

    // -------------------------------------------------------------------------
    // 定数・初期データ定義
    // -------------------------------------------------------------------------
    const STORAGE_KEY = 'okozukai_app_state_v1';
    const GDRIVE_FILE_NAME = 'okozukai_app_data.json';
    const GDRIVE_SCOPE = 'https://www.googleapis.com/auth/drive.appdata';

    const COLOR_THEMES = {
      orange: {
        tabActive: 'bg-orange-500 text-white border-orange-600 shadow-orange-200',
        tabInactive: 'bg-white text-slate-600 border-slate-200 hover:bg-orange-50',
        summaryBg: 'bg-gradient-to-br from-orange-500 to-amber-500',
        modalHeader: 'bg-gradient-to-r from-orange-500 to-amber-500',
        badgeBg: 'bg-orange-100 text-orange-800',
        accentText: 'text-orange-600'
      },
      sky: {
        tabActive: 'bg-sky-500 text-white border-sky-600 shadow-sky-200',
        tabInactive: 'bg-white text-slate-600 border-slate-200 hover:bg-sky-50',
        summaryBg: 'bg-gradient-to-br from-sky-500 to-blue-600',
        modalHeader: 'bg-gradient-to-r from-sky-500 to-blue-600',
        badgeBg: 'bg-sky-100 text-sky-800',
        accentText: 'text-sky-600'
      },
      emerald: {
        tabActive: 'bg-emerald-500 text-white border-emerald-600 shadow-emerald-200',
        tabInactive: 'bg-white text-slate-600 border-slate-200 hover:bg-emerald-50',
        summaryBg: 'bg-gradient-to-br from-emerald-500 to-teal-600',
        modalHeader: 'bg-gradient-to-r from-emerald-500 to-teal-600',
        badgeBg: 'bg-emerald-100 text-emerald-800',
        accentText: 'text-emerald-600'
      },
      rose: {
        tabActive: 'bg-rose-500 text-white border-rose-600 shadow-rose-200',
        tabInactive: 'bg-white text-slate-600 border-slate-200 hover:bg-rose-50',
        summaryBg: 'bg-gradient-to-br from-rose-500 to-pink-600',
        modalHeader: 'bg-gradient-to-r from-rose-500 to-pink-600',
        badgeBg: 'bg-rose-100 text-rose-800',
        accentText: 'text-rose-600'
      },
      violet: {
        tabActive: 'bg-violet-500 text-white border-violet-600 shadow-violet-200',
        tabInactive: 'bg-white text-slate-600 border-slate-200 hover:bg-violet-50',
        summaryBg: 'bg-gradient-to-br from-violet-500 to-purple-600',
        modalHeader: 'bg-gradient-to-r from-violet-500 to-purple-600',
        badgeBg: 'bg-violet-100 text-violet-800',
        accentText: 'text-violet-600'
      }
    };

    function createDefaultState() {
      return {
        version: 1,
        updatedAt: new Date().toISOString(),
        children: [
          { id: 'child_0', name: 'おにいちゃん', color: 'orange' },
          { id: 'child_1', name: 'いもうと', color: 'sky' }
        ],
        chores: [
          { id: 'chore_1', name: '箸並べ', price: 20, icon: '🥢' },
          { id: 'chore_2', name: 'テーブル拭き', price: 20, icon: '🧽' },
          { id: 'chore_3', name: 'そうじ', price: 40, icon: '🧹' },
          { id: 'chore_4', name: '風呂掃除', price: 40, icon: '🛁' }
        ],
        records: [],
        payouts: [],
        security: {
          pinEnabled: false,
          pinCode: '0000'
        },
        gdrive: {
          clientId: '',
          autoSync: true,
          lastSyncAt: null
        }
      };
    }

    let appState = loadState();
    let currentChildIndex = 0;
    let currentView = 'calendar';
    let currentYear = new Date().getFullYear();
    let currentMonth = new Date().getMonth();
    let selectedDateStr = null;
    let pinInputBuffer = '';

    let tokenClient = null;
    let gapiInited = false;
    let gisInited = false;
    let gdriveAccessToken = null;
    let gdriveFileId = null;

    // -------------------------------------------------------------------------
    // 初期化処理（端末判定＆画面比率切替を実行）
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      const detectedMobile = isMobileDeviceOrViewport();
      // スマホ判定時は「スマートフォン用の画面に切り替えます」ポップアップ通知を表示
      applyDeviceLayoutMode(detectedMobile ? 'mobile' : 'pc', detectedMobile);

      if (appState.security && appState.security.pinEnabled) {
        lockApp();
      }
      renderAll();
      initGoogleScripts();
    });

    // 画面リサイズ・回転時の自動追従
    let resizeTimer = null;
    window.addEventListener('resize', () => {
      clearTimeout(resizeTimer);
      resizeTimer = setTimeout(() => {
        const shouldBeMobile = isMobileDeviceOrViewport();
        const targetMode = shouldBeMobile ? 'mobile' : 'pc';
        if (targetMode !== currentDeviceMode) {
          applyDeviceLayoutMode(targetMode, targetMode === 'mobile');
          renderAll();
        }
      }, 250);
    });

    // -------------------------------------------------------------------------
    // ストレージ管理
    // -------------------------------------------------------------------------
    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        const def = createDefaultState();
        return {
          ...def,
          ...parsed,
          children: parsed.children && parsed.children.length === 2 ? parsed.children : def.children,
          chores: Array.isArray(parsed.chores) ? parsed.chores : def.chores,
          records: Array.isArray(parsed.records) ? parsed.records : [],
          payouts: Array.isArray(parsed.payouts) ? parsed.payouts : [],
          security: { ...def.security, ...(parsed.security || {}) },
          gdrive: { ...def.gdrive, ...(parsed.gdrive || {}) }
        };
      } catch (e) {
        console.error('Failed to load state:', e);
        return createDefaultState();
      }
    }

    function saveState(skipAutoSync = false) {
      appState.updatedAt = new Date().toISOString();
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        showToast('端末へのデータ保存に失敗しました', 'error');
      }

      if (!skipAutoSync && appState.gdrive.autoSync && gdriveAccessToken) {
        syncToGoogleDrive(false);
      }
    }

    // -------------------------------------------------------------------------
    // ユーティリティ関数
    // -------------------------------------------------------------------------
    function generateId(prefix = 'id') {
      return `${prefix}_${Date.now()}_${Math.random().toString(36).substring(2, 7)}`;
    }

    function formatDateYMD(year, monthZeroIndexed, day) {
      const m = String(monthZeroIndexed + 1).padStart(2, '0');
      const d = String(day).padStart(2, '0');
      return `${year}-${m}-${d}`;
    }

    function getTodayYMD() {
      const now = new Date();
      return formatDateYMD(now.getFullYear(), now.getMonth(), now.getDate());
    }

    function formatJapaneseDate(ymd) {
      const [y, m, d] = ymd.split('-').map(Number);
      const dateObj = new Date(y, m - 1, d);
      const weekdays = ['日', '月', '火', '水', '木', '金', '土'];
      return `${y}年${m}月${d}日 (${weekdays[dateObj.getDay()]})`;
    }

    function formatNumber(num) {
      return Number(num || 0).toLocaleString('ja-JP');
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const colors = {
        success: 'bg-slate-800 text-white border-slate-700',
        error: 'bg-rose-600 text-white border-rose-500',
        info: 'bg-sky-600 text-white border-sky-500'
      };
      const icons = {
        success: 'fa-circle-check text-emerald-400',
        error: 'fa-circle-exclamation text-white',
        info: 'fa-cloud text-white'
      };
      toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-2xl border shadow-lg text-xs sm:text-sm font-medium transition-all duration-300 transform translate-y-2 opacity-0 ${colors[type] || colors.success}`;
      toast.innerHTML = `<i class="fa-solid ${icons[type] || icons.success}"></i><span>${escapeHtml(message)}</span>`;
      container.appendChild(toast);

      requestAnimationFrame(() => {
        toast.classList.remove('translate-y-2', 'opacity-0');
      });

      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function showConfirmDialog(title, message, okText = '削除する', okColorClass = 'bg-rose-600 hover:bg-rose-700') {
      return new Promise((resolve) => {
        const modal = document.getElementById('confirmModal');
        document.getElementById('confirmModalTitle').textContent = title;
        document.getElementById('confirmModalMessage').textContent = message;
        const okBtn = document.getElementById('confirmOkBtn');
        const cancelBtn = document.getElementById('confirmCancelBtn');
        okBtn.textContent = okText;
        okBtn.className = `flex-1 py-2.5 rounded-xl text-white text-sm font-bold shadow transition ${okColorClass}`;

        modal.classList.remove('hidden');
        modal.classList.add('flex');

        const cleanup = (result) => {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
          okBtn.onclick = null;
          cancelBtn.onclick = null;
          resolve(result);
        };

        okBtn.onclick = () => cleanup(true);
        cancelBtn.onclick = () => cleanup(false);
      });
    }

    // -------------------------------------------------------------------------
    // 全体レンダリング
    // -------------------------------------------------------------------------
    function renderAll() {
      renderChildTabs();
      renderSummary();
      renderViewTabs();
      if (currentView === 'calendar') {
        renderCalendar();
      } else {
        renderPayoutHistory();
      }
      updateSecurityHeaderUI();
      updateSyncStatusHeaderUI();
    }

    function renderChildTabs() {
      [0, 1].forEach((idx) => {
        const child = appState.children[idx];
        const theme = COLOR_THEMES[child.color] || COLOR_THEMES.orange;
        const tabBtn = document.getElementById(`childTab${idx}`);
        const nameSpan = document.getElementById(`childNameTab${idx}`);
        nameSpan.textContent = child.name;

        if (idx === currentChildIndex) {
          tabBtn.className = `relative flex items-center justify-center gap-1.5 sm:gap-2 py-2.5 px-2 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-md border-2 min-w-0 ${theme.tabActive}`;
        } else {
          tabBtn.className = `relative flex items-center justify-center gap-1.5 sm:gap-2 py-2.5 px-2 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-sm border-2 min-w-0 ${theme.tabInactive}`;
        }
      });
    }

    function renderSummary() {
      const child = appState.children[currentChildIndex];
      const theme = COLOR_THEMES[child.color] || COLOR_THEMES.orange;

      const summarySection = document.getElementById('summarySection');
      summarySection.className = `rounded-2xl sm:rounded-3xl p-3 sm:p-6 text-white shadow-md transition-colors duration-300 ${theme.summaryBg}`;

      document.getElementById('summaryChildBadge').textContent = child.name;
      document.getElementById('summaryMonthTitle').textContent = `${currentYear}年${currentMonth + 1}月の集計`;

      const monthPrefix = `${currentYear}-${String(currentMonth + 1).padStart(2, '0')}`;

      const childRecords = appState.records.filter((r) => r.childIndex === currentChildIndex);
      const monthRecords = childRecords.filter((r) => r.date.startsWith(monthPrefix));

      const monthEarned = monthRecords.reduce((sum, r) => sum + Number(r.price), 0);
      const totalEarned = childRecords.reduce((sum, r) => sum + Number(r.price), 0);

      const childPayouts = appState.payouts.filter((p) => p.childIndex === currentChildIndex);
      const monthPayouts = childPayouts.filter((p) => p.date.startsWith(monthPrefix));

      const monthPaid = monthPayouts.reduce((sum, p) => sum + Number(p.amount), 0);
      const totalPaid = childPayouts.reduce((sum, p) => sum + Number(p.amount), 0);

      const monthBalance = monthEarned - monthPaid;
      const totalUnpaid = totalEarned - totalPaid;

      document.getElementById('monthEarnedAmount').textContent = formatNumber(monthEarned);
      document.getElementById('monthTaskCount').textContent = `合計 ${monthRecords.length} 回`;

      document.getElementById('monthPaidAmount').textContent = formatNumber(monthPaid);
      document.getElementById('monthPayoutCount').textContent = `支給 ${monthPayouts.length} 回`;

      document.getElementById('monthBalanceAmount').textContent = formatNumber(monthBalance);
      document.getElementById('totalUnpaidBalance').textContent = formatNumber(totalUnpaid);
      document.getElementById('totalStatsSub').textContent = `累計 ${formatNumber(totalEarned)}円 / 支給済 ${formatNumber(totalPaid)}円`;
    }

    function renderViewTabs() {
      const calBtn = document.getElementById('viewTabCalendar');
      const hisBtn = document.getElementById('viewTabHistory');
      const calSec = document.getElementById('calendarView');
      const hisSec = document.getElementById('historyView');

      if (currentView === 'calendar') {
        calBtn.className = 'flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-800 text-white shadow-sm transition truncate min-w-0';
        hisBtn.className = 'flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:bg-slate-100 transition truncate min-w-0';
        calSec.classList.remove('hidden');
        hisSec.classList.add('hidden');
      } else {
        hisBtn.className = 'flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-800 text-white shadow-sm transition truncate min-w-0';
        calBtn.className = 'flex items-center justify-center gap-1.5 px-2 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:bg-slate-100 transition truncate min-w-0';
        hisSec.classList.remove('hidden');
        calSec.classList.add('hidden');
      }
    }

    // -------------------------------------------------------------------------
    // 子供選択・月切り替え・ビュー切り替え
    // -------------------------------------------------------------------------
    function selectChild(index) {
      currentChildIndex = index;
      renderAll();
    }

    function switchView(viewName) {
      currentView = viewName;
      renderAll();
    }

    function changeMonth(delta) {
      currentMonth += delta;
      if (currentMonth < 0) {
        currentMonth = 11;
        currentYear--;
      } else if (currentMonth > 11) {
        currentMonth = 0;
        currentYear++;
      }
      renderAll();
    }

    function goToToday() {
      const now = new Date();
      currentYear = now.getFullYear();
      currentMonth = now.getMonth();
      renderAll();
    }

    // -------------------------------------------------------------------------
    // カレンダー描画
    // -------------------------------------------------------------------------
    function renderCalendar() {
      document.getElementById('calendarMonthLabel').textContent = `${currentYear}年 ${currentMonth + 1}月`;
      const grid = document.getElementById('calendarGrid');
      grid.innerHTML = '';

      const firstDayOfWeek = new Date(currentYear, currentMonth, 1).getDay();
      const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate();
      const todayYmd = getTodayYMD();

      const child = appState.children[currentChildIndex];
      const theme = COLOR_THEMES[child.color] || COLOR_THEMES.orange;

      const monthPrefix = `${currentYear}-${String(currentMonth + 1).padStart(2, '0')}`;
      const monthRecords = appState.records.filter(
        (r) => r.childIndex === currentChildIndex && r.date.startsWith(monthPrefix)
      );
      const recordsByDate = {};
      monthRecords.forEach((r) => {
        if (!recordsByDate[r.date]) recordsByDate[r.date] = [];
        recordsByDate[r.date].push(r);
      });

      const monthPayouts = appState.payouts.filter(
        (p) => p.childIndex === currentChildIndex && p.date.startsWith(monthPrefix)
      );
      const payoutsByDate = {};
      monthPayouts.forEach((p) => {
        payoutsByDate[p.date] = (payoutsByDate[p.date] || 0) + Number(p.amount);
      });

      for (let i = 0; i < firstDayOfWeek; i++) {
        const emptyCell = document.createElement('div');
        emptyCell.className = 'calendar-cell-height bg-slate-50/50 min-w-0';
        grid.appendChild(emptyCell);
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const ymd = formatDateYMD(currentYear, currentMonth, day);
        const dayOfWeek = new Date(currentYear, currentMonth, day).getDay();
        const isToday = ymd === todayYmd;
        const dayRecords = recordsByDate[ymd] || [];
        const dayTotal = dayRecords.reduce((sum, r) => sum + Number(r.price), 0);
        const dayPaid = payoutsByDate[ymd] || 0;

        const cell = document.createElement('button');
        cell.type = 'button';
        cell.onclick = () => openDayModal(ymd);

        let dateNumColor = 'text-slate-700';
        if (dayOfWeek === 0) dateNumColor = 'text-rose-500';
        if (dayOfWeek === 6) dateNumColor = 'text-sky-600';

        cell.className = `calendar-cell-height flex flex-col justify-between text-left transition hover:bg-amber-50/70 active:bg-amber-100/70 focus:outline-none relative group overflow-hidden min-w-0 ${
          isToday ? 'bg-amber-50/60 ring-2 ring-inset ring-amber-400' : 'bg-white'
        }`;

        let topHtml = `<div class="w-full flex items-center justify-between gap-0.5 min-w-0">
          <span class="text-[11px] sm:text-sm font-bold shrink-0 ${
            isToday
              ? 'w-5 h-5 sm:w-6 sm:h-6 rounded-full bg-amber-500 text-white flex items-center justify-center text-[10px] sm:text-sm'
              : dateNumColor
          }">${day}</span>`;

        if (dayPaid > 0) {
          topHtml += `<span title="おこづかい支給: ${formatNumber(dayPaid)}円" class="px-1 py-0.5 rounded bg-emerald-100 text-emerald-700 text-[8px] sm:text-[10px] font-extrabold leading-none truncate">
            済${formatNumber(dayPaid)}
          </span>`;
        }
        topHtml += `</div>`;

        let bottomHtml = '';
        if (dayRecords.length > 0) {
          const iconsPreview = dayRecords
            .slice(0, currentDeviceMode === 'pc' ? 3 : 2)
            .map((r) => r.icon || '⭐')
            .join('');
          const maxIcons = currentDeviceMode === 'pc' ? 3 : 2;
          const extraCount = dayRecords.length > maxIcons ? `+${dayRecords.length - maxIcons}` : '';

          bottomHtml = `
            <div class="w-full mt-0.5 space-y-0.5 min-w-0">
              <div class="text-[10px] sm:text-sm leading-none tracking-tighter truncate">
                ${iconsPreview}<span class="text-[8px] sm:text-[10px] text-slate-400 font-bold ml-0.5">${extraCount}</span>
              </div>
              <div class="w-full px-0.5 sm:px-1 py-0.5 rounded text-[9px] sm:text-xs font-extrabold text-center truncate ${theme.badgeBg}">
                +${formatNumber(dayTotal)}円
              </div>
            </div>
          `;
        } else {
          bottomHtml = `
            <div class="w-full flex justify-center opacity-0 group-hover:opacity-100 transition-opacity">
              <span class="text-[9px] sm:text-[10px] text-slate-400 font-medium">+ 追加</span>
            </div>
          `;
        }

        cell.innerHTML = topHtml + bottomHtml;
        grid.appendChild(cell);
      }

      const totalCells = firstDayOfWeek + daysInMonth;
      const remainder = totalCells % 7;
      if (remainder !== 0) {
        for (let i = 0; i < 7 - remainder; i++) {
          const emptyCell = document.createElement('div');
          emptyCell.className = 'calendar-cell-height bg-slate-50/50 min-w-0';
          grid.appendChild(emptyCell);
        }
      }
    }

    // -------------------------------------------------------------------------
    // 日別お手伝いモーダル操作
    // -------------------------------------------------------------------------
    function openDayModal(ymd) {
      selectedDateStr = ymd;
      const child = appState.children[currentChildIndex];
      const theme = COLOR_THEMES[child.color] || COLOR_THEMES.orange;

      const header = document.getElementById('dayModalHeader');
      header.className = `px-4 sm:px-5 py-3.5 text-white flex items-center justify-between gap-2 shrink-0 ${theme.modalHeader}`;

      document.getElementById('dayModalChildName').textContent = child.name;
      document.getElementById('dayModalDateTitle').textContent = formatJapaneseDate(ymd);

      renderChoreButtonsInModal();
      renderDayRecordedList();

      const modal = document.getElementById('dayModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDayModal() {
      const modal = document.getElementById('dayModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      selectedDateStr = null;
      renderAll();
    }

    function renderChoreButtonsInModal() {
      const grid = document.getElementById('choreButtonsGrid');
      grid.innerHTML = '';

      if (appState.chores.length === 0) {
        grid.innerHTML = `<div class="col-span-2 text-center py-4 text-xs text-slate-400">お手伝いメニューが登録されていません</div>`;
        return;
      }

      appState.chores.forEach((chore) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.onclick = () => addChoreRecord(chore);
        btn.className = 'flex items-center justify-between p-2 sm:p-3 rounded-2xl border-2 border-slate-200 hover:border-amber-400 hover:bg-amber-50/60 active:scale-95 transition text-left bg-white shadow-sm min-w-0';
        btn.innerHTML = `
          <div class="flex items-center gap-1.5 sm:gap-2 flex-truncate-box">
            <span class="text-base sm:text-xl shrink-0">${escapeHtml(chore.icon || '⭐')}</span>
            <span class="font-bold text-xs sm:text-sm text-slate-800 truncate">${escapeHtml(chore.name)}</span>
          </div>
          <span class="ml-1 px-1.5 sm:px-2 py-0.5 sm:py-1 rounded-lg bg-amber-100 text-amber-800 text-[10px] sm:text-xs font-extrabold shrink-0">
            +${formatNumber(chore.price)}円
          </span>
        `;
        grid.appendChild(btn);
      });
    }

    function renderDayRecordedList() {
      const list = document.getElementById('dayRecordedList');
      const totalSpan = document.getElementById('dayModalTotalAmount');

      const dayRecords = appState.records.filter(
        (r) => r.childIndex === currentChildIndex && r.date === selectedDateStr
      );

      const total = dayRecords.reduce((sum, r) => sum + Number(r.price), 0);
      totalSpan.textContent = formatNumber(total);

      if (dayRecords.length === 0) {
        list.innerHTML = `
          <div class="text-center py-5 bg-slate-50 rounded-2xl border border-dashed border-slate-200 text-xs text-slate-400">
            まだ記録がありません。上のボタンから追加してください。
          </div>
        `;
        return;
      }

      list.innerHTML = '';
      dayRecords.forEach((rec) => {
        const item = document.createElement('div');
        item.className = 'flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-50 border border-slate-200/80 min-w-0';
        item.innerHTML = `
          <div class="flex items-center gap-2 flex-truncate-box">
            <span class="text-base sm:text-lg shrink-0">${escapeHtml(rec.icon || '⭐')}</span>
            <span class="font-bold text-xs sm:text-sm text-slate-700 truncate">${escapeHtml(rec.choreName)}</span>
            <span class="text-xs font-extrabold text-amber-600 shrink-0">+${formatNumber(rec.price)}円</span>
          </div>
          <button type="button" onclick="deleteChoreRecord('${rec.id}')" title="取り消す" class="w-8 h-8 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition flex items-center justify-center shrink-0">
            <i class="fa-solid fa-trash-can text-sm"></i>
          </button>
        `;
        list.appendChild(item);
      });
    }

    function addChoreRecord(chore) {
      if (!selectedDateStr) return;
      appState.records.push({
        id: generateId('rec'),
        childIndex: currentChildIndex,
        date: selectedDateStr,
        choreId: chore.id,
        choreName: chore.name,
        price: Number(chore.price),
        icon: chore.icon || '⭐'
      });
      saveState();
      renderDayRecordedList();
      renderSummary();
    }

    function deleteChoreRecord(recordId) {
      appState.records = appState.records.filter((r) => r.id !== recordId);
      saveState();
      renderDayRecordedList();
      renderSummary();
    }

    // -------------------------------------------------------------------------
    // おこづかい支給（渡した記録）管理
    // -------------------------------------------------------------------------
    function getChildUnpaidBalance(childIndex) {
      const earned = appState.records
        .filter((r) => r.childIndex === childIndex)
        .reduce((sum, r) => sum + Number(r.price), 0);
      const paid = appState.payouts
        .filter((p) => p.childIndex === childIndex)
        .reduce((sum, p) => sum + Number(p.amount), 0);
      return Math.max(0, earned - paid);
    }

    function openPayoutModal(editPayoutId = null) {
      const child = appState.children[currentChildIndex];
      document.getElementById('payoutTargetChildName').textContent = child.name;

      const unpaid = getChildUnpaidBalance(currentChildIndex);
      document.getElementById('payoutUnpaidHint').textContent = formatNumber(unpaid);

      const editIdInput = document.getElementById('payoutEditId');
      const dateInput = document.getElementById('payoutDate');
      const amountInput = document.getElementById('payoutAmount');
      const memoInput = document.getElementById('payoutMemo');
      const titleEl = document.getElementById('payoutModalTitle');

      if (editPayoutId) {
        const target = appState.payouts.find((p) => p.id === editPayoutId);
        if (!target) return;
        titleEl.textContent = 'おこづかい支給記録の編集';
        editIdInput.value = target.id;
        dateInput.value = target.date;
        amountInput.value = target.amount;
        memoInput.value = target.memo || '';
      } else {
        titleEl.textContent = 'おこづかいを渡す';
        editIdInput.value = '';
        dateInput.value = getTodayYMD();
        amountInput.value = unpaid > 0 ? unpaid : '';
        memoInput.value = `${currentMonth + 1}月分のおこづかい`;
      }

      const modal = document.getElementById('payoutModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closePayoutModal() {
      const modal = document.getElementById('payoutModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function fillUnpaidAmount() {
      const unpaid = getChildUnpaidBalance(currentChildIndex);
      document.getElementById('payoutAmount').value = unpaid;
    }

    function savePayout(event) {
      event.preventDefault();
      const editId = document.getElementById('payoutEditId').value;
      const dateVal = document.getElementById('payoutDate').value;
      const amountVal = Number(document.getElementById('payoutAmount').value);
      const memoVal = document.getElementById('payoutMemo').value.trim();

      if (!dateVal || amountVal <= 0) {
        showToast('日付と正しい金額を入力してください', 'error');
        return;
      }

      if (editId) {
        const idx = appState.payouts.findIndex((p) => p.id === editId);
        if (idx !== -1) {
          appState.payouts[idx] = {
            ...appState.payouts[idx],
            date: dateVal,
            amount: amountVal,
            memo: memoVal
          };
          showToast('支給記録を更新しました');
        }
      } else {
        appState.payouts.push({
          id: generateId('pay'),
          childIndex: currentChildIndex,
          date: dateVal,
          amount: amountVal,
          memo: memoVal
        });
        showToast(`${formatNumber(amountVal)}円のおこづかいを記録しました`);
      }

      saveState();
      closePayoutModal();
      renderAll();
    }

    async function deletePayout(payoutId) {
      const ok = await showConfirmDialog(
        '支給記録の削除',
        'このおこづかい支給記録を削除してもよろしいですか？'
      );
      if (!ok) return;

      appState.payouts = appState.payouts.filter((p) => p.id !== payoutId);
      saveState();
      renderAll();
      showToast('支給記録を削除しました');
    }

    function renderPayoutHistory() {
      const child = appState.children[currentChildIndex];
      document.getElementById('historyChildTitle').textContent = child.name;

      const filterMode = document.getElementById('historyFilterSelect').value;
      const monthPrefix = `${currentYear}-${String(currentMonth + 1).padStart(2, '0')}`;

      let listData = appState.payouts.filter((p) => p.childIndex === currentChildIndex);
      if (filterMode === 'month') {
        listData = listData.filter((p) => p.date.startsWith(monthPrefix));
      }

      listData.sort((a, b) => b.date.localeCompare(a.date));

      const container = document.getElementById('payoutHistoryList');
      if (listData.length === 0) {
        container.innerHTML = `
          <div class="text-center py-8 bg-slate-50 rounded-2xl border border-dashed border-slate-200 text-slate-400 text-xs sm:text-sm">
            おこづかいを渡した記録はまだありません
          </div>
        `;
        return;
      }

      container.innerHTML = '';
      listData.forEach((item) => {
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-2 p-3 sm:p-4 rounded-2xl border border-slate-200 bg-slate-50/50 hover:bg-white transition min-w-0';
        row.innerHTML = `
          <div class="flex items-center gap-2.5 flex-truncate-box">
            <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
              <i class="fa-solid fa-yen-sign"></i>
            </div>
            <div class="flex-truncate-box">
              <div class="text-[11px] sm:text-xs font-bold text-slate-500 truncate">${escapeHtml(formatJapaneseDate(item.date))}</div>
              <div class="font-bold text-xs sm:text-sm text-slate-800 truncate mt-0.5">
                ${item.memo ? escapeHtml(item.memo) : '<span class="text-slate-400 font-normal">メモなし</span>'}
              </div>
            </div>
          </div>

          <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
            <span class="text-sm sm:text-lg font-extrabold text-emerald-600">${formatNumber(item.amount)}<span class="text-xs font-bold ml-0.5">円</span></span>
            <div class="flex items-center gap-0.5">
              <button type="button" onclick="openPayoutModal('${item.id}')" title="編集" class="p-1.5 sm:p-2 rounded-lg text-slate-400 hover:text-amber-600 hover:bg-amber-50 transition">
                <i class="fa-solid fa-pen text-xs sm:text-sm"></i>
              </button>
              <button type="button" onclick="deletePayout('${item.id}')" title="削除" class="p-1.5 sm:p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition">
                <i class="fa-solid fa-trash-can text-xs sm:text-sm"></i>
              </button>
            </div>
          </div>
        `;
        container.appendChild(row);
      });
    }

    // -------------------------------------------------------------------------
    // 設定モーダル管理
    // -------------------------------------------------------------------------
    function openSettingsModal(initialTab = 'general') {
      try {
        document.getElementById('settingChildName0').value = appState.children[0].name;
        document.getElementById('settingChildColor0').value = appState.children[0].color || 'orange';
        document.getElementById('settingChildName1').value = appState.children[1].name;
        document.getElementById('settingChildColor1').value = appState.children[1].color || 'sky';

        document.getElementById('settingPinEnabled').checked = !!appState.security.pinEnabled;
        document.getElementById('settingPinCode').value = appState.security.pinCode || '0000';
        togglePinSettingUI(false);

        document.getElementById('gdriveClientIdInput').value = appState.gdrive.clientId || '';
        document.getElementById('gdriveAutoSyncCheck').checked = !!appState.gdrive.autoSync;
        updateGdriveModalUI();

        renderSettingsChoreList();
        switchSettingsTab(initialTab);
      } catch (e) {
        console.error('openSettingsModal error:', e);
      }

      const modal = document.getElementById('settingsModal');
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }

    function closeSettingsModal() {
      const modal = document.getElementById('settingsModal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
      resetChoreForm();
      renderAll();
    }

    function switchSettingsTab(tabName) {
      ['general', 'chores', 'sync'].forEach((t) => {
        const btn = document.getElementById(`stab-${t}`);
        const content = document.getElementById(`scontent-${t}`);
        if (t === tabName) {
          btn.className = 'settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center bg-white text-slate-800 border-t border-x border-slate-200 -mb-px transition min-w-0';
          content.classList.remove('hidden');
        } else {
          btn.className = 'settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center text-slate-500 hover:text-slate-700 transition min-w-0';
          content.classList.add('hidden');
        }
      });
    }

    function saveChildrenSettings() {
      const name0 = document.getElementById('settingChildName0').value.trim() || 'おにいちゃん';
      const color0 = document.getElementById('settingChildColor0').value;
      const name1 = document.getElementById('settingChildName1').value.trim() || 'いもうと';
      const color1 = document.getElementById('settingChildColor1').value;

      appState.children[0].name = name0;
      appState.children[0].color = color0;
      appState.children[1].name = name1;
      appState.children[1].color = color1;

      saveState();
      renderAll();
      showToast('お子さまの設定を保存しました');
    }

    function togglePinSettingUI(autoSaveIfDisabled = true) {
      const enabled = document.getElementById('settingPinEnabled').checked;
      const fields = document.getElementById('pinSettingFields');
      if (enabled) {
        fields.classList.remove('hidden');
      } else {
        fields.classList.add('hidden');
        if (autoSaveIfDisabled) {
          appState.security.pinEnabled = false;
          saveState();
          updateSecurityHeaderUI();
          showToast('保護者PINロックを解除しました');
        }
      }
    }

    function savePinSettings() {
      const enabled = document.getElementById('settingPinEnabled').checked;
      const code = document.getElementById('settingPinCode').value.trim();
      if (enabled && !/^\d{4}$/.test(code)) {
        showToast('暗証番号は4桁の数字で入力してください', 'error');
        return;
      }
      appState.security.pinEnabled = enabled;
      appState.security.pinCode = code;
      saveState();
      updateSecurityHeaderUI();
      showToast('保護者PINロックを保存しました');
    }

    function updateSecurityHeaderUI() {
      const lockBtn = document.getElementById('headerLockBtn');
      if (appState.security.pinEnabled) {
        lockBtn.classList.remove('hidden');
      } else {
        lockBtn.classList.add('hidden');
      }
    }

    function renderSettingsChoreList() {
      const list = document.getElementById('settingsChoreList');
      list.innerHTML = '';

      if (appState.chores.length === 0) {
        list.innerHTML = `<div class="text-center py-6 text-xs text-slate-400">メニューがありません</div>`;
        return;
      }

      appState.chores.forEach((chore) => {
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-2 p-2.5 sm:p-3 rounded-xl border border-slate-200 bg-white min-w-0';
        row.innerHTML = `
          <div class="flex items-center gap-2.5 flex-truncate-box">
            <span class="text-xl shrink-0">${escapeHtml(chore.icon || '⭐')}</span>
            <div class="flex-truncate-box">
              <div class="font-bold text-sm text-slate-800 truncate">${escapeHtml(chore.name)}</div>
              <div class="text-xs font-bold text-amber-600">${formatNumber(chore.price)}円</div>
            </div>
          </div>
          <div class="flex items-center gap-1 shrink-0">
            <button type="button" onclick="startEditChore('${chore.id}')" class="p-2 rounded-lg text-slate-400 hover:text-amber-600 hover:bg-amber-50 transition" title="編集">
              <i class="fa-solid fa-pen"></i>
            </button>
            <button type="button" onclick="deleteChore('${chore.id}')" class="p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition" title="削除">
              <i class="fa-solid fa-trash-can"></i>
            </button>
          </div>
        `;
        list.appendChild(row);
      });
    }

    function addOrUpdateChore(event) {
      event.preventDefault();
      const editId = document.getElementById('editChoreId').value;
      const icon = document.getElementById('choreIconInput').value;
      const name = document.getElementById('choreNameInput').value.trim();
      const price = Number(document.getElementById('chorePriceInput').value);

      if (!name || price <= 0) {
        showToast('お手伝い名と金額を正しく入力してください', 'error');
        return;
      }

      if (editId) {
        const idx = appState.chores.findIndex((c) => c.id === editId);
        if (idx !== -1) {
          appState.chores[idx] = { ...appState.chores[idx], icon, name, price };
          showToast('お手伝いメニューを更新しました');
        }
      } else {
        appState.chores.push({
          id: generateId('chore'),
          icon,
          name,
          price
        });
        showToast('新しいお手伝いを追加しました');
      }

      saveState();
      resetChoreForm();
      renderSettingsChoreList();
    }

    function startEditChore(choreId) {
      const chore = appState.chores.find((c) => c.id === choreId);
      if (!chore) return;
      document.getElementById('editChoreId').value = chore.id;
      document.getElementById('choreIconInput').value = chore.icon || '⭐';
      document.getElementById('choreNameInput').value = chore.name;
      document.getElementById('chorePriceInput').value = chore.price;
      document.getElementById('submitChoreBtn').innerHTML = '<i class="fa-solid fa-check mr-1"></i> 更新する';
      document.getElementById('cancelChoreEditBtn').classList.remove('hidden');
    }

    function resetChoreForm() {
      document.getElementById('editChoreId').value = '';
      document.getElementById('choreIconInput').value = '🥢';
      document.getElementById('choreNameInput').value = '';
      document.getElementById('chorePriceInput').value = '';
      document.getElementById('submitChoreBtn').innerHTML = '<i class="fa-solid fa-plus mr-1"></i> メニューに追加';
      document.getElementById('cancelChoreEditBtn').classList.add('hidden');
    }

    async function deleteChore(choreId) {
      const ok = await showConfirmDialog(
        'お手伝いメニューの削除',
        'このメニューを削除しますか？（※これまでのカレンダー記録は消えません）'
      );
      if (!ok) return;

      appState.chores = appState.chores.filter((c) => c.id !== choreId);
      saveState();
      renderSettingsChoreList();
      showToast('メニューを削除しました');
    }

    // -------------------------------------------------------------------------
    // 保護者PINロック操作
    // -------------------------------------------------------------------------
    function lockApp() {
      if (!appState.security.pinEnabled) return;
      pinInputBuffer = '';
      updatePinDots();
      document.getElementById('pinErrorMsg').textContent = '';
      const overlay = document.getElementById('pinLockOverlay');
      overlay.classList.remove('hidden');
      overlay.classList.add('flex');
    }

    function enterPinDigit(digit) {
      if (pinInputBuffer.length >= 4) return;
      pinInputBuffer += digit;
      updatePinDots();

      if (pinInputBuffer.length === 4) {
        setTimeout(() => {
          if (pinInputBuffer === appState.security.pinCode) {
            const overlay = document.getElementById('pinLockOverlay');
            overlay.classList.add('hidden');
            overlay.classList.remove('flex');
            pinInputBuffer = '';
            updatePinDots();
          } else {
            document.getElementById('pinErrorMsg').textContent = '暗証番号が違います';
            pinInputBuffer = '';
            updatePinDots();
          }
        }, 120);
      }
    }

    function backspacePinDigit() {
      pinInputBuffer = pinInputBuffer.slice(0, -1);
      document.getElementById('pinErrorMsg').textContent = '';
      updatePinDots();
    }

    function clearPinInput() {
      pinInputBuffer = '';
      document.getElementById('pinErrorMsg').textContent = '';
      updatePinDots();
    }

    function updatePinDots() {
      const dots = document.getElementById('pinDots').children;
      for (let i = 0; i < 4; i++) {
        if (i < pinInputBuffer.length) {
          dots[i].className = 'w-3.5 h-3.5 rounded-full bg-amber-400 border-2 border-amber-400 transition-colors';
        } else {
          dots[i].className = 'w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors';
        }
      }
    }

    // -------------------------------------------------------------------------
    // JSON エクスポート / インポート
    // -------------------------------------------------------------------------
    function exportJsonData() {
      try {
        const dataStr = JSON.stringify(appState, null, 2);
        const blob = new Blob([dataStr], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        const dateTag = getTodayYMD().replace(/-/g, '');
        a.href = url;
        a.download = `okozukai_backup_${dateTag}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('JSONバックアップファイルを書き出しました');
      } catch (e) {
        showToast('書き出しに失敗しました', 'error');
      }
    }

    function importJsonData(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = async (e) => {
        try {
          const imported = JSON.parse(e.target.result);
          if (!imported || !Array.isArray(imported.children) || !Array.isArray(imported.records)) {
            showToast('無効なデータファイルです', 'error');
            return;
          }

          const ok = await showConfirmDialog(
            'データの読み込み確認',
            '現在のデータを選択したJSONファイルの内容で上書きしますか？',
            '読み込む',
            'bg-emerald-600 hover:bg-emerald-700'
          );

          if (ok) {
            const currentGdrive = appState.gdrive;
            appState = {
              ...createDefaultState(),
              ...imported,
              gdrive: { ...currentGdrive, ...(imported.gdrive || {}) }
            };
            saveState();
            renderAll();
            closeSettingsModal();
            showToast('JSONデータを読み込みました');
          }
        } catch (err) {
          showToast('JSONファイルの解析に失敗しました', 'error');
        } finally {
          event.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    // -------------------------------------------------------------------------
    // Google Drive API 連携（複数端末同期）
    // -------------------------------------------------------------------------
    function initGoogleScripts() {
      const checkInterval = setInterval(() => {
        if (typeof gapi !== 'undefined' && !gapiInited) {
          gapi.load('client', async () => {
            try {
              await gapi.client.init({
                discoveryDocs: ['https://www.googleapis.com/discovery/v1/apis/drive/v3/rest']
              });
              gapiInited = true;
            } catch (e) {
              console.warn('GAPI init warning:', e);
            }
          });
        }
        if (typeof google !== 'undefined' && google.accounts && !gisInited) {
          gisInited = true;
        }
        if (gapiInited && gisInited) {
          clearInterval(checkInterval);
        }
      }, 500);
    }

    function saveGdriveClientId() {
      const clientId = document.getElementById('gdriveClientIdInput').value.trim();
      appState.gdrive.clientId = clientId;
      saveState(true);
      showToast('GoogleクライアントIDを保存しました');
    }

    function toggleGdriveAutoSync() {
      appState.gdrive.autoSync = document.getElementById('gdriveAutoSyncCheck').checked;
      saveState(true);
    }

    function handleGdriveSignIn() {
      const clientId = appState.gdrive.clientId || document.getElementById('gdriveClientIdInput').value.trim();
      if (!clientId) {
        showToast('先にGoogle OAuthクライアントIDを入力・保存してください', 'error');
        return;
      }
      appState.gdrive.clientId = clientId;
      saveState(true);

      if (!gisInited || !gapiInited) {
        showToast('Google APIライブラリを読み込み中です。数秒後にお試しください', 'info');
        return;
      }

      try {
        tokenClient = google.accounts.oauth2.initTokenClient({
          client_id: clientId,
          scope: GDRIVE_SCOPE,
          callback: async (tokenResponse) => {
            if (tokenResponse && tokenResponse.access_token) {
              gdriveAccessToken = tokenResponse.access_token;
              gapi.client.setToken({ access_token: gdriveAccessToken });
              updateGdriveModalUI();
              updateSyncStatusHeaderUI();
              showToast('Google Driveに接続しました');
              await initialSyncWithGoogleDrive();
            }
          }
        });
        tokenClient.requestAccessToken({ prompt: 'consent' });
      } catch (e) {
        console.error(e);
        showToast('Google認証の開始に失敗しました。クライアントIDを確認してください', 'error');
      }
    }

    function handleGdriveSignOut() {
      if (gdriveAccessToken && typeof google !== 'undefined') {
        google.accounts.oauth2.revoke(gdriveAccessToken, () => {});
      }
      gdriveAccessToken = null;
      gdriveFileId = null;
      if (typeof gapi !== 'undefined' && gapi.client) {
        gapi.client.setToken(null);
      }
      updateGdriveModalUI();
      updateSyncStatusHeaderUI();
      showToast('Google Driveからサインアウトしました');
    }

    async function findGdriveDataFile() {
      const res = await gapi.client.drive.files.list({
        spaces: 'appDataFolder',
        fields: 'files(id, name, modifiedTime)',
        q: `name = '${GDRIVE_FILE_NAME}' and trashed = false`
      });
      const files = res.result.files;
      if (files && files.length > 0) {
        gdriveFileId = files[0].id;
        return files[0];
      }
      return null;
    }

    async function initialSyncWithGoogleDrive() {
      try {
        const remoteFile = await findGdriveDataFile();
        if (remoteFile) {
          const res = await gapi.client.drive.files.get({
            fileId: remoteFile.id,
            alt: 'media'
          });
          const remoteData = typeof res.body === 'string' ? JSON.parse(res.body) : res.result;
          if (remoteData && remoteData.updatedAt) {
            const localTime = new Date(appState.updatedAt || 0).getTime();
            const remoteTime = new Date(remoteData.updatedAt || 0).getTime();
            if (remoteTime > localTime) {
              const keepClientId = appState.gdrive.clientId;
              appState = {
                ...createDefaultState(),
                ...remoteData,
                gdrive: {
                  ...appState.gdrive,
                  ...(remoteData.gdrive || {}),
                  clientId: keepClientId,
                  lastSyncAt: new Date().toISOString()
                }
              };
              saveState(true);
              renderAll();
              updateGdriveModalUI();
              showToast('Google Driveから最新データを読み込みました', 'info');
            } else {
              await syncToGoogleDrive(false);
            }
          }
        } else {
          await syncToGoogleDrive(false);
        }
      } catch (e) {
        console.error('Initial sync error:', e);
        showToast('Google Driveとの初回同期中にエラーが発生しました', 'error');
      }
    }

    async function syncFromGoogleDrive(notify = true) {
      if (!gdriveAccessToken) return;
      try {
        const remoteFile = await findGdriveDataFile();
        if (!remoteFile) {
          if (notify) showToast('Google Drive上に保存データが見つかりませんでした', 'info');
          return;
        }
        const res = await gapi.client.drive.files.get({
          fileId: remoteFile.id,
          alt: 'media'
        });
        const remoteData = typeof res.body === 'string' ? JSON.parse(res.body) : res.result;
        if (remoteData && Array.isArray(remoteData.children)) {
          const keepClientId = appState.gdrive.clientId;
          appState = {
            ...createDefaultState(),
            ...remoteData,
            gdrive: {
              ...appState.gdrive,
              ...(remoteData.gdrive || {}),
              clientId: keepClientId,
              lastSyncAt: new Date().toISOString()
            }
          };
          saveState(true);
          renderAll();
          updateGdriveModalUI();
          if (notify) showToast('Google Driveからデータを読み込みました');
        }
      } catch (e) {
        console.error('Drive pull error:', e);
        if (notify) showToast('Google Driveからの読み込みに失敗しました', 'error');
      }
    }

    async function syncToGoogleDrive(notify = true) {
      if (!gdriveAccessToken) return;
      try {
        if (!gdriveFileId) {
          await findGdriveDataFile();
        }

        const nowIso = new Date().toISOString();
        appState.gdrive.lastSyncAt = nowIso;
        const content = JSON.stringify(appState);

        const boundary = '-------314159265358979323846';
        const delimiter = `\r\n--${boundary}\r\n`;
        const closeDelim = `\r\n--${boundary}--`;

        const metadata = {
          name: GDRIVE_FILE_NAME,
          mimeType: 'application/json'
        };
        if (!gdriveFileId) {
          metadata.parents = ['appDataFolder'];
        }

        const multipartRequestBody =
          delimiter +
          'Content-Type: application/json\r\n\r\n' +
          JSON.stringify(metadata) +
          delimiter +
          'Content-Type: application/json\r\n\r\n' +
          content +
          closeDelim;

        const path = gdriveFileId
          ? `/upload/drive/v3/files/${gdriveFileId}`
          : '/upload/drive/v3/files';
        const method = gdriveFileId ? 'PATCH' : 'POST';

        const response = await gapi.client.request({
          path: path,
          method: method,
          params: { uploadType: 'multipart' },
          headers: {
            'Content-Type': `multipart/related; boundary="${boundary}"`
          },
          body: multipartRequestBody
        });

        if (response && response.result && response.result.id) {
          gdriveFileId = response.result.id;
        }

        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        updateGdriveModalUI();
        updateSyncStatusHeaderUI();
        if (notify) showToast('Google Driveへデータを保存しました');
      } catch (e) {
        console.error('Drive push error:', e);
        if (notify) showToast('Google Driveへの保存に失敗しました', 'error');
      }
    }

    function updateGdriveModalUI() {
      const connected = !!gdriveAccessToken;
      const badge = document.getElementById('gdriveConnectionBadge');
      const signInBtn = document.getElementById('gdriveSignInBtn');
      const signOutBtn = document.getElementById('gdriveSignOutBtn');
      const pullBtn = document.getElementById('gdrivePullBtn');
      const pushBtn = document.getElementById('gdrivePushBtn');
      const lastSyncLabel = document.getElementById('gdriveLastSyncLabel');

      if (connected) {
        badge.textContent = '接続中';
        badge.className = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-700 shrink-0';
        signInBtn.classList.add('hidden');
        signOutBtn.classList.remove('hidden');
        pullBtn.classList.remove('hidden');
        pushBtn.classList.remove('hidden');
      } else {
        badge.textContent = '未接続';
        badge.className = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-200 text-slate-600 shrink-0';
        signInBtn.classList.remove('hidden');
        signOutBtn.classList.add('hidden');
        pullBtn.classList.add('hidden');
        pushBtn.classList.add('hidden');
      }

      if (appState.gdrive.lastSyncAt) {
        const d = new Date(appState.gdrive.lastSyncAt);
        lastSyncLabel.textContent = `最終同期: ${d.toLocaleString('ja-JP', { month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit' })}`;
      } else {
        lastSyncLabel.textContent = '最終同期: なし';
      }
    }

    function updateSyncStatusHeaderUI() {
      const icon = document.getElementById('syncStatusIcon');
      const text = document.getElementById('syncStatusText');
      if (gdriveAccessToken) {
        icon.className = 'fa-brands fa-google-drive text-emerald-600';
        text.textContent = 'Drive同期中';
      } else {
        icon.className = 'fa-brands fa-google-drive text-slate-400';
        text.textContent = 'ローカル保存';
      }
    }
  </script>
</body>
</html>
