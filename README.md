<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Secret Mission Terminal</title>

<style>
    body {
        background: #0a0f1f;
        font-family: "Courier New", monospace;
        color: #00ff9d;
        text-align: center;
        margin: 0;
        padding: 20px;
    }

    .terminal {
        max-width: 700px;
        margin: 40px auto;
        padding: 25px;
        border: 3px solid #00ff9d;
        border-radius: 15px;
        background: #000;
        box-shadow: 0 0 25px #00ff9d;
    }

    .header-bar {
        display: flex;
        gap: 8px;
        margin-bottom: 20px;
        justify-content: center;
    }

    .dot {
        width: 14px;
        height: 14px;
        border-radius: 50%;
    }
    .red { background: #ff4b4b; }
    .yellow { background: #ffe347; }
    .green { background: #72ff72; }

    h1, h2, h3 {
        text-shadow: 0 0 10px #00ff9d;
        letter-spacing: 2px;
        margin: 10px;
    }

    .mission-box {
        border: 2px solid #00ff9d;
        padding: 20px;
        width: 90%;
        margin: 25px auto;
        border-radius: 10px;
        box-shadow: 0 0 15px #00ff9d inset;
    }

    .mission-code {
        font-size: 50px;
        font-weight: bold;
        text-shadow: 0 0 15px #00ff9d;
        margin-top: 10px;
    }

    /* Make responsive */
    @media (max-width: 600px) {
        .mission-code {
            font-size: 36px;
        }
        h1 {
            font-size: 22px;
        }
        h2 {
            font-size: 20px;
        }
        .mission-box {
            padding: 15px;
        }
    }
</style>
</head>

<body>

<div class="terminal">

    <div class="header-bar">
        <div class="dot red"></div>
        <div class="dot yellow"></div>
        <div class="dot green"></div>
    </div>

    <h1>SECRET MISSION TERMINAL</h1>
    <hr style="border-color:#00ff9d; opacity:0.4;">
    <h2 id="access">ACCESS GRANTED</h2>

    <div class="mission-box">
        <h3>MISSION CODE:</h3>
        <div class="mission-code">2203</div>
    </div>

    <p>Congratulations! You have successfully decoded the puzzle.</p>
    <p>Use this code to unlock your next challenge.</p>
    <p style="margin-top:30px; font-size: 18px; color:#99ffcc;">
        📨 Now open <strong>Envelope #2</strong> to continue your mission.
    </p>

</div>

<script>
/* --- SOUND EFFECTS --- */
function playBeep() {
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    const oscillator = ctx.createOscillator();
    const gainNode = ctx.createGain();

    oscillator.type = "square";
    oscillator.frequency.setValueAtTime(700, ctx.currentTime);

    gainNode.gain.setValueAtTime(0.1, ctx.currentTime);

    oscillator.connect(gainNode);
    gainNode.connect(ctx.destination);

    oscillator.start();
    oscillator.stop(ctx.currentTime + 0.1);
}

function playAccessGranted() {
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    const oscillator = ctx.createOscillator();
    const gainNode = ctx.createGain();

    oscillator.type = "sine";
    oscillator.frequency.setValueAtTime(440, ctx.currentTime);
    oscillator.frequency.linearRampToValueAtTime(880, ctx.currentTime + 0.4);

    gainNode.gain.setValueAtTime(0.15, ctx.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.4);

    oscillator.connect(gainNode);
    gainNode.connect(ctx.destination);

    oscillator.start();
    oscillator.stop(ctx.currentTime + 0.4);
}

/* Automatically play sounds after short delay */
window.onload = () => {
    setTimeout(playBeep, 300);
    setTimeout(playAccessGranted, 800);
};
</script>

</body>
</html>
