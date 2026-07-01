<template>
<div class="c">
  <main class="k">
    <header class="h">
      <h1>Storage Core Inspector</h1>
      <p class="s">Deep Engine Data Explorer</p>
    </header>

    <!-- Tap-Activated Multi-Engine Status Dashboard Grid -->
    <section class="d-g" role="tablist">
      <div 
        :class="['m-x', 'tab-btn', { active: selEngine === 'ls', error: !lsOk }]" 
        @click="switchEngine('ls')"
        role="tab"
        :aria-selected="selEngine === 'ls'"
      >
        <span class="l">localStorage</span>
        <span :class="['v', {ok: lsOk}]">{{ lsOk ? 'Active' : 'Error' }}</span>
      </div>
      
      <div 
        :class="['m-x', 'tab-btn', { active: selEngine === 'idb_cam', error: !idbOk }]" 
        @click="switchEngine('idb_cam')"
        role="tab"
        :aria-selected="selEngine === 'idb_cam'"
      >
        <span class="l">IndexedDB (Camera)</span>
        <span :class="['v', {ok: idbOk}]">{{ idbOk ? 'Active' : 'Error' }}</span>
      </div>

      <div 
        :class="['m-x', 'tab-btn', { active: selEngine === 'idb_aud', error: !idbOk }]" 
        @click="switchEngine('idb_aud')"
        role="tab"
        :aria-selected="selEngine === 'idb_aud'"
      >
        <span class="l">IndexedDB (Audio)</span>
        <span :class="['v', {ok: idbOk}]">{{ idbOk ? 'Active' : 'Error' }}</span>
      </div>

      <div 
        :class="['m-x', 'tab-btn', { active: selEngine === 'cache', error: !cacheOk }]" 
        @click="switchEngine('cache')"
        role="tab"
        :aria-selected="selEngine === 'cache'"
      >
        <span class="l">Cache API</span>
        <span :class="['v', {ok: cacheOk}]">{{ cacheOk ? 'Active' : 'Error' }}</span>
      </div>

      <div 
        :class="['m-x', 'tab-btn', { active: selEngine === 'opfs', error: !opfsOk }]" 
        @click="switchEngine('opfs')"
        role="tab"
        :aria-selected="selEngine === 'opfs'"
      >
        <span class="l">OPFS</span>
        <span :class="['v', {ok: opfsOk}]">{{ opfsOk ? 'Active' : 'Unsupported' }}</span>
      </div>
    </section>

    <!-- Operational System Message Toast Banner -->
    <div v-if="msg" class="msg-box">{{ msg }}</div>

    <!-- Real-time Key Registry Browser Stream -->
    <section class="registry-explorer">
      <h2>Discovered Entry Keys ({{ keysList.length }})</h2>
      <p v-if="!keysList.length" class="empty-txt">No data records found in this engine slot</p>
      <ul v-else class="key-list">
        <li v-for="k in keysList" :key="k" :class="['key-item', { active: activeKey === k }]" @click="readKey(k)">
          <span class="k-txt">{{ k }}</span>
          <button @click.stop="deleteKey(k)" class="mini-del-btn" aria-label="Purge item">Delete</button>
        </li>
      </ul>
    </section>

    <!-- Dual-Mode Inspector Preview Screen Board -->
    <section v-if="activeKey" class="inspector-panel">
      <div class="panel-h">
        <h3>Inspecting: <code>{{ activeKey }}</code></h3>
        <span class="format-badge">{{ isJson ? 'Parsed JSON View' : dataType }}</span>
      </div>

      <!-- JSON Interactive Representation Block View -->
      <div v-if="isJson" class="preview-box json-view">
        <pre><code>{{ parsedJson }}</code></pre>
      </div>

      <!-- Raw Media Base64 / ArrayBuffer Video Display Viewer Elements -->
      <div v-else-if="dataType === 'video'" class="preview-box">
        <video :src="mediaUrl" controls playsinline class="media-preview"></video>
      </div>

      <!-- Raw Media Image Snapshot Element Preview Layer -->
      <div v-else-if="dataType === 'image'" class="preview-box">
        <img :src="mediaUrl" class="media-preview" alt="Inspected engine visual reference marker asset"/>
      </div>

      <!-- Fallback Plain Text Descriptor String Stream Container Box -->
      <div v-else class="preview-box raw-text">
        <p>{{ rawStringOutput }}</p>
      </div>
    </section>
  </main>
