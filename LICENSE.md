<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loja do Insano | Premium</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Oxanium:wght@400;600;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --neon-blue: #00f3ff;
            --neon-purple: #bc13fe;
            --neon-yellow: #fefe33;
            --neon-pink: #ff00ff;
            --bg-dark: #020205;
        }

        body, html {
            margin: 0; padding: 0;
            font-family: 'Oxanium', sans-serif;
            background-color: var(--bg-dark);
            color: white;
            overflow-x: hidden;
            cursor: pointer;
        }

        /* --- ANIMAÇÃO DE FUNDO --- */
        .bg-color-shift {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1;
            background: linear-gradient(45deg, #050505, #1a0a2e, #050505, #001a1a);
            background-size: 400% 400%;
            animation: gradientShift 12s ease infinite;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* --- AVISO BURLADOR --- */
        .anti-scam-banner {
            position: fixed; top: 15px; right: 15px;
            background: rgba(255, 0, 0, 0.3);
            border: 2px solid #ff0000;
            padding: 10px 15px; border-radius: 10px;
            color: #fff; font-size: 0.85rem; font-weight: 800;
            z-index: 1000; text-align: center;
            animation: blinkScam 1.2s infinite;
            box-shadow: 0 0 15px rgba(255, 0, 0, 0.6);
            text-transform: uppercase;
        }

        @keyframes blinkScam { 
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); border-color: #fff; }
        }

        .page-section {
            display: none; min-height: 100vh;
            flex-direction: column; align-items: center; justify-content: center;
            padding: 20px; animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .category-card, .product-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(8px);
            border: 2px solid var(--neon-blue);
            border-radius: 20px; padding: 30px;
            transition: 0.3s; text-align: center;
        }

        .btn-buy {
            background: linear-gradient(45deg, var(--neon-purple), var(--neon-blue));
            border: none; color: white; padding: 15px; width: 100%;
            border-radius: 10px; cursor: pointer; font-weight: bold;
            text-transform: uppercase;
        }

        .price { font-size: 2.2rem; color: var(--neon-yellow); font-weight: 800; margin: 15px 0; }
        
        .btn-back {
            background: rgba(255,255,255,0.1); border: 1px solid #444; color: #fff;
            padding: 12px 30px; border-radius: 10px; cursor: pointer; 
            margin-top: 30px; font-weight: bold; transition: 0.3s;
        }

        .hero-title { font-size: 3.5rem; font-weight: 800; margin-bottom: 20px; text-shadow: 0 0 20px var(--neon-blue); }
        
        /* Estilo para números de pagamento */
        .pay-number-box {
            margin-bottom: 15px;
            border-bottom: 1px solid #333;
            padding-bottom: 10px;
        }
        .pay-label { color: #aaa; font-size: 0.9rem; }
        .pay-num { font-size: 1.5rem; letter-spacing: 1px; }
    </style>
</head>
<body onclick="playBooyahOnce()">

    <div class="bg-color-shift"></div>

    <audio id="snd-booyah" src="https://www.myinstants.com/media/sounds/booyah-free-fire.mp3"></audio>
    <audio id="snd-click" src="https://www.myinstants.com/media/sounds/free-fire-click.mp3"></audio>

    <div class="anti-scam-banner">
        ⚠️ TODOS SÃO BURLADORES<br>RECARREGA APENAS COM O INSANO
    </div>

    <section id="home-page" class="page-section" style="display: flex;">
        <h1 class="hero-title">LOJA DO INSANO</h1>
        <p style="color: var(--neon-blue); letter-spacing: 3px; font-weight: bold; margin-bottom: 40px;">RECUPERE SEU BRILHO NO CAMPO</p>
        <button class="btn-buy" style="width: auto; padding: 20px 60px; font-size: 1.2rem;" onclick="showPage('menu-page')">ACESSAR CATÁLOGO</button>
    </section>

    <section id="menu-page" class="page-section">
        <h2 style="margin-bottom: 40px;">Escolha o Tipo de Recarga</h2>
        <div style="display: flex; gap: 25px; flex-wrap: wrap; justify-content: center;">
            <div class="category-card" onclick="showPage('direct-page')" style="width: 280px; cursor: pointer;">
                <i class="fa-solid fa-bolt" style="font-size: 3.5rem; color: var(--neon-blue); margin-bottom: 15px;"></i>
                <h3>RECARGA DIRECTA</h3>
            </div>
            <div class="category-card" onclick="showPage('subs-page')" style="width: 280px; cursor: pointer; border-color: var(--neon-pink);">
                <i class="fa-solid fa-crown" style="font-size: 3.5rem; color: var(--neon-pink); margin-bottom: 15px;"></i>
                <h3>ASSINATURAS & PASSES</h3>
            </div>
        </div>
        <button class="btn-back" onclick="showPage('home-page')">Sair da Loja</button>
    </section>

    <section id="direct-page" class="page-section">
        <h2 style="color: var(--neon-blue);">Diamantes Directos</h2>
        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; width: 100%; max-width: 1100px; margin-top: 20px;">
            <div class="product-card"><h3>110 💎</h3><div class="price">65 MT</div><button class="btn-buy" onclick="openPay('110 💎 Directos', 65)">Comprar</button></div>
            <div class="product-card"><h3>231 💎</h3><div class="price">125 MT</div><button class="btn-buy" onclick="openPay('231 💎 Directos', 125)">Comprar</button></div>
            <div class="product-card"><h3>583 💎</h3><div class="price">235 MT</div><button class="btn-buy" onclick="openPay('583 💎 Directos', 235)">Comprar</button></div>
            <div class="product-card"><h3>1.118 💎</h3><div class="price">375 MT</div><button class="btn-buy" onclick="openPay('1.118 💎 Directos', 375)">Comprar</button></div>
            <div class="product-card"><h3>1.600 💎</h3><div class="price">465 MT</div><button class="btn-buy" onclick="openPay('1.600 💎 Directos', 465)">Comprar</button></div>
            <div class="product-card"><h3>2.240 💎</h3><div class="price">600 MT</div><button class="btn-buy" onclick="openPay('2.240 💎 Directos', 600)">Comprar</button></div>
        </div>
        <button class="btn-back" onclick="showPage('menu-page')">Voltar ao Menu</button>
    </section>

    <section id="subs-page" class="page-section">
        <h2 style="color: var(--neon-pink);">Vip & Passe Booyah</h2>
        <div style="display: flex; gap: 25px; flex-wrap: wrap; justify-content: center; margin-top: 20px;">
            <div class="product-card" style="border-color: var(--neon-yellow); width: 280px;">
                <h3 style="color: var(--neon-yellow);">PASSE BOOYAH</h3>
                <div class="price">100 MT</div>
                <button class="btn-buy" style="background: var(--neon-yellow); color: #000;" onclick="openPay('Passe Booyah', 100)">Comprar</button>
            </div>
            <div class="product-card" style="width: 280px; border-color: var(--neon-blue);">
                <h3 style="color: var(--neon-blue);">SEMANAL</h3>
                <p>450 Diamantes</p>
                <div class="price">150 MT</div>
                <button class="btn-buy" onclick="openPay('Assinatura Semanal', 150)">Assinar</button>
            </div>
            <div class="product-card" style="width: 280px; border-color: var(--neon-pink);">
                <h3 style="color: var(--neon-pink);">MENSAL</h3>
                <p>2600 Diamantes</p>
                <div class="price">500 MT</div>
                <button class="btn-buy" style="background: var(--neon-pink);" onclick="openPay('Assinatura Mensal', 500)">Assinar</button>
            </div>
        </div>
        <button class="btn-back" onclick="showPage('menu-page')">Voltar ao Menu</button>
    </section>

    <div id="payment-modal" style="display:none; position:fixed; inset:0; background:rgba(0,0,0,0.95); justify-content:center; align-items:center; z-index:2000;">
        <div style="background:#0a0a0f; padding:40px; border-radius:25px; text-align:center; border:2px solid var(--neon-blue); width:90%; max-width:400px;">
            <h2 id="item-title" style="color: var(--neon-blue);"></h2>
            <p style="color: #fff; margin-bottom: 20px;">Faça o pagamento para:</p>
            
            <div style="background: #111; padding: 20px; border-radius: 15px; margin: 20px 0; text-align: left;">
                
                <div class="pay-number-box">
                    <span class="pay-label">M-Pesa (Vodacom)</span><br>
                    <strong class="pay-num" style="color: #ff0000;">847898392</strong>
                </div>

                <div style="margin-top: 10px;">
                    <span class="pay-label">e-Mola (Movitel)</span><br>
                    <strong class="pay-num" style="color: var(--neon-yellow);">864490227</strong>
                </div>

            </div>

            <button class="btn-buy" id="btn-whats" style="background:#25d366;">Confirmar no WhatsApp</button>
            <p onclick="document.getElementById('payment-modal').style.display='none'" style="cursor:pointer; margin-top:25px; color:#444;">[ CANCELAR ]</p>
        </div>
    </div>

    <script>
        let booyahPlayed = false;

        function playBooyahOnce() {
            if (!booyahPlayed) {
                document.getElementById('snd-booyah').play().catch(e => console.log("Aguardando interação"));
                booyahPlayed = true;
            }
        }

        function showPage(id) {
            document.getElementById('snd-click').play();
            document.querySelectorAll('.page-section').forEach(s => s.style.display = 'none');
            document.getElementById(id).style.display = 'flex';
            window.scrollTo(0,0);
        }

        function openPay(item, valor) {
            document.getElementById('snd-click').play();
            document.getElementById('item-title').innerText = item;
            document.getElementById('payment-modal').style.display = 'flex';
            document.getElementById('btn-whats').onclick = function() {
                // Envia para o número 86 (Insano)
                const msg = encodeURIComponent(`*LOJA DO INSANO*\n\n💎 Produto: ${item}\n💰 Valor: ${valor} MT\n\nPagamento já efectuado.`);
                window.open(`https://wa.me/258864490227?text=${msg}`);
            }
        }
    </script>
</body>
</html>
