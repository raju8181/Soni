# Soni
batch sticker scanner 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Advanced Batch Extractor with Zoom & Crop</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root { --primary: #0d6efd; --success: #198754; --dark: #212529; --bg: #f4f6f9; }
    body { font-family: system-ui, -apple-system, sans-serif; padding: 16px; max-width: 900px; margin: auto; background: var(--bg); color: var(--dark); }
    .card { background: #fff; padding: 18px; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.08); margin-bottom: 16px; }
    h3 { margin-top: 0; border-bottom: 1px solid #eee; padding-bottom: 8px; font-size: 1.1rem; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin: 10px 0; align-items: center; }
    button { padding: 9px 14px; border: none; border-radius: 6px; cursor: pointer; font-weight: 600; background: var(--primary); color: #fff; transition: 0.2s; }
    button:hover { opacity: 0.9; }
    button.secondary { background: #6c757d; }
    button.success { background: var(--success); }
    button.warning { background: #fd7e14; }
    select, input[type="text"], input[type="password"], textarea { padding: 9px; border: 1px solid #ced4da; border-radius: 6px; font-family: monospace; width: 100%; box-sizing: border-box; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 600px) { .grid-2 { grid-template-columns: 1fr; } }
    .canvas-container { position: relative; width: 100%; height: 500px; border: 2px solid #adb5bd; background: #1a1a1a; border-radius: 6px; overflow: hidden; }
    #viewport { width: 100%; height: 100%; cursor: grab; display: flex; align-items: center; justify-content: center; }
    #viewport:active { cursor: grabbing; }
    canvas { display: block; max-width: none; max-height: none; }
    #resultsArea { display: grid; grid-template-columns: repeat(auto-fill, minmax(175px, 1fr)); gap: 14px; margin-top: 16px; }
    .qr-card { background: #fff; border: 1px solid #dee2e6; border-radius: 8px; padding: 12px; text-align: center; box-shadow: 0 1px 4px rgba(0,0,0,0.05); }
    .qr-label { font-family: monospace; font-weight: 700; font-size: 14px; margin-bottom: 8px; word-break: break-all; color: #000; }
    .qr-box { display: flex; justify-content: center; }
    .hint { font-size: 13px; color: #555; margin: 4px 0; }
    .badge { display: inline-block; padding: 3px 8px; border-radius: 4px; font-size: 12px; font-weight: bold; background: #e9ecef; }
  </style>
</head>
<body>

<div class="card">
  <div class="row" style="justify-content: space-between;">
    <h3 style="border:none; margin:0;">High-Accuracy Batch Scanner & QR Generator</h3>
    <button class="warning" onclick="copyFullHTMLCode()">कोड कॉपी करें (Copy HTML)</button>
  </div>
</div>

<div class="card">
  <h3>1. इमेज अपलोड, ज़ूम, पैन और क्रॉप</h3>
  <input type="file" id="imageInput" accept="image/*">
  
  <div class="row">
    <button class="secondary" onclick="rotateImage(-90)">↺ 90° बाएँ</button>
    <button class="secondary" onclick="rotateImage(90)">↻ 90° दाएँ</button>
    <button class="secondary" onclick="adjustZoom(0.1)">ज़ूम इन (+)</button>
    <button class="secondary" onclick="adjustZoom(-0.1)">ज़ूम आउट (-)</button>
    <button class="secondary" onclick="resetTransform()">रीसेट व्यू</button>
    <button class="secondary" onclick="clearSelection()">क्रॉप रीसेट</button>
  </div>
  <p class="hint">इमेज पैन करने के लिए ड्रैग करें। सटीक क्रॉप के लिए हरा बॉक्स बनाएँ।</p>
  
  <div class="canvas-container">
    <div id="viewport">
      <canvas id="editorCanvas"></canvas>
    </div>
  </div>
</div>

<div class="card">
  <h3>2. OCR इंजन और बैच फिल्टर सेटिंग्स</h3>
  <div class="grid-2">
    <div>
      <label>OCR इंजन चुनें:</label>
      <select id="ocrEngine" onchange="toggleApiKeyBox()">
        <option value="tesseract">Tesseract.js (ऑफलाइन)</option>
        <option value="cloud_sim">Cloud Vision API (सिमुलेशन)</option>
      </select>
    </div>
    <div>
      <label>बैच नंबर पैटर्न:</label>
      <select id="batchType">
        <option value="both">दोनों (10-अक्षर और 4-अंक)</option>
        <option value="alpha10">केवल 10-अक्षर</option>
        <option value="num4">केवल 4-अंक</option>
      </select>
    </div>
  </div>

  <div id="apiKeyContainer" style="display:none; margin-top:10px;">
    <label>Google Cloud Vision API Key:</label>
    <input type="password" id="cloudApiKey" placeholder="API Key यहाँ डालें">
  </div>

  <div class="row" style="margin-top:12px;">
    <button onclick="runExtraction()">बैच स्कैन करें</button>
    <span id="status" class="badge">तैयार</span>
  </div>

  <label style="margin-top:12px; display:block;">3. बैच सूची:</label>
  <textarea id="batchList" rows="8" placeholder="यहाँ बैच नंबर्स दिखाई देंगे..."></textarea>
  
  <div class="row" style="margin-top:12px;">
    <button class="success" style="flex:2;" onclick="generateQRs()">सभी बैच के QR कोड बनाएँ</button>
    <button class="secondary" style="flex:1;" onclick="copyBatchList()">लिस्ट कॉपी करें</button>
  </div>
</div>

<div id="resultsArea"></div>

<script>
const canvas = document.getElementById('editorCanvas');
const ctx = canvas.getContext('2d');
const viewport = document.getElementById('viewport');
let baseImg = null;
let rotation = 0;
let scale = 1;
let panX = 0, panY = 0;
let isPanning = false;
let startX = 0, startY = 0;
let selection = null;
let isDrawing = false;
let drawStartX = 0, drawStartY = 0;

function toggleApiKeyBox() {
  const engine = document.getElementById('ocrEngine').value;
  document.getElementById('apiKeyContainer').style.display = (engine === 'cloud_sim') ? 'block' : 'none';
}

document.getElementById('imageInput').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const img = new Image();
  img.onload = () => {
    baseImg = img;
    resetTransform();
    selection = null;
    updateStatus("फोटो लोड हो गई।");
  };
  img.src = URL.createObjectURL(file);
});

function updateStatus(msg) {
  document.getElementById('status').innerText = msg;
}

function rotateImage(deg) {
  if (!baseImg) return;
  rotation = (rotation + deg + 360) % 360;
  resetTransform();
}

function resetTransform() {
  if (!baseImg) return;
  scale = 1;
  panX = 0;
  panY = 0;
  applyTransform();
}

function adjustZoom(delta) {
  if (!baseImg) return;
  scale = Math.max(0.5, scale + delta);
  applyTransform();
}

function clearSelection() {
  selection = null;
  renderCanvas();
}

viewport.addEventListener('mousedown', (e) => {
  if (!baseImg) return;
  if (e.shiftKey || e.button === 1) {
    isPanning = true;
    startX = e.clientX - panX;
    startY = e.clientY - panY;
  } else {
    isDrawing = true;
    const rect = canvas.getBoundingClientRect();
    drawStartX = (e.clientX - rect.left) / scale;
    drawStartY = (e.clientY - rect.top) / scale;
  }
});

window.addEventListener('mousemove', (e) => {
  if (isPanning) {
    panX = e.clientX - startX;
    panY = e.clientY - startY;
    applyTransform();
  } else if (isDrawing) {
    const rect = canvas.getBoundingClientRect();
    const currentX = (e.clientX - rect.left) / scale;
    const currentY = (e.clientY - rect.top) / scale;
    selection = {
      x: Math.min(drawStartX, currentX),
      y: Math.min(drawStartY, currentY),
      w: Math.abs(currentX - drawStartX),
      h: Math.abs(currentY - drawStartY)
    };
    renderCanvas();
  }
});

window.addEventListener('mouseup', () => {
  isPanning = false;
  isDrawing = false;
});

function applyTransform() {
  canvas.style.transform = `translate(${panX}px, ${panY}px) scale(${scale})`;
  renderCanvas();
}

function getRotatedCanvas() {
  const off = document.createElement('canvas');
  const octx = off.getContext('2d');
  if (rotation === 90 || rotation === 270) {
    off.width = baseImg.height;
    off.height = baseImg.width;
  } else {
    off.width = baseImg.width;
    off.height = baseImg.height;
  }
  octx.translate(off.width / 2, off.height / 2);
  octx.rotate(rotation * Math.PI / 180);
  octx.drawImage(baseImg, -baseImg.width / 2, -baseImg.height / 2);
  return off;
}

function renderCanvas() {
  if (!baseImg) return;
  const rotCanvas = getRotatedCanvas();
  canvas.width = rotCanvas.width;
  canvas.height = rotCanvas.height;
  ctx.drawImage(rotCanvas, 0, 0);

  if (selection && selection.w > 5 && selection.h > 5) {
    ctx.strokeStyle = '#00ff66';
    ctx.lineWidth = Math.max(2, canvas.width / 300);
    ctx.strokeRect(selection.x, selection.y, selection.w, selection.h);
  }
}

function filterStrictBatches(rawText, mode) {
  const lines = rawText.split(/\r?\n/);
  const results = [];
  for (const line of lines) {
    const tokens = line.trim().split(/\s+/);
    for (let tok of tokens) {
      tok = tok.toUpperCase().replace(/[^A-Z0-9]/g, '');
      if (!tok) continue;
      if (tok.length === 10 && /^[A-Z]{1,2}[A-Z0-9]{8,9}$/.test(tok)) {
        const prefixLen = /^[A-Z]{2}/.test(tok) ? 2 : 1;
        const prefix = tok.slice(0, prefixLen);
        const suffix = tok.slice(prefixLen).replace(/O/g, '0').replace(/I/g, '1').replace(/S/g, '5');
        tok = prefix + suffix;
      }
      const isAlpha10 = /^(?:[A-Z]\d{9}|[A-Z]{2}\d{8})$/.test(tok);
      const isNum4 = /^\d{4}$/.test(tok);
      if (mode === 'alpha10' && isAlpha10) results.push(tok);
      else if (mode === 'num4' && isNum4) results.push(tok);
      else if (mode === 'both' && (isAlpha10 || isNum4)) results.push(tok);
    }
  }
  return [...new Set(results)];
}

async function runExtraction() {
  if (!baseImg) { alert("कृपया पहले फोटो अपलोड करें।"); return; }
  const batchType = document.getElementById('batchType').value;
  updateStatus("स्कैनिंग जारी है...");

  const rotCanvas = getRotatedCanvas();
  let processCanvas = rotCanvas;

  if (selection && selection.w > 10 && selection.h > 10) {
    const cropCanvas = document.createElement('canvas');
    cropCanvas.width = selection.w;
    cropCanvas.height = selection.h;
    const cctx = cropCanvas.getContext('2d');
    cctx.drawImage(rotCanvas, selection.x, selection.y, selection.w, selection.h, 0, 0, selection.w, selection.h);
    processCanvas = cropCanvas;
  }

  try {
    const { data: { text } } = await Tesseract.recognize(processCanvas, 'eng', {
      tessedit_pageseg_mode: '6',
      tessedit_char_whitelist: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789\n '
    });

    const extracted = filterStrictBatches(text, batchType);
    const textarea = document.getElementById('batchList');
    textarea.value = extracted.join('\n');
    updateStatus(`पूर्ण: ${extracted.length} बैच मिले।`);
  } catch (err) {
    updateStatus("त्रुटि: " + err.message);
  }
}

function generateQRs() {
  const raw = document.getElementById('batchList').value;
  const resultsArea = document.getElementById('resultsArea');
  resultsArea.innerHTML = "";
  const batches = [...new Set(raw.split(/[\r\n,]+/).map(s => s.trim()).filter(Boolean))];
  if (batches.length === 0) {
    alert("कोई बैच नंबर नहीं है।");
    return;
  }
  batches.forEach((batch, index) => {
    const card = document.createElement('div');
    card.className = 'qr-card';
    card.innerHTML = `<div class="qr-label">${index + 1}. ${batch}</div><div class="qr-box"></div>`;
    resultsArea.appendChild(card);
    new QRCode(card.querySelector('.qr-box'), { text: batch, width: 140, height: 140, correctLevel: QRCode.CorrectLevel.H });
  });
  updateStatus(`${batches.length} QR कोड बने।`);
}

function copyFullHTMLCode() {
  const fullHtml = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
  navigator.clipboard.writeText(fullHtml).then(() => alert("पूरा HTML कोड कॉपी हो गया!"));
}
</script></body></html>
