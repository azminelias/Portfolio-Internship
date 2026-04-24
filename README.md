<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portfolio Internship - Muhammad Azmin</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    display: flex;
    background: #f4f7fb;
}

/* SIDEBAR */
.sidebar {
    width: 250px;
    background: #0f172a;
    color: white;
    height: 100vh;
    transition: 0.3s;
    overflow: hidden;
}

.sidebar.collapsed {
    width: 70px;
}

.sidebar h2 {
    text-align: center;
    padding: 20px 10px;
}

.menu button {
    width: 100%;
    padding: 15px;
    background: none;
    border: none;
    color: white;
    text-align: left;
    cursor: pointer;
}

.menu button:hover {
    background: #1e293b;
}

/* CONTENT */
.content {
    flex: 1;
    padding: 20px;
}

/* PAGE */
.page {
    display: none;
}

.page.active {
    display: block;
}

/* CARD */
.card {
    background: white;
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 20px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

/* TABS */
.tabs button {
    padding: 10px 15px;
    margin: 5px;
    border: none;
    cursor: pointer;
    background: #e2e8f0;
    border-radius: 8px;
}

.tabs button.active {
    background: #2563eb;
    color: white;
}

/* SUB CONTENT */
.subcontent {
    display: none;
}

.subcontent.active {
    display: block;
}

/* BUTTON */
.btn {
    padding: 10px 15px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

/* TOGGLE */
.toggle {
    position: absolute;
    top: 10px;
    left: 10px;
    background: #2563eb;
    color: white;
    border: none;
    padding: 10px;
    cursor: pointer;
}

/* RESPONSIVE */
@media(max-width:768px){
    .sidebar{
        position: absolute;
        z-index: 1000;
    }
}
</style>
</head>

<body>

<button class="toggle" onclick="toggleSidebar()">☰</button>

<div class="sidebar" id="sidebar">
    <h2>Portfolio</h2>
    <div class="menu">
        <button onclick="showPage('home')">🏠 Utama</button>
        <button onclick="showPage('maklumat')">👤 Maklumat Diri</button>
        <button onclick="showPage('inovasi')">💡 Projek Inovasi</button>
        <button onclick="showPage('kurikulum')">📚 Kurikulum</button>
    </div>
</div>

<div class="content">

<!-- HOME -->
<div id="home" class="page active">
    <div class="card">
        <h1>MUHAMMAD AZMIN BIN ELIAS</h1>
        <p>PISMP Ambilan Sept 2021/2026</p>
        <p>SK Teluk Wang</p>
        <button class="btn" onclick="showPage('maklumat')">Masuk Portfolio</button>
    </div>
</div>

<!-- MAKLUMAT DIRI -->
<div id="maklumat" class="page">
    <h2>A. Maklumat Diri</h2>

    <div class="tabs">
        <button onclick="showTab('a1')" class="active">A01 Biodata</button>
        <button onclick="showTab('a2')">A02 Surat</button>
        <button onclick="showTab('a3')">A03 Kehadiran</button>
    </div>

    <div id="a1" class="subcontent active card">
        <h3>Biodata</h3>
        <p>Masukkan biodata anda di sini</p>
    </div>

    <div id="a2" class="subcontent card">
        <h3>Surat Pengenalan</h3>
        <iframe src="" width="100%" height="400"></iframe>
    </div>

    <div id="a3" class="subcontent card">
        <h3>Kehadiran Internship</h3>
        <iframe src="" width="100%" height="400"></iframe>
    </div>
</div>

<!-- PROJEK INOVASI -->
<div id="inovasi" class="page">
    <h2>B. Projek Inovasi</h2>

    <div class="tabs">
        <button onclick="showTab('b1')" class="active">B01</button>
        <button onclick="showTab('b2')">B02</button>
        <button onclick="showTab('b3')">B03</button>
        <button onclick="showTab('b4')">B04</button>
        <button onclick="showTab('b5')">B05</button>
    </div>

    <div id="b1" class="subcontent active card">
        <h3>Kertas Kerja</h3>
        <iframe src="" width="100%" height="400"></iframe>
    </div>

    <div id="b2" class="subcontent card">
        <h3>Video Proses</h3>
        <iframe width="100%" height="400" src=""></iframe>
    </div>

    <div id="b3" class="subcontent card">
        <h3>Laporan Projek</h3>
        <iframe src="" width="100%" height="400"></iframe>
    </div>

    <div id="b4" class="subcontent card">
        <h3>Penambahbaikan</h3>
        <p>Isi cadangan anda</p>
    </div>

    <div id="b5" class="subcontent card">
        <h3>Refleksi</h3>
        <p>Tulis refleksi di sini</p>
    </div>
</div>

<!-- KURIKULUM -->
<div id="kurikulum" class="page">
    <h2>C. Kurikulum & Kokurikulum</h2>

    <div class="tabs">
        <button onclick="showTab('c1')" class="active">C01</button>
        <button onclick="showTab('c2')">C02</button>
        <button onclick="showTab('c3')">C03</button>
        <button onclick="showTab('c4')">C04</button>
    </div>

    <div id="c1" class="subcontent active card">
        <h3>Rancangan Mengajar</h3>
        <iframe src="" width="100%" height="400"></iframe>
    </div>

    <div id="c2" class="subcontent card">
        <h3>Kokurikulum</h3>
        <p>Masukkan bahan</p>
    </div>

    <div id="c3" class="subcontent card">
        <h3>Dokumen</h3>
        <p>Masukkan bahan</p>
    </div>

    <div id="c4" class="subcontent card">
        <h3>Peranan Lain</h3>
        <p>Masukkan peranan anda</p>
    </div>
</div>

</div>

<script>
function showPage(pageId){
    document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
    document.getElementById(pageId).classList.add('active');
}

function showTab(tabId){
    let parent = event.target.closest('.page');
    parent.querySelectorAll('.subcontent').forEach(t=>t.classList.remove('active'));
    parent.querySelectorAll('.tabs button').forEach(b=>b.classList.remove('active'));

    document.getElementById(tabId).classList.add('active');
    event.target.classList.add('active');
}

function toggleSidebar(){
    document.getElementById('sidebar').classList.toggle('collapsed');
}
</script>

</body>
</html>
