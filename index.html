<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TG \u041a\u0418\u041d\u041e \u0421\u0423\u0412\u0410\u0413</title>
<style>
body{margin:0;background:#0b0b0f;color:#f3f4f6;font-family:sans-serif;padding:14px;padding-bottom:70px}
button,input,select{font-family:inherit;box-sizing:border-box}
button{padding:10px 14px;border-radius:8px;border:0;font-weight:700;cursor:pointer;margin:4px 4px 4px 0}
.g{background:#f5b700;color:#000}
.d{background:#222230;color:#fff;border:1px solid #353548}
.r{background:#7f1d1d;color:#fecaca}
.hide{display:none}
.box{background:#151520;border:1px solid #2b2b3d;border-radius:10px;padding:14px;margin-top:12px}
input,select{display:block;width:100%;padding:10px;margin:6px 0 12px;border-radius:8px;border:1px solid #38384d;background:#0c0c12;color:#fff}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;border-bottom:1px solid #252536;padding:8px 0}
.hint{font-size:12px;color:#a1a1aa;margin-top:-6px;margin-bottom:10px}
</style>
</head>
<body>

<div class="box" style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;margin-top:0">
  <strong id="brandTitle">TG KINO SUVAG</strong>
  <div>
    <span id="lblUser" style="color:#f5b700;margin-right:8px"></span>
    <button type="button" class="g" id="bLoginOpen"></button>
    <button type="button" class="d hide" id="bLogout"></button>
    <button type="button" class="g hide" id="bToAdmin"></button>
    <button type="button" class="d hide" id="bToHome"></button>
  </div>
</div>

<div class="box hide" id="boxAuth">
  <h3 id="tAuth" style="margin-top:0"></h3>
  <label id="lUser"></label>
  <input type="text" id="inUser">
  <label id="lPass"></label>
  <input type="password" id="inPass">
  <button type="button" class="g" id="bDoLogin"></button>
  <button type="button" class="g" id="bDoReg"></button>
  <button type="button" class="d" id="bCloseAuth"></button>
  <div id="msgAuth" style="color:#fca5a5;margin-top:8px"></div>
</div>

<div class="box" id="boxHome">
  <h3 id="tHome" style="margin-top:0"></h3>
  <div id="listHome"></div>
</div>

<div class="box hide" id="boxAdmin">
  <h3 id="tAdmin" style="margin-top:0;color:#f5b700"></h3>

  <label id="lUrl"></label>
  <input type="text" id="inUrl" placeholder="https://...">

  <button type="button" class="d" id="bDetect"></button>
  <span id="autoBadge" style="font-size:12px;color:#6ee7b7;margin-left:6px"></span>

  <label id="lTitle" style="margin-top:10px"></label>
  <input type="text" id="inTitle">
  <div id="hDetect" class="hint"></div>

  <button type="button" class="g" id="bAdd"></button>
  <div id="msgAdmin" style="color:#6ee7b7;margin-top:8px"></div>

  <h4 id="tList"></h4>
  <div id="listAdmin"></div>

  <hr style="border-color:#2b2b3d;margin:16px 0">

  <h4 id="tSub"></h4>
  <label id="lSubEmail"></label>
  <input type="email" id="inSubEmail" placeholder="user@example.com">
  <label id="lSubMonths"></label>
  <select id="selSubMonths">
    <option value="1">1</option>
    <option value="3">3</option>
    <option value="6">6</option>
    <option value="12">12</option>
  </select>
  <button type="button" class="g" id="bGrant"></button>
  <div id="msgSub" style="color:#6ee7b7;margin-top:6px"></div>
  <div id="listUsers" style="margin-top:8px"></div>

  <hr style="border-color:#2b2b3d;margin:16px 0">

  <h4 id="tFb"></h4>
  <label id="lFbUrl"></label>
  <input type="text" id="inFbUrl">
  <button type="button" class="g" id="bPushFb"></button>
  <button type="button" class="d" id="bPullFb"></button>
  <div id="msgFb" style="color:#6ee7b7;margin-top:8px"></div>
</div>

<div class="box hide" id="boxPlay">
  <div style="display:flex;justify-content:space-between;align-items:center">
    <strong id="playName"></strong>
    <button type="button" class="d" id="bClosePlay"></button>
  </div>
  <div id="playFrame" style="margin-top:10px"></div>
</div>

<script>
var AU = "Chuluut77";
var AP = "Megan0918$";
var DEF_FB = "https://tg-kino-suvag-default-rtdb.firebaseio.com/tgkino.json";
var sess = null;
var movs = [];
var usrs = {};
var fbUrl = DEF_FB;

function e(id){ return document.getElementById(id); }

var TXT = {
  brand: "TG \u041a\u0418\u041d\u041e \u0421\u0423\u0412\u0410\u0413",
  loginOpen: "\u041d\u044d\u0432\u0442\u0440\u044d\u0445",
  logout: "\u0413\u0430\u0440\u0430\u0445",
  toAdmin: "\u0410\u0434\u043c\u0438\u043d",
  toHome: "\u041d\u04af\u04af\u0440",
  authTitle: "\u041d\u044d\u0432\u0442\u0440\u044d\u0445 / \u0411\u04af\u0440\u0442\u0433\u04af\u04af\u043b\u044d\u0445",
  uLbl: "\u0410\u0434\u043c\u0438\u043d \u043d\u044d\u0440 \u044d\u0441\u0432\u044d\u043b \u0438\u043c\u044d\u0439\u043b",
  pLbl: "\u041d\u0443\u0443\u0446 \u04af\u0433",
  doLogin: "\u041d\u044d\u0432\u0442\u0440\u044d\u0445",
  doReg: "\u0411\u04af\u0440\u0442\u0433\u04af\u04af\u043b\u044d\u0445",
  closeBtn: "\u0425\u0430\u0430\u0445",
  homeTitle: "\u041a\u0438\u043d\u043e\u043d\u0443\u0443\u0434",
  emptyTxt: "\u041a\u0438\u043d\u043e \u0431\u0430\u0439\u0445\u0433\u04af\u0439 \u0431\u0430\u0439\u043d\u0430.",
  watchBtn: "\u04ae\u0437\u044d\u0445",
  delBtn: "\u0423\u0441\u0442\u0433\u0430\u0445",
  adminTitle: "\u0410\u0434\u043c\u0438\u043d \u0445\u044d\u0441\u044d\u0433",
  urlLbl: "\u0412\u0438\u0434\u0435\u043e / \u0425\u044f\u0442\u0430\u0434 \u043a\u0438\u043d\u043e\u043d\u044b \u0445\u043e\u043b\u0431\u043e\u043e\u0441 \u044d\u0441\u0432\u044d\u043b \u043d\u044d\u0440",
  detectBtn: "\u0425\u044f\u0442\u0430\u0434 / \u041a\u0438\u043d\u043e \u043d\u044d\u0440 \u0430\u0432\u0442\u043e \u0442\u0430\u043d\u0438\u0445",
  titleLbl: "\u041a\u0438\u043d\u043e\u043d\u044b \u043d\u044d\u0440",
  detectHint: "\u0425\u044f\u0442\u0430\u0434 \u0445\u0430\u043d\u0437, \u0430\u043d\u0433\u0438 (\u0436\u043d\u044c: EP01, \u7b2c1\u96c6), \u0445\u043e\u043b\u0431\u043e\u043e\u0441\u043e\u043e\u0440 \u043d\u044d\u0440 \u0430\u0432\u0442\u043e\u043c\u0430\u0442\u0430\u0430\u0440 \u0442\u0430\u043d\u0438\u043d\u0430.",
  addBtn: "+ \u041a\u0438\u043d\u043e \u043d\u044d\u043c\u044d\u0445",
  listTitle: "\u0411\u04af\u0440\u0442\u0433\u044d\u043b\u0442\u044d\u0439 \u043a\u0438\u043d\u043e\u043d\u0443\u0443\u0434",
  addedMsg: "\u041a\u0438\u043d\u043e \u043d\u044d\u043c\u0433\u0434\u043b\u044d\u044d.",
  needInput: "\u041d\u044d\u0440 \u0431\u043e\u043b\u043e\u043d \u0445\u043e\u043b\u0431\u043e\u043e\u0441 \u043e\u0440\u0443\u0443\u043b\u043d\u0430 \u0443\u0443.",
  authMissing: "\u041d\u044d\u0440 \u0431\u043e\u043b\u043e\u043d \u043d\u0443\u0443\u0446 \u04af\u0433 \u043e\u0440\u0443\u0443\u043b\u043d\u0430 \u0443\u0443.",
  badAdmPass: "\u0410\u0434\u043c\u0438\u043d \u043d\u0443\u0443\u0446 \u04af\u0433 \u0431\u0443\u0440\u0443\u0443.",
  existsUsr: "\u042d\u043d\u044d \u0431\u0430\u0439\u0433\u0443\u0443\u043b\u0430\u043b\u0442 \u0431\u04af\u0440\u0442\u0433\u044d\u043b\u0442\u044d\u0439 \u0431\u0430\u0439\u043d\u0430.",
  badLogin: "\u041d\u044d\u0440 \u044d\u0441\u0432\u044d\u043b \u043d\u0443\u0443\u0446 \u04af\u0433 \u0431\u0443\u0440\u0443\u0443.",
  cnDetected: "\u0425\u044f\u0442\u0430\u0434 \u043a\u0438\u043d\u043e \u0442\u0430\u043d\u0438\u0433\u0434\u043b\u0430\u0430",
  autoDetected: "\u041d\u044d\u0440 \u0430\u0432\u0442\u043e\u043c\u0430\u0442\u0430\u0430\u0440 \u0442\u0430\u043d\u0438\u0433\u0434\u043b\u0430\u0430",
  subTitle: "\u0425\u044d\u0440\u044d\u0433\u043b\u044d\u0433\u0447\u0434\u0438\u0434 \u0441\u0430\u0440\u044b\u043d \u044d\u0440\u0445 \u043e\u043b\u0433\u043e\u0445",
  subEmailLbl: "\u0425\u044d\u0440\u044d\u0433\u043b\u044d\u0433\u0447\u0438\u0439\u043d \u0438\u043c\u044d\u0439\u043b",
  subMonthsLbl: "\u0425\u0443\u0433\u0430\u0446\u0430\u0430 (\u0441\u0430\u0440)",
  grantBtn: "\u042d\u0440\u0445 \u043e\u043b\u0433\u043e\u0445",
  grantedMsg: "\u0421\u0430\u0440\u044b\u043d \u044d\u0440\u0445 \u043e\u043b\u0433\u043e\u0433\u0434\u043b\u043e\u043e.",
  badEmail: "\u0417\u04e9\u0432 \u0438\u043c\u044d\u0439\u043b \u0431\u0438\u0447\u043d\u044d \u0443\u0443.",
  fbTitle: "Firebase \u0441\u0438\u043d\u0445\u0440\u043e\u043d\u0447\u043b\u043e\u043b",
  fbUrlLbl: "Firebase Realtime DB URL",
  pushFbBtn: "Firebase-\u0434 \u0445\u0430\u0434\u0433\u0430\u043b\u0430\u0445",
  pullFbBtn: "Firebase-\u044d\u044d\u0441 \u0442\u0430\u0442\u0430\u0445",
  pushedFbMsg: "Firebase-\u0434 \u0445\u0430\u0434\u0433\u0430\u043b\u0430\u0433\u0434\u043b\u0430\u0430.",
  pulledFbMsg: "Firebase-\u044d\u044d\u0441 \u0442\u0430\u0442\u0430\u0433\u0434\u043b\u0430\u0430.",
  monthsSuffix: " \u0441\u0430\u0440"
};

function applyLabels(){
  e("brandTitle").innerText = TXT.brand;
  e("bLoginOpen").innerText = TXT.loginOpen;
  e("bLogout").innerText = TXT.logout;
  e("bToAdmin").innerText = TXT.toAdmin;
  e("bToHome").innerText = TXT.toHome;
  e("tAuth").innerText = TXT.authTitle;
  e("lUser").innerText = TXT.uLbl;
  e("lPass").innerText = TXT.pLbl;
  e("bDoLogin").innerText = TXT.doLogin;
  e("bDoReg").innerText = TXT.doReg;
  e("bCloseAuth").innerText = TXT.closeBtn;
  e("bClosePlay").innerText = TXT.closeBtn;
  e("tHome").innerText = TXT.homeTitle;
  e("tAdmin").innerText = TXT.adminTitle;
  e("lUrl").innerText = TXT.urlLbl;
  e("bDetect").innerText = TXT.detectBtn;
  e("lTitle").innerText = TXT.titleLbl;
  e("hDetect").innerText = TXT.detectHint;
  e("bAdd").innerText = TXT.addBtn;
  e("tList").innerText = TXT.listTitle;
  e("tSub").innerText = TXT.subTitle;
  e("lSubEmail").innerText = TXT.subEmailLbl;
  e("lSubMonths").innerText = TXT.subMonthsLbl;
  e("bGrant").innerText = TXT.grantBtn;
  e("tFb").innerText = TXT.fbTitle;
  e("lFbUrl").innerText = TXT.fbUrlLbl;
  e("bPushFb").innerText = TXT.pushFbBtn;
  e("bPullFb").innerText = TXT.pullFbBtn;
  var opts = e("selSubMonths").options;
  for(var i=0;i<opts.length;i++){
    opts[i].text = opts[i].value + TXT.monthsSuffix;
  }
}

function hasChinese(str){
  return /[\u4e00-\u9fff]/.test(String(str || ""));
}

function smartDetectTitle(raw){
  var s = String(raw || "").trim();
  if(!s) return { title: "", isCn: false };
  var isCn = hasChinese(s);
  if(/^https?:\/\//i.test(s)){
    try{
      var qMatch = s.match(/[?&](?:title|name|v|episode|ep)=([^&#]+)/i);
      var cleanUrl = decodeURIComponent(s.split("?")[0]);
      var seg = cleanUrl.split("/").pop() || "";
      if(qMatch && qMatch[1] && s.indexOf("youtube.com") === -1 && s.indexOf("youtu.be") === -1){
        seg = decodeURIComponent(qMatch[1]);
      }
      s = decodeURIComponent(seg);
    }catch(err){}
  }
  s = s.replace(/\.(mp4|m3u8|webm|mkv|avi|mov|flv|ts)$/i, "");
  s = s.replace(/[\._]+/g, " ");
  s = s.replace(/\b(1080p|720p|480p|4k|hd|fhd|web-dl|webrip|bluray|cam|hc|engsub|cn|ch|zh|sub)\b/gi, " ");
  var ep = "";
  var epNum = s.match(/(?:\bep|\be|\u7b2c)\s*0?(\d{1,3})\s*(?:\u96c6|\u8a71|\b)/i);
  if(epNum){
    var n = parseInt(epNum[1], 10);
    if(n > 0) ep = " (" + (n < 10 ? "0" + n : n) + "-r angi)";
    s = s.replace(epNum[0], " ");
  }
  s = s.replace(/\[[^\]]*\]/g, " ").replace(/\s{2,}/g, " ").trim();
  if(!s && hasChinese(raw)){
    var cnChars = raw.match(/[\u4e00-\u9fff\u3000-\u303f\uff00-\uffef]+/g);
    if(cnChars) s = cnChars.join(" ");
  }
  isCn = isCn || hasChinese(s);
  return { title: (s + ep).trim(), isCn: isCn };
}

function runAutoDetect(force){
  var rawUrl = (e("inUrl").value || "").trim();
  var rawTitle = (e("inTitle").value || "").trim();
  var src = rawUrl || rawTitle;
  if(!src) return;
  var res = smartDetectTitle(src);
  if(res.title && (force || !rawTitle)){
    e("inTitle").value = res.title;
  }
  e("autoBadge").innerText = res.isCn ? TXT.cnDetected : TXT.autoDetected;
}

function ld(){
  try{ sess = JSON.parse(localStorage.getItem("k_s") || "null"); }catch(x){ sess = null; }
  try{ movs = JSON.parse(localStorage.getItem("k_m") || "[]"); }catch(x){ movs = []; }
  try{ usrs = JSON.parse(localStorage.getItem("k_u") || "{}"); }catch(x){ usrs = {}; }
  try{ fbUrl = localStorage.getItem("k_fb") || DEF_FB; }catch(x){ fbUrl = DEF_FB; }
  if(!Array.isArray(movs)) movs = [];
  if(!usrs) usrs = {};
}

function sv(){
  try{ localStorage.setItem("k_s", JSON.stringify(sess)); }catch(x){}
  try{ localStorage.setItem("k_m", JSON.stringify(movs)); }catch(x){}
  try{ localStorage.setItem("k_u", JSON.stringify(usrs)); }catch(x){}
  try{ localStorage.setItem("k_fb", fbUrl); }catch(x){}
}

function isA(){ return !!(sess && sess.r === "a"); }

function topBar(){
  if(sess){
    var uObj = sess.r === "u" ? usrs[(sess.n || "").toLowerCase()] : null;
    var subTag = (uObj && uObj.months) ? (" [" + uObj.months + TXT.monthsSuffix + "]") : "";
    e("lblUser").innerText = sess.n + subTag;
    e("bLoginOpen").className = "g hide";
    e("bLogout").className = "d";
    e("bToAdmin").className = isA() ? "g" : "g hide";
  }else{
    e("lblUser").innerText = "";
    e("bLoginOpen").className = "g";
    e("bLogout").className = "d hide";
    e("bToAdmin").className = "g hide";
  }
}

function drawHome(){
  if(!movs.length){
    e("listHome").innerHTML = TXT.emptyTxt;
    return;
  }
  var h = "";
  for(var i=0;i<movs.length;i++){
    h += '<div class="row">';
    h += '<span>' + movs[i].t + '</span>';
    h += '<button type="button" class="g" onclick="openV(' + i + ')">' + TXT.watchBtn + '</button>';
    h += '</div>';
  }
  e("listHome").innerHTML = h;
}

function drawUsers(){
  var ks = Object.keys(usrs);
  if(!ks.length){ e("listUsers").innerHTML = ""; return; }
  var h = "";
  for(var i=0;i<ks.length;i++){
    var u = usrs[ks[i]];
    h += '<div class="row"><span>' + u.email + '</span><span>' + (u.months || 0) + TXT.monthsSuffix + '</span></div>';
  }
  e("listUsers").innerHTML = h;
}

function drawAdmin(){
  e("inFbUrl").value = fbUrl;
  drawUsers();
  if(!movs.length){
    e("listAdmin").innerHTML = TXT.emptyTxt;
    return;
  }
  var h = "";
  for(var i=0;i<movs.length;i++){
    h += '<div class="row">';
    h += '<span>' + movs[i].t + '</span>';
    h += '<button type="button" class="r" onclick="delV(' + i + ')">' + TXT.delBtn + '</button>';
    h += '</div>';
  }
  e("listAdmin").innerHTML = h;
}

function openV(idx){
  var m = movs[idx];
  if(!m) return;
  e("playName").innerText = m.t;
  e("boxPlay").className = "box";
  var u = m.u || "";
  var y = "";
  if(u.indexOf("youtu.be/") > -1) y = u.split("youtu.be/")[1].split("?")[0];
  else if(u.indexOf("v=") > -1) y = u.split("v=")[1].split("&")[0];
  if(y){
    e("playFrame").innerHTML = '<iframe src="https://www.youtube.com/embed/' + y + '?autoplay=1" style="width:100%;height:280px;border:0" allowfullscreen></iframe>';
  }else{
    e("playFrame").innerHTML = '<video src="' + u + '" controls autoplay style="width:100%;max-height:320px"></video>';
  }
}

function delV(idx){
  movs.splice(idx, 1);
  sv();
  drawAdmin();
  drawHome();
}

function goHome(){
  e("boxAdmin").className = "box hide";
  e("bToHome").className = "d hide";
  e("boxHome").className = "box";
  drawHome();
}

function goAdmin(){
  if(!isA()){
    e("boxAuth").className = "box";
    return;
  }
  e("boxHome").className = "box hide";
  e("boxAdmin").className = "box";
  e("bToHome").className = "d";
  drawAdmin();
}

function pushFb(){
  fbUrl = (e("inFbUrl").value || DEF_FB).trim();
  sv();
  e("msgFb").innerText = "...";
  fetch(fbUrl, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ movies: movs })
  }).then(function(r){
    if(!r.ok) throw new Error("HTTP " + r.status);
    e("msgFb").innerText = TXT.pushedFbMsg;
  }).catch(function(err){
    e("msgFb").innerText = err.message;
  });
}

function pullFb(silent){
  var u = (e("inFbUrl") && e("inFbUrl").value.trim()) || fbUrl || DEF_FB;
  var sep = u.indexOf("?") > -1 ? "&" : "?";
  fetch(u + sep + "t=" + Date.now(), { cache: "no-store" })
    .then(function(r){ if(!r.ok) throw new Error("HTTP " + r.status); return r.json(); })
    .then(function(d){
      if(d && Array.isArray(d.movies)){
        movs = d.movies;
        sv();
        drawHome();
        if(isA()) drawAdmin();
      }
      if(!silent) e("msgFb").innerText = TXT.pulledFbMsg;
    }).catch(function(err){
      if(!silent) e("msgFb").innerText = err.message;
    });
}

e("bLoginOpen").onclick = function(){ e("msgAuth").innerText = ""; e("boxAuth").className = "box"; };
e("bCloseAuth").onclick = function(){ e("boxAuth").className = "box hide"; };
e("bToAdmin").onclick = goAdmin;
e("bToHome").onclick = goHome;
e("bClosePlay").onclick = function(){ e("playFrame").innerHTML = ""; e("boxPlay").className = "box hide"; };

e("bLogout").onclick = function(){
  sess = null;
  sv();
  topBar();
  goHome();
};

function authAct(isReg){
  var u = (e("inUser").value || "").trim();
  var p = e("inPass").value || "";
  e("msgAuth").innerText = "";
  if(!u || !p){ e("msgAuth").innerText = TXT.authMissing; return; }
  if(u.toLowerCase() === AU.toLowerCase()){
    if(p !== AP){ e("msgAuth").innerText = TXT.badAdmPass; return; }
    sess = { r: "a", n: AU };
    sv();
    topBar();
    e("boxAuth").className = "box hide";
    goAdmin();
    return;
  }
  var k = u.toLowerCase();
  if(isReg){
    if(usrs[k]){ e("msgAuth").innerText = TXT.existsUsr; return; }
    usrs[k] = { email: u, p: p, months: 0 };
    sess = { r: "u", n: u };
    sv();
    topBar();
    e("boxAuth").className = "box hide";
    goHome();
  }else{
    if(!usrs[k] || usrs[k].p !== p){ e("msgAuth").innerText = TXT.badLogin; return; }
    sess = { r: "u", n: u };
    sv();
    topBar();
    e("boxAuth").className = "box hide";
    goHome();
  }
}

e("bDoLogin").onclick = function(){ authAct(false); };
e("bDoReg").onclick = function(){ authAct(true); };

e("bDetect").onclick = function(){ runAutoDetect(true); };
e("inUrl").oninput = function(){ runAutoDetect(false); };

e("bAdd").onclick = function(){
  runAutoDetect(false);
  var t = (e("inTitle").value || "").trim();
  var u = (e("inUrl").value || "").trim();
  if(!t || !u){ e("msgAdmin").innerText = TXT.needInput; return; }
  movs.unshift({ t: t, u: u });
  sv();
  e("inTitle").value = "";
  e("inUrl").value = "";
  e("autoBadge").innerText = "";
  e("msgAdmin").innerText = TXT.addedMsg;
  drawAdmin();
  drawHome();
};

e("bGrant").onclick = function(){
  var em = (e("inSubEmail").value || "").trim();
  var mo = Number(e("selSubMonths").value || 1);
  if(!em || em.indexOf("@") === -1){ e("msgSub").innerText = TXT.badEmail; return; }
  var k = em.toLowerCase();
  var oldP = (usrs[k] && usrs[k].p) || "123456";
  usrs[k] = { email: em, p: oldP, months: mo };
  sv();
  e("msgSub").innerText = TXT.grantedMsg;
  drawUsers();
  topBar();
};

e("bPushFb").onclick = pushFb;
e("bPullFb").onclick = function(){ pullFb(false); };

applyLabels();
ld();
topBar();
drawHome();
pullFb(true);
</script>

</body>
</html>
