



<!DOCTYPE html>
<html lang="tr">
<head>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>DIO Implant | İrsaliye Takip Portalı</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script>
tailwind.config = {
  theme: {
    extend: {
      fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
      colors: {
        dio: {
          50: '#EEF0FA',
          100: '#DCE0F5',
          200: '#BAC2EB',
          500: '#4E56A8',
          600: '#454C98',
          700: '#353B7D',
          800: '#272C5E',
          900: '#1B1F42'
        }
      }
    }
  }
};
</script>
<style>
html, body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background-color: #F4F6FB;
  color: #1E293B;
  -webkit-tap-highlight-color: transparent;
}
.glass-card {
  background: #FFFFFF;
  border: 1px solid #E2E8F0;
  box-shadow: 0 4px 20px rgba(27, 31, 66, 0.05);
}
.folder-card {
  transition: transform 0.16s ease, box-shadow 0.16s ease, border-color 0.16s ease;
}
.folder-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(69, 76, 152, 0.12);
  border-color: #BAC2EB;
}
.tab-pill-active {
  background-color: #454C98;
  color: #FFFFFF;
  box-shadow: 0 2px 8px rgba(69, 76, 152, 0.28);
}
.toast-enter {
  animation: slideUp 0.24s ease-out forwards;
}
@keyframes slideUp {
  from { opacity: 0; transform: translate(-50%, 16px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}
.safe-bottom {
  padding-bottom: max(0.75rem, env(safe-area-inset-bottom));
}

/* ===== DARK THEME ===== */
html.dark, html.dark body {
  background-color: #0F172A;
  color: #E2E8F0;
}
html.dark #loginView {
  background: linear-gradient(135deg, #0F172A 0%, #17203A 50%, #1E293B 100%);
}
html.dark .glass-card,
html.dark header,
html.dark #salesBottomNav {
  background-color: #1E293B !important;
  border-color: #334155 !important;
  color: #E2E8F0;
}
html.dark .bg-white { background-color: #1E293B !important; }
html.dark .bg-slate-50, html.dark .bg-slate-100 {
  background-color: #0F172A !important;
  border-color: #334155 !important;
  color: #CBD5E1;
}
html.dark .border-slate-100, html.dark .border-slate-200 { border-color: #334155 !important; }
html.dark .text-slate-900, html.dark .text-slate-800 { color: #F8FAFC !important; }
html.dark .text-slate-700, html.dark .text-slate-600 { color: #CBD5E1 !important; }
html.dark .text-slate-500, html.dark .text-slate-400 { color: #94A3B8 !important; }
html.dark .text-dio-800, html.dark .text-dio-700 { color: #A5B4FC !important; }
html.dark input, html.dark select, html.dark textarea {
  background-color: #0F172A !important;
  border-color: #334155 !important;
  color: #F8FAFC !important;
}
html.dark #loginLogoWrap {
  background-color: #FFFFFF;
  padding: 6px 14px;
  border-radius: 12px;
  display: inline-flex;
}
html.dark .folder-card {
  background-color: #1E293B !important;
  border-color: #334155 !important;
}
html.dark .hover\:bg-slate-50:hover,
html.dark .hover\:bg-slate-100:hover,
html.dark .hover\:bg-slate-200:hover {
  background-color: #334155 !important;
}
</style>
</head>
<body class="min-h-screen flex flex-col">

<!-- TOAST NOTIFICATION -->
<div id="toast" class="fixed bottom-20 md:bottom-6 left-1/2 -translate-x-1/2 z-50 hidden">
  <div id="toastInner" class="toast-enter flex items-center gap-2.5 px-4 py-3 rounded-xl text-sm font-medium shadow-xl border"></div>
</div>

<!-- LOGIN VIEW -->
<div id="loginView" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-[#F4F6FB] via-[#EEF0FA] to-[#E5E9F8]">
  <div class="w-full max-w-md glass-card rounded-3xl overflow-hidden relative">
    <div class="absolute top-3.5 right-3.5 z-10 flex items-center gap-1.5">
      <button type="button" data-theme-toggle title="Tema Değiştir" class="theme-toggle-btn w-7 h-7 flex items-center justify-center rounded-lg bg-slate-100 border border-slate-200 text-xs hover:bg-slate-200 transition">🌙</button>
      <div class="flex items-center bg-slate-100 p-0.5 rounded-lg border border-slate-200">
        <button type="button" data-lang-btn="tr" class="lang-btn px-2 py-1 text-[11px] font-bold rounded-md transition bg-dio-600 text-white">TR</button>
        <button type="button" data-lang-btn="en" class="lang-btn px-2 py-1 text-[11px] font-bold rounded-md transition text-slate-600 hover:text-slate-900">EN</button>
      </div>
    </div>
    <div class="px-6 pt-10 pb-5 text-center bg-white border-b border-slate-100">
      <div class="flex items-center justify-center gap-2.5 mb-2" id="loginLogoWrap">
        <img
          src="https://res.cloudinary.com/drjz8v617/image/upload/dio-logo-original.webp"
          alt="DIO Implant"
          class="h-10 w-auto object-contain"
          onerror="this.style.display='none'; document.getElementById('loginLogoSvg').classList.remove('hidden');"
        />
        <svg id="loginLogoSvg" class="hidden h-9 w-auto" viewBox="0 0 132 42" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="DIO Implant">
          <path d="M4 5H21C31.5 5 39 12.2 39 21C39 29.8 31.5 37 21 37H4V5ZM12.5 12V30H20.5C26.5 30 30.2 26.2 30.2 21C30.2 15.8 26.5 12 20.5 12H12.5Z" fill="#454C98"/>
          <path d="M55 6C55 6 62 12.5 62 16.5C62 20.2 58.9 22.8 55 22.8C51.1 22.8 48 20.2 48 16.5C48 12.5 55 6 55 6Z" fill="#454C98"/>
          <path d="M55 37C55 37 48 30.5 48 26.5C48 22.8 51.1 20.2 55 20.2C58.9 20.2 62 22.8 62 26.5C62 30.5 55 37 55 37Z" fill="#454C98"/>
          <path d="M98 4C110.2 4 119 11.4 119 21C119 30.6 110.2 38 98 38C85.8 38 77 30.6 77 21C77 11.4 85.8 4 98 4ZM98 11.5C91 11.5 86 15.6 86 21C86 26.4 91 30.5 98 30.5C105 30.5 110 26.4 110 21C110 15.6 105 11.5 98 11.5Z" fill="#454C98"/>
        </svg>
      </div>
      <h1 data-i18n="portalTitle" class="text-lg font-extrabold tracking-tight text-dio-800">İRSALİYE TAKİP PORTALI</h1>
    </div>

    <div class="p-6">
      <form id="loginForm" class="space-y-4">
        <div>
          <label for="loginUsername" data-i18n="usernameLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Kullanıcı Adı</label>
          <input id="loginUsername" type="text" autocomplete="username" required placeholder="Kullanıcı adınız" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 focus:ring-2 focus:ring-dio-100 outline-none transition" />
        </div>
        <div>
          <label for="loginPassword" data-i18n="passwordLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Şifre</label>
          <div class="relative">
            <input id="loginPassword" type="password" autocomplete="current-password" required placeholder="••••••" class="w-full px-3.5 py-2.5 pr-16 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 focus:ring-2 focus:ring-dio-100 outline-none transition" />
            <button type="button" id="toggleLoginPwd" class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-medium text-dio-600 hover:text-dio-800">Göster</button>
          </div>
        </div>
        <p id="loginError" class="hidden text-xs font-medium text-rose-600 bg-rose-50 border border-rose-200 rounded-lg px-3 py-2"></p>
        <button type="submit" data-i18n="loginBtn" class="w-full py-3 rounded-xl bg-dio-600 hover:bg-dio-700 active:scale-[0.99] text-white text-sm font-bold shadow-md shadow-dio-600/20 transition">Giriş Yap</button>
      </form>
    </div>
  </div>
</div>

<!-- APP SHELL -->
<div id="appShell" class="hidden min-h-screen flex flex-col">
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <img src="https://res.cloudinary.com/drjz8v617/image/upload/dio-logo-original.webp" alt="DIO" class="h-7 w-auto object-contain shrink-0" onerror="this.style.display='none'; document.getElementById('headerLogoSvg').classList.remove('hidden');" />
        <svg id="headerLogoSvg" class="hidden h-6 w-auto shrink-0" viewBox="0 0 132 42" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M4 5H21C31.5 5 39 12.2 39 21C39 29.8 31.5 37 21 37H4V5ZM12.5 12V30H20.5C26.5 30 30.2 26.2 30.2 21C30.2 15.8 26.5 12 20.5 12H12.5Z" fill="#454C98"/>
          <path d="M55 6C55 6 62 12.5 62 16.5C62 20.2 58.9 22.8 55 22.8C51.1 22.8 48 20.2 48 16.5C48 12.5 55 6 55 6Z" fill="#454C98"/>
          <path d="M55 37C55 37 48 30.5 48 26.5C48 22.8 51.1 20.2 55 20.2C58.9 20.2 62 22.8 62 26.5C62 30.5 55 37 55 37Z" fill="#454C98"/>
          <path d="M98 4C110.2 4 119 11.4 119 21C119 30.6 110.2 38 98 38C85.8 38 77 30.6 77 21C77 11.4 85.8 4 98 4ZM98 11.5C91 11.5 86 15.6 86 21C86 26.4 91 30.5 98 30.5C105 30.5 110 26.4 110 21C110 15.6 105 11.5 98 11.5Z" fill="#454C98"/>
        </svg>
        <div class="h-6 w-px bg-slate-200 hidden sm:block"></div>
        <div class="truncate">
          <div data-i18n="headerTitle" class="text-sm font-extrabold text-dio-800 leading-tight truncate">İRSALİYE TAKİP</div>
          <div id="headerSubtitle" class="text-[11px] text-slate-500 truncate"></div>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button type="button" data-theme-toggle title="Tema Değiştir" class="theme-toggle-btn w-7 h-7 flex items-center justify-center rounded-lg bg-slate-100 border border-slate-200 text-xs hover:bg-slate-200 transition shrink-0">🌙</button>
        <div class="flex items-center bg-slate-100 p-0.5 rounded-lg border border-slate-200 shrink-0">
          <button type="button" data-lang-btn="tr" class="lang-btn px-2 py-1 text-[11px] font-bold rounded-md transition bg-dio-600 text-white">TR</button>
          <button type="button" data-lang-btn="en" class="lang-btn px-2 py-1 text-[11px] font-bold rounded-md transition text-slate-600 hover:text-slate-900">EN</button>
        </div>
        <button type="button" id="openPwdModalBtn" data-i18n="pwdBtn" class="px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">Şifre</button>
        <button type="button" id="logoutBtn" data-i18n="logoutBtn" class="px-3 py-1.5 rounded-lg text-xs font-semibold text-rose-700 bg-rose-50 hover:bg-rose-100 transition">Çıkış</button>
      </div>
    </div>
  </header>

  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-5 pb-24 md:pb-8">
    <!-- ==================== SALES REP PANEL ==================== -->
    <section id="salesPanel" class="hidden space-y-5">
      <div id="salesBackBar" class="hidden">
        <button type="button" id="salesBackBtn" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 text-xs font-bold text-slate-700 shadow-sm transition">
          <span>←</span> <span id="salesBackBtnText" data-i18n="back">Geri</span>
        </button>
      </div>

      <div class="glass-card rounded-2xl p-4 sm:p-5 bg-gradient-to-r from-dio-700 to-dio-500 text-white border-0">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="text-xs font-semibold text-dio-100 uppercase tracking-wider" id="salesRegionBadge">BÖLGE</div>
            <h2 class="text-xl font-extrabold mt-0.5" id="salesGreeting">Hoş geldiniz</h2>
          </div>
          <div class="flex items-center gap-2">
            <div class="px-3.5 py-2 rounded-xl bg-white/15 backdrop-blur text-center">
              <div class="text-lg font-extrabold leading-none" id="salesDeliveryCount">0</div>
              <div data-i18n="deliveryShort" class="text-[10px] text-dio-100 mt-1">Teslim</div>
            </div>
            <div class="px-3.5 py-2 rounded-xl bg-white/15 backdrop-blur text-center">
              <div class="text-lg font-extrabold leading-none" id="salesReturnCount">0</div>
              <div data-i18n="returnShort" class="text-[10px] text-dio-100 mt-1">İade</div>
            </div>
          </div>
        </div>
      </div>

      <div class="hidden md:flex items-center gap-2 bg-white p-1.5 rounded-2xl border border-slate-200 w-fit">
        <button type="button" data-sales-tab="home" data-i18n="tabHome" class="sales-tab-btn px-4 py-2 rounded-xl text-sm font-semibold transition tab-pill-active">Ana Sayfa</button>
        <button type="button" data-sales-tab="delivery" data-i18n="tabDelivery" class="sales-tab-btn px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:bg-slate-100">Ürün Teslimi</button>
        <button type="button" data-sales-tab="return" data-i18n="tabReturn" class="sales-tab-btn px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:bg-slate-100">Ürün İadesi</button>
        <button type="button" data-sales-tab="history" data-i18n="tabHistory" class="sales-tab-btn px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:bg-slate-100">Geçmiş Teslimatlar</button>
      </div>

      <div id="salesTabHome" class="space-y-4">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <button type="button" data-jump-sales="delivery" class="folder-card text-left glass-card rounded-2xl p-5 flex items-start gap-4">
            <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/></svg>
            </div>
            <div>
              <h3 data-i18n="cardDelTitle" class="text-base font-bold text-slate-900">1. Ürün Teslimi</h3>
              <p data-i18n="cardDelDesc" class="text-xs text-slate-500 mt-1">Klinik adı, irsaliye no, teslim alan ve irsaliye fotoğrafıyla yeni teslimat kaydı oluşturun.</p>
              <span data-i18n="startDel" class="inline-block mt-3 text-xs font-bold text-emerald-700">Teslimat Başlat →</span>
            </div>
          </button>

          <button type="button" data-jump-sales="return" class="folder-card text-left glass-card rounded-2xl p-5 flex items-start gap-4">
            <div class="w-12 h-12 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 10h10a8 8 0 018 8v2M3 10l6 6m-6-6l6-6"/></svg>
            </div>
            <div>
              <h3 data-i18n="cardRetTitle" class="text-base font-bold text-slate-900">2. Ürün İadesi Al</h3>
              <p data-i18n="cardRetDesc" class="text-xs text-slate-500 mt-1">Önceden teslim edilen irsaliye numarasına istinaden değişim / iade ürün kaydı ve fotoğraf ekleyin.</p>
              <span data-i18n="startRet" class="inline-block mt-3 text-xs font-bold text-amber-700">İade Kaydet →</span>
            </div>
          </button>
        </div>

        <div class="glass-card rounded-2xl p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <h3 data-i18n="recentTitle" class="text-sm font-bold text-slate-800">Son Hareketler</h3>
            <button type="button" data-jump-sales="history" data-i18n="seeAll" class="text-xs font-semibold text-dio-600 hover:underline">Tümünü Gör</button>
          </div>
          <div id="salesRecentList" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Delivery Form -->
      <div id="salesTabDelivery" class="hidden">
        <div class="glass-card rounded-2xl p-5 max-w-2xl">
          <div class="flex items-center gap-2.5 mb-4 pb-3 border-b border-slate-100">
            <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-bold">TESLİMAT</span>
            <h3 data-i18n="newDelTitle" class="text-base font-bold text-slate-900">Yeni Ürün Teslimi Kaydı</h3>
          </div>
          <form id="deliveryForm" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label data-i18n="clinicLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Klinik Adı *</label>
                <input id="delClinic" type="text" required placeholder="Örn: DentPlus Diş Kliniği" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase" />
              </div>
              <div>
                <label data-i18n="waybillLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">İrsaliye Numarası *</label>
                <input id="delWaybill" type="text" required placeholder="Örn: IRS-2026-1045" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase" />
              </div>
            </div>
            <div>
              <label data-i18n="receiverLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Teslim Alan Kişi *</label>
              <input id="delReceiver" type="text" required placeholder="Örn: Dt. Mehmet Kaya" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase" />
            </div>
            <div>
              <label data-i18n="photoLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">İrsaliye Fotoğrafı *</label>
              <div class="grid grid-cols-2 gap-3">
                <button type="button" id="delCameraBtn" class="cursor-pointer flex items-center justify-center gap-2 py-3 px-3 rounded-xl border-2 border-dashed border-dio-200 bg-dio-50 hover:bg-dio-100 text-dio-700 text-xs font-bold transition">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                  <span data-i18n="takePhoto">Kamera ile Çek</span>
                </button>
                <input type="file" id="delCameraInput" accept="image/*" capture="environment" class="hidden" />
                <label class="cursor-pointer flex items-center justify-center gap-2 py-3 px-3 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 hover:bg-slate-100 text-slate-700 text-xs font-bold transition">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                  <span data-i18n="pickGallery">Galeriden Seç</span>
                  <input type="file" id="delGalleryInput" accept="image/*" class="hidden" />
                </label>
              </div>
              <div id="delPhotoPreviewWrap" class="hidden mt-3 relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
                <img id="delPhotoPreview" alt="İrsaliye önizleme" class="w-full max-h-60 object-contain" />
                <button type="button" id="delClearPhoto" data-i18n="removeBtn" class="absolute top-2 right-2 px-2.5 py-1 rounded-lg bg-slate-900/75 text-white text-xs font-semibold">Kaldır</button>
              </div>
            </div>
            <div>
              <label data-i18n="notesLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Açıklama</label>
              <textarea id="delNotes" rows="3" placeholder="Örn: 12 adet UFII implant seti ve cerrahi kit teslim edildi." class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase resize-none"></textarea>
            </div>
            <button type="submit" data-i18n="saveDelBtn" class="w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-md transition">Teslimatı Kaydet ve Arşivle</button>
          </form>
        </div>
      </div>

      <!-- Return Form -->
      <div id="salesTabReturn" class="hidden">
        <div class="glass-card rounded-2xl p-5 max-w-2xl">
          <div class="flex items-center gap-2.5 mb-3 pb-3 border-b border-slate-100">
            <span class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 text-xs font-bold">İADE / DEĞİŞİM</span>
            <h3 data-i18n="newRetTitle" class="text-base font-bold text-slate-900">Ürün İadesi Kaydı</h3>
          </div>
          <div class="mb-4 p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-800">
            Değişim / iade form numarası bulunmadığı için, ürünler <strong>önceden teslim edilen irsaliye numarasına istinaden</strong> kaydedilir.
          </div>
          <form id="returnForm" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label data-i18n="clinicLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Klinik Adı *</label>
                <input id="retClinic" type="text" required placeholder="Örn: DentPlus Diş Kliniği" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase" />
              </div>
              <div>
                <label data-i18n="refWaybillLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">İstinaden İrsaliye No *</label>
                <input id="retWaybill" list="deliveredWaybillsList" type="text" required placeholder="Teslim edilen irsaliye no" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase" />
                <datalist id="deliveredWaybillsList"></datalist>
              </div>
            </div>
            <div>
              <label data-i18n="retPhotoLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">İade Ürün / Belge Fotoğrafı *</label>
              <div class="grid grid-cols-2 gap-3">
                <button type="button" id="retCameraBtn" class="cursor-pointer flex items-center justify-center gap-2 py-3 px-3 rounded-xl border-2 border-dashed border-amber-300 bg-amber-50 hover:bg-amber-100 text-amber-800 text-xs font-bold transition">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                  <span data-i18n="takePhoto">Kamera ile Çek</span>
                </button>
                <input type="file" id="retCameraInput" accept="image/*" capture="environment" class="hidden" />
                <label class="cursor-pointer flex items-center justify-center gap-2 py-3 px-3 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 hover:bg-slate-100 text-slate-700 text-xs font-bold transition">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                  <span data-i18n="pickGallery">Galeriden Seç</span>
                  <input type="file" id="retGalleryInput" accept="image/*" class="hidden" />
                </label>
              </div>
              <div id="retPhotoPreviewWrap" class="hidden mt-3 relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
                <img id="retPhotoPreview" alt="İade önizleme" class="w-full max-h-60 object-contain" />
                <button type="button" id="retClearPhoto" data-i18n="removeBtn" class="absolute top-2 right-2 px-2.5 py-1 rounded-lg bg-slate-900/75 text-white text-xs font-semibold">Kaldır</button>
              </div>
            </div>
            <div>
              <label data-i18n="notesReqLabel" class="block text-xs font-semibold text-slate-700 mb-1.5">Açıklama *</label>
              <textarea id="retNotes" required rows="3" placeholder="Örn: IRS-2026-1042 irsaliyesine karşılık 2 adet 4.0x10mm implant boy değişimi için geri alındı." class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none uppercase resize-none"></textarea>
            </div>
            <button type="submit" data-i18n="saveRetBtn" class="w-full py-3.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-sm font-bold shadow-md transition">İade Kaydını Oluştur</button>
          </form>
        </div>
      </div>

      <!-- History -->
      <div id="salesTabHistory" class="hidden space-y-4">
        <div class="glass-card rounded-2xl p-4 flex flex-wrap items-center gap-3">
          <input id="salesHistSearch" type="text" placeholder="Klinik veya irsaliye no ara..." class="flex-1 min-w-[180px] px-3.5 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
          <div class="flex items-center gap-1.5">
            <button type="button" data-hist-filter="all" data-i18n="all" class="hist-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold tab-pill-active">Tümü</button>
            <button type="button" data-hist-filter="TESLIM" data-i18n="deliveryShort" class="hist-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 text-slate-600">Teslim</button>
            <button type="button" data-hist-filter="IADE" data-i18n="returnShort" class="hist-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 text-slate-600">İade</button>
          </div>
          <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200 gap-0.5 ml-auto">
            <button type="button" data-hist-view="list" class="hist-view-btn px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-slate-600">Liste</button>
            <button type="button" data-hist-view="small" class="hist-view-btn px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-slate-600">Küçük</button>
            <button type="button" data-hist-view="medium" class="hist-view-btn px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-white text-dio-700 shadow-sm">Orta</button>
            <button type="button" data-hist-view="large" class="hist-view-btn px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-slate-600">Büyük</button>
          </div>
        </div>
        <div id="salesHistoryList" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </div>
    </section>

    <!-- ==================== ADMIN PANEL ==================== -->
    <section id="adminPanel" class="hidden space-y-5">
      <div id="adminBackBar" class="hidden">
        <button type="button" id="adminBackBtn" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 text-xs font-bold text-slate-700 shadow-sm transition">
          <span>←</span> <span id="adminBackBtnText" data-i18n="back">Geri</span>
        </button>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-1.5 bg-white p-1.5 rounded-2xl border border-slate-200 overflow-x-auto max-w-full">
          <button type="button" data-admin-tab="dashboard" data-i18n="adminTabDash" class="admin-tab-btn whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition tab-pill-active">Bölgeler Dashboard</button>
          <button type="button" data-admin-tab="manage" data-i18n="adminTabManage" class="admin-tab-btn whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition text-slate-600 hover:bg-slate-100">Bölge & Kullanıcılar</button>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" id="toggleRangeBtn" class="px-3 py-2 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 text-xs font-bold text-dio-700 shrink-0">Son 30 Gün</button>
          <button type="button" id="exportCsvBtn" data-i18n="exportCsv" class="px-3.5 py-2 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 text-xs font-bold text-slate-700 flex items-center gap-1.5 shrink-0">
            Excel (CSV) İndir
          </button>
        </div>
      </div>

      <!-- Admin Tab 1: Dashboard -->
      <div id="adminTabDashboard" class="space-y-4">
        <div class="glass-card rounded-2xl p-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-3 items-end">
            <div class="lg:col-span-4">
              <label data-i18n="quickSearch" class="block text-[11px] font-bold text-slate-500 uppercase tracking-wider mb-1">Hızlı Arama</label>
              <input id="adminSearch" type="text" placeholder="Bölge, satışçı, irsaliye no veya klinik..." class="w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
            </div>
            <div class="lg:col-span-2">
              <label data-i18n="regionLabel" class="block text-[11px] font-bold text-slate-500 uppercase tracking-wider mb-1">Bölge</label>
              <select id="adminFilterRegion" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none"></select>
            </div>
            <div class="lg:col-span-2">
              <label data-i18n="repLabel" class="block text-[11px] font-bold text-slate-500 uppercase tracking-wider mb-1">Satışçı</label>
              <select id="adminFilterRep" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none"></select>
            </div>
            <div class="lg:col-span-2">
              <label data-i18n="dateLabel" class="block text-[11px] font-bold text-slate-500 uppercase tracking-wider mb-1">Takvim / Tarih</label>
              <input id="adminFilterDate" type="date" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
            </div>
            <div class="lg:col-span-2 flex gap-2">
              <select id="adminFilterType" class="flex-1 px-2.5 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none">
                <option value="all">Tümü</option>
                <option value="TESLIM">Teslim</option>
                <option value="IADE">İade</option>
              </select>
              <button type="button" id="adminClearFilters" class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-600" title="Filtreleri Temizle">✕</button>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
          <div class="glass-card rounded-2xl p-4">
            <div data-i18n="kpiTotalLabel" class="text-xs font-semibold text-slate-500">Toplam İrsaliye Kaydı</div>
            <div id="kpiTotal" class="text-2xl font-extrabold text-dio-800 mt-1">0</div>
          </div>
          <div class="glass-card rounded-2xl p-4">
            <div data-i18n="kpiDelLabel" class="text-xs font-semibold text-slate-500">Ürün Teslimi</div>
            <div id="kpiDelivered" class="text-2xl font-extrabold text-emerald-600 mt-1">0</div>
          </div>
          <div class="glass-card rounded-2xl p-4">
            <div data-i18n="kpiRetLabel" class="text-xs font-semibold text-slate-500">Ürün İadesi</div>
            <div id="kpiReturned" class="text-2xl font-extrabold text-amber-600 mt-1">0</div>
          </div>
          <div class="glass-card rounded-2xl p-4">
            <div data-i18n="kpiActiveLabel" class="text-xs font-semibold text-slate-500">Aktif Bölge / Satışçı</div>
            <div id="kpiRegionsReps" class="text-2xl font-extrabold text-slate-800 mt-1">0 / 0</div>
          </div>
        </div>

        <div class="glass-card rounded-2xl overflow-hidden">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
            <div id="explorerBreadcrumb" class="flex items-center flex-wrap gap-1.5 text-sm font-semibold text-slate-700"></div>
            <div class="flex items-center gap-2 ml-auto">
              <div id="explorerHint" class="text-[11px] font-medium text-slate-500 hidden sm:block"></div>
              <div id="adminViewSwitcher" class="flex items-center bg-slate-200/70 p-0.5 rounded-lg border border-slate-200 gap-0.5">
                <button type="button" data-admin-view="list" class="admin-view-btn px-2 py-1 rounded-md text-[10px] font-bold text-slate-600">Liste</button>
                <button type="button" data-admin-view="small" class="admin-view-btn px-2 py-1 rounded-md text-[10px] font-bold text-slate-600">Küçük</button>
                <button type="button" data-admin-view="medium" class="admin-view-btn px-2 py-1 rounded-md text-[10px] font-bold bg-white text-dio-700 shadow-sm">Orta</button>
                <button type="button" data-admin-view="large" class="admin-view-btn px-2 py-1 rounded-md text-[10px] font-bold text-slate-600">Büyük</button>
              </div>
            </div>
          </div>
          <div id="explorerContent" class="p-4 sm:p-5"></div>
        </div>
      </div>

      <!-- Admin Tab 2: Manage Regions & Users -->
      <div id="adminTabManage" class="hidden space-y-5">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <div class="glass-card rounded-2xl p-5">
            <h3 data-i18n="regionsTitle" class="text-sm font-extrabold text-dio-800 mb-3">Bölgeler (Klasörler)</h3>
            <form id="addRegionForm" class="flex gap-2 mb-4">
              <input id="newRegionName" type="text" required placeholder="Örn: Karadeniz" class="flex-1 px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
              <button type="submit" data-i18n="addBtn" class="px-4 py-2 rounded-xl bg-dio-600 hover:bg-dio-700 text-white text-xs font-bold shrink-0">Ekle</button>
            </form>
            <div id="regionsList" class="space-y-2"></div>
          </div>

          <div class="glass-card rounded-2xl p-5 lg:col-span-2">
            <h3 data-i18n="addUserTitle" class="text-sm font-extrabold text-dio-800 mb-3">Yeni Satışçı veya Admin Oluştur</h3>
            <form id="addUserForm" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Ad Soyad *</label>
                <input id="newUserFullName" type="text" required placeholder="Örn: Zeynep Demir" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Kullanıcı Adı *</label>
                <input id="newUserName" type="text" required placeholder="Örn: zeynep" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none lowercase" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Yetki (Panel) *</label>
                <select id="newUserRole" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none">
                  <option value="sales">Satışçı</option>
                  <option value="admin">Admin (Yönetici)</option>
                </select>
              </div>
              <div id="newUserRegionWrap">
                <label class="block text-xs font-semibold text-slate-600 mb-1">Bölge *</label>
                <select id="newUserRegion" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">İlk Şifre *</label>
                <input id="newUserPassword" type="text" required minlength="6" placeholder="En az 6 karakter" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-dio-600 outline-none" />
              </div>
              <div class="flex items-end">
                <button type="submit" id="addUserSubmitBtn" class="w-full py-2.5 rounded-xl bg-dio-600 hover:bg-dio-700 text-white text-sm font-bold transition">Kullanıcıyı Oluştur</button>
              </div>
            </form>
            <p class="text-[11px] text-slate-400 mt-2.5">* Admin oturumunuz düşmeden ikincil güvenli istemci üzerinden kullanıcı oluşturulur.</p>
          </div>
        </div>

        <div class="glass-card rounded-2xl overflow-visible">
          <div class="px-5 py-3.5 border-b border-slate-200 bg-slate-50 rounded-t-2xl">
            <h3 data-i18n="usersTableTitle" class="text-sm font-extrabold text-slate-800">Kayıtlı Kullanıcılar</h3>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left">
              <thead class="bg-white border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-500">
                <tr>
                  <th class="px-4 py-3">Ad Soyad</th>
                  <th class="px-4 py-3">Kullanıcı Adı</th>
                  <th class="px-4 py-3">Yetki</th>
                  <th class="px-4 py-3">Bölge</th>
                  <th class="px-4 py-3 text-right">İşlem</th>
                </tr>
              </thead>
              <tbody id="usersTableBody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Mobile Bottom Navigation -->
  <nav id="salesBottomNav" class="hidden md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-slate-200 safe-bottom">
    <div class="grid grid-cols-4 h-16">
      <button type="button" data-sales-tab="home" class="sales-mobile-btn flex flex-col items-center justify-center gap-1 text-[10px] font-bold text-dio-600">
        <span>🏠</span><span data-i18n="navHome">Ana Sayfa</span>
      </button>
      <button type="button" data-sales-tab="delivery" class="sales-mobile-btn flex flex-col items-center justify-center gap-1 text-[10px] font-bold text-slate-500">
        <span>📦</span><span data-i18n="deliveryShort">Teslim</span>
      </button>
      <button type="button" data-sales-tab="return" class="sales-mobile-btn flex flex-col items-center justify-center gap-1 text-[10px] font-bold text-slate-500">
        <span>↩️</span><span data-i18n="returnShort">İade</span>
      </button>
      <button type="button" data-sales-tab="history" class="sales-mobile-btn flex flex-col items-center justify-center gap-1 text-[10px] font-bold text-slate-500">
        <span>🕘</span><span data-i18n="navHistory">Geçmiş</span>
      </button>
    </div>
  </nav>
</div>

<!-- MODALS -->
<!-- Lightbox -->
<div id="lightbox" class="hidden fixed inset-0 z-50 bg-slate-900/90 backdrop-blur-sm flex items-center justify-center p-4">
  <div class="w-full max-w-3xl bg-white rounded-2xl overflow-hidden shadow-2xl">
    <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2">
      <div class="min-w-0">
        <div id="lightboxTitle" class="text-sm font-bold text-slate-900 truncate"></div>
        <div id="lightboxMeta" class="text-[11px] text-slate-500 truncate"></div>
      </div>
      <button type="button" id="lightboxClose" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">Kapat</button>
    </div>
    <div class="bg-slate-950 flex items-center justify-center max-h-[75vh]">
      <img id="lightboxImg" alt="İrsaliye" class="max-h-[75vh] w-auto object-contain" />
    </div>
  </div>
</div>

<!-- Edit Record Modal -->
<div id="editRecModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
  <div class="w-full max-w-md glass-card rounded-2xl p-5">
    <h3 class="text-base font-extrabold text-dio-800">Kaydı Düzenle</h3>
    <p id="editRecMeta" class="text-[11px] text-slate-500 mb-4"></p>
    <form id="editRecForm" class="space-y-3">
      <input id="editRecClinic" type="text" required placeholder="Klinik Adı" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 uppercase" />
      <input id="editRecWaybill" type="text" required placeholder="İrsaliye No" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 uppercase" />
      <input id="editRecReceiver" type="text" placeholder="Teslim Alan" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 uppercase" />
      <textarea id="editRecNotes" rows="3" placeholder="Açıklama" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 bg-slate-50 uppercase resize-none"></textarea>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" id="editRecCancel" class="px-4 py-2 rounded-xl bg-slate-100 text-xs font-bold text-slate-700">İptal</button>
        <button type="submit" class="px-4 py-2 rounded-xl bg-dio-600 text-white text-xs font-bold">Kaydet</button>
      </div>
    </form>
  </div>
</div>

<!-- Password Modal -->
<div id="pwdModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
  <div class="w-full max-w-sm glass-card rounded-2xl p-5">
    <h3 id="pwdModalTitle" class="text-base font-extrabold text-dio-800">Şifre Değiştir</h3>
    <p id="pwdModalSub" class="text-xs text-slate-500 mb-4"></p>
    <form id="pwdModalForm" class="space-y-3">
      <input id="pwdNewInput" type="password" required minlength="6" placeholder="Yeni şifre (en az 6 karakter)" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50" />
      <div class="flex justify-end gap-2">
        <button type="button" id="pwdModalCancel" class="px-4 py-2 rounded-xl bg-slate-100 text-xs font-bold text-slate-700">İptal</button>
        <button type="submit" class="px-4 py-2 rounded-xl bg-dio-600 text-white text-xs font-bold">Güncelle</button>
      </div>
    </form>
  </div>
</div>

<!-- Confirm Modal -->
<div id="confirmModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
  <div class="w-full max-w-sm glass-card rounded-2xl p-5">
    <p id="confirmModalText" class="text-sm font-semibold text-slate-800 mb-4"></p>
    <div class="flex justify-end gap-2">
      <button type="button" id="confirmCancelBtn" class="px-4 py-2 rounded-xl bg-slate-100 text-xs font-bold text-slate-700">Vazgeç</button>
      <button type="button" id="confirmOkBtn" class="px-4 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold">Onayla</button>
    </div>
  </div>
</div>

<!-- Live Camera Modal -->
<div id="cameraModal" class="hidden fixed inset-0 z-50 bg-slate-950 flex flex-col">
  <div class="px-4 py-3 flex items-center justify-between text-white border-b border-slate-800">
    <span class="text-sm font-bold">Kamera</span>
    <div class="flex items-center gap-2">
      <button type="button" id="cameraSwitchBtn" class="px-3 py-1.5 rounded-lg bg-slate-800 text-xs font-semibold">Çevir</button>
      <button type="button" id="cameraCloseBtn" class="px-3 py-1.5 rounded-lg bg-rose-600 text-xs font-semibold">Kapat</button>
    </div>
  </div>
  <div class="flex-1 flex items-center justify-center overflow-hidden bg-black relative">
    <video id="cameraVideo" autoplay playsinline class="w-full h-full object-contain"></video>
    <div id="cameraErrorBox" class="hidden text-center p-6 text-white space-y-3">
      <p class="text-sm">Canlı kamera açılamadı. Cihaz kamerasını kullanabilirsiniz.</p>
      <button type="button" id="cameraFallbackFileBtn" class="px-4 py-2 rounded-xl bg-dio-600 text-xs font-bold">Cihaz Kamerasını Aç</button>
    </div>
  </div>
  <div class="p-5 flex justify-center bg-slate-950 safe-bottom">
    <button type="button" id="cameraCaptureBtn" class="w-16 h-16 rounded-full bg-white border-4 border-slate-400 active:scale-95 transition"></button>
  </div>
</div>

<script>
(function () {
  'use strict';

  // ==================== SUPABASE BAĞLANTISI ====================
  const SUPABASE_URL = 'https://sdtszrfioqvkbdbhwcve.supabase.co';
  const SUPABASE_KEY = 'sb_publishable_xSHAvI9d39RQKG35nvmYdw_NeR7gNgE';
  const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
  // Admin oturumunu düşürmeden yeni kullanıcı oluşturmak için ikincil istemci:
  const sbAdminHelper = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY, {
    auth: { persistSession: false, autoRefreshToken: false }
  });

  const STORAGE_KEY = 'dio_irsaliye_ui_v3';
  const EDIT_WINDOW_MS = 5 * 60 * 1000;

  // ==================== ÇEVİRİ SÖZLÜĞÜ (TR / EN) ====================
  const I18N = {
    tr: {
      portalTitle: 'İRSALİYE TAKİP PORTALI',
      headerTitle: 'İRSALİYE TAKİP',
      usernameLabel: 'Kullanıcı Adı',
      passwordLabel: 'Şifre',
      loginBtn: 'Giriş Yap',
      pwdBtn: 'Şifre',
      logoutBtn: 'Çıkış',
      back: 'Geri',
      deliveryShort: 'Teslim',
      returnShort: 'İade',
      tabHome: 'Ana Sayfa',
      tabDelivery: 'Ürün Teslimi',
      tabReturn: 'Ürün İadesi',
      tabHistory: 'Geçmiş Teslimatlar',
      navHome: 'Ana Sayfa',
      navHistory: 'Geçmiş',
      cardDelTitle: '1. Ürün Teslimi',
      cardDelDesc: 'Klinik adı, irsaliye no, teslim alan ve irsaliye fotoğrafıyla yeni teslimat kaydı oluşturun.',
      startDel: 'Teslimat Başlat →',
      cardRetTitle: '2. Ürün İadesi Al',
      cardRetDesc: 'Önceden teslim edilen irsaliye numarasına istinaden değişim / iade ürün kaydı ve fotoğraf ekleyin.',
      startRet: 'İade Kaydet →',
      recentTitle: 'Son Hareketler',
      seeAll: 'Tümünü Gör',
      newDelTitle: 'Yeni Ürün Teslimi Kaydı',
      newRetTitle: 'Ürün İadesi Kaydı',
      clinicLabel: 'Klinik Adı *',
      waybillLabel: 'İrsaliye Numarası *',
      refWaybillLabel: 'İstinaden İrsaliye No *',
      receiverLabel: 'Teslim Alan Kişi *',
      photoLabel: 'İrsaliye Fotoğrafı *',
      retPhotoLabel: 'İade Ürün / Belge Fotoğrafı *',
      takePhoto: 'Kamera ile Çek',
      pickGallery: 'Galeriden Seç',
      removeBtn: 'Kaldır',
      notesLabel: 'Açıklama',
      notesReqLabel: 'Açıklama *',
      saveDelBtn: 'Teslimatı Kaydet ve Arşivle',
      saveRetBtn: 'İade Kaydını Oluştur',
      all: 'Tümü',
      adminTabDash: 'Bölgeler Dashboard',
      adminTabManage: 'Bölge & Kullanıcılar',
      exportCsv: 'Excel (CSV) İndir',
      quickSearch: 'Hızlı Arama',
      regionLabel: 'Bölge',
      repLabel: 'Satışçı',
      dateLabel: 'Takvim / Tarih',
      kpiTotalLabel: 'Toplam İrsaliye Kaydı',
      kpiDelLabel: 'Ürün Teslimi',
      kpiRetLabel: 'Ürün İadesi',
      kpiActiveLabel: 'Aktif Bölge / Satışçı',
      regionsTitle: 'Bölgeler (Klasörler)',
      addBtn: 'Ekle',
      addUserTitle: 'Yeni Satışçı veya Admin Oluştur',
      usersTableTitle: 'Kayıtlı Kullanıcılar'
    },
    en: {
      portalTitle: 'WAYBILL TRACKING PORTAL',
      headerTitle: 'WAYBILL TRACKING',
      usernameLabel: 'Username',
      passwordLabel: 'Password',
      loginBtn: 'Sign In',
      pwdBtn: 'Password',
      logoutBtn: 'Logout',
      back: 'Back',
      deliveryShort: 'Delivery',
      returnShort: 'Return',
      tabHome: 'Home',
      tabDelivery: 'Product Delivery',
      tabReturn: 'Product Return',
      tabHistory: 'History',
      navHome: 'Home',
      navHistory: 'History',
      cardDelTitle: '1. Product Delivery',
      cardDelDesc: 'Create a new delivery record with clinic name, waybill no, receiver, and photo.',
      startDel: 'Start Delivery →',
      cardRetTitle: '2. Product Return',
      cardRetDesc: 'Log an exchange or return referencing a previously delivered waybill number.',
      startRet: 'Log Return →',
      recentTitle: 'Recent Activity',
      seeAll: 'See All',
      newDelTitle: 'New Product Delivery',
      newRetTitle: 'New Product Return',
      clinicLabel: 'Clinic Name *',
      waybillLabel: 'Waybill Number *',
      refWaybillLabel: 'Reference Waybill No *',
      receiverLabel: 'Received By *',
      photoLabel: 'Waybill Photo *',
      retPhotoLabel: 'Return Product / Doc Photo *',
      takePhoto: 'Take Photo',
      pickGallery: 'From Gallery',
      removeBtn: 'Remove',
      notesLabel: 'Notes',
      notesReqLabel: 'Notes *',
      saveDelBtn: 'Save & Archive Delivery',
      saveRetBtn: 'Create Return Record',
      all: 'All',
      adminTabDash: 'Regions Dashboard',
      adminTabManage: 'Regions & Users',
      exportCsv: 'Export Excel (CSV)',
      quickSearch: 'Quick Search',
      regionLabel: 'Region',
      repLabel: 'Sales Rep',
      dateLabel: 'Calendar / Date',
      kpiTotalLabel: 'Total Waybill Records',
      kpiDelLabel: 'Deliveries',
      kpiRetLabel: 'Returns',
      kpiActiveLabel: 'Active Regions / Reps',
      regionsTitle: 'Regions (Folders)',
      addBtn: 'Add',
      addUserTitle: 'Create Sales Rep or Admin',
      usersTableTitle: 'Registered Users'
    }
  };

  // ==================== STATE ====================
  let uiPrefs = loadUiPrefs();
  let state = {
    regions: [],
    users: [],
    records: [],
    lang: uiPrefs.lang || 'tr',
    theme: uiPrefs.theme || 'auto',
    histViewMode: uiPrefs.histViewMode || 'medium',
    adminViewMode: uiPrefs.adminViewMode || 'medium'
  };

  let currentUser = null;
  let currentSalesTab = 'home';
  let currentAdminTab = 'dashboard';
  let histFilter = 'all';
  let delPhotoData = '';
  let retPhotoData = '';
  let explorerRegion = null;
  let explorerRepId = null;
  let pendingConfirmAction = null;
  let serverDataRange = '30d';
  let lastAdminFilteredRecords = [];
  let isSubmitting = false;
  let editingRecordId = null;

  function loadUiPrefs() {
    try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}'); } catch (e) { return {}; }
  }
  function saveUiPrefs() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify({
        lang: state.lang,
        theme: state.theme,
        histViewMode: state.histViewMode,
        adminViewMode: state.adminViewMode
      }));
    } catch (e) {}
  }

  function applyLang(lang) {
    state.lang = lang === 'en' ? 'en' : 'tr';
    saveUiPrefs();
    const dict = I18N[state.lang];
    document.querySelectorAll('[data-i18n]').forEach((el) => {
      const k = el.dataset.i18n;
      if (dict[k]) el.textContent = dict[k];
    });
    document.querySelectorAll('.lang-btn').forEach((btn) => {
      const active = btn.dataset.langBtn === state.lang;
      btn.classList.toggle('bg-dio-600', active);
      btn.classList.toggle('text-white', active);
      btn.classList.toggle('text-slate-600', !active);
    });
    const rangeBtn = document.getElementById('toggleRangeBtn');
    if (rangeBtn) {
      rangeBtn.textContent = serverDataRange === '30d'
        ? (state.lang === 'en' ? 'Last 30 Days' : 'Son 30 Gün')
        : (state.lang === 'en' ? 'All History' : 'Tüm Geçmiş');
    }
    populateRegionSelects();
    populateAdminRepFilter();
    if (currentUser) {
      if (currentUser.role === 'admin') {
        if (currentAdminTab === 'dashboard') renderAdminDashboard();
        if (currentAdminTab === 'manage') renderAdminManage();
      } else {
        renderSalesViews();
      }
    }
  }

  // ==================== HELPERS ====================
  function slugify(text) {
    return String(text || '')
      .replace(/İ/g, 'I').replace(/ı/g, 'i').replace(/Ğ/g, 'G').replace(/ğ/g, 'g')
      .replace(/Ü/g, 'U').replace(/ü/g, 'u').replace(/Ş/g, 'S').replace(/ş/g, 's')
      .replace(/Ö/g, 'O').replace(/ö/g, 'o').replace(/Ç/g, 'C').replace(/ç/g, 'c')
      .replace(/[^a-zA-Z0-9_-]/g, '');
  }
  function toTrUpper(str) { return String(str || '').toLocaleUpperCase('tr-TR'); }
  function escapeHtml(str) {
    return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }
  function displayRegion(name) {
    const s = String(name || '').trim();
    if (state.lang !== 'en') return s;
    const map = { 'TÜM BÖLGELER': 'All Regions', 'ASYA': 'ASIA', 'AVRUPA': 'EUROPE', 'KURYE İSTANBUL': 'COURIER ISTANBUL', 'KURYE ISTANBUL': 'COURIER ISTANBUL' };
    return map[s.toLocaleUpperCase('tr-TR')] || s;
  }
  function nowDate() { return new Date().toISOString().slice(0, 10); }
  function nowTime() {
    const d = new Date();
    return String(d.getHours()).padStart(2, '0') + ':' + String(d.getMinutes()).padStart(2, '0');
  }
  function canEditRecord(rec) {
    if (!currentUser) return false;
    if (currentUser.role === 'admin') return true;
    if (rec.repId !== currentUser.id) return false;
    return (Date.now() - Number(rec.createdAtMs || 0)) <= EDIT_WINDOW_MS;
  }
  function remainingEditMins(rec) {
    return Math.max(1, Math.ceil((EDIT_WINDOW_MS - (Date.now() - Number(rec.createdAtMs || 0))) / 60000));
  }
  function toEmail(username) {
    const u = String(username || '').trim().toLowerCase();
    return u.includes('@') ? u : (u + '@dioimplant.local');
  }
  function dataUrlToBlob(dataUrl) {
    const arr = dataUrl.split(',');
    const mime = arr[0].match(/:(.*?);/)[1];
    const bstr = atob(arr[1]);
    let n = bstr.length;
    const u8arr = new Uint8Array(n);
    while (n--) u8arr[n] = bstr.charCodeAt(n);
    return new Blob([u8arr], { type: mime });
  }

  let toastTimer = null;
  function showToast(msg, type = 'success') {
    const el = document.getElementById('toast');
    const inner = document.getElementById('toastInner');
    const styles = {
      success: 'bg-emerald-600 text-white border-emerald-500',
      error: 'bg-rose-600 text-white border-rose-500',
      info: 'bg-dio-700 text-white border-dio-600'
    };
    inner.className = 'toast-enter flex items-center gap-2.5 px-4 py-3 rounded-xl text-sm font-medium shadow-xl border ' + (styles[type] || styles.info);
    inner.textContent = msg;
    el.classList.remove('hidden');
    if (toastTimer) clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.add('hidden'), 3400);
  }

  function openConfirm(text, onOk) {
    document.getElementById('confirmModalText').textContent = text;
    pendingConfirmAction = onOk;
    document.getElementById('confirmModal').classList.remove('hidden');
  }

  async function getSignedPhotoUrl(pathOrUrl) {
    if (!pathOrUrl) return '';
    if (pathOrUrl.startsWith('data:') || pathOrUrl.startsWith('http')) return pathOrUrl;
    const { data, error } = await sb.storage.from('waybill-photos').createSignedUrl(pathOrUrl, 3600);
    return error ? '' : data.signedUrl;
  }

  // ==================== SUPABASE DATA OPS ====================
  async function loadPublicRegions() {
    const { data } = await sb.from('regions').select('name').order('name');
    if (data && data.length) {
      state.regions = data.map((r) => r.name);
      populateRegionSelects();
    }
  }

  async function refreshServerData() {
    if (!currentUser) return;
    try {
      const { data: regData } = await sb.from('regions').select('name').order('name');
      if (regData) state.regions = regData.map((r) => r.name);

      if (currentUser.role === 'admin') {
        const { data: profData } = await sb.from('profiles').select('*').order('full_name');
        if (profData) {
          state.users = profData.map((u) => ({
            id: u.id,
            username: u.username || u.email || '',
            fullName: u.full_name || '',
            role: u.role || 'sales',
            region: u.region || 'Genel'
          }));
        }
      } else {
        state.users = [currentUser];
      }

      let query = sb.from('waybills').select('*').order('created_at', { ascending: false });
      if (currentUser.role !== 'admin') query = query.eq('rep_id', currentUser.id);
      if (serverDataRange === '30d') {
        query = query.gte('created_at', new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString());
      }
      const { data: recData, error: recErr } = await query;
      if (recErr) throw recErr;

      state.records = await Promise.all((recData || []).map(async (r) => {
        const createdMs = Date.parse(r.created_at) || Date.now();
        const dtObj = new Date(createdMs);
        const photoPath = r.photo_path || r.photo_url || '';
        const signedUrl = await getSignedPhotoUrl(photoPath);
        return {
          id: r.id,
          createdAtMs: createdMs,
          type: r.type || 'TESLIM',
          region: r.region || '',
          repId: r.rep_id || '',
          repName: r.rep_name || '',
          clinic: r.clinic_name || '',
          waybillNo: r.waybill_no || '',
          receiver: r.receiver_name || '',
          notes: r.notes || '',
          date: r.delivery_date || dtObj.toISOString().slice(0, 10),
          time: r.delivery_time || (String(dtObj.getHours()).padStart(2, '0') + ':' + String(dtObj.getMinutes()).padStart(2, '0')),
          fileName: r.file_name || (r.waybill_no + '.jpg'),
          photoPath,
          photo: signedUrl
        };
      }));

      populateRegionSelects();
      populateAdminRepFilter();
      if (currentUser.role === 'admin') {
        if (currentAdminTab === 'dashboard') renderAdminDashboard();
        if (currentAdminTab === 'manage') renderAdminManage();
      } else {
        renderSalesViews();
      }
    } catch (err) {
      showToast('Veriler yüklenirken hata: ' + (err.message || err), 'error');
    }
  }

  async function uploadWaybillPhoto(base64Data, fileName, region) {
    const blob = dataUrlToBlob(base64Data);
    const path = `${slugify(region)}/${currentUser.id}/${Date.now()}_${fileName}`;
    const { error } = await sb.storage.from('waybill-photos').upload(path, blob, {
      contentType: 'image/jpeg',
      upsert: false
    });
    if (error) throw error;
    return path;
  }

  // ==================== AUTH ====================
  async function handleLogin(e) {
    e.preventDefault();
    const username = document.getElementById('loginUsername').value.trim().toLowerCase();
    const password = document.getElementById('loginPassword').value;
    const errEl = document.getElementById('loginError');
    errEl.classList.add('hidden');
    try {
      showToast(state.lang === 'en' ? 'Signing in...' : 'Giriş yapılıyor...', 'info');
      const { data, error } = await sb.auth.signInWithPassword({ email: toEmail(username), password });
      if (error) throw error;
      const { data: profile, error: profErr } = await sb.from('profiles').select('*').eq('id', data.user.id).single();
      if (profErr || !profile) throw new Error('Kullanıcı profili bulunamadı. Yöneticiye başvurun.');
      currentUser = {
        id: profile.id,
        username: profile.username || username,
        fullName: profile.full_name || username,
        role: profile.role || 'sales',
        region: profile.region || 'Genel'
      };
      enterApp();
      await refreshServerData();
    } catch (err) {
      errEl.textContent = err.message === 'Invalid login credentials'
        ? (state.lang === 'en' ? 'Invalid username or password.' : 'Kullanıcı adı veya şifre hatalı.')
        : (err.message || 'Giriş yapılamadı.');
      errEl.classList.remove('hidden');
    }
  }

  function enterApp() {
    document.getElementById('loginView').classList.add('hidden');
    document.getElementById('appShell').classList.remove('hidden');
    document.getElementById('headerSubtitle').textContent =
      currentUser.role === 'admin'
        ? `Admin: ${currentUser.fullName} • ${displayRegion(currentUser.region)}`
        : `${state.lang === 'en' ? 'Sales Rep' : 'Satışçı'}: ${currentUser.fullName} • ${displayRegion(currentUser.region)}`;

    if (currentUser.role === 'admin') {
      document.getElementById('salesPanel').classList.add('hidden');
      document.getElementById('salesBottomNav').classList.add('hidden');
      document.getElementById('adminPanel').classList.remove('hidden');
      explorerRegion = null;
      explorerRepId = null;
      populateAdminRepFilter();
      switchAdminTab('dashboard');
    } else {
      document.getElementById('adminPanel').classList.add('hidden');
      document.getElementById('salesPanel').classList.remove('hidden');
      document.getElementById('salesBottomNav').classList.remove('hidden');
      document.getElementById('salesRegionBadge').textContent = currentUser.region.toUpperCase() + (state.lang === 'en' ? ' REGION' : ' BÖLGESİ');
      document.getElementById('salesGreeting').textContent = (state.lang === 'en' ? 'Welcome, ' : 'Hoş geldin, ') + currentUser.fullName;
      switchSalesTab('home');
    }
  }

  // ==================== NAVIGATION & VIEWS ====================
  function updateBackBars() {
    const sBar = document.getElementById('salesBackBar');
    const aBar = document.getElementById('adminBackBar');
    if (sBar) sBar.classList.toggle('hidden', !currentUser || currentUser.role !== 'sales' || currentSalesTab === 'home');
    if (aBar) aBar.classList.toggle('hidden', !currentUser || currentUser.role !== 'admin' || (currentAdminTab === 'dashboard' && !explorerRegion && !explorerRepId));
  }

  function handleBackNavigation() {
    if (!currentUser) return;
    if (currentUser.role === 'sales') { if (currentSalesTab !== 'home') switchSalesTab('home'); return; }
    if (currentAdminTab !== 'dashboard') { switchAdminTab('dashboard'); return; }
    if (explorerRepId) { explorerRepId = null; renderAdminDashboard(); updateBackBars(); return; }
    if (explorerRegion) { explorerRegion = null; renderAdminDashboard(); updateBackBars(); return; }
  }

  function switchSalesTab(tab) {
    currentSalesTab = tab;
    ['home', 'delivery', 'return', 'history'].forEach((t) => {
      document.getElementById('salesTab' + t.charAt(0).toUpperCase() + t.slice(1)).classList.toggle('hidden', t !== tab);
    });
    document.querySelectorAll('.sales-tab-btn').forEach((b) => {
      const active = b.dataset.salesTab === tab;
      b.classList.toggle('tab-pill-active', active);
      b.classList.toggle('text-slate-600', !active);
      b.classList.toggle('hover:bg-slate-100', !active);
    });
    document.querySelectorAll('.sales-mobile-btn').forEach((b) => {
      const active = b.dataset.salesTab === tab;
      b.classList.toggle('text-dio-600', active);
      b.classList.toggle('text-slate-500', !active);
    });
    renderSalesViews();
    updateBackBars();
  }

  function switchAdminTab(tab) {
    currentAdminTab = tab;
    ['dashboard', 'manage'].forEach((t) => {
      const el = document.getElementById('adminTab' + t.charAt(0).toUpperCase() + t.slice(1));
      if (el) el.classList.toggle('hidden', t !== tab);
    });
    document.querySelectorAll('.admin-tab-btn').forEach((b) => {
      const active = b.dataset.adminTab === tab;
      b.classList.toggle('tab-pill-active', active);
      b.classList.toggle('text-slate-600', !active);
      b.classList.toggle('hover:bg-slate-100', !active);
    });
    if (tab === 'dashboard') renderAdminDashboard();
    if (tab === 'manage') renderAdminManage();
    updateBackBars();
  }

  function populateRegionSelects() {
    const filterSel = document.getElementById('adminFilterRegion');
    const newUserSel = document.getElementById('newUserRegion');
    if (filterSel) {
      const prev = filterSel.value || 'all';
      filterSel.innerHTML = `<option value="all">${state.lang === 'en' ? 'All Regions' : 'Tüm Bölgeler'}</option>` +
        state.regions.map((r) => `<option value="${escapeHtml(r)}">${escapeHtml(displayRegion(r))}</option>`).join('');
      if (prev === 'all' || state.regions.includes(prev)) filterSel.value = prev;
    }
    if (newUserSel) {
      const prevNew = newUserSel.value;
      newUserSel.innerHTML = state.regions.map((r) => `<option value="${escapeHtml(r)}">${escapeHtml(displayRegion(r))}</option>`).join('');
      if (prevNew && state.regions.includes(prevNew)) newUserSel.value = prevNew;
    }
  }

  function populateAdminRepFilter() {
    const regFilter = document.getElementById('adminFilterRegion').value;
    const repSel = document.getElementById('adminFilterRep');
    const prev = repSel.value;
    const reps = state.users.filter((u) => u.role === 'sales' && (regFilter === 'all' || u.region === regFilter));
    repSel.innerHTML = `<option value="all">${state.lang === 'en' ? 'All Sales Reps' : 'Tüm Satışçılar'}</option>` +
      reps.map((u) => `<option value="${u.id}">${escapeHtml(u.fullName)}</option>`).join('');
    if (reps.some((r) => r.id === prev)) repSel.value = prev;
  }

  // ==================== RENDER CARDS ====================
  function openLightbox(rec) {
    document.getElementById('lightboxTitle').textContent = rec.fileName || (rec.waybillNo + ' - ' + rec.clinic);
    document.getElementById('lightboxMeta').textContent = `${rec.region} • ${rec.repName} • ${rec.date} ${rec.time}`;
    document.getElementById('lightboxImg').src = rec.photo || '';
    document.getElementById('lightbox').classList.remove('hidden');
  }

  function renderRecordListItem(rec) {
    const isRet = rec.type === 'IADE';
    const badgeCls = isRet ? 'bg-amber-50 text-amber-700 border-amber-200' : 'bg-emerald-50 text-emerald-700 border-emerald-200';
    const badgeTxt = isRet ? (state.lang === 'en' ? 'RETURN' : 'İADE') : (state.lang === 'en' ? 'DELIVERY' : 'TESLİM');
    return `
      <div class="flex items-center gap-3 px-4 py-3 hover:bg-slate-50 transition">
        <button type="button" data-zoom-id="${rec.id}" class="w-11 h-11 rounded-lg overflow-hidden border border-slate-200 shrink-0 bg-slate-100">
          <img loading="lazy" src="${rec.photo}" alt="${escapeHtml(rec.waybillNo)}" class="w-full h-full object-cover" />
        </button>
        <div class="min-w-0 flex-1 grid grid-cols-1 sm:grid-cols-12 gap-1 sm:gap-3 items-center">
          <div class="sm:col-span-5 min-w-0">
            <div class="text-sm font-bold text-slate-900 truncate">${escapeHtml(rec.clinic)}</div>
            <div class="text-[11px] text-slate-500 truncate">${escapeHtml(rec.notes || rec.receiver || rec.region)}</div>
          </div>
          <div class="sm:col-span-3 flex items-center gap-1.5">
            <span class="text-[10px] font-bold px-2 py-0.5 rounded border ${badgeCls}">${badgeTxt}</span>
            <span class="text-xs font-bold text-dio-700 truncate">${escapeHtml(rec.waybillNo)}</span>
          </div>
          <div class="sm:col-span-4 text-left sm:text-right text-[11px] text-slate-500 truncate">${rec.date} • ${rec.time}</div>
        </div>
      </div>`;
  }

  function renderRecordSmallTile(rec) {
    const isRet = rec.type === 'IADE';
    const badgeCls = isRet ? 'bg-amber-500 text-white' : 'bg-emerald-600 text-white';
    const badgeTxt = isRet ? (state.lang === 'en' ? 'RET' : 'İADE') : (state.lang === 'en' ? 'DEL' : 'TES');
    return `
      <button type="button" data-zoom-id="${rec.id}" class="folder-card text-left glass-card rounded-xl overflow-hidden flex flex-col">
        <div class="relative h-24 bg-slate-100 w-full">
          <img loading="lazy" src="${rec.photo}" alt="${escapeHtml(rec.waybillNo)}" class="w-full h-full object-cover" />
          <span class="absolute top-1.5 left-1.5 px-1.5 py-0.5 rounded text-[9px] font-extrabold ${badgeCls}">${badgeTxt}</span>
        </div>
        <div class="p-2.5 w-full min-w-0">
          <div class="text-xs font-bold text-slate-900 truncate">${escapeHtml(rec.clinic)}</div>
          <div class="text-[10px] font-semibold text-dio-700 truncate mt-0.5">${escapeHtml(rec.waybillNo)}</div>
          <div class="text-[9px] text-slate-400 truncate mt-0.5">${rec.date}</div>
        </div>
      </button>`;
  }

  function renderRecordLargeCard(rec) {
    const isRet = rec.type === 'IADE';
    const badgeCls = isRet ? 'bg-amber-50 text-amber-700 border-amber-200' : 'bg-emerald-50 text-emerald-700 border-emerald-200';
    const badgeTxt = isRet ? (state.lang === 'en' ? 'PRODUCT RETURN' : 'ÜRÜN İADE') : (state.lang === 'en' ? 'PRODUCT DELIVERY' : 'ÜRÜN TESLİMİ');
    return `
      <div class="glass-card rounded-2xl overflow-hidden flex flex-col">
        <div class="relative h-72 bg-slate-100 cursor-pointer" data-zoom-id="${rec.id}">
          <img loading="lazy" src="${rec.photo}" alt="${escapeHtml(rec.waybillNo)}" class="w-full h-full object-cover" />
          <span class="absolute top-3 left-3 px-3 py-1 rounded-lg border text-xs font-extrabold ${badgeCls}">${badgeTxt}</span>
        </div>
        <div class="p-5 flex-1 flex flex-col gap-2">
          <div class="flex items-start justify-between gap-2">
            <h4 class="text-base font-extrabold text-slate-900 leading-snug">${escapeHtml(rec.clinic)}</h4>
            <span class="text-xs font-bold text-dio-700 bg-dio-50 px-2.5 py-1 rounded-lg shrink-0">${escapeHtml(rec.waybillNo)}</span>
          </div>
          <div class="text-xs text-slate-500">${escapeHtml(rec.region)} • ${escapeHtml(rec.repName)} • ${rec.date} ${rec.time}</div>
          ${rec.receiver ? `<div class="text-xs text-slate-700"><span class="font-semibold">${state.lang === 'en' ? 'Received By' : 'Teslim Alan'}:</span> ${escapeHtml(rec.receiver)}</div>` : ''}
          ${rec.notes ? `<p class="text-sm text-slate-600 mt-1">${escapeHtml(rec.notes)}</p>` : ''}
        </div>
      </div>`;
  }

  function renderRecordRowCompact(rec) {
    const isRet = rec.type === 'IADE';
    const badgeCls = isRet ? 'bg-amber-50 text-amber-700' : 'bg-emerald-50 text-emerald-700';
    const badgeTxt = isRet ? (state.lang === 'en' ? 'RETURN' : 'İADE') : (state.lang === 'en' ? 'DELIVERY' : 'TESLİM');
    return `
      <div class="flex items-center gap-3 p-2.5 rounded-xl border border-slate-100 hover:bg-slate-50 transition">
        <button type="button" data-zoom-id="${rec.id}" class="w-12 h-12 rounded-lg overflow-hidden border border-slate-200 shrink-0 bg-slate-100">
          <img loading="lazy" src="${rec.photo}" alt="Fotoğraf" class="w-full h-full object-cover" />
        </button>
        <div class="min-w-0 flex-1">
          <div class="flex items-center gap-2">
            <span class="text-[10px] font-bold px-2 py-0.5 rounded ${badgeCls}">${badgeTxt}</span>
            <span class="text-xs font-bold text-slate-900 truncate">${escapeHtml(rec.clinic)}</span>
          </div>
          <div class="text-[11px] text-slate-500 mt-0.5 truncate">${escapeHtml(rec.waybillNo)} • ${rec.date} ${rec.time}</div>
        </div>
      </div>`;
  }

  function renderRecordCard(rec, showDelete) {
    const isEn = state.lang === 'en';
    const isRet = rec.type === 'IADE';
    const badgeCls = isRet ? 'bg-amber-50 text-amber-700 border-amber-200' : 'bg-emerald-50 text-emerald-700 border-emerald-200';
    const badgeTxt = isRet ? (isEn ? 'RETURN' : 'ÜRÜN İADE') : (isEn ? 'DELIVERY' : 'ÜRÜN TESLİMİ');
    return `
      <div class="glass-card rounded-2xl overflow-hidden flex flex-col">
        <div class="relative h-44 bg-slate-100 cursor-pointer" data-zoom-id="${rec.id}">
          <img loading="lazy" src="${rec.photo}" alt="${escapeHtml(rec.waybillNo)}" class="w-full h-full object-cover" />
          <span class="absolute top-2.5 left-2.5 px-2.5 py-1 rounded-lg border text-[10px] font-extrabold ${badgeCls}">${badgeTxt}</span>
        </div>
        <div class="p-4 flex-1 flex flex-col gap-1.5">
          <div class="flex items-start justify-between gap-2">
            <h4 class="text-sm font-bold text-slate-900 leading-snug">${escapeHtml(rec.clinic)}</h4>
            <span class="text-[11px] font-bold text-dio-700 bg-dio-50 px-2 py-0.5 rounded-md shrink-0">${escapeHtml(rec.waybillNo)}</span>
          </div>
          <div class="text-xs text-slate-500">${escapeHtml(displayRegion(rec.region))} • ${escapeHtml(rec.repName)}</div>
          ${rec.receiver ? `<div class="text-xs text-slate-700"><span class="font-semibold">${isEn ? 'Received By' : 'Teslim Alan'}:</span> ${escapeHtml(rec.receiver)}</div>` : ''}
          ${rec.notes ? `<p class="text-xs text-slate-600 mt-1 line-clamp-2">${escapeHtml(rec.notes)}</p>` : ''}
          <div class="mt-auto pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
            <div class="text-[10px] text-slate-400 truncate">${rec.date} ${rec.time}</div>
            ${(showDelete || canEditRecord(rec)) ? `<div class="flex items-center gap-2 shrink-0">
              ${currentUser && currentUser.role === 'sales' ? `<span class="text-[10px] font-semibold text-amber-600">${remainingEditMins(rec)} ${isEn ? 'min' : 'dk'}</span>` : ''}
              <button type="button" data-edit-rec="${rec.id}" class="text-[11px] font-bold text-dio-600 hover:underline">${isEn ? 'Edit' : 'Düzenle'}</button>
              <button type="button" data-del-rec="${rec.id}" class="text-[11px] font-bold text-rose-600 hover:underline">${isEn ? 'Delete' : 'Sil'}</button>
            </div>` : ''}
          </div>
        </div>
      </div>`;
  }

  function attachRecordClickListeners(container) {
    container.querySelectorAll('[data-zoom-id]').forEach((el) => {
      el.addEventListener('click', () => {
        const rec = state.records.find((r) => r.id === el.dataset.zoomId);
        if (rec) openLightbox(rec);
      });
    });
    container.querySelectorAll('[data-edit-rec]').forEach((el) => {
      el.addEventListener('click', () => {
        const rec = state.records.find((r) => r.id === el.dataset.editRec);
        if (!rec) return;
        editingRecordId = rec.id;
        document.getElementById('editRecMeta').textContent = `${rec.region} • ${rec.repName} • ${rec.date} ${rec.time}`;
        document.getElementById('editRecClinic').value = toTrUpper(rec.clinic);
        document.getElementById('editRecWaybill').value = toTrUpper(rec.waybillNo);
        document.getElementById('editRecReceiver').value = toTrUpper(rec.receiver || '');
        document.getElementById('editRecNotes').value = toTrUpper(rec.notes || '');
        document.getElementById('editRecModal').classList.remove('hidden');
      });
    });
    container.querySelectorAll('[data-del-rec]').forEach((el) => {
      el.addEventListener('click', () => {
        const id = el.dataset.delRec;
        const rec = state.records.find((r) => r.id === id);
        openConfirm('Bu irsaliye kaydını ve fotoğrafını silmek istediğinize emin misiniz?', async () => {
          const { error } = await sb.from('waybills').delete().eq('id', id);
          if (error) { showToast('Silme yetkisi yok veya 5 dk süresi doldu.', 'error'); return; }
          // Storage'daki fotoğrafı da temizle
          if (rec && rec.photoPath && !rec.photoPath.startsWith('http')) {
            await sb.storage.from('waybill-photos').remove([rec.photoPath]).catch(() => {});
          }
          state.records = state.records.filter((r) => r.id !== id);
          if (currentUser.role === 'admin') renderAdminDashboard(); else renderSalesViews();
          showToast('Kayıt ve fotoğraf silindi.', 'info');
        });
      });
    });
  }

  function renderSalesViews() {
    if (!currentUser || currentUser.role !== 'sales') return;
    const myRecords = state.records.filter((r) => r.repId === currentUser.id);
    const deliveries = myRecords.filter((r) => r.type === 'TESLIM');
    const returns = myRecords.filter((r) => r.type === 'IADE');

    document.getElementById('salesDeliveryCount').textContent = deliveries.length;
    document.getElementById('salesReturnCount').textContent = returns.length;
    document.getElementById('deliveredWaybillsList').innerHTML = [...new Set(deliveries.map((r) => r.waybillNo))].map((w) => `<option value="${escapeHtml(w)}"></option>`).join('');

    const recentEl = document.getElementById('salesRecentList');
    const recent = myRecords.slice(0, 3);
    recentEl.innerHTML = recent.length === 0
      ? `<div class="text-xs text-slate-400 py-4 text-center">${state.lang === 'en' ? 'No records yet.' : 'Henüz kayıtlı teslimat veya iade bulunmuyor.'}</div>`
      : recent.map((r) => renderRecordRowCompact(r)).join('');
    attachRecordClickListeners(recentEl);

    const query = document.getElementById('salesHistSearch').value.trim().toLowerCase();
    const filtered = myRecords.filter((r) => {
      if (histFilter !== 'all' && r.type !== histFilter) return false;
      if (query) return (r.clinic + ' ' + r.waybillNo + ' ' + r.notes).toLowerCase().includes(query);
      return true;
    });

    const histEl = document.getElementById('salesHistoryList');
    document.querySelectorAll('.hist-view-btn').forEach((btn) => {
      const active = btn.dataset.histView === state.histViewMode;
      btn.classList.toggle('bg-white', active);
      btn.classList.toggle('text-dio-700', active);
      btn.classList.toggle('shadow-sm', active);
      btn.classList.toggle('text-slate-600', !active);
    });

    if (filtered.length === 0) {
      histEl.className = 'block';
      histEl.innerHTML = `<div class="glass-card rounded-2xl p-8 text-center text-sm text-slate-400">${state.lang === 'en' ? 'No matching records.' : 'Eşleşen kayıt bulunamadı.'}</div>`;
    } else if (state.histViewMode === 'list') {
      histEl.className = 'glass-card rounded-2xl divide-y divide-slate-100 overflow-hidden';
      histEl.innerHTML = filtered.map((r) => renderRecordListItem(r)).join('');
    } else if (state.histViewMode === 'small') {
      histEl.className = 'grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3';
      histEl.innerHTML = filtered.map((r) => renderRecordSmallTile(r)).join('');
    } else if (state.histViewMode === 'large') {
      histEl.className = 'grid grid-cols-1 lg:grid-cols-2 gap-5';
      histEl.innerHTML = filtered.map((r) => renderRecordLargeCard(r)).join('');
    } else {
      histEl.className = 'grid grid-cols-1 md:grid-cols-2 gap-4';
      histEl.innerHTML = filtered.map((r) => renderRecordCard(r, false)).join('');
    }
    attachRecordClickListeners(histEl);
  }

  function renderAdminRecordsContainer(container, list) {
    document.querySelectorAll('.admin-view-btn').forEach((btn) => {
      const active = btn.dataset.adminView === state.adminViewMode;
      btn.classList.toggle('bg-white', active);
      btn.classList.toggle('text-dio-700', active);
      btn.classList.toggle('shadow-sm', active);
      btn.classList.toggle('text-slate-600', !active);
    });
    if (list.length === 0) {
      container.innerHTML = `<div class="py-10 text-center text-sm text-slate-400">${state.lang === 'en' ? 'No records found.' : 'Kayıt bulunamadı.'}</div>`;
      return;
    }
    if (state.adminViewMode === 'list') {
      container.innerHTML = `<div class="border border-slate-200 rounded-2xl divide-y divide-slate-100 overflow-hidden bg-white">${list.map((r) => renderRecordListItem(r)).join('')}</div>`;
    } else if (state.adminViewMode === 'small') {
      container.innerHTML = `<div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3">${list.map((r) => renderRecordSmallTile(r)).join('')}</div>`;
    } else if (state.adminViewMode === 'large') {
      container.innerHTML = `<div class="grid grid-cols-1 lg:grid-cols-2 gap-5">${list.map((r) => renderRecordLargeCard(r)).join('')}</div>`;
    } else {
      container.innerHTML = `<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">${list.map((r) => renderRecordCard(r, true)).join('')}</div>`;
    }
    attachRecordClickListeners(container);
  }

  function renderAdminDashboard() {
    const search = document.getElementById('adminSearch').value.trim().toLowerCase();
    const fRegion = document.getElementById('adminFilterRegion').value;
    const fRep = document.getElementById('adminFilterRep').value;
    const fDate = document.getElementById('adminFilterDate').value;
    const fType = document.getElementById('adminFilterType').value;
    const hasActiveFilter = Boolean(search || fRegion !== 'all' || fRep !== 'all' || fDate || fType !== 'all');

    const filteredRecords = state.records.filter((r) => {
      if (fRegion !== 'all' && r.region !== fRegion) return false;
      if (fRep !== 'all' && r.repId !== fRep) return false;
      if (fDate && r.date !== fDate) return false;
      if (fType !== 'all' && r.type !== fType) return false;
      if (search) return (r.region + ' ' + r.repName + ' ' + r.clinic + ' ' + r.waybillNo + ' ' + r.notes).toLowerCase().includes(search);
      return true;
    });

    lastAdminFilteredRecords = filteredRecords;
    document.getElementById('kpiTotal').textContent = filteredRecords.length;
    document.getElementById('kpiDelivered').textContent = filteredRecords.filter((r) => r.type === 'TESLIM').length;
    document.getElementById('kpiReturned').textContent = filteredRecords.filter((r) => r.type === 'IADE').length;
    document.getElementById('kpiRegionsReps').textContent = `${state.regions.length} / ${state.users.filter((u) => u.role === 'sales').length}`;

    const bc = document.getElementById('explorerBreadcrumb');
    const hint = document.getElementById('explorerHint');
    const content = document.getElementById('explorerContent');
    updateBackBars();

    if (hasActiveFilter) {
      bc.innerHTML = `<button type="button" id="bcResetBtn" class="text-dio-600 hover:underline">Ana Dizin</button><span class="text-slate-400">/</span><span>Filtre Sonuçları (${filteredRecords.length})</span>`;
      document.getElementById('bcResetBtn').addEventListener('click', clearAdminFilters);
      hint.textContent = 'Canlı filtre aktif';
      renderAdminRecordsContainer(content, filteredRecords);
      return;
    }

    if (explorerRegion && explorerRepId) {
      const rep = state.users.find((u) => u.id === explorerRepId);
      bc.innerHTML = `<button type="button" id="bcRoot" class="text-dio-600 hover:underline">Bölgeler</button><span class="text-slate-400">/</span><button type="button" id="bcRegion" class="text-dio-600 hover:underline">${escapeHtml(displayRegion(explorerRegion))}</button><span class="text-slate-400">/</span><span>${escapeHtml(rep ? rep.fullName : 'Satışçı')}</span>`;
      document.getElementById('bcRoot').addEventListener('click', () => { explorerRegion = null; explorerRepId = null; renderAdminDashboard(); });
      document.getElementById('bcRegion').addEventListener('click', () => { explorerRepId = null; renderAdminDashboard(); });
      const list = state.records.filter((r) => r.region === explorerRegion && r.repId === explorerRepId);
      hint.textContent = `${list.length} dosya`;
      renderAdminRecordsContainer(content, list);
      return;
    }

    if (explorerRegion) {
      bc.innerHTML = `<button type="button" id="bcRoot" class="text-dio-600 hover:underline">Bölgeler</button><span class="text-slate-400">/</span><span>${escapeHtml(displayRegion(explorerRegion))}</span>`;
      document.getElementById('bcRoot').addEventListener('click', () => { explorerRegion = null; renderAdminDashboard(); });
      const reps = state.users.filter((u) => u.role === 'sales' && u.region === explorerRegion);
      hint.textContent = `${reps.length} satışçı`;
      content.innerHTML = reps.length === 0
        ? '<div class="py-10 text-center text-sm text-slate-400">Bu bölgede henüz satışçı yok.</div>'
        : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">` + reps.map((u) => {
            const recs = state.records.filter((r) => r.region === explorerRegion && r.repId === u.id);
            return `
              <button type="button" data-open-rep="${u.id}" class="folder-card text-left p-4 rounded-2xl border border-slate-200 bg-white flex items-start gap-3.5">
                <div class="w-12 h-12 rounded-xl bg-dio-50 text-dio-600 flex items-center justify-center shrink-0">📁</div>
                <div class="min-w-0 flex-1">
                  <div class="text-sm font-bold text-slate-900 truncate">${escapeHtml(u.fullName)}</div>
                  <div class="text-[11px] text-slate-400">@${escapeHtml(u.username)}</div>
                  <div class="flex items-center gap-2 mt-2">
                    <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-50 text-emerald-700">${recs.filter((r) => r.type === 'TESLIM').length} Teslim</span>
                    <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-50 text-amber-700">${recs.filter((r) => r.type === 'IADE').length} İade</span>
                  </div>
                </div>
              </button>`;
          }).join('') + `</div>`;
      content.querySelectorAll('[data-open-rep]').forEach((btn) => {
        btn.addEventListener('click', () => { explorerRepId = btn.dataset.openRep; renderAdminDashboard(); });
      });
      return;
    }

    bc.innerHTML = `<span class="text-slate-900">📁 DIO İrsaliye Takip / Bölgeler</span>`;
    hint.textContent = `${state.regions.length} bölge klasörü`;
    content.innerHTML = `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">` +
      state.regions.map((reg) => {
        const repCount = state.users.filter((u) => u.role === 'sales' && u.region === reg).length;
        const recs = state.records.filter((r) => r.region === reg);
        return `
          <button type="button" data-open-region="${escapeHtml(reg)}" class="folder-card text-left p-4 rounded-2xl border border-slate-200 bg-white flex items-start gap-3.5">
            <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-500 flex items-center justify-center shrink-0">📁</div>
            <div class="min-w-0 flex-1">
              <div class="text-sm font-extrabold text-slate-900 truncate">${escapeHtml(displayRegion(reg))}</div>
              <div class="text-[11px] text-slate-500">${repCount} satışçı • ${recs.length} belge</div>
              <div class="flex items-center gap-2 mt-2">
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-50 text-emerald-700">${recs.filter((r) => r.type === 'TESLIM').length} Teslim</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-50 text-amber-700">${recs.filter((r) => r.type === 'IADE').length} İade</span>
              </div>
            </div>
          </button>`;
      }).join('') + `</div>`;
    content.querySelectorAll('[data-open-region]').forEach((btn) => {
      btn.addEventListener('click', () => { explorerRegion = btn.dataset.openRegion; renderAdminDashboard(); });
    });
  }

  function clearAdminFilters() {
    document.getElementById('adminSearch').value = '';
    document.getElementById('adminFilterRegion').value = 'all';
    populateAdminRepFilter();
    document.getElementById('adminFilterRep').value = 'all';
    document.getElementById('adminFilterDate').value = '';
    document.getElementById('adminFilterType').value = 'all';
    renderAdminDashboard();
  }

  function renderAdminManage() {
    const regList = document.getElementById('regionsList');
    regList.innerHTML = state.regions.map((reg) => {
      const count = state.users.filter((u) => u.region === reg).length;
      return `
        <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-50 border border-slate-100">
          <div class="text-xs font-bold text-slate-800 truncate">📁 ${escapeHtml(displayRegion(reg))} <span class="font-normal text-slate-400">(${count})</span></div>
          <div class="flex items-center gap-2 shrink-0">
            <button type="button" data-ren-region="${escapeHtml(reg)}" class="text-[11px] font-bold text-dio-600 hover:underline">Düzenle</button>
            <button type="button" data-del-region="${escapeHtml(reg)}" class="text-[11px] font-bold text-rose-600 hover:underline">Sil</button>
          </div>
        </div>`;
    }).join('');

    regList.querySelectorAll('[data-ren-region]').forEach((btn) => {
      btn.addEventListener('click', async () => {
        const oldName = btn.dataset.renRegion;
        const newName = prompt('Yeni bölge adı:', oldName);
        if (!newName || newName.trim() === '' || newName.trim() === oldName) return;
        const { error } = await sb.from('regions').update({ name: newName.trim() }).eq('name', oldName);
        if (error) { showToast('Bölge adı güncellenemedi: ' + error.message, 'error'); return; }
        await refreshServerData();
        showToast('Bölge adı güncellendi.');
      });
    });

    regList.querySelectorAll('[data-del-region]').forEach((btn) => {
      btn.addEventListener('click', () => {
        const reg = btn.dataset.delRegion;
        openConfirm(`"${reg}" bölgesini silmek istiyor musunuz?`, async () => {
          const { error } = await sb.from('regions').delete().eq('name', reg);
          if (error) { showToast('Bölge silinemedi: ' + error.message, 'error'); return; }
          state.regions = state.regions.filter((r) => r !== reg);
          populateRegionSelects();
          renderAdminManage();
          showToast('Bölge silindi.', 'info');
        });
      });
    });

    const tbody = document.getElementById('usersTableBody');
    tbody.innerHTML = state.users.map((u) => `
      <tr class="hover:bg-slate-50">
        <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(u.fullName)}</td>
        <td class="px-4 py-3 text-slate-600 font-mono text-xs">${escapeHtml(u.username)}</td>
        <td class="px-4 py-3"><span class="px-2 py-0.5 rounded text-[11px] font-bold ${u.role === 'admin' ? 'bg-dio-50 text-dio-700' : 'bg-slate-100 text-slate-700'}">${u.role === 'admin' ? 'Admin' : 'Satışçı'}</span></td>
        <td class="px-4 py-3 text-slate-600">${escapeHtml(displayRegion(u.region))}</td>
        <td class="px-4 py-3 text-right">
          ${u.id === currentUser.id
            ? '<span class="text-[11px] text-slate-400">Aktif Oturum</span>'
            : `<button type="button" data-del-profile="${u.id}" class="text-[11px] font-bold text-rose-600 hover:underline">Profili Sil</button>`}
        </td>
      </tr>`).join('');

    tbody.querySelectorAll('[data-del-profile]').forEach((btn) => {
      btn.addEventListener('click', () => {
        const uid = btn.dataset.delProfile;
        openConfirm('Bu kullanıcı profilini sistemden kaldırmak istediğinize emin misiniz?', async () => {
          const { error } = await sb.from('profiles').delete().eq('id', uid);
          if (error) { showToast('Profil silinemedi: ' + error.message, 'error'); return; }
          await refreshServerData();
          showToast('Kullanıcı profili kaldırıldı.', 'info');
        });
      });
    });
  }

  function exportCsv() {
    const header = ['Tarih', 'Saat', 'Tip', 'Bölge', 'Satışçı', 'Klinik', 'İrsaliye No', 'Teslim Alan', 'Açıklama', 'Dosya Adı'];
    const source = (currentUser && currentUser.role === 'admin' && lastAdminFilteredRecords.length > 0) ? lastAdminFilteredRecords : state.records;
    const rows = source.map((r) => [r.date, r.time, r.type, r.region, r.repName, r.clinic, r.waybillNo, r.receiver, r.notes, r.fileName].map((v) => `"${String(v || '').replace(/"/g, '""')}"`).join(','));
    const csv = '\uFEFF' + [header.join(','), ...rows].join('\n');
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `DIO_Irsaliye_Rapor_${nowDate()}.csv`;
    a.click();
    showToast('Excel (CSV) raporu indirildi.');
  }

  // ==================== PHOTO & CAMERA ====================
  function compressImageFile(file, callback) {
    const reader = new FileReader();
    reader.onload = (ev) => {
      const img = new Image();
      img.onload = () => {
        const maxDim = 1800;
        let w = img.width, h = img.height;
        if (w > maxDim || h > maxDim) {
          if (w > h) { h = Math.round(h * maxDim / w); w = maxDim; }
          else { w = Math.round(w * maxDim / h); h = maxDim; }
        }
        const canvas = document.createElement('canvas');
        canvas.width = w; canvas.height = h;
        canvas.getContext('2d').drawImage(img, 0, 0, w, h);
        callback(canvas.toDataURL('image/jpeg', 0.85));
      };
      img.src = ev.target.result;
    };
    reader.readAsDataURL(file);
  }

  function bindPhotoInput(id, isReturn) {
    document.getElementById(id).addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      compressImageFile(file, (dataUrl) => {
        if (isReturn) {
          retPhotoData = dataUrl;
          document.getElementById('retPhotoPreview').src = dataUrl;
          document.getElementById('retPhotoPreviewWrap').classList.remove('hidden');
        } else {
          delPhotoData = dataUrl;
          document.getElementById('delPhotoPreview').src = dataUrl;
          document.getElementById('delPhotoPreviewWrap').classList.remove('hidden');
        }
      });
    });
  }
  bindPhotoInput('delCameraInput', false);
  bindPhotoInput('delGalleryInput', false);
  bindPhotoInput('retCameraInput', true);
  bindPhotoInput('retGalleryInput', true);

  let cameraStream = null, cameraIsReturn = false, cameraFacing = 'environment';
  function stopCameraStream() {
    if (cameraStream) { cameraStream.getTracks().forEach((t) => t.stop()); cameraStream = null; }
    const vid = document.getElementById('cameraVideo');
    if (vid) vid.srcObject = null;
  }
  async function startCameraStream() {
    stopCameraStream();
    const vid = document.getElementById('cameraVideo');
    const errBox = document.getElementById('cameraErrorBox');
    vid.classList.remove('hidden'); errBox.classList.add('hidden');
    try {
      cameraStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: cameraFacing } }, audio: false });
      vid.srcObject = cameraStream;
    } catch (err) {
      vid.classList.add('hidden'); errBox.classList.remove('hidden');
    }
  }
  function openLiveCamera(isReturn) {
    cameraIsReturn = isReturn;
    document.getElementById('cameraModal').classList.remove('hidden');
    startCameraStream();
  }
  function closeLiveCamera() {
    stopCameraStream();
    document.getElementById('cameraModal').classList.add('hidden');
  }

  // ==================== EVENT LISTENERS ====================
  document.getElementById('loginForm').addEventListener('submit', handleLogin);
  document.getElementById('toggleLoginPwd').addEventListener('click', (e) => {
    const inp = document.getElementById('loginPassword');
    inp.type = inp.type === 'password' ? 'text' : 'password';
    e.target.textContent = inp.type === 'password' ? 'Göster' : 'Gizle';
  });
  document.getElementById('logoutBtn').addEventListener('click', async () => {
    await sb.auth.signOut();
    currentUser = null;
    document.getElementById('appShell').classList.add('hidden');
    document.getElementById('loginView').classList.remove('hidden');
    document.getElementById('loginPassword').value = '';
  });

  document.querySelectorAll('.lang-btn').forEach((btn) => {
    btn.addEventListener('click', () => applyLang(btn.dataset.langBtn));
  });

  document.querySelectorAll('[data-sales-tab]').forEach((b) => b.addEventListener('click', () => switchSalesTab(b.dataset.salesTab)));
  document.querySelectorAll('[data-jump-sales]').forEach((b) => b.addEventListener('click', () => switchSalesTab(b.dataset.jumpSales)));
  document.querySelectorAll('[data-admin-tab]').forEach((b) => b.addEventListener('click', () => switchAdminTab(b.dataset.adminTab)));

  document.getElementById('delCameraBtn').addEventListener('click', () => openLiveCamera(false));
  document.getElementById('retCameraBtn').addEventListener('click', () => openLiveCamera(true));
  document.getElementById('cameraCloseBtn').addEventListener('click', closeLiveCamera);
  document.getElementById('cameraSwitchBtn').addEventListener('click', () => {
    cameraFacing = cameraFacing === 'environment' ? 'user' : 'environment';
    startCameraStream();
  });
  document.getElementById('cameraFallbackFileBtn').addEventListener('click', () => {
    closeLiveCamera();
    document.getElementById(cameraIsReturn ? 'retCameraInput' : 'delCameraInput').click();
  });
  document.getElementById('cameraCaptureBtn').addEventListener('click', () => {
    const vid = document.getElementById('cameraVideo');
    if (!cameraStream || !vid.videoWidth) return;
    const canvas = document.createElement('canvas');
    canvas.width = vid.videoWidth; canvas.height = vid.videoHeight;
    canvas.getContext('2d').drawImage(vid, 0, 0);
    const dataUrl = canvas.toDataURL('image/jpeg', 0.85);
    if (cameraIsReturn) {
      retPhotoData = dataUrl;
      document.getElementById('retPhotoPreview').src = dataUrl;
      document.getElementById('retPhotoPreviewWrap').classList.remove('hidden');
    } else {
      delPhotoData = dataUrl;
      document.getElementById('delPhotoPreview').src = dataUrl;
      document.getElementById('delPhotoPreviewWrap').classList.remove('hidden');
    }
    closeLiveCamera();
    showToast('Fotoğraf çekildi!');
  });

  // Fotoğraf temizlerken file input değerini sıfırla (Aynı dosya tekrar seçilebilsin)
  document.getElementById('delClearPhoto').addEventListener('click', () => {
    delPhotoData = '';
    document.getElementById('delCameraInput').value = '';
    document.getElementById('delGalleryInput').value = '';
    document.getElementById('delPhotoPreviewWrap').classList.add('hidden');
  });
  document.getElementById('retClearPhoto').addEventListener('click', () => {
    retPhotoData = '';
    document.getElementById('retCameraInput').value = '';
    document.getElementById('retGalleryInput').value = '';
    document.getElementById('retPhotoPreviewWrap').classList.add('hidden');
  });

  // TESLİMAT KAYDET (Rollback Korumalı)
  document.getElementById('deliveryForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    if (isSubmitting) return;
    if (!delPhotoData) { showToast('Lütfen irsaliye fotoğrafı ekleyin.', 'error'); return; }
    const clinic = toTrUpper(document.getElementById('delClinic').value.trim());
    const waybillNo = toTrUpper(document.getElementById('delWaybill').value.trim());
    const receiver = toTrUpper(document.getElementById('delReceiver').value.trim());
    const notes = toTrUpper(document.getElementById('delNotes').value.trim());
    const date = nowDate(), time = nowTime();
    const fileName = `${slugify(waybillNo)}_${slugify(clinic)}_TESLIM_${date}.jpg`;

    isSubmitting = true;
    const btn = e.target.querySelector('button[type="submit"]');
    const origTxt = btn.textContent;
    btn.disabled = true; btn.textContent = 'Kaydediliyor...';
    let uploadedPath = '';

    try {
      uploadedPath = await uploadWaybillPhoto(delPhotoData, fileName, currentUser.region);
      const { error } = await sb.from('waybills').insert([{
        type: 'TESLIM', region: currentUser.region, rep_id: currentUser.id, rep_name: currentUser.fullName,
        clinic_name: clinic, waybill_no: waybillNo, receiver_name: receiver, notes,
        delivery_date: date, delivery_time: time, file_name: fileName, photo_path: uploadedPath
      }]);
      if (error) throw error;

      e.target.reset();
      delPhotoData = '';
      document.getElementById('delCameraInput').value = '';
      document.getElementById('delGalleryInput').value = '';
      document.getElementById('delPhotoPreviewWrap').classList.add('hidden');
      showToast('Teslimat kaydedildi!');
      await refreshServerData();
      switchSalesTab('history');
    } catch (err) {
      if (uploadedPath) await sb.storage.from('waybill-photos').remove([uploadedPath]).catch(() => {});
      showToast('Hata: ' + (err.message || err), 'error');
    } finally {
      isSubmitting = false; btn.disabled = false; btn.textContent = origTxt;
    }
  });

  // İADE KAYDET (Rollback Korumalı)
  document.getElementById('returnForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    if (isSubmitting) return;
    if (!retPhotoData) { showToast('Lütfen iade fotoğrafı ekleyin.', 'error'); return; }
    const clinic = toTrUpper(document.getElementById('retClinic').value.trim());
    const waybillNo = toTrUpper(document.getElementById('retWaybill').value.trim());
    const notes = toTrUpper(document.getElementById('retNotes').value.trim());
    const date = nowDate(), time = nowTime();
    const fileName = `${slugify(waybillNo)}_${slugify(clinic)}_IADE_${date}.jpg`;

    isSubmitting = true;
    const btn = e.target.querySelector('button[type="submit"]');
    const origTxt = btn.textContent;
    btn.disabled = true; btn.textContent = 'Kaydediliyor...';
    let uploadedPath = '';

    try {
      uploadedPath = await uploadWaybillPhoto(retPhotoData, fileName, currentUser.region);
      const { error } = await sb.from('waybills').insert([{
        type: 'IADE', region: currentUser.region, rep_id: currentUser.id, rep_name: currentUser.fullName,
        clinic_name: clinic, waybill_no: waybillNo, receiver_name: '', notes,
        delivery_date: date, delivery_time: time, file_name: fileName, photo_path: uploadedPath
      }]);
      if (error) throw error;

      e.target.reset();
      retPhotoData = '';
      document.getElementById('retCameraInput').value = '';
      document.getElementById('retGalleryInput').value = '';
      document.getElementById('retPhotoPreviewWrap').classList.add('hidden');
      showToast('İade kaydı oluşturuldu!');
      await refreshServerData();
      switchSalesTab('history');
    } catch (err) {
      if (uploadedPath) await sb.storage.from('waybill-photos').remove([uploadedPath]).catch(() => {});
      showToast('Hata: ' + (err.message || err), 'error');
    } finally {
      isSubmitting = false; btn.disabled = false; btn.textContent = origTxt;
    }
  });

  // ADMIN: ROL DEĞİŞİMİNDE BÖLGE ALANINI GİZLE
  document.getElementById('newUserRole').addEventListener('change', (e) => {
    const isAdmin = e.target.value === 'admin';
    document.getElementById('newUserRegionWrap').classList.toggle('hidden', isAdmin);
  });

  // ADMIN: YENİ KULLANICI OLUŞTUR (Admin Oturumu Düşmeden)
  document.getElementById('addUserForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const fullName = document.getElementById('newUserFullName').value.trim();
    const username = document.getElementById('newUserName').value.trim().toLowerCase();
    const role = document.getElementById('newUserRole').value;
    const region = role === 'admin' ? 'Tüm Bölgeler' : document.getElementById('newUserRegion').value;
    const password = document.getElementById('newUserPassword').value;
    const btn = document.getElementById('addUserSubmitBtn');
    const origTxt = btn.textContent;
    btn.disabled = true; btn.textContent = 'Oluşturuluyor...';

    try {
      const { data, error } = await sbAdminHelper.auth.signUp({
        email: toEmail(username),
        password,
        options: { data: { full_name: fullName, username, role, region } }
      });
      if (error) throw error;
      if (!data || !data.user) throw new Error('Kullanıcı oluşturulamadı.');

      const { error: profErr } = await sb.from('profiles').upsert([{
        id: data.user.id,
        username,
        full_name: fullName,
        role,
        region
      }]);
      if (profErr) throw profErr;

      e.target.reset();
      document.getElementById('newUserRegionWrap').classList.remove('hidden');
      showToast(`${fullName} (@${username}) başarıyla oluşturuldu!`);
      await refreshServerData();
    } catch (err) {
      showToast('Kullanıcı oluşturulamadı: ' + (err.message || err), 'error');
    } finally {
      btn.disabled = false; btn.textContent = origTxt;
    }
  });

  // BÖLGE EKLE
  document.getElementById('addRegionForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const name = document.getElementById('newRegionName').value.trim();
    if (!name) return;
    const { error } = await sb.from('regions').insert([{ name }]);
    if (error) { showToast('Bölge eklenemedi: ' + error.message, 'error'); return; }
    e.target.reset();
    await refreshServerData();
    showToast(`"${name}" bölgesi eklendi.`);
  });

  // FİLTRELER
  document.getElementById('salesHistSearch').addEventListener('input', renderSalesViews);
  document.querySelectorAll('.hist-view-btn').forEach((b) => {
    b.addEventListener('click', () => { state.histViewMode = b.dataset.histView; saveUiPrefs(); renderSalesViews(); });
  });
  document.querySelectorAll('.hist-filter-btn').forEach((b) => {
    b.addEventListener('click', () => {
      histFilter = b.dataset.histFilter;
      document.querySelectorAll('.hist-filter-btn').forEach((x) => {
        const active = x.dataset.histFilter === histFilter;
        x.classList.toggle('tab-pill-active', active);
        x.classList.toggle('bg-slate-100', !active);
        x.classList.toggle('text-slate-600', !active);
      });
      renderSalesViews();
    });
  });

  document.getElementById('adminSearch').addEventListener('input', renderAdminDashboard);
  document.getElementById('adminFilterRegion').addEventListener('change', () => { populateAdminRepFilter(); renderAdminDashboard(); });
  document.getElementById('adminFilterRep').addEventListener('change', renderAdminDashboard);
  document.getElementById('adminFilterDate').addEventListener('change', renderAdminDashboard);
  document.getElementById('adminFilterType').addEventListener('change', renderAdminDashboard);
  document.getElementById('adminClearFilters').addEventListener('click', clearAdminFilters);
  document.getElementById('exportCsvBtn').addEventListener('click', exportCsv);
  document.querySelectorAll('.admin-view-btn').forEach((b) => {
    b.addEventListener('click', () => { state.adminViewMode = b.dataset.adminView; saveUiPrefs(); renderAdminDashboard(); });
  });

  // KAYIT DÜZENLE
  document.getElementById('editRecCancel').addEventListener('click', () => document.getElementById('editRecModal').classList.add('hidden'));
  document.getElementById('editRecForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const upd = {
      clinic_name: toTrUpper(document.getElementById('editRecClinic').value.trim()),
      waybill_no: toTrUpper(document.getElementById('editRecWaybill').value.trim()),
      receiver_name: toTrUpper(document.getElementById('editRecReceiver').value.trim()),
      notes: toTrUpper(document.getElementById('editRecNotes').value.trim())
    };
    const { error } = await sb.from('waybills').update(upd).eq('id', editingRecordId);
    if (error) { showToast('Güncellenemedi: ' + error.message, 'error'); return; }
    document.getElementById('editRecModal').classList.add('hidden');
    await refreshServerData();
    showToast('Kayıt güncellendi!');
  });

  // ŞİFRE DEĞİŞTİR
  document.getElementById('openPwdModalBtn').addEventListener('click', () => {
    document.getElementById('pwdModalTitle').textContent = 'Şifremi Değiştir';
    document.getElementById('pwdModalSub').textContent = `${currentUser.fullName} hesabınız için yeni şifre belirleyin.`;
    document.getElementById('pwdNewInput').value = '';
    document.getElementById('pwdModal').classList.remove('hidden');
  });
  document.getElementById('pwdModalCancel').addEventListener('click', () => document.getElementById('pwdModal').classList.add('hidden'));
  document.getElementById('pwdModalForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const { error } = await sb.auth.updateUser({ password: document.getElementById('pwdNewInput').value });
    if (error) { showToast('Şifre güncellenemedi: ' + error.message, 'error'); return; }
    document.getElementById('pwdModal').classList.add('hidden');
    showToast('Şifreniz güncellendi!');
  });

  // CONFIRM / LIGHTBOX / BACK
  document.getElementById('confirmCancelBtn').addEventListener('click', () => {
    pendingConfirmAction = null;
    document.getElementById('confirmModal').classList.add('hidden');
  });
  document.getElementById('confirmOkBtn').addEventListener('click', () => {
    document.getElementById('confirmModal').classList.add('hidden');
    if (typeof pendingConfirmAction === 'function') pendingConfirmAction();
    pendingConfirmAction = null;
  });
  document.getElementById('lightboxClose').addEventListener('click', () => document.getElementById('lightbox').classList.add('hidden'));
  document.getElementById('lightbox').addEventListener('click', (e) => { if (e.target.id === 'lightbox') document.getElementById('lightbox').classList.add('hidden'); });
  document.getElementById('salesBackBtn').addEventListener('click', handleBackNavigation);
  document.getElementById('adminBackBtn').addEventListener('click', handleBackNavigation);

  document.getElementById('toggleRangeBtn').addEventListener('click', () => {
    serverDataRange = serverDataRange === '30d' ? 'all' : '30d';
    applyLang(state.lang);
    refreshServerData();
  });

  // THEME
  function applyTheme(mode) {
    const systemDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
    const isDark = mode === 'dark' || (mode === 'auto' && systemDark);
    document.documentElement.classList.toggle('dark', isDark);
    document.querySelectorAll('.theme-toggle-btn').forEach((b) => { b.textContent = isDark ? '☀️' : '🌙'; });
  }
  applyTheme(state.theme);
  document.querySelectorAll('.theme-toggle-btn').forEach((btn) => {
    btn.addEventListener('click', () => {
      state.theme = document.documentElement.classList.contains('dark') ? 'light' : 'dark';
      saveUiPrefs();
      applyTheme(state.theme);
    });
  });

  // AUTO UPPERCASE
  ['delClinic', 'delWaybill', 'delReceiver', 'delNotes', 'retClinic', 'retWaybill', 'retNotes', 'editRecClinic', 'editRecWaybill', 'editRecReceiver', 'editRecNotes'].forEach((id) => {
    const el = document.getElementById(id);
    if (!el) return;
    el.addEventListener('input', () => {
      const s = el.selectionStart, e2 = el.selectionEnd;
      const up = toTrUpper(el.value);
      if (el.value !== up) { el.value = up; try { el.setSelectionRange(s, e2); } catch (er) {} }
    });
  });

  // INIT
  applyLang(state.lang);
  loadPublicRegions();
  (async function restoreSession() {
    const { data: { session } } = await sb.auth.getSession();
    if (session && session.user) {
      const { data: profile } = await sb.from('profiles').select('*').eq('id', session.user.id).single();
      if (profile) {
        currentUser = {
          id: profile.id,
          username: profile.username || session.user.email,
          fullName: profile.full_name || '',
          role: profile.role || 'sales',
          region: profile.region || 'Genel'
        };
        enterApp();
        await refreshServerData();
      }
    }
  })();
})();
</script>
</body>
</html>