</div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const msg = ref('Explorer initialized');
const selEngine = ref('ls');
const keysList = ref([]);
const activeKey = ref('');

const lsOk = ref(false);
const idbOk = ref(false);
const cacheOk = ref(false);
const opfsOk = ref(false);

const isJson = ref(false);
const parsedJson = ref({});
const dataType = ref('text');
const mediaUrl = ref('');
const rawStringOutput = ref('');

const CACHE_NAME = 'SANDBOX_CRUD_CACHE';

onMounted(() => {
  verifyEngines();
  scanEngine();
});

function verifyEngines() {
  lsOk.value = typeof localStorage !== 'undefined';
  try {
    if ('caches' in window) cacheOk.value = true;
    if (navigator.storage && navigator.storage.getDirectory) opfsOk.value = true;
    idbOk.value = true;
  } catch (e) {
    console.error('Engine verification issue', e);
  }
}

// Router trigger for top grid interactions
function switchEngine(engineKey) {
  selEngine.value = engineKey;
  scanEngine();
}

function scanEngine() {
  activeKey.value = '';
  clearPreview();
  keysList.value = [];
  
  if (selEngine.value === 'ls') scanLS();
  else if (selEngine.value === 'idb_cam') scanIDB('MEDIA_STORE_V5', 'media');
  else if (selEngine.value === 'idb_aud') scanIDB('A_DB', 'b');
  else if (selEngine.value === 'cache') scanCache();
  else if (selEngine.value === 'opfs') scanOPFS();
}

function clearPreview() {
  if (mediaUrl.value && mediaUrl.value.startsWith('blob:')) {
    URL.revokeObjectURL(mediaUrl.value);
  }
  mediaUrl.value = '';
  isJson.value = false;
  parsedJson.value = {};
  dataType.value = 'text';
  rawStringOutput.value = '';
}

function scanLS() {
  const list = [];
  for (let i = 0; i < localStorage.length; i++) {
    list.push(localStorage.key(i));
  }
  keysList.value = list;
  msg.value = `Loaded ${list.length} localStorage manifests`;
}

function scanIDB(dbName, storeName) {
  const req = indexedDB.open(dbName);
  req.onsuccess = (e) => {
    const db = e.target.result;
    if (!db.objectStoreNames.contains(storeName)) {
      msg.value = `Database active but storage layer '${storeName}' missing.`;
      db.close();
      return;
    }
    const tx = db.transaction(storeName, 'readonly');
    const store = tx.objectStore(storeName);
    const keysRequest = store.getAllKeys();
    
    keysRequest.onsuccess = () => {
      keysList.value = keysRequest.result.map(String);
      msg.value = `Loaded ${keysList.value.length} keys from ${dbName}`;
      db.close();
    };
  };
  req.onerror = () => { msg.value = `Database ${dbName} not generated yet`; };
}

async function scanCache() {
  if (!cacheOk.value) return;
  try {
    const c = await caches.open(CACHE_NAME);
    const keys = await c.keys();
    keysList.value = keys.map(request => request.url);
    msg.value = `Loaded ${keysList.value.length} assets from Cache Storage`;
  } catch (e) { msg.value = 'Failed to index Cache Storage'; }
}

