
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KIZIZAAD | Blox Fruits Store</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#090711;--panel:#141020;--purple:#a855f7;--pink:#d946ef;--text:#f5efff;--muted:#a69bb8}
body{background:var(--bg);color:var(--text);font-family:Arial,sans-serif}
header{height:75px;padding:0 8%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #292039;background:#0d0a16;position:sticky;top:0;z-index:5}
.logo{font-size:25px;font-weight:900;color:#c084fc;letter-spacing:2px}
nav{display:flex;gap:25px}
nav a{color:#c9bed8;text-decoration:none;font-size:14px}
nav a:hover{color:#d946ef}
button{cursor:pointer;border:0;border-radius:9px;padding:12px 18px;font-weight:bold}
.primary{background:linear-gradient(100deg,#9333ea,#c026d3);color:white}
.outline{background:transparent;border:1px solid #9333ea;color:#d8b4fe}
.hero{padding:100px 8%;text-align:center;background:radial-gradient(ellipse at 50% 0%,#351451 0%,#100b1b 50%,#090711 80%)}
.tag{color:#d8b4fe;border:1px solid #7134a1;padding:8px 15px;border-radius:30px;display:inline-block;font-size:12px}
h1{font-size:clamp(40px,7vw,75px);margin:25px 0 15px;font-weight:900}
h1 span{color:#c084fc}
.hero p{color:var(--muted);line-height:1.7;max-width:550px;margin:0 auto 28px}
section{padding:65px 8%}
.section-title{text-align:center;font-size:30px;margin-bottom:12px}
.subtitle{text-align:center;color:var(--muted);margin-bottom:35px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:linear-gradient(145deg,#191329,#100d19);border:1px solid #302044;border-radius:15px;padding:25px;transition:.2s}
.card:hover{border-color:#a855f7;transform:translateY(-4px)}
.card .emoji{font-size:35px;margin-bottom:18px}
.card h3{margin-bottom:10px}
.card p{color:var(--muted);font-size:14px;line-height:1.6}
.price{font-size:23px;color:#d8b4fe;font-weight:bold;margin:18px 0}
.card button{width:100%}
.wallet{max-width:600px;margin:auto;text-align:center;background:#171126;border:1px solid #653a8a;border-radius:18px;padding:35px}
.balance{font-size:38px;color:#d8b4fe;margin:15px}
.notice{font-size:12px;color:#b9a9c9;margin-top:15px;line-height:1.6}
footer{text-align:center;padding:30px;border-top:1px solid #292039;color:#82768f;font-size:13px}
.modal{display:none;position:fixed;inset:0;background:#000b;z-index:10;align-items:center;justify-content:center;padding:20px}
.modal-box{background:#171126;border:1px solid #8b5cf6;border-radius:16px;padding:28px;width:min(400px,100%);text-align:center}
.modal-box input{width:100%;padding:13px;margin:15px 0;background:#0c0913;border:1px solid #49345f;border-radius:8px;color:white}
.modal-box button{margin:5px}
.close{float:right;background:none;color:white;font-size:20px;padding:0}
@media(max-width:600px){header{padding:0 5%}nav{gap:10px}nav a{font-size:12px}.hero{padding:75px 5%}section{padding:50px 5%}}
</style>
</head>
<body>

<header>
  <div class="logo">KIZIZAAD</div>
  <nav>
    <a href="#home">Trang chủ</a>
    <a href="#services">Dịch vụ</a>
    <a href="#wallet">Ví</a>
  </nav>
  <button class="outline" onclick="openModal()">Tài khoản</button>
</header>

<div class="hero" id="home">
  <span class="tag">BLOX FRUITS STORE</span>
  <h1>WELCOME TO <span>KIZIZAAD</span></h1>
  <p>Cửa hàng dịch vụ Blox Fruits. Giao diện hiện đại, thông tin dịch vụ rõ ràng và hỗ trợ khách hàng.</p>
  <a href="#services"><button class="primary">KHÁM PHÁ DỊCH VỤ</button></a>
</div>

<section id="services">
  <h2 class="section-title">DỊCH VỤ CỦA CHÚNG TÔI</h2>
  <p class="subtitle">Lựa chọn dịch vụ Blox Fruits phù hợp</p>
  <div class="grid">
    <div class="card">
      <div class="emoji">⚔️</div>
      <h3>LEVEL UP</h3>
      <p>Dịch vụ hỗ trợ lên cấp Blox Fruits.</p>
      <div class="price">Liên hệ</div>
      <button class="primary" onclick="contact()">ĐẶT DỊCH VỤ</button>
    </div>
    <div class="card">
      <div class="emoji">💎</div>
      <h3>FRAGMENTS</h3>
      <p>Thông tin dịch vụ hỗ trợ fragments.</p>
      <div class="price">Liên hệ</div>
      <button class="primary" onclick="contact()">ĐẶT DỊCH VỤ</button>
    </div>
    <div class="card">
      <div class="emoji">🐉</div>
      <h3>RACE V4</h3>
      <p>Thông tin hỗ trợ nhiệm vụ Race V4.</p>
      <div class="price">Liên hệ</div>
      <button class="primary" onclick="contact()">ĐẶT DỊCH VỤ</button>
    </div>
    <div class="card">
      <div class="emoji">🌟</div>
      <h3>OTHER SERVICES</h3>
      <p>Các dịch vụ Blox Fruits khác.</p>
      <div class="price">Liên hệ</div>
      <button class="primary" onclick="contact()">ĐẶT DỊCH VỤ</button>
    </div>
  </div>
</section>

<section id="wallet">
  <h2 class="section-title">KIZIZAAD WALLET</h2>
  <p class="subtitle">Khu vực ví thử nghiệm</p>
  <div class="wallet">
    <p>SỐ DƯ DEMO</p>
    <div class="balance">0 VNĐ</div>
    <button class="primary" onclick="recharge()">NẠP TIỀN</button>
    <p class="notice">Đây chỉ là giao diện minh họa. Số dư không phải tiền thật và chưa kết nối thanh toán.</p>
  </div>
</section>

<footer>
  <div class="logo">KIZIZAAD</div>
  <p style="margin-top:12px">Blox Fruits Services · © 2026 KIZIZAAD</p>
  <p style="margin-top:8px">Website độc lập, không liên kết chính thức với Roblox.</p>
</footer>

<div class="modal" id="modal">
  <div class="modal-box">
    <button class="close" onclick="closeModal()">✕</button>
    <h2>TÀI KHOẢN</h2>
    <p style="color:#b9a9c9;margin-top:12px">Tính năng tài khoản đang được phát triển.</p>
    <button class="primary" onclick="closeModal()">ĐÓNG</button>
  </div>
</div>

<script>
function openModal(){
  document.getElementById('modal').style.display='flex';
}
function closeModal(){
  document.getElementById('modal').style.display='none';
}
function contact(){
  alert('Vui lòng liên hệ quản trị viên để hỏi về dịch vụ.');
}
function recharge(){
  alert('Chức năng nạp tiền hiện đang ở chế độ DEMO. Chưa nhận hoặc xử lý thanh toán thật.');
}
</script>
</body>
</html>
