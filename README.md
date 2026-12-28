<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meghna-Sat 1 | স্পেস সেফটি ড্যাশবোর্ড</title>
    <style>
        :root { --bg: #070b14; --card: #111927; --cyan: #00f0ff; --danger: #ff3b3b; --warn: #ffb800; --safe: #00e676; --text: #e2e8f0; }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: sans-serif; }
        body { background: var(--bg); color: var(--text); line-height: 1.6; }
        #intro-modal { position: fixed; inset: 0; background: rgba(7,11,20,0.96); display: flex; justify-content: center; align-items: center; z-index: 1000; padding: 20px; }
        .intro-box { background: var(--card); border: 1px solid var(--cyan); border-radius: 12px; max-width: 480px; padding: 20px; text-align: center; }
        .intro-box h2 { color: var(--cyan); margin-bottom: 10px; }
        .intro-box ul { text-align: left; margin: 15px 0 20px 20px; color: #94a3b8; font-size: 0.9rem; }
        .btn { background: var(--cyan); color: #000; border: none; padding: 10px 16px; border-radius: 6px; font-weight: bold; cursor: pointer; }
        .btn-danger { background: var(--danger); color: #fff; }
        header { background: var(--card); padding: 15px; border-bottom: 1px solid #1e293b; position: sticky; top: 0; z-index: 100; }
        .nav-top { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; }
        .logo { font-size: 1.2rem; font-weight: bold; color: var(--cyan); }
        .search-box { display: flex; gap: 5px; flex: 1; max-width: 300px; }
        .search-box input { width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #334155; background: #0f172a; color: #fff; }
        .main-menu { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
        .main-menu a { text-decoration: none; color: var(--text); background: #1e293b; padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; }
        .container { max-width: 1000px; margin: 15px auto; padding: 0 12px; display: grid; gap: 15px; }
        .card { background: var(--card); border: 1px solid #1e293b; border-radius: 12px; padding: 15px; }
        .card h3 { color: var(--cyan); margin-bottom: 12px; border-bottom: 1px solid #1e293b; padding-bottom: 6px; font-size: 1.05rem; }
        canvas { background: #050811; border-radius: 8px; border: 1px solid #334155; width: 100%; max-width: 550px; height: auto; display: block; margin: 0 auto; }
        .controls { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; justify-content: center; }
        .form-group { margin-bottom: 10px; }
        .form-group label { display: block; font-size: 0.85rem; color: #94a3b8; margin-bottom: 4px; }
        .form-group input { width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #334155; background: #0f172a; color: #fff; }
        .alert { padding: 10px; border-radius: 8px; margin-top: 10px; font-weight: bold; font-size: 0.9rem; }
        .critical { background: rgba(255,59,59,0.2); border: 1px solid var(--danger); color: #ff8080; }
        .moderate { background: rgba(255,184,0,0.2); border: 1px solid var(--warn); color: #ffd54f; }
        .safe { background: rgba(0,230,118,0.2); border: 1px solid var(--safe); color: #69f0ae; }
        .stat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
        .stat-box { background: #0f172a; padding: 10px; border-radius: 8px; border-left: 3px solid var(--cyan); }
        .stat-box span { display: block; font-size: 0.75rem; color: #94a3b8; }
        .view-screen { background: #000; height: 140px; border-radius: 8px; display: flex; justify-content: center; align-items: center; border: 1px dashed var(--cyan); margin-top: 10px; text-align: center; padding: 10px; }
        .chat-box { height: 130px; overflow-y: auto; background: #0f172a; padding: 10px; border-radius: 8px; margin-bottom: 8px; font-size: 0.85rem; }
    </style>
</head>
<body>

<div id="intro-modal">
    <div class="intro-box">
        <h2>🛰️ Meghna-Sat 1 ড্যাশবোর্ড</h2>
        <p>এই ওয়েবসাইটে আপনি স্যাটেলাইটের নিরাপত্তা ও মহাকাশের ধ্বংসাবশেষ (Debris) পর্যবেক্ষণ করতে পারবেন:</p>
        <ul>
            <li>পৃথিবী, স্যাটেলাইট ও ধ্বংসাবশেষের 3D অ্যানিমেশন ম্যাপ</li>
            <li>সাউন্ড ট্র্যাকার দিয়ে ধ্বংসাবশেষের অবস্থান</li>
            <li>৭৫% জ্বালানি শেষ হলে স্বয়ংক্রিয় সতর্কতা</li>
            <li>রাডার, টেলিস্কোপ, রেকর্ড, নিউজ ও AI হেল্পলাইন</li>
        </ul>
        <button class="btn" onclick="document.getElementById('intro-modal').style.display='none'">প্রবেশ করুন (Skip Intro) ➔</button>
    </div>
</div>

<header>
    <div class="nav-top">
        <div class="logo">🛰️ Meghna-Sat 1</div>
        <div class="search-box">
            <input type="text" id="searchInput" placeholder="তথ্য খুঁজুন..." onkeyup="searchSite()">
        </div>
    </div>
    <nav class="main-menu">
        <a href="#map-sec">🌍 3D ম্যাপ</a>
        <a href="#risk-sec">⚠️ ঝুঁকি ও ফুয়েল</a>
        <a href="#tel-sec">📡 রাডার তথ্য</a>
        <a href="#cam-sec">🔭 টেলিস্কোপ</a>
        <a href="#rec-sec">📜 রেকর্ড ও নিউজ</a>
        <a href="#ai-sec">🤖 হেল্পলাইন</a>
    </nav>
</header>

<div class="container">
    <div id="search-res" class="card" style="display:none; border-color:var(--cyan);"></div>

    <section id="map-sec" class="card searchable">
        <h3>🌍 3D অরবিট ম্যাপ ও সাউন্ড ট্র্যাকার</h3>
        <canvas id="orbitCanvas" width="500" height="280"></canvas>
        <p id="dist-text" style="text-align:center; color:var(--cyan); margin-top:8px; font-size:0.9rem;">পৃথিবী থেকে দূরত্ব: ৫৫০ কি.মি. | ধ্বংসাবশেষের দূরত্ব: ৪২০ মিটার</p>
        <div class="controls">
            <button class="btn" id="sndBtn" onclick="toggleSound()">🔊 সাউন্ড ট্র্যাকার চালু</button>
            <button class="btn" style="background:#1e293b; color:#fff;" onclick="tilt = tilt===0.45?0.75:0.45">🔄 3D অ্যাঙ্গেল</button>
        </div>
    </section>

    <section id="risk-sec" class="card searchable">
        <h3>⚠️ ঝুঁকি বিশ্লেষক ও জ্বালানি সতর্কতা (CDM-2026-884)</h3>
        <div class="form-group"><label>Miss Distance (মিটার):</label><input type="number" id="mDist" value="420"></div>
        <div class="form-group"><label>Collision Probability (Pc):</label><input type="number" step="0.0001" id="pPc" value="0.00085"></div>
        <div class="form-group"><label>অবশিষ্ট জ্বালানি (Fuel %):</label><input type="number" id="fPct" value="18"></div>
        <button class="btn" style="width:100%;" onclick="analyzeRisk()">বিশ্লেষণ করুন ও করণীয় দেখুন</button>
        <div id="fuelBox" class="alert critical">🚨 সতর্কতা: ৭৫% এর বেশি জ্বালানি শেষ হয়ে গেছে! (অবশিষ্ট ১৮%)</div>
        <div id="riskBox" class="alert moderate">⚠️ মাঝারি ঝুঁকি: অনিশ্চয়তা ±৬৫০ মিটার। পরবর্তী রাডার আপডেটের জন্য অপেক্ষা করুন।</div>
    </section>

    <section id="tel-sec" class="card searchable">
        <h3>📡 রাডার ও লাইভ টেলিমেট্রি তথ্য</h3>
        <div class="stat-grid">
            <div class="stat-box"><span>রাডার</span><strong>সক্রিয় (C-Band)</strong></div>
            <div class="stat-box"><span>গতিবেগ (Speed)</span><strong>৭.৫৮ কি.মি./সে.</strong></div>
            <div class="stat-box"><span>কক্ষপথ (Orbit)</span><strong>LEO (৫৫০ কি.মি.)</strong></div>
            <div class="stat-box"><span>অবস্থান (Location)</span><strong>বাংলাদেশ (২৪.৩°N)</strong></div>
            <div class="stat-box"><span>রাডার আপডেট</span><strong>৩০০ মিনিট পর</strong></div>
            <div class="stat-box"><span>বার্ন ডেডলাইন</span><strong>৮৪০ মিনিট বাকি</strong></div>
        </div>
    </section>

    <section id="cam-sec" class="card searchable">
        <h3>🔭 টেলিস্কোপ অ্যাক্সেস ও ক্যামেরা সেটিং</h3>
        <div class="controls">
            <button class="btn" onclick="document.getElementById('camView').innerText='🔭 অপটিক্যাল টেলিস্কোপ: ধ্বংসাবশেষ পরিষ্কার দেখা যাচ্ছে (40x জুম)'">টেলিস্কোপ</button>
            <button class="btn" onclick="document.getElementById('camView').innerText='🌡️ ইনফ্রারেড ক্যামেরা: তাপমাত্রা ও গতিপথ শনাক্ত হচ্ছে'">ইনফ্রারেড</button>
            <button class="btn" onclick="document.getElementById('camView').innerText='🌍 আর্থ ক্যামেরা: নিচে বঙ্গোপসাগর ও বাংলাদেশ দৃশ্যমান'">আর্থ ভিউ</button>
        </div>
        <div id="camView" class="view-screen">🔭 অপটিক্যাল টেলিস্কোপ: ধ্বংসাবশেষ পরিষ্কার দেখা যাচ্ছে (40x জুম)</div>
    </section>

    <section id="rec-sec" class="card searchable">
        <h3>📜 অতীত রেকর্ড (Past Records) ও নিউজ (News)</h3>
        <p style="font-size:0.9rem; margin-bottom:8px;"><strong>রেকর্ড:</strong> CDM-2026-710 (১,২০০ মিটার দূরত্ব - নিরাপদ), CDM-2026-502 (কক্ষপথ পরিবর্তন সফল)।</p>
        <p style="font-size:0.9rem; color:#94a3b8;"><strong>নিউজ:</strong> মেঘনা-স্যাট ১ নতুন রাডার ডেটা গ্রহণ করেছে এবং সৌর ঝড়ের প্রভাব স্বাভাবিক রয়েছে।</p>
    </section>

    <section id="ai-sec" class="card searchable">
        <h3>🤖 AI হেল্পলাইন (যেকোনো প্রশ্ন করুন)</h3>
        <div id="chatBox" class="chat-box"><div style="color:var(--cyan);"><strong>AI:</strong> হ্যালো! জ্বালানি, ঝুঁকি বা অবস্থান সম্পর্কে প্রশ্ন করুন।</div></div>
        <div style="display:flex; gap:5px;">
            <input type="text" id="chatIn" placeholder="এখানে লিখুন..." style="flex:1; padding:8px; border-radius:6px; border:1px solid #334155; background:#0f172a; color:#fff;">
            <button class="btn" onclick="askAI()">পাঠান</button>
        </div>
    </section>
</div>

<script>
function searchSite() {
    let q = document.getElementById('searchInput').value.toLowerCase();
    let res = document.getElementById('search-res');
    if(!q) { res.style.display='none'; return; }
    let found = [];
    document.querySelectorAll('.searchable').forEach(s => { if(s.innerText.toLowerCase().includes(q)) found.push(s.querySelector('h3').innerText); });
    res.style.display='block';
    res.innerHTML = found.length ? "<strong>🔍 পাওয়া গেছে:</strong> " + found.join(', ') : "<strong>🔍 কিছু পাওয়া যায়নি।</strong>";
}

