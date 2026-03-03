<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>NANOSTORE • jualan premium</title>
    <!-- Font Awesome 5 (icons) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
        }
        body {
            background: linear-gradient(145deg, #0b0e18 0%, #1a1f2f 100%);
            min-height: 100vh;
            padding: 20px 16px 40px;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #e9f1ff;
        }
        .container {
            max-width: 800px;
            width: 100%;
        }
        /* header / avatar */
        .store-header {
            display: flex;
            align-items: center;
            gap: 16px;
            margin-bottom: 24px;
            background: rgba(10, 15, 30, 0.7);
            backdrop-filter: blur(12px);
            padding: 18px 20px;
            border-radius: 36px;
            border: 1px solid rgba(255, 215, 0, 0.2);
            box-shadow: 0 15px 30px -10px black;
        }
        .avatar-icon {
            width: 64px;
            height: 64px;
            background: linear-gradient(135deg, #f5b01b, #ffd966);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: #0a0f1a;
            font-weight: bold;
            box-shadow: 0 8px 18px #ffd96655;
        }
        .shop-name {
            font-size: 1.9rem;
            font-weight: 800;
            letter-spacing: 1px;
            background: linear-gradient(120deg, #ffd966, #ffb347);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1.2;
        }
        .shop-badge {
            background: #2a3145;
            padding: 6px 14px;
            border-radius: 40px;
            font-size: 0.9rem;
            color: #c0ccdc;
            display: inline-block;
            margin-top: 5px;
        }
        .shop-badge i {
            color: #ffd966;
            margin-right: 6px;
        }
        /* kartu produk */
        .section-title {
            font-size: 1.5rem;
            font-weight: 600;
            margin: 30px 0 16px 8px;
            border-left: 6px solid #ffc107;
            padding-left: 14px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .product-grid {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }
        .product-card {
            background: rgba(20, 26, 45, 0.8);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 200, 70, 0.15);
            border-radius: 28px;
            padding: 18px 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            transition: all 0.2s ease;
            box-shadow: 0 8px 20px rgba(0,0,0,0.6);
        }
        .product-card:hover {
            border-color: #ffc85b;
            background: #1d253b;
            transform: scale(1.01);
        }
        .product-info {
            display: flex;
            flex-direction: column;
            gap: 4px;
            flex: 2;
        }
        .product-title {
            font-size: 1.25rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
        }
        .product-title i {
            color: #ffc85b;
            width: 24px;
            font-size: 1.2rem;
        }
        .product-desc {
            font-size: 0.85rem;
            color: #b2c2dd;
            margin-left: 32px;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }
        .product-desc i {
            font-size: 0.7rem;
            color: #f9b81b;
        }
        .price-tag {
            background: #2f3a5c;
            padding: 12px 18px;
            border-radius: 40px;
            font-weight: 700;
            font-size: 1.25rem;
            color: #ffdb8e;
            box-shadow: inset 0 -3px 0 #0f1422;
            display: flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            margin-left: 10px;
        }
        .price-tag i {
            font-size: 1rem;
            color: #ffd966;
        }
        /* nomor dana & telegram */
        .contact-panel {
            margin-top: 40px;
            background: linear-gradient(115deg, #1c2338, #151c30);
            border-radius: 48px;
            padding: 28px 20px;
            border: 1px solid #f1c23240;
            box-shadow: 0 20px 30px -10px #00000080;
        }
        .contact-row {
            display: flex;
            align-items: center;
            gap: 16px;
            font-size: 1.3rem;
            padding: 12px 18px;
            background: #0b1020;
            border-radius: 60px;
            margin-bottom: 18px;
            word-break: break-word;
            flex-wrap: wrap;
        }
        .contact-row i {
            width: 44px;
            height: 44px;
            background: #008df8;
            border-radius: 50%;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: white;
        }
        .contact-row .dana-icon {
            background: #2ba86b; /* hijau dana */
        }
        .contact-row .tele-icon {
            background: #27a7e6; /* biru telegram */
        }
        .contact-value {
            font-weight: 600;
            font-size: 1.3rem;
            letter-spacing: 1px;
            color: white;
        }
        .contact-label {
            font-size: 0.95rem;
            color: #aabbdd;
            margin-left: auto;
            margin-right: 10px;
        }
        .copy-btn {
            background: #2f3a5c;
            border: none;
            color: #ffda8b;
            padding: 10px 18px;
            border-radius: 50px;
            font-weight: 500;
            cursor: pointer;
            transition: 0.15s;
            font-size: 1rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .copy-btn:hover {
            background: #3f4c77;
            color: white;
        }
        .footer-note {
            text-align: center;
            margin-top: 30px;
            color: #6b799b;
            font-size: 0.9rem;
        }
        /* messenger hint */
        .howto {
            background: #11192b;
            padding: 14px 20px;
            border-radius: 40px;
            margin: 10px 0 5px;
            font-size: 0.95rem;
            border: 1px dashed #ffc85b50;
        }
        .howto i {
            color: #ffd966;
            margin-right: 10px;
        }
        hr {
            border: 1px solid #293252;
            margin: 24px 0;
        }
        /* badge produk */
        .badge-new {
            background: #cf9d2e;
            color: #121725;
            font-size: 0.7rem;
            font-weight: 800;
            padding: 4px 8px;
            border-radius: 20px;
            text-transform: uppercase;
        }
        @media (max-width: 550px) {
            .product-card {
                flex-wrap: wrap;
                gap: 12px;
            }
            .price-tag {
                width: 100%;
                justify-content: center;
                margin-left: 0;
            }
            .contact-row {
                font-size: 1rem;
            }
            .contact-value {
                font-size: 1.1rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- header toko -->
        <div class="store-header">
            <div class="avatar-icon">
                <i class="fas fa-crown"></i>
            </div>
            <div>
                <div class="shop-name">NANOSTORE</div>
                <div class="shop-badge"><i class="fas fa-bolt"></i> PREMIUM DIGITAL • OPEN 24/7</div>
            </div>
        </div>

        <!-- daftar produk ( sesuai list ) -->
        <div class="section-title">
            <i class="fas fa-box-open" style="color:#ffc107;"></i> <span>PRODUK PREMIUM</span>
        </div>

        <div class="product-grid">
            <!-- Alight Motion premium 5k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fas fa-film"></i> Alight Motion Pro <span class="badge-new">PREMIUM</span></div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> Akun premium • akses fitur full</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 5.000</div>
            </div>
            <!-- Netflix Pro 30k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fab fa-netflix"></i> Netflix Pro (private)</div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> Akun premium 4K • sharing slot</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 30.000</div>
            </div>
            <!-- TikTok followers 100/6k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fab fa-tiktok"></i> Followers TikTok Indo</div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> 100 followers aktif • aman</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 6.000</div>
            </div>
            <!-- IG followers 100/8k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fab fa-instagram"></i> Followers Instagram</div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> 100 followers real • proses cepat</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 8.000</div>
            </div>
            <!-- Nokos Indonesia 6k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fas fa-sim-card"></i> Nokos (nomor kosong) Indonesia</div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> Buat OTP / verifikasi</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 6.000</div>
            </div>
            <!-- Nokos Philipina 7k -->
            <div class="product-card">
                <div class="product-info">
                    <div class="product-title"><i class="fas fa-globe-asia"></i> Nokos Philipina (PH)</div>
                    <div class="product-desc"><i class="fas fa-check-circle"></i> Nomor luar • OTP siap</div>
                </div>
                <div class="price-tag"><i class="fas fa-tag"></i> Rp 7.000</div>
            </div>
        </div>

        <!-- Cara order sederhana -->
        <div class="howto">
            <i class="fas fa-info-circle"></i> cara order: klik icon copy pada kontak, tempel ke DANA / Telegram, lalu kirim format: <strong>Nama produk + pembayaran</strong>
        </div>

        <!-- KONTAK DANA & TELEGRAM (sesuai permintaan) -->
        <div class="contact-panel">
            <div class="section-title" style="margin-top: 0; margin-bottom: 12px;">
                <i class="fas fa-credit-card"></i> <span>BAYAR & HUBUNGI</span>
            </div>
            <!-- Nomor DANA : 087886848583 -->
            <div class="contact-row">
                <i class="fas fa-money-bill-wave dana-icon"></i>
                <span class="contact-value">087886848583</span>
                <span class="contact-label">DANA</span>
                <button class="copy-btn" onclick="copyToClipboard('087886848583')"><i class="far fa-copy"></i> Copy</button>
            </div>
            <!-- Telegram @justnanoot -->
            <div class="contact-row">
                <i class="fab fa-telegram-plane tele-icon"></i>
                <span class="contact-value">@justnanoot</span>
                <span class="contact-label">Telegram</span>
                <button class="copy-btn" onclick="copyToClipboard('@justnanoot')"><i class="far fa-copy"></i> Copy</button>
            </div>

            <!-- Tampilan kedua info (opsional) -->
            <div style="display: flex; gap: 8px; justify-content: center; margin-top: 16px; flex-wrap: wrap;">
                <span style="background:#262f48; padding:8px 20px; border-radius: 40px;"><i class="fas fa-check-circle" style="color:#27e6a3;"></i> Pembayaran via DANA/OVO</span>
                <span style="background:#262f48; padding:8px 20px; border-radius: 40px;"><i class="fas fa-clock"></i> Respon cepat</span>
            </div>
        </div>

        <!-- pesan footer & transparansi -->
        <hr>
        <div class="footer-note">
            <i class="fas fa-shield-alt"></i> store aman • tersedia 24 jam • harga dapat berubah sewaktu-waktu<br>
            <span style="display: inline-block; margin-top: 12px;">🛒 NANOSTORE — jual apk premium & sosmed</span>
        </div>
    </div>

    <!-- fungsi copy pake clipboard API -->
    <script>
        function copyToClipboard(text) {
            // Bersihkan teks: jika text adalah "@justnanoot" atau nomor, salin raw
            let copyText = text;
            // Gunakan API clipboard modern
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(copyText).then(() => {
                    alert("✅ Berhasil disalin: " + copyText);
                }).catch(err => {
                    alert("❌ Gagal menyalin, silakan salin manual");
                });
            } else {
                // Fallback
                let textarea = document.createElement('textarea');
                textarea.value = copyText;
                document.body.appendChild(textarea);
                textarea.select();
                try {
                    document.execCommand('copy');
                    alert("✅ Tersalin: " + copyText);
                } catch (e) {
                    alert("❌ Tidak bisa menyalin, salin manual aja ya");
                }
                document.body.removeChild(textarea);
            }
        }
    </script>

    <!-- sedikit tambahan sentuhan interaksi -->
    <script>
        (function() {
            // tambah event biar makin mantap (optional)
            console.log("NANOSTORE siap melayani ✅");
        })();
    </script>
</body>
</html>
