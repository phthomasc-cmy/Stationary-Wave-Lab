<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>✨ Magic Wave Lab ✨</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@500;700&display=swap');

        :root {
            --primary-pink: #ff8fab;
            --dark-pink: #fb6f92;
            --soft-bg: #fff0f3;
            --card-bg: #ffffff;
            --purple-accent: #c77dff;
            --text-color: #594a4e;
        }

        body {
            font-family: 'Quicksand', 'Comic Sans MS', sans-serif;
            background-color: var(--soft-bg);
            background-image: radial-gradient(#ffccd5 2px, transparent 2px);
            background-size: 20px 20px;
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            max-width: 800px;
            width: 100%;
            background: var(--card-bg);
            padding: 25px;
            border-radius: 25px;
            box-shadow: 0 8px 20px rgba(255, 143, 171, 0.3);
            border: 4px solid white;
            outline: 2px dashed var(--primary-pink);
        }

        h1 {
            text-align: center;
            color: var(--dark-pink);
            margin-bottom: 5px;
            font-size: 2.2em;
            text-shadow: 2px 2px 0px #ffe5ec;
        }

        .intro-box {
            background-color: #fff9c4; /* Pastel yellow */
            border-radius: 15px;
            padding: 15px;
            margin-bottom: 20px;
            border: 2px solid #fce38a;
            text-align: center;
        }

        .string-info {
            background-color: var(--dark-pink);
            color: white;
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-top: 10px;
            box-shadow: 0 4px 0 rgba(0,0,0,0.1);
        }

        canvas {
            width: 100%;
            height: 300px;
            background: linear-gradient(to bottom, #2d1b4e, #432c7a);
            border-radius: 15px;
            border: 4px solid #fff;
            box-shadow: inset 0 0 20px rgba(0,0,0,0.3);
            cursor: crosshair;
        }

        .controls {
            margin-top: 25px;
            padding: 20px;
            background-color: #fff9fb;
            border-radius: 20px;
            border: 2px solid var(--primary-pink);
            text-align: center;
        }

        .slider-container {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 10px;
            justify-content: center;
        }

        input[type=range] {
            -webkit-appearance: none;
            width: 60%;
            height: 10px;
            border-radius: 5px;
            background: #ffe5ec;
            outline: none;
        }

        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: var(--dark-pink);
            cursor: pointer;
            box-shadow: 0 0 0 4px rgba(251, 111, 146, 0.3);
            transition: background .15s ease-in-out;
        }

        input[type=range]::-webkit-slider-thumb:hover {
            background: var(--purple-accent);
        }

        .harmonic-label {
            display: block;
            font-size: 1.3em;
            font-weight: 700;
            color: var(--purple-accent);
            margin-top: 5px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-top: 25px;
            text-align: center;
        }

        .stat-box {
            background: white;
            border: 2px solid #ffd6e0;
            padding: 15px;
            border-radius: 15px;
            transition: transform 0.2s;
        }

        .stat-box:hover {
            transform: translateY(-5px);
            border-color: var(--purple-accent);
        }

        .stat-box .value {
            font-size: 1.5em;
            font-weight: 700;
            color: var(--dark-pink);
            margin-top: 5px;
        }

        .stat-box .label {
            font-size: 0.9em;
            color: #999;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .explanation {
            margin-top: 25px;
            line-height: 1.7;
            background: #fdf2f8;
            padding: 20px;
            border-radius: 15px;
            border-left: 6px solid var(--purple-accent);
        }

        .formula {
            font-weight: bold;
            color: var(--purple-accent);
            background: #fff;
            padding: 3px 8px;
            border-radius: 8px;
            border: 1px dashed var(--purple-accent);
        }

        ul {
            list-style-type: none; 
            padding-left: 10px;
        }
        
        li::before {
            content: "💖"; 
            margin-right: 10px;
        }

        @media (max-width: 600px) {
            .stats-grid {
                grid-template-columns: 1fr;
            }
            input[type=range] {
                width: 100%;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>🌸 Stationary Wave Lab 🌸</h1>
        
        <!-- Introduction Section -->
        <div class="intro-box">
            <p>Welcome, Future Physicist! 🎓✨<br>
            Today we are going to see how vibrations change on a musical string. 
            Watch what happens when we shake the string faster!</p>
            
            <div class="string-info">
                📏 String Length: 200 cm
            </div>
        </div>

        <canvas id="waveCanvas"></canvas>

        <div class="controls">
            <label for="harmonicSlider" style="font-size: 1.1em;"><strong>🎀 Change the Frequency:</strong></label>
            
            <div class="slider-container">
                <span style="font-size:0.9em; color:#888;">Low</span>
                <input type="range" id="harmonicSlider" min="1" max="8" value="1" step="1">
                <span style="font-size:0.9em; color:#888;">High</span>
            </div>

            <!-- Dynamic Label for Harmonic Name -->
            <div id="harmonicName" class="harmonic-label">1st Harmonic (Fundamental)</div>
            
            <p style="margin-top: 5px; font-size: 0.9em; color: #aaa;">
                (n = <span id="nValue">1</span>)
            </p>
        </div>

        <div class="stats-grid">
            <div class="stat-box">
                <div class="label">🎵 Frequency (f)</div>
                <div class="value" id="freqValue">10 Hz</div>
            </div>
            <div class="stat-box">
                <div class="label">📏 Wavelength (&lambda;)</div>
                <div class="value" id="waveLenValue">200 cm</div>
            </div>
            <div class="stat-box">
                <div class="label">⚡ Wave Speed (v)</div>
                <div class="value" id="speedValue">2000 cm/s</div>
            </div>
        </div>

        <div class="explanation">
            <h3 style="color: var(--purple-accent); margin-top:0;">✨ Magic Notes:</h3>
            <ul>
                <li><strong>1st Harmonic:</strong> Also called the "Fundamental Frequency". It's the simplest wave!</li>
                <li><strong>The Relationship:</strong> As frequency goes UP ⬆️, wavelength goes DOWN ⬇️.</li>
                <li><strong>Magic Formula:</strong> <span class="formula">v = f &times; &lambda;</span> (Speed stays constant!)</li>
                <li><strong>Nodes:</strong> The little stars ⭐ that act as safe spots (zero movement).</li>
		<li><strong>Antinodes:</strong> Points of maximum movement.🪄</li>
            </ul>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('waveCanvas');
        const ctx = canvas.getContext('2d');
        
        // HTML Elements
        const slider = document.getElementById('harmonicSlider');
        const harmonicNameDisplay = document.getElementById('harmonicName');
        const nValueDisplay = document.getElementById('nValue');
        const freqDisplay = document.getElementById('freqValue');
        const waveLenDisplay = document.getElementById('waveLenValue');
        const speedDisplay = document.getElementById('speedValue');

        // Physics Constants
        const stringLengthCm = 200; 
        const baseFrequency = 10;   
        const amplitude = 50;       
        
        let time = 0;
        let harmonic = 1;

        function resizeCanvas() {
            const rect = canvas.getBoundingClientRect();
            canvas.width = rect.width * 2;
            canvas.height = rect.height * 2;
            ctx.scale(2, 2);
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        // Helper function to get the fancy name (1st, 2nd, 3rd...)
        function getHarmonicTitle(n) {
            if (n === 1) return "1st Harmonic (Fundamental) 🌟";
            if (n === 2) return "2nd Harmonic (1st Overtone) 🎸";
            if (n === 3) return "3rd Harmonic (2nd Overtone) 🎶";
            return `${n}th Harmonic ✨`;
        }

        function updateStats() {
            harmonic = parseInt(slider.value);
            
            // Update Text Labels
            harmonicNameDisplay.textContent = getHarmonicTitle(harmonic);
            nValueDisplay.textContent = harmonic;

            // Physics Calculations
            const currentFreq = (baseFrequency * harmonic).toFixed(0);
            // Wavelength = 2L / n
            const currentWavelength = (2 * stringLengthCm / harmonic).toFixed(1);
            const speed = (currentFreq * currentWavelength).toFixed(0);

            freqDisplay.textContent = `${currentFreq} Hz`;
            waveLenDisplay.textContent = `${currentWavelength} cm`;
            speedDisplay.textContent = `${speed} cm/s`;
        }

        function draw() {
            const width = canvas.width / 2; 
            const height = canvas.height / 2;
            const centerY = height / 2;

            ctx.clearRect(0, 0, width, height);

            // Draw Center Line
            ctx.beginPath();
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.2)';
            ctx.lineWidth = 2;
            ctx.setLineDash([5, 5]);
            ctx.moveTo(0, centerY);
            ctx.lineTo(width, centerY);
            ctx.stroke();
            ctx.setLineDash([]);

            // Draw the Standing Wave
            ctx.beginPath();
            ctx.lineWidth = 4;
            ctx.strokeStyle = '#ff99c8';
            ctx.shadowBlur = 15;
            ctx.shadowColor = '#ff006e';

            for (let x = 0; x <= width; x++) {
                const xNorm = x / width; 
                const spatial = Math.sin(harmonic * Math.PI * xNorm);
                const temporal = Math.cos(time * harmonic * 0.5); 
                const y = centerY + (amplitude * spatial * temporal);
                
                if (x === 0) ctx.moveTo(x, y);
                else ctx.lineTo(x, y);
            }
            ctx.stroke();
            ctx.shadowBlur = 0;

            // Draw Nodes (Stars)
            const nodesCount = harmonic + 1;
            
            for (let i = 0; i < nodesCount; i++) {
                const nodeX = (width / harmonic) * i;
                
                ctx.fillStyle = '#fff';
                ctx.shadowBlur = 10;
                ctx.shadowColor = '#fff';
                
                ctx.beginPath();
                ctx.arc(nodeX, centerY, 5, 0, Math.PI * 2);
                ctx.fill();
                
                // Star center
                ctx.fillStyle = '#ffeeb0';
                ctx.beginPath();
                ctx.arc(nodeX, centerY, 2, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.shadowBlur = 0;

            time += 0.05;
            requestAnimationFrame(draw);
        }

        slider.addEventListener('input', updateStats);

        updateStats();
        draw();

    </script>
</body>
</html>
