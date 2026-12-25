<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
<title>KROFKRAM v33 Enhanced v14 — Fullscreen, Multi-JSON, KFKToken &amp; Wallet</title>
<style>
  :root {
    --bg: #0b0f17;
    --card: #131a26;
    --card2: #192233;
    --border: #263248;
    --text: #e6edf7;
    --muted: #93a4be;
    --accent: #3b82f6;
    --accent2: #10b981;
    --warn: #f59e0b;
    --danger: #ef4444;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.4;
  }
  header {
    background: var(--card);
    border-bottom: 1px solid var(--border);
    padding: 12px 16px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }
  .brand { font-weight: 700; font-size: 1.05rem; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .badge {
    font-size: 0.72rem; padding: 3px 8px; border-radius: 999px;
    background: #1e293b; border: 1px solid var(--border); color: var(--accent2);
  }
  .badge-warn { color: var(--warn); }
  .top-actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  button, .btn {
    background: var(--accent); color: #fff; border: none; border-radius: 8px;
    padding: 8px 12px; font-size: 0.85rem; font-weight: 600; cursor: pointer;
    transition: opacity .15s; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 6px;
  }
  button:hover, .btn:hover { opacity: 0.9; text-decoration: none; }
  button.sec, .btn.sec { background: var(--card2); border: 1px solid var(--border); color: var(--text); }
  button.ok, .btn.ok { background: var(--accent2); color: #052e16; }
  button.warn, .btn.warn { background: var(--warn); color: #451a03; }
  button.danger, .btn.danger { background: var(--danger); }
  nav.tabs {
    display: flex; gap: 6px; padding: 10px 16px; overflow-x: auto;
    background: var(--card); border-bottom: 1px solid var(--border);
  }
  nav.tabs button {
    background: transparent; border: 1px solid transparent; color: var(--muted);
    white-space: nowrap;
  }
  nav.tabs button.active {
    background: var(--card2); border-color: var(--accent); color: var(--text);
  }
  main { width: 100%; max-width: 100%; margin: 0 auto; padding: 12px 16px; }
  .panel { display: none; }
  .panel.active { display: block; }
  .card {
    background: var(--card); border: 1px solid var(--border); border-radius: 12px;
    padding: 14px 16px; margin-bottom: 14px;
  }
  .card h2 { margin: 0 0 10px; font-size: 1rem; }
  .card h3 { margin: 12px 0 6px; font-size: 0.9rem; color: var(--muted); }
  .row { display: flex; flex-wrap: wrap; gap: 10px; align-items: flex-end; }
  .field { flex: 1; min-width: 160px; display: flex; flex-direction: column; gap: 4px; }
  label { font-size: 0.76rem; color: var(--muted); }
  input, select, textarea {
    background: #0d131f; border: 1px solid var(--border); color: var(--text);
    border-radius: 8px; padding: 8px 10px; font-size: 0.86rem; width: 100%;
  }
  textarea { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.76rem; }
  .mono { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.8rem; }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
  th, td {
    text-align: left; padding: 9px 10px; border-bottom: 1px solid var(--border);
    white-space: nowrap;
  }
  th { color: var(--muted); font-weight: 600; font-size: 0.74rem; text-transform: uppercase; }
  tr.clickable { cursor: pointer; transition: background .12s; }
  tr.clickable:hover { background: rgba(59, 130, 246, 0.08); }
  .pill {
    display: inline-block; padding: 2px 7px; border-radius: 999px; font-size: 0.72rem;
    font-weight: 600; background: #1e293b; color: var(--muted);
  }
  .pill.pending { background: #451a03; color: #fcd34d; }
  .pill.sent { background: #1e3a8a; color: #93c5fd; }
  .pill.confirmed { background: #064e3b; color: #6ee7b7; }
  .pill.failed { background: #450a0a; color: #fca5a5; }
  .log {
    background: #080c14; border: 1px solid var(--border); border-radius: 8px;
    padding: 10px; max-height: 210px; overflow-y: auto;
    font-family: ui-monospace, monospace; font-size: 0.78rem; white-space: pre-wrap;
  }
  .notice {
    border-left: 3px solid var(--warn); background: rgba(245, 158, 11, 0.08);
    padding: 8px 12px; border-radius: 6px; font-size: 0.82rem; margin-bottom: 12px;
  }
  a { color: #60a5fa; text-decoration: none; }
  a:hover { text-decoration: underline; }
  .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 10px; }
  .stat { background: var(--card2); border: 1px solid var(--border); border-radius: 10px; padding: 10px 12px; }
  .stat .k { font-size: 0.74rem; color: var(--muted); }
  .stat .v { font-size: 1.12rem; font-weight: 700; margin-top: 2px; }

  /* Modals */
  .modal-backdrop {
    position: fixed; inset: 0; background: rgba(0, 0, 0, 0.76);
    display: none; align-items: center; justify-content: center; z-index: 9999; padding: 12px;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: var(--card); border: 1px solid var(--border); border-radius: 14px;
    width: 100%; max-width: 560px; max-height: 92vh; overflow-y: auto; padding: 16px;
  }
  .modal.wide { max-width: 820px; }
  .modal-header {
    display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; gap: 8px;
  }
  .modal-header h2 { margin: 0; font-size: 1.05rem; }
  .wallet-list { display: flex; flex-direction: column; gap: 8px; margin-top: 10px; }
  .wallet-item {
    background: var(--card2); border: 1px solid var(--border); border-radius: 10px;
    padding: 10px 12px; display: flex; flex-direction: column; gap: 8px;
  }
  .wallet-item-top { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
  .wallet-name { font-weight: 700; font-size: 0.92rem; }
  .wallet-actions { display: flex; flex-wrap: wrap; gap: 6px; }
  .wallet-actions button, .wallet-actions a { font-size: 0.78rem; padding: 6px 10px; }
  .small-note { font-size: 0.76rem; color: var(--muted); }
  .subtabs { display: flex; gap: 6px; flex-wrap: wrap; margin: 10px 0; }
  .subtabs button.active { background: var(--accent); color: #fff; }
  .chart-box {
    background: #080c14; border: 1px solid var(--border); border-radius: 10px;
    padding: 8px; margin-bottom: 10px;
  }
  canvas { width: 100%; height: 220px; display: block; }
  .code-box {
    background: #080c14; border: 1px solid var(--border); border-radius: 8px;
    padding: 10px; max-height: 240px; overflow-y: auto;
    font-family: ui-monospace, monospace; font-size: 0.74rem; white-space: pre;
  }

  /* Browser KFK Integrato */
  .kfk-browser-bar {
    display: flex; flex-wrap: wrap; gap: 6px; align-items: center;
    background: var(--card2); border: 1px solid var(--border); border-radius: 10px;
    padding: 8px; margin-bottom: 10px;
  }
  .kfk-browser-frame {
    width: 100%; height: 70vh; min-height: 480px; border: 1px solid var(--border);
    border-radius: 10px; background: #fff;
  }
</style>
</head>
<body>
<header>
  <div class="brand">
    <span>KROFKRAM v33 Enhanced v14</span>
    <span class="badge">Multi-Chain &amp; Browser KFK</span>
    <span class="badge badge-warn" id="connStatus">Wallet: non connesso</span>
  </div>
  <div class="top-actions">
    <button class="sec" id="btnHeaderKfkBrowser" style="border-color:var(--accent);color:#93c5fd;">🌐 Browser KFK</button>
    <button class="sec" id="btnConnect">Connect Wallet</button>
    <button class="ok" id="btnGlobalRefresh">Aggiorna Saldi</button>
    <button class="sec" id="btnExportState">Backup JSON</button>
    <label class="btn sec" style="cursor:pointer;">
      Importa JSON (multipli) <input type="file" id="importStateFile" accept=".json" multiple hidden />
    </label>
  </div>
</header>

<nav class="tabs">
  <button class="active" data-tab="portfolio">Crypto &amp; Wallet</button>
  <button data-tab="consolidate">Raggruppa &amp; Converti</button>
  <button data-tab="mining">Contratto KFK &amp; Distribuzione</button>
  <button data-tab="trading">Auto-Trading &amp; Coda TX</button>
  <button data-tab="kfkbrowser">Browser KFK</button>
  <button data-tab="send">Invio &amp; Bridge</button>
  <button data-tab="network">Rete &amp; Pool (APK)</button>
</nav>

<main>
  <div class="notice">
    <strong>Sicurezza:</strong> Custodia esclusivamente esterna (MetaMask, Coinbase Wallet, Trust Wallet, Waves Keeper, ecc.). Non inserire mai seed phrase (12 parole) o private key in questa pagina. Wallet principale EVM: <span class="mono" id="primaryAddrLabel">0x1030A11B28Ecf556E80D6A9426B75AF7348297c1</span>
    — <a id="primaryBaseScan" target="_blank" rel="noopener">BaseScan ↗</a>
  </div>

  <!-- TAB 1: PORTFOLIO / TUTTE LE CRYPTO MULTI-CHAIN -->
  <section class="panel active" id="tab-portfolio">
    <div class="grid-2" style="margin-bottom:14px;">
      <div class="stat"><div class="k">Wallet EVM Attivo</div><div class="v mono" style="font-size:0.78rem;word-break:break-all;" id="activeAddrBox">0x1030A11B28Ecf556E80D6A9426B75AF7348297c1</div></div>
      <div class="stat"><div class="k">Prezzo Spot ETH-USD</div><div class="v" id="spotPriceBox">--</div></div>
      <div class="stat"><div class="k">Storico JSON Importato</div><div class="v" id="miningCountBox">0 KFK</div></div>
      <div class="stat"><div class="k">Stato RPC</div><div class="v" id="rpcStatusBox" style="font-size:0.88rem;">In attesa</div></div>
    </div>

    <div class="card">
      <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:8px;margin-bottom:10px;">
        <h2 style="margin:0;">Lista Coin &amp; Token Multi-Rete (clicca una coin per Exchange)</h2>
        <span class="small-note">Include Base, Ethereum, Polygon, Arbitrum, Optimism, BSC, <strong>Waves</strong> e <strong>Spheroid Universe (SPH)</strong></span>
      </div>

      <div class="row" style="margin-bottom:12px;">
        <div class="field" style="flex:2;">
          <label>Cerca Coin / Token / Contratto</label>
          <input id="coinSearch" placeholder="Es. KFK, WAVES, TRIPLE, SPH, Spheroid, USDC..." />
        </div>
        <div class="field">
          <label>Filtro Rete</label>
          <select id="filterChain">
            <option value="ALL">Tutte le reti</option>
            <option value="Base">Base Mainnet (8453)</option>
            <option value="Ethereum">Ethereum L1</option>
            <option value="Waves">Waves Network</option>
            <option value="Polygon">Polygon</option>
            <option value="Arbitrum">Arbitrum</option>
            <option value="Optimism">Optimism</option>
            <option value="BSC">BNB Smart Chain</option>
          </select>
        </div>
        <div class="field">
          <label>Ordina / Mostra</label>
          <select id="sortMode">
            <option value="detected_first">Prima coin rilevate (saldo/credito &gt; 0)</option>
            <option value="alpha">Ordine alfabetico (A–Z)</option>
            <option value="chain">Per rete</option>
            <option value="only_detected">Solo coin con saldo/credito &gt; 0</option>
          </select>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Asset</th>
              <th>Rete</th>
              <th>Contratto / ID</th>
              <th>Saldo Wallet</th>
              <th>Credito App</th>
              <th>Stato</th>
            </tr>
          </thead>
          <tbody id="assetRows"></tbody>
        </table>
      </div>
    </div>

    <div class="card">
      <h2>Aggiungi Coin / Token su qualsiasi rete</h2>
      <div class="row">
        <div class="field">
          <label>Rete</label>
          <select id="tokChain">
            <option value="Base">Base Mainnet (8453)</option>
            <option value="Ethereum">Ethereum L1</option>
            <option value="Waves">Waves Network</option>
            <option value="Polygon">Polygon</option>
            <option value="Arbitrum">Arbitrum</option>
            <option value="Optimism">Optimism</option>
            <option value="BSC">BNB Smart Chain</option>
          </select>
        </div>
        <div class="field"><label>Simbolo (es. KFK, SPH, TRIPLE)</label><input id="tokSymbol" placeholder="KFK" /></div>
        <div class="field" style="flex:2;"><label>Indirizzo Contratto / Asset ID</label><input id="tokAddr" class="mono" placeholder="0x... oppure Waves Asset ID" /></div>
        <div class="field" style="max-width:100px;"><label>Decimali</label><input id="tokDec" type="number" value="18" /></div>
        <button id="btnAddToken">Aggiungi</button>
      </div>
    </div>

    <div class="card">
      <h2>Wallet Collegati Esterni (Waves / Spheroid Universe Recovery)</h2>
      <p class="small-note" style="margin-top:0;">
        Inserisci <strong>solo indirizzi pubblici</strong> (mai seed o private key) per leggere i saldi e rintracciare eventuali vecchi accrediti su rete <strong>Waves</strong> o <strong>Spheroid Universe (SPH)</strong>.
      </p>
      <div class="row">
        <div class="field" style="flex:2;">
          <label>Indirizzo pubblico Waves (inizia con 3P...)</label>
          <input id="wavesAddrInput" class="mono" placeholder="3P..." />
        </div>
        <button class="sec" id="btnSaveWavesAddr">Salva &amp; Leggi Waves</button>
      </div>
    </div>
  </section>

  <!-- TAB 2: RAGGRUPPA, CONVERTI & CONSOLIDA -->
  <section class="panel" id="tab-consolidate">
    <div class="card">
      <h2>Rilevamento Multi-Wallet (Solo Indirizzi Pubblici)</h2>
      <p class="small-note" style="margin-top:0;">
        Aggiungi gli <strong>indirizzi pubblici</strong> dei tuoi wallet secondari. La pagina legge i saldi on-chain separatamente senza richiedere chiavi private e prepara le TX nella Coda TX semplificata.
      </p>
      <div class="row" style="margin-bottom:10px;">
        <div class="field"><label>Etichetta (es. Vecchio MetaMask, SPH)</label><input id="mwLabel" placeholder="Wallet 2 / Recupero" /></div>
        <div class="field">
          <label>Tipo Rete</label>
          <select id="mwType">
            <option value="EVM">EVM (Base / ETH / L2)</option>
            <option value="Waves">Waves (3P...)</option>
          </select>
        </div>
        <div class="field" style="flex:2;"><label>Indirizzo Pubblico (0x... o 3P...)</label><input id="mwAddr" class="mono" placeholder="0x... oppure 3P..." /></div>
        <button class="ok" id="btnAddWatchedWallet">Aggiungi Wallet</button>
        <button class="sec" id="btnScanMultiWallet">Scansiona Tutti</button>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Etichetta</th>
              <th>Tipo</th>
              <th>Indirizzo Pubblico</th>
              <th>Saldo Principale</th>
              <th>Stato</th>
              <th>Azioni</th>
            </tr>
          </thead>
          <tbody id="multiWalletRows"></tbody>
        </table>
      </div>
    </div>

    <div class="card">
      <h2>Spostamento &amp; Raggruppamento Semplificato (Consolida verso Wallet Principale)</h2>
      <div class="row">
        <div class="field">
          <label>Origine (da quale wallet/asset)</label>
          <select id="consFromWallet"></select>
        </div>
        <div class="field">
          <label>Asset da spostare / convertire</label>
          <select id="consAsset">
            <option value="ETH:Base">ETH (Base Mainnet)</option>
            <option value="ETH:Ethereum">ETH (Ethereum L1)</option>
            <option value="SPH:Ethereum">SPH (Spheroid Universe)</option>
            <option value="USDC:Base">USDC (Base)</option>
            <option value="WAVES:Waves">WAVES (Waves Network)</option>
            <option value="KFK:Base">KFK (Base)</option>
          </select>
        </div>
        <div class="field">
          <label>Operazione</label>
          <select id="consOp">
            <option value="CONSOLIDATE">Sposta / Raggruppa sul Wallet Principale</option>
            <option value="CONVERT">Prepara Conversione (Swap / Bridge)</option>
          </select>
        </div>
        <div class="field" style="max-width:140px;"><label>Importo</label><input id="consAmount" type="number" step="0.0001" value="0.001" /></div>
        <div class="field" style="flex:1.5;">
          <label>Indirizzo Destinazione</label>
          <input id="consTo" class="mono" value="0x1030A11B28Ecf556E80D6A9426B75AF7348297c1" />
        </div>
        <button class="ok" id="btnQueueConsolidate">Prepara TX in Coda</button>
      </div>
    </div>

    <div class="card">
      <h2>Checklist Stake, DeFi &amp; Crediti (non trasferibili con seed phrase)</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Categoria</th>
              <th>Dove risiede</th>
              <th>Azione consigliata</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Coin native &amp; Token ERC-20</strong></td>
              <td>On-chain sul vecchio indirizzo</td>
              <td>Usa <em>Prepara TX in Coda</em> qui sopra e firma dall'account origine in MetaMask.</td>
            </tr>
            <tr>
              <td><strong>Stake / DeFi</strong></td>
              <td>Contratto o validatore del vecchio indirizzo</td>
              <td>Collegati alla piattaforma di staking con l'account originale per fare <em>unstake/claim</em>.</td>
            </tr>
            <tr>
              <td><strong>Crediti App / Faucet (es. SPH, TRIPLE)</strong></td>
              <td>Account web / <code>localStorage</code></td>
              <td>Tracciali nella colonna <em>Credito App</em> in <strong>Crypto &amp; Wallet</strong>; non si spostano cambiando seed phrase.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="card">
      <h2>Log Rilevamento &amp; Consolidamento</h2>
      <div class="log" id="consLog">Pronto. Aggiungi eventuali indirizzi pubblici secondari e premi "Scansiona Tutti".</div>
    </div>
  </section>

  <!-- TAB 3: CONTRATTO KFK & DISTRIBUZIONE -->
  <section class="panel" id="tab-mining">
    <div class="grid-2" style="margin-bottom:14px;">
      <div class="stat"><div class="k">Storico Importato (JSON)</div><div class="v" id="miningTabTotal">0 KFK</div></div>
      <div class="stat"><div class="k">Fee Massima Contratto</div><div class="v" style="font-size:0.95rem;">3% (300 bps max)</div></div>
      <div class="stat"><div class="k">Contratto KFK su Base</div><div class="v mono" style="font-size:0.75rem;word-break:break-all;" id="kfkContractDisplay">Non registrato</div></div>
    </div>

    <div class="card">
      <h2>Contratto ERC-20 KFK Coin (Pre-mint Owner, Fee Trasparente, No Mining Pubblico)</h2>
      <p class="small-note" style="margin-top:0;">
        Il mining locale è stato rimosso. Questo contratto conia tutta la fornitura iniziale (<code>initialSupply</code>) direttamente sul wallet <strong>owner/treasury</strong>, non consente mining pubblico e permette solo all'owner di chiamare <code>mint</code>, <code>batchTransfer</code> e <code>setFeeConfig</code> (tetto massimo <strong>3%</strong>).
      </p>
      <div class="row" style="margin-bottom:10px;">
        <div class="field" style="flex:2;">
          <label>Indirizzo Contratto KFK deployato (0x...)</label>
          <input id="kfkContractInput" class="mono" placeholder="0x..." />
        </div>
        <button class="ok" id="btnRegisterKfkContract">Registra Contratto KFK</button>
        <button class="sec" id="btnCopySolidity">Copia Codice Solidity</button>
        <button class="sec" id="btnDownloadSolidity">Scarica KFKToken.sol</button>
        <button class="warn" id="btnOpenRemixKfk">Apri Remix IDE (Deploy KFK) ↗</button>
      </div>
      <div class="row" style="margin-bottom:10px;">
        <div class="field"><label>initialSupply (es. 1000000)</label><input id="kfkInitSupply" type="number" value="1000000" /></div>
        <div class="field" style="flex:2;"><label>initialTreasury (wallet destinatario)</label><input id="kfkInitTreasury" class="mono" value="0x1030A11B28Ecf556E80D6A9426B75AF7348297c1" /></div>
        <div class="field"><label>initialFeeBps (0–300 = 0%–3%)</label><input id="kfkInitFeeBps" type="number" min="0" max="300" value="0" /></div>
        <button class="sec" id="btnCopyDeployParams">Copia Parametri Deploy</button>
      </div>
      <div class="code-box" id="solidityCodeBox"></div>
    </div>

    <div class="card">
      <h2>Log Contratto &amp; Importazioni JSON</h2>
      <div class="log" id="miningLog">Pronto. Copia il codice Solidity o apri Remix IDE per il deploy su Base Mainnet.</div>
    </div>
  </section>

  <!-- TAB 4: AUTO-TRADING & CODA TX FIRMABILI -->
  <section class="panel" id="tab-trading">
    <div class="card">
      <h2>Auto-Trading Multi-Coin (Criterio Minime Fee)</h2>
      <div class="row">
        <div class="field">
          <label>Modalità</label>
          <select id="trMode">
            <option value="real">Esecuzione Reale (Coda MetaMask)</option>
            <option value="sim">Solo Simulazione (Segnali)</option>
          </select>
        </div>
        <div class="field">
          <label>Priorità Fee</label>
          <select id="trFeePref">
            <option value="lowest">Fee più basse possibili (L2 / Base)</option>
            <option value="balanced">Bilanciato</option>
          </select>
        </div>
        <div class="field"><label>Cap per ordine (ETH)</label><input id="trCapEth" type="number" step="0.0001" value="0.001" /></div>
        <div class="field"><label>Destinatario / Router (0x...)</label><input id="trTarget" class="mono" value="0x1030A11B28Ecf556E80D6A9426B75AF7348297c1" /></div>
        <button class="ok" id="btnGenTxSignal">Genera TX di Trading</button>
        <button class="sec" id="btnToggleAuto">Avvia Monitoraggio</button>
      </div>
    </div>

    <div class="card">
      <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:8px;margin-bottom:10px;">
        <h2 style="margin:0;">File / Coda Transazioni Firmabili</h2>
        <div style="display:flex;flex-wrap:wrap;gap:6px;">
          <button class="sec" id="btnExportTxFile">Scarica File TX (.json)</button>
          <label class="btn sec" style="cursor:pointer;">
            Carica File TX (.json multipli) <input type="file" id="importTxFile" accept=".json" multiple hidden />
          </label>
          <button class="danger" id="btnClearTx">Svuota Coda</button>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Data</th>
              <th>Azione</th>
              <th>To</th>
              <th>Valore</th>
              <th>Stato</th>
              <th>Azioni</th>
            </tr>
          </thead>
          <tbody id="txQueueRows"></tbody>
        </table>
      </div>
    </div>

    <div class="card">
      <h2>Log Trading &amp; Eventi</h2>
      <div class="log" id="trLog">Pronto.</div>
    </div>
  </section>

  <!-- TAB 5: BROWSER KFK INTEGRATO (NUOVO IN v9) -->
  <section class="panel" id="tab-kfkbrowser">
    <div class="card">
      <h2>Browser KFK Integrato (dApp &amp; File HTML Locale)</h2>
      <p class="small-note" style="margin-top:0;">
        Apri un sito Web3/dApp (<code>https://...</code>), un explorer oppure un <strong>file HTML locale</strong> direttamente dentro il Browser KFK. Alcuni siti esterni bloccano l'apertura in iframe: in quel caso usa il pulsante <strong>Apri Esterno ↗</strong>.
      </p>
      <div class="kfk-browser-bar">
        <input id="kfkUrlInput" placeholder="https://basescan.org oppure incolla un link..." value="https://basescan.org" style="flex:2;min-width:180px;" />
        <button class="ok" id="btnKfkGo">Vai</button>
        <button class="sec" id="btnKfkReload">↻</button>
        <label class="btn sec" style="cursor:pointer;">
          Apri File HTML Locale <input type="file" id="kfkOpenLocalFile" accept=".html,.htm,.txt" hidden />
        </label>
        <button class="sec" id="btnKfkOpenSelf">Ricarica questa App</button>
        <button class="ok" id="btnKfkCopySelfLink">Copia Link App</button>
        <a class="btn sec" id="btnKfkExternal" href="https://basescan.org" target="_blank" rel="noopener">Apri Esterno ↗</a>
      </div>
      <div class="row" style="margin-bottom:8px;">
        <button class="sec" data-kfk-bm="https://basescan.org">BaseScan</button>
        <button class="sec" data-kfk-bm="https://etherscan.io">Etherscan</button>
        <button class="sec" data-kfk-bm="https://wx.network">Waves / WX</button>
        <button class="sec" data-kfk-bm="https://app.uniswap.org">Uniswap</button>
        <button class="sec" data-kfk-bm="https://remix.ethereum.org">Remix IDE (KFK)</button>
      </div>
      <iframe id="kfkBrowserFrame" class="kfk-browser-frame" sandbox="allow-scripts allow-same-origin allow-forms allow-popups"></iframe>
    </div>
  </section>

  <!-- TAB 6: INVIO & BRIDGE -->
  <section class="panel" id="tab-send">
    <div class="card">
      <h2>Invio Diretto ETH (Base Mainnet)</h2>
      <div class="row">
        <div class="field" style="flex:2;"><label>Indirizzo Destinatario (0x...)</label><input id="sendTo" class="mono" value="0x1030A11B28Ecf556E80D6A9426B75AF7348297c1" /></div>
        <div class="field"><label>Importo (ETH decimale)</label><input id="sendAmount" type="number" step="0.0001" value="0.0004" /></div>
        <button id="btnAddSendToQueue">Aggiungi alla Coda TX</button>
        <button class="ok" id="btnSendNow">Firma &amp; Invia (MetaMask)</button>
      </div>
    </div>
  </section>

  <!-- TAB 7: RETE & POOL -->
  <section class="panel" id="tab-network">
    <div class="card">
      <h2>Rete &amp; Pool (APK)</h2>
      <p class="small-note">Predisposizione per futura integrazione APK / router DEX. Le firme reali e la lettura saldi avvengono tramite provider esterni e RPC pubblici.</p>
      <div class="row">
        <button class="sec" id="btnResetLocal">Reset Dati Locali App</button>
      </div>
    </div>
  </section>
</main>

<!-- MODAL CONNECT WALLET -->
<div class="modal-backdrop" id="walletModal">
  <div class="modal" role="dialog" aria-modal="true">
    <div class="modal-header">
      <h2>Connect Wallet</h2>
      <button class="sec" id="btnCloseWalletModal" style="padding:4px 10px;">✕</button>
    </div>
    <p class="small-note" id="walletEnvNote" style="margin-top:0;"></p>
    <div class="wallet-item" style="border-color:var(--accent);margin-bottom:8px;">
      <div class="wallet-item-top">
        <span class="wallet-name">📋 Link diretto a questa App</span>
        <span class="pill" id="copyAppLinkStatus">Per qualsiasi wallet</span>
      </div>
      <div class="row" style="align-items:center;">
        <input id="appLinkCopyInput" class="mono" readonly style="flex:2;font-size:0.75rem;" />
        <button class="ok" id="btnCopyAppLink" style="white-space:nowrap;">Copia Link App</button>
      </div>
      <span class="small-note">Incolla questo link nella barra del browser interno di MetaMask, Trust Wallet, Coinbase Wallet o qualsiasi altro wallet.</span>
    </div>
    <div class="wallet-list" id="walletListContainer"></div>
  </div>
</div>

<!-- MODAL EXCHANGE COIN -->
<div class="modal-backdrop" id="exchangeModal">
  <div class="modal wide" role="dialog" aria-modal="true">
    <div class="modal-header">
      <div>
        <h2 id="exTitle">Asset Exchange</h2>
        <div class="small-note" id="exSubtitle"></div>
      </div>
      <button class="sec" id="btnCloseExchange" style="padding:4px 10px;">✕</button>
    </div>

    <div class="grid-2" style="margin-bottom:10px;">
      <div class="stat"><div class="k">Saldo Wallet (on-chain)</div><div class="v mono" id="exBalWallet">0</div></div>
      <div class="stat"><div class="k">Credito App (locale)</div><div class="v mono" id="exBalCredit">0</div></div>
      <div class="stat"><div class="k">Rete / Fee Stimata</div><div class="v" id="exFeeInfo" style="font-size:0.9rem;">--</div></div>
    </div>

    <div class="chart-box">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;">
        <span class="small-note">Grafico andamento indicativo + indicatori (SMA7)</span>
        <span class="pill confirmed" id="exIndicatorBadge">RSI: -- | Trend: --</span>
      </div>
      <canvas id="exChartCanvas" width="760" height="220"></canvas>
    </div>

    <div class="subtabs">
      <button class="sec active" data-extab="trade">Scambia / Ordine</button>
      <button class="sec" data-extab="credit">Aggiungi Credito</button>
      <button class="sec" data-extab="send">Invia</button>
      <button class="sec" data-extab="receive">Ricevi</button>
    </div>

    <div id="exPanel-trade">
      <div class="row">
        <div class="field">
          <label>Azione</label>
          <select id="exOrderSide"><option value="BUY">Compra / Long</option><option value="SELL">Vendi / Short</option></select>
        </div>
        <div class="field"><label>Importo</label><input id="exOrderAmt" type="number" step="0.0001" value="0.001" /></div>
        <div class="field"><label>Leva (simulata)</label>
          <select id="exLeverage"><option value="1">1x (Spot)</option><option value="2">2x</option><option value="5">5x</option><option value="10">10x</option></select>
        </div>
        <div class="field"><label>Stop-Loss / Soglia</label><input id="exStopLoss" placeholder="es. -2%" /></div>
        <div class="field"><label>Take-Profit</label><input id="exTakeProfit" placeholder="es. +5%" /></div>
        <button class="ok" id="btnExQueueOrder">Metti in Coda TX / Ordine</button>
      </div>
    </div>

    <div id="exPanel-credit" style="display:none;">
      <p class="small-note">Aggiorna il <strong>credito locale</strong> associato a questa coin (utile per tracciare saldi esterni, faucet o vecchi account Spheroid Universe).</p>
      <div class="row">
        <div class="field"><label>Importo credito da aggiungere</label><input id="exCreditAdd" type="number" step="0.0001" value="10" /></div>
        <button class="ok" id="btnExAddCredit">Aggiungi Credito</button>
        <button class="danger" id="btnExResetCredit">Azzera Credito</button>
      </div>
    </div>

    <div id="exPanel-send" style="display:none;">
      <div class="row">
        <div class="field" style="flex:2;"><label>Destinatario</label><input id="exSendTo" class="mono" placeholder="0x... oppure 3P..." /></div>
        <div class="field"><label>Importo</label><input id="exSendAmt" type="number" step="0.0001" value="0.0005" /></div>
        <button class="ok" id="btnExSendQueue">Prepara Invio in Coda TX</button>
      </div>
    </div>

    <div id="exPanel-receive" style="display:none;">
      <p class="small-note">Indirizzo pubblico per ricevere su questa rete:</p>
      <div class="row">
        <input id="exReceiveAddr" class="mono" readonly style="flex:2;" />
        <button class="sec" id="btnExCopyAddr">Copia Indirizzo</button>
      </div>
    </div>
  </div>
</div>

<script>
(() => {
  const PRIMARY_WALLET = "0x1030A11B28Ecf556E80D6A9426B75AF7348297c1";
  const BASE_CHAIN_ID = 8453;
  const RPC_MAP = {
    Base: "https://mainnet.base.org",
    Ethereum: "https://cloudflare-eth.com",
    Polygon: "https://polygon-rpc.com",
    Arbitrum: "https://arb1.arbitrum.io/rpc",
    Optimism: "https://mainnet.optimism.io",
    BSC: "https://bsc-dataseed.binance.org"
  };
  const FEE_LABEL = {
    Base: "Molto bassa (~$0.01)",
    Arbitrum: "Bassa (~$0.02)",
    Optimism: "Bassa (~$0.02)",
    Polygon: "Molto bassa (~$0.01)",
    BSC: "Bassa (~$0.05)",
    Waves: "Molto bassa (~0.001 WAVES)",
    Ethereum: "Alta (variabile L1)"
  };
  const LS_KEY = "kfk_v33_enhanced_v14_state";
  const FALLBACK_KEYS = ["kfk_v33_enhanced_v13_state", "kfk_v33_enhanced_v12_state", "kfk_v33_enhanced_v11_state", "kfk_v33_enhanced_v10_state", "kfk_v33_enhanced_v9_state", "kfk_v33_enhanced_v8_state", "kfk_v33_enhanced_v7_state", "kfk_v33_enhanced_v6_state", "kfk_v33_enhanced_v5_state", "kfk_v33_enhanced_v4_state"];

  const SOLIDITY_KFK = `// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract KFKToken {
    string public name = "KROFKRAM";
    string public symbol = "KFK";
    uint8 public constant decimals = 18;

    uint256 public totalSupply;
    address public owner;
    address public feeRecipient;

    // 100 bps = 1%. Massimo consentito: 300 bps (3%) per evitare blocchi sui DEX.
    uint16 public feeBps;
    uint16 public constant MAX_FEE_BPS = 300;

    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    mapping(address => bool) public isFeeExempt;

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
    event FeeUpdated(uint16 newFeeBps, address indexed recipient);
    event FeeExemptUpdated(address indexed account, bool exempt);
    event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

    modifier onlyOwner() {
        require(msg.sender == owner, "Solo owner");
        _;
    }

    constructor(
        uint256 initialSupply,
        address initialTreasury,
        uint16 initialFeeBps
    ) {
        require(initialFeeBps <= MAX_FEE_BPS, "Fee troppo alta");
        owner = msg.sender;
        feeRecipient = initialTreasury == address(0) ? msg.sender : initialTreasury;
        feeBps = initialFeeBps;

        isFeeExempt[msg.sender] = true;
        isFeeExempt[address(this)] = true;
        isFeeExempt[feeRecipient] = true;

        address recipient = initialTreasury == address(0) ? msg.sender : initialTreasury;
        _mint(recipient, initialSupply * (10 ** uint256(decimals)));
    }

    function _mint(address to, uint256 amount) internal {
        require(to != address(0), "Zero address");
        totalSupply += amount;
        balanceOf[to] += amount;
        emit Transfer(address(0), to, amount);
    }

    // Nessun mining pubblico: solo il proprietario puo' emettere o distribuire.
    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount * (10 ** uint256(decimals)));
    }

    function batchTransfer(address[] calldata recipients, uint256[] calldata amounts) external onlyOwner {
        require(recipients.length == amounts.length, "Lunghezze diverse");
        for (uint256 i = 0; i < recipients.length; i++) {
            _transfer(msg.sender, recipients[i], amounts[i]);
        }
    }

    function setFeeConfig(uint16 newFeeBps, address newRecipient) external onlyOwner {
        require(newFeeBps <= MAX_FEE_BPS, "Fee troppo alta");
        require(newRecipient != address(0), "Recipient non valido");
        feeBps = newFeeBps;
        feeRecipient = newRecipient;
        isFeeExempt[newRecipient] = true;
        emit FeeUpdated(newFeeBps, newRecipient);
    }

    function setFeeExempt(address account, bool exempt) external onlyOwner {
        isFeeExempt[account] = exempt;
        emit FeeExemptUpdated(account, exempt);
    }

    function transferOwnership(address newOwner) external onlyOwner {
        require(newOwner != address(0), "Zero address");
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
    }

    function approve(address spender, uint256 amount) external returns (bool) {
        allowance[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function transfer(address to, uint256 amount) external returns (bool) {
        _transfer(msg.sender, to, amount);
        return true;
    }

    function transferFrom(address from, address to, uint256 amount) external returns (bool) {
        uint256 allowed = allowance[from][msg.sender];
        require(allowed >= amount, "Allowance insufficiente");
        if (allowed != type(uint256).max) {
            allowance[from][msg.sender] = allowed - amount;
        }
        _transfer(from, to, amount);
        return true;
    }

    function _transfer(address from, address to, uint256 amount) internal {
        require(to != address(0), "Zero address");
        require(balanceOf[from] >= amount, "Saldo insufficiente");

        uint256 fee = 0;
        if (feeBps > 0 && !isFeeExempt[from] && !isFeeExempt[to]) {
            fee = (amount * feeBps) / 10000;
        }

        uint256 netAmount = amount - fee;
        balanceOf[from] -= amount;
        balanceOf[to] += netAmount;
        emit Transfer(from, to, netAmount);

        if (fee > 0) {
            balanceOf[feeRecipient] += fee;
            emit Transfer(from, feeRecipient, fee);
        }
    }
}`;

  const DEFAULT_TOKENS = [
    { symbol: "ETH", name: "Ether (Base)", chain: "Base", address: "native", decimals: 18 },
    { symbol: "USDC", name: "USD Coin", chain: "Base", address: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", decimals: 6 },
    { symbol: "WETH", name: "Wrapped Ether", chain: "Base", address: "0x4200000000000000000000000000000000000006", decimals: 18 },
    { symbol: "cbETH", name: "Coinbase Wrapped Staked ETH", chain: "Base", address: "0x2Ae3F1Ec7F1F5012CFEab0185bfc7aa3cf0DEc22", decimals: 18 },
    { symbol: "DAI", name: "Dai Stablecoin", chain: "Base", address: "0x50c5725949A6F0c72E6C4a641F24049A917DB0Cb", decimals: 18 },
    { symbol: "ETH", name: "Ether (L1)", chain: "Ethereum", address: "native", decimals: 18 },
    { symbol: "SPH", name: "Spheroid Universe", chain: "Ethereum", address: "0x3833dda0aeb6947b98ce454d89366cba8cc55528", decimals: 18 },
    { symbol: "WAVES", name: "Waves Coin", chain: "Waves", address: "native", decimals: 8 },
    { symbol: "TRIPLE", name: "Triple Faucet (Waves ecosystem)", chain: "Waves", address: "custom-faucet", decimals: 8 },
    { symbol: "MATIC", name: "Polygon", chain: "Polygon", address: "native", decimals: 18 },
    { symbol: "BNB", name: "BNB Smart Chain", chain: "BSC", address: "native", decimals: 18 }
  ];

  const isAndroid = /Android/i.test(navigator.userAgent);
  const currentUrl = window.location.href;
  const isHttps = currentUrl.startsWith("https://");
  const isLocalFile = currentUrl.startsWith("file://") || currentUrl.startsWith("content://") || currentUrl.startsWith("blob:") || currentUrl.includes("/assets/www/");
  const dappPathNoProto = (location.host && location.pathname) ? (location.host + location.pathname) : currentUrl.replace(/^https?:\/\//i, "");

  const WALLETS = [
    { id: "kfkbrowser", name: "KFK Browser (Integrato)", site: "https://basescan.org", isKfk: true, detect: () => true, deepLink: () => currentUrl },
    { id: "metamask", name: "MetaMask", site: "https://metamask.io/download/", detect: () => Boolean(window.ethereum && window.ethereum.isMetaMask), deepLink: () => (isHttps && !isLocalFile) ? `https://metamask.app.link/dapp/${encodeURI(dappPathNoProto)}` : "https://metamask.app.link/" },
    { id: "coinbase", name: "Coinbase Wallet", site: "https://www.coinbase.com/wallet/downloads", detect: () => Boolean(window.ethereum && window.ethereum.isCoinbaseWallet), deepLink: () => isHttps ? `https://go.cb-w.com/dapp?cb_url=${encodeURIComponent(currentUrl)}` : "https://go.cb-w.com/" },
    { id: "trust", name: "Trust Wallet", site: "https://trustwallet.com/download", detect: () => Boolean(window.ethereum && window.ethereum.isTrust), deepLink: () => isHttps ? `https://link.trustwallet.com/open_url?coin_id=60&url=${encodeURIComponent(currentUrl)}` : "https://link.trustwallet.com/" },
    { id: "rainbow", name: "Rainbow", site: "https://rainbow.me/download", detect: () => Boolean(window.ethereum && window.ethereum.isRainbow), deepLink: () => isHttps ? `https://rnbwapp.com/wc?uri=${encodeURIComponent(currentUrl)}` : "https://rnbwapp.com/" },
    { id: "rabby", name: "Rabby Wallet", site: "https://rabby.io/", detect: () => Boolean(window.ethereum && window.ethereum.isRabby), deepLink: () => "https://rabby.io/" },
    { id: "waves", name: "Waves Keeper / WX Network", site: "https://wx.network/", detect: () => Boolean(window.WavesKeeper), deepLink: () => "https://wx.network/" }
  ];

  let state = loadState();
  let connectedAccount = null;
  let autoMineTimer = null;
  let balanceCache = {};
  let mwBalanceCache = {};
  let activeExchangeToken = null;

  function loadState() {
    try {
      let raw = localStorage.getItem(LS_KEY);
      if (!raw) {
        for (const k of FALLBACK_KEYS) {
          raw = localStorage.getItem(k);
          if (raw) break;
        }
      }
      if (raw) {
        const p = JSON.parse(raw);
        return {
          wallet: p.wallet || PRIMARY_WALLET,
          wavesAddress: p.wavesAddress || "",
          kfkContract: p.kfkContract || "",
          customTokens: Array.isArray(p.customTokens) ? p.customTokens : [],
          watchedWallets: Array.isArray(p.watchedWallets) ? p.watchedWallets : [{ label: "Wallet Principale EVM", type: "EVM", address: PRIMARY_WALLET }],
          credits: p.credits && typeof p.credits === "object" ? p.credits : {},
          txQueue: Array.isArray(p.txQueue) ? p.txQueue : [],
          miningCount: Number(p.miningCount || 0)
        };
      }
    } catch (e) {}
    return {
      wallet: PRIMARY_WALLET,
      wavesAddress: "",
      kfkContract: "",
      customTokens: [],
      watchedWallets: [{ label: "Wallet Principale EVM", type: "EVM", address: PRIMARY_WALLET }],
      credits: {},
      txQueue: [],
      miningCount: 0
    };
  }
  function saveState() {
    try { localStorage.setItem(LS_KEY, JSON.stringify(state)); } catch (e) {}
  }

  function tokKey(t) { return `${t.chain}:${t.symbol}:${t.address}`; }
  function shortAddr(a) { return a && a.length > 12 ? a.slice(0, 6) + "…" + a.slice(-4) : (a || ""); }
  function log(msg) {
    const el = document.getElementById("trLog");
    el.textContent = `[${new Date().toLocaleTimeString("it-IT")}] ${msg}\n` + el.textContent;
  }
  function logMine(msg) {
    const el = document.getElementById("miningLog");
    el.textContent = `[${new Date().toLocaleTimeString("it-IT")}] ${msg}\n` + el.textContent;
  }
  function logCons(msg) {
    const el = document.getElementById("consLog");
    el.textContent = `[${new Date().toLocaleTimeString("it-IT")}] ${msg}\n` + el.textContent;
  }
  function getActiveWallet() { return connectedAccount || state.wallet || PRIMARY_WALLET; }
  function getAllTokens() {
    const list = [...DEFAULT_TOKENS, ...state.customTokens];
    if (state.kfkContract && !list.some(t => t.symbol === "KFK" && t.chain === "Base")) {
      list.unshift({ symbol: "KFK", name: "KROFKRAM Token", chain: "Base", address: state.kfkContract, decimals: 18 });
    }
    return list;
  }

  function formatUnits(hexVal, decimals) {
    if (!hexVal || hexVal === "0x") return "0";
    const big = BigInt(hexVal);
    const base = 10n ** BigInt(decimals);
    const whole = big / base;
    const frac = (big % base).toString().padStart(decimals, "0").slice(0, 6).replace(/0+$/, "");
    return frac ? `${whole}.${frac}` : whole.toString();
  }
  async function rpcCall(url, method, params) {
    const res = await fetch(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ jsonrpc: "2.0", id: 1, method, params })
    });
    if (!res.ok) throw new Error("HTTP " + res.status);
    const data = await res.json();
    if (data.error) throw new Error(data.error.message || "RPC error");
    return data.result;
  }
  function balanceOfData(addr) {
    return "0x70a08231" + addr.toLowerCase().replace(/^0x/, "").padStart(64, "0");
  }

  // Multi-wallet render & scan
  function renderMultiWallets() {
    const tbody = document.getElementById("multiWalletRows");
    const sel = document.getElementById("consFromWallet");
    tbody.innerHTML = "";
    sel.innerHTML = "";
    state.watchedWallets.forEach((w, idx) => {
      const info = mwBalanceCache[w.address] || { text: "--", status: "in attesa", cls: "" };
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td><strong>${w.label}</strong></td>
        <td><span class="pill">${w.type}</span></td>
        <td class="mono">${shortAddr(w.address)}</td>
        <td class="mono">${info.text}</td>
        <td><span class="pill ${info.cls}">${info.status}</span></td>
        <td><button class="sec" data-rm-mw="${idx}">✕</button></td>
      `;
      tbody.appendChild(tr);

      const opt = document.createElement("option");
      opt.value = w.address;
      opt.textContent = `${w.label} (${shortAddr(w.address)})`;
      sel.appendChild(opt);
    });
    tbody.querySelectorAll("[data-rm-mw]").forEach(b => b.addEventListener("click", () => {
      const i = Number(b.dataset.rmMw);
      state.watchedWallets.splice(i, 1);
      saveState();
      renderMultiWallets();
    }));
  }

  async function scanMultiWallets() {
    logCons(`Avvio scansione di ${state.watchedWallets.length} wallet pubblici...`);
    for (const w of state.watchedWallets) {
      try {
        if (w.type === "Waves") {
          const res = await fetch(`https://nodes.wavesnodes.com/addresses/balance/${w.address}`);
          const j = await res.json();
          const val = (Number(j.balance || 0) / 1e8).toFixed(4);
          mwBalanceCache[w.address] = { text: `${val} WAVES`, status: "OK", cls: "confirmed" };
          logCons(`${w.label}: ${val} WAVES`);
        } else {
          const hexBase = await rpcCall(RPC_MAP.Base, "eth_getBalance", [w.address, "latest"]);
          const valBase = formatUnits(hexBase, 18);
          mwBalanceCache[w.address] = { text: `${valBase} ETH (Base)`, status: "OK", cls: "confirmed" };
          logCons(`${w.label}: ${valBase} ETH su Base`);
        }
      } catch (e) {
        mwBalanceCache[w.address] = { text: "err", status: "RPC err", cls: "failed" };
        logCons(`Errore lettura ${w.label}: ${e.message || e}`);
      }
    }
    renderMultiWallets();
  }

  function renderAssetsTable() {
    const tbody = document.getElementById("assetRows");
    const q = document.getElementById("coinSearch").value.trim().toLowerCase();
    const fChain = document.getElementById("filterChain").value;
    const sortMode = document.getElementById("sortMode").value;

    let rows = getAllTokens().map(tok => {
      const k = tokKey(tok);
      const bInfo = balanceCache[k] || { balance: "--", num: 0, status: "in attesa", cls: "" };
      const credit = Number(state.credits[k] || 0);
      const detected = (bInfo.num > 0 || credit > 0);
      return { tok, k, bInfo, credit, detected };
    });

    if (q) {
      rows = rows.filter(r =>
        r.tok.symbol.toLowerCase().includes(q) ||
        (r.tok.name || "").toLowerCase().includes(q) ||
        r.tok.chain.toLowerCase().includes(q) ||
        r.tok.address.toLowerCase().includes(q)
      );
    }
    if (fChain !== "ALL") rows = rows.filter(r => r.tok.chain === fChain);
    if (sortMode === "only_detected") rows = rows.filter(r => r.detected);

    rows.sort((a, b) => {
      if (sortMode === "detected_first" || sortMode === "only_detected") {
        if (a.detected !== b.detected) return a.detected ? -1 : 1;
        return a.tok.symbol.localeCompare(b.tok.symbol);
      }
      if (sortMode === "chain") return a.tok.chain.localeCompare(b.tok.chain) || a.tok.symbol.localeCompare(b.tok.symbol);
      return a.tok.symbol.localeCompare(b.tok.symbol);
    });

    tbody.innerHTML = "";
    if (!rows.length) {
      tbody.innerHTML = `<tr><td colspan="6" style="color:var(--muted);">Nessuna coin trovata con i filtri attuali.</td></tr>`;
      return;
    }

    rows.forEach(r => {
      const tr = document.createElement("tr");
      tr.className = "clickable";
      const contractLabel = r.tok.address === "native" ? "Nativo" : (r.tok.address === "custom-faucet" ? "Faucet / ID" : `<span class="mono">${shortAddr(r.tok.address)}</span>`);
      tr.innerHTML = `
        <td><strong>${r.tok.symbol}</strong> <span style="color:var(--muted);font-size:0.78rem;">${r.tok.name || ""}</span></td>
        <td><span class="pill">${r.tok.chain}</span></td>
        <td>${contractLabel}</td>
        <td class="mono">${r.bInfo.balance}</td>
        <td class="mono" style="color:${r.credit > 0 ? 'var(--accent2)' : 'var(--muted)'};">${r.credit > 0 ? r.credit : '0'}</td>
        <td><span class="pill ${r.bInfo.cls}">${r.bInfo.status}</span></td>
      `;
      tr.addEventListener("click", () => openExchangeModal(r.tok));
      tbody.appendChild(tr);
    });
  }

  async function refreshAllBalances() {
    const addr = getActiveWallet();
    document.getElementById("activeAddrBox").textContent = addr;
    document.getElementById("primaryAddrLabel").textContent = addr;
    document.getElementById("primaryBaseScan").href = `https://basescan.org/address/${addr}`;
    document.getElementById("rpcStatusBox").textContent = "Aggiornamento…";

    const tokens = getAllTokens();
    let okCount = 0;

    for (const tok of tokens) {
      const k = tokKey(tok);
      try {
        if (tok.chain === "Waves") {
          if (!state.wavesAddress) {
            balanceCache[k] = { balance: "inserisci 3P...", num: 0, status: "attesa addr", cls: "pending" };
            continue;
          }
          if (tok.address === "native") {
            const res = await fetch(`https://nodes.wavesnodes.com/addresses/balance/${state.wavesAddress}`);
            const j = await res.json();
            const val = (Number(j.balance || 0) / 1e8);
            balanceCache[k] = { balance: val.toFixed(4), num: val, status: "OK", cls: "confirmed" };
            okCount++;
          } else {
            balanceCache[k] = { balance: "manuale", num: 0, status: "faucet/ID", cls: "pending" };
          }
          continue;
        }
        const url = RPC_MAP[tok.chain];
        if (!url) continue;
        let hex;
        if (tok.address === "native") {
          hex = await rpcCall(url, "eth_getBalance", [addr, "latest"]);
        } else if (/^0x[a-fA-F0-9]{40}$/.test(tok.address)) {
          hex = await rpcCall(url, "eth_call", [{ to: tok.address, data: balanceOfData(addr) }, "latest"]);
        } else {
          balanceCache[k] = { balance: "0", num: 0, status: "ID manuale", cls: "pending" };
          continue;
        }
        const str = formatUnits(hex, tok.decimals);
        balanceCache[k] = { balance: str, num: Number(str), status: "OK", cls: "confirmed" };
        okCount++;
      } catch (e) {
        balanceCache[k] = { balance: "err", num: 0, status: "RPC err", cls: "failed" };
      }
    }
    renderAssetsTable();
    document.getElementById("rpcStatusBox").textContent = `Letti ${okCount}/${tokens.length}`;

    try {
      const r = await fetch("https://api.coinbase.com/v2/prices/ETH-USD/spot");
      const j = await r.json();
      if (j?.data?.amount) {
        document.getElementById("spotPriceBox").textContent = `$${Number(j.data.amount).toLocaleString("it-IT", { maximumFractionDigits: 2 })}`;
      }
    } catch (e) {
      document.getElementById("spotPriceBox").textContent = "n/d";
    }
  }

  function drawIndicatorChart(symbol) {
    const canvas = document.getElementById("exChartCanvas");
    const ctx = canvas.getContext("2d");
    const w = canvas.width, h = canvas.height;
    ctx.clearRect(0, 0, w, h);
    let seed = 0;
    for (let i = 0; i < symbol.length; i++) seed += symbol.charCodeAt(i) * (i + 3);
    const pts = [];
    let price = 100 + (seed % 50);
    for (let i = 0; i < 40; i++) {
      price += Math.sin(i * 0.45 + seed) * 2.2 + Math.cos(i * 0.2) * 1.1;
      pts.push(Math.max(10, price));
    }
    const min = Math.min(...pts) * 0.98, max = Math.max(...pts) * 1.02;
    const xOf = i => 20 + (i / (pts.length - 1)) * (w - 40);
    const yOf = v => h - 22 - ((v - min) / (max - min || 1)) * (h - 40);
    ctx.strokeStyle = "#1e293b"; ctx.lineWidth = 1;
    for (let g = 0; g <= 4; g++) {
      const y = 18 + g * ((h - 40) / 4);
      ctx.beginPath(); ctx.moveTo(20, y); ctx.lineTo(w - 20, y); ctx.stroke();
    }
    ctx.strokeStyle = "#3b82f6"; ctx.lineWidth = 2;
    ctx.beginPath();
    pts.forEach((v, i) => i === 0 ? ctx.moveTo(xOf(i), yOf(v)) : ctx.lineTo(xOf(i), yOf(v)));
    ctx.stroke();
    ctx.strokeStyle = "#10b981"; ctx.lineWidth = 1.4;
    ctx.beginPath();
    for (let i = 6; i < pts.length; i++) {
      const avg = pts.slice(i - 6, i + 1).reduce((a, b) => a + b, 0) / 7;
      if (i === 6) ctx.moveTo(xOf(i), yOf(avg)); else ctx.lineTo(xOf(i), yOf(avg));
    }
    ctx.stroke();
    const last = pts[pts.length - 1], prev = pts[pts.length - 2];
    const trend = last >= prev ? "Rialzista" : "Ribassista";
    const rsi = Math.min(82, Math.max(22, Math.round(50 + (last - pts[0]) * 1.8)));
    document.getElementById("exIndicatorBadge").textContent = `RSI: ${rsi} | Trend: ${trend}`;
  }

  function openExchangeModal(tok) {
    activeExchangeToken = tok;
    const k = tokKey(tok);
    const bInfo = balanceCache[k] || { balance: "--" };
    const credit = Number(state.credits[k] || 0);
    document.getElementById("exTitle").textContent = `${tok.symbol} — ${tok.name || ""}`;
    document.getElementById("exSubtitle").textContent = `Rete: ${tok.chain} | Contratto/ID: ${tok.address}`;
    document.getElementById("exBalWallet").textContent = bInfo.balance;
    document.getElementById("exBalCredit").textContent = String(credit);
    document.getElementById("exFeeInfo").textContent = FEE_LABEL[tok.chain] || "Variabile";
    document.getElementById("exReceiveAddr").value = tok.chain === "Waves" ? (state.wavesAddress || "Imposta indirizzo 3P... nel tab Crypto & Wallet") : getActiveWallet();
    drawIndicatorChart(tok.symbol);
    document.getElementById("exchangeModal").classList.add("open");
  }

  // Modal Connect Wallet (AGGIORNATO IN v9: apre nel browser interno del wallet selezionato + opzione Browser KFK)
  function copyTextWithFallback(text, statusEl) {
    const onDone = (ok) => {
      if (statusEl) {
        statusEl.textContent = ok ? "Copiato! Incollalo nel wallet" : "Seleziona e copia manualmente";
        statusEl.className = ok ? "pill confirmed" : "pill pending";
        setTimeout(() => {
          statusEl.textContent = "Per qualsiasi wallet";
          statusEl.className = "pill";
        }, 3000);
      }
      log(ok ? `Link app copiato negli appunti: ${text}` : "Copia automatica non disponibile; usa la casella di testo.");
    };
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(() => onDone(true)).catch(() => fallbackCopy(text, onDone));
    } else {
      fallbackCopy(text, onDone);
    }
  }
  function fallbackCopy(text, cb) {
    try {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.left = "-9999px";
      document.body.appendChild(ta);
      ta.focus();
      ta.select();
      const ok = document.execCommand("copy");
      document.body.removeChild(ta);
      cb(ok);
    } catch (e) {
      cb(false);
    }
  }

  function renderWalletModal() {
    const appInput = document.getElementById("appLinkCopyInput");
    if (appInput) appInput.value = currentUrl;
    const hasProvider = Boolean(window.ethereum || window.WavesKeeper);
    document.getElementById("walletEnvNote").innerHTML = hasProvider
      ? "✅ Provider wallet rilevato in questo browser: premi <strong>Collega qui</strong> per aprire il popup ufficiale di connessione."
      : (isLocalFile || !isHttps
          ? `⚠️ <strong>Ambiente Android / file locale rilevato</strong> (non https://): qui dentro non esiste <code>window.ethereum</code> e i deep link automatici non possono aprire questo file nel browser di MetaMask.<br/>• Per collegarti davvero: pubblica questo file su un indirizzo <strong>https://</strong> e incollalo nel Browser interno di MetaMask.<br/>• Usa <strong>Copia Link App</strong> qui sotto oppure <strong>Apri nel Browser KFK</strong>.`
          : `ℹ️ Nessun provider rilevato${isAndroid ? " (Android / Chrome)" : ""}. Premi <strong>Apri nel Browser</strong> del wallet oppure copia il link qui sotto e incollalo nella barra del browser interno del wallet.`);

    const container = document.getElementById("walletListContainer");
    container.innerHTML = "";
    WALLETS.forEach(w => {
      const detected = w.detect();
      const dappUrl = w.deepLink();
      const item = document.createElement("div");
      item.className = "wallet-item";
      item.innerHTML = `
        <div class="wallet-item-top">
          <span class="wallet-name">${w.name}</span>
          <span class="pill ${detected ? "confirmed" : ""}">${detected ? "Rilevato qui" : "Browser esterno"}</span>
        </div>
        <div class="wallet-actions">
          ${w.isKfk
            ? `<button class="ok" data-open-kfk="${currentUrl}">Apri nel Browser KFK</button>
               <button class="sec" data-open-kfk="https://basescan.org">Apri BaseScan in KFK</button>`
            : `${detected ? `<button class="ok" data-connect-id="${w.id}">Collega qui</button>` : ""}
               ${(isHttps && !isLocalFile)
                 ? `<a class="btn ${detected ? "sec" : "ok"}" href="${dappUrl}" target="_blank" rel="noopener">Apri nel Browser ${w.name}</a>`
                 : `<button class="sec" data-local-warn="${w.name}">Apri in ${w.name} (richiede HTTPS)</button>`
               }
               <button class="sec" data-open-kfk="${w.site}">Apri nel Browser KFK</button>
               <a class="btn sec" href="${w.site}" target="_blank" rel="noopener">Sito Ufficiale ↗</a>`
          }
        </div>
      `;
      container.appendChild(item);
    });

    container.querySelectorAll("[data-connect-id]").forEach(btn => {
      btn.addEventListener("click", async () => {
        try {
          await ensureMetaMask();
          document.getElementById("walletModal").classList.remove("open");
          refreshAllBalances();
        } catch (e) { log(e.message || e); }
      });
    });

    container.querySelectorAll("[data-open-kfk]").forEach(btn => {
      btn.addEventListener("click", () => {
        document.getElementById("walletModal").classList.remove("open");
        openInKfkBrowser(btn.dataset.openKfk);
      });
    });

    container.querySelectorAll("[data-local-warn]").forEach(btn => {
      btn.addEventListener("click", () => {
        const wName = btn.dataset.localWarn;
        alert(`Stai aprendo un file locale su Android (non https://).\n${wName} non può aprire file locali tramite deep link.\n\nSoluzione: usa "Copia Link App" dopo aver pubblicato il file su un indirizzo https:// (es. GitHub Pages o Netlify) e incollalo nel browser interno di ${wName}.`);
      });
    });
  }

  // Browser KFK functions
  function openInKfkBrowser(url) {
    let target = (url || "").trim();
    if (!target) return;
    if (!/^https?:\/\//i.test(target) && !target.startsWith("blob:") && !target.startsWith("data:")) {
      target = "https://" + target;
    }
    document.getElementById("kfkUrlInput").value = target;
    document.getElementById("kfkBrowserFrame").src = target;
    document.getElementById("btnKfkExternal").href = target;
    document.querySelector('[data-tab="kfkbrowser"]').click();
  }

  async function ensureMetaMask() {
    if (!window.ethereum) {
      renderWalletModal();
      document.getElementById("walletModal").classList.add("open");
      throw new Error("window.ethereum non disponibile");
    }
    const accounts = await window.ethereum.request({ method: "eth_requestAccounts" });
    connectedAccount = accounts[0];
    document.getElementById("connStatus").textContent = `Wallet: ${shortAddr(connectedAccount)}`;
    document.getElementById("connStatus").classList.remove("badge-warn");
    return connectedAccount;
  }

  function renderTxQueue() {
    const tbody = document.getElementById("txQueueRows");
    tbody.innerHTML = "";
    if (!state.txQueue.length) {
      tbody.innerHTML = `<tr><td colspan="6" style="color:var(--muted);">Nessuna transazione in coda.</td></tr>`;
      return;
    }
    state.txQueue.forEach((tx, i) => {
      const tr = document.createElement("tr");
      const hashLink = tx.txHash ? `<a href="https://basescan.org/tx/${tx.txHash}" target="_blank" rel="noopener">BaseScan ↗</a>` : "";
      tr.innerHTML = `
        <td style="font-size:0.78rem;color:var(--muted);">${tx.createdAt || ""}</td>
        <td>${tx.label || "Trade / TX"}</td>
        <td class="mono">${shortAddr(tx.to)}</td>
        <td class="mono">${tx.valueEth}</td>
        <td><span class="pill ${tx.status}">${tx.status}</span> ${hashLink}</td>
        <td style="display:flex;gap:6px;">
          ${tx.status === "pending" ? `<button class="ok" data-sign="${i}">Firma &amp; Trasmetti</button>` : ""}
          <button class="sec" data-del="${i}">✕</button>
        </td>
      `;
      tbody.appendChild(tr);
    });
    tbody.querySelectorAll("[data-sign]").forEach(b => b.addEventListener("click", async () => {
      const tx = state.txQueue[Number(b.dataset.sign)];
      try {
        const from = await ensureMetaMask();
        const wei = "0x" + BigInt(Math.round(Number(tx.valueEth) * 1e18)).toString(16);
        const hash = await window.ethereum.request({ method: "eth_sendTransaction", params: [{ from, to: tx.to, value: wei, data: "0x" }] });
        tx.txHash = hash; tx.status = "sent"; saveState(); renderTxQueue();
        log(`TX inviata: ${hash}`);
      } catch (e) { log("Firma annullata: " + (e.message || e)); }
    }));
    tbody.querySelectorAll("[data-del]").forEach(b => b.addEventListener("click", () => {
      state.txQueue.splice(Number(b.dataset.del), 1); saveState(); renderTxQueue();
    }));
  }

  function updateMiningUI() {
    document.getElementById("miningCountBox").textContent = `${state.miningCount} KFK`;
    document.getElementById("miningTabTotal").textContent = `${state.miningCount} KFK`;
    document.getElementById("kfkContractDisplay").textContent = state.kfkContract || "Non registrato";
    document.getElementById("kfkContractInput").value = state.kfkContract || "";
  }
  function incrementMining(src) {
    state.miningCount += 1; saveState(); updateMiningUI();
    logMine(`+1 KFK (${src}) — totale: ${state.miningCount} KFK`);
  }
  function downloadFile(name, content, type = "application/json") {
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([content], { type }));
    a.download = name; a.click(); URL.revokeObjectURL(a.href);
  }

  // Events
  document.querySelectorAll("nav.tabs button").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll("nav.tabs button").forEach(b => b.classList.remove("active"));
      document.querySelectorAll("section.panel").forEach(p => p.classList.remove("active"));
      btn.classList.add("active");
      document.getElementById("tab-" + btn.dataset.tab).classList.add("active");
    });
  });

  document.getElementById("btnHeaderKfkBrowser").addEventListener("click", () => {
    document.querySelector('[data-tab="kfkbrowser"]').click();
  });
  document.getElementById("btnConnect").addEventListener("click", () => { renderWalletModal(); document.getElementById("walletModal").classList.add("open"); });
  document.getElementById("btnCloseWalletModal").addEventListener("click", () => document.getElementById("walletModal").classList.remove("open"));
  document.getElementById("btnCloseExchange").addEventListener("click", () => document.getElementById("exchangeModal").classList.remove("open"));

  // Browser KFK events
  document.getElementById("btnKfkGo").addEventListener("click", () => openInKfkBrowser(document.getElementById("kfkUrlInput").value));
  document.getElementById("kfkUrlInput").addEventListener("keydown", (e) => {
    if (e.key === "Enter") openInKfkBrowser(document.getElementById("kfkUrlInput").value);
  });
  document.getElementById("btnKfkReload").addEventListener("click", () => {
    const f = document.getElementById("kfkBrowserFrame");
    if (f.src) f.src = f.src;
  });
  document.getElementById("btnKfkOpenSelf").addEventListener("click", () => { if (isBlobUrl) { alert("Anteprima blob:// bloccata dalla policy del browser (ERR_BLOCKED_BY_CSP). Usa i segnalibri o carica un file HTML locale."); return; } openInKfkBrowser(currentUrl); });
  const isBlobUrl = currentUrl.startsWith("blob:");
  document.getElementById("btnCopyAppLink").addEventListener("click", () => {
    if (isBlobUrl) {
      alert("Stai visualizzando un'anteprima sandbox (blob://) che MetaMask non può aprire.\nScarica prima il file .html sul dispositivo o caricalo su un indirizzo https:// (es. GitHub Pages o Netlify).");
      return;
    }
    copyTextWithFallback(currentUrl, document.getElementById("copyAppLinkStatus"));
  });
  document.getElementById("btnKfkCopySelfLink").addEventListener("click", () => {
    if (isBlobUrl) {
      alert("Link blob:// non utilizzabile nel browser del wallet. Scarica il file .html o ospitalo su https://.");
      return;
    }
    copyTextWithFallback(currentUrl, document.getElementById("copyAppLinkStatus"));
    const b = document.getElementById("btnKfkCopySelfLink");
    b.textContent = "Copiato!";
    setTimeout(() => { b.textContent = "Copia Link App"; }, 2200);
  });
  document.getElementById("btnOpenRemixKfk").addEventListener("click", () => {
    navigator.clipboard?.writeText(SOLIDITY_KFK);
    openInKfkBrowser("https://remix.ethereum.org");
    logMine("Codice Solidity KFKToken copiato! Incollalo su Remix IDE per compilare e deployare su Base Mainnet.");
  });
  document.getElementById("kfkOpenLocalFile").addEventListener("change", (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const blobUrl = URL.createObjectURL(file);
    document.getElementById("kfkUrlInput").value = file.name;
    document.getElementById("kfkBrowserFrame").src = blobUrl;
    document.getElementById("btnKfkExternal").href = blobUrl;
  });
  document.querySelectorAll("[data-kfk-bm]").forEach(btn => {
    btn.addEventListener("click", () => openInKfkBrowser(btn.dataset.kfkBm));
  });

  // Multi-wallet & Consolidate events
  document.getElementById("btnAddWatchedWallet").addEventListener("click", () => {
    const label = document.getElementById("mwLabel").value.trim() || "Wallet Secondario";
    const type = document.getElementById("mwType").value;
    const address = document.getElementById("mwAddr").value.trim();
    if (!address) { alert("Inserisci un indirizzo pubblico."); return; }
    state.watchedWallets.push({ label, type, address });
    saveState();
    document.getElementById("mwLabel").value = "";
    document.getElementById("mwAddr").value = "";
    renderMultiWallets();
    scanMultiWallets();
  });
  document.getElementById("btnScanMultiWallet").addEventListener("click", scanMultiWallets);

  document.getElementById("btnQueueConsolidate").addEventListener("click", () => {
    const asset = document.getElementById("consAsset").value;
    const op = document.getElementById("consOp").value;
    const val = document.getElementById("consAmount").value;
    const to = document.getElementById("consTo").value.trim();
    if (!to) { alert("Inserisci un indirizzo di destinazione."); return; }
    const label = op === "CONSOLIDATE" ? `Raggruppa ${asset}` : `Converti ${asset}`;
    state.txQueue.unshift({
      id: Date.now(), createdAt: new Date().toLocaleString("it-IT"),
      label, to, valueEth: val, status: "pending"
    });
    saveState();
    renderTxQueue();
    logCons(`TX aggiunta alla coda: ${label} (${val}) → ${shortAddr(to)}`);
    document.querySelector('[data-tab="trading"]').click();
  });

  document.querySelectorAll("[data-extab]").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll("[data-extab]").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      ["trade", "credit", "send", "receive"].forEach(p => {
        document.getElementById("exPanel-" + p).style.display = p === btn.dataset.extab ? "block" : "none";
      });
    });
  });

  document.getElementById("btnExAddCredit").addEventListener("click", () => {
    if (!activeExchangeToken) return;
    const k = tokKey(activeExchangeToken);
    const amt = Number(document.getElementById("exCreditAdd").value || 0);
    if (!Number.isFinite(amt) || amt <= 0) return;
    state.credits[k] = Number(state.credits[k] || 0) + amt;
    saveState();
    document.getElementById("exBalCredit").textContent = String(state.credits[k]);
    renderAssetsTable();
  });
  document.getElementById("btnExResetCredit").addEventListener("click", () => {
    if (!activeExchangeToken) return;
    delete state.credits[tokKey(activeExchangeToken)];
    saveState();
    document.getElementById("exBalCredit").textContent = "0";
    renderAssetsTable();
  });
  document.getElementById("btnExCopyAddr").addEventListener("click", () => {
    navigator.clipboard?.writeText(document.getElementById("exReceiveAddr").value);
  });
  document.getElementById("btnExQueueOrder").addEventListener("click", () => {
    if (!activeExchangeToken) return;
    const side = document.getElementById("exOrderSide").value;
    const amt = document.getElementById("exOrderAmt").value;
    const lev = document.getElementById("exLeverage").value;
    state.txQueue.unshift({
      id: Date.now(), createdAt: new Date().toLocaleString("it-IT"),
      label: `${side} ${activeExchangeToken.symbol} (${lev}x)`,
      to: getActiveWallet(), valueEth: amt, status: "pending"
    });
    saveState(); renderTxQueue();
    document.getElementById("exchangeModal").classList.remove("open");
    document.querySelector('[data-tab="trading"]').click();
  });
  document.getElementById("btnExSendQueue").addEventListener("click", () => {
    if (!activeExchangeToken) return;
    const to = document.getElementById("exSendTo").value.trim();
    const amt = document.getElementById("exSendAmt").value;
    if (!to) return;
    state.txQueue.unshift({
      id: Date.now(), createdAt: new Date().toLocaleString("it-IT"),
      label: `Invio ${activeExchangeToken.symbol} (${activeExchangeToken.chain})`,
      to, valueEth: amt, status: "pending"
    });
    saveState(); renderTxQueue();
    document.getElementById("exchangeModal").classList.remove("open");
    document.querySelector('[data-tab="trading"]').click();
  });

  ["coinSearch", "filterChain", "sortMode"].forEach(id => {
    document.getElementById(id).addEventListener("input", renderAssetsTable);
    document.getElementById(id).addEventListener("change", renderAssetsTable);
  });

  document.getElementById("btnAddToken").addEventListener("click", () => {
    const chain = document.getElementById("tokChain").value;
    const symbol = document.getElementById("tokSymbol").value.trim().toUpperCase();
    const address = document.getElementById("tokAddr").value.trim();
    const decimals = Number(document.getElementById("tokDec").value || 18);
    if (!symbol || !address) { alert("Inserisci simbolo e indirizzo contratto/asset ID."); return; }
    state.customTokens.push({ symbol, name: `Custom ${chain}`, chain, address, decimals });
    saveState();
    document.getElementById("tokSymbol").value = "";
    document.getElementById("tokAddr").value = "";
    refreshAllBalances();
  });

  document.getElementById("btnSaveWavesAddr").addEventListener("click", () => {
    state.wavesAddress = document.getElementById("wavesAddrInput").value.trim();
    saveState();
    refreshAllBalances();
  });

  document.getElementById("btnRegisterKfkContract").addEventListener("click", () => {
    const addr = document.getElementById("kfkContractInput").value.trim();
    if (!/^0x[a-fA-F0-9]{40}$/.test(addr)) { alert("Inserisci un indirizzo contratto 0x... valido."); return; }
    state.kfkContract = addr;
    saveState(); updateMiningUI(); refreshAllBalances();
  });
  document.getElementById("btnCopySolidity").addEventListener("click", () => navigator.clipboard?.writeText(SOLIDITY_KFK));
  document.getElementById("btnDownloadSolidity").addEventListener("click", () => downloadFile("KFKToken.sol", SOLIDITY_KFK, "text/plain"));

  document.getElementById("btnCopyDeployParams").addEventListener("click", () => {
    const sup = document.getElementById("kfkInitSupply").value.trim() || "1000000";
    const tr = document.getElementById("kfkInitTreasury").value.trim() || PRIMARY_WALLET;
    const fee = document.getElementById("kfkInitFeeBps").value.trim() || "0";
    const txt = `${sup}, ${tr}, ${fee}`;
    navigator.clipboard?.writeText(txt);
    logMine(`Parametri costruttore copiati: ${txt}`);
  });

  document.getElementById("btnGlobalRefresh").addEventListener("click", refreshAllBalances);
  document.getElementById("btnExportState").addEventListener("click", () => downloadFile("krofkram_v33_v9_backup.json", JSON.stringify(state, null, 2)));
  document.getElementById("btnExportTxFile").addEventListener("click", () => downloadFile("kfk_trading_tx_queue.json", JSON.stringify({ chainId: BASE_CHAIN_ID, wallet: getActiveWallet(), transactions: state.txQueue }, null, 2)));
  document.getElementById("btnClearTx").addEventListener("click", () => { state.txQueue = []; saveState(); renderTxQueue(); });

  document.getElementById("btnGenTxSignal").addEventListener("click", () => {
    const mode = document.getElementById("trMode").value;
    const to = document.getElementById("trTarget").value.trim();
    const val = document.getElementById("trCapEth").value;
    if (mode === "sim") { log(`[SIMULAZIONE] Segnale ${val} ETH -> ${shortAddr(to)}`); return; }
    state.txQueue.unshift({ id: Date.now(), createdAt: new Date().toLocaleString("it-IT"), label: "Auto-Trading (Min Fee)", to, valueEth: val, status: "pending" });
    saveState(); renderTxQueue();
  });

  document.getElementById("btnAddSendToQueue").addEventListener("click", () => {
    state.txQueue.unshift({ id: Date.now(), createdAt: new Date().toLocaleString("it-IT"), label: "Invio Diretto ETH", to: document.getElementById("sendTo").value.trim(), valueEth: document.getElementById("sendAmount").value, status: "pending" });
    saveState(); renderTxQueue(); document.querySelector('[data-tab="trading"]').click();
  });

  document.getElementById("btnResetLocal").addEventListener("click", () => {
    localStorage.removeItem(LS_KEY); state = loadState(); updateMiningUI(); renderAssetsTable(); renderTxQueue(); renderMultiWallets();
  });


  function mergeUniqueTx(list) {
    if (!Array.isArray(list)) return 0;
    const seen = new Set(state.txQueue.map(t => `${t.id || ""}|${t.txHash || ""}|${t.createdAt || ""}|${t.label || ""}|${t.to || ""}|${t.valueEth || ""}`));
    let added = 0;
    for (const tx of list) {
      if (!tx || typeof tx !== "object") continue;
      const key = `${tx.id || ""}|${tx.txHash || ""}|${tx.createdAt || ""}|${tx.label || ""}|${tx.to || ""}|${tx.valueEth || ""}`;
      if (!seen.has(key)) {
        seen.add(key);
        state.txQueue.push(tx);
        added++;
      }
    }
    return added;
  }

  function mergeJsonPayload(data, fileName) {
    let summary = [];
    if (!data || typeof data !== "object") return summary;

    // 1. Mining / maturato KFK (prende il massimo o somma se esplicitato)
    const mVal = Number(data.miningCount ?? data.mined ?? data.kfkMined ?? 0);
    if (Number.isFinite(mVal) && mVal > 0) {
      if (mVal > state.miningCount) {
        state.miningCount = mVal;
        summary.push(`mining aggiornato a ${mVal} KFK`);
      } else {
        summary.push(`mining già ≥ ${mVal} KFK`);
      }
    }

    // 2. Transazioni (backup completo o file coda tx)
    const txs = Array.isArray(data.txQueue) ? data.txQueue
      : (Array.isArray(data.transactions) ? data.transactions
      : (Array.isArray(data) ? data : []));
    if (txs.length) {
      const n = mergeUniqueTx(txs);
      summary.push(`+${n} TX univoche`);
    }

    // 3. Crediti app locali
    if (data.credits && typeof data.credits === "object") {
      let cAdded = 0;
      for (const [k, v] of Object.entries(data.credits)) {
        const num = Number(v || 0);
        if (Number.isFinite(num) && num > Number(state.credits[k] || 0)) {
          state.credits[k] = num;
          cAdded++;
        }
      }
      if (cAdded) summary.push(`${cAdded} crediti aggiornati`);
    }

    // 4. Token custom
    if (Array.isArray(data.customTokens)) {
      const existing = new Set(state.customTokens.map(t => tokKey(t)));
      let tAdded = 0;
      for (const tok of data.customTokens) {
        if (tok && tok.symbol && tok.address && !existing.has(tokKey(tok))) {
          existing.add(tokKey(tok));
          state.customTokens.push(tok);
          tAdded++;
        }
      }
      if (tAdded) summary.push(`+${tAdded} token`);
    }

    // 5. Wallet pubblici osservati
    if (Array.isArray(data.watchedWallets)) {
      const existingW = new Set(state.watchedWallets.map(w => (w.address || "").toLowerCase()));
      let wAdded = 0;
      for (const w of data.watchedWallets) {
        if (w && w.address && !existingW.has(w.address.toLowerCase())) {
          existingW.add(w.address.toLowerCase());
          state.watchedWallets.push(w);
          wAdded++;
        }
      }
      if (wAdded) summary.push(`+${wAdded} wallet`);
    }

    // 6. Contratto KFK e indirizzo Waves
    if (data.kfkContract && !state.kfkContract) {
      state.kfkContract = data.kfkContract;
      summary.push("contratto KFK importato");
    }
    if (data.wavesAddress && !state.wavesAddress) {
      state.wavesAddress = data.wavesAddress;
      summary.push("indirizzo Waves importato");
    }

    return summary;
  }

  async function handleMultipleJsonFiles(fileList) {
    const files = Array.from(fileList || []);
    if (!files.length) return;
    let totalFiles = 0;
    for (const file of files) {
      try {
        const text = await file.text();
        const data = JSON.parse(text);
        const s = mergeJsonPayload(data, file.name);
        totalFiles++;
        log(`Importato ${file.name}: ${s.length ? s.join(", ") : "nessun nuovo dato"}`);
        logMine(`Importato ${file.name}: ${s.length ? s.join(", ") : "nessun nuovo dato"}`);
      } catch (e) {
        log(`Errore lettura ${file.name}: ${e.message || e}`);
      }
    }
    saveState();
    updateMiningUI();
    renderAssetsTable();
    renderTxQueue();
    renderMultiWallets();
    alert(`Importati ${totalFiles}/${files.length} file JSON senza perdere lo storico.
Totale Mining: ${state.miningCount} KFK
Totale TX in coda: ${state.txQueue.length}`);
  }

  document.getElementById("importStateFile").addEventListener("change", (e) => {
    handleMultipleJsonFiles(e.target.files);
    e.target.value = "";
  });
  document.getElementById("importTxFile").addEventListener("change", (e) => {
    handleMultipleJsonFiles(e.target.files);
    e.target.value = "";
  });

  // Init
  document.getElementById("solidityCodeBox").textContent = SOLIDITY_KFK;
  document.getElementById("wavesAddrInput").value = state.wavesAddress || "";
  document.getElementById("kfkBrowserFrame").src = "https://basescan.org";
  updateMiningUI();
  renderAssetsTable();
  renderTxQueue();
  renderMultiWallets();
  refreshAllBalances();
})();
</script>
</body>
</html>
