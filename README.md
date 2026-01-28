<!doctype html>
<html lang="ms" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portal Pengurus Makmal Sains</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
      font-family: 'Inter', sans-serif;
      background: linear-gradient(135deg, #f5f7fa 0%, #f0f4f8 100%);
      min-height: 100vh;
    }
    
    .embed-container {
      position: relative;
      width: 100%;
      padding-bottom: 60%;
      height: 0;
      overflow: hidden;
      border-radius: 0.75rem;
    }
    
    .embed-container iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border: none;
      border-radius: 0.75rem;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 50;
      backdrop-filter: blur(4px);
    }

    .modal-hidden {
      display: none;
    }

    .input-field {
      border: 1.5px solid #e5e7eb;
      border-radius: 0.5rem;
      padding: 0.75rem 1rem;
      font-size: 0.875rem;
      font-family: 'Inter', sans-serif;
      background-color: #fff;
      transition: all 0.3s ease;
    }

    .input-field:focus {
      outline: none;
      border-color: #1f2937;
      box-shadow: 0 0 0 3px rgba(31, 41, 55, 0.1);
      background-color: #fafbfc;
    }

    .premium-card {
      background: white;
      border-radius: 0.75rem;
      border: 1px solid #e5e7eb;
      transition: all 0.3s ease;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
    }

    .premium-card:hover {
      border-color: #d1d5db;
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.08);
      transform: translateY(-2px);
    }

    header {
      background: linear-gradient(135deg, #1f2937 0%, #111827 100%);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    header h1 {
      color: white;
      letter-spacing: -0.5px;
    }

    section {
      animation: fadeInUp 0.6s ease-out;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .section-title {
      font-weight: 600;
      letter-spacing: -0.3px;
      color: #111827;
    }

    .badge {
      display: inline-block;
      padding: 0.375rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      text-transform: uppercase;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
 </head>
 <body class="h-full bg-gray-50 text-gray-800">
  <div class="h-full w-full overflow-auto"><!-- Header -->
   <header class="sticky top-0 z-40">
    <div class="max-w-5xl mx-auto px-6 py-4">
     <div class="flex items-center justify-between">
      <div>
       <h1 class="text-lg font-bold">Portal Pengurus Makmal Sains</h1>
       <p class="text-xs text-gray-300 mt-0.5">Universiti Kebangsaan Malaysia</p>
      </div>
      <div class="flex items-center gap-3"><span id="admin-status" class="text-xs text-gray-400"></span> <button id="login-btn" class="px-4 py-2 bg-white text-gray-900 text-xs font-semibold rounded-lg hover:bg-gray-100 transition-all shadow-sm"> 🔐 Admin </button>
      </div>
     </div>
    </div>
   </header><!-- Login Modal -->
   <div id="login-modal" class="modal-backdrop modal-hidden">
    <div class="bg-white rounded max-w-xs w-full mx-4">
     <div class="p-6">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">Admin Login</h2>
      <form id="login-form" class="space-y-4">
       <div><label for="password-input" class="block text-xs font-medium text-gray-700 mb-1.5">Kata Laluan</label> <input type="password" id="password-input" class="input-field w-full" placeholder="Masukkan kata laluan" autocomplete="off">
       </div>
       <div id="login-error" class="text-xs text-red-600 hidden"></div>
       <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 px-3 py-2 bg-black text-white text-xs font-medium rounded hover:opacity-80 transition-opacity"> Login </button> <button type="button" id="login-close" class="flex-1 px-3 py-2 bg-gray-100 text-gray-900 text-xs font-medium rounded hover:bg-gray-200 transition-colors"> Batal </button>
       </div>
      </form>
     </div>
    </div>
   </div><!-- Edit Panel Modal -->
   <div id="edit-modal" class="modal-backdrop modal-hidden">
    <div class="bg-white rounded max-w-2xl w-full mx-4 max-h-[90vh] overflow-auto">
     <div class="sticky top-0 bg-white border-b border-gray-200 p-6 flex items-center justify-between">
      <h2 class="text-lg font-semibold text-gray-900">✏️ Edit Portal</h2><button id="edit-close" class="text-gray-500 hover:text-gray-700">
       <svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
       </svg></button>
     </div>
     <form id="edit-form" class="p-6 space-y-6"><!-- Profil Section -->
      <div class="space-y-3">
       <h3 class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Maklumat Profil</h3>
       <div><label for="edit-manager-name" class="block text-xs font-medium text-gray-700 mb-1">Nama Penuh</label> <input type="text" id="edit-manager-name" class="input-field w-full" placeholder="Dr. Ahmad Faisal bin Mohd Yusof">
       </div>
       <div><label for="edit-position-title" class="block text-xs font-medium text-gray-700 mb-1">Jawatan</label> <input type="text" id="edit-position-title" class="input-field w-full" placeholder="Pengurus Makmal Sains">
       </div>
       <div><label for="edit-faculty-name" class="block text-xs font-medium text-gray-700 mb-1">Fakulti / Universiti</label> <input type="text" id="edit-faculty-name" class="input-field w-full" placeholder="Fakulti Sains &amp; Teknologi, Universiti Kebangsaan">
       </div>
      </div><!-- Tentang Pengurus Section -->
      <div class="space-y-3 pt-4 border-t border-gray-200">
       <h3 class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Tentang Pengurus</h3>
       <div><label for="edit-academic-qualification" class="block text-xs font-medium text-gray-700 mb-1">Qualification Akademik</label> <input type="text" id="edit-academic-qualification" class="input-field w-full" placeholder="Master Sains, Universiti Putra Malaysia (UPM)">
       </div>
       <div><label for="edit-professional-summary" class="block text-xs font-medium text-gray-700 mb-1">Bio / Professional Summary</label> <textarea id="edit-professional-summary" class="input-field w-full h-20" placeholder="Tuliskan bio ringkas anda..."></textarea>
       </div>
      </div><!-- Tajuk Section -->
      <div class="space-y-3 pt-4 border-t border-gray-200">
       <h3 class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Tajuk Seksyen</h3>
       <div><label for="edit-section-resp" class="block text-xs font-medium text-gray-700 mb-1">Tajuk Skop Tanggungjawab</label> <input type="text" id="edit-section-resp" class="input-field w-full" placeholder="Skop Tanggungjawab Maklab">
       </div>
       <div><label for="edit-section-data" class="block text-xs font-medium text-gray-700 mb-1">Tajuk Data &amp; Laporan</label> <input type="text" id="edit-section-data" class="input-field w-full" placeholder="Data &amp; Laporan Maklab">
       </div>
       <div><label for="edit-section-sop" class="block text-xs font-medium text-gray-700 mb-1">Tajuk SOP &amp; Dokumen</label> <input type="text" id="edit-section-sop" class="input-field w-full" placeholder="SOP &amp; Dokumen Rasmi">
       </div>
      </div><!-- Dokumen Links -->
      <div class="space-y-3 pt-4 border-t border-gray-200">
       <h3 class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Pautan Dokumen (Google Drive)</h3>
       <div><label for="edit-doc-sop" class="block text-xs font-medium text-gray-700 mb-1">SOP Maklab Kimia (URL)</label> <input type="text" id="edit-doc-sop" class="input-field w-full text-xs" placeholder="https://drive.google.com/file/d/YOUR_FILE_ID/view">
       </div>
       <div><label for="edit-doc-audit" class="block text-xs font-medium text-gray-700 mb-1">Borang Audit (URL)</label> <input type="text" id="edit-doc-audit" class="input-field w-full text-xs" placeholder="https://drive.google.com/file/d/YOUR_FILE_ID/view">
       </div>
       <div><label for="edit-doc-template" class="block text-xs font-medium text-gray-700 mb-1">Template Laporan (URL)</label> <input type="text" id="edit-doc-template" class="input-field w-full text-xs" placeholder="https://drive.google.com/file/d/YOUR_FILE_ID/view">
       </div>
       <div><label for="edit-doc-safety" class="block text-xs font-medium text-gray-700 mb-1">Panduan Keselamatan (URL)</label> <input type="text" id="edit-doc-safety" class="input-field w-full text-xs" placeholder="https://drive.google.com/file/d/YOUR_FILE_ID/view">
       </div>
       <div><label for="edit-doc-inventory" class="block text-xs font-medium text-gray-700 mb-1">Borang Inventori (URL)</label> <input type="text" id="edit-doc-inventory" class="input-field w-full text-xs" placeholder="https://drive.google.com/file/d/YOUR_FILE_ID/view">
       </div>
      </div><!-- Google Sheets -->
      <div class="space-y-3 pt-4 border-t border-gray-200">
       <h3 class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Data Maklab</h3>
       <div><label for="edit-sheets-url" class="block text-xs font-medium text-gray-700 mb-1">URL Google Sheets (Embed)</label> <input type="text" id="edit-sheets-url" class="input-field w-full text-xs" placeholder="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ...">
       </div>
      </div><!-- Buttons -->
      <div class="flex gap-2 pt-4 border-t border-gray-200"><button type="submit" id="edit-save" class="flex-1 px-4 py-2 bg-black text-white text-xs font-medium rounded hover:opacity-80 transition-opacity"> 💾 Simpan Perubahan </button> <button type="button" id="edit-cancel" class="flex-1 px-4 py-2 bg-gray-100 text-gray-900 text-xs font-medium rounded hover:bg-gray-200 transition-colors"> Batal </button>
      </div>
     </form>
    </div>
   </div>
   <main class="max-w-5xl mx-auto px-6 py-8 space-y-8"><!-- Section 1: Profil & Autoriti -->
    <section class="premium-card p-8">
     <div class="flex flex-col md:flex-row gap-8 items-start md:items-center">
      <div class="flex-shrink-0">
       <div class="w-24 h-24 rounded-2xl bg-gradient-to-br from-blue-500 to-blue-700 flex items-center justify-center shadow-lg"><span class="text-4xl">👨‍🔬</span>
       </div>
      </div>
      <div class="flex-1">
       <div class="mb-2"><span class="badge bg-blue-100 text-blue-700">Pengurus Maklab</span>
       </div>
       <h2 id="manager-name" class="text-2xl font-bold text-gray-900 mb-1">Dr. Ahmad Faisal bin Mohd Yusof</h2>
       <p id="position-title" class="text-sm font-semibold text-blue-600 mb-2">Pengurus Maklab Sains</p>
       <p id="faculty-name" class="text-sm text-gray-600 mb-4">Fakulti Sains &amp; Teknologi, Universiti Kebangsaan</p>
      </div>
     </div>
    </section><!-- Section 2: Tentang Pengurus dengan Tabs -->
    <section class="premium-card p-8">
     <h3 class="section-title mb-6 flex items-center gap-3 text-lg">
      <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg> Tentang Pengurus</h3><!-- Tab Navigation -->
     <div class="flex gap-2 border-b border-gray-200 mb-6 overflow-x-auto"><button class="tab-btn active border-b-2 border-blue-600 text-gray-900 pb-3 px-4 text-sm font-medium hover:text-blue-600 transition-colors whitespace-nowrap" data-tab="pengurus"> 👤 Profil &amp; Latar Belakang </button> <button class="tab-btn border-b-2 border-transparent text-gray-600 pb-3 px-4 text-sm font-medium hover:text-blue-600 transition-colors whitespace-nowrap" data-tab="filosofi"> ⚖️ Filosofi Kepimpinan </button> <button class="tab-btn border-b-2 border-transparent text-gray-600 pb-3 px-4 text-sm font-medium hover:text-blue-600 transition-colors whitespace-nowrap" data-tab="sop"> 📄 SOP &amp; Dokumen </button> <button class="tab-btn border-b-2 border-transparent text-gray-600 pb-3 px-4 text-sm font-medium hover:text-blue-600 transition-colors whitespace-nowrap" data-tab="tanggungjawab"> ✅ Skop Tanggungjawab </button>
     </div><!-- Tab 1: Profil & Latar Belakang -->
     <div id="pengurus-tab" class="tab-content grid grid-cols-1 lg:grid-cols-2 gap-8"><!-- Latar Belakang -->
      <div class="space-y-4">
       <h4 class="font-semibold text-gray-900 text-sm uppercase tracking-wide text-indigo-600 mb-4">📚 Latar Belakang &amp; Pengalaman</h4>
       <div class="pl-4 border-l-4 border-indigo-400 space-y-4">
        <div>
         <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-full bg-indigo-100 flex items-center justify-center flex-shrink-0 mt-1">
           <svg class="w-4 h-4 text-indigo-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C6.5 6.253 2.5 10.53 2.5 15.979c0 5.449 4 9.726 9.5 9.726s9.5-4.277 9.5-9.726c0-5.45-4-9.726-9.5-9.726z" />
           </svg>
          </div>
          <div>
           <h5 class="font-semibold text-gray-900 text-sm">Pendidikan</h5>
           <p id="academic-qualification" class="text-sm text-gray-600 mt-1">Master Sains, Universiti Putra Malaysia (UPM)</p>
          </div>
         </div>
        </div>
        <div>
         <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-full bg-blue-100 flex items-center justify-center flex-shrink-0 mt-1">
           <svg class="w-4 h-4 text-blue-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
           </svg>
          </div>
          <div class="flex-1">
           <h5 class="font-semibold text-gray-900 text-sm">Pengalaman Kerja</h5>
           <ul class="text-sm text-gray-600 mt-2 space-y-2">
            <li class="flex items-center gap-2"><span class="text-xs bg-blue-100 text-blue-700 px-2 py-0.5 rounded font-medium">IBS</span> <span>Institut Biosains</span></li>
            <li class="flex items-center gap-2"><span class="text-xs bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded font-medium">TNCPI</span> <span>The National Cancer Policy Institute</span></li>
            <li class="flex items-center gap-2"><span class="text-xs bg-amber-100 text-amber-700 px-2 py-0.5 rounded font-medium">PERTANIAN</span> <span>Fakulti Pertanian</span></li>
           </ul>
          </div>
         </div>
        </div>
        <div>
         <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-full bg-orange-100 flex items-center justify-center flex-shrink-0 mt-1">
           <svg class="w-4 h-4 text-orange-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
           </svg>
          </div>
          <div>
           <h5 class="font-semibold text-gray-900 text-sm">Keahlian</h5>
           <p class="text-sm text-gray-600 mt-1">Pengurusan Maklab | Keselamatan Biologi | Penjadualan Operasi | Pengurusan Peralatan Saintifik</p>
          </div>
         </div>
        </div>
       </div>
      </div>
     </div>
    </section>
   </main>
  </div><!-- Tab 2: Filosofi Kepimpinan -->
  <div id="filosofi-tab" class="tab-content hidden">
   <div class="space-y-3">
    <div class="p-4 rounded-lg bg-gradient-to-br from-purple-50 to-indigo-50 border border-purple-200 hover:shadow-md transition-all">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       🎯
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm">Profesionalisme</h5>
       <p class="text-sm text-gray-700 mt-1">Menjalankan tugas dengan integriti tinggi, pematunan SOP, dan komitmen terhadap excellence dalam setiap aspek pengurusan maklab.</p>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg bg-gradient-to-br from-blue-50 to-cyan-50 border border-blue-200 hover:shadow-md transition-all">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       🔍
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm">Transparansi</h5>
       <p class="text-sm text-gray-700 mt-1">Komunikasi terbuka, dokumentasi lengkap, dan akuntabilitas penuh kepada semua pihak berkepentingan tanpa agenda tersembunyi.</p>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg bg-gradient-to-br from-emerald-50 to-teal-50 border border-emerald-200 hover:shadow-md transition-all">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       ������
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm">Kolaborasi Murni</h5>
       <p class="text-sm text-gray-700 mt-1">Bekerja sama berdasarkan merit dan keupayaan, bukannya politik. Setiap keputusan untuk kemajuan maklab dan universiti.</p>
      </div>
     </div>
    </div>
   </div>
  </div><!-- Tab 3: SOP & Dokumen -->
  <div id="sop-tab" class="tab-content hidden">
   <p class="text-sm text-gray-600 mb-4">Dokumen rasmi untuk rujukan staf (akses baca sahaja)</p>
   <div class="grid grid-cols-1 sm:grid-cols-2 gap-3"><a href="https://drive.google.com/file/d/YOUR_FILE_ID/view" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 p-4 rounded-lg border border-gray-200 hover:border-purple-300 hover:bg-purple-50 transition-all group"> <span class="text-2xl">📄</span>
     <div class="flex-1 min-w-0">
      <h4 class="font-semibold text-gray-900 text-sm">SOP Maklab Kimia</h4>
      <p class="text-xs text-gray-600">Prosedur operasi</p>
     </div>
     <svg class="w-4 h-4 text-gray-400 group-hover:text-purple-600 transition-colors" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
     </svg></a> <a href="https://drive.google.com/file/d/YOUR_FILE_ID/view" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 p-4 rounded-lg border border-gray-200 hover:border-emerald-300 hover:bg-emerald-50 transition-all group"> <span class="text-2xl">✅</span>
     <div class="flex-1 min-w-0">
      <h4 class="font-semibold text-gray-900 text-sm">Borang Audit</h4>
      <p class="text-xs text-gray-600">Senarai semak</p>
     </div>
     <svg class="w-4 h-4 text-gray-400 group-hover:text-emerald-600 transition-colors" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
     </svg></a> <a href="https://drive.google.com/file/d/YOUR_FILE_ID/view" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 p-4 rounded-lg border border-gray-200 hover:border-blue-300 hover:bg-blue-50 transition-all group"> <span class="text-2xl">📋</span>
     <div class="flex-1 min-w-0">
      <h4 class="font-semibold text-gray-900 text-sm">Template Laporan</h4>
      <p class="text-xs text-gray-600">Format laporan</p>
     </div>
     <svg class="w-4 h-4 text-gray-400 group-hover:text-blue-600 transition-colors" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
     </svg></a> <a href="https://drive.google.com/file/d/YOUR_FILE_ID/view" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 p-4 rounded-lg border border-gray-200 hover:border-red-300 hover:bg-red-50 transition-all group"> <span class="text-2xl">⚠️</span>
     <div class="flex-1 min-w-0">
      <h4 class="font-semibold text-gray-900 text-sm">Panduan Keselamatan</h4>
      <p class="text-xs text-gray-600">Manual keselamatan</p>
     </div>
     <svg class="w-4 h-4 text-gray-400 group-hover:text-red-600 transition-colors" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
     </svg></a> <a href="https://drive.google.com/file/d/YOUR_FILE_ID/view" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 p-4 rounded-lg border border-gray-200 hover:border-amber-300 hover:bg-amber-50 transition-all group"> <span class="text-2xl">📦</span>
     <div class="flex-1 min-w-0">
      <h4 class="font-semibold text-gray-900 text-sm">Borang Inventori</h4>
      <p class="text-xs text-gray-600">Rekod peralatan</p>
     </div>
     <svg class="w-4 h-4 text-gray-400 group-hover:text-amber-600 transition-colors" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
     </svg></a>
   </div>
  </div><!-- Tab 4: Skop Tanggungjawab -->
  <div id="tanggungjawab-tab" class="tab-content hidden">
   <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-blue-50 to-blue-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       📋
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Pengurusan Operasi Maklab</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Memastikan kelancaran operasi harian maklab</li>
        <li>• Penjadualan penggunaan peralatan</li>
        <li>• Pemeliharaan dan servis peralatan berkala</li>
        <li>• Pengurusan inventori dan stok bahan</li>
       </ul>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-emerald-50 to-emerald-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       👥
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Pengurusan Staf &amp; Pengguna</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Latihan keselamatan untuk pengguna baru</li>
        <li>• Pemberian akses dan pelepasan akses</li>
        <li>• Monitoring dan penilaian prestasi</li>
        <li>• Penyelesaian isu dan keluhan</li>
       </ul>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-amber-50 to-amber-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       🛡️
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Keselamatan &amp; Kesihatan</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Implementasi SOP keselamatan</li>
        <li>• Audit keselamatan berkala</li>
        <li>• Pengurusan sisa biohazard</li>
        <li>• Tindakan kecemasan dan pemulihan</li>
       </ul>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-purple-50 to-purple-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       📊
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Pelaporan &amp; Dokumentasi</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Laporan bulanan aktiviti maklab</li>
        <li>• Dokumentasi penggunaan peralatan</li>
        <li>• Rekod audit dan pemeriksaan</li>
        <li>• Laporan incident dan nearemiss</li>
       </ul>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-rose-50 to-rose-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       💰
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Pengurusan Kewangan</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Penyediaan bajet untuk maklab</li>
        <li>• Pembelian dan pesanan peralatan</li>
        <li>• Pengurusan perbelanjaan operasi</li>
        <li>• Laporan kos dan analisa ROI</li>
       </ul>
      </div>
     </div>
    </div>
    <div class="p-4 rounded-lg border border-gray-200 hover:shadow-md transition-all bg-gradient-to-br from-cyan-50 to-cyan-100">
     <div class="flex items-start gap-3">
      <div class="text-2xl flex-shrink-0">
       🔧
      </div>
      <div>
       <h5 class="font-semibold text-gray-900 text-sm mb-2">Penyelenggaraan &amp; Upgrade</h5>
       <ul class="text-xs text-gray-700 space-y-1">
        <li>• Penjadwalan pemeliharaan peralatan</li>
        <li>• Upgrade teknologi dan sistem</li>
        <li>• Perbaikan infrastruktur maklab</li>
        <li>• Kalibrasi dan validasi peralatan</li>
       </ul>
      </div>
     </div>
    </div>
   </div>
  </div> <!-- Section 4: Data & Laporan Maklab -->
  <section class="premium-card p-8">
   <div class="flex items-center justify-between mb-4">
    <h3 id="section-data" class="section-title text-lg flex items-center gap-3">
     <svg class="w-6 h-6 text-emerald-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4" />
     </svg> Data &amp; Laporan Maklab</h3>
    <div class="flex gap-2"><button id="slide-prev" class="p-2 rounded-lg border border-gray-200 hover:bg-gray-100 transition-all" title="Slide ke kiri">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
      </svg></button> <button id="slide-next" class="p-2 rounded-lg border border-gray-200 hover:bg-gray-100 transition-all" title="Slide ke kanan">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
      </svg></button>
    </div>
   </div>
   <p class="text-sm text-gray-600 mb-4">Data terkini aktiviti maklab (geser untuk lihat lebih banyak)</p>
   <div id="slide-container" class="border border-gray-200 rounded-xl overflow-x-auto bg-gradient-to-br from-gray-50 to-gray-100 scroll-smooth">
    <div id="slide-track" class="inline-flex gap-4 p-4" style="min-width: 100%;">
     <div class="flex-shrink-0" style="width: 100%;">
      <div class="embed-container" style="padding-bottom: 50%;"><iframe src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQE8Kj0FZrxk2dLMxRLDLk6BhxdMn3K3pFQSsM9pXvJGzKkzKvH2d5jyL3VkQ2G/pubhtml?widget=true&amp;headers=false" title="Data Maklab" loading="lazy"> </iframe>
      </div>
     </div>
    </div>
   </div>
  </section><!-- Section 6: Hubungi Kami -->
  <section class="premium-card p-8">
   <h3 class="section-title text-lg mb-4 flex items-center gap-3">
    <svg class="w-6 h-6 text-rose-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
    </svg> Hubungi Kami</h3>
   <p class="text-sm text-gray-600 mb-4">Maklumat penghubung untuk pertanyaan dan bantuan</p>
   <div class="grid grid-cols-1 sm:grid-cols-2 gap-4"><a href="mailto:maklab@example.com" class="flex flex-col items-center text-center p-6 rounded-lg border border-gray-200 hover:border-blue-300 hover:bg-blue-50 transition-all group">
     <div class="w-14 h-14 rounded-full bg-gradient-to-br from-blue-400 to-blue-600 flex items-center justify-center flex-shrink-0 shadow-md group-hover:shadow-lg transition-shadow mb-3">
      <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
      </svg>
     </div><h4 class="font-semibold text-gray-900 text-sm">Email</h4><p class="text-xs text-gray-600 mt-1">maklab.sains@ukm.edu.my</p></a> <a href="tel:+60312345678" class="flex flex-col items-center text-center p-6 rounded-lg border border-gray-200 hover:border-emerald-300 hover:bg-emerald-50 transition-all group">
     <div class="w-14 h-14 rounded-full bg-gradient-to-br from-emerald-400 to-emerald-600 flex items-center justify-center flex-shrink-0 shadow-md group-hover:shadow-lg transition-shadow mb-3">
      <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3 5a2 2 0 012-2h3.28a1 1 0 00.948.684l1.498 4.493a1 1 0 00.502.756l2.048 1.029a2.42 2.42 0 010 4.276l-2.048 1.029a1 1 0 00-.502.756l-1.498 4.493a1 1 0 00-.948.684H5a2 2 0 01-2-2V5z" />
      </svg>
     </div><h4 class="font-semibold text-gray-900 text-sm">Telefon</h4><p class="text-xs text-gray-600 mt-1">+603-8921 5678</p></a> <a href="#" class="flex flex-col items-center text-center p-6 rounded-lg border border-gray-200 hover:border-amber-300 hover:bg-amber-50 transition-all group">
     <div class="w-14 h-14 rounded-full bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center flex-shrink-0 shadow-md group-hover:shadow-lg transition-shadow mb-3">
      <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" /> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
      </svg>
     </div><h4 class="font-semibold text-gray-900 text-sm">Lokasi</h4><p class="text-xs text-gray-600 mt-1">Bangunan Pusat Sains, Bangi</p></a> <a href="#" class="flex flex-col items-center text-center p-6 rounded-lg border border-gray-200 hover:border-purple-300 hover:bg-purple-50 transition-all group">
     <div class="w-14 h-14 rounded-full bg-gradient-to-br from-purple-400 to-purple-600 flex items-center justify-center flex-shrink-0 shadow-md group-hover:shadow-lg transition-shadow mb-3">
      <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
     </div><h4 class="font-semibold text-gray-900 text-sm">Jam Operasi</h4><p class="text-xs text-gray-600 mt-1">Isnin - Jumaat, 8:00 - 17:00</p></a>
   </div>
  </section> <!-- Footer -->
  <footer class="bg-gradient-to-r from-gray-900 to-gray-800 mt-8">
   <div class="max-w-5xl mx-auto px-6 py-4">
    <p class="text-xs text-gray-400 text-center">© 2024 Fakulti Sains &amp; Teknologi • Portal Maklab Sains</p>
   </div>
  </footer>
  <script>
    const ADMIN_PASSWORD = "Sainshebat85";
    let isAdminLoggedIn = false;
    let currentData = null;

    const loginBtn = document.getElementById('login-btn');
    const adminStatus = document.getElementById('admin-status');
    const loginModal = document.getElementById('login-modal');
    const loginForm = document.getElementById('login-form');
    const passwordInput = document.getElementById('password-input');
    const loginError = document.getElementById('login-error');
    const loginClose = document.getElementById('login-close');
    const editModal = document.getElementById('edit-modal');
    const editForm = document.getElementById('edit-form');
    const editClose = document.getElementById('edit-close');
    const editCancel = document.getElementById('edit-cancel');

    const dataHandler = {
      onDataChanged(data) {
        if (data && data.length > 0) {
          currentData = data[0];
          renderContent();
        }
      }
    };

    async function initDataSdk() {
      const result = await window.dataSdk.init(dataHandler);
      if (!result.isOk) {
        console.error("Failed to init data SDK");
      }
    }

    loginBtn.addEventListener('click', () => {
      loginModal.classList.remove('modal-hidden');
      passwordInput.value = '';
      loginError.classList.add('hidden');
    });

    loginClose.addEventListener('click', () => {
      loginModal.classList.add('modal-hidden');
    });

    loginForm.addEventListener('submit', async (e) => {
      e.preventDefault();
      const password = passwordInput.value;
      
      if (password === ADMIN_PASSWORD) {
        isAdminLoggedIn = true;
        loginModal.classList.add('modal-hidden');
        updateAdminStatus();
        loadEditForm();
        editModal.classList.remove('modal-hidden');
        passwordInput.value = '';
      } else {
        loginError.classList.remove('hidden');
        loginError.textContent = 'Kata laluan tidak tepat';
        passwordInput.value = '';
      }
    });

    editClose.addEventListener('click', () => {
      editModal.classList.add('modal-hidden');
      isAdminLoggedIn = false;
      updateAdminStatus();
    });

    editCancel.addEventListener('click', () => {
      editModal.classList.add('modal-hidden');
      isAdminLoggedIn = false;
      updateAdminStatus();
    });

    editForm.addEventListener('submit', async (e) => {
      e.preventDefault();
      await saveChanges();
    });

    function updateAdminStatus() {
      if (isAdminLoggedIn) {
        adminStatus.textContent = '✓ Admin Login';
        adminStatus.className = 'text-xs text-emerald-600 font-medium';
      } else {
        adminStatus.textContent = '';
      }
    }

    function loadEditForm() {
      const data = currentData || getDefaultData();
      document.getElementById('edit-manager-name').value = data.manager_name || '';
      document.getElementById('edit-position-title').value = data.position_title || '';
      document.getElementById('edit-faculty-name').value = data.faculty_name || '';
      document.getElementById('edit-academic-qualification').value = data.academic_qualification || '';
      document.getElementById('edit-professional-summary').value = data.professional_summary || '';
      document.getElementById('edit-section-resp').value = data.section_responsibilities || '';
      document.getElementById('edit-section-data').value = data.section_data || '';
      document.getElementById('edit-section-sop').value = data.section_sop || '';
      document.getElementById('edit-doc-sop').value = data.doc_sop_chemistry || '';
      document.getElementById('edit-doc-audit').value = data.doc_audit_form || '';
      document.getElementById('edit-doc-template').value = data.doc_report_template || '';
      document.getElementById('edit-doc-safety').value = data.doc_safety_guide || '';
      document.getElementById('edit-doc-inventory').value = data.doc_inventory_form || '';
      document.getElementById('edit-sheets-url').value = data.sheets_embed_url || '';
    }

    async function saveChanges() {
      const newData = {
        id: currentData?.id || 'main-config',
        manager_name: document.getElementById('edit-manager-name').value,
        position_title: document.getElementById('edit-position-title').value,
        faculty_name: document.getElementById('edit-faculty-name').value,
        academic_qualification: document.getElementById('edit-academic-qualification').value,
        professional_summary: document.getElementById('edit-professional-summary').value,
        section_responsibilities: document.getElementById('edit-section-resp').value,
        section_data: document.getElementById('edit-section-data').value,
        section_sop: document.getElementById('edit-section-sop').value,
        doc_sop_chemistry: document.getElementById('edit-doc-sop').value,
        doc_audit_form: document.getElementById('edit-doc-audit').value,
        doc_report_template: document.getElementById('edit-doc-template').value,
        doc_safety_guide: document.getElementById('edit-doc-safety').value,
        doc_inventory_form: document.getElementById('edit-doc-inventory').value,
        sheets_embed_url: document.getElementById('edit-sheets-url').value,
        microsoft_form_url: '',
        section_waste: 'Pelaporan & Pengurusan Sisa Klinikal',
        updated_at: new Date().toISOString()
      };

      const button = document.getElementById('edit-save');
      const originalText = button.textContent;
      button.textContent = '⏳ Menyimpan...';
      button.disabled = true;

      try {
        let result;
        if (currentData && currentData.__backendId) {
          newData.__backendId = currentData.__backendId;
          result = await window.dataSdk.update(newData);
        } else {
          result = await window.dataSdk.create(newData);
        }

        if (result.isOk) {
          button.textContent = '✓ Tersimpan!';
          setTimeout(() => {
            button.textContent = originalText;
            button.disabled = false;
            editModal.classList.add('modal-hidden');
            isAdminLoggedIn = false;
            updateAdminStatus();
          }, 1500);
        } else {
          button.textContent = '❌ Gagal!';
          button.disabled = false;
        }
      } catch (error) {
        button.textContent = '❌ Ralat!';
        button.disabled = false;
      }
    }

    function getDefaultData() {
      return {
        id: 'main-config',
        manager_name: 'Dr. Ahmad Faisal bin Mohd Yusof',
        position_title: 'Pengurus Maklab Sains',
        faculty_name: 'Fakulti Sains & Teknologi, Universiti Kebangsaan',
        academic_qualification: 'Master Sains, Universiti Putra Malaysia (UPM)',
        professional_summary: 'Berpengalaman lebih daripada 10 tahun dalam pengurusan maklab sains dan penyelidikan. Berdedikasi untuk menciptakan lingkungan kerja yang profesional, transparan, dan kolaboratif.',
        section_responsibilities: 'Skop Tanggungjawab Maklab',
        section_data: 'Data & Laporan Maklab',
        section_sop: 'SOP & Dokumen Rasmi',
        section_waste: 'Pelaporan & Pengurusan Sisa Klinikal',
        doc_sop_chemistry: 'https://drive.google.com/file/d/YOUR_FILE_ID/view',
        doc_audit_form: 'https://drive.google.com/file/d/YOUR_FILE_ID/view',
        doc_report_template: 'https://drive.google.com/file/d/YOUR_FILE_ID/view',
        doc_safety_guide: 'https://drive.google.com/file/d/YOUR_FILE_ID/view',
        doc_inventory_form: 'https://drive.google.com/file/d/YOUR_FILE_ID/view',
        sheets_embed_url: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vQE8Kj0FZrxk2dLMxRLDLk6BhxdMn3K3pFQSsM9pXvJGzKkzKvH2d5jyL3VkQ2G/pubhtml?widget=true&headers=false',
        microsoft_form_url: ''
      };
    }

    function renderContent() {
      const data = currentData || getDefaultData();
      
      document.getElementById('manager-name').textContent = data.manager_name || '';
      document.getElementById('position-title').textContent = data.position_title || '';
      document.getElementById('faculty-name').textContent = data.faculty_name || '';
      document.getElementById('academic-qualification').textContent = data.academic_qualification || '';

      const updateSectionTitle = (id, text) => {
        const el = document.getElementById(id);
        if (el) {
          const icon = el.querySelector('svg');
          el.textContent = '';
          if (icon) el.appendChild(icon);
          el.appendChild(document.createTextNode(' ' + (text || '')));
        }
      };

      updateSectionTitle('section-responsibilities', data.section_responsibilities || '');
      updateSectionTitle('section-data', data.section_data || '');
      updateSectionTitle('section-sop', data.section_sop || '');

      const sheetsContainer = document.querySelector('.embed-container iframe');
      if (sheetsContainer && data.sheets_embed_url) {
        sheetsContainer.src = data.sheets_embed_url;
      }
    }

    const slideContainer = document.getElementById('slide-container');
    const slideTrack = document.getElementById('slide-track');
    const slidePrevBtn = document.getElementById('slide-prev');
    const slideNextBtn = document.getElementById('slide-next');
    let currentSlideIndex = 0;

    function getSlideWidth() {
      const slides = slideTrack.querySelectorAll('[class*="flex-shrink"]');
      return slides.length > 0 ? slides[0].offsetWidth : slideContainer.offsetWidth;
    }

    function updateSlidePosition() {
      const slideWidth = getSlideWidth();
      slideContainer.scrollLeft = currentSlideIndex * (slideWidth + 16);
    }

    slidePrevBtn.addEventListener('click', () => {
      if (currentSlideIndex > 0) {
        currentSlideIndex--;
        updateSlidePosition();
      }
    });

    slideNextBtn.addEventListener('click', () => {
      const slides = slideTrack.querySelectorAll('[class*="flex-shrink"]');
      if (currentSlideIndex < slides.length - 1) {
        currentSlideIndex++;
        updateSlidePosition();
      }
    });

    slideNextBtn.addEventListener('click', () => {
      const slides = slideTrack.querySelectorAll('[class*="flex-shrink"]');
      if (currentSlideIndex < slides.length - 1) {
        currentSlideIndex++;
        updateSlidePosition();
      }
    });

    // Tab Navigation
    const tabBtns = document.querySelectorAll('.tab-btn');
    const tabContents = document.querySelectorAll('.tab-content');

    tabBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const tabName = btn.getAttribute('data-tab');
        
        // Remove active class from all buttons and contents
        tabBtns.forEach(b => {
          b.classList.remove('active', 'border-blue-600', 'text-gray-900');
          b.classList.add('border-transparent', 'text-gray-600');
        });
        tabContents.forEach(content => content.classList.add('hidden'));

        // Add active class to clicked button and corresponding content
        btn.classList.add('active', 'border-blue-600', 'text-gray-900');
        btn.classList.remove('border-transparent', 'text-gray-600');
        document.getElementById(`${tabName}-tab`).classList.remove('hidden');
      });
    });

    window.addEventListener('load', async () => {
      await initDataSdk();
      renderContent();
      updateAdminStatus();
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9c4d47e7f4529103',t:'MTc2OTU2OTY2MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
