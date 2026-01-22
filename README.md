# sc-project
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TukangVoucher- Top-Up Game Mudah Dan Cepat !</title>
    <style>
        /* Reset dan Font */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Arial', sans-serif; background: linear-gradient(135deg, #007bff, #28a745); color: #fff; overflow-x: hidden; }
        h1, h2 { font-weight: bold; }
        
        /* Header */
        header { background: rgba(0, 0, 0, 0.8); padding: 10px 20px; position: fixed; width: 100%; top: 0; z-index: 10; }
        header .logo { font-size: 24px; color: #ffc107; }
        nav ul { list-style: none; display: flex; gap: 20px; }
        nav a { color: #fff; text-decoration: none; transition: color 0.3s; }
        nav a:hover { color: #ffc107; }
        
        /* Hero Section */
        .hero { height: 100vh; display: flex; align-items: center; justify-content: center; text-align: center; background: url('https://via.placeholder.com/1920x1080?text=Game+Hero+Image') no-repeat center/cover; position: relative; }
        .hero::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.5); }
        .hero-content { position: relative; z-index: 1; }
        .hero h1 { font-size: 48px; margin-bottom: 20px; animation: bounce 2s infinite; }
        .hero p { font-size: 20px; margin-bottom: 30px; }
        .btn { background: #ffc107; color: #000; padding: 15px 30px; text-decoration: none; border-radius: 50px; font-weight: bold; transition: transform 0.3s; }
        .btn:hover { transform: scale(1.1); }
        
        /* Section Game Populer */
        .games { padding: 80px 20px; background: #fff; color: #000; text-align: center; }
        .games h2 { margin-bottom: 40px; color: #007bff; }
        .game-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
        .game-card { background: #f8f9fa; border-radius: 10px; padding: 20px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); transition: transform 0.3s; }
        .game-card:hover { transform: translateY(-10px); }
        .game-card img { width: 100%; height: 150px; object-fit: cover; border-radius: 10px; }
        .game-card h3 { margin: 10px 0; }
        
        /* Testimonial */
        .testimonials { padding: 80px 20px; background: #28a745; text-align: center; }
        .testimonials h2 { margin-bottom: 40px; }
        .testimonial { background: rgba(255,255,255,0.1); padding: 20px; border-radius: 10px; margin: 20px auto; max-width: 600px; }
        .testimonial img { width: 50px; height: 50px; border-radius: 50%; margin-bottom: 10px; }
        
        /* Footer */
        footer { background: #000; padding: 20px; text-align: center; }
        footer a { color: #ffc107; margin: 0 10px; }
        
        /* Animasi */
        @keyframes bounce { 0%, 20%, 50%, 80%, 100% { transform: translateY(0); } 40% { transform: translateY(-10px); } 60% { transform: translateY(-5px); } }
        
        /* Responsivitas */
        @media (max-width: 768px) { .hero h1 { font-size: 32px; } .game-grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="logo">TukangVoucher </div>
        <nav>
            <ul>
                <li><a href="#hero">Beranda</a></li>
                <li><a href="#games">Game</a></li>
                <li><a href="#topup">Top-Up</a></li>
                <li><a href="#contact">Kontak</a></li>
            </ul>
        </nav>
    </header>
    
    <!-- Hero Section -->
    <section id="hero" class="hero">
        <div class="hero-content">
            <h1>Top-Up Cepat, Main Seru! 🚀</h1>
            <p>Isi ulang game favoritmu dalam hitungan detik. Mobile Legends, PUBG, Free Fire, dan banyak lagi!</p>
             </style>
</head>
<body>
         <!-- Tombol dengan direct link -->
    <button class="btn" onclick="goToLink('https://tukangvoucher.com/id')">Top-Up Sekarang</button>  <!-- Ganti URL target -->
    
    <script>
        function goToLink(url) {
            // Redirect direct ke URL saat button diklik
            window.location.href = url;
        }
    </script>

        </div>
    </section>
    
     <!-- Testimonials -->
    <section class="testimonials">
        <h2>Apa Kata Pemain Kami?</h2>
        <div class="testimonial">
            <img src="https://via.placeholder.com/50x50?text=Avatar" alt="name">
            <p>"Tukang Voucher super cepat! Saya top-up ML dalam 5 menit. Recommended! 😎"</p>
            <cite>- FunToDrive</cite>
        </div>
        <div class="testimonial">
            <img src="https://via.placeholder.com/50x50?text=Avatar" alt="User">
            <p>"Harga murah, proses mudah. Main PUBG jadi lebih seru! 🎉"</p>
            <cite>- FunPlayer</cite>
        </div>
    </section>
    
    <!-- Footer -->
    <footer>
        <p>&copy; 2023 Tukangvoucher. Semua hak dilindungi.</p>
        <a href="#">Facebook</a> | <a href="#">Instagram</a> | <a href="#">Twitter</a>
    </footer>
</body>
</html>
