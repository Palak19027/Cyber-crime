<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Stay Safe Online – Cybercrime Awareness</title>
  <meta name="description" content="Learn about cybercrime, prevention, and review analysis for digital safety." />
  <style>
    :root{
      --bg:#0b1220; --card:#121a2b; --muted:#9fb0cf; --text:#eaf2ff; --brand:#5cc8ff; --accent:#34d399; --warn:#cf4040; --ok:#16a34a;
      --ring:0 0 0 3px rgba(92,200,255,.25);
    }
    *{box-sizing:border-box}
    body{margin:0;padding:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial;background:var(--bg);color:var(--text);line-height:1.6}
    a{color:var(--brand);text-decoration:none}
    a:hover{text-decoration:underline}
    .container{max-width:1100px;margin:0 auto;padding:0 20px}

    /* Navbar */
    .nav{position:sticky;top:0;z-index:50;backdrop-filter:saturate(1.4) blur(8px); background:rgba(18,26,43,0.9); border-bottom:1px solid rgba(255,255,255,.08)}
    .nav-in{display:flex;align-items:center;justify-content:space-between;padding:14px 0}
    .brand{display:flex;align-items:center;gap:10px;font-weight:700}
    .brand .logo{width:28px;height:28px;border-radius:10px;background:linear-gradient(135deg,var(--brand),var(--accent));display:grid;place-items:center;font-weight:900;color:#001a2d}
    .nav a.btn{padding:8px 14px;border-radius:999px;border:1px solid rgba(255,255,255,.15);color:var(--text)}

    /* Sections */
    section{padding:36px 0}
    h2{margin-bottom:12px}
    .card{background:var(--card);border:1px solid rgba(255,255,255,.1);border-radius:16px;padding:16px;margin-bottom:16px}
    .btn{border:0;border-radius:10px;padding:10px 16px;cursor:pointer;font-weight:600}
    .btn.primary{background:var(--brand);color:#fff}
    .btn.secondary{background:transparent;color:var(--text);border:1px solid rgba(255,255,255,.2)}

    /* Review Section */
    #review-analysis{background:linear-gradient(to bottom,var(--card),#0d1526);border-top:1px solid rgba(255,255,255,.1)}
    textarea{width:100%;min-height:120px;padding:10px;border-radius:10px;background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);color:var(--text);outline:none}
    textarea:focus{box-shadow:var(--ring)}
    .review-output{margin-top:16px}
    .tag{display:inline-block;margin:4px;padding:4px 8px;border-radius:8px;font-size:12px}
    .pos{background:rgba(22,163,74,.2);color:#4ade80}
    .neg{background:rgba(239,68,68,.2);color:#f87171}
    .neu{background:rgba(107,114,128,.2);color:#9ca3af}
    canvas{margin-top:20px;max-width:400px;width:100%}
  </style>
</head>
<body>
  <nav class="nav">
    <div class="container nav-in">
      <div class="brand"><span class="logo">CC</span> Stay Safe Online</div>
      <div>
        <a class="btn" href="#tips">Tips</a>
        <a class="btn" href="#report">Report</a>
        <a class="btn" href="#quiz">Quiz</a>
        <a class="btn" href="#review-analysis">Reviews</a>
      </div>
    </div>
  </nav>

  <header class="container" style="padding:40px 0;">
    <h1>Recognize scams. Protect your data. Report quickly.</h1>
    <p>Learn about cybercrime threats and check the tone of online reviews with our sentiment analyzer.</p>
  </header>

  <main class="container">
    <section id="tips">
      <h2>Cyber Safety Tips</h2>
      <div class="card">
        <p>Use strong passwords, enable 2FA, and never share OTPs or UPI PINs.</p>
      </div>
    </section>

    <section id="review-analysis">
      <h2>Review Analysis Tool 🧠</h2>
      <p>Paste any review or comment below to analyze if it’s positive, negative, or neutral.</p>
      <textarea id="reviewText" placeholder="Paste your review text here..."></textarea>
      <div style="margin-top:10px;">
        <button class="btn primary" onclick="analyzeReview()">Analyze</button>
        <button class="btn secondary" onclick="clearReviews()">Clear</button>
      </div>
      <div class="review-output" id="outputArea"></div>
      <canvas id="reviewChart"></canvas>
    </section>
  </main>

  <footer style="text-align:center;padding:16px;color:var(--muted);font-size:14px;">
    © 2025 Cybercrime Awareness | Built for education & safety
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
    let chart;
    function analyzeReview(){
      const text = document.getElementById('reviewText').value.trim();
      const output = document.getElementById('outputArea');
      if(!text){output.innerHTML='<p>Please enter a review.</p>';return;}

      const words = text.toLowerCase().split(/\s+/);
      const posWords = ['good','great','love','safe','excellent','positive','happy'];
      const negWords = ['bad','worst','hate','fraud','danger','negative','poor'];
      let pos=0, neg=0;
      words.forEach(w=>{
        if(posWords.includes(w)) pos++;
        if(negWords.includes(w)) neg++;
      });

      let sentiment='Neutral';
      if(pos>neg) sentiment='Positive';
      else if(neg>pos) sentiment='Negative';

      output.innerHTML = `<p>Detected Sentiment: <span class="tag ${sentiment==='Positive'?'pos':sentiment==='Negative'?'neg':'neu'}">${sentiment}</span></p>`;

      const ctx=document.getElementById('reviewChart');
      const data={labels:['Positive','Negative','Neutral'],datasets:[{data:[pos,neg,Math.max(1,words.length-(pos+neg))],backgroundColor:['#22c55e','#ef4444','#9ca3af']}]};

      if(chart) chart.destroy();
      chart=new Chart(ctx,{type:'doughnut',data:data,options:{plugins:{legend:{labels:{color:'#fff'}}}}});
    }

    function clearReviews(){
      document.getElementById('reviewText').value='';
      document.getElementById('outputArea').innerHTML='';
      if(chart) chart.destroy();
    }
  </script>
</body>
</html>
