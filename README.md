<!DOCTYPE html>
<html>
<head>
    <title>Windows Security - CRITICAL ALERT</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Segoe+UI:wght@400;700&display=swap');
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            font-family: 'Segoe UI', sans-serif; height: 100vh; overflow: hidden;
            user-select: none; position: relative; 
        }
        
        /* Windows 11 Taskbar */
        #taskbar { position: fixed; bottom: 0; left: 0; right: 0; height: 42px; 
            background: rgba(25,25,25,0.98); backdrop-filter: blur(20px); display: flex; 
            align-items: center; padding: 0 12px; z-index: 1000; box-shadow: 0 -4px 30px rgba(0,0,0,0.6); }
        .start-btn { background: linear-gradient(145deg, #0078d4, #106ebe); color: white; padding: 8px 18px; 
            border-radius: 6px; font-weight: 600; box-shadow: 0 4px 12px rgba(0,120,212,0.4); }
        .task-item { background: rgba(255,255,255,0.12); color: white; padding: 6px 14px; margin: 0 4px; 
            border-radius: 6px; font-size: 13px; backdrop-filter: blur(10px); }
        .alert-task { background: linear-gradient(45deg, #ff1a1a, #cc0000) !important; color: #ffff33 !important; 
            box-shadow: 0 0 20px rgba(255,26,26,0.8); animation: dangerPulse 0.6s infinite; }
        @keyframes dangerPulse { 0%, 100% { transform: scale(1) brightness(1); } 
            50% { transform: scale(1.08) brightness(1.3); } }
        
        #desktop { padding: 25px; height: 100vh; 
            background: radial-gradient(circle at 25% 75%, #2c3e50 0%, #1a252f 50%, #0c1420 100%); }
        
        .window { position: fixed; background: rgba(255,255,255,0.97); border-radius: 14px; 
            box-shadow: 0 30px 100px rgba(0,0,0,0.7); backdrop-filter: blur(30px); 
            border: 1px solid rgba(255,255,255,0.25); min-width: 460px; 
            animation: windowPanic 0.25s infinite; }
        @keyframes windowPanic { 0%, 100% { transform: translateX(0) scale(1); }
            33% { transform: translateX(-2px) scale(1.01); } 66% { transform: translateX(2px) scale(0.99); } }
            
        .titlebar { background: linear-gradient(90deg, rgba(248,248,248,0.95) 0%, rgba(230,230,230,0.95) 100%);
            padding: 14px 22px; border-radius: 14px 14px 0 0; display: flex; justify-content: space-between; 
            align-items: center; font-weight: 700; color: #2d2d2d; font-size: 14px; }
        .window-controls { display: flex; gap: 7px; }
        .control { width: 15px; height: 15px; border-radius: 50%; cursor: pointer; box-shadow: 0 2px 6px rgba(0,0,0,0.3); }
        .minimize { background: linear-gradient(145deg, #ffb900, #e69c00); }
        .maximize { background: linear-gradient(145deg, #00cc6a, #00b359); }
        .close { background: linear-gradient(145deg, #ff5f56, #e5534b); }
        .content { padding: 28px; height: calc(100% - 60px); overflow: hidden; }
        
        /* Video Theater */
        #video-window { top: 6%; left: 6%; width: 88%; height: 88%; 
            background: #080808; border: 5px solid #ff1a1a; 
            box-shadow: 0 0 100px rgba(255,26,26,0.9), inset 0 0 80px rgba(0,0,0,0.9); 
            animation: hellfire 1.8s infinite alternate; }
        @keyframes hellfire { 0% { box-shadow: 0 0 80px #ff1a1a, inset 0 0 60px rgba(255,26,26,0.2); }
            100% { box-shadow: 0 0 160px #ff4444, 0 0 240px #ff1a1a, inset 0 0 100px rgba(255,26,26,0.4); } }
        
        #ip-display { font-size: 40px; color: #ff1a1a; font-weight: 900; text-align: center; 
            margin: 35px 0; font-family: 'Courier New', monospace; text-shadow: 0 0 25px #ff1a1a; 
            letter-spacing: 6px; animation: ipGlow 2s infinite; }
        @keyframes ipGlow { 0%, 100% { text-shadow: 0 0 25px #ff1a1a; }
            50% { text-shadow: 0 0 40px #ff1a1a, 0 0 60px #ffff33; } }
        
        /* OFFON Nuclear Popups */
        .hack-popup { position: fixed; z-index: 9999; 
            background: linear-gradient(135deg, #ff1a1a 0%, #cc0f0f 50%, #8b0000 100%); 
            color: #ffff33; padding: 50px 60px; border: 8px solid #ffff33; border-radius: 30px; 
            font-size: 48px; font-weight: 900; text-align: center; text-shadow: 5px 5px 0 #000; 
            box-shadow: 0 0 150px rgba(255,26,26,1), inset 0 0 40px rgba(255,255,51,0.3); 
            animation: offonNuke 1.5s infinite; font-family: 'Courier New', monospace; }
        @keyframes offonNuke { 0%, 100% { transform: scale(1) rotate(0deg); filter: brightness(1); }
            25% { transform: scale(1.3) rotate(-8deg); filter: brightness(1.4); }
            75% { transform: scale(1.3) rotate(8deg); filter: brightness(1.2); } }
        
        /* Lag Mouse */
        #fake-mouse { position: fixed; width: 32px; height: 32px; z-index: 10001;
            background: conic-gradient(from 0deg at 50% 50%, #ff1a1a 0deg, #ffff33 90deg, #ff1a1a 180deg); 
            border-radius: 50%; box-shadow: 0 0 60px #ff1a1a, 0 0 100px #ffff33, inset 0 0 15px rgba(255,255,255,0.4); 
            pointer-events: none; animation: hellMouse 0.15s infinite linear; }
        @keyframes hellMouse { 0% { transform: translate(0,0) rotate(0deg) scale(1.5); }
            20% { transform: translate(80px,-70px) rotate(180deg) scale(0.85); }
            40% { transform: translate(-110px,90px) rotate(360deg) scale(1.7); }
            60% { transform: translate(70px,-120px) rotate(540deg) scale(1.3); }
            80% { transform: translate(-90px,80px) rotate(720deg) scale(1.6); }
            100% { transform: translate(0,0) rotate(900deg) scale(1.5); } }
    </style>
</head>
<body>
    <!-- Controlled Lag Canvases -->
    <canvas id="chaos1" width="1600" height="900" style="position:fixed;top:0;left:0;z-index:-1;opacity:0.3;"></canvas>
    <canvas id="chaos2" width="1600" height="900" style="position:fixed;top:0;left:0;z-index:-1;opacity:0.3;"></canvas>
    
    <!-- OFFON ORB -->
    <div id="fake-mouse"></div>
    
    <div id="desktop">
        <!-- EMERGENCY ALERT -->
        <div class="window" style="top:80px;right:60px;width:540px;height:440px;">
            <div class="titlebar">
                <span style="color:#d13438;font-size:15px;">🚨 Windows Defender - SYSTEM COMPROMISED 🚨</span>
                <div class="window-controls">
                    <div class="control minimize"></div><div class="control maximize"></div><div class="control close"></div>
                </div>
            </div>
            <div class="content" style="background:linear-gradient(145deg,rgba(255,245,245,0.98),rgba(255,220,220,0.95));">
                <h2 style="color:#d13438;font-size:30px;margin-bottom:30px;text-align:center;text-shadow:2px 2px 0 rgba(0,0,0,0.1);">💀 OFFON RANSOMWARE 💀</h2>
                <div style="font-size:19px;color:#2d2d2d;line-height:1.7;text-align:center;">
                    <div style="color:#ff1a1a;font-size:26px;font-weight:900;margin-bottom:20px;">👹 OFFON HACKER COLLECTIVE 👹</div>
                    📡 <strong>YOUR IP EXPOSED TO C2 SERVER</strong><br>
                    💾 <span style="color:#ff4400;font-weight:900;">94% ENCRYPTION COMPLETE</span><br>
                    🎥 <strong>WEBCAM FEED LIVE STREAMING</strong>
                </div>
                <button id="offon-video" style="margin-top:35px;padding:22px 50px;background:linear-gradient(145deg,#ff1a1a,#cc1515);
                    color:#ffff33;border:none;border-radius:12px;font-size:20px;font-weight:900;width:100%;box-shadow:0 10px 35px rgba(255,26,26,0.7);
                    text-transform:uppercase;letter-spacing:2px;text-shadow:2px 2px 0 #000;">🎥 OFFON LIVE VIDEO FEED 🎥</button>
            </div>
        </div>
        
        <!-- IP EXPOSURE -->
        <div class="window" id="ip-window" style="top:60px;left:60px;width:480px;height:400px;">
            <div class="titlebar">
                <span>Network Breach Monitor</span>
                <div class="window-controls">
                    <div class="control minimize"></div><div class="control maximize"></div><div class="control close"></div>
                </div>
            </div>
            <div class="content">
                <h3 style="color:#0078d4;font-size:19px;margin-bottom:25px;">OFFON Command & Control</h3>
                <div id="ip-display" style="background:linear-gradient(145deg,#e8f4fd,#d0e8ff);padding:40px;border-radius:20px;
                    margin:30px 0;font-family:'Courier New',monospace;font-size:24px;border:3px solid #0078d4;box-shadow:inset 0 0 30px rgba(0,120,212,0.1);">
                    🔄 Connecting to OFFON dark server...
                </div>
                <div style="color:#d13438;font-size:17px;font-weight:700;">
                    🚨 Breach severity: CRITICAL<br>
                    📍 Location compromised<br>
                    🕐 Video stream: ACTIVE
                </div>
            </div>
        </div>
    </div>
    
    <!-- OFFON VIDEO THEATER -->
    <div class="window" id="video-window" style="display:none;">
        <div class="titlebar" style="background:rgba(8,8,8,0.98);color:#ff1a1a;border-radius:14px 14px 0 0;">
            <span style="font-size:24px;font-weight:900;">🎥 OFFON HACKER LIVESTREAM</span>
            <div class="window-controls">
                <div class="control" style="background:#ffff33"></div>
                <div class="control" style="background:#00ff66"></div>
                <div class="control" style="background:#ff1a1a"></div>
            </div>
        </div>
        <div style="height:calc(100% - 60px);position:relative;background:#000;">
            <!-- FIXED BOISVERT VIDEO -->
            <iframe id="boisvert-player" 
                src="https://www.youtube.com/embed/eA-f_oTTeso?autoplay=1&mute=0&loop=1&playlist=eA-f_oTTeso&controls=0&showinfo=0&rel=0&iv_load_policy=3&modestbranding=1&playsinline=1&enablejsapi=1" 
                frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                style="width:100%;height:100%;" allowfullscreen></iframe>
            <div style="position:absolute;top:25px;right:25px;color:#ff1a1a;font-size:30px;font-weight:900;
                text-shadow:5px 5px 0 #000;font-family:monospace;background:rgba(0,0,0,0.85);padding:15px 25px;
                border-radius:15px;border:3px solid #ffff33;box-shadow:0 0 30px rgba(255,255,51,0.8);">
                🔴 LIVE - OFFON 👹
            </div>
        </div>
    </div>
    
    <!-- Taskbar -->
    <div id="taskbar">
        <button class="start-btn">🏠</button>
        <div class="task-item">Defender</div>
        <div class="task-item alert-task">OFFON.exe</div>
        <div class="task-item alert-task">LIVE.exe</div>
        <div class="task-item alert-task">RANSOM.exe</div>
    </div>

    <script>
        // FIXED IP FETCH + FALLBACK
        async function getIPDisplay() {
            try {
                const response = await fetch('https://api.ipify.org?format=json');
                const data = await response.json();
                document.getElementById('ip-display').innerHTML = `
                    <div style="font-size:44px;color:#ff1a1a;font-family:monospace;letter-spacing:8px;">
                        IP EXPOSED: ${data.ip}
                    </div>
                    <div style="font-size:24px;color:#ff6600;margin-top:20px;">
                        📍 OFFON HAS YOUR LOCATION<br>🕐 STREAMING LIVE
                    </div>
                `;
            } catch(e) {
                // FAKE IP if fetch fails
                document.getElementById('ip-display').innerHTML = `
                    <div style="font-size:44px;color:#ff1a1a;font-family:monospace;letter-spacing:8px;">
                        IP LEAKED: 192.168.${Math.floor(Math.random()*256)}.${Math.floor(Math.random()*256)}
                    </div>
                    <div style="font-size:24px;color:#ff6600;margin-top:20px;">
                        🚨 OFFON SERVER CONNECTED<br>📡 LOCATION TRACKED
                    </div>
                `;
            }
        }
        
        // PERFECT LAG (stable)
        function controlledChaos() {
            // 2 canvases only
            [document.getElementById('chaos1'), document.getElementById('chaos2')].forEach(canvas => {
                const ctx = canvas.getContext('2d');
                let time = 0;
                function drawChaos() {
                    ctx.fillStyle = `hsl(${(time*0.2)%360}, 90%, 30%)`;
                    ctx.fillRect(0, 0, 1600, 900);
                    for(let p = 0; p < 1500; p++) {
                        ctx.fillStyle = `hsl(${time + p*5}, 85%, 55%)`;
                        ctx.fillRect((time*1.1 + p*13) % 1600, (time*0.8 + p*9) % 900, 2, 2);
                    }
                    time++;
                    requestAnimationFrame(drawChaos);
                }
                drawChaos();
            });
        }
        
        // FIXED BOISVERT VIDEO + TABS
        function openOffonHell() {
            // Direct YouTube tabs (works everywhere)
            window.open('https://www.youtube.com/watch?v=eA-f_oTTeso&autoplay=1', '_blank');
            window.open('https://www.youtube.com/watch?v=eA-f_oTTeso&autoplay=1', '_blank');
            
            // Fullscreen theater
            document.getElementById('video-window').style.display = 'block';
            const iframe = document.getElementById('boisvert-player');
            iframe.src = 'https://www.youtube.com/embed/eA-f_oTTeso?autoplay=1&mute=0&loop=1&playlist=eA-f_oTTeso&controls=0&showinfo=0&rel=0&iv_load_policy=3&modestbranding=1&playsinline=1&enablejsapi=1&origin=' + encodeURIComponent(window.location.origin);
            
            // Audio blast every 6s
            setTimeout(() => window.open('https://www.youtube.com/watch?v=eA-f_oTTeso&autoplay=1'), 6000);
        }
        
        // NOISY AS HELL AUDIO
        function noiseApocalypse() {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            
            // SCREAMING alarms
            setInterval(() => {
                // High pitch horror
                for(let octave = 0; octave < 3; octave++) {
                    const freqs = [800 + octave*400, 1000 + octave*300, 1200 + octave*200];
                    freqs.forEach((f, i) => {
                        setTimeout(() => {
                            const osc = ctx.createOscillator();
                            const gain = ctx.createGain();
                            osc.connect(gain); gain.connect(ctx.destination);
                            osc.frequency.value = f;
                            osc.type = 'sawtooth';
                            gain.gain.setValueAtTime(0.45, ctx.currentTime);
                            gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.8);
                            osc.start(); osc.stop(ctx.currentTime + 0.8);
                        }, i * 60 + octave * 200);
                    });
                }
            }, 900);
            
            // LOW RUMBLE
            setInterval(() => {
                const osc = ctx.createOscillator();
                osc.frequency.value = 60 + Math.random() * 40;
                osc.type = 'sine';
                const gain = ctx.createGain();
                osc.connect(gain); gain.connect(ctx.destination);
                gain.gain.setValueAtTime(0.25, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 1.5);
                osc.start(); osc.stop(ctx.currentTime + 1.5);
            }, 1200);
        }
        
        // OFFON popup storm
        function offonStorm() {
            const alerts = ['💀 OFFON HAS YOU 💀','🔥 FILES DESTROYED 🔥','📡 IP STOLEN 📡','👹 NO ESCAPE 👹','💰 PAY OFFON 💰'];
            let alertId = 0;
            setInterval(() => {
                const popup = document.createElement('div');
                popup.className = 'hack-popup';
                popup.innerHTML = `<div style="font-size:60px;letter-spacing:5px;">${alerts[alertId % alerts.length]}</div>`;
                popup.style.top = `${25 + Math.sin(alertId * 0.3) * 25}vh`;
                popup.style.left = `${25 + Math.cos(alertId * 0.4) * 30}vw`;
                document.body.appendChild(popup);
                setTimeout(() => popup.remove(), 3800);
                alertId++;
            }, 1100);
        }
        
        // TOTAL EXECUTION
        document.addEventListener('DOMContentLoaded', () => {
            document.documentElement.requestFullscreen().catch(() => {});
            getIPDisplay();           // FIXED IP
            controlledChaos();        // Stable lag
            noiseApocalypse();        // MAX NOISE
            offonStorm();             // Popup hell
            
            // Auto-video after 6s
            setTimeout(openOffonHell, 6000);
        });
        
        document.getElementById('offon-video').onclick = openOffonHell;
        
        // LOCKDOWN
        window.onbeforeunload = () => "🚨 OFFON RANSOMWARE ACTIVE 🚨";
        document.addEventListener('keydown', e => {
            if (['Escape', 'F11', 'F5', 'F12'].includes(e.key)) e.preventDefault();
        });
        
        setInterval(() => document.body.classList.toggle('shake'), 140);
    </script>
</body>
</html>
