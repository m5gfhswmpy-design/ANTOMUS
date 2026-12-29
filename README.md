const $ = s => document.querySelector(s);
const $$ = s => [...document.querySelectorAll(s)];
const pages = ["dashboard", "assistant", "memory", "status"];
function go(page) {
  pages.forEach(p => $("#" + p).classList.toggle("active-page", p === page));
  $$(".nav").forEach(n => n.classList.toggle("active", n.dataset.page === page));
  $("#page-title").textContent = ({dashboard:"Command Center",assistant:"AI Assistant",memory:"Memory Core",status:"System Status"})[page];
  if (page === "memory") loadMemories();
  if (page === "status") refreshStatus();
}
$$("[data-page]").forEach(b => b.addEventListener("click", () => go(b.dataset.page)));
$$("[data-goto]").forEach(b => b.addEventListener("click", () => go(b.dataset.goto)));
function tick(){ $("#clock").textContent = new Date().toLocaleTimeString(); }
tick(); setInterval(tick,1000);

async function api(url, options={}) {
  const response = await fetch(url, { headers:{"Content-Type":"application/json"}, ...options });
  const data = await response.json().catch(()=>({}));
  if (!response.ok) throw new Error(data.error || "Request failed");
  return data;
}
function addMessage(role, text) {
  const row = document.createElement("div"); row.className = "message " + role;
  const avatar = document.createElement("div"); avatar.className = "avatar"; avatar.textContent = role === "bot" ? "A" : "Y";
  const content = document.createElement("div"); const label = document.createElement("small"); label.textContent = role === "bot" ? "ANTOMUS" : "YOU";
  const p = document.createElement("p"); p.textContent = text;
  content.append(label,p); row.append(avatar,content); $("#chat-log").append(row); $("#chat-log").scrollTop = $("#chat-log").scrollHeight;
}
function speak(text) {
  if (!$("#speak-toggle").checked || !("speechSynthesis" in window)) return;
  speechSynthesis.cancel(); const u = new SpeechSynthesisUtterance(text);
  u.rate = 0.92; u.pitch = 0.82;
  const voices = speechSynthesis.getVoices();
  u.voice = voices.find(v => /david|mark|guy|male/i.test(v.name)) || voices.find(v => v.lang === "en-US") || null;
  speechSynthesis.speak(u);
}
$("#chat-form").addEventListener("submit", async e => {
  e.preventDefault();
  const input = $("#message"), message = input.value.trim(); if (!message) return;
  addMessage("user", message); input.value = "";
  const wait = document.createElement("div"); wait.className = "message bot"; wait.id = "thinking";
  wait.innerHTML = '<div class="avatar">A</div><div><small>ANTOMUS</small><p>Processing request...</p></div>'; $("#chat-log").append(wait);
  try {
    const data = await api("/api/chat",{method:"POST",body:JSON.stringify({message,research:$("#research").checked})});
    $("#thinking")?.remove(); addMessage("bot",data.answer); speak(data.answer); refreshStatus();
  } catch(err) { $("#thinking")?.remove(); addMessage("bot","System notice: " + err.message); }
});
$("#voice-btn").addEventListener("click", () => {
  const Recognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!Recognition) { $("#voice-note").textContent = "Speech recognition is not supported in this build. Type your message instead."; return; }
  const rec = new Recognition(); rec.lang = "en-US"; rec.interimResults = false;
  $("#voice-note").textContent = "Listening...";
  rec.onresult = e => { $("#message").value = e.results[0][0].transcript; $("#voice-note").textContent = "Voice captured. Press Send."; };
  rec.onerror = () => $("#voice-note").textContent = "Microphone unavailable or permission denied.";
  rec.onend = () => { if ($("#voice-note").textContent === "Listening...") $("#voice-note").textContent = "Ready."; };
  rec.start();
});
$("#clear-history").addEventListener("click", async () => {
  if (!confirm("Clear saved conversation history?")) return;
  await api("/api/history",{method:"DELETE"}); $("#chat-log").innerHTML = ""; addMessage("bot","Conversation history cleared. What would you like to do next?");
  refreshStatus();
});
async function loadMemories() {
  try {
    const memories = await api("/api/memory"); const list = $("#memory-list"); list.innerHTML = "";
    if (!memories.length) list.textContent = "No saved memories yet.";
    memories.forEach(m => {
      const item = document.createElement("div"); item.className = "memory-item";
      const span = document.createElement("span"); span.textContent = m.text;
      const del = document.createElement("button"); del.textContent = "DELETE"; del.addEventListener("click", async()=>{await api("/api/memory/"+m.id,{method:"DELETE"});loadMemories();refreshStatus();});
      item.append(span,del); list.append(item);
    });
  } catch(e) { $("#memory-list").textContent = e.message; }
}
$("#memory-form").addEventListener("submit", async e => {
  e.preventDefault(); const input=$("#memory-input");
  try { await api("/api/memory",{method:"POST",body:JSON.stringify({text:input.value})}); input.value=""; loadMemories(); refreshStatus(); }
  catch(err) { alert(err.message); }
});
async function refreshStatus() {
  try {
    const s = await api("/api/status");
    $("#side-status").textContent = s.configured ? "READY" : "SETUP KEY";
    $("#message-count").textContent = s.messages; $("#memory-count").textContent = s.memories;
    $("#diagnostics").innerHTML = "";
    [["Local server","ONLINE"],["API key",s.configured?"CONFIGURED":"NOT CONFIGURED"],["Conversation storage", "LOCAL"],["Memory storage", "LOCAL"],["Version",s.version]].forEach(([k,v])=>{
      const row=document.createElement("div");row.className="diag-row";const a=document.createElement("span");a.textContent=k;const b=document.createElement("b");b.textContent=v;row.append(a,b);$("#diagnostics").append(row);
    });
  } catch(e) { $("#side-status").textContent="OFFLINE"; $("#diagnostics").textContent=e.message; }
}
$("#refresh-status").addEventListener("click",refreshStatus);
refreshStatus();
