# Warriors-United-hub
THIS LINK IS FOR DISCORD LINK OR WHATAPPS GROUP ONLY
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Warriors United | Hub</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background-color: #080808;
            color: #fff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, #1a1a1a 0%, #000 100%);
            z-index: -1;
        }

        .container {
            width: 95%;
            max-width: 400px;
            text-align: center;
            padding: 40px 20px;
            background: rgba(255, 255, 255, 0.02);
            border-radius: 30px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(12px);
        }

        .logo {
            width: 120px;
            height: 120px;
            object-fit: cover;
            margin-bottom: 15px;
            border-radius: 50%;
            border: 2px solid #fff;
            box-shadow: 0 0 25px rgba(255, 255, 255, 0.15);
        }

        h1 {
            font-size: 1.7rem;
            letter-spacing: 4px;
            text-transform: uppercase;
            margin-bottom: 35px;
            font-weight: 900;
        }

        .link-card {
            display: block;
            background: #121212;
            color: #fff;
            text-decoration: none;
            padding: 18px;
            margin-bottom: 16px;
            border-radius: 14px;
            border: 1px solid #222;
            font-weight: bold;
            font-size: 1rem;
            transition: 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .whatsapp { background: #25D366; border: none; }
        .discord { background: #5865F2; border: none; }
        .origin-web { border: 1px solid #00d2ff; background: rgba(0, 210, 255, 0.05); color: #00d2ff; }

        .link-card:hover { transform: translateY(-5px); filter: brightness(1.2); }

        /* Terms & Privacy Styling */
        .footer-links {
            margin-top: 30px;
            font-size: 0.7rem;
            color: #555;
            letter-spacing: 1px;
        }

        .footer-links span {
            cursor: pointer;
            text-decoration: underline;
            margin: 0 10px;
        }

        .footer-links span:hover { color: #fff; }

        /* Simple Modal (Popup) */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            justify-content: center;
            align-items: center;
            z-index: 100;
            padding: 20px;
        }

        .modal-content {
            background: #111;
            padding: 25px;
            border-radius: 20px;
            max-width: 400px;
            text-align: left;
            border: 1px solid #333;
        }

        .modal-content h2 { font-size: 1.2rem; margin-bottom: 15px; color: #00d2ff; }
        .modal-content p { font-size: 0.8rem; line-height: 1.5; color: #aaa; margin-bottom: 20px; }
        .close-btn { background: #fff; color: #000; padding: 10px 20px; border-radius: 10px; border: none; font-weight: bold; cursor: pointer; }
    </style>
</head>
<body>

    <div class="container">
        <img src="https://images.unsplash.com/photo-1614850523296-d8c1af93d400?q=80&w=1000&auto=format&fit=crop" alt="Logo" class="logo">
        
        <h1>Warriors United</h1>

        <a href="https://chat.whatsapp.com/JXp5gphBAYaKoIasANZNfq" class="link-card whatsapp" target="_blank">JOIN WHATSAPP</a>
        <a href="https://discord.gg/Yf5NcDx3X" class="link-card discord" target="_blank">JOIN DISCORD</a>
        <a href="https://quandz24-ui.github.io/OriginWEB/" class="link-card origin-web" target="_blank">EXPLORE ORIGINWEB</a>

        <div class="footer-links">
            <span onclick="toggleModal()">Terms & Privacy</span>
        </div>

        <div class="footer-links" style="margin-top: 10px; opacity: 0.5;">
            MANAGED BY ALPHA &copy; 2026
        </div>
    </div>

    <div id="termsModal" class="modal">
        <div class="modal-content">
            <h2>Terms & Privacy</h2>
            <p>
                <b>1. Community:</b> By joining Warriors United, you agree to respect all members. No spamming or toxic behavior.<br><br>
                <b>2. Privacy:</b> We do not collect your personal data. External links (WhatsApp/Discord) have their own privacy policies.<br><br>
                <b>3. Content:</b> All project code shown is property of the developer.
            </p>
            <button class="close-btn" onclick="toggleModal()">Close</button>
        </div>
    </div>

    <script>
        function toggleModal() {
            const modal = document.getElementById('termsModal');
            modal.style.display = (modal.style.display === 'flex') ? 'none' : 'flex';
        }
    </script>
</body>
</html>
