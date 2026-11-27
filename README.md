<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DF Sultan Management — Pembukuan & Manajemen Usaha Kue Kering</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #FAF6F0;
            color: #29221D;
        }
        .font-display {
            font-family: 'Playfair Display', serif;
        }
        .card-artisan {
            background: #FFFFFF;
            border: 1px solid #EFE6D8;
            box-shadow: 0 12px 32px -12px rgba(45, 31, 24, 0.08);
        }
        .gradient-espresso {
            background: linear-gradient(135deg, #2D1F18 0%, #463025 100%);
        }
        .gradient-gold {
            background: linear-gradient(135deg, #D97706 0%, #B45309 100%);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF6F0;
        }
        ::-webkit-scrollbar-thumb {
            background: #D6C7B2;
            border-radius: 9999px;
        }
        /* Print styles for Receipt & Salary Slip */
        @media print {
            body * {
                visibility: hidden;
            }
            #salary-slip-modal:not(.hidden) #salary-slip-printable,
            #salary-slip-modal:not(.hidden) #salary-slip-printable *,
            #receipt-modal:not(.hidden) #receipt-printable,
            #receipt-modal:not(.hidden) #receipt-printable * {
                visibility: visible;
            }
            #salary-slip-modal:not(.hidden) #salary-slip-printable,
            #receipt-modal:not(.hidden) #receipt-printable {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                box-shadow: none !important;
                border: none !important;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-amber-200 selection:text-stone-900">

    <!-- Top Navigation Header -->
    <header class="sticky top-0 z-30 bg-[#FAF6F0]/90 backdrop-blur-md border-b border-[#EFE6D8]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-3">
            <!-- Brand Identity -->
            <div class="flex items-center gap-3">
                <div data-df-logo-slot class="w-11 h-11 rounded-2xl bg-amber-50 border border-amber-200 flex items-center justify-center overflow-hidden shadow-xs p-0.5 shrink-0"></div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-display text-xl sm:text-2xl font-bold text-stone-900 tracking-tight">DF Sultan Management</h1>
                        <span id="sync-status" class="hidden sm:inline-flex items-center gap-1 text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
                            Tersimpan Lokal
                        </span>
                    </div>
                    <p class="text-xs text-stone-500">Pembukuan Kue Kering, Bahan Baku, Nota & Bagi Hasil Karyawan</p>
                </div>
            </div>

            <!-- Right Controls: Audio Player, Month Switcher, Standalone Receipt, Export -->
            <div class="flex flex-wrap items-center gap-2 sm:gap-2.5">
                <!-- Local Music Player -->
                <div class="flex items-center gap-1 bg-white border border-[#EFE6D8] rounded-2xl px-2 py-1 shadow-2xs">
                    <label title="Unggah lagu MP3/WAV dari perangkat" class="cursor-pointer flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl text-xs font-bold text-amber-800 hover:bg-amber-50 transition">
                        <i data-lucide="music" class="w-3.5 h-3.5 text-amber-600"></i>
                        <span id="audio-track-name" class="max-w-[95px] truncate hidden md:inline">Pilih Lagu</span>
                        <input type="file" accept="audio/*" class="hidden" onchange="handleAudioUpload(event)">
                    </label>
                    <button type="button" id="btn-audio-play" onclick="playCustomAudio()" title="Putar Lagu" class="p-1.5 rounded-xl text-emerald-700 hover:bg-emerald-50 transition">
                        <i data-lucide="play" class="w-3.5 h-3.5 fill-current"></i>
                    </button>
                    <button type="button" id="btn-audio-stop" onclick="stopCustomAudio()" title="Hentikan Lagu" class="p-1.5 rounded-xl text-rose-600 hover:bg-rose-50 transition">
                        <i data-lucide="square" class="w-3.5 h-3.5 fill-current"></i>
                    </button>
                </div>

                <!-- Month Switcher -->
                <div class="flex items-center bg-white border border-[#EFE6D8] rounded-2xl p-1 shadow-2xs">
                    <button type="button" onclick="shiftMonth(-1)" title="Bulan Sebelumnya" class="p-1.5 rounded-xl text-stone-600 hover:bg-amber-50 hover:text-amber-800 transition">
                        <i data-lucide="chevron-left" class="w-4 h-4"></i>
                    </button>
                    <input type="month" id="month-picker" onchange="handleMonthChange()" class="text-xs sm:text-sm font-bold text-stone-800 bg-transparent px-2 py-1 focus:outline-none cursor-pointer">
                    <button type="button" onclick="shiftMonth(1)" title="Bulan Berikutnya" class="p-1.5 rounded-xl text-stone-600 hover:bg-amber-50 hover:text-amber-800 transition">
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- Standalone Nota Transaksi Button -->
                <button type="button" onclick="openStandaloneReceiptCenter()" class="flex items-center gap-1.5 px-3.5 py-2.5 rounded-2xl bg-amber-600 hover:bg-amber-700 text-white text-xs sm:text-sm font-bold shadow-xs transition">
                    <i data-lucide="receipt" class="w-4 h-4"></i>
                    <span>Nota Transaksi</span>
                </button>

                <!-- Export CSV Button -->
                <button type="button" onclick="exportMonthlyCSV()" class="flex items-center gap-1.5 px-3.5 py-2.5 rounded-2xl bg-stone-900 hover:bg-stone-800 text-amber-200 text-xs sm:text-sm font-bold shadow-xs transition">
                    <i data-lucide="download" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Unduh CSV</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-6">

        <!-- 4 Summary Cards -->
        <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <!-- Total Pemasukan -->
            <div class="card-artisan rounded-3xl p-5 relative overflow-hidden">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-bold uppercase tracking-wider text-stone-400">Total Pemasukan</span>
                    <div class="w-9 h-9 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                        <i data-lucide="trending-up" class="w-4 h-4"></i>
                    </div>
                </div>
                <p id="stat-income" class="text-2xl font-extrabold text-stone-900">Rp 0</p>
                <p id="stat-income-sub" class="text-xs text-stone-500 mt-1">0 toples / paket terjual</p>
            </div>

            <!-- Total Pengeluaran (HPP + Operasional) -->
            <div class="card-artisan rounded-3xl p-5 relative overflow-hidden">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-bold uppercase tracking-wider text-stone-400">Total Pengeluaran</span>
                    <div class="w-9 h-9 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center">
                        <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                    </div>
                </div>
                <p id="stat-expense" class="text-2xl font-extrabold text-stone-900">Rp 0</p>
                <p id="stat-expense-sub" class="text-xs text-stone-500 mt-1">HPP: Rp 0 • Ops: Rp 0</p>
            </div>

            <!-- Laba Kotor -->
            <div class="card-artisan rounded-3xl p-5 relative overflow-hidden">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-bold uppercase tracking-wider text-stone-400">Laba Kotor</span>
                    <div class="w-9 h-9 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center">
                        <i data-lucide="layers" class="w-4 h-4"></i>
                    </div>
                </div>
                <p id="stat-gross" class="text-2xl font-extrabold text-stone-900">Rp 0</p>
                <p class="text-xs text-stone-500 mt-1">Pemasukan dikurangi HPP</p>
            </div>

            <!-- Laba Bersih -->
            <div class="gradient-espresso rounded-3xl p-5 text-white shadow-lg relative overflow-hidden">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-bold uppercase tracking-wider text-amber-200/80">Laba Bersih</span>
                    <div class="w-9 h-9 rounded-2xl bg-white/10 text-amber-300 flex items-center justify-center">
                        <i data-lucide="award" class="w-4 h-4"></i>
                    </div>
                </div>
                <p id="stat-net" class="text-2xl font-extrabold text-amber-300">Rp 0</p>
                <p id="stat-net-owner" class="text-xs text-stone-300 mt-1">Sisa Pemilik: Rp 0</p>
            </div>
        </section>

        <!-- Visual Omzet Proportion & Expense Breakdown Bar -->
        <section class="card-artisan rounded-3xl p-5 sm:p-6">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div>
                    <h2 class="text-sm font-bold text-stone-800">Proporsi Arus Kas & Rincian Pengeluaran</h2>
                    <p class="text-xs text-stone-500">Perbandingan Bahan Baku, Kemasan, Operasional, dan Laba Bersih bulan ini</p>
                </div>
                <div class="flex flex-wrap items-center gap-3 text-xs font-semibold">
                    <span class="inline-flex items-center gap-1.5 text-amber-800"><span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>Bahan Baku: <b id="cat-raw-total">Rp 0</b></span>
                    <span class="inline-flex items-center gap-1.5 text-orange-800"><span class="w-2.5 h-2.5 rounded-full bg-orange-400"></span>Kemasan: <b id="cat-pack-total">Rp 0</b></span>
                    <span class="inline-flex items-center gap-1.5 text-rose-800"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span>Operasional: <b id="cat-ops-total">Rp 0</b></span>
                </div>
            </div>
            <div class="w-full h-3.5 bg-stone-100 rounded-full overflow-hidden flex">
                <div id="bar-hpp" style="width: 0%" class="bg-amber-500 transition-all duration-500" title="HPP (Bahan & Kemasan)"></div>
                <div id="bar-ops" style="width: 0%" class="bg-rose-500 transition-all duration-500" title="Biaya Operasional"></div>
                <div id="bar-net" style="width: 0%" class="bg-emerald-500 transition-all duration-500" title="Laba Bersih"></div>
            </div>
        </section>

        <!-- Main Workspace Grid: Left (Form & Salary), Right (Transaction Ledger) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

            <!-- LEFT COLUMN: Transaction Form & Employee Salary Allocation -->
            <div class="lg:col-span-5 space-y-6">

                <!-- 1. Catat Transaksi Form -->
                <div class="card-artisan rounded-3xl p-5 sm:p-6">
                    <div class="flex items-center justify-between mb-4">
                        <h2 id="form-title" class="font-display text-lg font-bold text-stone-900">Catat Transaksi</h2>
                        <button type="button" id="btn-cancel-edit" onclick="resetTransactionForm()" class="hidden text-xs font-bold text-rose-600 hover:underline">
                            Batal Edit
                        </button>
                    </div>

                    <!-- Income / Expense Switcher Tabs -->
                    <div class="grid grid-cols-2 gap-2 p-1.5 bg-[#FAF6F0] rounded-2xl border border-[#EFE6D8] mb-4">
                        <button type="button" id="tab-income" onclick="setTransactionType('income')" class="py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 bg-emerald-600 text-white shadow-xs">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i>
                            <span>Pemasukan</span>
                        </button>
                        <button type="button" id="tab-expense" onclick="setTransactionType('expense')" class="py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-stone-600 hover:bg-white">
                            <i data-lucide="minus-circle" class="w-4 h-4"></i>
                            <span>Pengeluaran</span>
                        </button>
                    </div>

                    <form id="transaction-form" onsubmit="handleTransactionSubmit(event)" class="space-y-4">
                        <input type="hidden" id="edit-tx-id" value="">

                        <!-- Date Input -->
                        <div>
                            <label class="block text-xs font-bold text-stone-600 mb-1">Tanggal Transaksi</label>
                            <input type="date" id="tx-date" required class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm font-medium focus:outline-none focus:border-amber-500">
                        </div>

                        <!-- INCOME SPECIFIC SECTION: 6 Variants + Size + Price Presets -->
                        <div id="income-fields" class="space-y-3.5">
                            <div>
                                <label class="block text-xs font-bold text-stone-600 mb-1.5">Pilih Varian Produk (6 Pilihan Utama)</label>
                                <select id="tx-product" onchange="onProductChange()" class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm font-bold text-stone-800 focus:outline-none focus:border-amber-500">
                                    <option value="Nastar">Nastar</option>
                                    <option value="Kastengel Keju">Kastengel Keju</option>
                                    <option value="Lidah Kucing Keju">Lidah Kucing Keju</option>
                                    <option value="Thumbprint">Thumbprint</option>
                                    <option value="Hampers 3 Toples">Hampers 3 Toples</option>
                                    <option value="Hampers 4 Toples">Hampers 4 Toples</option>
                                </select>
                                <!-- Quick Chips -->
                                <div class="flex flex-wrap gap-1.5 mt-2">
                                    <button type="button" onclick="quickPickProduct('Nastar')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Nastar</button>
                                    <button type="button" onclick="quickPickProduct('Kastengel Keju')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Kastengel Keju</button>
                                    <button type="button" onclick="quickPickProduct('Lidah Kucing Keju')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Lidah Kucing</button>
                                    <button type="button" onclick="quickPickProduct('Thumbprint')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Thumbprint</button>
                                    <button type="button" onclick="quickPickProduct('Hampers 3 Toples')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Hampers 3</button>
                                    <button type="button" onclick="quickPickProduct('Hampers 4 Toples')" class="px-2.5 py-1 rounded-xl text-[11px] font-semibold bg-amber-50 text-amber-900 border border-amber-200/70 hover:bg-amber-100 transition">Hampers 4</button>
                                </div>
                            </div>

                            <!-- Size Selector (250gr -> 45000, 500gr -> 85000, 1kg -> 155000) -->
                            <div>
                                <label class="block text-xs font-bold text-stone-600 mb-1.5">Ukuran Kemasan (Otomatis Set Harga)</label>
                                <div class="grid grid-cols-3 gap-2">
                                    <button type="button" onclick="selectSizePreset('250gr', 45000)" data-size-btn="250gr" class="size-preset-btn py-2 px-2 rounded-xl text-xs font-bold border border-[#EFE6D8] bg-[#FAF6F0] text-stone-700 hover:border-amber-500 transition">
                                        250gr <span class="block text-[10px] font-normal text-stone-500">Rp 45.000</span>
                                    </button>
                                    <button type="button" onclick="selectSizePreset('500gr', 85000)" data-size-btn="500gr" class="size-preset-btn py-2 px-2 rounded-xl text-xs font-bold border border-amber-500 bg-amber-50 text-amber-900 transition">
                                        500gr <span class="block text-[10px] font-normal text-amber-700">Rp 85.000</span>
                                    </button>
                                    <button type="button" onclick="selectSizePreset('1kg', 155000)" data-size-btn="1kg" class="size-preset-btn py-2 px-2 rounded-xl text-xs font-bold border border-[#EFE6D8] bg-[#FAF6F0] text-stone-700 hover:border-amber-500 transition">
                                        1kg <span class="block text-[10px] font-normal text-stone-500">Rp 155.000</span>
                                    </button>
                                </div>
                                <input type="hidden" id="tx-size" value="500gr">
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-stone-600 mb-1">Nama Pelanggan / Catatan (Opsional)</label>
                                <input type="text" id="tx-customer" placeholder="Contoh: Ibu Rina / Pesanan Lebaran" class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm focus:outline-none focus:border-amber-500">
                            </div>
                        </div>

                        <!-- EXPENSE SPECIFIC SECTION -->
                        <div id="expense-fields" class="hidden space-y-3.5">
                            <div>
                                <label class="block text-xs font-bold text-stone-600 mb-1">Kategori Pengeluaran</label>
                                <select id="tx-expense-category" class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm font-bold text-stone-800 focus:outline-none focus:border-amber-500">
                                    <option value="Bahan Baku">Bahan Baku Kue (HPP)</option>
                                    <option value="Kemasan">Kemasan & Toples (HPP)</option>
                                    <option value="Operasional">Biaya Operasional (Gas, Listrik, Ongkir)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-stone-600 mb-1">Keterangan Bahan / Keperluan</label>
                                <input type="text" id="tx-expense-desc" placeholder="Contoh: Mentega Wisman, Keju Edam, Selai Nanas" class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm focus:outline-none focus:border-amber-500">
                            </div>
                        </div>

                        <!-- Quantity & Unit Price -->
                        <div class="grid grid-cols-12 gap-3">
                            <div class="col-span-5">
                                <label class="block text-xs font-bold text-stone-600 mb-1">Jumlah (Qty)</label>
                                <div class="flex items-center bg-[#FAF6F0] border border-[#EFE6D8] rounded-2xl overflow-hidden">
                                    <button type="button" onclick="adjustQty(-1)" class="px-3 py-2.5 text-stone-600 hover:bg-amber-100 font-bold">-</button>
                                    <input type="number" id="tx-qty" value="1" min="1" required oninput="calculateTotal()" class="w-full text-center bg-transparent text-sm font-bold text-stone-900 focus:outline-none">
                                    <button type="button" onclick="adjustQty(1)" class="px-3 py-2.5 text-stone-600 hover:bg-amber-100 font-bold">+</button>
                                </div>
                            </div>
                            <div class="col-span-7">
                                <label class="block text-xs font-bold text-stone-600 mb-1">Harga Satuan (Rp)</label>
                                <input type="number" id="tx-price" value="85000" min="0" required oninput="calculateTotal()" class="w-full px-3.5 py-2.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] text-sm font-bold text-stone-900 focus:outline-none focus:border-amber-500">
                                <!-- Price Presets -->
                                <div id="price-preset-chips" class="flex flex-wrap gap-1 mt-1.5">
                                    <button type="button" onclick="setPricePreset(45000)" class="px-2 py-0.5 rounded-lg text-[10px] font-bold bg-stone-100 hover:bg-amber-100 text-stone-700">45.000</button>
                                    <button type="button" onclick="setPricePreset(85000)" class="px-2 py-0.5 rounded-lg text-[10px] font-bold bg-stone-100 hover:bg-amber-100 text-stone-700">85.000</button>
                                    <button type="button" onclick="setPricePreset(155000)" class="px-2 py-0.5 rounded-lg text-[10px] font-bold bg-stone-100 hover:bg-amber-100 text-stone-700">155.000</button>
                                </div>
                            </div>
                        </div>

                        <!-- Total Display Box -->
                        <div class="p-3.5 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] flex items-center justify-between">
                            <span class="text-xs font-bold text-stone-500">Total Nominal</span>
                            <span id="tx-total-preview" class="text-lg font-extrabold text-stone-900">Rp 85.000</span>
                        </div>

                        <button type="submit" id="btn-submit-tx" class="w-full py-3 rounded-2xl gradient-espresso hover:opacity-95 text-amber-200 font-bold text-sm shadow-md transition flex items-center justify-center gap-2">
                            <i data-lucide="save" class="w-4 h-4"></i>
                            <span>Simpan Transaksi</span>
                        </button>
                    </form>
                </div>

                <!-- 2. Pengaturan Gaji & Bagi Hasil Karyawan -->
                <div class="card-artisan rounded-3xl p-5 sm:p-6">
                    <div class="flex items-center justify-between mb-1">
                        <h2 class="font-display text-lg font-bold text-stone-900">Alokasi Gaji Karyawan</h2>
                        <span id="total-percent-badge" class="text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-900">Total: 0%</span>
                    </div>
                    <p class="text-xs text-stone-500 mb-4">Dihitung otomatis dari <b>Laba Bersih</b> bulan aktif. Klik Simpan untuk melihat Struk Gaji DF Sultan.</p>

                    <form id="employee-form" onsubmit="handleEmployeeSubmit(event)" class="space-y-3 mb-4">
                        <input type="hidden" id="edit-emp-id" value="">
                        <div class="grid grid-cols-12 gap-2">
                            <div class="col-span-5">
                                <input type="text" id="emp-name" placeholder="Nama Karyawan" required class="w-full px-3 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-semibold focus:outline-none focus:border-amber-500">
                            </div>
                            <div class="col-span-4">
                                <input type="text" id="emp-role" placeholder="Bagian (Mis: Baker)" class="w-full px-3 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs focus:outline-none focus:border-amber-500">
                            </div>
                            <div class="col-span-3 relative">
                                <input type="number" id="emp-percent" placeholder="%" min="0" max="100" step="0.5" required class="w-full px-2.5 py-2 pr-6 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-bold focus:outline-none focus:border-amber-500">
                                <span class="absolute right-2.5 top-2 text-xs font-bold text-stone-400">%</span>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button type="submit" id="btn-save-emp" class="flex-1 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow-xs transition flex items-center justify-center gap-1.5">
                                <i data-lucide="user-check" class="w-3.5 h-3.5"></i>
                                <span>Simpan & Buat Struk Gaji</span>
                            </button>
                            <button type="button" id="btn-cancel-emp" onclick="resetEmployeeForm()" class="hidden px-3 py-2.5 rounded-xl bg-stone-200 text-stone-700 text-xs font-bold">
                                Batal
                            </button>
                        </div>
                    </form>

                    <!-- Employee List Table -->
                    <div id="employee-list" class="space-y-2.5">
                        <!-- Rendered dynamically -->
                    </div>
                </div>
            </div>

            <!-- RIGHT COLUMN: Transaction History Ledger & Backup Tools -->
            <div class="lg:col-span-7 space-y-6">
                <div class="card-artisan rounded-3xl p-5 sm:p-6">
                    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
                        <div>
                            <h2 class="font-display text-lg font-bold text-stone-900">Riwayat Pembukuan Bulanan</h2>
                            <p id="ledger-period-label" class="text-xs text-stone-500">Menampilkan semua catatan bulan ini</p>
                        </div>

                        <!-- Filter Pills -->
                        <div class="flex flex-wrap items-center gap-1.5 bg-[#FAF6F0] p-1 rounded-2xl border border-[#EFE6D8]">
                            <button type="button" onclick="setFilter('all')" data-filter="all" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-stone-900 text-white transition">Semua</button>
                            <button type="button" onclick="setFilter('income')" data-filter="income" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold text-stone-600 hover:bg-white transition">Pemasukan</button>
                            <button type="button" onclick="setFilter('raw')" data-filter="raw" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold text-stone-600 hover:bg-white transition">Bahan Baku</button>
                            <button type="button" onclick="setFilter('expense')" data-filter="expense" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold text-stone-600 hover:bg-white transition">Pengeluaran</button>
                        </div>
                    </div>

                    <!-- Transactions Table -->
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="border-b border-[#EFE6D8] text-[11px] font-bold uppercase tracking-wider text-stone-400">
                                    <th class="py-3 px-2">Tanggal</th>
                                    <th class="py-3 px-2">Keterangan / Varian</th>
                                    <th class="py-3 px-2 text-center">Qty</th>
                                    <th class="py-3 px-2 text-right">Total</th>
                                    <th class="py-3 px-2 text-right">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="transaction-tbody" class="divide-y divide-[#FAF6F0] text-sm">
                                <!-- Rendered dynamically -->
                            </tbody>
                        </table>
                    </div>

                    <!-- Empty State -->
                    <div id="empty-state" class="hidden py-12 text-center">
                        <div class="w-14 h-14 rounded-3xl bg-[#FAF6F0] text-amber-600 flex items-center justify-center mx-auto mb-3">
                            <i data-lucide="book-open" class="w-6 h-6"></i>
                        </div>
                        <p class="text-sm font-bold text-stone-700">Belum ada transaksi di bulan ini</p>
                        <p class="text-xs text-stone-400 mt-1">Mulai catat penjualan kue kering atau pengeluaran bahan baku di formulir sebelah kiri.</p>
                    </div>
                </div>

                <!-- Offline Backup & Restore Bar -->
                <div class="card-artisan rounded-3xl p-4 sm:p-5 flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-2xl bg-amber-50 text-amber-700 flex items-center justify-center shrink-0">
                            <i data-lucide="hard-drive" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="text-xs font-bold text-stone-800">Cadangan Data Perangkat (.JSON)</h3>
                            <p class="text-[11px] text-stone-500">Simpan file cadangan ke HP/Laptop agar aman saat berganti perangkat</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="downloadBackupJSON()" class="px-3.5 py-2 rounded-xl bg-[#FAF6F0] hover:bg-amber-100 border border-[#EFE6D8] text-xs font-bold text-stone-800 transition">
                            Simpan Backup
                        </button>
                        <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-stone-900 hover:bg-stone-800 text-xs font-bold text-amber-200 transition">
                            Pulihkan Data
                            <input type="file" accept=".json" class="hidden" onchange="restoreBackupJSON(event)">
                        </label>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- ===================================================================== -->
    <!-- MODAL 1: PUSAT NOTA TRANSAKSI (STANDALONE FROM TOP-RIGHT BUTTON)      -->
    <!-- ===================================================================== -->
    <div id="receipt-modal" class="fixed inset-0 z-50 hidden bg-stone-950/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-4xl w-full overflow-hidden shadow-2xl border border-[#EFE6D8] my-auto">
            <div class="grid grid-cols-1 lg:grid-cols-12">

                <!-- Left Panel: Receipt Builder & Selector -->
                <div class="lg:col-span-6 p-5 sm:p-6 bg-[#FAF6F0] border-b lg:border-b-0 lg:border-r border-[#EFE6D8] space-y-4 max-h-[85vh] overflow-y-auto">
                    <div class="flex items-center justify-between">
                        <div>
                            <h3 class="font-display text-lg font-bold text-stone-900">Buat & Cetak Nota</h3>
                            <p class="text-xs text-stone-500">Pilih dari riwayat atau input nota baru</p>
                        </div>
                        <button type="button" onclick="closeReceiptModal()" class="p-2 rounded-xl hover:bg-stone-200 text-stone-600">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>

                    <!-- Load from existing income transaction -->
                    <div>
                        <label class="block text-[11px] font-bold uppercase tracking-wider text-stone-500 mb-1">Ambil dari Riwayat Penjualan Bulan Ini</label>
                        <select id="receipt-history-select" onchange="loadTransactionIntoReceipt(this.value)" class="w-full px-3 py-2 rounded-xl bg-white border border-[#EFE6D8] text-xs font-semibold text-stone-800">
                            <option value="">-- Buat Nota Baru / Pilih Transaksi --</option>
                        </select>
                    </div>

                    <!-- Customer Name & Payment Status -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-xs font-bold text-stone-600 mb-1">Nama Pelanggan / Pemesan</label>
                            <input type="text" id="rcp-customer-input" placeholder="Nama Pelanggan" oninput="syncReceiptPreview()" class="w-full px-3 py-2 rounded-xl bg-white border border-[#EFE6D8] text-xs font-semibold focus:outline-none focus:border-amber-500">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-stone-600 mb-1">Status Pembayaran</label>
                            <select id="rcp-status-input" onchange="syncReceiptPreview()" class="w-full px-3 py-2 rounded-xl bg-white border border-[#EFE6D8] text-xs font-bold text-stone-800 focus:outline-none focus:border-amber-500">
                                <option value="LUNAS">Nota Lunas</option>
                                <option value="BELUM BAYAR">Nota Belum Bayar</option>
                            </select>
                        </div>
                    </div>

                    <!-- Add Item to Receipt -->
                    <div class="p-3.5 rounded-2xl bg-white border border-[#EFE6D8] space-y-2.5">
                        <p class="text-xs font-bold text-stone-800">Tambah Barang ke Nota</p>
                        <div class="grid grid-cols-2 gap-2">
                            <select id="rcp-item-product" onchange="onReceiptProductOrSizeChange()" class="px-2.5 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-bold">
                                <option value="Nastar">Nastar</option>
                                <option value="Kastengel Keju">Kastengel Keju</option>
                                <option value="Lidah Kucing Keju">Lidah Kucing Keju</option>
                                <option value="Thumbprint">Thumbprint</option>
                                <option value="Hampers 3 Toples">Hampers 3 Toples</option>
                                <option value="Hampers 4 Toples">Hampers 4 Toples</option>
                            </select>
                            <select id="rcp-item-size" onchange="onReceiptProductOrSizeChange()" class="px-2.5 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-bold">
                                <option value="250gr">250gr (45.000)</option>
                                <option value="500gr" selected>500gr (85.000)</option>
                                <option value="1kg">1kg (155.000)</option>
                            </select>
                        </div>
                        <div class="grid grid-cols-12 gap-2">
                            <div class="col-span-4">
                                <input type="number" id="rcp-item-qty" value="1" min="1" placeholder="Qty" class="w-full px-2.5 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-bold text-center">
                            </div>
                            <div class="col-span-5">
                                <input type="number" id="rcp-item-price" value="85000" min="0" placeholder="Harga" class="w-full px-2.5 py-2 rounded-xl bg-[#FAF6F0] border border-[#EFE6D8] text-xs font-bold">
                            </div>
                            <div class="col-span-3">
                                <button type="button" onclick="addItemToReceipt()" class="w-full h-full py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold">
                                    + Tambah
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Current Items List in Receipt -->
                    <div>
                        <div class="flex items-center justify-between mb-1.5">
                            <span class="text-xs font-bold text-stone-600">Daftar Barang di Nota</span>
                            <button type="button" onclick="clearReceiptItems()" class="text-[11px] font-bold text-rose-600 hover:underline">Kosongkan</button>
                        </div>
                        <div id="rcp-builder-items" class="space-y-1.5 max-h-36 overflow-y-auto">
                            <!-- Rendered dynamically -->
                        </div>
                    </div>
                </div>

                <!-- Right Panel: Live Receipt Preview & Print/PNG Actions -->
                <div class="lg:col-span-6 p-5 sm:p-6 bg-white flex flex-col justify-between space-y-4">
                    <div id="receipt-printable" class="p-5 rounded-2xl border-2 border-[#EFE6D8] bg-white space-y-4">
                        <!-- Header with DF Sultan Logo -->
                        <div class="flex items-start justify-between border-b-2 border-dashed border-stone-200 pb-3.5">
                            <div class="flex items-center gap-3">
                                <div data-df-logo-slot class="w-13 h-13 rounded-2xl bg-amber-50 border border-amber-200 flex items-center justify-center overflow-hidden shrink-0 p-0.5"></div>
                                <div>
                                    <h4 class="font-display text-xl font-bold text-stone-900 leading-none">DF Sultan</h4>
                                    <p class="text-[11px] text-stone-500 mt-1">Kue Kering & Hampers Premium</p>
                                    <p id="rcp-preview-number" class="text-[10px] font-mono text-stone-400 mt-0.5">NO: INV-001</p>
                                </div>
                            </div>
                            <div class="text-right">
                                <span id="rcp-preview-status-badge" class="inline-block text-[10px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800">NOTA LUNAS</span>
                                <p id="rcp-preview-date" class="text-[11px] text-stone-400 mt-1">-</p>
                            </div>
                        </div>

                        <!-- Customer Row -->
                        <div class="bg-[#FAF6F0] px-3.5 py-2.5 rounded-xl flex items-center justify-between">
                            <span class="text-xs text-stone-500">Kepada Yth:</span>
                            <span id="rcp-preview-customer" class="text-xs font-extrabold text-stone-900">Pelanggan Umum</span>
                        </div>

                        <!-- Items Table -->
                        <div class="space-y-2 min-h-[110px]" id="rcp-preview-items">
                            <!-- Rendered dynamically -->
                        </div>

                        <!-- Total Footer -->
                        <div class="border-t-2 border-dashed border-stone-200 pt-3 flex items-center justify-between">
                            <span class="text-xs font-bold uppercase tracking-wider text-stone-500">Total Pembayaran</span>
                            <span id="rcp-preview-total" class="text-xl font-extrabold text-stone-900">Rp 0</span>
                        </div>

                        <!-- Official Scannable QR & Barcode Section -->
                        <div class="border-t-2 border-dashed border-stone-200 pt-3.5 text-center space-y-2.5">
                            <div class="flex items-center justify-center gap-3 bg-[#FAF6F0] p-2.5 rounded-xl border border-[#EFE6D8]">
                                <canvas id="rcp-preview-qr" width="68" height="68" class="rounded-lg bg-white p-1 border border-stone-200 shrink-0"></canvas>
                                <div class="flex flex-col items-center overflow-hidden">
                                    <canvas id="rcp-preview-barcode" class="max-w-full h-11"></canvas>
                                    <span id="rcp-preview-scan-code" class="text-[9px] font-mono font-bold tracking-widest text-stone-500 mt-0.5">DF-SULTAN-INV-001</span>
                                </div>
                            </div>
                            <div class="space-y-0.5 pt-0.5">
                                <p class="text-xs font-bold text-stone-800">Terima kasih telah berbelanja di DF Sultan</p>
                                <p class="text-[10px] text-stone-500">Simpan Struk ini sebagai tanda pemesanan dan pembayaran yang sah</p>
                            </div>
                        </div>
                    </div>

                    <!-- Receipt Action Buttons -->
                    <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                        <label title="Ganti gambar logo DF Sultan" class="cursor-pointer px-3 py-2 rounded-xl text-xs font-bold text-amber-800 bg-amber-100/80 hover:bg-amber-200 transition">
                            Ganti Logo
                            <input type="file" accept="image/*" class="hidden" onchange="handleLogoUpload(event)">
                        </label>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="downloadReceiptHDImage()" class="flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow-xs transition">
                                <i data-lucide="image" class="w-4 h-4"></i>
                                <span>Simpan Gambar WA (.PNG)</span>
                            </button>
                            <button type="button" onclick="window.print()" class="flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-stone-900 hover:bg-stone-800 text-amber-200 text-xs font-bold transition">
                                <i data-lucide="printer" class="w-4 h-4"></i>
                                <span>Cetak</span>
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: STRUK GAJI KARYAWAN (DF SULTAN DI POJOK KIRI ATAS)            -->
    <!-- ===================================================================== -->
    <div id="salary-slip-modal" class="fixed inset-0 z-50 hidden bg-stone-950/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-[#EFE6D8]">
            <!-- Printable Area -->
            <div id="salary-slip-printable" class="p-6 sm:p-7 bg-white space-y-5">
                <!-- Top Header with DF Sultan on Top-Left -->
                <div class="flex items-start justify-between border-b-2 border-dashed border-stone-200 pb-4">
                    <div>
                        <div class="flex items-center gap-2.5">
                            <div data-df-logo-slot class="w-12 h-12 rounded-xl bg-amber-50 border border-amber-200/80 flex items-center justify-center overflow-hidden shrink-0 p-0.5"></div>
                            <div>
                                <h4 class="font-display text-xl font-bold text-stone-900 tracking-tight leading-none">DF Sultan</h4>
                                <p class="text-[11px] text-stone-500 mt-1">Struk Pembayaran Gaji Karyawan</p>
                            </div>
                        </div>
                    </div>
                    <div class="text-right">
                        <span class="inline-block text-[10px] font-bold uppercase tracking-widest px-2.5 py-1 rounded-full bg-amber-100 text-amber-900">Slip Resmi</span>
                        <p id="slip-date-printed" class="text-[11px] text-stone-400 mt-1">-</p>
                    </div>
                </div>

                <!-- Employee Details (Tanpa Laba Bersih & Persentase Bagi Hasil) -->
                <div class="space-y-2.5 text-xs">
                    <div class="flex justify-between py-1 border-b border-stone-100">
                        <span class="text-stone-500">Periode Pembukuan</span>
                        <span id="slip-period" class="font-bold text-stone-900">-</span>
                    </div>
                    <div class="flex justify-between py-1 border-b border-stone-100">
                        <span class="text-stone-500">Nama Karyawan</span>
                        <span id="slip-emp-name" class="font-extrabold text-stone-900 text-sm">-</span>
                    </div>
                    <div class="flex justify-between py-1 border-b border-stone-100">
                        <span class="text-stone-500">Jabatan / Bagian</span>
                        <span id="slip-emp-role" class="font-semibold text-stone-700">-</span>
                    </div>
                </div>

                <!-- Total Salary Box -->
                <div class="p-4 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] flex items-center justify-between">
                    <div>
                        <p class="text-[11px] font-bold uppercase tracking-wider text-stone-500">Total Gaji Diterima</p>
                        <p class="text-[10px] text-stone-400">Pembayaran resmi karyawan</p>
                    </div>
                    <p id="slip-amount" class="text-xl font-extrabold text-stone-900">Rp 0</p>
                </div>

                <!-- Signature Footer -->
                <div class="pt-2 flex items-center justify-between text-[11px] text-stone-400">
                    <span>Diterbitkan oleh DF Sultan</span>
                    <span class="font-semibold text-stone-600">Tanda Terima Sah</span>
                </div>
            </div>

            <!-- Modal Action Buttons -->
            <div class="bg-[#FAF6F0] px-6 py-4 border-t border-[#EFE6D8] flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="closeSalarySlip()" class="px-3.5 py-2 rounded-xl text-xs font-bold text-stone-600 hover:bg-stone-200 transition">
                        Tutup
                    </button>
                    <label title="Ganti dengan file gambar logo asli Anda" class="cursor-pointer px-2.5 py-2 rounded-xl text-[11px] font-bold text-amber-800 bg-amber-100/80 hover:bg-amber-200 transition">
                        Ganti Logo
                        <input type="file" accept="image/*" class="hidden" onchange="handleLogoUpload(event)">
                    </label>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="downloadSalarySlipPNG()" class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow-xs transition">
                        <i data-lucide="image" class="w-3.5 h-3.5"></i>
                        <span>Simpan Gambar (.PNG)</span>
                    </button>
                    <button type="button" onclick="window.print()" class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-stone-900 hover:bg-stone-800 text-amber-200 text-xs font-bold transition">
                        <i data-lucide="printer" class="w-3.5 h-3.5"></i>
                        <span>Cetak</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast-banner" class="fixed bottom-5 right-5 z-50 hidden transform transition-all duration-300">
        <div class="bg-stone-900 text-amber-200 px-4 py-3 rounded-2xl shadow-xl border border-stone-700 flex items-center gap-2.5 text-xs font-bold">
            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400 shrink-0"></i>
            <span id="toast-message">Tersimpan</span>
        </div>
    </div>

    <script>
        // Storage Keys
        const STORAGE_TX_KEY = 'df_sultan_transactions_v2';
        const STORAGE_EMP_KEY = 'df_sultan_employees_v2';
        const STORAGE_LOGO_KEY = 'df_sultan_custom_logo_v2';

        // Default Vector Logo DF Sultan (Presisi sesuai logo DF Sultan Kastengel)
        const DEFAULT_DF_LOGO_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 320" width="360" height="320">
            <defs>
                <linearGradient id="dfCircleGrad" x1="0.2" y1="0" x2="0.8" y2="1">
                    <stop offset="0%" stop-color="#D97C2B"/>
                    <stop offset="55%" stop-color="#C96A22"/>
                    <stop offset="100%" stop-color="#B85B1A"/>
                </linearGradient>
                <linearGradient id="dfBrushGrad" x1="0" y1="0" x2="1" y2="1">
                    <stop offset="0%" stop-color="#FBE485"/>
                    <stop offset="100%" stop-color="#E8BF56"/>
                </linearGradient>
                <linearGradient id="cakeFrontGrad" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#FDF09A"/>
                    <stop offset="100%" stop-color="#F6D66B"/>
                </linearGradient>
                <linearGradient id="cakeRightGrad" x1="0" y1="0" x2="1" y2="1">
                    <stop offset="0%" stop-color="#F8DC78"/>
                    <stop offset="100%" stop-color="#ECC252"/>
                </linearGradient>
            </defs>

            <!-- Unified Thick Dark Brown Silhouette Backing (#5B311E) -->
            <g fill="#5B311E" stroke="#5B311E" stroke-linejoin="round" stroke-linecap="round">
                <circle cx="192" cy="166" r="108"/>
                <circle cx="232" cy="112" r="28"/>
                <circle cx="272" cy="126" r="27"/>
                <path d="M104 202 C95 154, 128 96, 168 96 C188 96, 188 136, 152 178 C126 208, 108 214, 104 202 Z" fill="none" stroke-width="24"/>
                <path d="M168 96 L282 72 M198 92 L176 168 M160 138 L224 126" fill="none" stroke-width="24"/>
                <polygon points="116,174 208,146 274,168 268,214 176,248 112,222" stroke-width="16"/>
                <text x="214" y="244" text-anchor="middle" font-family="'Brush Script MT', 'Segoe Script', Georgia, cursive" font-style="italic" font-weight="900" font-size="64" stroke-width="20">Sultan</text>
            </g>

            <!-- Inner Orange Circle Body -->
            <circle cx="192" cy="166" r="95" fill="url(#dfCircleGrad)"/>
            <path d="M126 112 A 95 95 0 0 1 258 112" fill="none" stroke="#E6913E" stroke-width="5" stroke-linecap="round" opacity="0.65"/>

            <!-- Brush Letter D & F -->
            <g fill="none" stroke-linecap="round" stroke-linejoin="round">
                <path d="M104 202 C95 154, 128 96, 168 96 C188 96, 188 136, 152 178 C126 208, 108 214, 104 202 Z" stroke="#5B311E" stroke-width="15"/>
                <path d="M168 96 L282 72 M198 92 L176 168 M160 138 L224 126" stroke="#5B311E" stroke-width="15"/>
                <path d="M104 202 C95 154, 128 96, 168 96 C188 96, 188 136, 152 178 C126 208, 108 214, 104 202 Z" stroke="url(#dfBrushGrad)" stroke-width="9"/>
                <path d="M168 96 L282 72 M198 92 L176 168 M160 138 L224 126" stroke="url(#dfBrushGrad)" stroke-width="9"/>
            </g>

            <!-- Googly Cartoon Eyes -->
            <circle cx="232" cy="112" r="23" fill="#5B311E"/>
            <circle cx="232" cy="112" r="19" fill="#FFFFFF"/>
            <circle cx="238" cy="115" r="9.5" fill="#1C1917"/>
            <circle cx="234" cy="111" r="3" fill="#FFFFFF"/>

            <circle cx="272" cy="126" r="22" fill="#5B311E"/>
            <circle cx="272" cy="126" r="18" fill="#FFFFFF"/>
            <circle cx="265" cy="128" r="9" fill="#1C1917"/>
            <circle cx="262" cy="124" r="2.8" fill="#FFFFFF"/>

            <!-- Cheerful Open Mouth -->
            <path d="M226 144 Q244 152 260 146 Q256 168 238 166 Q225 164 226 144 Z" fill="#291A14" stroke="#5B311E" stroke-width="3.5" stroke-linejoin="round"/>
            <path d="M231 146 Q244 152 255 148 Q250 154 236 153 Z" fill="#FFFFFF"/>
            <ellipse cx="242" cy="161" rx="8" ry="4" fill="#E58B8B"/>

            <!-- 3D Kastengel Cake Block -->
            <g stroke="#5B311E" stroke-width="4.5" stroke-linejoin="round">
                <polygon points="116,174 178,196 176,244 112,220" fill="url(#cakeFrontGrad)"/>
                <polygon points="178,196 270,168 265,212 176,244" fill="url(#cakeRightGrad)"/>
                <polygon points="116,174 208,148 270,168 178,196" fill="#E39535"/>
            </g>

            <!-- Grated Cheese Strips -->
            <g fill="#B56834" stroke="#5B311E" stroke-width="2" stroke-linejoin="round">
                <rect x="148" y="166" width="32" height="6.5" rx="2.5" transform="rotate(-15 148 166)"/>
                <rect x="184" y="156" width="32" height="6.5" rx="2.5" transform="rotate(14 184 156)"/>
                <rect x="166" y="177" width="34" height="6.5" rx="2.5" transform="rotate(-6 166 177)"/>
                <rect x="206" y="168" width="32" height="6.5" rx="2.5" transform="rotate(-16 206 168)"/>
                <rect x="188" y="182" width="28" height="6" rx="2.5" transform="rotate(11 188 182)"/>
            </g>

            <!-- White Script "Sultan" -->
            <text x="214" y="244" text-anchor="middle" font-family="'Brush Script MT', 'Segoe Script', Georgia, cursive" font-style="italic" font-weight="900" font-size="64" stroke="#5B311E" stroke-width="11" stroke-linejoin="round" fill="#5B311E">Sultan</text>
            <text x="214" y="244" text-anchor="middle" font-family="'Brush Script MT', 'Segoe Script', Georgia, cursive" font-style="italic" font-weight="900" font-size="64" fill="#FFFFFF">Sultan</text>
        </svg>`;

        const DEFAULT_DF_LOGO_DATA_URL = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(DEFAULT_DF_LOGO_SVG);
        let activeBrandLogoDataUrl = DEFAULT_DF_LOGO_DATA_URL;
        let activeBrandLogoImg = new Image();

        function setBrandLogoSource(dataUrl) {
            activeBrandLogoDataUrl = dataUrl || DEFAULT_DF_LOGO_DATA_URL;
            activeBrandLogoImg = new Image();
            activeBrandLogoImg.src = activeBrandLogoDataUrl;

            document.querySelectorAll('[data-df-logo-slot]').forEach(slot => {
                slot.innerHTML = `<img src="${activeBrandLogoDataUrl}" alt="Logo DF Sultan" class="w-full h-full object-contain">`;
            });
        }

        function initBrandLogo() {
            try {
                const savedLogo = localStorage.getItem(STORAGE_LOGO_KEY);
                setBrandLogoSource(savedLogo || DEFAULT_DF_LOGO_DATA_URL);
            } catch (e) {
                setBrandLogoSource(DEFAULT_DF_LOGO_DATA_URL);
            }
        }

        window.handleLogoUpload = function(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (e) => {
                const img = new Image();
                img.onload = () => {
                    const maxDim = 320;
                    const scale = Math.min(1, maxDim / Math.max(img.width, img.height));
                    const c = document.createElement('canvas');
                    c.width = Math.round(img.width * scale);
                    c.height = Math.round(img.height * scale);
                    const cCtx = c.getContext('2d');
                    cCtx.drawImage(img, 0, 0, c.width, c.height);
                    const compressedDataUrl = c.toDataURL('image/png');

                    try {
                        localStorage.setItem(STORAGE_LOGO_KEY, compressedDataUrl);
                    } catch (err) {
                        console.warn("Logo terlalu besar untuk localStorage, digunakan sesi ini.");
                    }
                    setBrandLogoSource(compressedDataUrl);
                    showToast("Logo DF Sultan berhasil diperbarui pada nota & struk gaji!");
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
            event.target.value = "";
        };

        // Application State
        let transactions = [];
        let employees = [];
        let activeType = 'income';
        let activeFilter = 'all';
        let activeMonth = new Date().toISOString().slice(0, 7);
        let receiptItems = [];
        let activeReceiptMeta = {
            number: 'INV-' + Date.now().toString().slice(-6),
            date: new Date().toISOString().slice(0, 10),
            customer: 'Pelanggan Umum',
            status: 'LUNAS'
        };
        let activeSlipData = null;

        // Size & Price Maps
        const SIZE_PRICE_MAP = {
            '250gr': 45000,
            '500gr': 85000,
            '1kg': 155000
        };

        const HAMPERS_PRICE_MAP = {
            'Hampers 3 Toples': 240000,
            'Hampers 4 Toples': 310000
        };

        // Format Currency IDR
        function formatIDR(num) {
            const n = Math.round(Number(num) || 0);
            const sign = n < 0 ? '-' : '';
            return sign + 'Rp ' + Math.abs(n).toLocaleString('id-ID');
        }

        function formatMonthLabel(ym) {
            if (!ym) return '-';
            const [y, m] = ym.split('-');
            const months = ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'];
            return `${months[parseInt(m, 10) - 1] || m} ${y}`;
        }

        function showToast(msg) {
            const banner = document.getElementById('toast-banner');
            const textEl = document.getElementById('toast-message');
            textEl.textContent = msg;
            banner.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                banner.classList.add('hidden');
            }, 3200);
        }

        // Load & Save Local Storage
        function loadLocalData() {
            try {
                const rawTx = localStorage.getItem(STORAGE_TX_KEY);
                const rawEmp = localStorage.getItem(STORAGE_EMP_KEY);
                transactions = rawTx ? JSON.parse(rawTx) : [];
                employees = rawEmp ? JSON.parse(rawEmp) : [];
            } catch (e) {
                transactions = [];
                employees = [];
            }

            const monthPicker = document.getElementById('month-picker');
            monthPicker.value = activeMonth;
            setDefaultDateForMonth();
            renderAll();
        }

        function saveLocalData() {
            try {
                localStorage.setItem(STORAGE_TX_KEY, JSON.stringify(transactions));
                localStorage.setItem(STORAGE_EMP_KEY, JSON.stringify(employees));
            } catch (e) {
                showToast("Peringatan: Penyimpanan browser penuh.");
            }
        }

        function setDefaultDateForMonth() {
            const today = new Date().toISOString().slice(0, 10);
            const txDateEl = document.getElementById('tx-date');
            if (today.startsWith(activeMonth)) {
                txDateEl.value = today;
            } else {
                txDateEl.value = `${activeMonth}-01`;
            }
        }

        // Month Navigation
        window.handleMonthChange = function() {
            const val = document.getElementById('month-picker').value;
            if (val) {
                activeMonth = val;
                setDefaultDateForMonth();
                renderAll();
            }
        };

        window.shiftMonth = function(delta) {
            const [y, m] = activeMonth.split('-').map(Number);
            const d = new Date(y, m - 1 + delta, 1);
            const nextYm = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
            activeMonth = nextYm;
            document.getElementById('month-picker').value = activeMonth;
            setDefaultDateForMonth();
            renderAll();
        };

        // Transaction Type Switching & Product/Size Presets
        window.setTransactionType = function(type) {
            activeType = type;
            const tabInc = document.getElementById('tab-income');
            const tabExp = document.getElementById('tab-expense');
            const incFields = document.getElementById('income-fields');
            const expFields = document.getElementById('expense-fields');
            const pricePresets = document.getElementById('price-preset-chips');

            if (type === 'income') {
                tabInc.className = "py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 bg-emerald-600 text-white shadow-xs";
                tabExp.className = "py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-stone-600 hover:bg-white";
                incFields.classList.remove('hidden');
                expFields.classList.add('hidden');
                pricePresets.classList.remove('hidden');
                onProductChange();
            } else {
                tabExp.className = "py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 bg-rose-600 text-white shadow-xs";
                tabInc.className = "py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-1.5 text-stone-600 hover:bg-white";
                expFields.classList.remove('hidden');
                incFields.classList.add('hidden');
                pricePresets.classList.add('hidden');
                if (!document.getElementById('edit-tx-id').value) {
                    document.getElementById('tx-price').value = 50000;
                    calculateTotal();
                }
            }
        };

        window.quickPickProduct = function(productName) {
            document.getElementById('tx-product').value = productName;
            onProductChange();
        };

        window.onProductChange = function() {
            const product = document.getElementById('tx-product').value;
            if (HAMPERS_PRICE_MAP[product]) {
                document.getElementById('tx-price').value = HAMPERS_PRICE_MAP[product];
                calculateTotal();
            } else {
                const currentSize = document.getElementById('tx-size').value || '500gr';
                selectSizePreset(currentSize, SIZE_PRICE_MAP[currentSize] || 85000);
            }
        };

        window.selectSizePreset = function(sizeLabel, autoPrice) {
            document.getElementById('tx-size').value = sizeLabel;
            document.querySelectorAll('.size-preset-btn').forEach(btn => {
                if (btn.dataset.sizeBtn === sizeLabel) {
                    btn.className = "size-preset-btn py-2 px-2 rounded-xl text-xs font-bold border border-amber-500 bg-amber-50 text-amber-900 transition";
                } else {
                    btn.className = "size-preset-btn py-2 px-2 rounded-xl text-xs font-bold border border-[#EFE6D8] bg-[#FAF6F0] text-stone-700 hover:border-amber-500 transition";
                }
            });

            const product = document.getElementById('tx-product').value;
            if (!HAMPERS_PRICE_MAP[product]) {
                document.getElementById('tx-price').value = autoPrice;
            }
            calculateTotal();
        };

        window.setPricePreset = function(val) {
            document.getElementById('tx-price').value = val;
            calculateTotal();
        };

        window.adjustQty = function(delta) {
            const qtyEl = document.getElementById('tx-qty');
            const nextVal = Math.max(1, (parseInt(qtyEl.value, 10) || 1) + delta);
            qtyEl.value = nextVal;
            calculateTotal();
        };

        window.calculateTotal = function() {
            const qty = Math.max(1, parseInt(document.getElementById('tx-qty').value, 10) || 1);
            const price = Math.max(0, parseFloat(document.getElementById('tx-price').value) || 0);
            document.getElementById('tx-total-preview').textContent = formatIDR(qty * price);
        };

        // Submit Transaction (Create or Update)
        window.handleTransactionSubmit = function(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-tx-id').value;
            const date = document.getElementById('tx-date').value;
            const qty = Math.max(1, parseInt(document.getElementById('tx-qty').value, 10) || 1);
            const unitPrice = Math.max(0, parseFloat(document.getElementById('tx-price').value) || 0);
            const total = qty * unitPrice;

            let txObj = {
                id: editId || ('tx_' + Date.now()),
                type: activeType,
                date: date,
                month: date.slice(0, 7),
                qty: qty,
                unitPrice: unitPrice,
                total: total
            };

            if (activeType === 'income') {
                const product = document.getElementById('tx-product').value;
                const size = HAMPERS_PRICE_MAP[product] ? 'Paket' : (document.getElementById('tx-size').value || '500gr');
                const customer = document.getElementById('tx-customer').value.trim();
                txObj.product = product;
                txObj.size = size;
                txObj.customer = customer;
                txObj.category = 'Penjualan';
                txObj.title = `${product} (${size})${customer ? ' — ' + customer : ''}`;
            } else {
                const category = document.getElementById('tx-expense-category').value;
                const desc = document.getElementById('tx-expense-desc').value.trim() || category;
                txObj.category = category;
                txObj.title = desc;
            }

            if (editId) {
                const idx = transactions.findIndex(t => t.id === editId);
                if (idx !== -1) transactions[idx] = txObj;
                showToast("Transaksi berhasil diperbarui!");
            } else {
                transactions.unshift(txObj);
                showToast("Transaksi berhasil disimpan!");
            }

            if (txObj.month !== activeMonth) {
                activeMonth = txObj.month;
                document.getElementById('month-picker').value = activeMonth;
            }

            saveLocalData();
            resetTransactionForm();
            renderAll();
        };

        window.editTransaction = function(id) {
            const tx = transactions.find(t => t.id === id);
            if (!tx) return;

            document.getElementById('edit-tx-id').value = tx.id;
            document.getElementById('form-title').textContent = "Edit Transaksi";
            document.getElementById('btn-cancel-edit').classList.remove('hidden');
            document.getElementById('btn-submit-tx').innerHTML = `<i data-lucide="check" class="w-4 h-4"></i><span>Simpan Perubahan</span>`;

            setTransactionType(tx.type);
            document.getElementById('tx-date').value = tx.date;
            document.getElementById('tx-qty').value = tx.qty;
            document.getElementById('tx-price').value = tx.unitPrice;

            if (tx.type === 'income') {
                document.getElementById('tx-product').value = tx.product || 'Nastar';
                if (tx.size && SIZE_PRICE_MAP[tx.size]) {
                    selectSizePreset(tx.size, tx.unitPrice);
                }
                document.getElementById('tx-customer').value = tx.customer || '';
            } else {
                document.getElementById('tx-expense-category').value = tx.category || 'Bahan Baku';
                document.getElementById('tx-expense-desc').value = tx.title || '';
            }

            calculateTotal();
            lucide.createIcons();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        window.deleteTransaction = function(id) {
            transactions = transactions.filter(t => t.id !== id);
            saveLocalData();
            renderAll();
            showToast("Catatan transaksi dihapus.");
        };

        window.resetTransactionForm = function() {
            document.getElementById('edit-tx-id').value = '';
            document.getElementById('form-title').textContent = "Catat Transaksi";
            document.getElementById('btn-cancel-edit').classList.add('hidden');
            document.getElementById('btn-submit-tx').innerHTML = `<i data-lucide="save" class="w-4 h-4"></i><span>Simpan Transaksi</span>`;
            document.getElementById('tx-customer').value = '';
            document.getElementById('tx-expense-desc').value = '';
            document.getElementById('tx-qty').value = 1;
            setDefaultDateForMonth();
            if (activeType === 'income') {
                onProductChange();
            } else {
                document.getElementById('tx-price').value = 50000;
                calculateTotal();
            }
            lucide.createIcons();
        };

        // Filter Ledger
        window.setFilter = function(f) {
            activeFilter = f;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === f) {
                    btn.className = "filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-stone-900 text-white transition";
                } else {
                    btn.className = "filter-btn px-3 py-1.5 rounded-xl text-xs font-bold text-stone-600 hover:bg-white transition";
                }
            });
            renderTransactionsTable();
        };

        // Employee Salary & Slip Logic
        window.handleEmployeeSubmit = function(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-emp-id').value;
            const name = document.getElementById('emp-name').value.trim();
            const role = document.getElementById('emp-role').value.trim() || 'Tim Produksi';
            const percent = Math.max(0, Math.min(100, parseFloat(document.getElementById('emp-percent').value) || 0));

            if (!name) return;

            let empObj = {
                id: editId || ('emp_' + Date.now()),
                name,
                role,
                percent
            };

            if (editId) {
                const idx = employees.findIndex(emp => emp.id === editId);
                if (idx !== -1) employees[idx] = empObj;
            } else {
                employees.push(empObj);
            }

            saveLocalData();
            resetEmployeeForm();
            renderAll();
            openSalarySlip(empObj.id);
        };

        window.editEmployee = function(id) {
            const emp = employees.find(e => e.id === id);
            if (!emp) return;
            document.getElementById('edit-emp-id').value = emp.id;
            document.getElementById('emp-name').value = emp.name;
            document.getElementById('emp-role').value = emp.role;
            document.getElementById('emp-percent').value = emp.percent;
            document.getElementById('btn-save-emp').innerHTML = `<i data-lucide="check" class="w-3.5 h-3.5"></i><span>Update & Buat Struk</span>`;
            document.getElementById('btn-cancel-emp').classList.remove('hidden');
            lucide.createIcons();
        };

        window.deleteEmployee = function(id) {
            employees = employees.filter(e => e.id !== id);
            saveLocalData();
            renderAll();
            showToast("Data karyawan dihapus.");
        };

        window.resetEmployeeForm = function() {
            document.getElementById('edit-emp-id').value = '';
            document.getElementById('emp-name').value = '';
            document.getElementById('emp-role').value = '';
            document.getElementById('emp-percent').value = '';
            document.getElementById('btn-save-emp').innerHTML = `<i data-lucide="user-check" class="w-3.5 h-3.5"></i><span>Simpan & Buat Struk Gaji</span>`;
            document.getElementById('btn-cancel-emp').classList.add('hidden');
            lucide.createIcons();
        };

        function getMonthlyMetrics() {
            const monthTxs = transactions.filter(t => t.month === activeMonth);
            let income = 0;
            let soldQty = 0;
            let rawCost = 0;
            let packCost = 0;
            let opsCost = 0;

            monthTxs.forEach(t => {
                if (t.type === 'income') {
                    income += t.total;
                    soldQty += t.qty;
                } else {
                    if (t.category === 'Bahan Baku') rawCost += t.total;
                    else if (t.category === 'Kemasan') packCost += t.total;
                    else opsCost += t.total;
                }
            });

            const hpp = rawCost + packCost;
            const totalExpense = hpp + opsCost;
            const grossProfit = income - hpp;
            const netProfit = grossProfit - opsCost;

            return { monthTxs, income, soldQty, rawCost, packCost, opsCost, hpp, totalExpense, grossProfit, netProfit };
        }

        // Render All UI Sections
        function renderAll() {
            const m = getMonthlyMetrics();

            // Summary Cards
            document.getElementById('stat-income').textContent = formatIDR(m.income);
            document.getElementById('stat-income-sub').textContent = `${m.soldQty} toples / paket terjual`;

            document.getElementById('stat-expense').textContent = formatIDR(m.totalExpense);
            document.getElementById('stat-expense-sub').textContent = `HPP: ${formatIDR(m.hpp)} • Ops: ${formatIDR(m.opsCost)}`;

            document.getElementById('stat-gross').textContent = formatIDR(m.grossProfit);
            document.getElementById('stat-net').textContent = formatIDR(m.netProfit);

            // Category Breakdown
            document.getElementById('cat-raw-total').textContent = formatIDR(m.rawCost);
            document.getElementById('cat-pack-total').textContent = formatIDR(m.packCost);
            document.getElementById('cat-ops-total').textContent = formatIDR(m.opsCost);

            // Proportion Bar
            const base = Math.max(m.income, m.totalExpense, 1);
            const hppPct = Math.min(100, Math.round((m.hpp / base) * 100));
            const opsPct = Math.min(100 - hppPct, Math.round((m.opsCost / base) * 100));
            const netPct = m.netProfit > 0 ? Math.max(0, 100 - hppPct - opsPct) : 0;

            document.getElementById('bar-hpp').style.width = `${hppPct}%`;
            document.getElementById('bar-ops').style.width = `${opsPct}%`;
            document.getElementById('bar-net').style.width = `${netPct}%`;

            // Render Employees
            renderEmployees(m.netProfit);

            // Render Table
            document.getElementById('ledger-period-label').textContent = `Periode ${formatMonthLabel(activeMonth)} (${m.monthTxs.length} catatan)`;
            renderTransactionsTable();
            lucide.createIcons();
        }

        function renderEmployees(netProfit) {
            const container = document.getElementById('employee-list');
            const totalPct = employees.reduce((acc, e) => acc + (Number(e.percent) || 0), 0);
            document.getElementById('total-percent-badge').textContent = `Total: ${totalPct}%`;

            const effectiveNet = Math.max(0, netProfit);
            let totalAllocated = 0;

            if (employees.length === 0) {
                container.innerHTML = `<p class="text-xs text-stone-400 text-center py-3">Belum ada karyawan terdaftar. Tambahkan di atas untuk pembagian gaji otomatis.</p>`;
                document.getElementById('stat-net-owner').textContent = `Sisa Pemilik: ${formatIDR(netProfit)}`;
                return;
            }

            container.innerHTML = employees.map(emp => {
                const salary = Math.round((effectiveNet * emp.percent) / 100);
                totalAllocated += salary;
                return `
                    <div class="p-3 rounded-2xl bg-[#FAF6F0] border border-[#EFE6D8] flex items-center justify-between gap-2">
                        <div>
                            <div class="flex items-center gap-1.5">
                                <span class="text-xs font-extrabold text-stone-900">${emp.name}</span>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-200/80 text-amber-950">${emp.percent}%</span>
                            </div>
                            <p class="text-[11px] text-stone-500">${emp.role} • <b class="text-stone-800">${formatIDR(salary)}</b></p>
                        </div>
                        <div class="flex items-center gap-1">
                            <button type="button" onclick="openSalarySlip('${emp.id}')" title="Lihat Struk Gaji DF Sultan" class="p-1.5 rounded-xl bg-amber-100 text-amber-800 hover:bg-amber-200 transition">
                                <i data-lucide="receipt" class="w-3.5 h-3.5"></i>
                            </button>
                            <button type="button" onclick="editEmployee('${emp.id}')" title="Edit Karyawan" class="p-1.5 rounded-xl hover:bg-stone-200 text-stone-600 transition">
                                <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                            </button>
                            <button type="button" onclick="deleteEmployee('${emp.id}')" title="Hapus" class="p-1.5 rounded-xl hover:bg-rose-100 text-rose-600 transition">
                                <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            const ownerRemaining = netProfit - totalAllocated;
            document.getElementById('stat-net-owner').textContent = `Sisa Pemilik: ${formatIDR(ownerRemaining)}`;
        }

        function renderTransactionsTable() {
            const tbody = document.getElementById('transaction-tbody');
            const emptyState = document.getElementById('empty-state');

            let list = transactions.filter(t => t.month === activeMonth);
            if (activeFilter === 'income') list = list.filter(t => t.type === 'income');
            else if (activeFilter === 'expense') list = list.filter(t => t.type === 'expense');
            else if (activeFilter === 'raw') list = list.filter(t => t.type === 'expense' && t.category === 'Bahan Baku');

            list.sort((a, b) => b.date.localeCompare(a.date));

            if (list.length === 0) {
                tbody.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            tbody.innerHTML = list.map(tx => {
                const isInc = tx.type === 'income';
                const badgeClass = isInc
                    ? 'bg-emerald-50 text-emerald-700 border-emerald-200/70'
                    : (tx.category === 'Bahan Baku'
                        ? 'bg-amber-50 text-amber-800 border-amber-200/70'
                        : 'bg-rose-50 text-rose-700 border-rose-200/70');

                return `
                    <tr class="hover:bg-[#FAF6F0]/70 transition">
                        <td class="py-3 px-2 text-xs font-medium text-stone-500 whitespace-nowrap">${tx.date}</td>
                        <td class="py-3 px-2">
                            <p class="text-xs font-bold text-stone-900">${tx.title}</p>
                            <span class="inline-block mt-0.5 text-[10px] font-bold px-2 py-0.5 rounded-full border ${badgeClass}">
                                ${isInc ? 'Pemasukan' : tx.category}
                            </span>
                        </td>
                        <td class="py-3 px-2 text-center text-xs font-bold text-stone-700">${tx.qty}</td>
                        <td class="py-3 px-2 text-right text-xs font-extrabold whitespace-nowrap ${isInc ? 'text-emerald-700' : 'text-rose-700'}">
                            ${isInc ? '+' : '-'}${formatIDR(tx.total)}
                        </td>
                        <td class="py-3 px-2 text-right whitespace-nowrap">
                            <div class="inline-flex items-center gap-1">
                                <button type="button" onclick="editTransaction('${tx.id}')" title="Edit" class="p-1.5 rounded-lg hover:bg-amber-100 text-stone-600 hover:text-amber-900 transition">
                                    <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                                </button>
                                <button type="button" onclick="deleteTransaction('${tx.id}')" title="Hapus" class="p-1.5 rounded-lg hover:bg-rose-100 text-stone-400 hover:text-rose-600 transition">
                                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            }).join('');

            lucide.createIcons();
        }

        // =====================================================================
        // SALARY SLIP MODAL & PNG EXPORT (TANPA LABA BERSIH & PERSENTASE)
        // =====================================================================
        window.openSalarySlip = function(empId) {
            const emp = employees.find(e => e.id === empId);
            if (!emp) return;

            const m = getMonthlyMetrics();
            const effectiveNet = Math.max(0, m.netProfit);
            const salary = Math.round((effectiveNet * emp.percent) / 100);
            const todayStr = new Date().toLocaleDateString('id-ID', { day: '2-digit', month: 'short', year: 'numeric' });

            activeSlipData = {
                empName: emp.name,
                empRole: emp.role,
                period: formatMonthLabel(activeMonth),
                salary: salary,
                printedDate: todayStr
            };

            document.getElementById('slip-date-printed').textContent = todayStr;
            document.getElementById('slip-period').textContent = activeSlipData.period;
            document.getElementById('slip-emp-name').textContent = activeSlipData.empName;
            document.getElementById('slip-emp-role').textContent = activeSlipData.empRole;
            document.getElementById('slip-amount').textContent = formatIDR(activeSlipData.salary);

            document.getElementById('salary-slip-modal').classList.remove('hidden');
            lucide.createIcons();
        };

        window.closeSalarySlip = function() {
            document.getElementById('salary-slip-modal').classList.add('hidden');
        };

        window.downloadSalarySlipPNG = function() {
            if (!activeSlipData) return;

            const canvas = document.createElement('canvas');
            canvas.width = 720;
            canvas.height = 560;
            const ctx = canvas.getContext('2d');

            // Background
            ctx.fillStyle = '#FFFFFF';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Top Brand Bar
            ctx.fillStyle = '#2D1F18';
            ctx.fillRect(0, 0, canvas.width, 108);

            // Logo DF Sultan di Pojok Kiri Atas Struk Gaji
            drawRoundRect(ctx, 32, 16, 76, 76, 18);
            ctx.fillStyle = '#FFFBEB';
            ctx.fill();
            ctx.strokeStyle = '#FCD34D';
            ctx.lineWidth = 2;
            ctx.stroke();

            if (activeBrandLogoImg && activeBrandLogoImg.complete && activeBrandLogoImg.naturalWidth > 0) {
                ctx.save();
                drawRoundRect(ctx, 36, 20, 68, 68, 14);
                ctx.clip();
                ctx.drawImage(activeBrandLogoImg, 36, 20, 68, 68);
                ctx.restore();
            }

            // DF Sultan Title on Top-Left
            ctx.fillStyle = '#FCD34D';
            ctx.font = 'bold 28px Georgia, serif';
            ctx.fillText('DF Sultan', 124, 52);

            ctx.fillStyle = '#E7E5E4';
            ctx.font = '14px sans-serif';
            ctx.fillText('Struk Pembayaran Gaji Karyawan', 124, 78);

            ctx.fillStyle = '#FDE68A';
            ctx.font = 'bold 14px sans-serif';
            ctx.textAlign = 'right';
            ctx.fillText(`Tanggal: ${activeSlipData.printedDate}`, canvas.width - 36, 60);
            ctx.textAlign = 'left';

            // Slip Details (Tanpa Laba Bersih & Persentase Bagi Hasil)
            const rows = [
                ['Periode Pembukuan', activeSlipData.period],
                ['Nama Karyawan', activeSlipData.empName],
                ['Bagian / Posisi', activeSlipData.empRole]
            ];

            let y = 165;
            rows.forEach(([label, val]) => {
                ctx.fillStyle = '#78716C';
                ctx.font = '18px sans-serif';
                ctx.fillText(label, 40, y);

                ctx.fillStyle = '#1C1917';
                ctx.font = 'bold 19px sans-serif';
                ctx.textAlign = 'right';
                ctx.fillText(val, canvas.width - 40, y);
                ctx.textAlign = 'left';

                ctx.strokeStyle = '#F5F5F4';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.moveTo(40, y + 18);
                ctx.lineTo(canvas.width - 40, y + 18);
                ctx.stroke();

                y += 62;
            });

            // Total Box
            drawRoundRect(ctx, 36, y + 10, canvas.width - 72, 100, 20);
            ctx.fillStyle = '#FAF6F0';
            ctx.fill();
            ctx.strokeStyle = '#EFE6D8';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.fillStyle = '#78716C';
            ctx.font = 'bold 15px sans-serif';
            ctx.fillText('TOTAL GAJI DITERIMA', 60, y + 50);

            ctx.fillStyle = '#1C1917';
            ctx.font = 'bold 30px sans-serif';
            ctx.textAlign = 'right';
            ctx.fillText(formatIDR(activeSlipData.salary), canvas.width - 60, y + 72);
            ctx.textAlign = 'left';

            // Footer
            ctx.fillStyle = '#A8A29E';
            ctx.font = '14px sans-serif';
            ctx.fillText('Dokumen resmi DF Sultan Management', 40, canvas.height - 32);

            const link = document.createElement('a');
            link.download = `Struk_Gaji_${activeSlipData.empName.replace(/\s+/g, '_')}_${activeMonth}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();
            showToast("Struk gaji berhasil disimpan sebagai gambar!");
        };

        // =====================================================================
        // STANDALONE RECEIPT / NOTA TRANSAKSI & HD WA E-RECEIPT PNG
        // =====================================================================
        window.openStandaloneReceiptCenter = function() {
            const select = document.getElementById('receipt-history-select');
            const monthIncomes = transactions.filter(t => t.month === activeMonth && t.type === 'income');

            select.innerHTML = `<option value="">-- Buat Nota Baru / Pilih Transaksi --</option>` +
                monthIncomes.map(t => `<option value="${t.id}">${t.date} • ${t.title} (${formatIDR(t.total)})</option>`).join('');

            if (receiptItems.length === 0) {
                activeReceiptMeta = {
                    number: 'INV-' + Date.now().toString().slice(-6),
                    date: new Date().toISOString().slice(0, 10),
                    customer: document.getElementById('rcp-customer-input').value || 'Pelanggan Umum',
                    status: document.getElementById('rcp-status-input').value || 'LUNAS'
                };
            }

            syncReceiptPreview();
            document.getElementById('receipt-modal').classList.remove('hidden');
            lucide.createIcons();
        };

        window.closeReceiptModal = function() {
            document.getElementById('receipt-modal').classList.add('hidden');
        };

        window.loadTransactionIntoReceipt = function(txId) {
            if (!txId) return;
            const tx = transactions.find(t => t.id === txId);
            if (!tx) return;

            activeReceiptMeta = {
                number: 'INV-' + tx.id.slice(-6).toUpperCase(),
                date: tx.date,
                customer: tx.customer || 'Pelanggan Umum',
                status: 'LUNAS'
            };

            document.getElementById('rcp-customer-input').value = activeReceiptMeta.customer;
            document.getElementById('rcp-status-input').value = 'LUNAS';

            receiptItems = [{
                product: tx.product || tx.title,
                size: tx.size || '500gr',
                qty: tx.qty,
                price: tx.unitPrice
            }];

            syncReceiptPreview();
        };

        window.onReceiptProductOrSizeChange = function() {
            const prod = document.getElementById('rcp-item-product').value;
            const size = document.getElementById('rcp-item-size').value;
            if (HAMPERS_PRICE_MAP[prod]) {
                document.getElementById('rcp-item-price').value = HAMPERS_PRICE_MAP[prod];
            } else {
                document.getElementById('rcp-item-price').value = SIZE_PRICE_MAP[size] || 85000;
            }
        };

        window.addItemToReceipt = function() {
            const product = document.getElementById('rcp-item-product').value;
            const size = HAMPERS_PRICE_MAP[product] ? 'Paket' : document.getElementById('rcp-item-size').value;
            const qty = Math.max(1, parseInt(document.getElementById('rcp-item-qty').value, 10) || 1);
            const price = Math.max(0, parseFloat(document.getElementById('rcp-item-price').value) || 0);

            receiptItems.push({ product, size, qty, price });
            syncReceiptPreview();
        };

        window.removeReceiptItem = function(idx) {
            receiptItems.splice(idx, 1);
            syncReceiptPreview();
        };

        window.clearReceiptItems = function() {
            receiptItems = [];
            syncReceiptPreview();
        };

        window.syncReceiptPreview = function() {
            const customerVal = document.getElementById('rcp-customer-input').value.trim() || 'Pelanggan Umum';
            const statusVal = document.getElementById('rcp-status-input').value;

            activeReceiptMeta.customer = customerVal;
            activeReceiptMeta.status = statusVal;

            document.getElementById('rcp-preview-number').textContent = `NO: ${activeReceiptMeta.number}`;
            document.getElementById('rcp-preview-date').textContent = activeReceiptMeta.date;
            document.getElementById('rcp-preview-customer').textContent = customerVal;

            const badge = document.getElementById('rcp-preview-status-badge');
            if (statusVal === 'LUNAS') {
                badge.textContent = 'NOTA LUNAS';
                badge.className = 'inline-block text-[10px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800';
            } else {
                badge.textContent = 'BELUM BAYAR';
                badge.className = 'inline-block text-[10px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-full bg-amber-100 text-amber-800';
            }

            const builderList = document.getElementById('rcp-builder-items');
            const previewList = document.getElementById('rcp-preview-items');

            if (receiptItems.length === 0) {
                builderList.innerHTML = `<p class="text-[11px] text-stone-400 italic">Belum ada item ditambahkan.</p>`;
                previewList.innerHTML = `<p class="text-xs text-stone-400 text-center py-8">Tambahkan barang di panel sebelah kiri untuk menampilkan rincian nota.</p>`;
                document.getElementById('rcp-preview-total').textContent = 'Rp 0';
                return;
            }

            let grandTotal = 0;

            builderList.innerHTML = receiptItems.map((it, idx) => `
                <div class="flex items-center justify-between bg-white px-3 py-1.5 rounded-xl border border-[#EFE6D8] text-xs">
                    <span class="font-semibold text-stone-800 truncate">${it.qty}x ${it.product} (${it.size})</span>
                    <button type="button" onclick="removeReceiptItem(${idx})" class="text-rose-500 hover:text-rose-700 font-bold ml-2">Hapus</button>
                </div>
            `).join('');

            previewList.innerHTML = receiptItems.map(it => {
                const sub = it.qty * it.price;
                grandTotal += sub;
                return `
                    <div class="flex items-start justify-between text-xs py-1.5 border-b border-stone-100">
                        <div>
                            <p class="font-bold text-stone-900">${it.product} <span class="text-stone-500 font-normal">(${it.size})</span></p>
                            <p class="text-[11px] text-stone-500">${it.qty} x ${formatIDR(it.price)}</p>
                        </div>
                        <span class="font-extrabold text-stone-900">${formatIDR(sub)}</span>
                    </div>
                `;
            }).join('');

            document.getElementById('rcp-preview-total').textContent = formatIDR(grandTotal);
            renderOfficialReceiptCodes(grandTotal);
        };

        // Build Official Scannable Payload (QR Code + Code-128 Barcode)
        function buildOfficialScanPayload(totalAmount) {
            const cleanInv = (activeReceiptMeta.number || 'INV-001').replace(/[^A-Z0-9-]/gi, '');
            const cleanCust = (activeReceiptMeta.customer || 'UMUM').toUpperCase().replace(/[^A-Z0-9 ]/g, '').slice(0, 18);
            return {
                barcodeText: `DFSULTAN-${cleanInv}-${activeReceiptMeta.status === 'LUNAS' ? 'LUNAS' : 'PENDING'}`,
                qrText: `TRANSAKSI RESMI DF SULTAN | NO: ${activeReceiptMeta.number} | TGL: ${activeReceiptMeta.date} | PEMESAN: ${cleanCust} | TOTAL: ${formatIDR(totalAmount)} | STATUS: ${activeReceiptMeta.status}`
            };
        }

        function drawQRCodeToCanvas(canvas, text, size) {
            if (!canvas) return;
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#FFFFFF';
            ctx.fillRect(0, 0, size, size);

            if (typeof qrcode === 'function') {
                const qr = qrcode(0, 'M');
                qr.addData(text);
                qr.make();
                const count = qr.getModuleCount();
                const pad = 4;
                const cellSize = (size - pad * 2) / count;
                ctx.fillStyle = '#1C1917';
                for (let r = 0; r < count; r++) {
                    for (let c = 0; c < count; c++) {
                        if (qr.isDark(r, c)) {
                            ctx.fillRect(
                                Math.round(pad + c * cellSize),
                                Math.round(pad + r * cellSize),
                                Math.ceil(cellSize),
                                Math.ceil(cellSize)
                            );
                        }
                    }
                }
            }
        }

        function drawBarcodeToCanvas(canvas, codeText, barHeight) {
            if (!canvas) return;
            if (typeof JsBarcode === 'function') {
                try {
                    JsBarcode(canvas, codeText, {
                        format: 'CODE128',
                        lineColor: '#1C1917',
                        background: '#FFFFFF',
                        width: 1.6,
                        height: barHeight,
                        displayValue: false,
                        margin: 4
                    });
                } catch (e) {
                    console.warn('Barcode fallback:', e);
                }
            }
        }

        function renderOfficialReceiptCodes(grandTotal) {
            const payload = buildOfficialScanPayload(grandTotal);
            const scanLabel = document.getElementById('rcp-preview-scan-code');
            if (scanLabel) scanLabel.textContent = payload.barcodeText;

            drawQRCodeToCanvas(document.getElementById('rcp-preview-qr'), payload.qrText, 68);
            drawBarcodeToCanvas(document.getElementById('rcp-preview-barcode'), payload.barcodeText, 38);
        }

        // Helper for Canvas Rounded Rectangles
        function drawRoundRect(ctx, x, y, width, height, radius) {
            ctx.beginPath();
            ctx.moveTo(x + radius, y);
            ctx.lineTo(x + width - radius, y);
            ctx.quadraticCurveTo(x + width, y, x + width, y + radius);
            ctx.lineTo(x + width, y + height - radius);
            ctx.quadraticCurveTo(x + width, y + height, x + width - radius, y + height);
            ctx.lineTo(x + radius, y + height);
            ctx.quadraticCurveTo(x, y + height, x, y + height - radius);
            ctx.lineTo(x, y + radius);
            ctx.quadraticCurveTo(x, y, x + radius, y);
            ctx.closePath();
        }

        // HD Portrait E-Receipt Image Generator for WhatsApp
        window.downloadReceiptHDImage = function() {
            const items = receiptItems.length > 0 ? receiptItems : [{ product: 'Kue Kering DF Sultan', size: '500gr', qty: 1, price: 85000 }];
            const grandTotal = items.reduce((s, it) => s + (it.qty * it.price), 0);

            const canvas = document.createElement('canvas');
            const itemRowHeight = 86;
            canvas.width = 900;
            canvas.height = 840 + (items.length * itemRowHeight);
            const ctx = canvas.getContext('2d');

            // Warm Luxury Background
            ctx.fillStyle = '#FAF6F0';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Outer Gold Accent Frame
            const cardX = 44;
            const cardY = 44;
            const cardW = canvas.width - 88;
            const cardH = canvas.height - 88;

            drawRoundRect(ctx, cardX, cardY, cardW, cardH, 36);
            ctx.fillStyle = '#FFFFFF';
            ctx.fill();
            ctx.strokeStyle = '#E5D3B3';
            ctx.lineWidth = 3;
            ctx.stroke();

            // Top Royal Espresso Header Banner
            ctx.save();
            drawRoundRect(ctx, cardX, cardY, cardW, 185, 36);
            ctx.clip();
            const headerGrad = ctx.createLinearGradient(cardX, cardY, cardX + cardW, cardY + 185);
            headerGrad.addColorStop(0, '#2D1F18');
            headerGrad.addColorStop(1, '#4A3327');
            ctx.fillStyle = headerGrad;
            ctx.fillRect(cardX, cardY, cardW, 185);
            // Flatten bottom corners of banner
            ctx.fillRect(cardX, cardY + 140, cardW, 45);
            ctx.restore();

            // Gold Accent Line below Header
            ctx.fillStyle = '#D97706';
            ctx.fillRect(cardX, cardY + 185, cardW, 6);

            // Logo DF Sultan di Header Nota
            const iconBoxX = cardX + 46;
            const iconBoxY = cardY + 34;
            drawRoundRect(ctx, iconBoxX, iconBoxY, 96, 96, 22);
            ctx.fillStyle = '#FFFBEB';
            ctx.fill();
            ctx.strokeStyle = '#FCD34D';
            ctx.lineWidth = 2.5;
            ctx.stroke();

            if (activeBrandLogoImg && activeBrandLogoImg.complete && activeBrandLogoImg.naturalWidth > 0) {
                ctx.save();
                drawRoundRect(ctx, iconBoxX + 4, iconBoxY + 4, 88, 88, 18);
                ctx.clip();
                ctx.drawImage(activeBrandLogoImg, iconBoxX + 4, iconBoxY + 4, 88, 88);
                ctx.restore();
            }

            // Title & Tagline
            ctx.fillStyle = '#FDE68A';
            ctx.font = 'bold 42px Georgia, serif';
            ctx.fillText('DF Sultan', iconBoxX + 114, cardY + 78);

            ctx.fillStyle = '#E7E5E4';
            ctx.font = '500 18px sans-serif';
            ctx.fillText('Spesialis Kue Kering & Hampers Premium', iconBoxX + 114, cardY + 110);

            ctx.fillStyle = '#FCD34D';
            ctx.font = 'bold 15px monospace';
            ctx.fillText(`NO NOTA: ${activeReceiptMeta.number}  •  ${activeReceiptMeta.date}`, iconBoxX + 114, cardY + 142);

            // Customer & Status Card
            const infoY = cardY + 216;
            drawRoundRect(ctx, cardX + 40, infoY, cardW - 80, 96, 22);
            ctx.fillStyle = '#FAF6F0';
            ctx.fill();
            ctx.strokeStyle = '#EFE6D8';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.fillStyle = '#78716C';
            ctx.font = 'bold 14px sans-serif';
            ctx.fillText('KEPADA YTH / PEMESAN:', cardX + 68, infoY + 36);

            ctx.fillStyle = '#1C1917';
            ctx.font = 'bold 26px sans-serif';
            ctx.fillText(activeReceiptMeta.customer, cardX + 68, infoY + 72);

            // Status Pill
            const isLunas = activeReceiptMeta.status === 'LUNAS';
            const pillW = 210;
            const pillH = 48;
            const pillX = cardX + cardW - 68 - pillW;
            const pillY = infoY + 24;

            drawRoundRect(ctx, pillX, pillY, pillW, pillH, 24);
            ctx.fillStyle = isLunas ? '#DCFCE7' : '#FEF3C7';
            ctx.fill();
            ctx.strokeStyle = isLunas ? '#16A34A' : '#D97706';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.fillStyle = isLunas ? '#15803D' : '#B45309';
            ctx.font = 'bold 18px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(isLunas ? 'NOTA LUNAS' : 'BELUM BAYAR', pillX + (pillW / 2), pillY + 31);
            ctx.textAlign = 'left';

            // Items List Header
            let curY = infoY + 142;
            ctx.fillStyle = '#A8A29E';
            ctx.font = 'bold 15px sans-serif';
            ctx.fillText('RINCIAN PESANAN', cardX + 46, curY);
            ctx.textAlign = 'right';
            ctx.fillText('SUBTOTAL', cardX + cardW - 46, curY);
            ctx.textAlign = 'left';

            curY += 22;
            items.forEach((it, idx) => {
                const sub = it.qty * it.price;
                // Number Badge
                drawRoundRect(ctx, cardX + 46, curY + 8, 38, 38, 12);
                ctx.fillStyle = '#FEF3C7';
                ctx.fill();
                ctx.fillStyle = '#B45309';
                ctx.font = 'bold 18px sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText(`${idx + 1}`, cardX + 65, curY + 33);
                ctx.textAlign = 'left';

                // Product Name
                ctx.fillStyle = '#1C1917';
                ctx.font = 'bold 22px sans-serif';
                ctx.fillText(`${it.product} (${it.size})`, cardX + 102, curY + 30);

                // Qty x Price
                ctx.fillStyle = '#78716C';
                ctx.font = '17px sans-serif';
                ctx.fillText(`${it.qty} toples/paket  ×  ${formatIDR(it.price)}`, cardX + 102, curY + 56);

                // Subtotal
                ctx.fillStyle = '#1C1917';
                ctx.font = 'bold 22px sans-serif';
                ctx.textAlign = 'right';
                ctx.fillText(formatIDR(sub), cardX + cardW - 46, curY + 42);
                ctx.textAlign = 'left';

                // Divider
                ctx.strokeStyle = '#F5F5F4';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.moveTo(cardX + 46, curY + 74);
                ctx.lineTo(cardX + cardW - 46, curY + 74);
                ctx.stroke();

                curY += itemRowHeight;
            });

            // Grand Total Box
            const totalBoxY = curY + 14;
            drawRoundRect(ctx, cardX + 40, totalBoxY, cardW - 80, 98, 24);
            ctx.fillStyle = '#2D1F18';
            ctx.fill();

            ctx.fillStyle = '#FDE68A';
            ctx.font = 'bold 18px sans-serif';
            ctx.fillText('TOTAL PEMBAYARAN', cardX + 72, totalBoxY + 56);

            ctx.fillStyle = '#FFFFFF';
            ctx.font = 'bold 34px sans-serif';
            ctx.textAlign = 'right';
            ctx.fillText(formatIDR(grandTotal), cardX + cardW - 72, totalBoxY + 60);
            ctx.textAlign = 'left';

            // Official Scannable QR & Barcode Box on HD E-Receipt
            const scanBoxY = totalBoxY + 118;
            drawRoundRect(ctx, cardX + 40, scanBoxY, cardW - 80, 142, 22);
            ctx.fillStyle = '#FAF6F0';
            ctx.fill();
            ctx.strokeStyle = '#EFE6D8';
            ctx.lineWidth = 2;
            ctx.stroke();

            const scanPayload = buildOfficialScanPayload(grandTotal);

            // Render QR Code onto offscreen canvas and draw onto E-Receipt
            const offQR = document.createElement('canvas');
            drawQRCodeToCanvas(offQR, scanPayload.qrText, 108);
            const qrX = cardX + 66;
            const qrY = scanBoxY + 17;
            drawRoundRect(ctx, qrX - 4, qrY - 4, 116, 116, 14);
            ctx.fillStyle = '#FFFFFF';
            ctx.fill();
            ctx.strokeStyle = '#E7E5E4';
            ctx.lineWidth = 1.5;
            ctx.stroke();
            ctx.drawImage(offQR, qrX, qrY, 108, 108);

            // Render Barcode Garis (Code 128) onto offscreen canvas and draw onto E-Receipt
            const offBar = document.createElement('canvas');
            drawBarcodeToCanvas(offBar, scanPayload.barcodeText, 56);
            const barAreaX = qrX + 136;
            const barAreaW = (cardX + cardW - 66) - barAreaX;
            drawRoundRect(ctx, barAreaX, qrY - 4, barAreaW, 82, 14);
            ctx.fillStyle = '#FFFFFF';
            ctx.fill();
            ctx.strokeStyle = '#E7E5E4';
            ctx.lineWidth = 1.5;
            ctx.stroke();

            const drawBarW = Math.min(barAreaW - 24, offBar.width || 380);
            const drawBarX = barAreaX + ((barAreaW - drawBarW) / 2);
            ctx.drawImage(offBar, drawBarX, qrY + 6, drawBarW, 62);

            // Scannable Code Label under Barcode
            ctx.fillStyle = '#57534E';
            ctx.font = 'bold 14px monospace';
            ctx.textAlign = 'center';
            ctx.fillText(`KODE VERIFIKASI RESMI: ${scanPayload.barcodeText}`, barAreaX + (barAreaW / 2), qrY + 104);

            // Official Thank You & Legal Notice Footer
            ctx.fillStyle = '#1C1917';
            ctx.font = 'bold 20px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('Terima kasih telah berbelanja di DF Sultan', canvas.width / 2, scanBoxY + 178);

            ctx.fillStyle = '#78716C';
            ctx.font = '500 15px sans-serif';
            ctx.fillText('Simpan Struk ini sebagai tanda pemesanan dan pembayaran yang sah', canvas.width / 2, scanBoxY + 204);
            ctx.textAlign = 'left';

            const link = document.createElement('a');
            link.download = `Nota_DF_Sultan_${activeReceiptMeta.customer.replace(/\s+/g, '_')}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();
            showToast("Nota HD siap kirim WhatsApp berhasil diunduh!");
        };

        // =====================================================================
        // CSV EXPORT & JSON BACKUP / RESTORE
        // =====================================================================
        window.exportMonthlyCSV = function() {
            const m = getMonthlyMetrics();
            let csv = `LAPORAN PEMBUKUAN DF SULTAN MANAGEMENT - ${formatMonthLabel(activeMonth)}\n\n`;
            csv += `RINGKASAN LABA RUGI\n`;
            csv += `Total Pemasukan,${m.income}\n`;
            csv += `Total HPP (Bahan & Kemasan),${m.hpp}\n`;
            csv += `Laba Kotor,${m.grossProfit}\n`;
            csv += `Biaya Operasional,${m.opsCost}\n`;
            csv += `Laba Bersih,${m.netProfit}\n\n`;

            csv += `ALOKASI GAJI KARYAWAN\n`;
            csv += `Nama Karyawan,Bagian,Persentase (%),Nominal Gaji (Rp)\n`;
            employees.forEach(emp => {
                const sal = Math.round((Math.max(0, m.netProfit) * emp.percent) / 100);
                csv += `"${emp.name}","${emp.role}",${emp.percent},${sal}\n`;
            });

            csv += `\nRINCIAN TRANSAKSI\n`;
            csv += `Tanggal,Jenis,Kategori,Keterangan,Qty,Harga Satuan,Total\n`;
            m.monthTxs.forEach(t => {
                csv += `${t.date},${t.type === 'income' ? 'Pemasukan' : 'Pengeluaran'},"${t.category}","${t.title}",${t.qty},${t.unitPrice},${t.total}\n`;
            });

            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `DF_Sultan_Pembukuan_${activeMonth}.csv`;
            a.click();
            URL.revokeObjectURL(url);
            showToast("Laporan CSV bulanan berhasil diunduh!");
        };

        window.downloadBackupJSON = function() {
            const payload = {
                brand: "DF Sultan Management",
                exportedAt: new Date().toISOString(),
                transactions,
                employees
            };
            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `DF_Sultan_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast("File backup JSON berhasil disimpan!");
        };

        window.restoreBackupJSON = function(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (Array.isArray(parsed.transactions)) transactions = parsed.transactions;
                    if (Array.isArray(parsed.employees)) employees = parsed.employees;
                    saveLocalData();
                    renderAll();
                    showToast("Data pembukuan & karyawan berhasil dipulihkan!");
                } catch (err) {
                    showToast("Format file backup tidak valid.");
                }
            };
            reader.readAsText(file);
            event.target.value = "";
        };

        // =====================================================================
        // INDEXEDDB LOCAL AUDIO PLAYER (PLAY & STOP)
        // =====================================================================
        const audioEl = new Audio();
        audioEl.loop = true;

        function openAudioDB() {
            return new Promise((resolve, reject) => {
                const req = indexedDB.open('DFSultanAudioDB', 1);
                req.onupgradeneeded = () => {
                    req.result.createObjectStore('tracks');
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        async function loadSavedAudioFromDB() {
            try {
                const db = await openAudioDB();
                const tx = db.transaction('tracks', 'readonly');
                const req = tx.objectStore('tracks').get('bg_track');
                req.onsuccess = () => {
                    if (req.result && req.result.blob) {
                        audioEl.src = URL.createObjectURL(req.result.blob);
                        document.getElementById('audio-track-name').textContent = req.result.name || 'Lagu Tersimpan';
                    }
                };
            } catch (e) {
                console.warn("IndexedDB audio tidak tersedia:", e);
            }
        }

        window.handleAudioUpload = async function(event) {
            const file = event.target.files[0];
            if (!file) return;
            const url = URL.createObjectURL(file);
            audioEl.src = url;
            document.getElementById('audio-track-name').textContent = file.name;

            try {
                const db = await openAudioDB();
                const tx = db.transaction('tracks', 'readwrite');
                tx.objectStore('tracks').put({ blob: file, name: file.name }, 'bg_track');
            } catch (e) {
                console.warn("Gagal menyimpan audio ke IndexedDB:", e);
            }

            playCustomAudio();
            showToast(`Lagu "${file.name}" tersimpan di perangkat!`);
            event.target.value = "";
        };

        window.playCustomAudio = function() {
            if (!audioEl.src) {
                showToast("Silakan klik 'Pilih Lagu' terlebih dahulu untuk mengunggah audio.");
                return;
            }
            audioEl.play().catch(() => showToast("Klik tombol Play kembali untuk memulai audio."));
        };

        window.stopCustomAudio = function() {
            audioEl.pause();
            audioEl.currentTime = 0;
        };

        // Start App
        initBrandLogo();
        loadSavedAudioFromDB();
        loadLocalData();
    </script>
</body>
</html>