async function scanOPFS() {
  if (!opfsOk.value) return;
  try {
    const root = await navigator.storage.getDirectory();
    const list = [];
    for await (const name of root.keys()) {
      list.push(name);
    }
    keysList.value = list;
    msg.value = `Loaded ${list.length} virtual descriptor references from OPFS`;
  } catch (e) { msg.value = 'OPFS tracking access blocked'; }
}

async function readKey(key) {
  clearPreview();
  activeKey.value = key;
  
  if (selEngine.value === 'ls') {
    processRawText(localStorage.getItem(key));
  } 
  else if (selEngine.value === 'idb_cam') {
    readIndexedDBItem('MEDIA_STORE_V5', 'media', key);
  } 
  else if (selEngine.value === 'idb_aud') {
    readIndexedDBItem('A_DB', 'b', key);
  } 
  else if (selEngine.value === 'cache') {
    try {
      const c = await caches.open(CACHE_NAME);
      const match = await c.match(key);
      if (match) processRawText(await match.text());
    } catch (e) { msg.value = 'Failed to load Cache payload stream'; }
  } 
  else if (selEngine.value === 'opfs') {
    try {
      const root = await navigator.storage.getDirectory();
      const handle = await root.getFileHandle(key);
      const file = await handle.getFile();
      processRawText(await file.text());
    } catch (e) { msg.value = 'Failed to extract OPFS file stream payload'; }
  }
}

function readIndexedDBItem(dbName, storeName, key) {
  const req = indexedDB.open(dbName);
  req.onsuccess = (e) => {
    const db = e.target.result;
    const lookupKey = isNaN(key) ? key : Number(key);
    const tx = db.transaction(storeName, 'readonly');
    
    tx.objectStore(storeName).get(lookupKey).onsuccess = (ev) => {
      const item = ev.target.result;
      if (!item) { msg.value = 'Record payload empty'; db.close(); return; }
      
      if (dbName === 'A_DB') {
        const b = new Blob([item], { type: 'audio/webm' });
        mediaUrl.value = URL.createObjectURL(b);
        dataType.value = 'video';
        msg.value = 'Rehydrated voice track stream playback ready';
      } 
      else if (dbName === 'MEDIA_STORE_V5') {
        if (item.type === 'vid') {
          const b = new Blob([item.data], { type: 'video/webm' });
          mediaUrl.value = URL.createObjectURL(b);
          dataType.value = 'video';
        } else {
          mediaUrl.value = item.data;
          dataType.value = 'image';
        }
        msg.value = 'Rehydrated camera capture asset preview ready';
      }
      db.close();
    };
  };
}

function processRawText(str) {
  if (!str) { rawStringOutput.value = '[Empty Value Payload String]'; return; }
  rawStringOutput.value = str;
  try {
    const parsed = JSON.parse(str);
    if (parsed && typeof parsed === 'object') {
      parsedJson.value = JSON.stringify(parsed, null, 2);
      isJson.value = true;
      msg.value = 'Parsed JSON configuration profile successfully';
    }
  } catch (e) {
    isJson.value = false;
    dataType.value = 'text';
    msg.value = 'Loaded flat text data string payload successfully';
  }
}

async function deleteKey(key) {
  if (selEngine.value === 'ls') {
    localStorage.removeItem(key);
  } 
  else if (selEngine.value === 'idb_cam') {
    await deleteIDBKey('MEDIA_STORE_V5', 'media', key);
  } 
  else if (selEngine.value === 'idb_aud') {
    await deleteIDBKey('A_DB', 'b', key);
  } 
  else if (selEngine.value === 'cache') {
    const c = await caches.open(CACHE_NAME);
    await c.delete(key);
  } 
  else if (selEngine.value === 'opfs') {
    const root = await navigator.storage.getDirectory();
    await root.removeEntry(key);
  }
  scanEngine();
}

