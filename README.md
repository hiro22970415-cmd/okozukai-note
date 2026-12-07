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
  <!-- =====================================================================
