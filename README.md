#<!DOCTYPE html>
<html lang="am">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bisrat Digital Agency | Meta Ads & Digital Marketing</title>
  <style>
    :root {
      --bg: #071124;
      --card: #0e1e3d;
      --accent: #00a8ff;
      --accent-2: #38bdf8;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: rgba(56, 189, 248, 0.2);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      scroll-behavior: smooth;
    }

    body {
      background: linear-gradient(160deg, #050b18 0%, var(--bg) 55%, #0b1d3a 100%);
      color: var(--text);
      line-height: 1.6;
      min-height: 100vh;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 6%;
      border-bottom: 1px solid var(--border);
      background: rgba(7, 17, 36, 0.85);
      backdrop-filter: blur(8px);
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .brand {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--accent-2);
    }

    .nav-btn {
      background: var(--accent);
      color: #041022;
      border: none;
      padding: 9px 16px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .hero {
      padding: 60px 6% 42px;
      text-align: center;
      max-width: 820px;
      margin: 0 auto;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(0, 168, 255, 0.14);
      border: 1px solid var(--border);
      color: var(--accent-2);
      font-size: 0.85rem;
      margin-bottom: 16px;
    }

    .hero h1 {
      font-size: 2.05rem;
      line-height: 1.25;
      margin-bottom: 14px;
    }

    .hero h1 span {
      color: var(--accent-2);
    }

    .hero p {
      color: var(--muted);
      font-size: 1rem;
      margin-bottom: 24px;
    }

    .cta-group {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn-primary, .btn-secondary {
      padding: 12px 22px;
      border-radius: 10px;
      text-decoration: none;
      font-weight: 700;
      font-size: 0.95rem;
      border: none;
      cursor: pointer;
      display: inline-block;
    }

    .btn-primary {
      background: var(--accent);
      color: #041022;
    }

    .btn-secondary {
      border: 1px solid var(--border);
      color: var(--text);
      background: rgba(255, 255, 255, 0.03);
    }

    .section {
      padding: 32px 6%;
      max-width: 1020px;
      margin: 0 auto;
    }

    .section-title {
      font-size: 1.4rem;
      margin-bottom: 18px;
      text-align: center;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
    }

    .card h3 {
      color: var(--accent-2);
      margin-bottom: 8px;
      font-size: 1.08rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.93rem;
    }

    .contact-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 26px;
      max-width: 620px;
      margin: 0 auto;
      text-align: center;
    }

    .contact-box p {
      color: var(--muted);
      margin: 10px 0 18px;
    }

    form {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 16px;
      text-align: left;
    }

    input, textarea {
      width: 100%;
      padding: 11px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #071124;
      color: var(--text);
      font-size: 0.95rem;
    }

    .status-msg {
      margin-top: 10px;
      font-size: 0.9rem;
      color: #4ade80;
      display: none;
    }

    footer {
      text-align: center;
      padding: 22px 6%;
      color: var(--muted);
      font-size: 0.85rem;
      border-top: 1px solid var(--border);
      margin-top: 36px;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">Bisrat Digital Agency</div>
    <button class="nav-btn" onclick="openMessageBox()">መልእክት ይላኩ</button>
  </header>

  <section class="hero">
    <div class="badge">Meta Ads & Growth Marketing</div>
    <h1>ንግድዎን በትክክለኛ ደንበኞች እና በ<span>Meta Ads</span> ያሳድጉ</h1>
    <p>
      Bisrat Digital Agency ሱቆችን፣ ቢዝነሶችን እና አገልግሎት ሰጪዎችን በ Facebook እና Instagram ማስታወቂያዎች አማካኝነት ሽያጭ እንዲያሳድጉ እና ታማኝ ደንበኞችን እንዲያገኙ ያግዛል።
    </p>
    <div class="cta-group">
      <a href="#services" class="btn-primary">አገልግሎቶችን ይመልከቱ</a>
      <button class="btn-secondary" onclick="openMessageBox()">መልእክት ይላኩ</button>
    </div>
  </section>

  <section id="services" class="section">
    <h2 class="section-title">የምንሰጣቸው አገልግሎቶች</h2>
    <div class="grid">
      <div class="card">
        <h3>🎯 ትክክለኛ Audience Targeting</h3>
        <p>ምርትዎን ወይም አገልግሎትዎን በእርግጥ የሚፈልጉ ደንበኞችን በቦታ፣ በፍላጎት እና በባህሪ ለይተን እናደርሳለን።</p>
      </div>
      <div class="card">
        <h3>📈 Facebook & Instagram Ads</h3>
        <p>ለሽያጭ፣ ለመልእክት (Messages/Leads) እና ለገጽ እድገት የተቀናበሩ ውጤታማ የማስታወቂያ ዘመቻዎችን እንሰራለን።</p>
      </div>
      <div class="card">
        <h3>📊 ክትትል እና ማሻሻያ</h3>
        <p>የማስታወቂያ ውጤቶችን በመከታተል ወጪን በመቆጠብ የተሻለ Return on Ad Spend እንዲያገኙ እናደርጋለን።</p>
      </div>
    </div>
  </section>

  <section id="contact" class="section">
    <div class="contact-box">
      <h2>ቢዝነስዎን ለማሳደግ ዝግጁ ነዎት?</h2>
      <p>በቀጥታ በ Facebook ገጻችን ያግኙን ወይም ከታች መልእክት ይጻፉልን።</p>
      <a href="https://web.facebook.com/profile.php?id=61596554024274" class="btn-primary">በ Facebook ያግኙን</a>

      <form id="msgForm" onsubmit="sendMessage(event)">
        <input type="text" id="senderName" placeholder="ስምዎ" required />
        <textarea id="senderMsg" rows="3" placeholder="የመልእክትዎን ዝርዝር ይጻፉ..." required></textarea>
        <button type="submit" class="btn-secondary">መልእክት ላክ</button>
        <div class="status-msg" id="statusMsg">መልእክትዎ ተዘጋጅቷል! በ Facebook ገጻችን ላይ ቁልፉን በመጫን ያነጋግሩን።</div>
      </form>
    </div>
  </section>

  <footer>
    © 2026 Bisrat Digital Agency. መብቱ በህግ የተጠበቀ ነው።
  </footer>

  <script>
    function openMessageBox() {
      const section = document.getElementById("contact");
      section.scrollIntoView({ behavior: "smooth" });
      document.getElementById("senderName").focus();
    }

    function sendMessage(e) {
      e.preventDefault();
      const status = document.getElementById("statusMsg");
      status.style.display = "block";
      document.getElementById("msgForm").reset();
    }
  </script>

</body>
</html>
