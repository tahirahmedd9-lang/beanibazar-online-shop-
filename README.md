# beanibazar-online-shop-
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>বিয়ানীবাজার অনলাইন শপ</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --bg-blue: #1565C0; 
            --text-white: #ffffff;
            --buy-yellow: #FFD600; /* হলুদ বাটন কালার */
            --nav-blue: #0D47A1;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: var(--bg-blue);
            color: var(--text-white);
        }

        header {
            padding: 20px 10px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 26px;
            text-transform: lowercase;
            font-weight: bold;
        }

        /* Page Display Logic */
        .page {
            display: none;
            padding-bottom: 100px;
        }

        .active { display: block; }

        .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            border-top: 1px solid rgba(255,255,255,0.3);
        }

        /* Card Design */
        .card {
            border: 1px solid rgba(255,255,255,0.2);
            padding: 15px 5px;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
        }

        .card img {
            width: 85%;
            height: 110px;
            object-fit: contain;
            background: white; 
            border-radius: 8px;
            border: 2px solid #000;
            margin-bottom: 8px;
        }

        .card h3 { font-size: 13px; margin: 5px 0; text-transform: uppercase; letter-spacing: 0.5px; }
        .bn-title { font-size: 16px; margin-bottom: 3px; font-weight: bold;}
        .price { font-size: 13px; margin-bottom: 10px; opacity: 0.9; }

        /* Yellow Buy Button */
        .buy-now-btn {
            background-color: var(--buy-yellow);
            color: #000;
            padding: 6px 18px;
            border-radius: 20px;
            text-decoration: none;
            font-size: 12px;
            font-weight: bold;
            border: 1px solid #000;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            transition: 0.2s;
        }

        .buy-now-btn:active { transform: scale(0.9); }

        .special-note {
            grid-column: span 2;
            padding: 20px;
            font-size: 13px;
            line-height: 1.6;
            background: rgba(0,0,0,0.1);
            border-top: 1px solid rgba(255,255,255,0.3);
        }

        /* Bottom Navigation */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            width: 100%;
            background: var(--nav-blue);
            display: flex;
            justify-content: space-around;
            padding: 12px 0;
            border-top: 1px solid white;
            z-index: 1000;
        }

        .nav-item { color: rgba(255,255,255,0.7); text-decoration: none; font-size: 12px; text-align: center; cursor: pointer; flex: 1; }
        .nav-item.active-nav { color: #fff; font-weight: bold; }
        .nav-item i { display: block; font-size: 20px; margin-bottom: 3px; }

        /* Empty States */
        .empty-state { text-align: center; padding-top: 100px; }
    </style>
</head>
<body>

<header>
    <h1>beanibazar online shop</h1>
</header>

<div id="home" class="page active">
    <div class="container">
        
        <div class="card">
            <img src="https://via.placeholder.com/150?text=UNO" alt="UNO">
            <h3>UNO CARD</h3>
            <div class="bn-title">ইউনো কার্ড</div>
            <div class="price">price.... 120 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=LED+Strip" alt="LED Strip">
            <h3>LED STRIP LIGHT</h3>
            <div class="bn-title">স্ট্রিপ লাইট</div>
            <div class="price">price.... 320 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=String+Light" alt="String Light">
            <h3>LED STRING LIGHTS</h3>
            <div class="bn-title">মরিচ লাইট</div>
            <div class="price">price.... 400 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Mystery+Box" alt="Mystery Box">
            <h3>MYSTERY BOX</h3>
            <div class="bn-title">মিষ্ট্রি বক্স</div>
            <div class="price">price.... 150 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Sticker" alt="Sticker">
            <h3>STICKER</h3>
            <div class="bn-title">স্টিকার</div>
            <div class="price">price.... 15/20 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Pen" alt="Pen">
            <h3>PEN</h3>
            <div class="bn-title">কলম</div>
            <div class="price">price.... 7 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Fevicol" alt="Fevicol">
            <h3>FEVICOL</h3>
            <div class="bn-title">ফেভিকল</div>
            <div class="price">price.... 30 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Sticky+Notes" alt="Sticky Notes">
            <h3>STICKY NOTES</h3>
            <div class="bn-title">স্টিকি নোটস</div>
            <div class="price">price.... 60 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=LED" alt="LED">
            <h3>LED LIGHT</h3>
            <div class="bn-title">এলইডি</div>
            <div class="price">price.... 3 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Tape" alt="Tape">
            <h3>ELECTRICAL TAPE</h3>
            <div class="bn-title">ইনসুলেশন টেপ</div>
            <div class="price">price.... 25 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Glue+Stick" alt="Glue Stick">
            <h3>GLUE STICK</h3>
            <div class="bn-title">গ্লু স্টিক</div>
            <div class="price">price.... 20 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Switch" alt="Switch">
            <h3>ROCKER SWITCH</h3>
            <div class="bn-title">সুইচ</div>
            <div class="price">price.... 8 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150?text=Motor" alt="Motor">
            <h3>DC MOTOR</h3>
            <div class="bn-title">ডিসি মোটর</div>
            <div class="price">price.... 30/35 tk</div>
            <a href="#" class="buy-now-btn">কিনুন | BUY</a>
        </div>

        <div class="card" style="background: rgba(255,255,255,0.1);">
            <div style="font-size: 11px; margin-bottom: 5px; color: #FFEB3B;">Special Combo</div>
            <div style="font-size: 14px; font-weight: bold;">মোটর, ১০পিস লাইট, টেপ ১পিস</div>
            <div class="price">কম্বো মাত্র ৬০ টাকা</div>
            <a href="#" class="buy-now-btn" style="background: #E64A19; color: white;">কিনুন | BUY</a>
        </div>

        <div class="special-note">
            আপনাদের সামনে যে গুলো পাবলিশ করা হবে সেগুলো ছাড়া অন্য কিছু আমাদের কাছে পাবেন না..! <br>
            <b>বিয়ানীবাজার অনলাইন সপ আপনার পাশে আছে সব সময়</b> <br>
            বিয়ানীবাজার, সিলেট
        </div>
    </div>
</div>

<div id="orders" class="page">
    <div class="empty-state">
        <i class="fas fa-shopping-bag" style="font-size: 50px; margin-bottom: 10px;"></i>
        <h2>আপনার অর্ডারসমূহ</h2>
        <p>এখনো কোনো অর্ডার করা হয়নি।</p>
    </div>
</div>

<div id="profile" class="page">
    <div class="empty-state">
        <i class="fas fa-user-circle" style="font-size: 60px; margin-bottom: 10px;"></i>
        <h2>প্রোফাইল</h2>
        <p>নাম: ইউজার</p>
        <p>লোকেশন: বিয়ানীবাজার, সিলেট</p>
    </div>
</div>

<nav class="bottom-nav">
    <div class="nav-item active-nav" onclick="showPage('home', this)">
        <i class="fas fa-home"></i>Home
    </div>
    <div class="nav-item" onclick="showPage('orders', this)">
        <i class="fas fa-shopping-bag"></i>Orders
    </div>
    <div class="nav-item" onclick="showPage('profile', this)">
        <i class="fas fa-user"></i>Profile
    </div>
</nav>

<script>
    function showPage(pageId, element) {
        // সব পেজ লুকানো
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        // কাঙ্ক্ষিত পেজ দেখানো
        document.getElementById(pageId).classList.add('active');

        // নেভিগেশন আইকন আপডেট
        document.querySelectorAll('.nav-item').forEach(nav => nav.classList.remove('active-nav'));
        element.classList.add('active-nav');

        window.scrollTo(0,0);
    }
</script>

</body>
</html>
