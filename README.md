<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PACCO Automation - Inventory Management</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial,sans-serif;background:#f1f5f9;color:#110e0d;font-size:16px}
.header{background:#e0410c;color:white;padding:20px 25px}
.header-content{display:flex;align-items:center;justify-content:space-between;gap:25px;min-height:100px}
.logo{background:white;border-radius:8px;padding:7px;flex-shrink:0}
.logo img{width:180px;height:65px;object-fit:contain;display:block}
.brand{text-align:center;flex:1;min-width:250px}
.brand h1{font-size:29px;margin-bottom:9px}
.brand p:first-of-type{font-size:25px;font-weight:bold;margin-top:5px}
.brand p:last-of-type{font-size:19px;font-weight:bold;color:#ffe1c7;margin-top:8px}
.menu-area{display:flex;flex-direction:column;align-items:flex-end}
.nav-title{color:#ffe1c7;font-size:13px;font-weight:bold;margin-bottom:9px}
.navigation{display:flex;gap:8px}
.nav-btn{padding:12px 15px;border:0;border-radius:7px;background:transparent;color:white;cursor:pointer;font-size:15px}
.nav-btn:hover{background:#d46b03}
.nav-btn.active{background:#0701af;font-weight:bold}
.content{padding:25px}
.page{display:none}
.page.active{display:block}
.page-heading{margin-bottom:22px}
.page-heading h2{font-size:25px;margin-bottom:8px}
.page-heading p{color:#64748b}

.dashboard-banner{width:100%;margin-bottom:25px;border-radius:12px;overflow:hidden;background:white;border:1px solid #e2e8f0;position:relative;aspect-ratio:16/6}
.banner-slideshow{position:relative;width:100%;height:100%}
.banner-slideshow img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;opacity:0;animation:bannerFade 20s infinite}
.banner-slideshow img:nth-child(1){animation-delay:0s}
.banner-slideshow img:nth-child(2){animation-delay:5s}
.banner-slideshow img:nth-child(3){animation-delay:10s}
.banner-slideshow img:nth-child(4){animation-delay:15s}
@keyframes bannerFade{0%{opacity:0}5%{opacity:1}25%{opacity:1}30%{opacity:0}100%{opacity:0}}

.dashboard-cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:17px;margin-bottom:25px}
.stat-card{padding:22px;border-radius:12px;color:white;box-shadow:0 4px 12px #00000012}
.stat-card p{margin:12px 0}
.stat-card h2{font-size:30px}
.stat-icon{font-size:27px}
.blue{background:linear-gradient(135deg,#2563eb,#1e40af)}
.green{background:linear-gradient(135deg,#10b981,#047857)}
.red{background:linear-gradient(135deg,#ef4444,#b91c1c)}
.purple{background:linear-gradient(135deg,#9333ea,#6b21a8)}
.orange{background:linear-gradient(135deg,#f97316,#c2410c)}
.pink{background:linear-gradient(135deg,#ec4899,#be185d)}

.panel{background:white;padding:22px;border-radius:12px;border:1px solid #e2e8f0;margin-bottom:22px;box-shadow:0 3px 12px #00000005}
.panel h3{margin-bottom:18px;font-size:19px}
.table-wrapper{width:100%;overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:720px}
th,td{padding:13px;text-align:left;border-bottom:1px solid #e2e8f0;font-size:15px}
th{background:#eff6ff;color:#200989}
tbody tr:hover{background:#f8fafc}
.status{padding:6px 10px;border-radius:20px;font-size:13px;font-weight:bold;white-space:nowrap}
.normal{color:#166534;background:#dcfce7}
.low{color:#92400e;background:#fef3c7}
.out{color:#991b1b;background:#fee2e2}
.pending{color:#1e40af;background:#dbeafe}
.empty{text-align:center;color:#64748b;padding:25px}
[hidden]{display:none!important}

.btn{padding:11px 17px;background:#d53200;color:white;border:0;border-radius:7px;cursor:pointer;font-weight:bold;font-size:15px;margin:2px}
.btn:hover{opacity:.9}
.btn-green{background:#16a34a}
.btn-gray{background:#64748b}
.btn-blue{background:#2563eb}
.btn-edit{background:#2563eb;padding:8px 12px;font-size:13px}
.btn-delete{background:#dc2626;padding:8px 12px;font-size:13px}

/* NEW MACHINE DELETE BUTTON */
.btn-machine-delete{
    background:#dc2626;
    padding:11px 13px;
    font-size:14px;
}

.back-button{margin-bottom:18px}

.machine-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,360px));gap:20px;margin-bottom:25px}
.machine-card{background:white;border:1px solid #e2e8f0;border-radius:13px;overflow:hidden;box-shadow:0 3px 12px #00000008}
.machine-card-top{background:#fff1e9;padding:25px;text-align:center}
.machine-icon{font-size:55px;margin-bottom:12px}
.machine-card-top h3{font-size:23px;color:#9a3412;margin-bottom:7px}
.machine-card-body{padding:20px}
.machine-card-body p{color:#475569;line-height:1.6;margin-bottom:15px}
.machine-count{display:flex;justify-content:space-between;gap:10px;padding:12px;background:#f8fafc;border-radius:8px;margin-bottom:15px}
.machine-actions{display:flex;gap:8px;flex-wrap:wrap}
.machine-description{line-height:1.7;color:#475569;margin:10px 0 18px}

/* STOCK MANAGEMENT */
.stock-heading-row{display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap;margin-bottom:22px}
.stock-heading-row .page-heading{margin:0;flex:1;min-width:250px}
.add-part-button{background:#16a34a;padding:13px 20px;font-size:15px;white-space:nowrap}
.add-part-panel{border-top:4px solid #16a34a}
.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:17px;margin-bottom:20px}
.form-group{display:flex;flex-direction:column;gap:8px}
.form-group label{font-weight:bold;font-size:14px;color:#334155}
.form-group input,.form-group select,.form-group textarea{
width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:7px;
font-size:15px;background:white;color:#172033
}
.form-group input:focus,.form-group select:focus,.form-group textarea:focus{
outline:2px solid #fed7aa;border-color:#ea580c
}
.form-actions{display:flex;gap:10px;flex-wrap:wrap}
.stock-toolbar{display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap;margin-bottom:15px}
.stock-toolbar h3{margin:0}
.search-box{max-width:370px;width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:7px;margin:15px 0}

/* MACHINE SPARE PARTS HEADING AND FORM */
.parts-heading-row{
display:flex;
justify-content:space-between;
align-items:center;
gap:20px;
flex-wrap:wrap;
margin-bottom:20px;
}
.parts-heading-row .page-heading{margin:0;flex:1}
.parts-heading-row .btn{white-space:nowrap}
.edit-form-panel{border-top:4px solid #2563eb}
.form-note{color:#64748b;font-size:13px;margin-top:5px}
.action-cell{white-space:nowrap}

/* COMPANY INFORMATION */
.company-layout{display:grid;grid-template-columns:1.1fr 1fr;gap:25px;align-items:stretch;margin-bottom:25px}
.company-information,.Director-mission-card,.company-image-card,.company-map{background:white;border:1px solid #e2e8f0;border-radius:14px;padding:25px;box-shadow:0 5px 18px #00000008;min-width:0}
.company-information{border-top:5px solid #d94a12;display:flex;flex-direction:column;gap:22px}
.company-information h3,.mission-content h3{font-size:21px;color:#243247}
.company-detail-list{display:grid;grid-template-columns:1fr 1fr;column-gap:22px}
.company-detail{padding:16px 5px;border-bottom:1px solid #e8edf3}
.company-detail-label{display:block;color:#64748b;font-size:13px;font-weight:bold;text-transform:uppercase;letter-spacing:.6px;margin-bottom:7px}
.company-detail-value{display:block;color:#172033;font-size:16px;font-weight:600;line-height:1.6;overflow-wrap:anywhere}
.company-detail-value a{color:#c2410c;text-decoration:none}
.company-intro{border-top:1px solid #e8edf3;padding-top:20px}
.company-intro h4{font-size:18px;color:#243247;margin-bottom:11px}
.company-intro p{font-size:14px;line-height:1.85;color:#526174;margin:0 0 12px}
.company-focus{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:15px}
.company-focus-item{display:flex;align-items:center;gap:9px;background:#f7f9fc;border:1px solid #e7edf4;border-radius:8px;padding:11px 10px;color:#334155;font-size:13px;font-weight:600;line-height:1.4}
.company-focus-item span{color:#c75b03;font-size:17px;flex-shrink:0}

.Director-mission-card{background:linear-gradient(145deg,#fff7ed,#ffffff 70%);border-top:5px solid #d97706;display:flex;flex-direction:column;align-items:stretch;text-align:left;gap:15px}
.Director-photo{width:100%;max-width:250px;height:235px;margin:0 auto;border:3px solid white;border-radius:16px;background:#f1f5f9;display:flex;align-items:center;justify-content:center;overflow:hidden;box-shadow:0 5px 18px #00000018}
.Director-photo img{width:100%;height:100%;object-fit:cover;display:none}
.photo-placeholder{color:#64748b;font-size:15px;line-height:1.8;text-align:center}
.director-name{margin:0;color:#102b4e;font-size:20px;text-align:center}
.director-company{color:#64748b;margin-top:-12px;font-size:14px;text-align:center}
.Director-upload{width:100%;max-width:280px;margin:0 auto;text-align:left;background:#ffffffc9;border:1px solid #f1dfcf;border-radius:10px;padding:12px}
.Director-upload input{width:100%;margin-top:8px}
.mission-content{text-align:left;width:100%;border-top:1px solid #f0dfd0;padding-top:18px;margin-top:2px}
.mission-heading{display:flex;align-items:center;gap:10px;margin-bottom:12px}
.mission-icon{width:40px;height:40px;border-radius:12px;background:#ffedd5;display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0}
.mission-content h3{margin:0;color:#9a3412}
.mission-content p{color:#475569;line-height:1.8;margin:0 0 12px;font-size:14px}
.mission-points{list-style:none;padding:0;margin:0}
.mission-points li{padding:8px 0;color:#334155;line-height:1.5;border-bottom:1px solid #f1e5d8;font-size:14px}
.mission-points li:last-child{border-bottom:0}
.mission-points li::before{content:"✓";color:#d97706;font-weight:bold;margin-right:10px}

.company-showcase{display:grid;grid-template-columns:.85fr 1.5fr;gap:22px;align-items:stretch;margin-bottom:25px}
.company-image-card,.company-map{display:flex;flex-direction:column;min-width:0}
.company-image-card h3,.company-map>h3{color:#334155;font-size:19px;margin-bottom:15px}
.company-about-image{width:100%;flex:1;min-height:340px;overflow:hidden;border-radius:10px}
.company-about-image a{display:block;width:100%;height:100%}
.company-about-image img{display:block;width:100%;height:100%;min-height:340px;object-fit:cover;border-radius:10px}
.image-caption{text-align:center;color:#64748b;font-size:13px;line-height:1.5;margin-top:12px}
.map-container{position:relative;width:100%;flex:1}
.map-frame{width:100%;height:450px;min-height:340px;border:0;border-radius:10px;display:block}
.map-company-details{background:#fff7ed;padding:14px 16px;border-radius:9px;margin-top:13px;border-left:4px solid #c75b03}
.map-company-details h3{color:#c75b03;font-size:17px;margin-bottom:8px}
.map-company-details p{font-size:14px;color:#334155;line-height:1.6;margin:5px 0}
.map-company-details a{color:#c75b03;font-weight:bold;text-decoration:none}
.map-actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:12px}
.map-link{display:inline-block;padding:11px 16px;border-radius:7px;background:#c75b03;color:white;text-decoration:none;font-size:14px;font-weight:bold}

@media(max-width:1100px){
.header-content{flex-wrap:wrap;justify-content:center}
.brand{flex:1}
.menu-area{width:100%;align-items:center}
.navigation{justify-content:center;flex-wrap:wrap}
.nav-title{text-align:center}
}
@media(max-width:850px){
.company-layout,.company-showcase{grid-template-columns:1fr}
.company-detail-list,.company-focus{grid-template-columns:1fr 1fr}
.Director-photo{height:250px}
.company-about-image,.company-about-image img{min-height:280px}
.map-frame{height:400px;min-height:400px}
}
@media(max-width:650px){
.header{padding:15px}
.header-content{justify-content:center;gap:15px}
.brand{flex-basis:100%;order:2}
.logo{order:1}
.brand h1{font-size:23px}
.brand p:first-of-type{font-size:21px}
.brand p:last-of-type{font-size:17px}
.navigation{width:100%;justify-content:center;gap:5px;flex-wrap:wrap}
.nav-btn{padding:10px;font-size:14px}
.content{padding:13px}
.dashboard-cards{grid-template-columns:repeat(2,minmax(0,1fr))}
.map-frame{height:320px;min-height:320px}
.dashboard-banner{aspect-ratio:4/3}
.company-about-image,.company-about-image img{min-height:220px}
.map-actions{flex-direction:column}
.company-detail-list,.company-focus,.form-grid{grid-template-columns:1fr}
.map-link{text-align:center}
.stock-heading-row{align-items:flex-start}
.add-part-button{width:auto}
.parts-heading-row{align-items:flex-start}
}
@media(max-width:400px){
.dashboard-cards{grid-template-columns:1fr}
.nav-btn{font-size:13px;padding:9px}
.add-part-button{width:100%}
.parts-heading-row .btn{width:100%}
}
</style>
</head>

<body>

<header class="header">
<div class="header-content">
    <div class="logo">
        <img src="https://www.paccoautomation.com/assets/frontend/images/footer-logo.png" alt="PACCO Automation Logo">
    </div>
    <div class="brand">
        <h1>Stock Inventory Management System</h1>
        <p>PACCO Automation India Pvt. Ltd.</p>
        <p>Warehouse Stock Management</p>
    </div>
    <div class="menu-area">
        <div class="nav-title">MAIN MENU</div>
        <nav class="navigation">
            <button class="nav-btn active" onclick="showPage('dashboard',this)">🏠 Dashboard</button>
            <button class="nav-btn" onclick="showPage('stock',this)">📦 Stock</button>
            <button class="nav-btn" onclick="showPage('transactions',this)">🔄 Transactions</button>
            <button class="nav-btn" onclick="showPage('company',this)">🏢 About Company</button>
        </nav>
    </div>
</div>
</header>

<main class="content">

<!-- DASHBOARD -->
<section class="page active" id="dashboard">
    <div class="page-heading">
        <h2>Welcome to PACCO Automation 👋</h2>
        <p>Monitor machines, spare parts, stock availability and warehouse activities.</p>
    </div>

    <div class="dashboard-banner">
        <div class="banner-slideshow">
            <img src="https://www.paccoautomation.com/assets/frontend/images/slider/20240621134620img1.jpg" alt="PACCO Automation Image 1">
            <img src="https://www.paccoautomation.com/assets/frontend/images/slider/20240626083954slider.jpg" alt="PACCO Automation Image 2">
            <img src="https://www.paccoautomation.com/assets/frontend/images/slider/20240621134654img1.jpg" alt="PACCO Automation Image 3">
            <img src="https://www.paccoautomation.com/assets/frontend/images/slider/20240621134719img1.jpg" alt="PACCO Automation Image 4">
        </div>
    </div>

    <div class="dashboard-cards">
        <div class="stat-card blue"><div class="stat-icon">⚙️</div><p>Total Machines</p><h2 id="totalMachines">0</h2></div>
        <div class="stat-card green"><div class="stat-icon">📦</div><p>Total Spare Parts</p><h2 id="totalProducts">0</h2></div>
        <div class="stat-card purple"><div class="stat-icon">📊</div><p>Available Stock</p><h2 id="availableStock">0</h2></div>
        <div class="stat-card orange"><div class="stat-icon">⚠️</div><p>Low Stock Products</p><h2 id="lowStockCount">0</h2></div>
        <div class="stat-card red"><div class="stat-icon">📤</div><p>Total Stock Outward</p><h2 id="totalOutward">0</h2></div>
        <div class="stat-card pink"><div class="stat-icon">❓</div><p>Quantity Unconfirmed</p><h2 id="pendingCount">0</h2></div>
    </div>

    <div class="panel">
        <h3>📋 Recent Transactions</h3>
        <div class="table-wrapper">
            <table>
                <thead><tr><th>Date</th><th>Machine</th><th>Product</th><th>Transaction Type</th><th>Quantity</th></tr></thead>
                <tbody id="recentTransactions"></tbody>
            </table>
        </div>
    </div>
</section>

<!-- STOCK -->
<section class="page" id="stock">

    <div id="machineView">
        <div class="stock-heading-row">
            <div class="page-heading">
                <h2>Stock Management</h2>
                <p>Select a machine below to view its existing spare parts inventory.</p>
            </div>

            <button class="btn add-part-button" type="button" onclick="toggleAddMachineForm()">
                ＋ Add Machine
            </button>
        </div>

        <div class="panel add-part-panel" id="addMachinePanel" hidden>
            <h3>➕ Add New Machine</h3>
            <form id="addMachineForm">
                <div class="form-grid">
                    <div class="form-group">
                        <label for="newMachineName">Machine Name *</label>
                        <input type="text" id="newMachineName" placeholder="Enter machine name" required>
                    </div>
                    <div class="form-group">
                        <label for="newMachineDescription">Description *</label>
                        <textarea id="newMachineDescription" rows="3" placeholder="Enter machine description" required></textarea>
                    </div>
                </div>
                <div class="form-actions">
                    <button type="submit" class="btn btn-green">💾 Save Machine</button>
                    <button type="button" class="btn btn-gray" onclick="closeAddMachineForm()">Cancel</button>
                </div>
            </form>
        </div>

        <div class="panel">
            <h3>⚙️ All Machines</h3>
            <div class="machine-grid" id="machineGrid"></div>
        </div>
    </div>

    <!-- SELECTED MACHINE SPARE PARTS VIEW -->
    <div id="partsView" hidden>
        <button class="btn btn-gray back-button" type="button" onclick="backToMachines()">← Back to Machines</button>

        <div class="parts-heading-row">
            <div class="page-heading">
                <h2 id="selectedMachineTitle">Machine Spare Parts</h2>
                <p id="selectedMachineDescription" class="machine-description"></p>
            </div>

            <button class="btn btn-green" type="button" onclick="toggleAddSparePartForm()">
                ＋ Add Spare Part
            </button>
        </div>

        <!-- ADD / EDIT SPARE PART FORM -->
        <div class="panel edit-form-panel" id="sparePartFormPanel" hidden>
            <h3 id="sparePartFormTitle">➕ Add New Spare Part</h3>

            <form id="sparePartForm">
                <input type="hidden" id="editingProductId">

                <div class="form-grid">
                    <div class="form-group">
                        <label for="sparePartName">Product Name *</label>
                        <input type="text" id="sparePartName" placeholder="Enter spare part name" required>
                    </div>

                    <div class="form-group">
                        <label for="sparePartSKU">SKU *</label>
                        <input type="text" id="sparePartSKU" placeholder="Enter SKU / Product Code" required>
                    </div>

                    <div class="form-group">
                        <label for="sparePartSpecification">Specification</label>
                        <input type="text" id="sparePartSpecification" placeholder="Enter specification">
                    </div>

                    <div class="form-group">
                        <label for="sparePartRack">Rack Number</label>
                        <input type="text" id="sparePartRack" placeholder="Enter rack number">
                    </div>

                    <div class="form-group">
                        <label for="sparePartShelf">Shelf Number</label>
                        <input type="text" id="sparePartShelf" placeholder="Enter shelf number">
                    </div>

                    <div class="form-group">
                        <label for="sparePartBin">Bin Location</label>
                        <input type="text" id="sparePartBin" placeholder="Enter bin location">
                    </div>

                    <div class="form-group">
                        <label for="sparePartPrice">Price (₹)</label>
                        <input type="number" id="sparePartPrice" min="0" step="0.01" placeholder="Enter price">
                    </div>

                    <div class="form-group">
                        <label for="sparePartQuantity">Quantity *</label>
                        <input type="number" id="sparePartQuantity" min="0" step="1" placeholder="Enter quantity" required>
                    </div>

                    <div class="form-group">
                        <label for="sparePartMinimum">Minimum Stock Alert Level</label>
                        <input type="number" id="sparePartMinimum" min="0" step="1" placeholder="Enter minimum quantity">
                    </div>
                </div>

                <div class="form-actions">
                    <button type="submit" class="btn btn-green" id="saveSparePartButton">💾 Save Spare Part</button>
                    <button type="button" class="btn btn-gray" onclick="closeSparePartForm()">Cancel</button>
                </div>
            </form>
        </div>

        <div class="panel">
            <div class="stock-toolbar">
                <h3 id="partsListTitle">📦 Spare Parts List</h3>
                <button class="btn btn-green" type="button" onclick="exportProductsCSV()">⬇ Export CSV</button>
            </div>

            <input class="search-box" id="productSearch" placeholder="🔍 Search product or SKU...">

            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>No.</th>
                            <th>Product Name</th>
                            <th>SKU</th>
                            <th>Specification</th>
                            <th>Rack</th>
                            <th>Shelf</th>
                            <th>Bin</th>
                            <th>Price</th>
                            <th>Quantity</th>
                            <th>Status</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="productTable"></tbody>
                </table>
            </div>
        </div>
    </div>
</section>

<!-- TRANSACTIONS -->
<section class="page" id="transactions">
    <div class="page-heading">
        <h2>Stock Transactions</h2>
        <p>Record spare parts received and dispatched from the warehouse.</p>
    </div>

    <div class="panel">
        <h3>🔄 Record Stock Transaction</h3>
        <form id="transactionForm">
            <div class="form-grid">
                <div class="form-group">
                    <label>Select Machine</label>
                    <select id="transactionMachine" required></select>
                </div>
                <div class="form-group">
                    <label>Select Spare Part</label>
                    <select id="transactionProduct" required>
                        <option value="">Select Spare Part</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Transaction Type</label>
                    <select id="transactionType" required>
                        <option value="Inward">Stock Inward</option>
                        <option value="Outward">Stock Outward</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Quantity</label>
                    <input id="transactionQuantity" type="number" min="1" step="1" required>
                </div>
            </div>
            <button class="btn btn-green" type="submit">Save Transaction</button>
        </form>
    </div>

    <div class="panel">
        <h3>📋 Transaction History</h3>
        <div class="table-wrapper">
            <table>
                <thead>
                    <tr><th>Date</th><th>Machine</th><th>Product Name</th><th>Type</th><th>Quantity</th></tr>
                </thead>
                <tbody id="transactionTable"></tbody>
            </table>
        </div>
    </div>
</section>

<!-- ABOUT COMPANY -->
<section class="page" id="company">
    <div class="company-layout">

        <div class="company-information">
            <h3>🏢 Company Information</h3>

            <div class="company-detail-list">
                <div class="company-detail">
                    <span class="company-detail-label">Company Name</span>
                    <span class="company-detail-value">PACCO Automation India Pvt. Ltd.</span>
                </div>
                <div class="company-detail">
                    <span class="company-detail-label">Email Address</span>
                    <span class="company-detail-value"><a href="mailto:paccoautomation@gmail.com">paccoautomation@gmail.com</a></span>
                </div>
                <div class="company-detail">
                    <span class="company-detail-label">Phone Number</span>
                    <span class="company-detail-value"><a href="tel:+919843313306">+91 98433 13306</a> / <a href="tel:+919843313307">+91 98433 13307</a></span>
                </div>
                <div class="company-detail">
                    <span class="company-detail-label">Website</span>
                    <span class="company-detail-value"><a href="https://www.paccoautomation.com/" target="_blank" rel="noopener noreferrer">www.paccoautomation.com ↗</a></span>
                </div>
            </div>

            <div class="company-intro">
                <h4>About PACCO Automation</h4>
                <p>PACCO Automation India Pvt. Ltd. is an industrial automation and packaging solutions company based in Coimbatore, Tamil Nadu. The company focuses on providing reliable machinery and practical solutions that support modern packaging and industrial operations.</p>
                <p>With a focus on quality, performance and customer satisfaction, PACCO Automation aims to help businesses improve productivity, maintain consistent packaging quality and make day-to-day operations more efficient through dependable equipment and automation solutions.</p>
                <p>The company believes in practical engineering, reliable machine performance, responsive support and continuous improvement to build long-term relationships with its customers.</p>

                <h4 style="margin-top:17px;font-size:15px;">Our Areas of Focus</h4>
                <div class="company-focus">
                    <div class="company-focus-item"><span>✓</span> Industrial Automation</div>
                    <div class="company-focus-item"><span>✓</span> Packaging Machinery</div>
                    <div class="company-focus-item"><span>✓</span> Reliable Performance</div>
                    <div class="company-focus-item"><span>✓</span> Quality & Support</div>
                </div>
            </div>
        </div>

        <div class="Director-mission-card">
            <div class="Director-photo">
                <img id="DirectorImage" alt="Director Photo">
                <div class="photo-placeholder" id="photoPlaceholder">
                    <div style="font-size:55px;">👤</div>
                    <strong>Director Photo</strong>
                    <p>Upload a photo to display here</p>
                </div>
            </div>

            <h3 class="director-name">Director</h3>
            <p class="director-company">PACCO Automation India Pvt. Ltd.</p>

            <div class="Director-upload">
                <label for="DirectorPhotoUpload">Upload Director Photo</label>
                <input type="file" id="DirectorPhotoUpload" accept="image/*">
            </div>

            <div class="mission-content">
                <div class="mission-heading">
                    <div class="mission-icon">🎯</div>
                    <h3>Our Mission</h3>
                </div>
                <p>Our mission is to provide reliable packaging machinery and practical automation solutions that help businesses improve productivity, maintain consistent quality and operate efficiently. We are committed to understanding customer needs, delivering dependable equipment and providing responsive support that builds long-term trust.</p>
                <ul class="mission-points">
                    <li>Deliver reliable, quality-focused packaging machinery.</li>
                    <li>Improve packaging efficiency and productivity.</li>
                    <li>Provide practical, cost-effective solutions.</li>
                    <li>Build lasting relationships through customer support and continuous improvement.</li>
                </ul>
            </div>
        </div>
    </div>

    <div class="company-showcase">
        <div class="company-image-card">
            <h3>🏭 Our Company</h3>
            <div class="company-about-image">
                <a href="https://www.paccoautomation.com/assets/frontend/images/about/home-2.webp" target="_blank" rel="noopener noreferrer">
                    <img src="https://www.paccoautomation.com/assets/frontend/images/about/home-2.webp" alt="PACCO Automation Company">
                </a>
            </div>
            <p class="image-caption">PACCO Automation India Pvt. Ltd.</p>
        </div>

        <div class="company-map">
            <h3>📍 Our Company Location</h3>
            <div class="map-container">
                <iframe class="map-frame" title="PACCO Automation India Pvt. Ltd. - Company Location"
                    src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3915.689342859977!2d76.97316057498217!3d11.061901653863364!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3ba8f7d433b041f3%3A0xa0a8521d9ef507ff!2sPACCO%20AUTOMATION%20INDIA%20PVT%20LTD%20(stretch%20wrapping%20machine)!5e0!3m2!1sen!2sin!4v1797318615642!5m2!1sen!2sin"
                    loading="lazy" allowfullscreen referrerpolicy="strict-origin-when-cross-origin"></iframe>
            </div>

            <div class="map-company-details">
                <h3>🏢 PACCO Automation</h3>
                <p><strong>Company:</strong> PACCO Automation India Pvt. Ltd.</p>
                <p><strong>Location:</strong> Coimbatore, Tamil Nadu, India</p>
                <p><strong>Address:</strong> 21, Lakshven, Sri Raghava Garden, Gandhi Nagar, Chinnavedampatti, Coimbatore - 641049, Tamil Nadu, India</p>
                <p><strong>Google Maps:</strong>
                    <a href="https://www.google.com/maps/search/?api=1&query=11.061901653863364%2C76.97316057498223" target="_blank" rel="noopener noreferrer">View Exact Company Location ↗</a>
                </p>
            </div>

            <div class="map-actions">
                <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=11.061901653863364%2C76.97316057498223" target="_blank" rel="noopener noreferrer">📍 Open PACCO Location on Google Maps</a>
            </div>
        </div>
    </div>
</section>

</main>

<script>

/* MACHINE DETAILS */
const initialMachines = [
    {
        id:"FR900",
        name:"FR-900",
        code:"FR900",
        description:"The FR-900 machine is a continuous band sealing machine used to heat-seal plastic, foil, and laminated pouches on a motorized conveyor belt."
    },
    {
        id:"FR700",
        name:"FR-770",
        code:"FR770",
        description:"The FR-770 is a continuous band sealing machine used to heat-seal plastic, foil, and laminated pouches on a conveyor belt. It is common in food, pharmaceutical, chemical, and agricultural packaging lines."
    }
];

/* EXISTING 31 PRODUCTS */
const initialProducts = [
{id:"PAC001",name:"Middle Gear",sku:"PAC-001",price:0,quantity:73,minimum:null,specification:""},
{id:"PAC002",name:"Heating Coil / Tube",sku:"PAC-002",price:0,quantity:70,minimum:null,specification:""},
{id:"PAC003",name:"PP Filter Roller",sku:"PAC-003",price:0,quantity:5,minimum:null,specification:""},
{id:"PAC004",name:"Teflon Belt",sku:"PAC-004",price:0,quantity:80,minimum:null,specification:""},
{id:"PAC005",name:"Motor Coupling DY",sku:"PAC-005",price:0,quantity:5,minimum:null,specification:""},
{id:"PAC006",name:"Hot Bar Sealing",sku:"PAC-006",price:0,quantity:72,minimum:null,specification:"Size: 5 mm"},
{id:"PAC007",name:"Ink Roller",sku:"PAC-007",price:0,quantity:62,minimum:null,specification:"Size: 36 × 76 mm"},
{id:"PAC008",name:"FR 900 A Gear Box",sku:"PAC-008",price:0,quantity:4,minimum:null,specification:""},
{id:"PAC009",name:"Motor",sku:"PAC-009",price:0,quantity:3,minimum:null,specification:""},
{id:"PAC010",name:"Bush",sku:"PAC-010",price:0,quantity:9,minimum:null,specification:""},
{id:"PAC011",name:"FR 900 Top Quality Motor Gear Box",sku:"PAC-011",price:0,quantity:5,minimum:null,specification:""},
{id:"PAC012",name:"Teflon Band Sealer",sku:"PAC-012",price:0,quantity:33,minimum:null,specification:"Size: 76 mm"},
{id:"PAC013",name:"Cylindrical Metal Conveyor Rollers",sku:"PAC-013",price:0,quantity:8,minimum:null,specification:"QLF: 7680"},
{id:"PAC014",name:"Green PVC Conveyor Belt",sku:"PAC-014",price:0,quantity:6,minimum:null,specification:""},
{id:"PAC015",name:"K-Type Thermocouple Temperature Sensor",sku:"PAC-015",price:0,quantity:10,minimum:null,specification:"Size: 7 mm"},
{id:"PAC016",name:"Rotary Potential Meter",sku:"PAC-016",price:0,quantity:20,minimum:null,specification:""},
{id:"PAC017",name:"Digital PID Temperature Controller",sku:"PAC-017",price:0,quantity:6,minimum:null,specification:""},
{id:"PAC018",name:"Motor Speed Controller Board",sku:"PAC-018",price:0,quantity:null,minimum:null,specification:""},
{id:"PAC019",name:"Stainless Steel Heater",sku:"PAC-019",price:0,quantity:41,minimum:null,specification:""},
{id:"PAC020",name:"Wiring Block",sku:"PAC-020",price:0,quantity:8,minimum:null,specification:""},
{id:"PAC021",name:"Brass Heating Block",sku:"PAC-021",price:0,quantity:120,minimum:null,specification:""},
{id:"PAC022",name:"Brass Heating Block - Upper Block",sku:"PAC-022",price:0,quantity:7,minimum:null,specification:"Upper Block"},
{id:"PAC023",name:"Belt",sku:"PAC-023",price:0,quantity:8,minimum:null,specification:""},
{id:"PAC024",name:"Carbon Brush",sku:"PAC-024",price:0,quantity:250,minimum:null,specification:"Unit: Pieces"},
{id:"PAC025",name:"Adjustment Block",sku:"PAC-025",price:0,quantity:28,minimum:null,specification:""},
{id:"PAC026",name:"Timer Socket Base",sku:"PAC-026",price:0,quantity:28,minimum:null,specification:""},
{id:"PAC027",name:"Bimetal Thermal Switches",sku:"PAC-027",price:0,quantity:20,minimum:null,specification:""},
{id:"PAC028",name:"Nitrogen DY",sku:"PAC-028",price:0,quantity:0,minimum:null,specification:""},
{id:"PAC029",name:"Flat Roller Stop",sku:"PAC-029",price:0,quantity:20,minimum:null,specification:""},
{id:"PAC030",name:"Guide Pulley",sku:"PAC-030",price:0,quantity:3,minimum:null,specification:""},
{id:"PAC031",name:"Cooling Block",sku:"PAC-031",price:0,quantity:29,minimum:null,specification:""}
];

/* LOAD AND SAVE DATA */
function loadData(key,defaultValue){
    try{
        const saved=localStorage.getItem(key);
        return saved===null?defaultValue:JSON.parse(saved);
    }catch(error){
        return defaultValue;
    }
}

let machines=loadData("pacco_machines_v1",initialMachines);
let products=loadData("pacco_day3_products_v2",initialProducts);
let transactions=loadData("pacco_day3_transactions_v2",[]);
let selectedMachineId=null;

/* ADD MISSING DEFAULT PRODUCTS WITHOUT DELETING SAVED PRODUCTS */
const savedProductIds=new Set(products.map(p=>p.id));
initialProducts.forEach(item=>{
    if(!savedProductIds.has(item.id)){
        products.push({...item});
    }
});

products=products.map(p=>({
    ...p,
    minimum:p.minimum??null,
    machineId:p.machineId||"FR900",
    rackNumber:p.rackNumber||"",
    shelfNumber:p.shelfNumber||"",
    binLocation:p.binLocation||""
}));

initialMachines.forEach(machine=>{
    if(!machines.some(m=>m.id===machine.id)){
        machines.push({...machine});
    }
});

const fr900=machines.find(m=>m.id==="FR900");
const fr770=machines.find(m=>m.id==="FR700");

if(fr900){
    fr900.name="FR-900";
    fr900.code="FR900";
    fr900.description=initialMachines[0].description;
}
if(fr770){
    fr770.name="FR-770";
    fr770.code="FR770";
    fr770.description=initialMachines[1].description;
}

function saveAll(){
    try{
        localStorage.setItem("pacco_machines_v1",JSON.stringify(machines));
        localStorage.setItem("pacco_day3_products_v2",JSON.stringify(products));
        localStorage.setItem("pacco_day3_transactions_v2",JSON.stringify(transactions));
        return true;
    }catch(error){
        alert("Unable to save. Browser storage may be full.");
        return false;
    }
}

/* COMMON FUNCTIONS */
function escapeHTML(value){
    return String(value??"").replace(/[&<>"']/g,c=>({
        "&":"&amp;",
        "<":"&lt;",
        ">":"&gt;",
        '"':"&quot;",
        "'":"&#039;"
    }[c]));
}

function money(value){
    return "₹"+Number(value||0).toLocaleString("en-IN",{
        minimumFractionDigits:2,
        maximumFractionDigits:2
    });
}

function currentDate(){
    return new Date().toLocaleString("en-IN");
}

function emptyRow(message,columns){
    return `<tr><td colspan="${columns}" class="empty">${escapeHTML(message)}</td></tr>`;
}

function getMachineName(id){
    return machines.find(m=>m.id===id)?.name||"Unknown Machine";
}

/* PAGE NAVIGATION */
function showPage(pageId,button){
    document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
    document.querySelectorAll(".nav-btn").forEach(b=>b.classList.remove("active"));

    const page=document.getElementById(pageId);
    if(!page)return;

    page.classList.add("active");
    if(button)button.classList.add("active");

    if(pageId==="stock"){
        backToMachines();
    }
}

/* ADD MACHINE FORM */
function toggleAddMachineForm(){
    const panel=document.getElementById("addMachinePanel");
    panel.hidden=!panel.hidden;

    if(!panel.hidden){
        panel.scrollIntoView({behavior:"smooth",block:"start"});
        document.getElementById("newMachineName").focus();
    }
}

function closeAddMachineForm(){
    document.getElementById("addMachinePanel").hidden=true;
    document.getElementById("addMachineForm").reset();
}

/* ADD NEW MACHINE */
document.getElementById("addMachineForm").addEventListener("submit",function(e){
    e.preventDefault();

    const name=document.getElementById("newMachineName").value.trim();
    const description=document.getElementById("newMachineDescription").value.trim();

    if(!name||!description){
        alert("Please enter the machine name and description.");
        return;
    }

    const duplicate=machines.some(machine=>
        machine.name.toLowerCase()===name.toLowerCase()
    );

    if(duplicate){
        alert("This machine already exists. Please enter a different machine name.");
        return;
    }

    const machineId="MACHINE"+Date.now();

    const newMachine={
        id:machineId,
        name:name,
        code:machineId,
        description:description
    };

    machines.push(newMachine);

    if(!saveAll()){
        machines.pop();
        return;
    }

    alert("New machine added successfully!");
    closeAddMachineForm();
    renderAll();
});

/* DISPLAY MACHINE CARDS */
function renderMachines(){
    const grid=document.getElementById("machineGrid");

    grid.innerHTML=machines.map(machine=>{
        const machineProducts=products.filter(p=>p.machineId===machine.id);
        const count=machineProducts.length;

        const quantity=machineProducts
            .filter(p=>p.quantity!==null)
            .reduce((sum,p)=>sum+Number(p.quantity||0),0);

        return `
        <div class="machine-card">
            <div class="machine-card-top">
                <div class="machine-icon">⚙️</div>
                <h3>${escapeHTML(machine.name)}</h3>
                <p>Machine Code: ${escapeHTML(machine.code)}</p>
            </div>

            <div class="machine-card-body">
                <p>${escapeHTML(machine.description||"")}</p>

                <div class="machine-count">
                    <span>Spare Parts</span>
                    <strong>${count}</strong>
                </div>

                <div class="machine-count">
                    <span>Available Quantity</span>
                    <strong>${quantity}</strong>
                </div>

                <div class="machine-actions">
                    <button class="btn" type="button"
                        onclick="openMachine('${machine.id}')">
                        View Spare Parts
                    </button>

                    <button class="btn btn-machine-delete" type="button"
                        onclick="deleteMachine('${machine.id}')">
                        🗑 Delete Machine
                    </button>
                </div>
            </div>
        </div>`;
    }).join("");
}

/* DELETE MACHINE */
function deleteMachine(machineId){

    const machineIndex=machines.findIndex(m=>m.id===machineId);

    if(machineIndex===-1){
        alert("Machine not found.");
        return;
    }

    const machine=machines[machineIndex];

    const machineProducts=products.filter(
        p=>p.machineId===machineId
    );

    if(machineProducts.length>0){
        alert(
            "Cannot delete "+machine.name+
            " because it has "+machineProducts.length+
            " spare part(s) assigned to it. "+
            "Please move or remove those spare parts first."
        );
        return;
    }

    const confirmed=confirm(
        "Are you sure you want to delete "+machine.name+
        "?\n\nMachine Code: "+machine.code+
        "\n\nThis machine will be removed from the inventory."
    );

    if(!confirmed)return;

    machines.splice(machineIndex,1);

    if(!saveAll()){
        machines.splice(machineIndex,0,machine);
        return;
    }

    if(selectedMachineId===machineId){
        backToMachines();
    }

    renderAll();

    alert(machine.name+" deleted successfully!");
}

/* OPEN MACHINE STOCK */
function openMachine(id){
    const machine=machines.find(m=>m.id===id);
    if(!machine)return;

    closeAddMachineForm();
    closeSparePartForm();

    selectedMachineId=id;

    document.getElementById("machineView").hidden=true;
    document.getElementById("partsView").hidden=false;

    document.getElementById("selectedMachineTitle").textContent=machine.name+" - Spare Parts";
    document.getElementById("selectedMachineDescription").textContent=machine.description||"";
    document.getElementById("partsListTitle").textContent="📦 "+machine.name+" Spare Parts";
    document.getElementById("productSearch").value="";

    renderProducts();
}

/* BACK TO MACHINES */
function backToMachines(){
    closeAddMachineForm();
    closeSparePartForm();

    selectedMachineId=null;
    document.getElementById("machineView").hidden=false;
    document.getElementById("partsView").hidden=true;

    renderMachines();
}

/* ADD SPARE PART FORM */
function toggleAddSparePartForm(){
    const panel=document.getElementById("sparePartFormPanel");

    if(panel.hidden){
        openNewSparePartForm();
    }else{
        closeSparePartForm();
    }
}

function openNewSparePartForm(){
    document.getElementById("sparePartForm").reset();
    document.getElementById("editingProductId").value="";
    document.getElementById("sparePartFormTitle").textContent="➕ Add New Spare Part";
    document.getElementById("saveSparePartButton").textContent="💾 Save Spare Part";

    const quantityInput=document.getElementById("sparePartQuantity");
    quantityInput.required=true;
    quantityInput.value="";

    const panel=document.getElementById("sparePartFormPanel");
    panel.hidden=false;
    panel.scrollIntoView({behavior:"smooth",block:"start"});

    document.getElementById("sparePartName").focus();
}

function closeSparePartForm(){
    const panel=document.getElementById("sparePartFormPanel");
    const form=document.getElementById("sparePartForm");

    if(panel)panel.hidden=true;
    if(form)form.reset();

    const editingId=document.getElementById("editingProductId");
    if(editingId)editingId.value="";
}

/* EDIT EXISTING SPARE PART */
function editSparePart(productId){
    const product=products.find(p=>p.id===productId);
    if(!product)return;

    document.getElementById("editingProductId").value=product.id;
    document.getElementById("sparePartName").value=product.name||"";
    document.getElementById("sparePartSKU").value=product.sku||"";
    document.getElementById("sparePartSpecification").value=product.specification||"";
    document.getElementById("sparePartRack").value=product.rackNumber||"";
    document.getElementById("sparePartShelf").value=product.shelfNumber||"";
    document.getElementById("sparePartBin").value=product.binLocation||"";
    document.getElementById("sparePartPrice").value=product.price??0;
    document.getElementById("sparePartQuantity").value=product.quantity===null?"":product.quantity;
    document.getElementById("sparePartMinimum").value=product.minimum??"";

    document.getElementById("sparePartFormTitle").textContent="✏️ Edit Spare Part";
    document.getElementById("saveSparePartButton").textContent="💾 Update Spare Part";

    const panel=document.getElementById("sparePartFormPanel");
    panel.hidden=false;
    panel.scrollIntoView({behavior:"smooth",block:"start"});

    document.getElementById("sparePartName").focus();
}

/* DELETE SPARE PART */
function deleteSparePart(productId){
    const productIndex=products.findIndex(p=>p.id===productId);

    if(productIndex===-1){
        alert("Spare part not found.");
        return;
    }

    const product=products[productIndex];

    const confirmed=confirm(
        "Are you sure you want to delete \""+product.name+"\"?\n\nThis spare part will be removed from the inventory."
    );

    if(!confirmed)return;

    products.splice(productIndex,1);

    if(!saveAll()){
        products.splice(productIndex,0,product);
        return;
    }

    closeSparePartForm();
    renderAll();

    alert("Spare part deleted successfully!");
}

/* SAVE NEW OR UPDATED SPARE PART */
document.getElementById("sparePartForm").addEventListener("submit",function(e){
    e.preventDefault();

    if(!selectedMachineId){
        alert("Please select a machine first.");
        return;
    }

    const editingId=document.getElementById("editingProductId").value;
    const name=document.getElementById("sparePartName").value.trim();
    const sku=document.getElementById("sparePartSKU").value.trim();
    const specification=document.getElementById("sparePartSpecification").value.trim();
    const rackNumber=document.getElementById("sparePartRack").value.trim();
    const shelfNumber=document.getElementById("sparePartShelf").value.trim();
    const binLocation=document.getElementById("sparePartBin").value.trim();
    const priceValue=document.getElementById("sparePartPrice").value;
    const quantityValue=document.getElementById("sparePartQuantity").value;
    const minimumValue=document.getElementById("sparePartMinimum").value;

    if(!name||!sku||quantityValue===""){
        alert("Please enter Product Name, SKU and Quantity.");
        return;
    }

    const price=priceValue===""?0:Number(priceValue);
    const quantity=Number(quantityValue);
    const minimum=minimumValue===""?null:Number(minimumValue);

    if(!Number.isFinite(price)||price<0){
        alert("Please enter a valid price.");
        return;
    }

    if(!Number.isInteger(quantity)||quantity<0){
        alert("Please enter a valid whole-number quantity.");
        return;
    }

    if(minimum!==null&&(!Number.isInteger(minimum)||minimum<0)){
        alert("Please enter a valid minimum stock level.");
        return;
    }

    const duplicateSKU=products.some(p=>
        p.sku.toLowerCase()===sku.toLowerCase()&&p.id!==editingId
    );

    if(duplicateSKU){
        alert("This SKU already exists. Please use a different SKU.");
        return;
    }

    if(editingId){
        const product=products.find(p=>p.id===editingId);

        if(!product){
            alert("The spare part could not be found.");
            return;
        }

        const oldProduct={...product};

        Object.assign(product,{
            name,
            sku,
            specification,
            rackNumber,
            shelfNumber,
            binLocation,
            price,
            quantity,
            minimum
        });

        if(!saveAll()){
            Object.assign(product,oldProduct);
            return;
        }

        alert("Spare part updated successfully!");
    }else{
        const newProduct={
            id:"PAC"+Date.now(),
            name,
            sku,
            specification,
            rackNumber,
            shelfNumber,
            binLocation,
            price,
            quantity,
            minimum,
            machineId:selectedMachineId
        };

        products.push(newProduct);

        if(!saveAll()){
            products.pop();
            return;
        }

        alert("New spare part added successfully!");
    }

    closeSparePartForm();
    renderAll();
    renderProducts();
});

/* STOCK STATUS */
function getStatus(product){
    if(product.quantity===null||product.quantity===undefined){
        return '<span class="status pending">Unconfirmed</span>';
    }

    if(product.quantity===0){
        return '<span class="status out">Out of Stock</span>';
    }

    if(product.minimum!==null&&product.minimum!==undefined&&
       product.quantity<=Number(product.minimum)){
        return '<span class="status low">Low Stock</span>';
    }

    return '<span class="status normal">Available</span>';
}

/* DISPLAY PRODUCTS */
function renderProducts(){
    const table=document.getElementById("productTable");
    if(!selectedMachineId)return;

    const search=document.getElementById("productSearch").value.toLowerCase();

    const machineProducts=products.filter(p=>p.machineId===selectedMachineId);

    const filtered=machineProducts.filter(p=>
        (p.name||"").toLowerCase().includes(search)||
        (p.sku||"").toLowerCase().includes(search)||
        (p.rackNumber||"").toLowerCase().includes(search)||
        (p.shelfNumber||"").toLowerCase().includes(search)||
        (p.binLocation||"").toLowerCase().includes(search)
    );

    if(!filtered.length){
        table.innerHTML=emptyRow("No spare parts found for this machine.",11);
        return;
    }

    table.innerHTML=filtered.map((p,index)=>`
        <tr>
            <td>${index+1}</td>
            <td><strong>${escapeHTML(p.name)}</strong></td>
            <td>${escapeHTML(p.sku)}</td>
            <td>${escapeHTML(p.specification||"-")}</td>
            <td>${escapeHTML(p.rackNumber||"-")}</td>
            <td>${escapeHTML(p.shelfNumber||"-")}</td>
            <td>${escapeHTML(p.binLocation||"-")}</td>
            <td>${money(p.price)}</td>
            <td>${p.quantity===null?"Not Confirmed":p.quantity}</td>
            <td>${getStatus(p)}</td>
            <td class="action-cell">
                <button class="btn btn-edit" onclick="editSparePart('${p.id}')">✏️ Edit</button>
                <button class="btn btn-delete" onclick="deleteSparePart('${p.id}')">🗑 Delete</button>
            </td>
        </tr>
    `).join("");
}

document.getElementById("productSearch").addEventListener("input",renderProducts);

/* CSV EXPORT */
function csvEscape(value){
    return '"'+String(value??"").replace(/"/g,'""')+'"';
}

function exportProductsCSV(){
    const machine=machines.find(m=>m.id===selectedMachineId);
    if(!machine)return;

    const machineProducts=products.filter(p=>p.machineId===selectedMachineId);

    const headers=[
        "Machine","Product Name","SKU","Price","Quantity",
        "Low Stock Alert Level","Specification",
        "Warehouse Rack Number","Shelf Number","Bin Location"
    ];

    const rows=machineProducts.map(p=>[
        machine.name,p.name,p.sku,p.price,
        p.quantity===null?"":p.quantity,p.minimum,
        p.specification||"",p.rackNumber||"",
        p.shelfNumber||"",p.binLocation||""
    ]);

    const csv=[headers,...rows]
        .map(row=>row.map(csvEscape).join(","))
        .join("\r\n");

    const blob=new Blob(["\uFEFF"+csv],{type:"text/csv;charset=utf-8;"});
    const url=URL.createObjectURL(blob);
    const link=document.createElement("a");

    link.href=url;
    link.download=machine.code+"_Spare_Parts.csv";

    document.body.appendChild(link);
    link.click();
    link.remove();

    URL.revokeObjectURL(url);
}

/* TRANSACTION OPTIONS */
function renderTransactionOptions(){
    const machineSelect=document.getElementById("transactionMachine");
    const productSelect=document.getElementById("transactionProduct");

    const previousMachine=machineSelect.value;
    const previousProduct=productSelect.value;

    machineSelect.innerHTML='<option value="">Select Machine</option>';

    machines.forEach(m=>{
        const option=document.createElement("option");
        option.value=m.id;
        option.textContent=m.name;
        machineSelect.appendChild(option);
    });

    if(machines.some(m=>m.id===previousMachine)){
        machineSelect.value=previousMachine;
    }

    productSelect.innerHTML='<option value="">Select Spare Part</option>';

    const machineId=machineSelect.value;

    products.filter(p=>p.machineId===machineId).forEach(p=>{
        const option=document.createElement("option");
        option.value=p.id;
        option.textContent=p.name+" ("+p.sku+")";

        if(p.quantity===null){
            option.disabled=true;
            option.textContent+=" - Quantity Unconfirmed";
        }

        productSelect.appendChild(option);
    });

    if(products.some(p=>
        p.id===previousProduct&&
        p.machineId===machineId&&
        p.quantity!==null
    )){
        productSelect.value=previousProduct;
    }
}

document.getElementById("transactionMachine").addEventListener("change",function(){
    document.getElementById("transactionProduct").value="";
    renderTransactionOptions();
});

/* RECORD TRANSACTIONS */
document.getElementById("transactionForm").addEventListener("submit",function(e){
    e.preventDefault();

    const productId=document.getElementById("transactionProduct").value;
    const type=document.getElementById("transactionType").value;
    const quantity=Number(document.getElementById("transactionQuantity").value);

    const product=products.find(p=>p.id===productId);

    if(!product){
        alert("Please select a valid spare part.");
        return;
    }

    if(!Number.isInteger(quantity)||quantity<=0){
        alert("Enter a valid quantity.");
        return;
    }

    if(product.quantity===null){
        alert("Please confirm the current stock quantity first.");
        return;
    }

    if(type==="Outward"&&quantity>product.quantity){
        alert("Insufficient stock! Available quantity: "+product.quantity);
        return;
    }

    const oldQuantity=product.quantity;

    product.quantity=type==="Inward"
        ?product.quantity+quantity
        :product.quantity-quantity;

    transactions.unshift({
        id:Date.now(),
        date:currentDate(),
        machineId:product.machineId,
        machineName:getMachineName(product.machineId),
        productId:product.id,
        productName:product.name,
        type,
        quantity
    });

    if(!saveAll()){
        product.quantity=oldQuantity;
        transactions.shift();
        return;
    }

    this.reset();
    alert("Stock transaction recorded successfully!");
    renderAll();
});

/* TRANSACTION HISTORY */
function renderTransactions(){
    const table=document.getElementById("transactionTable");
    const recent=document.getElementById("recentTransactions");

    if(!transactions.length){
        table.innerHTML=emptyRow("No transactions recorded yet.",5);
        recent.innerHTML=emptyRow("No recent transactions.",5);
        return;
    }

    table.innerHTML=transactions.map(t=>`
        <tr>
            <td>${escapeHTML(t.date)}</td>
            <td>${escapeHTML(t.machineName||getMachineName(t.machineId))}</td>
            <td>${escapeHTML(t.productName)}</td>
            <td>
                <span class="status ${t.type==="Inward"?"normal":"out"}">
                    ${t.type==="Inward"?"Stock Inward":"Stock Outward"}
                </span>
            </td>
            <td>${Number(t.quantity)||0}</td>
        </tr>
    `).join("");

    recent.innerHTML=transactions.slice(0,5).map(t=>`
        <tr>
            <td>${escapeHTML(t.date)}</td>
            <td>${escapeHTML(t.machineName||getMachineName(t.machineId))}</td>
            <td>${escapeHTML(t.productName)}</td>
            <td>${escapeHTML(t.type)}</td>
            <td>${Number(t.quantity)||0}</td>
        </tr>
    `).join("");
}

/* DASHBOARD */
function renderDashboard(){
    const totalProducts=products.length;

    const totalOutward=transactions
        .filter(t=>t.type==="Outward")
        .reduce((sum,t)=>sum+Number(t.quantity||0),0);

    const availableStock=products.reduce(
        (sum,p)=>sum+(p.quantity===null?0:Number(p.quantity||0)),0
    );

    const lowStock=products.filter(p=>
        p.quantity!==null&&
        p.quantity>0&&
        p.minimum!==null&&
        p.minimum!==undefined&&
        p.quantity<=Number(p.minimum)
    ).length;

    const pending=products.filter(p=>
        p.quantity===null||p.quantity===undefined
    ).length;

    document.getElementById("totalMachines").textContent=machines.length;
    document.getElementById("totalProducts").textContent=totalProducts;
    document.getElementById("totalOutward").textContent=totalOutward;
    document.getElementById("availableStock").textContent=availableStock;
    document.getElementById("lowStockCount").textContent=lowStock;
    document.getElementById("pendingCount").textContent=pending;
}

/* DIRECTOR PHOTO UPLOAD */
function loadDirectorPhoto(){
    const savedPhoto=localStorage.getItem("pacco_director_photo");
    const image=document.getElementById("DirectorImage");
    const placeholder=document.getElementById("photoPlaceholder");

    if(savedPhoto){
        image.src=savedPhoto;
        image.style.display="block";
        placeholder.style.display="none";
    }else{
        image.style.display="none";
        placeholder.style.display="block";
    }
}

document.getElementById("DirectorPhotoUpload").addEventListener("change",function(){
    const file=this.files[0];
    if(!file)return;

    if(!file.type.startsWith("image/")){
        alert("Please select a valid image.");
        this.value="";
        return;
    }

    if(file.size>2*1024*1024){
        alert("Please select an image smaller than 2 MB.");
        this.value="";
        return;
    }

    const reader=new FileReader();

    reader.onload=function(e){
        try{
            localStorage.setItem("pacco_director_photo",e.target.result);
            loadDirectorPhoto();
            alert("Director photo uploaded successfully!");
        }catch(error){
            alert("Unable to save photo. Browser storage may be full.");
        }
    };

    reader.readAsDataURL(file);
});

/* INITIALIZE WEBSITE */
function renderAll(){
    renderMachines();
    renderProducts();
    renderTransactions();
    renderDashboard();
    renderTransactionOptions();
}

renderAll();
loadDirectorPhoto();
saveAll();

</script>

</body>
</html>