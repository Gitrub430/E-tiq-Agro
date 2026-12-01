# E-tik-Agro
EtiqAgro Euskadi: Plataforma ligera de trazabilidad operativa y etiquetado digital inteligente (QR) para pequeños productores agroalimentarios y bodegas.




<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EtiqAgro Euskadi - Etiqueta Digital QR y Trazabilidad</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root { --primary: #5b1829; --bg: #f8f9fa; --card: #ffffff; --text: #1f2937; }
    body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 20px; }
    .container { max-width: 1000px; margin: auto; display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
    @media (max-width: 768px) { .container { grid-template-columns: 1fr; } }
    .card { background: var(--card); padding: 24px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.06); }
    h1 { color: var(--primary); font-size: 1.4rem; margin-top: 0; }
    h2 { font-size: 1.1rem; border-bottom: 1px solid #e5e7eb; padding-bottom: 8px; }
    label { display: block; font-size: 0.85rem; font-weight: 600; margin: 12px 0 4px; }
    input, textarea, select { width: 100%; padding: 9px; border: 1px solid #d1d5db; border-radius: 6px; box-sizing: border-box; font-size: 0.95rem; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    button { background: var(--primary); color: white; border: none; padding: 12px 16px; border-radius: 8px; font-weight: 600; cursor: pointer; width: 100%; margin-top: 16px; }
    button:hover { opacity: 0.92; }
    .btn-sec { background: #374151; margin-top: 8px; }
    .phone-preview { border: 8px solid #1f2937; border-radius: 28px; padding: 18px; background: #fff; max-width: 340px; margin: auto; }
    .lang-bar { display: flex; gap: 6px; justify-content: flex-end; margin-bottom: 10px; }
    .lang-btn { width: auto; padding: 4px 8px; margin: 0; font-size: 0.75rem; background: #e5e7eb; color: #111; }
    .lang-btn.active { background: var(--primary); color: #fff; }
    table { width: 100%; border-collapse: collapse; font-size: 0.85rem; margin-top: 10px; }
    td, th { border-bottom: 1px solid #e5e7eb; padding: 6px 4px; text-align: left; }
    #qrcode { display: flex; justify-content: center; margin: 16px 0; }
    .badge { background: #ecfdf5; color: #065f46; padding: 4px 8px; border-radius: 4px; font-size: 0.75rem; font-weight: 600; }
  </style>
</head>
<body>

<div class="container">
  <!-- PANEL PRODUCTOR -->
  <div class="card">
    <span class="badge">MVP Prototipo · Reglamento UE 2021/2117</span>
    <h1>EtiqAgro · Generador QR y Lote</h1>
    <p style="font-size:0.85rem; color:#4b5563;">Introduce los datos del lote para generar la etiqueta electrónica obligatoria sin publicidad ni rastreo y la ficha interna de trazabilidad.</p>

    <label>Bodega / Productor</label>
    <input type="text" id="producer" value="Bodegas Rioja Alavesa S.L. (Oyón-Oion)" oninput="updatePreview()">

    <div class="row">
      <div>
        <label>Nombre del Producto</label>
        <input type="text" id="product" value="Crianza Tempranillo 2024" oninput="updatePreview()">
      </div>
      <div>
        <label>Código de Lote</label>
        <input type="text" id="lot" value="L-2026-04A" oninput="updatePreview()">
      </div>
    </div>

    <div class="row">
      <div>
        <label>Grado Alcohólico (% Vol.)</label>
        <input type="number" step="0.1" id="alc" value="13.5" oninput="updatePreview()">
      </div>
      <div>
        <label>Azúcares residuales (g/L)</label>
        <input type="number" step="0.1" id="sugar" value="1.8" oninput="updatePreview()">
      </div>
    </div>

    <label>Lista de Ingredientes y Aditivos</label>
    <textarea id="ingredients" rows="2" oninput="updatePreview()">Uva Tempranillo, conservantes y antioxidantes (SULFITOS), estabilizantes (goma arábiga).</textarea>

    <label>Alérgenos destacados</label>
    <input type="text" id="allergens" value="Contiene SULFITOS" oninput="updatePreview()">

    <button onclick="generateQR()">Actualizar Código QR de Imprenta</button>
    <button class="btn-sec" onclick="window.print()">Imprimir Ficha Interna de Trazabilidad (PDF)</button>
  </div>

  <!-- VISTA PREVIA MÓVIL CONSUMIDOR -->
  <div class="card" style="background:#f3f4f6;">
    <h2 style="text-align:center; border:none;">Vista Previa en Móvil del Consumidor</h2>
    <div class="phone-preview">
      <div class="lang-bar">
        <button class="lang-btn active" onclick="setLang('es', this)">ES</button>
        <button class="lang-btn" onclick="setLang('eu', this)">EU</button>
        <button class="lang-btn" onclick="setLang('en', this)">EN</button>
      </div>
      <div style="font-size:0.75rem; color:#6b7280;" id="p-producer"></div>
      <h3 style="margin:4px 0; color:var(--primary);" id="p-product"></h3>
      <div style="font-size:0.8rem; margin-bottom:10px;"><strong id="lbl-lot">Lote:</strong> <span id="p-lot"></span></div>

      <table>
        <thead>
          <tr><th id="lbl-nut">Información Nutricional (100 ml)</th><th>Valor</th></tr>
        </thead>
        <tbody>
          <tr><td id="lbl-energy">Valor energético</td><td id="p-energy"></td></tr>
          <tr><td id="lbl-carbs">Hidratos de carbono</td><td id="p-carbs"></td></tr>
          <tr><td id="lbl-sugars">de los cuales azúcares</td><td id="p-sugars"></td></tr>
          <tr><td id="lbl-fats">Grasas / Proteínas / Sal</td><td>0 g</td></tr>
        </tbody>
      </table>

      <p style="font-size:0.8rem; margin-top:12px;"><strong id="lbl-ing">Ingredientes:</strong> <span id="p-ing"></span></p>
      <p style="font-size:0.8rem; color:#991b1b;"><strong id="lbl-alg">Alérgenos:</strong> <span id="p-alg"></span></p>

      <div id="qrcode"></div>
      <p style="text-align:center; font-size:0.7rem; color:#6b7280; margin:0;">Etiqueta electrónica libre de rastreo comercial · Reg. (UE) 2021/2117</p>
    </div>
  </div>
</div>

<script>
  let currentLang = 'es';
  const dict = {
    es: { lot: 'Lote:', nut: 'Información Nutricional (100 ml)', energy: 'Valor energético', carbs: 'Hidratos de carbono', sugars: 'de los cuales azúcares', fats: 'Grasas / Proteínas / Sal', ing: 'Ingredientes:', alg: 'Alérgenos:' },
    eu: { lot: 'Lotea:', nut: 'Nutrizio-informazioa (100 ml)', energy: 'Balio energetikoa', carbs: 'Karbohidratoak', sugars: 'horietatik azukreak', fats: 'Koipeak / Proteinak / Gatza', ing: 'Osagaiak:', alg: 'Alergenoak:' },
    en: { lot: 'Batch:', nut: 'Nutrition Declaration (100 ml)', energy: 'Energy', carbs: 'Carbohydrate', sugars: 'of which sugars', fats: 'Fat / Protein / Salt', ing: 'Ingredients:', alg: 'Allergens:' }
  };

  function setLang(lang, btn) {
    currentLang = lang;
    document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    updatePreview();
  }

  function updatePreview() {
    const t = dict[currentLang];
    document.getElementById('lbl-lot').innerText = t.lot;
    document.getElementById('lbl-nut').innerText = t.nut;
    document.getElementById('lbl-energy').innerText = t.energy;
    document.getElementById('lbl-carbs').innerText = t.carbs;
    document.getElementById('lbl-sugars').innerText = t.sugars;
    document.getElementById('lbl-fats').innerText = t.fats;
    document.getElementById('lbl-ing').innerText = t.ing;
    document.getElementById('lbl-alg').innerText = t.alg;

    document.getElementById('p-producer').innerText = document.getElementById('producer').value;
    document.getElementById('p-product').innerText = document.getElementById('product').value;
    document.getElementById('p-lot').innerText = document.getElementById('lot').value;
    document.getElementById('p-ing').innerText = document.getElementById('ingredients').value;
    document.getElementById('p-alg').innerText = document.getElementById('allergens').value;

    // Cálculo estándar UE: 1ml alcohol = 0.789g * 7 kcal = 5.523 kcal | 1g azúcar = 4 kcal
    const alc = parseFloat(document.getElementById('alc').value) || 0;
    const sugarG100 = (parseFloat(document.getElementById('sugar').value) || 0) / 10;
    const kcal = Math.round((alc * 5.523) + (sugarG100 * 4) + 2);
    const kj = Math.round(kcal * 4.184);

    document.getElementById('p-energy').innerText = `${kj} kJ / ${kcal} kcal`;
    document.getElementById('p-carbs').innerText = `${(sugarG100 + 0.2).toFixed(1)} g`;
    document.getElementById('p-sugars').innerText = `${sugarG100.toFixed(1)} g`;
  }

  function generateQR() {
    const qrContainer = document.getElementById('qrcode');
    qrContainer.innerHTML = '';
    const lot = encodeURIComponent(document.getElementById('lot').value);
    const prod = encodeURIComponent(document.getElementById('product').value);
    new QRCode(qrContainer, {
      text: `https://etiqagro.eus/v/${lot}?p=${prod}`,
      width: 110,
      height: 110,
      colorDark: "#5b1829",
      colorLight: "#ffffff"
    });
  }

  updatePreview();
  generateQR();
</script>
</body>
</html>
