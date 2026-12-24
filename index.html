<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DCN Informática — Controle de Compras, Estoque e Garantia</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <style>
    :root {
      --bg: #f4f5f7;
      --surface: #ffffff;
      --surface-2: #f9fafb;
      --text: #111827;
      --muted: #6b7280;
      --border: #e5e7eb;
      --red: #dc2626;
      --red-dark: #b91c1c;
      --black: #111111;
      --green: #16a34a;
      --amber: #d97706;
      --shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
      --radius: 12px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; }

    header {
      background: var(--surface);
      border-bottom: 3px solid var(--red);
      box-shadow: var(--shadow);
      padding: 16px 24px;
      position: sticky;
      top: 0;
      z-index: 40;
    }
    .header-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .brand { display: flex; align-items: center; gap: 16px; }
    .brand-logo {
      width: 68px;
      height: 68px;
      border-radius: 12px;
      background: var(--black);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 20px;
      letter-spacing: -0.5px;
      overflow: hidden;
      border: 2px solid var(--red);
      flex-shrink: 0;
    }
    .brand-logo img { width: 100%; height: 100%; object-fit: contain; background: #fff; }
    .brand-info h1 { font-size: 20px; font-weight: 800; color: var(--black); }
    .brand-info p { font-size: 12px; color: var(--muted); margin-top: 2px; line-height: 1.4; }
    .header-actions { display: flex; flex-wrap: wrap; gap: 8px; }

    button, .btn {
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.15s ease;
    }
    .btn-red { background: var(--red); color: #fff; }
    .btn-red:hover { background: var(--red-dark); }
    .btn-black { background: var(--black); color: #fff; }
    .btn-black:hover { background: #27272a; }
    .btn-outline { background: var(--surface); color: var(--text); border: 1px solid var(--border); }
    .btn-outline:hover { background: var(--surface-2); border-color: #d1d5db; }
    .btn-green { background: var(--green); color: #fff; }
    .btn-green:hover { background: #15803d; }
    .btn-sm { padding: 6px 10px; font-size: 12px; }

    main { max-width: 1280px; margin: 20px auto; padding: 0 16px; }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }
    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--black);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
    }
    .kpi-card.red { border-left-color: var(--red); }
    .kpi-card.green { border-left-color: var(--green); }
    .kpi-card.amber { border-left-color: var(--amber); }
    .kpi-label { font-size: 12px; color: var(--muted); font-weight: 600; text-transform: uppercase; letter-spacing: 0.4px; }
    .kpi-value { font-size: 22px; font-weight: 800; margin-top: 6px; color: var(--black); }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }
    .tab-btn {
      background: var(--surface);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 10px 16px;
      border-radius: 10px;
      font-weight: 700;
    }
    .tab-btn.active {
      background: var(--black);
      color: #fff;
      border-color: var(--black);
    }
    .tab-badge {
      background: var(--red);
      color: #fff;
      font-size: 11px;
      padding: 2px 7px;
      border-radius: 999px;
      margin-left: 4px;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
      align-items: center;
      justify-content: space-between;
    }
    .search-input {
      flex: 1;
      min-width: 240px;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--surface);
      font-size: 14px;
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 16px;
    }
    .item-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
    }
    .card-photo {
      height: 170px;
      background: #f3f4f6;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      border-bottom: 1px solid var(--border);
    }
    .card-photo img { width: 100%; height: 100%; object-fit: contain; padding: 6px; }
    .card-photo-empty { color: var(--muted); font-size: 13px; }
    .badge-top {
      position: absolute;
      top: 10px;
      left: 10px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      color: #fff;
      background: var(--black);
    }
    .badge-top.transito { background: var(--amber); }
    .badge-top.disponivel { background: var(--green); }
    .badge-top.vendido { background: var(--red); }

    .card-body { padding: 14px; flex: 1; display: flex; flex-direction: column; gap: 8px; }
    .card-title { font-size: 15px; font-weight: 800; color: var(--black); }
    .card-meta { font-size: 12px; color: var(--muted); line-height: 1.5; }
    .card-sn {
      background: #f9fafb;
      border: 1px dashed #d1d5db;
      padding: 6px 8px;
      border-radius: 6px;
      font-size: 12px;
      font-family: monospace;
      color: var(--black);
    }
    .warranty-badge {
      display: inline-block;
      padding: 4px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
    }
    .w-ok { background: #dcfce7; color: #166534; }
    .w-warn { background: #fef3c7; color: #92400e; }
    .w-exp { background: #fee2e2; color: #991b1b; }

    .price-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      background: var(--surface-2);
      padding: 8px;
      border-radius: 8px;
      border: 1px solid var(--border);
      text-align: center;
      margin-top: 4px;
    }
    .price-row small { display: block; font-size: 10px; color: var(--muted); text-transform: uppercase; }
    .price-row strong { font-size: 13px; color: var(--black); }
    .price-row strong.profit { color: var(--green); }

    .card-footer {
      padding: 12px 14px;
      border-top: 1px solid var(--border);
      background: var(--surface-2);
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: flex-end;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
      overflow-y: auto;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--surface);
      border-radius: 14px;
      width: 100%;
      max-width: 720px;
      max-height: 92vh;
      overflow-y: auto;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
      border-top: 5px solid var(--red);
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      background: var(--surface);
      z-index: 5;
    }
    .modal-header h2 { font-size: 18px; font-weight: 800; }
    .modal-body { padding: 20px; display: flex; flex-direction: column; gap: 14px; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      background: var(--surface-2);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
    }
    .field { display: flex; flex-direction: column; gap: 5px; }
    .field label { font-size: 12px; font-weight: 700; color: var(--text); }
    .field input, .field select, .field textarea {
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 14px;
      background: #fff;
    }
    .field-inline { display: flex; gap: 6px; }
    .field-inline select { flex: 1; }

    .photos-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    .photo-slot {
      border: 2px dashed #d1d5db;
      border-radius: 10px;
      height: 110px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      color: var(--muted);
      cursor: pointer;
      position: relative;
      overflow: hidden;
      background: #fafafa;
      text-align: center;
      padding: 4px;
    }
    .photo-slot img { width: 100%; height: 100%; object-fit: cover; }
    .photo-slot .remove-img {
      position: absolute;
      top: 4px;
      right: 4px;
      background: rgba(220,38,38,0.9);
      color: #fff;
      border: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      font-size: 11px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }
    .ocr-status { font-size: 12px; color: var(--red); font-weight: 600; min-height: 18px; }

    #pdf-area { position: fixed; left: -9999px; top: 0; width: 794px; background: #fff; color: #111; padding: 32px; }
    .pdf-box { border: 1px solid #d1d5db; padding: 24px; border-radius: 8px; background: #fff; }
    .pdf-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #dc2626; padding-bottom: 14px; margin-bottom: 18px; }
    .pdf-title { font-size: 20px; font-weight: 800; color: #111; }
    .pdf-table { width: 100%; border-collapse: collapse; margin: 14px 0; font-size: 13px; }
    .pdf-table th, .pdf-table td { border: 1px solid #d1d5db; padding: 8px 10px; text-align: left; }
    .pdf-table th { background: #f3f4f6; }
    .pdf-clauses { font-size: 11px; color: #374151; line-height: 1.5; margin-top: 16px; border-top: 1px solid #e5e7eb; padding-top: 12px; }
    .pdf-sign { display: flex; justify-content: space-between; margin-top: 40px; gap: 30px; text-align: center; font-size: 12px; }
    .pdf-sign div { flex: 1; border-top: 1px solid #111; padding-top: 6px; }

    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 48px 20px;
      background: var(--surface);
      border: 1px dashed #d1d5db;
      border-radius: var(--radius);
      color: var(--muted);
    }

    @media (max-width: 640px) {
      .photos-grid { grid-template-columns: repeat(2, 1fr); }
      .header-inner { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="brand">
      <div class="brand-logo" id="headerLogo">DCN</div>
      <div class="brand-info">
        <h1 id="headerStoreName">DCN Informática</h1>
        <p id="headerStoreDetails">CNPJ: 50.329.483/0001-40 | Rua Rio Araguaia, 862 - Jardim Iracema, Fortaleza - CE<br>Controle de Compras, Fornecedores, Estoque e Termos de Garantia</p>
      </div>
    </div>
    <div class="header-actions">
      <button class="btn btn-red" onclick="openPurchaseModal()">+ Nova Compra</button>
      <button class="btn btn-black" onclick="openQuickSaleModal()">Nova Venda</button>
      <button class="btn btn-outline" onclick="openSettingsModal()">Loja</button>
      <button class="btn btn-outline" onclick="exportJSON()">Backup JSON</button>
      <button class="btn btn-outline" onclick="exportCSV()">CSV</button>
      <label class="btn btn-outline" style="cursor:pointer;">
        Restaurar
        <input type="file" accept=".json" style="display:none" onchange="importJSON(event)" />
      </label>
    </div>
  </div>
</header>

<main>
  <div class="kpi-grid">
    <div class="kpi-card">
      <div class="kpi-label">Investido em Estoque</div>
      <div class="kpi-value" id="kpiInvestido">R$ 0,00</div>
    </div>
    <div class="kpi-card amber">
      <div class="kpi-label">Em Trânsito / A Receber</div>
      <div class="kpi-value" id="kpiTransito">R$ 0,00</div>
    </div>
    <div class="kpi-card green">
      <div class="kpi-label">Projeção de Venda (Estoque)</div>
      <div class="kpi-value" id="kpiProjecao">R$ 0,00</div>
    </div>
    <div class="kpi-card red">
      <div class="kpi-label">Lucro Realizado (Vendidos)</div>
      <div class="kpi-value" id="kpiLucro">R$ 0,00</div>
    </div>
  </div>

  <div class="tabs">
    <button class="tab-btn active" onclick="setTab('todos', this)">Todos <span class="tab-badge" id="cnt-todos">0</span></button>
    <button class="tab-btn" onclick="setTab('transito', this)">Em Trânsito <span class="tab-badge" id="cnt-transito">0</span></button>
    <button class="tab-btn" onclick="setTab('disponivel', this)">Disponíveis à Venda <span class="tab-badge" id="cnt-disponivel">0</span></button>
    <button class="tab-btn" onclick="setTab('vendido', this)">Vendidos <span class="tab-badge" id="cnt-vendido">0</span></button>
  </div>

  <div class="toolbar">
    <input type="text" class="search-input" id="searchInput" placeholder="Buscar por produto, S/N, fornecedor, pedido, plataforma ou cliente..." oninput="render()" />
  </div>

  <div class="cards-grid" id="cardsGrid"></div>
</main>

<div class="modal-backdrop" id="purchaseModal">
  <div class="modal">
    <div class="modal-header">
      <h2 id="purchaseModalTitle">Cadastrar Nova Compra / Produto</h2>
      <button class="btn btn-outline btn-sm" onclick="closeModal('purchaseModal')">X</button>
    </div>
    <div class="modal-body">
      <input type="hidden" id="editId" />

      <div class="form-grid">
        <div class="field" style="grid-column: span 2;">
          <label>Nome do Produto *</label>
          <input type="text" id="pNome" placeholder="Ex: Placa de Vídeo GTX 750 Ti 4GB" />
        </div>
        <div class="field">
          <label>Fornecedor</label>
          <div class="field-inline">
            <select id="pFornecedor"></select>
            <button type="button" class="btn btn-black btn-sm" onclick="addSupplier()">+ Novo</button>
          </div>
        </div>
        <div class="field">
          <label>Plataforma</label>
          <select id="pPlataforma">
            <option>Mercado Livre</option>
            <option>Amazon</option>
            <option>Kabum</option>
            <option>WhatsApp</option>
            <option>Distribuidor</option>
            <option>Shopee</option>
            <option>AliExpress</option>
            <option>Outra</option>
          </select>
        </div>
        <div class="field">
          <label>Nº do Pedido</label>
          <input type="text" id="pPedido" placeholder="Ex: #2000009123" />
        </div>
        <div class="field">
          <label>Data da Compra</label>
          <input type="date" id="pDataCompra" />
        </div>
        <div class="field">
          <label>Status</label>
          <select id="pStatus">
            <option value="transito">Em Trânsito</option>
            <option value="disponivel">Disponível à Venda (Recebido)</option>
            <option value="vendido">Vendido</option>
          </select>
        </div>
        <div class="field">
          <label>Garantia (Fornecedor/Loja)</label>
          <select id="pGarantiaMeses">
            <option value="3">3 meses (90 dias - Legal)</option>
            <option value="6">6 meses</option>
            <option value="12">12 meses (1 ano)</option>
          </select>
        </div>
        <div class="field">
          <label>Número de Série (S/N)</label>
          <input type="text" id="pSN" placeholder="Digite ou leia da foto abaixo" />
        </div>
        <div class="field">
          <label>Preço de Custo (R$)</label>
          <input type="number" step="0.01" id="pCusto" placeholder="0.00" oninput="calcProfitPreview()" />
        </div>
        <div class="field">
          <label>Preço de Venda (R$)</label>
          <input type="number" step="0.01" id="pVenda" placeholder="0.00" oninput="calcProfitPreview()" />
        </div>
        <div class="field">
          <label>Lucro / Margem Estimada</label>
          <input type="text" id="pLucroPreview" readonly style="background:#f3f4f6; font-weight:700; color:#16a34a;" />
        </div>
      </div>

      <div class="field">
        <label>Fotos do Produto (até 4 fotos — leitura automática de S/N/Número de Série ao enviar)</label>
        <div class="photos-grid" id="photosGrid"></div>
        <div class="ocr-status" id="ocrStatus"></div>
      </div>

      <div class="field">
        <label>Observações</label>
        <textarea id="pObs" rows="2" placeholder="Ex: Testado em bancada, caixa original, lacre intacto..."></textarea>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('purchaseModal')">Cancelar</button>
      <button class="btn btn-red" onclick="savePurchase()">Salvar Produto</button>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="saleModal">
  <div class="modal" style="max-width:520px;">
    <div class="modal-header">
      <h2>Registrar Venda & Termo de Garantia</h2>
      <button class="btn btn-outline btn-sm" onclick="closeModal('saleModal')">X</button>
    </div>
    <div class="modal-body">
      <div class="field">
        <label>Produto Disponível *</label>
        <select id="sProdutoId" onchange="fillSalePrice()"></select>
      </div>
      <div class="form-grid">
        <div class="field">
          <label>Nome do Cliente *</label>
          <input type="text" id="sCliente" placeholder="Nome completo" />
        </div>
        <div class="field">
          <label>CPF / CNPJ do Cliente</label>
          <input type="text" id="sCpf" placeholder="000.000.000-00" />
        </div>
        <div class="field">
          <label>Telefone / WhatsApp</label>
          <input type="text" id="sTelefone" placeholder="(85) 99999-9999" />
        </div>
        <div class="field">
          <label>Data da Venda</label>
          <input type="date" id="sDataVenda" />
        </div>
        <div class="field">
          <label>Valor Final da Venda (R$)</label>
          <input type="number" step="0.01" id="sValor" />
        </div>
        <div class="field">
          <label>Garantia para o Cliente</label>
          <select id="sGarantiaMeses">
            <option value="3">3 meses (90 dias - CDC)</option>
            <option value="6">6 meses</option>
            <option value="12">12 meses (1 ano)</option>
          </select>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('saleModal')">Cancelar</button>
      <button class="btn btn-green" onclick="confirmSale()">Confirmar Venda</button>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="settingsModal">
  <div class="modal" style="max-width:520px;">
    <div class="modal-header">
      <h2>Dados da Loja & Logo</h2>
      <button class="btn btn-outline btn-sm" onclick="closeModal('settingsModal')">X</button>
    </div>
    <div class="modal-body">
      <div class="field">
        <label>Nome da Loja</label>
        <input type="text" id="cfgNome" />
      </div>
      <div class="field">
        <label>CNPJ</label>
        <input type="text" id="cfgCnpj" />
      </div>
      <div class="field">
        <label>Endereço Completo</label>
        <input type="text" id="cfgEndereco" />
      </div>
      <div class="field">
        <label>WhatsApp / Telefone</label>
        <input type="text" id="cfgTelefone" />
      </div>
      <div class="field">
        <label>Logo da Loja (imagem)</label>
        <input type="file" accept="image/*" onchange="uploadLogo(event)" />
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('settingsModal')">Cancelar</button>
      <button class="btn btn-black" onclick="saveSettings()">Salvar Configurações</button>
    </div>
  </div>
</div>

<div id="pdf-area"></div>

<script>
  const STORAGE_KEY = 'dcn_controle_compras_v1';
  const SUPPLIERS_KEY = 'dcn_fornecedores_v1';
  const SETTINGS_KEY = 'dcn_loja_config_v1';

  let items = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  let suppliers = JSON.parse(localStorage.getItem(SUPPLIERS_KEY) || '["Fagundez", "Vaip", "Golden", "Mercado Livre", "Kabum", "Amazon"]');
  let settings = JSON.parse(localStorage.getItem(SETTINGS_KEY) || JSON.stringify({
    nome: 'DCN Informática',
    cnpj: '50.329.483/0001-40',
    endereco: 'Rua Rio Araguaia, 862 - Jardim Iracema, Fortaleza - CE',
    telefone: '',
    logo: ''
  }));

  let currentTab = 'todos';
  let tempPhotos = ['', '', '', ''];

  function saveAll() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
    localStorage.setItem(SUPPLIERS_KEY, JSON.stringify(suppliers));
    localStorage.setItem(SETTINGS_KEY, JSON.stringify(settings));
  }

  function fmtBRL(v) {
    return (Number(v) || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
  }

  function fmtDate(iso) {
    if (!iso) return '-';
    const [y, m, d] = iso.split('-');
    return `${d}/${m}/${y}`;
  }

  function addMonths(dateIso, months) {
    if (!dateIso) return '';
    const d = new Date(dateIso + 'T12:00:00');
    d.setMonth(d.getMonth() + Number(months || 3));
    return d.toISOString().split('T')[0];
  }

  function daysUntil(dateIso) {
    if (!dateIso) return null;
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const target = new Date(dateIso + 'T12:00:00');
    target.setHours(0, 0, 0, 0);
    return Math.ceil((target - today) / (1000 * 60 * 60 * 24));
  }

  function applySettingsUI() {
    document.getElementById('headerStoreName').textContent = settings.nome;
    document.getElementById('headerStoreDetails').innerHTML =
      `CNPJ: ${settings.cnpj} | ${settings.endereco}${settings.telefone ? ' | ' + settings.telefone : ''}<br>Controle de Compras, Fornecedores, Estoque e Termos de Garantia`;
    const logoEl = document.getElementById('headerLogo');
    if (settings.logo) {
      logoEl.innerHTML = `<img src="${settings.logo}" alt="Logo">`;
    } else {
      logoEl.textContent = 'DCN';
    }
  }

  function setTab(tab, btn) {
    currentTab = tab;
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    if (btn) btn.classList.add('active');
    render();
  }

  function updateKPIs() {
    const inv = items.filter(i => i.status === 'disponivel').reduce((s, i) => s + Number(i.custo || 0), 0);
    const tr = items.filter(i => i.status === 'transito').reduce((s, i) => s + Number(i.custo || 0), 0);
    const proj = items.filter(i => i.status === 'disponivel').reduce((s, i) => s + Number(i.venda || 0), 0);
    const lucro = items.filter(i => i.status === 'vendido').reduce((s, i) => s + (Number(i.valorVendaFinal || i.venda || 0) - Number(i.custo || 0)), 0);

    document.getElementById('kpiInvestido').textContent = fmtBRL(inv);
    document.getElementById('kpiTransito').textContent = fmtBRL(tr);
    document.getElementById('kpiProjecao').textContent = fmtBRL(proj);
    document.getElementById('kpiLucro').textContent = fmtBRL(lucro);

    document.getElementById('cnt-todos').textContent = items.length;
    document.getElementById('cnt-transito').textContent = items.filter(i => i.status === 'transito').length;
    document.getElementById('cnt-disponivel').textContent = items.filter(i => i.status === 'disponivel').length;
    document.getElementById('cnt-vendido').textContent = items.filter(i => i.status === 'vendido').length;
  }

  function render() {
    updateKPIs();
    const q = document.getElementById('searchInput').value.toLowerCase().trim();
    const grid = document.getElementById('cardsGrid');

    const filtered = items.filter(item => {
      if (currentTab !== 'todos' && item.status !== currentTab) return false;
      if (!q) return true;
      const hay = [item.nome, item.sn, item.fornecedor, item.pedido, item.plataforma, item.cliente].join(' ').toLowerCase();
      return hay.includes(q);
    });

    if (!filtered.length) {
      grid.innerHTML = `<div class="empty-state">Nenhum item encontrado nesta aba.<br><br><button class="btn btn-red" onclick="openPurchaseModal()">+ Cadastrar Primeira Compra</button></div>`;
      return;
    }

    grid.innerHTML = filtered.map(item => {
      const mainImg = (item.fotos || []).find(Boolean);
      const statusLabel = item.status === 'transito' ? 'Em Trânsito' : item.status === 'disponivel' ? 'Disponível à Venda' : 'Vendido';
      const vendaRef = item.status === 'vendido' ? Number(item.valorVendaFinal || item.venda || 0) : Number(item.venda || 0);
      const lucro = vendaRef - Number(item.custo || 0);

      let warrantyHtml = '';
      if (item.status === 'disponivel' && item.dataRecebimento) {
        const end = addMonths(item.dataRecebimento, item.garantiaMeses || 3);
        const days = daysUntil(end);
        const cls = days < 0 ? 'w-exp' : days <= 15 ? 'w-warn' : 'w-ok';
        warrantyHtml = `<span class="warranty-badge ${cls}">Garantia forn.: até ${fmtDate(end)} (${days < 0 ? 'vencida' : days + 'd'})</span>`;
      } else if (item.status === 'vendido' && item.dataVenda) {
        const end = addMonths(item.dataVenda, item.garantiaClienteMeses || item.garantiaMeses || 3);
        const days = daysUntil(end);
        const cls = days < 0 ? 'w-exp' : days <= 15 ? 'w-warn' : 'w-ok';
        warrantyHtml = `<span class="warranty-badge ${cls}">Garantia cliente: até ${fmtDate(end)} (${days < 0 ? 'vencida' : days + 'd'})</span>`;
      }

      return `
        <div class="item-card">
          <div class="card-photo">
            <span class="badge-top ${item.status}">${statusLabel}</span>
            ${mainImg ? `<img src="${mainImg}" alt="${item.nome}">` : `<div class="card-photo-empty">Sem foto</div>`}
          </div>
          <div class="card-body">
            <div class="card-title">${item.nome}</div>
            <div class="card-meta">
              <strong>Fornecedor:</strong> ${item.fornecedor || '-'} (${item.plataforma || '-'})<br>
              <strong>Pedido:</strong> ${item.pedido || '-'} | <strong>Compra:</strong> ${fmtDate(item.dataCompra)}
              ${item.cliente ? `<br><strong>Cliente:</strong> ${item.cliente}` : ''}
            </div>
            ${item.sn ? `<div class="card-sn">S/N: ${item.sn}</div>` : ''}
            ${warrantyHtml}
            <div class="price-row">
              <div><small>Custo</small><strong>${fmtBRL(item.custo)}</strong></div>
              <div><small>${item.status === 'vendido' ? 'Vendido' : 'Venda'}</small><strong>${fmtBRL(vendaRef)}</strong></div>
              <div><small>Lucro</small><strong class="profit">${fmtBRL(lucro)}</strong></div>
            </div>
          </div>
          <div class="card-footer">
            ${item.status === 'transito' ? `<button class="btn btn-green btn-sm" onclick="markReceived('${item.id}')">Recebido</button>` : ''}
            ${item.status === 'disponivel' ? `<button class="btn btn-black btn-sm" onclick="openSaleModal('${item.id}')">Vender</button>` : ''}
            ${item.status === 'vendido' ? `<button class="btn btn-red btn-sm" onclick="generateWarrantyPDF('${item.id}')">Termo PDF</button>` : ''}
            <button class="btn btn-outline btn-sm" onclick="editPurchase('${item.id}')">Editar</button>
            <button class="btn btn-outline btn-sm" onclick="deletePurchase('${item.id}')">Excluir</button>
          </div>
        </div>
      `;
    }).join('');
  }

  function populateSuppliers(selected) {
    const sel = document.getElementById('pFornecedor');
    sel.innerHTML = suppliers.map(s => `<option value="${s}" ${s === selected ? 'selected' : ''}>${s}</option>`).join('');
  }

  function addSupplier() {
    const name = prompt('Nome do novo fornecedor:');
    if (!name || !name.trim()) return;
    const clean = name.trim();
    if (!suppliers.includes(clean)) {
      suppliers.push(clean);
      saveAll();
    }
    populateSuppliers(clean);
  }

  function openPurchaseModal() {
    document.getElementById('editId').value = '';
    document.getElementById('purchaseModalTitle').textContent = 'Cadastrar Nova Compra / Produto';
    document.getElementById('pNome').value = '';
    populateSuppliers();
    document.getElementById('pPlataforma').value = 'Mercado Livre';
    document.getElementById('pPedido').value = '';
    document.getElementById('pDataCompra').value = new Date().toISOString().split('T')[0];
    document.getElementById('pStatus').value = 'transito';
    document.getElementById('pGarantiaMeses').value = '3';
    document.getElementById('pSN').value = '';
    document.getElementById('pCusto').value = '';
    document.getElementById('pVenda').value = '';
    document.getElementById('pLucroPreview').value = '';
    document.getElementById('pObs').value = '';
    document.getElementById('ocrStatus').textContent = '';
    tempPhotos = ['', '', '', ''];
    renderPhotoSlots();
    openModal('purchaseModal');
  }

  function editPurchase(id) {
    const item = items.find(i => i.id === id);
    if (!item) return;
    document.getElementById('editId').value = item.id;
    document.getElementById('purchaseModalTitle').textContent = 'Editar Produto';
    document.getElementById('pNome').value = item.nome || '';
    populateSuppliers(item.fornecedor);
    document.getElementById('pPlataforma').value = item.plataforma || 'Mercado Livre';
    document.getElementById('pPedido').value = item.pedido || '';
    document.getElementById('pDataCompra').value = item.dataCompra || '';
    document.getElementById('pStatus').value = item.status || 'transito';
    document.getElementById('pGarantiaMeses').value = item.garantiaMeses || '3';
    document.getElementById('pSN').value = item.sn || '';
    document.getElementById('pCusto').value = item.custo || '';
    document.getElementById('pVenda').value = item.venda || '';
    document.getElementById('pObs').value = item.obs || '';
    document.getElementById('ocrStatus').textContent = '';
    tempPhotos = [...(item.fotos || []), '', '', '', ''].slice(0, 4);
    renderPhotoSlots();
    calcProfitPreview();
    openModal('purchaseModal');
  }

  function calcProfitPreview() {
    const c = Number(document.getElementById('pCusto').value || 0);
    const v = Number(document.getElementById('pVenda').value || 0);
    const l = v - c;
    const m = c > 0 ? ((l / c) * 100).toFixed(1) : '0.0';
    document.getElementById('pLucroPreview').value = `${fmtBRL(l)} (${m}%)`;
  }

  function renderPhotoSlots() {
    const grid = document.getElementById('photosGrid');
    grid.innerHTML = tempPhotos.map((src, idx) => `
      <div class="photo-slot" onclick="document.getElementById('fileSlot${idx}').click()">
        ${src
          ? `<img src="${src}" alt="Foto ${idx+1}"><button type="button" class="remove-img" onclick="event.stopPropagation(); removePhoto(${idx})">×</button>`
          : `<span>+ Foto ${idx+1}</span>`
        }
        <input type="file" id="fileSlot${idx}" accept="image/*" style="display:none" onchange="handlePhoto(event, ${idx})" />
      </div>
    `).join('');
  }

  function removePhoto(idx) {
    tempPhotos[idx] = '';
    renderPhotoSlots();
  }

  function handlePhoto(e, idx) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = async (ev) => {
      tempPhotos[idx] = ev.target.result;
      renderPhotoSlots();
      if (!document.getElementById('pSN').value.trim() && window.Tesseract) {
        const status = document.getElementById('ocrStatus');
        status.textContent = 'Lendo número de série (S/N) da imagem...';
        try {
          const { data: { text } } = await Tesseract.recognize(ev.target.result, 'eng');
          const match = text.match(/(?:S\/?N|SERIAL|N[ÚU]MERO\s*DE\s*S[ÉE]RIE)[:\s#\-]*([A-Z0-9\-]{5,})/i);
          if (match && match[1]) {
            document.getElementById('pSN').value = match[1].trim();
            status.textContent = `S/N identificado: ${match[1].trim()}`;
          } else {
            status.textContent = 'Nenhum S/N claro detectado na foto. Você pode digitar manualmente.';
          }
        } catch {
          status.textContent = 'Não foi possível ler o texto da foto automaticamente.';
        }
      }
    };
    reader.readAsDataURL(file);
  }

  function savePurchase() {
    const nome = document.getElementById('pNome').value.trim();
    if (!nome) return alert('Informe o nome do produto.');
    const editId = document.getElementById('editId').value;
    const existing = editId ? items.find(i => i.id === editId) : null;

    const status = document.getElementById('pStatus').value;
    const obj = {
      ...(existing || {}),
      id: editId || String(Date.now()),
      nome,
      fornecedor: document.getElementById('pFornecedor').value,
      plataforma: document.getElementById('pPlataforma').value,
      pedido: document.getElementById('pPedido').value.trim(),
      dataCompra: document.getElementById('pDataCompra').value,
      status,
      garantiaMeses: Number(document.getElementById('pGarantiaMeses').value || 3),
      sn: document.getElementById('pSN').value.trim(),
      custo: Number(document.getElementById('pCusto').value || 0),
      venda: Number(document.getElementById('pVenda').value || 0),
      obs: document.getElementById('pObs').value.trim(),
      fotos: [...tempPhotos]
    };

    if (status === 'disponivel' && !obj.dataRecebimento) {
      obj.dataRecebimento = new Date().toISOString().split('T')[0];
    }

    if (existing) {
      items = items.map(i => i.id === editId ? obj : i);
    } else {
      items.unshift(obj);
    }
    saveAll();
    closeModal('purchaseModal');
    render();
  }

  function markReceived(id) {
    items = items.map(i => i.id === id ? { ...i, status: 'disponivel', dataRecebimento: new Date().toISOString().split('T')[0] } : i);
    saveAll();
    render();
  }

  function deletePurchase(id) {
    if (!confirm('Deseja realmente excluir este item?')) return;
    items = items.filter(i => i.id !== id);
    saveAll();
    render();
  }

  function openQuickSaleModal() {
    const avail = items.filter(i => i.status === 'disponivel');
    if (!avail.length) return alert('Nenhum produto em "Disponíveis à Venda" no momento.');
    openSaleModal(avail[0].id);
  }

  function openSaleModal(id) {
    const avail = items.filter(i => i.status === 'disponivel');
    const sel = document.getElementById('sProdutoId');
    sel.innerHTML = avail.map(i => `<option value="${i.id}" ${i.id === id ? 'selected' : ''}>${i.nome} (${fmtBRL(i.venda)})</option>`).join('');
    document.getElementById('sCliente').value = '';
    document.getElementById('sCpf').value = '';
    document.getElementById('sTelefone').value = '';
    document.getElementById('sDataVenda').value = new Date().toISOString().split('T')[0];
    document.getElementById('sGarantiaMeses').value = '3';
    fillSalePrice();
    openModal('saleModal');
  }

  function fillSalePrice() {
    const id = document.getElementById('sProdutoId').value;
    const item = items.find(i => i.id === id);
    if (item) document.getElementById('sValor').value = item.venda || 0;
  }

  function confirmSale() {
    const id = document.getElementById('sProdutoId').value;
    const cliente = document.getElementById('sCliente').value.trim();
    if (!cliente) return alert('Informe o nome do cliente.');
    items = items.map(i => i.id === id ? {
      ...i,
      status: 'vendido',
      cliente,
      clienteCpf: document.getElementById('sCpf').value.trim(),
      clienteTelefone: document.getElementById('sTelefone').value.trim(),
      dataVenda: document.getElementById('sDataVenda').value,
      valorVendaFinal: Number(document.getElementById('sValor').value || 0),
      garantiaClienteMeses: Number(document.getElementById('sGarantiaMeses').value || 3)
    } : i);
    saveAll();
    closeModal('saleModal');
    render();
    if (confirm('Venda registrada! Deseja gerar o Termo de Garantia em PDF agora?')) {
      generateWarrantyPDF(id);
    }
  }

  function generateWarrantyPDF(id) {
    const item = items.find(i => i.id === id);
    if (!item) return;
    const months = item.garantiaClienteMeses || item.garantiaMeses || 3;
    const validUntil = addMonths(item.dataVenda, months);
    const pdfArea = document.getElementById('pdf-area');

    pdfArea.innerHTML = `
      <div class="pdf-box">
        <div class="pdf-header">
          <div>
            <div class="pdf-title">${settings.nome}</div>
            <div style="font-size:12px; color:#4b5563;">CNPJ: ${settings.cnpj} | ${settings.endereco}</div>
            ${settings.telefone ? `<div style="font-size:12px; color:#4b5563;">Contato: ${settings.telefone}</div>` : ''}
          </div>
          <div style="text-align:right;">
            <strong style="font-size:15px; color:#dc2626;">TERMO DE GARANTIA</strong><br>
            <span style="font-size:12px;">Data da Venda: ${fmtDate(item.dataVenda)}</span>
          </div>
        </div>

        <table class="pdf-table">
          <tr><th colspan="2">DADOS DO CLIENTE</th></tr>
          <tr><td><strong>Nome:</strong> ${item.cliente || '-'}</td><td><strong>CPF/CNPJ:</strong> ${item.clienteCpf || '-'}</td></tr>
          <tr><td colspan="2"><strong>Telefone/WhatsApp:</strong> ${item.clienteTelefone || '-'}</td></tr>
        </table>

        <table class="pdf-table">
          <tr><th colspan="2">PRODUTO ADQUIRIDO</th></tr>
          <tr><td><strong>Descrição:</strong> ${item.nome}</td><td><strong>Número de Série (S/N):</strong> ${item.sn || 'N/A'}</td></tr>
          <tr><td><strong>Valor:</strong> ${fmtBRL(item.valorVendaFinal || item.venda)}</td><td><strong>Garantia:</strong> ${months} meses (até ${fmtDate(validUntil)})</td></tr>
        </table>

        <div class="pdf-clauses">
          <strong>CONDIÇÕES GERAIS DE GARANTIA (LEI Nº 8.078/90 — CÓDIGO DE DEFESA DO CONSUMIDOR):</strong><br>
          1. A garantia cobre exclusivamente defeitos de fabricação pelo prazo legal de 90 dias (Art. 26 do CDC), acrescido de eventual garantia contratual informada acima.<br>
          2. Para acionamento da garantia, é obrigatória a apresentação deste termo e a integridade do número de série (S/N) e lacres de segurança.<br>
          3. <strong>Não são cobertos pela garantia:</strong> danos físicos, quedas, líquidos, oxidação, mau uso, picos de energia, violação de lacres ou reparos por terceiros não autorizados.
        </div>

        <div class="pdf-sign">
          <div>${settings.nome}<br>CNPJ: ${settings.cnpj}</div>
          <div>${item.cliente || 'Assinatura do Cliente'}<br>Ciente e de acordo</div>
        </div>
      </div>
    `;

    const opt = {
      margin: 10,
      filename: `Termo_Garantia_${item.nome.replace(/[^a-z0-9]/gi, '_')}.pdf`,
      image: { type: 'jpeg', quality: 0.98 },
      html2canvas: { scale: 2 },
      jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' }
    };
    html2pdf().set(opt).from(pdfArea.firstElementChild).save();
  }

  function openSettingsModal() {
    document.getElementById('cfgNome').value = settings.nome || '';
    document.getElementById('cfgCnpj').value = settings.cnpj || '';
    document.getElementById('cfgEndereco').value = settings.endereco || '';
    document.getElementById('cfgTelefone').value = settings.telefone || '';
    openModal('settingsModal');
  }

  function uploadLogo(e) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = ev => { settings.logo = ev.target.result; };
    reader.readAsDataURL(file);
  }

  function saveSettings() {
    settings.nome = document.getElementById('cfgNome').value.trim() || 'DCN Informática';
    settings.cnpj = document.getElementById('cfgCnpj').value.trim();
    settings.endereco = document.getElementById('cfgEndereco').value.trim();
    settings.telefone = document.getElementById('cfgTelefone').value.trim();
    saveAll();
    applySettingsUI();
    closeModal('settingsModal');
  }

  function exportJSON() {
    const blob = new Blob([JSON.stringify({ items, suppliers, settings }, null, 2)], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `backup_dcn_compras_${new Date().toISOString().split('T')[0]}.json`;
    a.click();
  }

  function importJSON(e) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = ev => {
      try {
        const data = JSON.parse(ev.target.result);
        if (Array.isArray(data)) {
          items = data;
        } else {
          if (data.items) items = data.items;
          if (data.suppliers) suppliers = data.suppliers;
          if (data.settings) settings = data.settings;
        }
        saveAll();
        applySettingsUI();
        render();
        alert('Backup restaurado com sucesso!');
      } catch {
        alert('Arquivo JSON inválido.');
      }
    };
    reader.readAsText(file);
  }

  function exportCSV() {
    const header = ['Produto', 'Fornecedor', 'Plataforma', 'Pedido', 'DataCompra', 'Status', 'SN', 'Custo', 'Venda', 'Cliente', 'DataVenda'];
    const rows = items.map(i => [
      i.nome, i.fornecedor, i.plataforma, i.pedido, i.dataCompra, i.status, i.sn, i.custo, i.valorVendaFinal || i.venda, i.cliente || '', i.dataVenda || ''
    ].map(v => `"${String(v ?? '').replace(/"/g, '""')}"`).join(';'));
    const csv = '\uFEFF' + [header.join(';'), ...rows].join('\n');
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `dcn_compras_${new Date().toISOString().split('T')[0]}.csv`;
    a.click();
  }

  function openModal(id) { document.getElementById(id).classList.add('open'); }
  function closeModal(id) { document.getElementById(id).classList.remove('open'); }

  applySettingsUI();
  render();
</script>
</body>
</html>