<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CreatorStream — Video Platform</title>
  <style>
    :root {
      --accent: #3b82f6;
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-alt: #334155;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
      --danger: #ef4444;
      --success: #22c55e;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .brand { font-size: 1.3rem; font-weight: 700; display: flex; align-items: center; gap: 8px; }
    .actions { display: flex; gap: 10px; flex-wrap: wrap; }

    button {
      border: none;
      border-radius: 8px;
      padding: 9px 15px;
      font-weight: 600;
      cursor: pointer;
      font-size: 0.9rem;
      color: #fff;
      background: var(--accent);
    }
    button.secondary { background: var(--surface-alt); }
    button.danger { background: var(--danger); }

    .container { width: min(1200px, 94%); margin: 24px auto; }

    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 24px;
      display: none;
    }
    .panel.open { display: block; }

    .grid-form {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-top: 12px;
    }

    label { display: block; font-size: 0.85rem; color: var(--muted); margin-bottom: 5px; }
    input, select {
      width: 100%;
      padding: 9px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
    }

    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 20px;
    }

    .video-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 20px;
    }

    .video-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .video-card video {
      width: 100%;
      height: 200px;
      background: #000;
      object-fit: cover;
    }

    .video-info { padding: 14px; flex: 1; display: flex; flex-direction: column; gap: 8px; }
    .video-meta { font-size: 0.82rem; color: var(--muted); display: flex; justify-content: space-between; }
    .badge {
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 600;
      background: var(--surface-alt);
    }
    .badge.hidden { background: #7f1d1d; color: #fecaca; }

    .admin-controls {
      display: flex;
      gap: 8px;
      margin-top: 8px;
      padding-top: 10px;
      border-top: 1px solid var(--border);
    }
    .admin-controls button { padding: 6px 10px; font-size: 0.8rem; flex: 1; }
  </style>
</head>
<body>

  <header>
    <div class="brand">🎬 <span id="siteTitleDisplay">CreatorStream</span></div>
    <div class="actions">
      <button id="toggleUploadBtn" onclick="togglePanel('uploadPanel')">+ Upload Video</button>
      <button class="secondary" onclick="togglePanel('adminPanel')">⚙️ Admin Controls</button>
    </div>
  </header>

  <main class="container">
    <!-- UPLOAD PANEL -->
    <section class="panel" id="uploadPanel">
      <h2>Upload a Video</h2>
      <form id="uploadForm" class="grid-form">
        <div>
          <label for="vidTitle">Video Title</label>
          <input type="text" id="vidTitle" required placeholder="e.g., Mountain Travel Vlog" />
        </div>
        <div>
          <label for="vidCategory">Category</label>
          <select id="vidCategory">
            <option value="General">General</option>
            <option value="Tutorials">Tutorials</option>
            <option value="Vlogs">Vlogs</option>
            <option value="Music">Music</option>
            <option value="Gaming">Gaming</option>
          </select>
        </div>
        <div>
          <label for="vidFile">Select Video File (.mp4, .webm)</label>
          <input type="file" id="vidFile" accept="video/*" required />
        </div>
        <div style="display:flex; align-items:flex-end;">
          <button type="submit" style="width:100%;">Publish Video</button>
        </div>
      </form>
    </section>

    <!-- ADMIN CONTROL PANEL -->
    <section class="panel" id="adminPanel">
      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
        <h2>Admin Control Panel</h2>
        <span style="font-size:0.85rem; color:var(--muted);">Changes apply immediately</span>
      </div>
      <div class="grid-form">
        <div>
          <label for="cfgTitle">Website Name</label>
          <input type="text" id="cfgTitle" placeholder="Enter website name..." />
        </div>
        <div>
          <label for="cfgColor">Accent Color</label>
          <input type="color" id="cfgColor" style="height:40px; padding:3px;" />
        </div>
        <div>
          <label for="cfgAllowUploads">Visitor Uploads</label>
          <select id="cfgAllowUploads">
            <option value="true">Allowed</option>
            <option value="false">Disabled (Admin Only)</option>
          </select>
        </div>
        <div>
          <label for="cfgAdminMode">Show Hidden Videos &amp; Edit Buttons</label>
          <select id="cfgAdminMode">
            <option value="true">Admin View (Full Control)</option>
            <option value="false">Public View (Visitor Mode)</option>
          </select>
        </div>
      </div>
    </section>

    <!-- FILTER TOOLBAR -->
    <div class="toolbar">
      <input type="text" id="searchInput" placeholder="Search videos..." style="max-width:300px;" />
      <select id="categoryFilter" style="max-width:200px;">
        <option value="All">All Categories</option>
        <option value="General">General</option>
        <option value="Tutorials">Tutorials</option>
        <option value="Vlogs">Vlogs</option>
        <option value="Music">Music</option>
        <option value="Gaming">Gaming</option>
      </select>
    </div>

    <!-- VIDEO GALLERY -->
    <section class="video-grid" id="videoGrid"></section>
  </main>

  <script>
    /* ================= CONFIG & STATE ================= */
    const DEFAULT_SETTINGS = {
      title: "CreatorStream",
      accent: "#3b82f6",
      allowUploads: true,
      adminMode: true
    };

    let settings = loadSettings();
    let db;
    let activeUrls = [];

    function loadSettings() {
      try {
        return { ...DEFAULT_SETTINGS, ...JSON.parse(localStorage.getItem("cs_settings") || "{}") };
      } catch {
        return { ...DEFAULT_SETTINGS };
      }
    }

    function saveSettings() {
      try { localStorage.setItem("cs_settings", JSON.stringify(settings)); } catch {}
    }

    function escapeHTML(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    // Sync inputs only on initial load so typing never gets interrupted
    function syncAdminInputs() {
      document.getElementById("cfgTitle").value = settings.title;
      document.getElementById("cfgColor").value = settings.accent;
      document.getElementById("cfgAllowUploads").value = String(settings.allowUploads);
      document.getElementById("cfgAdminMode").value = String(settings.adminMode);
    }

    function applySettings() {
      const displayTitle = (settings.title || "").trim() || "CreatorStream";
      document.documentElement.style.setProperty("--accent", settings.accent);
      document.getElementById("siteTitleDisplay").textContent = displayTitle;
      document.title = displayTitle + " — Video Platform";

      const uploadBtn = document.getElementById("toggleUploadBtn");
      uploadBtn.style.display = (settings.allowUploads || settings.adminMode) ? "inline-block" : "none";
    }

    function togglePanel(id) {
      document.getElementById(id).classList.toggle("open");
    }

    /* ================= INDEXEDDB STORAGE FOR VIDEOS ================= */
    function initDB() {
      const req = indexedDB.open("CreatorStreamDB", 1);
      req.onupgradeneeded = (e) => {
        const database = e.target.result;
        if (!database.objectStoreNames.contains("videos")) {
          database.createObjectStore("videos", { keyPath: "id", autoIncrement: true });
        }
      };
      req.onsuccess = (e) => {
        db = e.target.result;
        renderVideos();
      };
    }

    function addVideoRecord(record) {
      const tx = db.transaction("videos", "readwrite");
      tx.objectStore("videos").add(record);
      tx.oncomplete = () => renderVideos();
    }

    function updateVideoRecord(id, changes) {
      const tx = db.transaction("videos", "readwrite");
      const store = tx.objectStore("videos");
      store.get(id).onsuccess = (e) => {
        const data = e.target.result;
        if (!data) return;
        store.put({ ...data, ...changes });
      };
      tx.oncomplete = () => renderVideos();
    }

    function deleteVideoRecord(id) {
      if (!confirm("Delete this video permanently?")) return;
      const tx = db.transaction("videos", "readwrite");
      tx.objectStore("videos").delete(id);
      tx.oncomplete = () => renderVideos();
    }

    function renderVideos() {
      if (!db) return;
      activeUrls.forEach(url => URL.revokeObjectURL(url));
      activeUrls = [];

      const search = document.getElementById("searchInput").value.trim().toLowerCase();
      const catFilter = document.getElementById("categoryFilter").value;
      const grid = document.getElementById("videoGrid");

      const tx = db.transaction("videos", "readonly");
      tx.objectStore("videos").getAll().onsuccess = (e) => {
        const allVideos = e.target.result.reverse();
        const filtered = allVideos.filter(v => {
          if (!settings.adminMode && v.hidden) return false;
          if (catFilter !== "All" && v.category !== catFilter) return false;
          if (search && !v.title.toLowerCase().includes(search)) return false;
          return true;
        });

        if (!filtered.length) {
          grid.innerHTML = `<p style="color:var(--muted);">No videos yet. Click "+ Upload Video" to add your first video.</p>`;
          return;
        }

        grid.innerHTML = filtered.map(v => {
          const url = URL.createObjectURL(v.blob);
          activeUrls.push(url);
          return `
            <article class="video-card">
              <video controls preload="metadata" src="${url}"></video>
              <div class="video-info">
                <div style="display:flex; justify-content:space-between; align-items:start; gap:8px;">
                  <strong>${escapeHTML(v.title)}</strong>
                  ${v.hidden ? `<span class="badge hidden">Hidden</span>` : `<span class="badge">${escapeHTML(v.category)}</span>`}
                </div>
                <div class="video-meta">
                  <span>${new Date(v.createdAt).toLocaleDateString()}</span>
                </div>
                ${settings.adminMode ? `
                  <div class="admin-controls">
                    <button class="secondary" onclick="renameVideo(${v.id})">Rename</button>
                    <button class="secondary" onclick="toggleHideVideo(${v.id}, ${!v.hidden})">${v.hidden ? "Publish" : "Hide"}</button>
                    <button class="danger" onclick="deleteVideoRecord(${v.id})">Delete</button>
                  </div>
                ` : ""}
              </div>
            </article>
          `;
        }).join("");
      };
    }

    function renameVideo(id) {
      const tx = db.transaction("videos", "readonly");
      tx.objectStore("videos").get(id).onsuccess = (e) => {
        const record = e.target.result;
        if (!record) return;
        const next = prompt("Enter new video title:", record.title);
        if (next && next.trim()) updateVideoRecord(id, { title: next.trim() });
      };
    }

    function toggleHideVideo(id, hidden) {
      updateVideoRecord(id, { hidden });
    }

    /* ================= EVENT LISTENERS ================= */
    document.getElementById("uploadForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const title = document.getElementById("vidTitle").value.trim();
      const category = document.getElementById("vidCategory").value;
      const file = document.getElementById("vidFile").files[0];
      if (!file) return;

      addVideoRecord({
        title,
        category,
        blob: file,
        hidden: false,
        createdAt: Date.now()
      });

      e.target.reset();
      document.getElementById("uploadPanel").classList.remove("open");
    });

    const titleInput = document.getElementById("cfgTitle");
    titleInput.addEventListener("input", (e) => {
      settings.title = e.target.value;
      saveSettings();
      applySettings();
    });

    // Only fall back to default if the user leaves it blank after clicking away
    titleInput.addEventListener("blur", (e) => {
      if (!e.target.value.trim()) {
        settings.title = "CreatorStream";
        e.target.value = settings.title;
        saveSettings();
        applySettings();
      }
    });

    document.getElementById("cfgColor").addEventListener("input", (e) => {
      settings.accent = e.target.value;
      saveSettings();
      applySettings();
    });

    document.getElementById("cfgAllowUploads").addEventListener("change", (e) => {
      settings.allowUploads = e.target.value === "true";
      saveSettings();
      applySettings();
    });

    document.getElementById("cfgAdminMode").addEventListener("change", (e) => {
      settings.adminMode = e.target.value === "true";
      saveSettings();
      applySettings();
      renderVideos();
    });

    document.getElementById("searchInput").addEventListener("input", renderVideos);
    document.getElementById("categoryFilter").addEventListener("change", renderVideos);

    syncAdminInputs();
    applySettings();
    initDB();
  </script>
</body>
</html>

<!--
**deadline077/Deadline077** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
