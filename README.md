<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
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
    /* 全要素ボックスサイズ統一と縦画面スクロール・横はみ出し完全防止 */
    *, *::before, *::after {
      box-sizing: border-box;
      min-width: 0;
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
      -webkit-tap-highlight-color: transparent;
    }

    /* レスポンシブタイトル（縦画面でもはみ出さない） */
    .app-title {
      font-size: clamp(1rem, 4.2vw, 1.45rem);
      line-height: 1.25;
      overflow-wrap: anywhere;
    }

    /* モーダル本体（縦画面でも必ず画面内に収まり内部スクロールする） */
    .modal-panel {
      max-height: 88vh;
      max-height: 88dvh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .modal-scroll-body {
      flex: 1 1 auto;
      min-height: 0;
      overflow-y: auto;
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

    /* カレンダー7列均等グリッド（縦画面でも潰れない） */
    .calendar-7col {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      width: 100%;
    }

    /* カスタムスクロールバー */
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
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }

    /* モーダルアニメーション */
    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-modal {
      animation: fadeInUp 0.18s ease-out forwards;
    }
  </style>
</head>
<body class="bg-amber-50/60 text-slate-800 flex flex-col">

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
      
      <!-- PINドット表示 -->
      <div id="pinDots" class="flex justify-center gap-4 mb-5">
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
        <div class="w-3.5 h-3.5 rounded-full border-2 border-slate-500 transition-colors"></div>
      </div>
      <p id="pinErrorMsg" class="text-rose-400 text-xs h-4 mb-2 font-medium"></p>

      <!-- テンキー -->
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
    <div class="max-w-5xl mx-auto px-3 sm:px-4 py-2.5 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2 flex-1">
        <div class="w-8 h-8 sm:w-10 sm:h-10 rounded-xl sm:rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 text-white flex items-center justify-center shadow-sm text-sm sm:text-lg shrink-0">
          <i class="fa-solid fa-coins"></i>
        </div>
        <div class="flex-1">
          <h1 class="app-title font-extrabold text-slate-800 truncate">おてつだい＆おこづかい帳</h1>
          <p class="text-[11px] text-slate-500 hidden sm:block truncate">毎日の頑張りを記録して楽しくおこづかい管理</p>
        </div>
      </div>

      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <!-- Google Drive 同期ステータスバッジ -->
        <button type="button" id="headerSyncBtn" onclick="openSettingsModal('sync')" title="データ同期・バックアップ設定" class="flex items-center gap-1.5 px-2.5 py-2 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 text-slate-700 transition shrink-0">
          <i id="syncStatusIcon" class="fa-brands fa-google-drive text-slate-500"></i>
          <span id="syncStatusText" class="hidden md:inline">ローカル保存</span>
        </button>

        <!-- ロックボタン（PIN有効時のみ表示） -->
        <button type="button" id="headerLockBtn" onclick="lockApp()" title="画面をロック" class="hidden p-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-700 transition shrink-0">
          <i class="fa-solid fa-lock"></i>
        </button>

        <!-- 設定ボタン -->
        <button type="button" id="headerSettingsBtn" onclick="openSettingsModal('general')" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs sm:text-sm font-bold shadow-sm transition shrink-0">
          <i class="fa-solid fa-gear"></i>
          <span>設定</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- メインコンテンツ -->
  <!-- ===================================================================== -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-2.5 sm:px-4 py-3 sm:py-5 space-y-3.5 sm:space-y-5">

    <!-- 子供切り替えタブ -->
    <section aria-label="子供の選択" class="grid grid-cols-2 gap-2 sm:gap-3 w-full">
      <button type="button" id="childTab0" onclick="selectChild(0)" class="relative flex items-center justify-center gap-2 py-2.5 px-2.5 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-sm border-2">
        <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full flex items-center justify-center text-xs sm:text-sm bg-white/80 shadow-inner shrink-0">
          <i class="fa-solid fa-child-reaching"></i>
        </span>
        <span id="childNameTab0" class="truncate">おにいちゃん</span>
      </button>

      <button type="button" id="childTab1" onclick="selectChild(1)" class="relative flex items-center justify-center gap-2 py-2.5 px-2.5 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text-lg transition-all shadow-sm border-2">
        <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full flex items-center justify-center text-xs sm:text-sm bg-white/80 shadow-inner shrink-0">
          <i class="fa-solid fa-child-dress"></i>
        </span>
        <span id="childNameTab1" class="truncate">いもうと</span>
      </button>
    </section>

    <!-- 集計サマリーカード（モバイル縦画面はコンパクトな2x2グリッド） -->
    <section id="summarySection" class="rounded-2xl sm:rounded-3xl p-3.5 sm:p-6 text-white shadow-md transition-colors duration-300 w-full">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3 sm:mb-4">
        <div class="flex items-center gap-2">
          <span id="summaryChildBadge" class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-bold shrink-0">おにいちゃん</span>
          <h2 id="summaryMonthTitle" class="font-bold text-sm sm:text-lg truncate">2026年12月の集計</h2>
        </div>
        <button type="button" onclick="openPayoutModal()" class="flex items-center gap-1.5 bg-white text-slate-800 hover:bg-amber-50 active:scale-95 px-3 py-1.5 sm:px-3.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm shadow-sm transition shrink-0">
          <i class="fa-solid fa-hand-holding-dollar text-emerald-600"></i>
          <span>おこづかいを渡す</span>
        </button>
      </div>

      <!-- 2x2 金額カードグリッド -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2 sm:gap-3 w-full">
        <!-- 今月のお手伝い合計 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1">
            <i class="fa-solid fa-sparkles shrink-0"></i>
            <span class="truncate">今月のおてつだい合計</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthEarnedAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div id="monthTaskCount" class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">合計 0 回</div>
        </div>

        <!-- 今月渡した金額 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1">
            <i class="fa-solid fa-circle-check shrink-0"></i>
            <span class="truncate">今月渡した金額</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthPaidAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div id="monthPayoutCount" class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">支給 0 回</div>
        </div>

        <!-- 今月の残高 -->
        <div class="bg-white/15 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/20">
          <div class="text-[11px] sm:text-xs text-white/90 font-medium mb-0.5 flex items-center gap-1">
            <i class="fa-solid fa-scale-balanced shrink-0"></i>
            <span class="truncate">今月の残高</span>
          </div>
          <div class="text-lg sm:text-3xl font-extrabold tracking-tight truncate">
            <span id="monthBalanceAmount">0</span><span class="text-xs sm:text-sm font-normal ml-0.5">円</span>
          </div>
          <div class="text-[10px] sm:text-[11px] text-white/80 mt-0.5 truncate">今月分 − 支給分</div>
        </div>

        <!-- 通算の未払い残高 -->
        <div class="bg-slate-900/30 rounded-xl sm:rounded-2xl p-2.5 sm:p-3.5 border border-white/25">
          <div class="text-[11px] sm:text-xs text-amber-200 font-bold mb-0.5 flex items-center gap-1">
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
    <div class="flex items-center justify-between bg-white p-1.5 rounded-2xl border border-slate-200/80 shadow-sm w-full">
      <div class="grid grid-cols-2 sm:flex gap-1.5 w-full sm:w-auto">
        <button type="button" id="viewTabCalendar" onclick="switchView('calendar')" class="flex items-center justify-center gap-1.5 px-2.5 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold transition truncate">
          <i class="fa-regular fa-calendar-days shrink-0"></i>
          <span class="truncate">お手伝いカレンダー</span>
        </button>
        <button type="button" id="viewTabHistory" onclick="switchView('history')" class="flex items-center justify-center gap-1.5 px-2.5 sm:px-5 py-2 rounded-xl text-xs sm:text-sm font-bold transition truncate">
          <i class="fa-solid fa-clock-rotate-left shrink-0"></i>
          <span class="truncate">渡した履歴一覧</span>
        </button>
      </div>
      <div class="hidden md:flex items-center gap-2 pr-3 text-xs text-slate-500 shrink-0">
        <i class="fa-solid fa-circle-info text-amber-500"></i>
        <span>日付をタップしてお手伝いを記録できます</span>
      </div>
    </div>

    <!-- =================================================================== -->
    <!-- カレンダービュー -->
    <!-- =================================================================== -->
    <section id="calendarView" class="bg-white rounded-2xl sm:rounded-3xl border border-slate-200/80 shadow-sm overflow-hidden w-full">
      <!-- カレンダーナビゲーション -->
      <div class="p-2.5 sm:px-6 sm:py-4 border-b border-slate-100 flex items-center justify-between gap-2 bg-slate-50/60">
        <button type="button" onclick="changeMonth(-1)" class="px-3 py-2 sm:px-4 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 active:scale-95 text-slate-700 font-medium text-xs sm:text-sm shadow-sm transition flex items-center gap-1 shrink-0">
          <i class="fa-solid fa-chevron-left"></i>
          <span class="hidden sm:inline">前月</span>
        </button>

        <div class="flex items-center gap-1.5 sm:gap-2">
          <h3 id="calendarMonthLabel" class="text-sm sm:text-xl font-extrabold text-slate-800 whitespace-nowrap">2026年 12月</h3>
          <button type="button" onclick="goToToday()" class="px-2 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-800 text-[11px] sm:text-xs font-bold transition shrink-0">
            今月
          </button>
        </div>

        <button type="button" onclick="changeMonth(1)" class="px-3 py-2 sm:px-4 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 active:scale-95 text-slate-700 font-medium text-xs sm:text-sm shadow-sm transition flex items-center gap-1 shrink-0">
          <span class="hidden sm:inline">翌月</span>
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
    <section id="historyView" class="hidden bg-white rounded-2xl sm:rounded-3xl border border-slate-200/80 shadow-sm p-3.5 sm:p-6 space-y-4 w-full">
      <div class="flex flex-wrap items-center justify-between gap-2.5 border-b border-slate-100 pb-3.5">
        <div>
          <h3 class="text-base sm:text-lg font-bold text-slate-800 flex items-center gap-2">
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

      <!-- 履歴リストコンテナ -->
      <div id="payoutHistoryList" class="space-y-2.5">
        <!-- JSで動的に生成 -->
      </div>
    </section>

  </main>

  <!-- フッター -->
  <footer class="max-w-5xl w-full mx-auto px-4 py-5 text-center text-[11px] sm:text-xs text-slate-400">
    おてつだい＆おこづかい帳 — データは端末内およびGoogle Driveに保存できます
  </footer>

  <!-- ===================================================================== -->
  <!-- モーダル1: 日別お手伝い登録・編集ボトムシートモーダル -->
  <!-- ===================================================================== -->
  <div id="dayModal" class="fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden p-0 items-end justify-center sm:p-4 sm:items-center">
    <div class="modal-panel bg-white w-full rounded-t-3xl sm:max-w-lg sm:rounded-3xl shadow-2xl animate-modal">
      <!-- モーダルヘッダー -->
      <div id="dayModalHeader" class="px-4 sm:px-5 py-3.5 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex-1">
          <div id="dayModalChildName" class="text-xs font-bold opacity-90 truncate">おにいちゃん</div>
          <h3 id="dayModalDateTitle" class="text-base sm:text-xl font-extrabold truncate">2026年12月6日 (日)</h3>
        </div>
        <button type="button" onclick="closeDayModal()" aria-label="閉じる" class="modal-close-btn rounded-full bg-white/20 hover:bg-white/30 text-white transition">
          <i class="fa-solid fa-xmark text-base leading-none"></i>
        </button>
      </div>

      <!-- モーダルボディ（内部スクロール可能） -->
      <div class="modal-scroll-body p-4 sm:p-5 space-y-4">
        <!-- お手伝い追加ボタン一覧 -->
        <div>
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="text-xs font-bold text-slate-500">タップしてお手伝いを追加</span>
            <button type="button" onclick="closeDayModal(); openSettingsModal('chores');" class="text-xs text-amber-600 hover:underline font-bold shrink-0">
              <i class="fa-solid fa-pen-to-square"></i> メニュー編集
            </button>
          </div>
          <div id="choreButtonsGrid" class="grid grid-cols-2 gap-2">
            <!-- JSで動的にお手伝いメニューボタンを生成 -->
          </div>
        </div>

        <!-- この日の記録済みリスト -->
        <div class="border-t border-slate-100 pt-3.5">
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="text-xs font-bold text-slate-500">この日にやったお手伝い</span>
            <span class="text-xs sm:text-sm font-extrabold text-slate-800 shrink-0">
              合計: <span id="dayModalTotalAmount" class="text-amber-600 text-base">0</span> 円
            </span>
          </div>
          <div id="dayRecordedList" class="space-y-2">
            <!-- JSで動的に記録済みアイテムを生成 -->
          </div>
        </div>
      </div>

      <!-- モーダルフッター -->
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
  <div id="payoutModal" class="fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden p-0 items-end justify-center sm:p-4 sm:items-center">
    <div class="modal-panel bg-white w-full rounded-t-3xl sm:max-w-md sm:rounded-3xl shadow-2xl animate-modal">
      <div class="px-4 sm:px-5 py-3.5 bg-emerald-600 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex items-center gap-2">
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
  <!-- モーダル3: 設定モーダル（フル幅ボトムシート & 内部スクロール） -->
  <!-- ===================================================================== -->
  <div id="settingsModal" class="fixed inset-0 z-40 bg-slate-900/50 backdrop-blur-sm hidden p-0 items-end justify-center sm:p-4 sm:items-center">
    <div class="modal-panel bg-white w-full rounded-t-3xl sm:max-w-xl sm:rounded-3xl shadow-2xl animate-modal">
      <!-- ヘッダー -->
      <div class="px-4 sm:px-5 py-3.5 bg-slate-800 text-white flex items-center justify-between gap-2 shrink-0">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-gear text-amber-400 shrink-0"></i>
          <h3 class="text-base sm:text-lg font-bold truncate">アプリ設定</h3>
        </div>
        <button type="button" onclick="closeSettingsModal()" aria-label="閉じる" class="modal-close-btn rounded-full bg-white/15 hover:bg-white/25 text-white transition">
          <i class="fa-solid fa-xmark text-base leading-none"></i>
        </button>
      </div>

      <!-- 設定タブナビゲーション（均等3列） -->
      <div class="grid grid-cols-3 w-full border-b border-slate-200 bg-slate-50 px-2 pt-2 gap-1 shrink-0">
        <button type="button" onclick="switchSettingsTab('general')" id="stab-general" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition">
          <i class="fa-solid fa-children shrink-0"></i>
          <span class="truncate max-w-full">子供・ロック</span>
        </button>
        <button type="button" onclick="switchSettingsTab('chores')" id="stab-chores" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition">
          <i class="fa-solid fa-broom shrink-0"></i>
          <span class="truncate max-w-full">お手伝いメニュー</span>
        </button>
        <button type="button" onclick="switchSettingsTab('sync')" id="stab-sync" class="settings-tab w-full px-1 py-2 rounded-t-xl text-[11px] sm:text-xs font-bold flex flex-col sm:flex-row items-center justify-center gap-1 text-center transition">
          <i class="fa-brands fa-google-drive shrink-0"></i>
          <span class="truncate max-w-full">Drive・保存</span>
        </button>
      </div>

      <!-- 設定コンテンツエリア（縦スクロール保証） -->
      <div class="modal-scroll-body p-4 sm:p-5 space-y-5">

        <!-- タブ1: 子供の名前・テーマ・PINロック -->
        <div id="scontent-general" class="space-y-5">
          <!-- 子供の名前設定 -->
          <div class="space-y-3">
            <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2">
              <span class="w-6 h-6 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center text-xs shrink-0"><i class="fa-solid fa-user-pen"></i></span>
              <span class="truncate">お子さまの名前・テーマカラー</span>
            </h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <!-- 子供1 -->
              <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                <label class="block text-xs font-bold text-slate-500">1人目のお名前</label>
                <input type="text" id="settingChildName0" maxlength="12" placeholder="例: おにいちゃん" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-400" />
                <div class="flex items-center gap-2 pt-0.5">
                  <span class="text-xs text-slate-500 shrink-0">カラー:</span>
                  <select id="settingChildColor0" class="flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium">
                    <option value="orange">オレンジ（元気）</option>
                    <option value="sky">スカイブルー（さわやか）</option>
                    <option value="emerald">エメラルド（やさしい）</option>
                    <option value="rose">ローズピンク（かわいい）</option>
                    <option value="violet">バイオレット（おしゃれ）</option>
                  </select>
                </div>
              </div>

              <!-- 子供2 -->
              <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                <label class="block text-xs font-bold text-slate-500">2人目のお名前</label>
                <input type="text" id="settingChildName1" maxlength="12" placeholder="例: いもうと" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-400" />
                <div class="flex items-center gap-2 pt-0.5">
                  <span class="text-xs text-slate-500 shrink-0">カラー:</span>
                  <select id="settingChildColor1" class="flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium">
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

          <!-- 保護者PINロック設定 -->
          <div class="space-y-3">
            <div class="flex items-center justify-between gap-3">
              <div class="flex-1">
                <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2">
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
              <div class="flex-1">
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

          <!-- 新規追加フォーム -->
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

          <!-- 登録済みメニュー一覧 -->
          <div id="settingsChoreList" class="space-y-2">
            <!-- JSで動的生成 -->
          </div>
        </div>

        <!-- タブ3: Google Drive連携 & JSONバックアップ -->
        <div id="scontent-sync" class="hidden space-y-4">
          <!-- Google Drive 同期セクション -->
          <div class="p-3.5 sm:p-4 rounded-2xl border border-sky-200 bg-sky-50/50 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-2.5 flex-1">
                <div class="w-9 h-9 rounded-xl bg-white shadow-sm flex items-center justify-center text-sky-600 text-lg shrink-0">
                  <i class="fa-brands fa-google-drive"></i>
                </div>
                <div class="flex-1">
                  <h4 class="font-bold text-sm text-slate-800 truncate">Google Drive 複数端末同期</h4>
                  <p class="text-xs text-slate-500">Google Drive専用領域にデータを保存・共有します</p>
                </div>
              </div>
              <span id="gdriveConnectionBadge" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-200 text-slate-600 shrink-0">未接続</span>
            </div>

            <!-- Client ID 入力 -->
            <div class="space-y-1.5">
              <label class="block text-xs font-bold text-slate-700">Google OAuth クライアントID（Webアプリケーション）</label>
              <div class="flex flex-col sm:flex-row gap-2">
                <input type="text" id="gdriveClientIdInput" placeholder="xxxxxxxxxxxx-xxxxxxxxxxxxxxxx.apps.googleusercontent.com" class="w-full flex-1 rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-sky-400" />
                <button type="button" onclick="saveGdriveClientId()" class="w-full sm:w-auto px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold whitespace-nowrap transition shrink-0">
                  ID保存
                </button>
              </div>
              <p class="text-[11px] text-slate-500 leading-relaxed break-words">
                ※ 複数端末で同じGoogleアカウントとクライアントIDを使用すると、Google Drive上の <code class="bg-white px-1 rounded border">okozukai_app_data.json</code> を自動で読み書きして共有できます。
              </p>
            </div>

            <!-- サインイン・同期ボタン群 -->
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

            <!-- 自動同期トグル & 最終同期時刻 -->
            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-sky-200/70 text-xs">
              <label class="flex items-center gap-2 cursor-pointer font-medium text-slate-700">
                <input type="checkbox" id="gdriveAutoSyncCheck" onchange="toggleGdriveAutoSync()" class="rounded text-sky-600 focus:ring-sky-500 shrink-0" />
                <span class="truncate">変更時に自動でGoogle Driveへ保存する</span>
              </label>
              <span id="gdriveLastSyncLabel" class="text-[11px] text-slate-500 shrink-0">最終同期: なし</span>
            </div>
          </div>

          <!-- 手動JSONエクスポート / インポート -->
          <div class="p-3.5 sm:p-4 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-3">
            <div>
              <h4 class="font-bold text-sm text-slate-800 flex items-center gap-2">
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

      <!-- フッター -->
      <div class="px-4 sm:px-5 py-3 bg-slate-50 border-t border-slate-100 flex justify-end shrink-0">
        <button type="button" onclick="closeSettingsModal()" class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-sm font-bold transition">
          閉じる
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 確認ダイアログモーダル（alert/confirm代替） -->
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
    // 定数・初期データ定義
    // -------------------------------------------------------------------------
    const STORAGE_KEY = 'okozukai_app_state_v1';
    const GDRIVE_FILE_NAME = 'okozukai_app_data.json';
    const GDRIVE_SCOPE = 'https://www.googleapis.com/auth/drive.appdata';

    // カラーテーマ定義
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

    // 初期状態生成関数（デフォルト名: おにいちゃん / いもうと）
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

    // アプリケーション状態
    let appState = loadState();
    let currentChildIndex = 0;
    let currentView = 'calendar';
    let currentYear = new Date().getFullYear();
    let currentMonth = new Date().getMonth();
    let selectedDateStr = null;
    let pinInputBuffer = '';

    // Google Drive API 関連変数
    let tokenClient = null;
    let gapiInited = false;
    let gisInited = false;
    let gdriveAccessToken = null;
    let gdriveFileId = null;

    // -------------------------------------------------------------------------
    // 初期化処理
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      if (appState.security && appState.security.pinEnabled) {
        lockApp();
      }
      renderAll();
      initGoogleScripts();
    });

    // -------------------------------------------------------------------------
    // ストレージ管理（localStorage & 状態保存）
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
      return `${prefix}_${Date.now()}_${Math.random().toString(36).substring(2, 7)}`; }  function formatDateYMD(year, monthZeroIndexed, day) { const m = String(monthZeroIndexed + 1).padStart(2, '0'); const d = String(day).padStart(2, '0'); return `${year}-${m}-${d}`;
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
      toast.innerHTML = `<i class="fa-solid ${icons[type] \vert{}\vert{} icons.success}"></i><span>${escapeHtml(message)}</span>`;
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
        const tabBtn = document.getElementById(`childTab${idx}`); const nameSpan = document.getElementById(`childNameTab${idx}`);
        nameSpan.textContent = child.name;

        if (idx === currentChildIndex) {
          tabBtn.className = `relative flex items-center justify-center gap-2 py-2.5 px-2.5 sm:py-3.5 sm:px-4 rounded-2xl font-bold text-sm sm:text
