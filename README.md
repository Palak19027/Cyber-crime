<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Stay Safe Online – Cybercrime Awareness</title>
  <meta name="description" content="A simple, mobile‑friendly website to raise awareness about cybercrime: types, red flags, prevention tips, reporting steps in India, quick quiz, and resources." />
  <style>
    :root{
      --bg:#0b1220; --card:#121a2b; --muted:#9fb0cf; --text:#eaf2ff; --brand:#5cc8ff; --accent:#a7f3d0; --warn:#cf4040; --ok:#305a30;
      --ring: 0 0 0 3px rgba(92,200,255,.25);
    }
    @media (prefers-color-scheme: light){
      :root{ --bg:#f7fbff; --card:#ffffff; --muted:#4a607e; --text:#0e1624; --brand:#1779ff; --accent:#16a34a1a; --warn:#c31b1b; --ok:#305a30; }
      body{ background-image: radial-gradient(40rem 20rem at 0% 0%, #e6f3ff 5%, transparent), radial-gradient(30rem 16rem at 100% 0%, #f3ffe6 15%, transparent);}  
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial; background:var(--bg); color:var(--text); line-height:1.5}
    a{color:var(--brand); text-decoration:none}
    a:hover{text-decoration:underline}
    .container{max-width:1100px;margin:0 auto;padding:0 20px}

    /* Navbar */
    .nav{position:sticky;top:0;z-index:50;backdrop-filter:saturate(1.4) blur(8px); background:color-mix(in srgb, var(--card), transparent 35%); border-bottom:1px solid rgba(255,255,255,.08)}
    .nav-in{display:flex;align-items:center;gap:16px;justify-content:space-between;padding:14px 0}
    .brand{display:flex;align-items:center;gap:10px;font-weight:700}
    .brand .logo{width:28px;height:28px;border-radius:10px;background:linear-gradient(135deg,var(--brand),#34d399); display:grid;place-items:center;color:#001a2d;font-weight:900}
    .nav a.btn{padding:8px 14px;border:1px solid rgba(255,255,255,.15);border-radius:999px;background:transparent}

    /* Hero */
    .hero{padding:56px 0 28px}
    .hero h1{font-size: clamp(28px, 4vw, 44px); line-height:1.1;margin:8px 0}
    .hero p{color:var(--muted); max-width:60ch}
    .hero-cta{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
    .btn{border:0;border-radius:12px;padding:12px 16px;cursor:pointer;font-weight:600}
    .btn.primary{background:var(--brand); color:white}
    .btn.ghost{background:transparent; color:var(--text); border:1px solid rgba(255,255,255,.15)}
    .badges{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px}
    .badge{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,.06); color:var(--muted); font-size:12px}

    /* Sections */
    section{padding:26px 0}
    .grid{display:grid; gap:18px}
    @media(min-width:860px){ .grid.cols-3{ grid-template-columns: repeat(3, 1fr) } .grid.cols-2{ grid-template-columns: 1fr 1fr } }
    .card{background:var(--card); border:1px solid rgba(255,255,255,.08); border-radius:18px; padding:16px}
    .card h3{margin:6px 0 8px}
    .muted{color:var(--muted)}

    /* List with icons */
    .li{display:flex;gap:10px;align-items:flex-start}
    .tick{width:22px;height:22px;border-radius:50%; background:#0ea5e9; display:grid;place-items:center; font-weight:700}

    /* Timeline */
    .timeline{position:relative;padding-left:18px}
    .timeline::before{content:"";position:absolute;left:8px;top:0;bottom:0;width:2px;background:rgba(255,255,255,.15)}
    .step{position:relative;margin:10px 0 16px}
    .dot{position:absolute;left:-18px;top:6px;width:12px;height:12px;border-radius:50%;background:var(--brand)}

    /* Quiz */
    .quiz .q{margin:8px 0 14px}
    .quiz label{display:block;margin:8px 0;cursor:pointer}
    .quiz input[type=radio]{accent-color:var(--brand)}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.15);font-size:12px}

    /* Inputs */
    .row{display:flex;gap:10px;flex-wrap:wrap}
    input[type=text]{flex:1;min-width:220px;background:var(--card);border:1px solid rgba(255,255,255,.15);color:var(--text);padding:10px 12px;border-radius:12px;outline:none}
    input[type=text]:focus{box-shadow: var(--ring)}

    /* Footer */
    footer{border-top:1px solid rgba(255,255,255,.08);margin-top:28px;padding:22px 0;color:var(--muted);font-size:14px}
  </style>
</head>
<body>
  <nav class="nav">
    <div class="container nav-in">
      <div class="brand"><span class="logo">CC</span> <span>Stay Safe Online</span></div>
      <div class="row">
        <a class="btn" href="#tips">Tips</a>
        <a class="btn" href="#report">Report</a>
        <a class="btn" href="#quiz">Quiz</a>
        <a class="btn" href="#resources">Resources</a>
      </div>
    </div>
  </nav>

  <header class="hero container">
    <span class="pill">Cybercrime Awareness</span>
    <h1>Recognize scams. Protect your data. Report quickly.</h1>
    <p class="muted">This one‑page site helps students and the community learn the most common online threats (phishing, UPI/OTP frauds, account hacks, cyberbullying), spot red flags, follow simple safety habits, and report incidents in India.</p>
    <div class="hero-cta">
      <a class="btn primary" href="#report">How to report</a>
      <a class="btn ghost" href="#tips">Prevention tips</a>
    </div>
    <div class="badges">
      <span class="badge">Never share OTP / UPI PIN</span>
      <span class="badge">1930 – Cyber Helpline (India)</span>
      <span class="badge">cybercrime.gov.in</span>
    </div>
  </header>

  <main class="container">
    <!-- Types -->
    <section id="types">
      <h2>Common cybercrimes (simple examples)</h2>
      <div class="grid cols-3">
        <div class="card"><h3>Phishing & Smishing</h3><p class="muted">Fake emails/SMS/WhatsApp that look official (bank, KYC, parcel) asking you to click a link or share OTP/card details.</p></div>
        <div class="card"><h3>UPI / Payment Frauds</h3><p class="muted">“Request money” scams, QR code scams, fake seller/buyer tricks, refund and job scam deposits.</p></div>
        <div class="card"><h3>Account Hacking</h3><p class="muted">Weak passwords or reused passwords allow attackers to take over social media or email, then scam your contacts.</p></div>
        <div class="card"><h3>Identity Theft</h3><p class="muted">Stolen personal data (name, phone, ID) misused for SIM swaps, loans, or KYC fraud.</p></div>
        <div class="card"><h3>Cyberbullying/Harassment</h3><p class="muted">Abusive messages, threats, non‑consensual sharing of images, doxxing.</p></div>
        <div class="card"><h3>Malware & Ransomware</h3><p class="muted">Infected attachments/apps that lock or spy on your device and demand payment.</p></div>
      </div>
    </section>

    <!-- Red flags -->
    <section id="flags">
      <h2>Red flags: if you see these, pause!</h2>
      <div class="grid cols-2">
        <div class="card">
          <h3>Messages</h3>
          <div class="li"><div class="tick">!</div><div>Urgent pressure: “KYC will be blocked in 30 minutes.”</div></div>
          <div class="li"><div class="tick">!</div><div>Grammar mistakes, odd sender IDs, unknown links.</div></div>
          <div class="li"><div class="tick">!</div><div>Requests for OTP, PIN, full card numbers (banks never ask!).</div></div>
          <div class="li"><div class="tick">!</div><div>Job/lottery/loan promises demanding “registration fees”.</div></div>
        </div>
        <div class="card">
          <h3>Websites & Apps</h3>
          <div class="li"><div class="tick">!</div><div>No HTTPS lock, weird domain spelling, pop‑ups requesting downloads.</div></div>
          <div class="li"><div class="tick">!</div><div>APK files from WhatsApp/Telegram, permissions asking for SMS/contacts.</div></div>
          <div class="li"><div class="tick">!</div><div>Fake support numbers on Google/YouTube comments.</div></div>
          <div class="li"><div class="tick">!</div><div>Unverified payment links and QR codes.</div></div>
        </div>
      </div>
    </section>

    <!-- Tips -->
    <section id="tips">
      <h2>Simple safety habits (2 minutes)</h2>
      <div class="grid cols-2">
        <div class="card">
          <h3>Protect your accounts</h3>
          <div class="li"><div class="tick">✓</div><div>Use strong, unique passwords; turn on 2‑step verification (OTP/app).</div></div>
          <div class="li"><div class="tick">✓</div><div>Never share OTP/UPI PIN/ATM PIN—even with “bank staff”.</div></div>
          <div class="li"><div class="tick">✓</div><div>Update apps/OS; install apps only from official stores.</div></div>
          <div class="li"><div class="tick">✓</div><div>Lock SIM with a PIN to reduce SIM‑swap risk.</div></div>
        </div>
        <div class="card">
          <h3>Think before you pay</h3>
          <div class="li"><div class="tick">✓</div><div>For UPI, sending money ≠ receiving. Don’t approve “collect” requests unless you expect them.</div></div>
          <div class="li"><div class="tick">✓</div><div>Verify seller ratings; avoid deals that are too good to be true.</div></div>
          <div class="li"><div class="tick">✓</div><div>Type bank/portal URLs yourself; avoid links in messages.</div></div>
          <div class="li"><div class="tick">✓</div><div>Keep transaction limits; enable SMS/notifications.</div></div>
        </div>
      </div>

      <div class="card" style="margin-top:14px">
        <h3>Quick tools</h3>
        <div class="row">
          <input id="pw" type="text" placeholder="Test your password strength (type here)" />
          <button class="btn" onclick="checkPw()">Check</button>
          <span id="pwResult" class="pill"></span>
        </div>
        <div class="row" style="margin-top:10px">
          <input id="link" type="text" placeholder="Paste a suspicious link to preview the domain" />
          <button class="btn" onclick="previewUrl()">Preview</button>
          <span id="urlResult" class="pill"></span>
        </div>
      </div>
    </section>

    <!-- Report -->
    <section id="report">
      <h2>Report a cybercrime in India (act fast)</h2>
      <div class="grid cols-2">
        <div class="card timeline">
          <div class="step"><span class="dot"></span>
            <h3>1) Call 1930</h3>
            <p class="muted">Immediately for financial frauds to try freezing the transaction.</p>
          </div>
          <div class="step"><span class="dot"></span>
            <h3>2) File complaint at <a href="https://www.cybercrime.gov.in" target="_blank" rel="noopener">cybercrime.gov.in</a></h3>
            <p class="muted">Keep evidence: screenshots, messages, phone numbers, UPI IDs, bank statements.</p>
          </div>
          <div class="step"><span class="dot"></span>
            <h3>3) Inform your bank/mobile operator</h3>
            <p class="muted">Block cards/UPI, change passwords, enable alerts.</p>
          </div>
          <div class="step"><span class="dot"></span>
            <h3>4) Local police/cyber cell</h3>
            <p class="muted">Submit FIR if required, especially for harassment or extortion.</p>
          </div>
        </div>
        <div class="card">
          <h3>Emergency checklist</h3>
          <div class="li"><div class="tick">✓</div><div>Disconnect internet if malware suspected; run a scan.</div></div>
          <div class="li"><div class="tick">✓</div><div>Change passwords and revoke unknown logins.</div></div>
          <div class="li"><div class="tick">✓</div><div>Tell friends/contacts if your account was used to scam them.</div></div>
          <div class="li"><div class="tick">✓</div><div>Record date/time, suspected numbers, UPI IDs, and URLs.</div></div>
          <div style="margin-top:12px">
            <button class="btn primary" onclick="downloadChecklist()">Download safety checklist (.txt)</button>
          </div>
        </div>
      </div>
    </section>

    <!-- Quiz -->
    <section id="quiz">
      <h2>2‑minute safety quiz</h2>
      <div class="card quiz">
        <div class="q">
          <p><strong>Q1.</strong> A caller says he’s from your bank and asks for an OTP to “verify KYC”. You should:</p>
          <label><input type="radio" name="q1" value="a"> Give OTP quickly to avoid account block</label>
          <label><input type="radio" name="q1" value="b"> Refuse and call the bank’s official number yourself</label>
        </div>
        <div class="q">
          <p><strong>Q2.</strong> To receive money on UPI, you must:</p>
          <label><input type="radio" name="q2" value="a"> Approve any “collect” request from unknown person</label>
          <label><input type="radio" name="q2" value="b"> Do nothing – receiving doesn’t need your PIN</label>
        </div>
        <div class="q">
          <p><strong>Q3.</strong> A friend sends you an .APK to install outside Play Store. Best action?</p>
          <label><input type="radio" name="q3" value="a"> Install – it’s from a friend</label>
          <label><input type="radio" name="q3" value="b"> Avoid side‑loading; use official stores only</label>
        </div>
        <button class="btn primary" onclick="gradeQuiz()">Check score</button>
        <span id="quizScore" class="pill" style="margin-left:10px"></span>
      </div>
    </section>

    <!-- Resources -->
    <section id="resources">
      <h2>Useful resources</h2>
      <div class="grid cols-3">
        <div class="card"><h3>Report portal</h3><p class="muted"><a href="https://www.cybercrime.gov.in" target="_blank" rel="noopener">cybercrime.gov.in</a> – National Cybercrime Reporting Portal (India).</p></div>
        <div class="card"><h3>Helpline 1930</h3><p class="muted">24×7 helpline for online financial frauds. Call fast for the best chance to freeze funds.</p></div>
        <div class="card"><h3>Password manager</h3><p class="muted">Use a reputable password manager to create and store strong unique passwords.</p></div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">Made for community awareness & education. No data is collected on this page.</div>
  </footer>

  <script>
    // Password strength (very simple demo)
    function checkPw(){
      const el = document.getElementById('pw');
      const out = document.getElementById('pwResult');
      const v = (el.value||"").trim();
      let score = 0;
      if(v.length >= 12) score++; if(/[A-Z]/.test(v)) score++; if(/[a-z]/.test(v)) score++; if(/[0-9]/.test(v)) score++; if(/[^A-Za-z0-9]/.test(v)) score++;
      const levels = ['Very weak','Weak','Okay','Good','Strong','Excellent'];
      out.textContent = v ? `Strength: ${levels[score]}` : '';
      out.style.background = v ? (score>=4 ? 'var(--ok)' : 'var(--warn)') : 'transparent';
    }

    // URL preview – show hostname only so users can check for fakes
    function previewUrl(){
      const input = document.getElementById('link');
      const out = document.getElementById('urlResult');
      try{
        const u = new URL(input.value.trim());
        out.textContent = 'Domain: ' + u.hostname;
        out.style.background = 'rgba(255,255,255,.06)';
      }catch(e){
        out.textContent = 'Invalid link';
        out.style.background = 'var(--warn)';
      }
    }

    // Quiz grader
    function gradeQuiz(){
      const ans = { q1:'b', q2:'b', q3:'b' };
      let score=0, total=3;
      for(const k in ans){
        const sel = document.querySelector(`input[name=${k}]:checked`);
        if(sel && sel.value === ans[k]) score++;
      }
      const out = document.getElementById('quizScore');
      out.textContent = `Score: ${score}/${total}`;
      out.style.background = score===total ? 'var(--ok)' : 'var(--warn)';
    }

    // Download checklist
    function downloadChecklist(){
      const text = `CYBER SAFETY CHECKLIST\n\n• Never share OTP/UPI PIN/ATM PIN\n• Enable 2‑step verification everywhere\n• Use strong unique passwords\n• Install apps only from official stores\n• Avoid clicking unknown links\n• Verify payment requests\n• Keep device and apps updated\n• Call 1930 for financial frauds\n• Report at cybercrime.gov.in`;
      const blob = new Blob([text], {type:'text/plain'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'CyberSafetyChecklist.txt'; a.click();
      URL.revokeObjectURL(url);
    }
  </script>
</body>
</html>
