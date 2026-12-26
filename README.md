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