function deleteIDBKey(dbName, storeName, key) {
  return new Promise((resolve) => {
    const req = indexedDB.open(dbName);
    req.onsuccess = (e) => {
      const db = e.target.result;
      const tx = db.transaction(storeName, 'readwrite');
      const lookupKey = isNaN(key) ? key : Number(key);
      tx.objectStore(storeName).delete(lookupKey);
      tx.oncomplete = () => { db.close(); resolve(); };
    };
  });
}
</script>

<style scoped>
:deep(*){box-sizing:border-box;margin:0;padding:0;}
.c{display:flex;justify-content:center;align-items:center;min-height:100vh;background:#0d0f12;color:#e2e8f0;font-family:system-ui;padding:16px;}
.k{width:100%;max-width:480px;background:#161920;border-radius:20px;padding:24px;box-shadow:0 12px 40px rgba(0,0,0,.5);display:flex;flex-direction:column;gap:16px;}
.h{text-align:center;}
.h h1{font-size:1.4rem;font-weight:600;color:#f8fafc;}
.s{font-size:.8rem;color:#64748b;margin-top:2px;}

/* Tab Selection Layout Updates */
.d-g{display:flex;flex-direction:column;gap:8px;}
.tab-btn{cursor:pointer;transition:all 0.2s ease;border:1px solid transparent;-webkit-tap-highlight-color:transparent;}
.tab-btn:hover{background:#232938;}
.tab-btn.active{background:#1e2330;border-color:#3b82f6;box-shadow:0 0 12px rgba(59,130,246,0.25);}
.tab-btn.error{border-color:#ef444430;}

.m-x{display:flex;justify-content:space-between;align-items:center;background:#1e2330;padding:12px 14px;border-radius:12px;font-size:.85rem;}
.l{color:#94a3b8;font-weight:500;}
.v{font-weight:600;color:#ef4444;}
.v.ok{color:#10b981;}

.msg-box{background:#3b82f61a;border:1px solid #3b82f633;color:#60a5fa;font-size:.85rem;padding:10px 14px;border-radius:10px;text-align:center;word-break:break-all;}
.registry-explorer h2{font-size:1rem;color:#94a3b8;margin-bottom:10px;font-weight:500;}
.empty-txt{text-align:center;color:#475569;font-size:.85rem;padding:24px 0;}

.key-list{list-style:none;max-height:180px;overflow-y:auto;background:#0d0f12;border-radius:10px;border:1px solid #2d3446;}
.key-item{display:flex;justify-content:space-between;align-items:center;padding:12px;border-bottom:1px solid #1e2330;cursor:pointer;transition:background 0.2s;}
.key-item:last-child{border-bottom:none;}
.key-item:hover{background:#161920;}
.key-item.active{background:#1e2330;border-left:4px solid #3b82f6;padding-left:10px;}
.k-txt{font-size:.85rem;font-family:monospace;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;flex:1;margin-right:12px;}

.mini-del-btn{background:none;border:1px solid #ef444440;color:#f87171;font-size:.75rem;padding:4px 8px;border-radius:4px;cursor:pointer;-webkit-tap-highlight-color:transparent;}
.mini-del-btn:hover{background:#ef44442a;}

.inspector-panel{border-top:1px solid #2d3446;padding-top:16px;display:flex;flex-direction:column;gap:12px;}
.panel-h{display:flex;justify-content:space-between;align-items:center;}
.panel-h h3{font-size:.9rem;color:#f1f5f9;font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:280px;}
.format-badge{background:#3b82f62a;color:#60a5fa;font-size:.7rem;font-weight:600;padding:2px 8px;border-radius:20px;text-transform:uppercase;}

.preview-box{background:#0d0f12;border:1px solid #2d3446;border-radius:10px;padding:12px;max-height:240px;overflow-y:auto;}
.json-view pre, .raw-text p{font-family:monospace;font-size:.8rem;color:#34d399;white-space:pre-wrap;word-break:break-all;}
.raw-text p{color:#cbd5e1;}
.media-preview{width:100%;max-height:200px;object-fit:contain;border-radius:6px;}
</style>
