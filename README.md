# cse136-library 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>CSE136 Knowledge Vault</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Rajdhani:wght@300;400;500;600;700&family=Share+Tech+Mono&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #030409;
    --bg2: #070b14;
    --surface: rgba(10,20,50,0.6);
    --surface2: rgba(15,30,70,0.4);
    --neon: #00d4ff;
    --neon2: #7b2fff;
    --neon3: #00ff9d;
    --accent: #ff3cac;
    --text: #e0eaff;
    --text2: #7090c0;
    --border: rgba(0,212,255,0.2);
    --glow: 0 0 20px rgba(0,212,255,0.4);
    --glow2: 0 0 30px rgba(123,47,255,0.5);
    --red: #ff4560;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html,body{width:100%;min-height:100vh;overflow-x:hidden;}
  body{background:var(--bg);color:var(--text);font-family:'Rajdhani',sans-serif;font-size:16px;}

  /* ===== CANVAS BG ===== */
  #particles{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;pointer-events:none;}

  /* ===== SCROLLBAR ===== */
  ::-webkit-scrollbar{width:6px;}
  ::-webkit-scrollbar-track{background:var(--bg2);}
  ::-webkit-scrollbar-thumb{background:var(--neon2);border-radius:3px;}

  /* ===== MAIN WRAPPER ===== */
  #app{position:relative;z-index:1;min-height:100vh;}

  /* ===== SPLASH / LANDING ===== */
  #splash{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100vh;padding:20px;text-align:center;}
  .logo-ring{position:relative;width:140px;height:140px;margin:0 auto 24px;}
  .logo-ring svg{width:100%;height:100%;animation:spinRing 8s linear infinite;}
  .logo-icon{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-size:48px;}
  .vault-title{font-family:'Orbitron',monospace;font-size:clamp(24px,5vw,52px);font-weight:900;line-height:1.1;letter-spacing:2px;background:linear-gradient(135deg,var(--neon),var(--neon2),var(--neon3));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
  .vault-subtitle{font-size:16px;color:var(--text2);letter-spacing:4px;text-transform:uppercase;margin:8px 0 40px;font-family:'Share Tech Mono',monospace;}
  .entry-btns{display:flex;gap:16px;flex-wrap:wrap;justify-content:center;}
  .btn-teacher{padding:14px 36px;background:linear-gradient(135deg,rgba(123,47,255,0.2),rgba(0,212,255,0.2));border:1px solid var(--neon);color:var(--neon);font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:2px;border-radius:4px;cursor:pointer;position:relative;overflow:hidden;transition:all 0.3s;}
  .btn-teacher::before{content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;background:linear-gradient(90deg,transparent,rgba(0,212,255,0.2),transparent);transition:left 0.4s;}
  .btn-teacher:hover::before{left:100%;}
  .btn-teacher:hover{box-shadow:var(--glow);transform:translateY(-2px);}
  .btn-student{padding:14px 36px;background:linear-gradient(135deg,rgba(0,255,157,0.15),rgba(0,212,255,0.1));border:1px solid var(--neon3);color:var(--neon3);font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:2px;border-radius:4px;cursor:pointer;position:relative;overflow:hidden;transition:all 0.3s;}
  .btn-student:hover{box-shadow:0 0 20px rgba(0,255,157,0.4);transform:translateY(-2px);}
  .scan-line{width:100%;max-width:500px;height:1px;background:linear-gradient(90deg,transparent,var(--neon),transparent);margin:48px auto;animation:scanMove 3s ease-in-out infinite;}
  .stats-row{display:flex;gap:32px;flex-wrap:wrap;justify-content:center;margin-top:8px;}
  .stat-item{text-align:center;}
  .stat-num{font-family:'Orbitron',monospace;font-size:28px;font-weight:700;color:var(--neon);text-shadow:var(--glow);}
  .stat-lbl{font-size:12px;color:var(--text2);letter-spacing:2px;text-transform:uppercase;}

  /* ===== LOGIN MODAL ===== */
  .modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.85);backdrop-filter:blur(8px);z-index:1000;display:flex;align-items:center;justify-content:center;animation:fadeIn 0.3s;}
  .login-box{background:rgba(7,11,20,0.95);border:1px solid var(--neon);border-radius:12px;padding:40px;width:min(420px,90vw);position:relative;box-shadow:var(--glow),inset 0 0 60px rgba(0,212,255,0.03);}
  .login-box::before{content:'';position:absolute;top:-1px;left:20%;right:20%;height:2px;background:linear-gradient(90deg,transparent,var(--neon),var(--neon2),transparent);border-radius:2px;}
  .login-title{font-family:'Orbitron',monospace;font-size:20px;font-weight:700;color:var(--neon);text-align:center;margin-bottom:6px;letter-spacing:2px;}
  .login-sub{font-size:12px;color:var(--text2);text-align:center;letter-spacing:3px;margin-bottom:32px;font-family:'Share Tech Mono',monospace;}
  .field-group{margin-bottom:20px;}
  .field-label{font-size:11px;letter-spacing:3px;color:var(--text2);text-transform:uppercase;margin-bottom:8px;display:block;}
  .field-input{width:100%;background:rgba(0,212,255,0.05);border:1px solid var(--border);color:var(--text);font-family:'Rajdhani',sans-serif;font-size:16px;padding:12px 16px;border-radius:4px;outline:none;transition:all 0.3s;}
  .field-input:focus{border-color:var(--neon);box-shadow:0 0 12px rgba(0,212,255,0.2);}
  .btn-login{width:100%;padding:14px;background:linear-gradient(135deg,var(--neon2),var(--neon));border:none;color:#fff;font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:3px;border-radius:4px;cursor:pointer;transition:all 0.3s;margin-top:8px;}
  .btn-login:hover{opacity:0.9;transform:translateY(-1px);box-shadow:0 4px 20px rgba(0,212,255,0.4);}
  .login-err{background:rgba(255,69,96,0.1);border:1px solid var(--red);color:var(--red);padding:10px 14px;border-radius:4px;font-size:13px;margin-top:12px;text-align:center;font-family:'Share Tech Mono',monospace;}
  .shake{animation:shakeX 0.5s;}
  .btn-close-modal{position:absolute;top:16px;right:16px;background:none;border:none;color:var(--text2);font-size:20px;cursor:pointer;transition:color 0.2s;}
  .btn-close-modal:hover{color:var(--accent);}

  /* ===== HEADER ===== */
  .header{position:sticky;top:0;z-index:100;background:rgba(3,4,9,0.9);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);padding:0 24px;}
  .header-inner{max-width:1400px;margin:0 auto;display:flex;align-items:center;gap:16px;height:64px;}
  .h-logo{font-family:'Orbitron',monospace;font-size:16px;font-weight:700;color:var(--neon);letter-spacing:1px;flex:1;}
  .h-logo span{color:var(--neon2);}
  .role-badge{padding:4px 14px;border-radius:20px;font-size:11px;font-weight:700;letter-spacing:2px;font-family:'Share Tech Mono',monospace;}
  .role-badge.teacher{background:rgba(123,47,255,0.2);border:1px solid var(--neon2);color:var(--neon2);}
  .role-badge.student{background:rgba(0,255,157,0.15);border:1px solid var(--neon3);color:var(--neon3);}
  .h-actions{display:flex;gap:10px;align-items:center;}
  .btn-icon{background:none;border:1px solid var(--border);color:var(--text2);padding:8px 12px;border-radius:4px;cursor:pointer;font-size:16px;transition:all 0.2s;}
  .btn-icon:hover{border-color:var(--neon);color:var(--neon);}
  .btn-logout{background:rgba(255,69,96,0.1);border:1px solid rgba(255,69,96,0.3);color:var(--red);padding:7px 16px;border-radius:4px;font-size:12px;font-weight:600;letter-spacing:1px;cursor:pointer;transition:all 0.2s;font-family:'Share Tech Mono',monospace;}
  .btn-logout:hover{background:rgba(255,69,96,0.2);}

  /* ===== NOTIFICATION TOAST ===== */
  .toast-container{position:fixed;top:80px;right:20px;z-index:9999;display:flex;flex-direction:column;gap:10px;}
  .toast{background:rgba(7,11,20,0.95);border:1px solid var(--neon3);color:var(--neon3);padding:12px 20px;border-radius:6px;font-size:13px;font-family:'Share Tech Mono',monospace;box-shadow:0 0 20px rgba(0,255,157,0.2);animation:toastIn 0.4s,toastOut 0.4s 3.6s forwards;max-width:300px;display:flex;align-items:center;gap:10px;}
  .toast.warn{border-color:var(--accent);color:var(--accent);box-shadow:0 0 20px rgba(255,60,172,0.2);}

  /* ===== DASHBOARD ===== */
  .dashboard{max-width:1400px;margin:0 auto;padding:32px 24px;}
  
  /* Stats */
  .stats-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;margin-bottom:32px;}
  .stat-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:20px 24px;position:relative;overflow:hidden;transition:all 0.3s;}
  .stat-card::after{content:'';position:absolute;bottom:0;left:0;width:100%;height:2px;background:linear-gradient(90deg,var(--neon),var(--neon2));}
  .stat-card:hover{transform:translateY(-3px);border-color:var(--neon);box-shadow:var(--glow);}
  .stat-card-val{font-family:'Orbitron',monospace;font-size:32px;font-weight:700;color:var(--neon);text-shadow:var(--glow);}
  .stat-card-lbl{font-size:12px;color:var(--text2);letter-spacing:2px;text-transform:uppercase;margin-top:4px;}
  .stat-card-ico{position:absolute;top:16px;right:20px;font-size:32px;opacity:0.15;}

  /* Search */
  .search-section{margin-bottom:32px;}
  .search-bar-wrap{position:relative;}
  .search-input{width:100%;background:rgba(0,212,255,0.04);border:1px solid var(--border);color:var(--text);font-family:'Rajdhani',sans-serif;font-size:18px;padding:16px 56px 16px 20px;border-radius:8px;outline:none;transition:all 0.3s;}
  .search-input:focus{border-color:var(--neon);box-shadow:var(--glow);}
  .search-ico{position:absolute;right:18px;top:50%;transform:translateY(-50%);font-size:22px;color:var(--text2);pointer-events:none;}
  .filter-row{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px;}
  .filter-btn{padding:6px 16px;background:var(--surface2);border:1px solid var(--border);color:var(--text2);font-size:12px;letter-spacing:1px;border-radius:20px;cursor:pointer;transition:all 0.2s;font-family:'Share Tech Mono',monospace;}
  .filter-btn.active,.filter-btn:hover{background:rgba(0,212,255,0.12);border-color:var(--neon);color:var(--neon);}

  /* Section headers */
  .section-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;}
  .section-title{font-family:'Orbitron',monospace;font-size:16px;font-weight:700;letter-spacing:2px;color:var(--text);display:flex;align-items:center;gap:10px;}
  .section-title span{color:var(--neon);}
  .title-line{flex:1;height:1px;background:linear-gradient(90deg,var(--neon),transparent);margin-left:16px;opacity:0.4;}

  /* File Grid */
  .files-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:20px;margin-bottom:40px;}
  .file-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:20px;position:relative;overflow:hidden;transition:all 0.35s;cursor:pointer;animation:cardIn 0.4s both;}
  .file-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--neon2),var(--neon));opacity:0;transition:opacity 0.3s;}
  .file-card:hover{transform:translateY(-4px);border-color:rgba(0,212,255,0.5);box-shadow:0 8px 32px rgba(0,212,255,0.12);}
  .file-card:hover::before{opacity:1;}
  .file-type-badge{display:inline-flex;align-items:center;gap:6px;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:700;letter-spacing:1px;margin-bottom:12px;font-family:'Share Tech Mono',monospace;}
  .ft-pdf{background:rgba(255,69,96,0.15);border:1px solid rgba(255,69,96,0.3);color:#ff4560;}
  .ft-doc{background:rgba(0,212,255,0.12);border:1px solid rgba(0,212,255,0.25);color:var(--neon);}
  .ft-ppt{background:rgba(255,165,0,0.12);border:1px solid rgba(255,165,0,0.25);color:#ffaa00;}
  .ft-img{background:rgba(0,255,157,0.12);border:1px solid rgba(0,255,157,0.25);color:var(--neon3);}
  .ft-other{background:rgba(123,47,255,0.12);border:1px solid rgba(123,47,255,0.25);color:var(--neon2);}
  .file-title{font-family:'Orbitron',monospace;font-size:14px;font-weight:600;margin-bottom:8px;line-height:1.4;color:var(--text);}
  .file-desc{font-size:13px;color:var(--text2);margin-bottom:16px;line-height:1.5;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;}
  .file-meta{display:flex;align-items:center;justify-content:space-between;padding-top:12px;border-top:1px solid var(--border);}
  .file-subject{font-size:11px;padding:3px 10px;background:rgba(123,47,255,0.15);border:1px solid rgba(123,47,255,0.3);color:var(--neon2);border-radius:10px;font-family:'Share Tech Mono',monospace;}
  .file-views{font-size:12px;color:var(--text2);font-family:'Share Tech Mono',monospace;}
  .file-actions{display:flex;gap:8px;margin-top:14px;}
  .btn-view{flex:1;padding:8px;background:rgba(0,212,255,0.1);border:1px solid rgba(0,212,255,0.3);color:var(--neon);font-size:12px;letter-spacing:1px;border-radius:4px;cursor:pointer;transition:all 0.2s;font-family:'Share Tech Mono',monospace;}
  .btn-view:hover{background:rgba(0,212,255,0.2);}
  .btn-del{padding:8px 12px;background:rgba(255,69,96,0.1);border:1px solid rgba(255,69,96,0.3);color:var(--red);font-size:14px;border-radius:4px;cursor:pointer;transition:all 0.2s;}
  .btn-del:hover{background:rgba(255,69,96,0.2);}
  .trending-badge{position:absolute;top:12px;right:12px;background:linear-gradient(135deg,rgba(255,60,172,0.3),rgba(123,47,255,0.3));border:1px solid rgba(255,60,172,0.4);color:var(--accent);font-size:10px;padding:2px 8px;border-radius:10px;font-family:'Share Tech Mono',monospace;letter-spacing:1px;}

  /* Upload Panel */
  .upload-panel{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:28px;margin-bottom:32px;}
  .upload-title{font-family:'Orbitron',monospace;font-size:15px;font-weight:700;color:var(--neon2);letter-spacing:2px;margin-bottom:20px;display:flex;align-items:center;gap:10px;}
  .drop-zone{border:2px dashed rgba(0,212,255,0.3);border-radius:8px;padding:36px;text-align:center;margin-bottom:20px;transition:all 0.3s;cursor:pointer;background:rgba(0,212,255,0.02);}
  .drop-zone:hover,.drop-zone.drag-over{border-color:var(--neon);background:rgba(0,212,255,0.07);box-shadow:var(--glow);}
  .drop-icon{font-size:40px;margin-bottom:10px;display:block;}
  .drop-text{font-size:14px;color:var(--text2);}
  .drop-text strong{color:var(--neon);}
  .upload-form{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
  @media(max-width:600px){.upload-form{grid-template-columns:1fr;}}
  .form-field{display:flex;flex-direction:column;gap:6px;}
  .form-field.full{grid-column:1/-1;}
  .form-label{font-size:11px;color:var(--text2);letter-spacing:2px;text-transform:uppercase;}
  .form-input,.form-select,.form-textarea{background:rgba(0,212,255,0.04);border:1px solid var(--border);color:var(--text);font-family:'Rajdhani',sans-serif;font-size:15px;padding:10px 14px;border-radius:4px;outline:none;transition:all 0.3s;}
  .form-input:focus,.form-select:focus,.form-textarea:focus{border-color:var(--neon);box-shadow:0 0 10px rgba(0,212,255,0.15);}
  .form-select option{background:var(--bg2);}
  .form-textarea{resize:vertical;min-height:80px;}
  .btn-upload{padding:12px 32px;background:linear-gradient(135deg,var(--neon2),var(--neon));border:none;color:#fff;font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:2px;border-radius:4px;cursor:pointer;transition:all 0.3s;margin-top:8px;}
  .btn-upload:hover{opacity:0.9;transform:translateY(-1px);box-shadow:0 4px 20px rgba(0,212,255,0.3);}

  /* Doc Viewer */
  .doc-modal{position:fixed;inset:0;background:rgba(0,0,0,0.95);z-index:2000;display:flex;flex-direction:column;animation:fadeIn 0.3s;}
  .doc-modal-header{background:rgba(7,11,20,0.98);border-bottom:1px solid var(--border);padding:16px 24px;display:flex;align-items:center;gap:16px;}
  .doc-modal-title{font-family:'Orbitron',monospace;font-size:16px;color:var(--neon);flex:1;letter-spacing:1px;}
  .doc-modal-body{flex:1;display:flex;align-items:center;justify-content:center;padding:40px;}
  .doc-display{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:40px;max-width:700px;width:100%;text-align:center;box-shadow:var(--glow2);}
  .doc-file-icon{font-size:80px;margin-bottom:20px;display:block;}
  .doc-display h2{font-family:'Orbitron',monospace;font-size:20px;color:var(--neon);margin-bottom:12px;}
  .doc-display p{color:var(--text2);line-height:1.7;margin-bottom:24px;}
  .btn-dwnld{padding:12px 28px;background:rgba(0,255,157,0.15);border:1px solid var(--neon3);color:var(--neon3);font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:2px;border-radius:4px;cursor:pointer;transition:all 0.3s;}
  .btn-dwnld:hover{background:rgba(0,255,157,0.25);box-shadow:0 0 20px rgba(0,255,157,0.3);}

  /* Trending section */
  .trending-strip{display:flex;gap:12px;overflow-x:auto;padding-bottom:8px;scrollbar-width:none;}
  .trending-strip::-webkit-scrollbar{display:none;}
  .trend-pill{display:flex;align-items:center;gap:8px;padding:10px 18px;background:var(--surface);border:1px solid var(--border);border-radius:40px;white-space:nowrap;cursor:pointer;transition:all 0.2s;flex-shrink:0;}
  .trend-pill:hover{border-color:var(--accent);color:var(--accent);box-shadow:0 0 16px rgba(255,60,172,0.2);}
  .trend-rank{font-family:'Orbitron',monospace;font-size:11px;color:var(--accent);font-weight:700;}
  .trend-name{font-size:13px;color:var(--text);}

  /* Empty state */
  .empty-state{text-align:center;padding:60px 20px;color:var(--text2);}
  .empty-icon{font-size:60px;margin-bottom:16px;opacity:0.3;}
  .empty-text{font-size:14px;letter-spacing:2px;text-transform:uppercase;font-family:'Share Tech Mono',monospace;}

  /* ===== ANIMATIONS ===== */
  @keyframes spinRing{from{transform:rotate(0deg);}to{transform:rotate(360deg);}}
  @keyframes scanMove{0%,100%{opacity:0.3;}50%{opacity:1;}}
  @keyframes fadeIn{from{opacity:0;}to{opacity:1;}}
  @keyframes shakeX{0%,100%{transform:translateX(0);}20%{transform:translateX(-10px);}40%{transform:translateX(10px);}60%{transform:translateX(-8px);}80%{transform:translateX(8px);}}
  @keyframes toastIn{from{transform:translateX(120%);opacity:0;}to{transform:translateX(0);opacity:1;}}
  @keyframes toastOut{to{transform:translateX(120%);opacity:0;}}
  @keyframes cardIn{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
  @keyframes pulse{0%,100%{opacity:1;}50%{opacity:0.5;}}

  .hidden{display:none!important;}
  .loading-dot{display:inline-block;width:8px;height:8px;background:var(--neon);border-radius:50%;animation:pulse 1s infinite;}

  /* Night mode */
  body.light-mode{
    --bg:#f0f4ff;--bg2:#e8eeff;--surface:rgba(255,255,255,0.8);--surface2:rgba(230,235,255,0.6);
    --text:#1a1f40;--text2:#6070a0;--border:rgba(100,130,255,0.3);
    background:var(--bg);
  }
</style>
</head>
<body>
<canvas id="particles"></canvas>
<div id="app">
  <!-- TOAST CONTAINER -->
  <div class="toast-container" id="toastContainer"></div>

  <!-- SPLASH -->
  <div id="splash">
    <div class="logo-ring">
      <svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="70" cy="70" r="65" stroke="url(#g1)" stroke-width="1.5" stroke-dasharray="8 4"/>
        <circle cx="70" cy="70" r="52" stroke="url(#g2)" stroke-width="0.5" stroke-dasharray="3 6"/>
        <defs>
          <linearGradient id="g1" x1="0" y1="0" x2="140" y2="140" gradientUnits="userSpaceOnUse">
            <stop stop-color="#00d4ff"/><stop offset="1" stop-color="#7b2fff"/>
          </linearGradient>
          <linearGradient id="g2" x1="140" y1="0" x2="0" y2="140" gradientUnits="userSpaceOnUse">
            <stop stop-color="#00ff9d"/><stop offset="1" stop-color="#00d4ff"/>
          </linearGradient>
        </defs>
      </svg>
      <div class="logo-icon">🔐</div>
    </div>
    <div class="vault-title">CSE136<br>Knowledge Vault</div>
    <div class="vault-subtitle">Secure · Smart · Academic</div>
    <div class="entry-btns">
      <button class="btn-teacher" onclick="openLoginModal()">👨‍🏫 Teacher Access</button>
      <button class="btn-student" onclick="enterAsStudent()">🎓 Student Entry</button>
    </div>
    <div class="scan-line"></div>
    <div class="stats-row">
      <div class="stat-item"><div class="stat-num" id="splashDocs">0</div><div class="stat-lbl">Documents</div></div>
      <div class="stat-item"><div class="stat-num" id="splashSubj">0</div><div class="stat-lbl">Subjects</div></div>
      <div class="stat-item"><div class="stat-num" id="splashViews">0</div><div class="stat-lbl">Total Views</div></div>
    </div>
  </div>

  <!-- LOGIN MODAL -->
  <div class="modal-overlay hidden" id="loginModal">
    <div class="login-box" id="loginBox">
      <button class="btn-close-modal" onclick="closeLoginModal()">✕</button>
      <div class="login-title">⚡ TEACHER ACCESS</div>
      <div class="login-sub">RESTRICTED · SECURE · ENCRYPTED</div>
      <div class="field-group">
        <label class="field-label">Username</label>
        <input class="field-input" id="loginUser" type="text" placeholder="Enter username" autocomplete="off"/>
      </div>
      <div class="field-group">
        <label class="field-label">Password</label>
        <input class="field-input" id="loginPass" type="password" placeholder="Enter password"/>
      </div>
      <button class="btn-login" onclick="doLogin()">ACCESS VAULT →</button>
      <div class="login-err hidden" id="loginErr">⚠ INVALID CREDENTIALS — ACCESS DENIED</div>
    </div>
  </div>

  <!-- MAIN DASHBOARD -->
  <div id="mainApp" class="hidden">
    <div class="header">
      <div class="header-inner">
        <div class="h-logo">⚡ CSE136 <span>Knowledge</span> Vault</div>
        <div class="role-badge" id="roleBadge">STUDENT</div>
        <div class="h-actions">
          <button class="btn-icon" onclick="toggleNightMode()" title="Toggle mode">🌙</button>
          <button class="btn-logout" onclick="doLogout()">⏻ EXIT</button>
        </div>
      </div>
    </div>

    <div class="dashboard" id="dashboard"></div>
  </div>

  <!-- DOC VIEWER -->
  <div class="doc-modal hidden" id="docModal">
    <div class="doc-modal-header">
      <div class="doc-modal-title" id="docModalTitle">Document Viewer</div>
      <button class="btn-icon" onclick="closeDocModal()">✕ CLOSE</button>
    </div>
    <div class="doc-modal-body">
      <div class="doc-display">
        <span class="doc-file-icon" id="docIcon">📄</span>
        <h2 id="docTitle">Document</h2>
        <p id="docDesc">Loading document...</p>
        <p style="font-size:12px;color:var(--text2);margin-bottom:20px;font-family:'Share Tech Mono',monospace;" id="docMeta"></p>
        <button class="btn-dwnld" id="docDwnldBtn" onclick="downloadDoc()">⬇ DOWNLOAD FILE</button>
      </div>
    </div>
  </div>
</div>

<script>
// ===== PARTICLE SYSTEM =====
const canvas = document.getElementById('particles');
const ctx = canvas.getContext('2d');
let W, H, particles = [];

function resize() { W = canvas.width = window.innerWidth; H = canvas.height = window.innerHeight; }
resize();
window.addEventListener('resize', resize);

class Particle {
  constructor() { this.reset(); }
  reset() {
    this.x = Math.random() * W; this.y = Math.random() * H;
    this.vx = (Math.random()-0.5)*0.3; this.vy = (Math.random()-0.5)*0.3;
    this.r = Math.random()*1.5+0.3;
    this.alpha = Math.random()*0.5+0.1;
    this.color = Math.random()>0.5?'0,212,255':'123,47,255';
  }
  update() {
    this.x+=this.vx; this.y+=this.vy;
    if(this.x<0||this.x>W||this.y<0||this.y>H) this.reset();
  }
  draw() {
    ctx.beginPath(); ctx.arc(this.x,this.y,this.r,0,Math.PI*2);
    ctx.fillStyle=`rgba(${this.color},${this.alpha})`; ctx.fill();
  }
}

for(let i=0;i<120;i++) particles.push(new Particle());

function drawLines() {
  for(let i=0;i<particles.length;i++) {
    for(let j=i+1;j<particles.length;j++) {
      const dx=particles[i].x-particles[j].x, dy=particles[i].y-particles[j].y;
      const d=Math.sqrt(dx*dx+dy*dy);
      if(d<100) {
        ctx.beginPath(); ctx.moveTo(particles[i].x,particles[i].y); ctx.lineTo(particles[j].x,particles[j].y);
        ctx.strokeStyle=`rgba(0,212,255,${0.08*(1-d/100)})`; ctx.lineWidth=0.5; ctx.stroke();
      }
    }
  }
}

function animParticles() {
  ctx.clearRect(0,0,W,H);
  particles.forEach(p=>{p.update();p.draw();});
  drawLines();
  requestAnimationFrame(animParticles);
}
animParticles();

// ===== STATE =====
let role = null; // 'teacher' | 'student'
let currentDoc = null;
let searchQuery = '';
let activeFilter = 'ALL';
let lightMode = false;

let files = [
  {id:1,title:'Data Structures & Algorithms',desc:'Comprehensive guide to arrays, linked lists, trees, graphs, and sorting algorithms with code examples.',type:'PDF',subject:'CS Fundamentals',views:234,date:'2025-03-10',allowDownload:true},
  {id:2,title:'Database Management Systems',desc:'Complete DBMS textbook covering SQL, normalization, transactions, and NoSQL fundamentals.',type:'PDF',subject:'Database',views:189,date:'2025-03-08',allowDownload:true},
  {id:3,title:'Machine Learning Lecture Slides',desc:'Week 1-12 slides covering supervised learning, neural networks, and model evaluation techniques.',type:'PPT',subject:'AI/ML',views:312,date:'2025-03-15',allowDownload:false},
  {id:4,title:'Operating Systems Notes',desc:'Process management, memory allocation, file systems, and concurrency — detailed handwritten digitized notes.',type:'DOC',subject:'Systems',views:156,date:'2025-02-28',allowDownload:true},
  {id:5,title:'Web Development Roadmap',desc:'Full-stack development guide from HTML/CSS basics to React, Node.js, and deployment strategies.',type:'PDF',subject:'Web Dev',views:278,date:'2025-03-12',allowDownload:true},
  {id:6,title:'Computer Networks Diagrams',desc:'Network topology diagrams, OSI model illustrations, TCP/IP stack visuals and protocol comparisons.',type:'IMG',subject:'Networks',views:95,date:'2025-03-01',allowDownload:true},
];
let nextId = 7;
let uploadFileName = '';
let uploadDragFile = null;

// ===== COUNTER ANIMATION =====
function animateCounter(el, target) {
  let current = 0;
  const step = Math.ceil(target / 40);
  const timer = setInterval(() => {
    current = Math.min(current + step, target);
    el.textContent = current;
    if(current >= target) clearInterval(timer);
  }, 30);
}

function updateSplashStats() {
  const totalViews = files.reduce((a,f)=>a+f.views,0);
  const subjects = [...new Set(files.map(f=>f.subject))].length;
  animateCounter(document.getElementById('splashDocs'), files.length);
  animateCounter(document.getElementById('splashSubj'), subjects);
  animateCounter(document.getElementById('splashViews'), totalViews);
}
updateSplashStats();

// ===== LOGIN =====
function openLoginModal() {
  document.getElementById('loginModal').classList.remove('hidden');
  setTimeout(()=>document.getElementById('loginUser').focus(),100);
}
function closeLoginModal() { document.getElementById('loginModal').classList.add('hidden'); }
document.getElementById('loginPass').addEventListener('keyup',e=>{ if(e.key==='Enter') doLogin(); });

function doLogin() {
  const u = document.getElementById('loginUser').value.trim();
  const p = document.getElementById('loginPass').value;
  if(u === 'teacher' && p === 'teacher136@') {
    closeLoginModal();
    enterDashboard('teacher');
  } else {
    document.getElementById('loginErr').classList.remove('hidden');
    const box = document.getElementById('loginBox');
    box.classList.add('shake');
    setTimeout(()=>box.classList.remove('shake'),600);
  }
}

function enterAsStudent() { enterDashboard('student'); }

function enterDashboard(r) {
  role = r;
  document.getElementById('splash').classList.add('hidden');
  document.getElementById('mainApp').classList.remove('hidden');
  const badge = document.getElementById('roleBadge');
  badge.textContent = r === 'teacher' ? '👨‍🏫 TEACHER' : '🎓 STUDENT';
  badge.className = 'role-badge ' + r;
  renderDashboard();
  if(r==='teacher') showToast('🔓 Teacher vault unlocked. Full access granted.','normal');
  else showToast('🎓 Welcome, Student! Browse the Knowledge Vault.','normal');
}

function doLogout() {
  role = null;
  document.getElementById('mainApp').classList.add('hidden');
  document.getElementById('splash').classList.remove('hidden');
  searchQuery = '';
  activeFilter = 'ALL';
  updateSplashStats();
}

// ===== TOAST =====
function showToast(msg, type='normal') {
  const container = document.getElementById('toastContainer');
  const t = document.createElement('div');
  t.className = 'toast' + (type==='warn'?' warn':'');
  t.innerHTML = msg;
  container.appendChild(t);
  setTimeout(()=>t.remove(), 4200);
}

// ===== NIGHT MODE =====
function toggleNightMode() {
  lightMode = !lightMode;
  document.body.classList.toggle('light-mode', lightMode);
  showToast(lightMode ? '☀️ Light mode activated' : '🌙 Dark mode activated');
}

// ===== DASHBOARD RENDER =====
function renderDashboard() {
  const d = document.getElementById('dashboard');
  const filtered = getFilteredFiles();
  const trending = [...files].sort((a,b)=>b.views-a.views).slice(0,5);

  let html = '';

  // Stats (teacher only)
  if(role==='teacher') {
    const totalViews = files.reduce((a,f)=>a+f.views,0);
    html += `<div class="stats-grid">
      <div class="stat-card"><div class="stat-card-ico">📚</div><div class="stat-card-val">${files.length}</div><div class="stat-card-lbl">Total Files</div></div>
      <div class="stat-card"><div class="stat-card-ico">👁</div><div class="stat-card-val">${totalViews}</div><div class="stat-card-lbl">Total Views</div></div>
      <div class="stat-card"><div class="stat-card-ico">🏷</div><div class="stat-card-val">${[...new Set(files.map(f=>f.subject))].length}</div><div class="stat-card-lbl">Subjects</div></div>
      <div class="stat-card"><div class="stat-card-ico">🔥</div><div class="stat-card-val">${files.filter(f=>f.views>200).length}</div><div class="stat-card-lbl">Trending</div></div>
    </div>`;
  }

  // Search
  html += `<div class="search-section">
    <div class="search-bar-wrap">
      <input class="search-input" id="searchInput" type="text" placeholder="🔍  Search documents, subjects, keywords..." value="${searchQuery}" oninput="onSearch(this.value)"/>
    </div>
    <div class="filter-row">
      ${['ALL','PDF','DOC','PPT','IMG'].map(f=>`<button class="filter-btn${activeFilter===f?' active':''}" onclick="setFilter('${f}')">${f}</button>`).join('')}
      ${[...new Set(files.map(f=>f.subject))].map(s=>`<button class="filter-btn${activeFilter===s?' active':''}" onclick="setFilter('${s}')">${s}</button>`).join('')}
    </div>
  </div>`;

  // Upload panel (teacher)
  if(role==='teacher') {
    html += `<div class="upload-panel">
      <div class="upload-title">⬆ UPLOAD NEW DOCUMENT</div>
      <div class="drop-zone" id="dropZone" ondragover="onDragOver(event)" ondragleave="onDragLeave()" ondrop="onDrop(event)" onclick="document.getElementById('filePickerInput').click()">
        <input type="file" id="filePickerInput" style="display:none" accept=".pdf,.doc,.docx,.ppt,.pptx,.jpg,.png" onchange="onFilePick(this)"/>
        <span class="drop-icon">📂</span>
        <div class="drop-text" id="dropText"><strong>Drag & Drop</strong> your file here, or click to browse<br><small style="color:var(--text2);font-size:11px;margin-top:6px;display:block;">PDF · DOCX · PPT · JPG · PNG</small></div>
      </div>
      <div class="upload-form">
        <div class="form-field"><label class="form-label">Document Title *</label><input class="form-input" id="upTitle" type="text" placeholder="e.g. Data Structures Week 3"/></div>
        <div class="form-field"><label class="form-label">File Type</label>
          <select class="form-select" id="upType"><option>PDF</option><option>DOC</option><option>PPT</option><option>IMG</option></select>
        </div>
        <div class="form-field"><label class="form-label">Subject Tag</label><input class="form-input" id="upSubject" type="text" placeholder="e.g. CS Fundamentals"/></div>
        <div class="form-field"><label class="form-label">Allow Download</label>
          <select class="form-select" id="upDownload"><option value="true">✅ Yes</option><option value="false">🚫 No</option></select>
        </div>
        <div class="form-field full"><label class="form-label">Description</label><textarea class="form-textarea" id="upDesc" placeholder="Brief description of the document content..."></textarea></div>
      </div>
      <button class="btn-upload" onclick="uploadFile()">⬆ UPLOAD TO VAULT</button>
    </div>`;
  }

  // Trending
  html += `<div style="margin-bottom:32px;">
    <div class="section-hdr"><div class="section-title">🔥 <span>TRENDING</span> DOCUMENTS<div class="title-line"></div></div></div>
    <div class="trending-strip">${trending.map((f,i)=>`<div class="trend-pill" onclick="openDoc(${f.id})"><span class="trend-rank">#${i+1}</span><span class="trend-name">${f.title}</span><span style="font-size:11px;color:var(--text2);font-family:'Share Tech Mono',monospace;">👁 ${f.views}</span></div>`).join('')}
    </div>
  </div>`;

  // Files
  html += `<div class="section-hdr"><div class="section-title">📂 <span>ALL DOCUMENTS</span><div class="title-line"></div></div><span style="font-size:13px;color:var(--text2);font-family:'Share Tech Mono',monospace;">${filtered.length} FILE${filtered.length!==1?'S':''}</span></div>`;

  if(filtered.length === 0) {
    html += `<div class="empty-state"><div class="empty-icon">🔍</div><div class="empty-text">No documents found</div></div>`;
  } else {
    html += `<div class="files-grid">`;
    filtered.forEach((f,i) => {
      const isTrending = f.views > 200;
      const typeClass = {PDF:'ft-pdf',DOC:'ft-doc',PPT:'ft-ppt',IMG:'ft-img'}[f.type]||'ft-other';
      const typeIcon = {PDF:'📕',DOC:'📘',PPT:'📊',IMG:'🖼'}[f.type]||'📄';
      html += `<div class="file-card" style="animation-delay:${i*0.05}s">
        ${isTrending?'<div class="trending-badge">🔥 TRENDING</div>':''}
        <div class="file-type-badge ${typeClass}">${typeIcon} ${f.type}</div>
        <div class="file-title">${f.title}</div>
        <div class="file-desc">${f.desc}</div>
        <div class="file-meta"><span class="file-subject">${f.subject}</span><span class="file-views">👁 ${f.views}</span></div>
        <div class="file-actions">
          <button class="btn-view" onclick="openDoc(${f.id})">🔎 OPEN</button>
          ${role==='teacher'?`<button class="btn-del" onclick="deleteFile(${f.id},event)" title="Delete">🗑</button>`:''}
        </div>
      </div>`;
    });
    html += `</div>`;
  }

  d.innerHTML = html;
}

function getFilteredFiles() {
  return files.filter(f => {
    const q = searchQuery.toLowerCase();
    const matchQ = !q || f.title.toLowerCase().includes(q) || f.desc.toLowerCase().includes(q) || f.subject.toLowerCase().includes(q);
    const matchF = activeFilter === 'ALL' || f.type === activeFilter || f.subject === activeFilter;
    return matchQ && matchF;
  });
}

function onSearch(v) { searchQuery = v; renderDashboard(); }
function setFilter(f) { activeFilter = f; renderDashboard(); }

// ===== UPLOAD =====
function onDragOver(e) { e.preventDefault(); document.getElementById('dropZone').classList.add('drag-over'); }
function onDragLeave() { document.getElementById('dropZone').classList.remove('drag-over'); }
function onDrop(e) {
  e.preventDefault();
  document.getElementById('dropZone').classList.remove('drag-over');
  const file = e.dataTransfer.files[0];
  if(file) setDropFile(file);
}
function onFilePick(input) { if(input.files[0]) setDropFile(input.files[0]); }
function setDropFile(file) {
  uploadFileName = file.name;
  document.getElementById('dropText').innerHTML = `<strong style="color:var(--neon3)">✅ ${file.name}</strong><br><small style="color:var(--text2)">${(file.size/1024).toFixed(1)} KB — ready to upload</small>`;
  // Auto-set type
  const ext = file.name.split('.').pop().toUpperCase();
  const typeMap = {PDF:'PDF',DOC:'DOC',DOCX:'DOC',PPT:'PPT',PPTX:'PPT',JPG:'IMG',PNG:'IMG'};
  const sel = document.getElementById('upType');
  if(typeMap[ext]) sel.value = typeMap[ext];
}

function uploadFile() {
  const title = document.getElementById('upTitle').value.trim();
  const type = document.getElementById('upType').value;
  const subject = document.getElementById('upSubject').value.trim() || 'General';
  const desc = document.getElementById('upDesc').value.trim() || 'No description provided.';
  const allowDownload = document.getElementById('upDownload').value === 'true';

  if(!title) { showToast('⚠ Please enter a document title.','warn'); return; }

  const newFile = {id:nextId++,title,type,subject,desc,views:0,date:new Date().toISOString().slice(0,10),allowDownload};
  files.unshift(newFile);

  // Reset form
  document.getElementById('upTitle').value='';
  document.getElementById('upDesc').value='';
  document.getElementById('upSubject').value='';
  document.getElementById('dropText').innerHTML=`<strong>Drag & Drop</strong> your file here, or click to browse<br><small style="color:var(--text2);font-size:11px;margin-top:6px;display:block;">PDF · DOCX · PPT · JPG · PNG</small>`;
  uploadFileName = '';

  showToast(`📤 "${title}" uploaded successfully!`,'normal');
  renderDashboard();
}

function deleteFile(id, e) {
  e.stopPropagation();
  const f = files.find(x=>x.id===id);
  if(!f) return;
  files = files.filter(x=>x.id!==id);
  showToast(`🗑 "${f.title}" removed from vault.`,'warn');
  renderDashboard();
}

// ===== DOC VIEWER =====
function openDoc(id) {
  const f = files.find(x=>x.id===id);
  if(!f) return;
  f.views++;
  currentDoc = f;
  const modal = document.getElementById('docModal');
  const icons = {PDF:'📕',DOC:'📘',PPT:'📊',IMG:'🖼️'};
  document.getElementById('docModalTitle').textContent = `📂 ${f.title}`;
  document.getElementById('docIcon').textContent = icons[f.type]||'📄';
  document.getElementById('docTitle').textContent = f.title;
  document.getElementById('docDesc').textContent = f.desc;
  document.getElementById('docMeta').textContent = `Subject: ${f.subject} · Type: ${f.type} · Views: ${f.views} · Uploaded: ${f.date}`;
  const dBtn = document.getElementById('docDwnldBtn');
  if(f.allowDownload) { dBtn.classList.remove('hidden'); }
  else { dBtn.classList.add('hidden'); }
  modal.classList.remove('hidden');
}

function closeDocModal() {
  document.getElementById('docModal').classList.add('hidden');
  renderDashboard();
}

function downloadDoc() {
  if(!currentDoc) return;
  showToast(`⬇ Downloading "${currentDoc.title}"...`,'normal');
}

// Keyboard
document.addEventListener('keydown', e => {
  if(e.key==='Escape') {
    closeDocModal();
    closeLoginModal();
  }
  if(e.key==='Enter' && !document.getElementById('loginModal').classList.contains('hidden')) doLogin();
});
</script>
</body>
</html>
