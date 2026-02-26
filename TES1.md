<!doctype html>
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sistem Manajemen BBM Solar</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Plus Jakarta Sans', sans-serif; }
    .gradient-bg { background: linear-gradient(135deg, #1e3a5f 0%, #0f2644 50%, #0a1929 100%); }
    .card-glass { background: rgba(255,255,255,0.95); backdrop-filter: blur(10px); }
    .btn-primary { background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%); }
    .btn-primary:hover { background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%); }
    .stat-card { background: linear-gradient(135deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.05) 100%); border: 1px solid rgba(255,255,255,0.1); }
    .table-row:hover { background: rgba(245, 158, 11, 0.08); }
    .input-field { transition: all 0.2s ease; }
    .input-field:focus { box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.2); }
    .fade-in { animation: fadeIn 0.3s ease-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }
    .toast { animation: slideIn 0.3s ease-out; }
    @keyframes slideIn { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
  </style>
  <style>body { box-sizing: border-box; }</style>
 </head>
 <body class="h-full overflow-auto">
  <div id="app" class="min-h-full"><!-- Login Screen -->
   <div id="login-screen" class="min-h-full gradient-bg flex items-center justify-center p-4">
    <div class="card-glass rounded-2xl shadow-2xl p-8 w-full max-w-md fade-in">
     <div class="text-center mb-8">
      <div class="w-20 h-20 mx-auto mb-4 bg-gradient-to-br from-amber-400 to-amber-600 rounded-2xl flex items-center justify-center shadow-lg">
       <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
       </svg>
      </div>
      <h1 id="login-title" class="text-2xl font-bold text-slate-800">Sistem Manajemen BBM Solar</h1>
      <p id="login-company" class="text-slate-500 mt-1">PT. SEMESTA ALAM KENCANA</p>
     </div>
     <div class="bg-amber-50 border border-amber-200 rounded-lg p-3 mb-6">
      <p class="text-amber-800 text-sm text-center">🔐 <strong>Login</strong><br>
        Username: <code class="bg-amber-100 px-1 rounded">admin</code> | Password: <code class="bg-amber-100 px-1 rounded">admin123</code></p>
     </div>
     <form id="login-form" class="space-y-4">
      <div><label class="block text-sm font-medium text-slate-700 mb-1">Username</label> <input type="text" id="username" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Masukkan username" required>
      </div>
      <div><label class="block text-sm font-medium text-slate-700 mb-1">Password</label> <input type="password" id="password" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Masukkan password" required>
      </div>
      <div id="login-error" class="hidden text-red-600 text-sm text-center bg-red-50 p-2 rounded-lg"></div><button type="submit" class="btn-primary w-full py-3 text-white font-semibold rounded-xl shadow-lg hover:shadow-xl transition-all"> Masuk </button>
     </form>
    </div>
   </div><!-- Main Dashboard -->
   <div id="dashboard-screen" class="hidden min-h-full gradient-bg"><!-- Header -->
    <header class="bg-slate-900/50 backdrop-blur-sm border-b border-white/10 sticky top-0 z-50">
     <div class="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between">
      <div class="flex items-center gap-3">
       <div class="w-10 h-10 bg-gradient-to-br from-amber-400 to-amber-600 rounded-xl flex items-center justify-center">
        <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
        </svg>
       </div>
       <div>
        <h1 id="header-title" class="text-white font-bold text-lg">Sistem Manajemen BBM Solar</h1>
        <p id="header-company" class="text-slate-400 text-sm">PT. SEMESTA ALAM KENCANA</p>
       </div>
      </div>
      <div class="flex items-center gap-4"><span class="text-slate-300 text-sm hidden sm:block">👤 Admin</span> <button id="logout-btn" class="bg-red-500/20 text-red-400 px-4 py-2 rounded-lg text-sm font-medium hover:bg-red-500/30 transition-all"> Keluar </button>
      </div>
     </div>
    </header><!-- Navigation Tabs -->
    <nav class="max-w-7xl mx-auto px-4 py-4">
     <div class="flex flex-wrap gap-2"><button data-tab="input" class="tab-btn active bg-amber-500 text-white px-4 py-2 rounded-lg font-medium transition-all"> ➕ Input Data </button> <button data-tab="records" class="tab-btn bg-white/10 text-white px-4 py-2 rounded-lg font-medium hover:bg-white/20 transition-all"> 📋 Data Pengisian </button> <button data-tab="driver-report" class="tab-btn bg-white/10 text-white px-4 py-2 rounded-lg font-medium hover:bg-white/20 transition-all"> 👨‍✈️ Per Supir </button> <button data-tab="download" class="tab-btn bg-white/10 text-white px-4 py-2 rounded-lg font-medium hover:bg-white/20 transition-all"> 📥 Download Laporan </button>
     </div>
    </nav><!-- Stats Cards -->
    <div class="max-w-7xl mx-auto px-4 pb-4">
     <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
      <div class="stat-card rounded-xl p-4">
       <div class="text-amber-400 text-2xl mb-1">
        ⛽
       </div>
       <div id="stat-total-fuel" class="text-white text-2xl font-bold">
        0 L
       </div>
       <div class="text-slate-400 text-sm">
        Total BBM
       </div>
      </div>
      <div class="stat-card rounded-xl p-4">
       <div class="text-green-400 text-2xl mb-1">
        💰
       </div>
       <div id="stat-total-cost" class="text-white text-2xl font-bold">
        Rp 0
       </div>
       <div class="text-slate-400 text-sm">
        Total Biaya
       </div>
      </div>
      <div class="stat-card rounded-xl p-4">
       <div class="text-blue-400 text-2xl mb-1">
        📝
       </div>
       <div id="stat-total-records" class="text-white text-2xl font-bold">
        0
       </div>
       <div class="text-slate-400 text-sm">
        Total Pengisian
       </div>
      </div>
      <div class="stat-card rounded-xl p-4">
       <div class="text-purple-400 text-2xl mb-1">
        👥
       </div>
       <div id="stat-total-drivers" class="text-white text-2xl font-bold">
        0
       </div>
       <div class="text-slate-400 text-sm">
        Jumlah Supir
       </div>
      </div>
     </div>
    </div><!-- Content Area -->
    <main class="max-w-7xl mx-auto px-4 pb-8"><!-- Input Form Tab -->
     <div id="tab-input" class="tab-content card-glass rounded-2xl p-6 shadow-xl fade-in">
      <h2 class="text-xl font-bold text-slate-800 mb-6 flex items-center gap-2"><span class="w-8 h-8 bg-amber-100 rounded-lg flex items-center justify-center text-amber-600">➕</span> Input Pengisian BBM</h2>
      <form id="fuel-form" class="grid md:grid-cols-2 gap-4">
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Nama Supir *</label> <input type="text" id="driver-name" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Contoh: Budi Santoso" required>
       </div>
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Nomor Kendaraan *</label> <input type="text" id="vehicle-number" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Contoh: B 1234 ABC" required>
       </div>
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Jumlah BBM (Liter) *</label> <input type="number" id="fuel-amount" step="0.1" min="0" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Contoh: 50" required>
       </div>
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Harga per Liter (Rp) *</label> <input type="number" id="fuel-price" min="0" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Contoh: 6800" required>
       </div>
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Odometer (KM)</label> <input type="number" id="odometer" min="0" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Contoh: 125000">
       </div>
       <div><label class="block text-sm font-medium text-slate-700 mb-1">Tanggal *</label> <input type="date" id="fuel-date" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" required>
       </div>
       <div class="md:col-span-2"><label class="block text-sm font-medium text-slate-700 mb-1">Catatan</label> <textarea id="notes" rows="2" class="input-field w-full px-4 py-3 border border-slate-300 rounded-xl focus:outline-none focus:border-amber-500" placeholder="Catatan tambahan (opsional)"></textarea>
       </div>
       <div class="md:col-span-2">
        <div id="total-preview" class="bg-amber-50 border border-amber-200 rounded-xl p-4 mb-4">
         <div class="flex justify-between items-center"><span class="text-amber-800 font-medium">Total Biaya:</span> <span id="preview-total" class="text-amber-900 font-bold text-xl">Rp 0</span>
         </div>
        </div><button type="submit" id="submit-btn" class="btn-primary w-full py-3 text-white font-semibold rounded-xl shadow-lg hover:shadow-xl transition-all flex items-center justify-center gap-2"> <span>💾</span> Simpan Data </button>
       </div>
      </form>
      <div id="limit-warning" class="hidden mt-4 bg-red-50 border border-red-200 text-red-700 p-4 rounded-xl text-center">
       ⚠️ Batas maksimum 999 data tercapai. Hapus beberapa data untuk menambah yang baru.
      </div>
     </div><!-- Records Tab -->
     <div id="tab-records" class="tab-content hidden card-glass rounded-2xl p-6 shadow-xl fade-in">
      <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6">
       <h2 class="text-xl font-bold text-slate-800 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 rounded-lg flex items-center justify-center text-blue-600">📋</span> Data Pengisian BBM</h2>
       <div class="flex gap-2"><input type="text" id="search-records" placeholder="🔍 Cari..." class="px-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-amber-500 text-sm">
       </div>
      </div>
      <div class="overflow-x-auto">
       <table class="w-full text-sm">
        <thead>
         <tr class="bg-slate-100">
          <th class="px-4 py-3 text-left font-semibold text-slate-700 rounded-tl-lg">Tanggal</th>
          <th class="px-4 py-3 text-left font-semibold text-slate-700">Supir</th>
          <th class="px-4 py-3 text-left font-semibold text-slate-700">Kendaraan</th>
          <th class="px-4 py-3 text-right font-semibold text-slate-700">Liter</th>
          <th class="px-4 py-3 text-right font-semibold text-slate-700">Total</th>
          <th class="px-4 py-3 text-center font-semibold text-slate-700 rounded-tr-lg">Aksi</th>
         </tr>
        </thead>
        <tbody id="records-table-body">
         <tr>
          <td colspan="6" class="px-4 py-8 text-center text-slate-500">Belum ada data pengisian</td>
         </tr>
        </tbody>
       </table>
      </div>
     </div><!-- Driver Report Tab -->
     <div id="tab-driver-report" class="tab-content hidden card-glass rounded-2xl p-6 shadow-xl fade-in">
      <h2 class="text-xl font-bold text-slate-800 mb-6 flex items-center gap-2"><span class="w-8 h-8 bg-purple-100 rounded-lg flex items-center justify-center text-purple-600">👨‍✈️</span> Laporan Per Supir</h2>
      <div id="driver-report-container" class="grid gap-4">
       <div class="text-center text-slate-500 py-8">
        Belum ada data untuk ditampilkan
       </div>
      </div>
     </div><!-- Download Tab -->
     <div id="tab-download" class="tab-content hidden card-glass rounded-2xl p-6 shadow-xl fade-in">
      <h2 class="text-xl font-bold text-slate-800 mb-6 flex items-center gap-2"><span class="w-8 h-8 bg-green-100 rounded-lg flex items-center justify-center text-green-600">📥</span> Download Laporan</h2>
      <div class="grid md:grid-cols-3 gap-6"><!-- Daily Report -->
       <div class="border border-slate-200 rounded-xl p-6 hover:border-amber-300 transition-all">
        <div class="text-center mb-4">
         <div class="w-16 h-16 mx-auto bg-blue-100 rounded-2xl flex items-center justify-center text-3xl mb-3">
          📅
         </div>
         <h3 class="font-bold text-slate-800 text-lg">Laporan Harian</h3>
         <p class="text-slate-500 text-sm">Download data per hari</p>
        </div>
        <div class="space-y-3"><input type="date" id="daily-date" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-amber-500"> <button onclick="downloadReport('daily')" class="btn-primary w-full py-2 text-white font-medium rounded-lg"> Download CSV </button>
        </div>
       </div><!-- Weekly Report -->
       <div class="border border-slate-200 rounded-xl p-6 hover:border-amber-300 transition-all">
        <div class="text-center mb-4">
         <div class="w-16 h-16 mx-auto bg-green-100 rounded-2xl flex items-center justify-center text-3xl mb-3">
          📆
         </div>
         <h3 class="font-bold text-slate-800 text-lg">Laporan Mingguan</h3>
         <p class="text-slate-500 text-sm">Download data 7 hari terakhir</p>
        </div>
        <div class="space-y-3"><input type="date" id="weekly-start" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-amber-500"> <button onclick="downloadReport('weekly')" class="btn-primary w-full py-2 text-white font-medium rounded-lg"> Download CSV </button>
        </div>
       </div><!-- Monthly Report -->
       <div class="border border-slate-200 rounded-xl p-6 hover:border-amber-300 transition-all">
        <div class="text-center mb-4">
         <div class="w-16 h-16 mx-auto bg-amber-100 rounded-2xl flex items-center justify-center text-3xl mb-3">
          🗓️
         </div>
         <h3 class="font-bold text-slate-800 text-lg">Laporan Bulanan</h3>
         <p class="text-slate-500 text-sm">Download data per bulan</p>
        </div>
        <div class="space-y-3"><input type="month" id="monthly-month" class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-amber-500"> <button onclick="downloadReport('monthly')" class="btn-primary w-full py-2 text-white font-medium rounded-lg"> Download CSV </button>
        </div>
       </div>
      </div><!-- All Data Download -->
      <div class="mt-6 border-t border-slate-200 pt-6">
       <div class="flex flex-col sm:flex-row items-center justify-between gap-4 bg-slate-50 rounded-xl p-4">
        <div>
         <h4 class="font-bold text-slate-800">Download Semua Data</h4>
         <p class="text-slate-500 text-sm">Export seluruh data pengisian BBM</p>
        </div><button onclick="downloadReport('all')" class="bg-slate-800 text-white px-6 py-2 rounded-lg font-medium hover:bg-slate-700 transition-all"> 📥 Download Semua </button>
       </div>
      </div>
     </div>
    </main>
   </div><!-- Toast Notification -->
   <div id="toast" class="fixed top-4 right-4 z-50 hidden">
    <div class="toast bg-white rounded-xl shadow-2xl p-4 flex items-center gap-3 border-l-4 border-green-500"><span id="toast-icon" class="text-2xl">✅</span>
     <div>
      <p id="toast-message" class="font-medium text-slate-800">Berhasil!</p>
     </div>
    </div>
   </div><!-- Delete Confirmation Modal -->
   <div id="delete-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black/50 p-4">
    <div class="bg-white rounded-2xl p-6 max-w-sm w-full shadow-2xl fade-in">
     <div class="text-center">
      <div class="w-16 h-16 mx-auto bg-red-100 rounded-full flex items-center justify-center text-3xl mb-4">
       ⚠️
      </div>
      <h3 class="text-xl font-bold text-slate-800 mb-2">Hapus Data?</h3>
      <p class="text-slate-500 mb-6">Data yang dihapus tidak dapat dikembalikan.</p>
      <div class="flex gap-3"><button id="cancel-delete" class="flex-1 py-2 border border-slate-300 rounded-lg font-medium text-slate-700 hover:bg-slate-50 transition-all"> Batal </button> <button id="confirm-delete" class="flex-1 py-2 bg-red-500 text-white rounded-lg font-medium hover:bg-red-600 transition-all"> Hapus </button>
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    // Application State
    let fuelRecords = [];
    let deleteTargetId = null;
    let isLoggedIn = false;

    // Default Configuration
    const defaultConfig = {
      app_title: 'Sistem Manajemen BBM Solar',
      company_name: 'PT. SEMESTA ALAM KENCANA',
      primary_color: '#1e3a5f',
      secondary_color: '#f59e0b',
      text_color: '#1e293b',
      surface_color: '#ffffff',
      accent_color: '#0f2644'
    };

    // Data Handler for SDK
    const dataHandler = {
      onDataChanged(data) {
        fuelRecords = data;
        updateStats();
        renderRecordsTable();
        renderDriverReport();
        checkLimit();
      }
    };

    // Initialize SDKs
    async function initApp() {
      // Initialize Element SDK
      if (window.elementSdk) {
        window.elementSdk.init({
          defaultConfig,
          onConfigChange: async (config) => {
            applyConfig(config);
          },
          mapToCapabilities: (config) => ({
            recolorables: [
              {
                get: () => config.primary_color || defaultConfig.primary_color,
                set: (v) => window.elementSdk.setConfig({ primary_color: v })
              },
              {
                get: () => config.secondary_color || defaultConfig.secondary_color,
                set: (v) => window.elementSdk.setConfig({ secondary_color: v })
              },
              {
                get: () => config.text_color || defaultConfig.text_color,
                set: (v) => window.elementSdk.setConfig({ text_color: v })
              },
              {
                get: () => config.surface_color || defaultConfig.surface_color,
                set: (v) => window.elementSdk.setConfig({ surface_color: v })
              },
              {
                get: () => config.accent_color || defaultConfig.accent_color,
                set: (v) => window.elementSdk.setConfig({ accent_color: v })
              }
            ],
            borderables: [],
            fontEditable: undefined,
            fontSizeable: undefined
          }),
          mapToEditPanelValues: (config) => new Map([
            ['app_title', config.app_title || defaultConfig.app_title],
            ['company_name', config.company_name || defaultConfig.company_name]
          ])
        });
      }

      // Initialize Data SDK
      if (window.dataSdk) {
        const result = await window.dataSdk.init(dataHandler);
        if (!result.isOk) {
          console.error('Failed to initialize Data SDK');
        }
      }

      // Set today's date as default
      document.getElementById('fuel-date').value = new Date().toISOString().split('T')[0];
      document.getElementById('daily-date').value = new Date().toISOString().split('T')[0];
      document.getElementById('weekly-start').value = new Date().toISOString().split('T')[0];
      document.getElementById('monthly-month').value = new Date().toISOString().slice(0, 7);

      setupEventListeners();
    }

    // Apply configuration to UI
    function applyConfig(config) {
      const title = config.app_title || defaultConfig.app_title;
      const company = config.company_name || defaultConfig.company_name;

      document.getElementById('login-title').textContent = title;
      document.getElementById('login-company').textContent = company;
      document.getElementById('header-title').textContent = title;
      document.getElementById('header-company').textContent = company;
    }

    // Setup Event Listeners
    function setupEventListeners() {
      // Login Form
      document.getElementById('login-form').addEventListener('submit', handleLogin);

      // Logout Button
      document.getElementById('logout-btn').addEventListener('click', handleLogout);

      // Fuel Form
      document.getElementById('fuel-form').addEventListener('submit', handleFuelSubmit);

      // Calculate total preview
      document.getElementById('fuel-amount').addEventListener('input', updateTotalPreview);
      document.getElementById('fuel-price').addEventListener('input', updateTotalPreview);

      // Tab Navigation
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      // Search
      document.getElementById('search-records').addEventListener('input', (e) => {
        renderRecordsTable(e.target.value);
      });

      // Delete Modal
      document.getElementById('cancel-delete').addEventListener('click', closeDeleteModal);
      document.getElementById('confirm-delete').addEventListener('click', confirmDelete);
    }

    // Handle Login
    function handleLogin(e) {
      e.preventDefault();
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;
      const errorDiv = document.getElementById('login-error');

      // Demo credentials check
      if (username === 'admin' && password === 'admin123') {
        isLoggedIn = true;
        document.getElementById('login-screen').classList.add('hidden');
        document.getElementById('dashboard-screen').classList.remove('hidden');
        errorDiv.classList.add('hidden');
      } else {
        errorDiv.textContent = '❌ Username atau password salah!';
        errorDiv.classList.remove('hidden');
      }
      if (username === 'paul' && password === 'admin123') {
        isLoggedIn = true;
        document.getElementById('login-screen').classList.add('hidden');
        document.getElementById('dashboard-screen').classList.remove('hidden');
        errorDiv.classList.add('hidden');
      } else {
        errorDiv.textContent = '❌ Username atau password salah!';
        errorDiv.classList.remove('hidden');
      }
    }

    // Handle Logout
    function handleLogout() {
      isLoggedIn = false;
      document.getElementById('dashboard-screen').classList.add('hidden');
      document.getElementById('login-screen').classList.remove('hidden');
      document.getElementById('username').value = '';
      document.getElementById('password').value = '';
    }

    // Handle Fuel Form Submit
    async function handleFuelSubmit(e) {
      e.preventDefault();

      if (fuelRecords.length >= 999) {
        showToast('Batas maksimum 999 data tercapai!', 'error');
        return;
      }

      const submitBtn = document.getElementById('submit-btn');
      submitBtn.disabled = true;
      submitBtn.innerHTML = '<span class="animate-spin">⏳</span> Menyimpan...';

      const fuelAmount = parseFloat(document.getElementById('fuel-amount').value);
      const fuelPrice = parseFloat(document.getElementById('fuel-price').value);

      const newRecord = {
        id: Date.now().toString(),
        driver_name: document.getElementById('driver-name').value.trim(),
        vehicle_number: document.getElementById('vehicle-number').value.trim().toUpperCase(),
        fuel_amount: fuelAmount,
        fuel_price: fuelPrice,
        total_cost: fuelAmount * fuelPrice,
        odometer: parseInt(document.getElementById('odometer').value) || 0,
        date: document.getElementById('fuel-date').value,
        notes: document.getElementById('notes').value.trim()
      };

      const result = await window.dataSdk.create(newRecord);

      if (result.isOk) {
        showToast('Data berhasil disimpan!', 'success');
        e.target.reset();
        document.getElementById('fuel-date').value = new Date().toISOString().split('T')[0];
        document.getElementById('preview-total').textContent = 'Rp 0';
      } else {
        showToast('Gagal menyimpan data!', 'error');
      }

      submitBtn.disabled = false;
      submitBtn.innerHTML = '<span>💾</span> Simpan Data';
    }

    // Update Total Preview
    function updateTotalPreview() {
      const amount = parseFloat(document.getElementById('fuel-amount').value) || 0;
      const price = parseFloat(document.getElementById('fuel-price').value) || 0;
      const total = amount * price;
      document.getElementById('preview-total').textContent = formatCurrency(total);
    }

    // Switch Tab
    function switchTab(tabName) {
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.classList.remove('active', 'bg-amber-500');
        btn.classList.add('bg-white/10');
      });
      document.querySelector(`[data-tab="${tabName}"]`).classList.add('active', 'bg-amber-500');
      document.querySelector(`[data-tab="${tabName}"]`).classList.remove('bg-white/10');

      document.querySelectorAll('.tab-content').forEach(content => {
        content.classList.add('hidden');
      });
      document.getElementById(`tab-${tabName}`).classList.remove('hidden');
    }

    // Update Statistics
    function updateStats() {
      const totalFuel = fuelRecords.reduce((sum, r) => sum + r.fuel_amount, 0);
      const totalCost = fuelRecords.reduce((sum, r) => sum + r.total_cost, 0);
      const uniqueDrivers = new Set(fuelRecords.map(r => r.driver_name)).size;

      document.getElementById('stat-total-fuel').textContent = `${totalFuel.toLocaleString('id-ID')} L`;
      document.getElementById('stat-total-cost').textContent = formatCurrency(totalCost);
      document.getElementById('stat-total-records').textContent = fuelRecords.length;
      document.getElementById('stat-total-drivers').textContent = uniqueDrivers;
    }

    // Render Records Table
    function renderRecordsTable(searchQuery = '') {
      const tbody = document.getElementById('records-table-body');
      let filteredRecords = [...fuelRecords];

      if (searchQuery) {
        const query = searchQuery.toLowerCase();
        filteredRecords = filteredRecords.filter(r =>
          r.driver_name.toLowerCase().includes(query) ||
          r.vehicle_number.toLowerCase().includes(query)
        );
      }

      filteredRecords.sort((a, b) => new Date(b.date) - new Date(a.date));

      if (filteredRecords.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-4 py-8 text-center text-slate-500">Belum ada data pengisian</td></tr>';
        return;
      }

      tbody.innerHTML = filteredRecords.map(record => `
        <tr class="table-row border-b border-slate-100 transition-all" data-id="${record.__backendId}">
          <td class="px-4 py-3 text-slate-600">${formatDate(record.date)}</td>
          <td class="px-4 py-3 font-medium text-slate-800">${escapeHtml(record.driver_name)}</td>
          <td class="px-4 py-3 text-slate-600">${escapeHtml(record.vehicle_number)}</td>
          <td class="px-4 py-3 text-right text-slate-600">${record.fuel_amount.toLocaleString('id-ID')} L</td>
          <td class="px-4 py-3 text-right font-medium text-slate-800">${formatCurrency(record.total_cost)}</td>
          <td class="px-4 py-3 text-center">
            <button onclick="openDeleteModal('${record.__backendId}')" class="text-red-500 hover:text-red-700 hover:bg-red-50 px-3 py-1 rounded-lg transition-all text-sm">
              🗑️ Hapus
            </button>
          </td>
        </tr>
      `).join('');
    }

    // Render Driver Report
    function renderDriverReport() {
      const container = document.getElementById('driver-report-container');

      if (fuelRecords.length === 0) {
        container.innerHTML = '<div class="text-center text-slate-500 py-8">Belum ada data untuk ditampilkan</div>';
        return;
      }

      // Group by driver
      const driverStats = {};
      fuelRecords.forEach(record => {
        if (!driverStats[record.driver_name]) {
          driverStats[record.driver_name] = {
            totalFuel: 0,
            totalCost: 0,
            count: 0,
            vehicles: new Set()
          };
        }
        driverStats[record.driver_name].totalFuel += record.fuel_amount;
        driverStats[record.driver_name].totalCost += record.total_cost;
        driverStats[record.driver_name].count += 1;
        driverStats[record.driver_name].vehicles.add(record.vehicle_number);
      });

      const sortedDrivers = Object.entries(driverStats).sort((a, b) => b[1].totalCost - a[1].totalCost);

      container.innerHTML = sortedDrivers.map(([name, stats], index) => `
        <div class="border border-slate-200 rounded-xl p-4 hover:border-amber-300 transition-all">
          <div class="flex items-start justify-between">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 bg-gradient-to-br from-amber-400 to-amber-600 rounded-full flex items-center justify-center text-white font-bold">
                ${index + 1}
              </div>
              <div>
                <h4 class="font-bold text-slate-800">${escapeHtml(name)}</h4>
                <p class="text-slate-500 text-sm">${stats.count} pengisian • ${Array.from(stats.vehicles).join(', ')}</p>
              </div>
            </div>
            <div class="text-right">
              <div class="text-amber-600 font-bold text-lg">${stats.totalFuel.toLocaleString('id-ID')} L</div>
              <div class="text-slate-500 text-sm">${formatCurrency(stats.totalCost)}</div>
            </div>
          </div>
        </div>
      `).join('');
    }

    // Check limit
    function checkLimit() {
      const warningDiv = document.getElementById('limit-warning');
      if (fuelRecords.length >= 999) {
        warningDiv.classList.remove('hidden');
      } else {
        warningDiv.classList.add('hidden');
      }
    }

    // Delete Functions
    function openDeleteModal(id) {
      deleteTargetId = id;
      document.getElementById('delete-modal').classList.remove('hidden');
    }

    function closeDeleteModal() {
      deleteTargetId = null;
      document.getElementById('delete-modal').classList.add('hidden');
    }

    async function confirmDelete() {
      if (!deleteTargetId) return;

      const record = fuelRecords.find(r => r.__backendId === deleteTargetId);
      if (!record) {
        closeDeleteModal();
        return;
      }

      const confirmBtn = document.getElementById('confirm-delete');
      confirmBtn.disabled = true;
      confirmBtn.textContent = 'Menghapus...';

      const result = await window.dataSdk.delete(record);

      if (result.isOk) {
        showToast('Data berhasil dihapus!', 'success');
      } else {
        showToast('Gagal menghapus data!', 'error');
      }

      confirmBtn.disabled = false;
      confirmBtn.textContent = 'Hapus';
      closeDeleteModal();
    }

    // Download Report
    function downloadReport(type) {
      let filteredData = [...fuelRecords];
      let filename = 'laporan_bbm';

      if (type === 'daily') {
        const selectedDate = document.getElementById('daily-date').value;
        if (!selectedDate) {
          showToast('Pilih tanggal terlebih dahulu!', 'error');
          return;
        }
        filteredData = fuelRecords.filter(r => r.date === selectedDate);
        filename = `laporan_harian_${selectedDate}`;
      } else if (type === 'weekly') {
        const startDate = document.getElementById('weekly-start').value;
        if (!startDate) {
          showToast('Pilih tanggal mulai terlebih dahulu!', 'error');
          return;
        }
        const start = new Date(startDate);
        const end = new Date(startDate);
        end.setDate(end.getDate() + 7);
        filteredData = fuelRecords.filter(r => {
          const d = new Date(r.date);
          return d >= start && d < end;
        });
        filename = `laporan_mingguan_${startDate}`;
      } else if (type === 'monthly') {
        const selectedMonth = document.getElementById('monthly-month').value;
        if (!selectedMonth) {
          showToast('Pilih bulan terlebih dahulu!', 'error');
          return;
        }
        filteredData = fuelRecords.filter(r => r.date.startsWith(selectedMonth));
        filename = `laporan_bulanan_${selectedMonth}`;
      } else {
        filename = `laporan_semua_${new Date().toISOString().split('T')[0]}`;
      }

      if (filteredData.length === 0) {
        showToast('Tidak ada data untuk periode yang dipilih!', 'error');
        return;
      }

      // Create CSV
      const headers = ['Tanggal', 'Nama Supir', 'No. Kendaraan', 'Jumlah (L)', 'Harga/L', 'Total (Rp)', 'Odometer', 'Catatan'];
      const rows = filteredData.map(r => [
        r.date,
        r.driver_name,
        r.vehicle_number,
        r.fuel_amount,
        r.fuel_price,
        r.total_cost,
        r.odometer,
        r.notes || '-'
      ]);

      // Add summary
      const totalFuel = filteredData.reduce((sum, r) => sum + r.fuel_amount, 0);
      const totalCost = filteredData.reduce((sum, r) => sum + r.total_cost, 0);
      rows.push([]);
      rows.push(['TOTAL', '', '', totalFuel, '', totalCost, '', '']);

      const csvContent = [headers, ...rows].map(row => row.map(cell => `"${cell}"`).join(',')).join('\n');
      const blob = new Blob(['\ufeff' + csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.download = `${filename}.csv`;
      link.click();
      URL.revokeObjectURL(url);

      showToast(`Laporan berhasil didownload! (${filteredData.length} data)`, 'success');
    }

    // Show Toast
    function showToast(message, type = 'success') {
      const toast = document.getElementById('toast');
      const toastIcon = document.getElementById('toast-icon');
      const toastMessage = document.getElementById('toast-message');

      toastIcon.textContent = type === 'success' ? '✅' : '❌';
      toastMessage.textContent = message;
      toast.querySelector('div').className = `toast bg-white rounded-xl shadow-2xl p-4 flex items-center gap-3 border-l-4 ${type === 'success' ? 'border-green-500' : 'border-red-500'}`;

      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 3000);
    }

    // Utility Functions
    function formatCurrency(amount) {
      return 'Rp ' + amount.toLocaleString('id-ID');
    }

    function formatDate(dateStr) {
      const options = { day: '2-digit', month: 'short', year: 'numeric' };
      return new Date(dateStr).toLocaleDateString('id-ID', options);
    }

    function escapeHtml(text) {
      const div = document.createElement('div');
      div.textContent = text;
      return div.innerHTML;
    }
    // Initialize App
    initApp();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9d2b34f23233f87d',t:'MTc3MTg5NjcyMi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
