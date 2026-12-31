<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Happy New Year — To Vanshika from Gorang</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-tap-highlight-color: transparent; }
    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #efeaf8;
      background-image:
        linear-gradient(rgba(168, 139, 235, 0.14) 1px, transparent 1px),
        linear-gradient(90deg, rgba(168, 139, 235, 0.14) 1px, transparent 1px);
      background-size: 28px 28px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #3f2b63;
      padding: 16px;
      overflow-x: hidden;
    }

    .scene {
      width: 100%;
      max-width: 420px;
      aspect-ratio: 4 / 5;
      perspective: 1800px;
      position: relative;
      margin-bottom: 18px;
    }

    .book {
      width: 100%;
      height: 100%;
      position: relative;
      transform-style: preserve-3d;
    }

    .page {
      position: absolute;
      inset: 0;
      border-radius: 16px;
      overflow: hidden;
      background: #fff;
      box-shadow: 0 14px 35px rgba(74, 46, 128, 0.18), 0 2px 6px rgba(0, 0, 0, 0.08);
      transform-origin: left center;
      transition: transform 0.85s cubic-bezier(0.645, 0.045, 0.355, 1), opacity 0.4s ease;
      backface-visibility: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 1px solid rgba(139, 108, 204, 0.25);
    }

    .page img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      pointer-events: none;
    }

    .page.flipped {
      transform: rotateY(-180deg);
      pointer-events: none;
    }

    .page-placeholder {
      text-align: center;
      padding: 24px;
      color: #6b4fa1;
    }
    .page-placeholder h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
    }
    .page-placeholder p {
      font-size: 0.9rem;
      opacity: 0.8;
    }

    .tap-zone {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 45%;
      z-index: 50;
      cursor: pointer;
    }
    .tap-left { left: 0; }
    .tap-right { right: 0; }

    .controls {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      width: 100%;
      max-width: 420px;
      margin-bottom: 12px;
    }

    button, .file-label {
      border: none;
      border-radius: 999px;
      padding: 10px 18px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.15s ease, background 0.2s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    button:active, .file-label:active { transform: scale(0.96); }
    button:disabled { opacity: 0.4; cursor: not-allowed; }

    .btn-nav {
      background: #ffffff;
      color: #4f357c;
      box-shadow: 0 4px 12px rgba(79, 53, 124, 0.12);
    }

    .page-indicator {
      font-size: 0.88rem;
      font-weight: 600;
      color: #5b3e8e;
      min-width: 68px;
      text-align: center;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      width: 100%;
      max-width: 420px;
    }

    .btn-primary {
      background: #8b68c7;
      color: #fff;
      box-shadow: 0 6px 16px rgba(139, 104, 199, 0.35);
    }

    .btn-whatsapp {
      background: #25D366;
      color: #fff;
      box-shadow: 0 6px 16px rgba(37, 211, 102, 0.28);
    }

    .btn-upload {
      background: #ffffff;
      color: #6b4fa1;
      border: 1.5px dashed #8b68c7;
    }

    #fileInput { display: none; }

    .hint {
      margin-top: 10px;
      font-size: 0.8rem;
      color: #6e5894;
      text-align: center;
    }
  </style>
</head>
<body>

  <div class="scene" id="scene">
    <div class="book" id="book">
      <div class="tap-zone tap-left" onclick="prevPage()" title="Previous Page"></div>
      <div class="tap-zone tap-right" onclick="nextPage()" title="Next Page"></div>
    </div>
  </div>

  <div class="controls">
    <button class="btn-nav" id="prevBtn" onclick="prevPage()">← Prev</button>
    <div class="page-indicator" id="indicator">1 / 5</div>
    <button class="btn-nav" id="nextBtn" onclick="nextPage()">Next →</button>
  </div>

  <div class="actions">
    <label for="fileInput" class="file-label btn-upload" id="uploadLabel">📁 Select 5 Photos</label>
    <input type="file" id="fileInput" accept="image/*" multiple />
    <button class="btn-primary" onclick="downloadSelf()">⬇️ Download Notebook</button>
    <button class="btn-whatsapp" onclick="shareNotebook()">📲 Share</button>
  </div>

  <p class="hint" id="hint">Tap right/left side or swipe to flip pages • Select 5 photos once, then Download Notebook to embed them inside.</p>

  <script>
    // Default image filenames in exact order
    const DEFAULT_FILES = [
      "1000156357.png",
      "1000156358.png",
      "1000156360.png",
      "1000156359.png",
      "1000156361.png"
    ];

    // Embedded base64 images (automatically populated when you click Download Notebook)
    let EMBEDDED_IMAGES = [];

    let currentPage = 0;
    let totalPages = 5;
    let pageElements = [];

    function renderBook(images) {
      const book = document.getElementById("book");
      // Remove existing pages only
      book.querySelectorAll(".page").forEach(el => el.remove());
      pageElements = [];
      totalPages = images.length || 5;
      currentPage = 0;

      for (let i = 0; i < totalPages; i++) {
        const page = document.createElement("div");
        page.className = "page";
        page.style.zIndex = totalPages - i;

        const imgSrc = images[i];
        if (imgSrc) {
          const img = document.createElement("img");
          img.src = imgSrc;
          img.alt = "Page " + (i + 1);
          img.onerror = function() {
            page.innerHTML = `<div class="page-placeholder"><h3>Page ${i + 1}</h3><p>Tap "Select 5 Photos" below to load your images into this notebook.</p></div>`;
          };
          page.appendChild(img);
        } else {
          page.innerHTML = `<div class="page-placeholder"><h3>Page ${i + 1}</h3><p>Tap "Select 5 Photos" below to load your images into this notebook.</p></div>`;
        }

        book.appendChild(page);
        pageElements.push(page);
      }
      updateUI();
    }

    function updateUI() {
      pageElements.forEach((el, idx) => {
        if (idx < currentPage) {
          el.classList.add("flipped");
          el.style.zIndex = idx + 1;
        } else {
          el.classList.remove("flipped");
          el.style.zIndex = totalPages - idx;
        }
      });

      const shown = Math.min(currentPage + 1, totalPages);
      document.getElementById("indicator").textContent = `${shown} / ${totalPages}`;
      document.getElementById("prevBtn").disabled = currentPage === 0;
      document.getElementById("nextBtn").disabled = currentPage >= totalPages - 1;
    }

    function nextPage() {
      if (currentPage < totalPages - 1) {
        currentPage++;
        updateUI();
      }
    }

    function prevPage() {
      if (currentPage > 0) {
        currentPage--;
        updateUI();
      }
    }

    // Keyboard navigation
    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight") nextPage();
      if (e.key === "ArrowLeft") prevPage();
    });

    // Touch swipe support
    let touchStartX = 0;
    const scene = document.getElementById("scene");
    scene.addEventListener("touchstart", (e) => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });
    scene.addEventListener("touchend", (e) => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (diff < -40) nextPage();
      if (diff > 40) prevPage();
    }, { passive: true });

    // Load multiple user-selected photos and convert to base64
    document.getElementById("fileInput").addEventListener("change", async (e) => {
      const files = Array.from(e.target.files);
      if (!files.length) return;

      // Try sorting to match the desired exact order if filenames match
      files.sort((a, b) => {
        const ia = DEFAULT_FILES.indexOf(a.name);
        const ib = DEFAULT_FILES.indexOf(b.name);
        if (ia !== -1 && ib !== -1) return ia - ib;
        return a.name.localeCompare(b.name);
      });

      const readAsDataURL = (file) => new Promise((resolve) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.readAsDataURL(file);
      });

      EMBEDDED_IMAGES = await Promise.all(files.map(readAsDataURL));
      renderBook(EMBEDDED_IMAGES);
      document.getElementById("hint").textContent = "✅ Photos loaded! Now tap 'Download Notebook' to save a single shareable HTML file.";
    });

    function buildSelfContainedHTML() {
      const clone = document.documentElement.cloneNode(true);
      const scripts = clone.querySelectorAll("script");
      const lastScript = scripts[scripts.length - 1];
      if (lastScript) {
        const serialized = JSON.stringify(EMBEDDED_IMAGES);
        lastScript.textContent = lastScript.textContent.replace(
          /let EMBEDDED_IMAGES = \[[\s\S]*?\];/,
          `let EMBEDDED_IMAGES = ${serialized};`
        );
      }
      return "<!DOCTYPE html>
" + clone.outerHTML;
    }

    function downloadSelf() {
      const html = buildSelfContainedHTML();
      const blob = new Blob([html], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "notebook.html";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    async function shareNotebook() {
      const html = buildSelfContainedHTML();
      const file = new File([html], "notebook.html", { type: "text/html" });
      if (navigator.canShare && navigator.canShare({ files: [file] })) {
        try {
          await navigator.share({
            title: "Happy New Year Notebook",
            text: "Open this in Chrome!",
            files: [file]
          });
          return;
        } catch (err) {}
      }
      downloadSelf();
      alert("File download ho gayi hai! Ab WhatsApp pe notebook.html ko share kar do.");
    }

    // Initialize
    if (EMBEDDED_IMAGES.length > 0) {
      renderBook(EMBEDDED_IMAGES);
    } else {
      renderBook(DEFAULT_FILES);
    }
  </script>
</body>
</html>
