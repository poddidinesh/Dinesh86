<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Health Monitor Pro</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
            overflow-x: hidden;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 30px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            animation: slideDown 0.5s ease;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .header h1 {
            color: #667eea;
            font-size: 2.5em;
            margin-bottom: 10px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .user-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .greeting {
            font-size: 1.2em;
            color: #666;
        }

        .date-time {
            color: #999;
            font-size: 0.9em;
        }

        .nav-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .nav-tab {
            padding: 12px 24px;
            background: rgba(255, 255, 255, 0.9);
            border: none;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1em;
            font-weight: 500;
            color: #666;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .nav-tab:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
        }

        .nav-tab.active {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            animation: fadeInUp 0.6s ease;
            backdrop-filter: blur(10px);
            position: relative;
            overflow: hidden;
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, #667eea, #764ba2);
        }

        @keyframes fadeInUp {
            from {
                transform: translateY(30px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-title {
            font-size: 1.3em;
            color: #333;
            font-weight: 600;
        }

        .card-icon {
            width: 50px;
            height: 50px;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
        }

        .heart-icon {
            background: linear-gradient(135deg, #ff6b6b, #ff8e53);
        }

        .pressure-icon {
            background: linear-gradient(135deg, #4facfe, #00f2fe);
        }

        .weight-icon {
            background: linear-gradient(135deg, #43e97b, #38f9d7);
        }

        .steps-icon {
            background: linear-gradient(135deg, #fa709a, #fee140);
        }

        .sleep-icon {
            background: linear-gradient(135deg, #30cfd0, #330867);
        }

        .calories-icon {
            background: linear-gradient(135deg, #f093fb, #f5576c);
        }

        .water-icon {
            background: linear-gradient(135deg, #4facfe, #00f2fe);
        }

        .stress-icon {
            background: linear-gradient(135deg, #ffd89b, #19547b);
        }

        .metric-value {
            font-size: 2.5em;
            font-weight: bold;
            margin: 15px 0;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .metric-unit {
            font-size: 0.4em;
            color: #999;
        }

        .metric-status {
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: 500;
        }

        .status-normal {
            background: #e8f5e9;
            color: #4caf50;
        }

        .status-warning {
            background: #fff3e0;
            color: #ff9800;
        }

        .status-danger {
            background: #ffebee;
            color: #f44336;
        }

        .chart-container {
            height: 150px;
            margin-top: 20px;
            position: relative;
        }

        .mini-chart {
            width: 100%;
            height: 100%;
        }

        .progress-ring {
            width: 120px;
            height: 120px;
            margin: 20px auto;
        }

        .progress-ring-circle {
            stroke-dasharray: 339.292;
            stroke-dashoffset: 339.292;
            stroke-width: 8;
            fill: none;
            stroke-linecap: round;
            transform: rotate(-90deg);
            transform-origin: center;
            animation: progressAnimation 2s ease-out forwards;
        }

        @keyframes progressAnimation {
            to {
                stroke-dashoffset: var(--progress);
            }
        }

        .add-data-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            font-size: 2em;
            cursor: pointer;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
            transition: all 0.3s ease;
            z-index: 1000;
        }

        .add-data-btn:hover {
            transform: scale(1.1) rotate(90deg);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 2000;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 30px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                transform: translate(-50%, -40%);
                opacity: 0;
            }
            to {
                transform: translate(-50%, -50%);
                opacity: 1;
            }
        }

        .modal-header {
            margin-bottom: 20px;
        }

        .modal-header h2 {
            color: #333;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .input-group {
            margin-bottom: 20px;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: #666;
            font-weight: 500;
        }

        .input-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            transition: border 0.3s ease;
        }

        .input-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }

        .btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            font-size: 1em;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
        }

        .btn-secondary {
            background: #f5f5f5;
            color: #666;
        }

        .btn-secondary:hover {
            background: #e0e0e0;
        }

        .trends-chart {
            background: white;
            border-radius: 20px;
            padding: 25px;
            margin-top: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }

        .pulse-animation {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .recommendation-card {
            background: linear-gradient(135deg, #ffecd2, #fcb69f);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            color: #333;
        }

        .recommendation-card h3 {
            margin-bottom: 10px;
            color: #333;
        }

        .activity-list {
            list-style: none;
            padding: 0;
        }

        .activity-item {
            background: white;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
        }

        .activity-item:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .activity-time {
            color: #999;
            font-size: 0.9em;
        }

        @media (max-width: 768px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
            
            .header h1 {
                font-size: 1.8em;
            }
            
            .nav-tabs {
                overflow-x: auto;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>💜 Health Monitor Pro</h1>
            <div class="user-info">
                <div class="greeting">Welcome back, User!</div>
                <div class="date-time" id="datetime"></div>
            </div>
        </div>

        <div class="nav-tabs">
            <button class="nav-tab active" onclick="showTab('dashboard')">Dashboard</button>
            <button class="nav-tab" onclick="showTab('trends')">Trends</button>
            <button class="nav-tab" onclick="showTab('recommendations')">Recommendations</button>
            <button class="nav-tab" onclick="showTab('activity')">Activity Log</button>
            <button class="nav-tab" onclick="showTab('goals')">Goals</button>
        </div>

        <div id="dashboard" class="tab-content active">
            <div class="dashboard">
                <div class="card pulse-animation">
                    <div class="card-header">
                        <div class="card-title">Heart Rate</div>
                        <div class="card-icon heart-icon">❤</div>
                    </div>
                    <div class="metric-value">72 <span class="metric-unit">bpm</span></div>
                    <span class="metric-status status-normal">Normal</span>
                    <div class="chart-container">
                        <canvas id="heartChart" class="mini-chart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Blood Pressure</div>
                        <div class="card-icon pressure-icon">💉</div>
                    </div>
                    <div class="metric-value">120/80 <span class="metric-unit">mmHg</span></div>
                    <span class="metric-status status-normal">Optimal</span>
                    <div class="chart-container">
                        <canvas id="bpChart" class="mini-chart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Body Fat</div>
                        <div class="card-icon weight-icon">⚖</div>
                    </div>
                    <div class="metric-value">18.5 <span class="metric-unit">%</span></div>
                    <span class="metric-status status-normal">Healthy</span>
                    <svg class="progress-ring" viewBox="0 0 120 120">
                        <circle cx="60" cy="60" r="54" stroke="#e0e0e0" stroke-width="8" fill="none"/>
                        <circle class="progress-ring-circle" cx="60" cy="60" r="54" 
                                stroke="url(#gradient)" style="--progress: 276"/>
                        <defs>
                            <linearGradient id="gradient">
                                <stop offset="0%" stop-color="#43e97b"/>
                                <stop offset="100%" stop-color="#38f9d7"/>
                            </linearGradient>
                        </defs>
                    </svg>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Steps Today</div>
                        <div class="card-icon steps-icon">👟</div>
                    </div>
                    <div class="metric-value">8,542 <span class="metric-unit">steps</span></div>
                    <span class="metric-status status-normal">85% of goal</span>
                    <div class="chart-container">
                        <canvas id="stepsChart" class="mini-chart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Sleep Quality</div>
                        <div class="card-icon sleep-icon">😴</div>
                    </div>
                    <div class="metric-value">7.5 <span class="metric-unit">hours</span></div>
                    <span class="metric-status status-normal">Good</span>
                    <div class="chart-container">
                        <canvas id="sleepChart" class="mini-chart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Calories Burned</div>
                        <div class="card-icon calories-icon">🔥</div>
                    </div>
                    <div class="metric-value">2,150 <span class="metric-unit">kcal</span></div>
                    <span class="metric-status status-normal">On target</span>
                    <div class="chart-container">
                        <canvas id="caloriesChart" class="mini-chart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Water Intake</div>
                        <div class="card-icon water-icon">💧</div>
                    </div>
                    <div class="metric-value">2.1 <span class="metric-unit">L</span></div>
                    <span class="metric-status status-warning">70% of goal</span>
                    <svg class="progress-ring" viewBox="0 0 120 120">
                        <circle cx="60" cy="60" r="54" stroke="#e0e0e0" stroke-width="8" fill="none"/>
                        <circle class="progress-ring-circle" cx="60" cy="60" r="54" 
                                stroke="url(#gradient2)" style="--progress: 102"/>
                        <defs>
                            <linearGradient id="gradient2">
                                <stop offset="0%" stop-color="#4facfe"/>
                                <stop offset="100%" stop-color="#00f2fe"/>
                            </linearGradient>
                        </defs>
                    </svg>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Stress Level</div>
                        <div class="card-icon stress-icon">🧘</div>
                    </div>
                    <div class="metric-value">Low</div>
                    <span class="metric-status status-normal">Relaxed</span>
                    <div class="chart-container">
                        <canvas id="stressChart" class="mini-chart"></canvas>
                    </div>
                </div>
            </div>
        </div>

        <div id="trends" class="tab-content">
            <div class="trends-chart">
                <h2>Weekly Health Trends</h2>
                <canvas id="trendsChart" style="width: 100%; height: 400px;"></canvas>
            </div>
        </div>

        <div id="recommendations" class="tab-content">
            <div class="recommendation-card">
                <h3>💪 Today's Health Tips</h3>
                <ul>
                    <li>• Increase water intake by 30% to reach your daily goal</li>
                    <li>• Great job on sleep! Maintain your 7+ hour schedule</li>
                    <li>• Try 15 minutes of meditation to reduce stress</li>
                    <li>• You're 1,458 steps away from your daily goal!</li>
                </ul>
            </div>
            <div class="recommendation-card" style="background: linear-gradient(135deg, #a8edea, #fed6e3);">
                <h3>🎯 Personalized Goals</h3>
                <ul>
                    <li>• Weekly Step Goal: 70,000 steps (85% complete)</li>
                    <li>• Body Fat Target: Reduce by 0.5% this month</li>
                    <li>• Sleep Consistency: 7+ hours for 5 more days</li>
                </ul>
            </div>
        </div>

        <div id="activity" class="tab-content">
            <ul class="activity-list">
                <li class="activity-item">
                    <span>Morning Run - 5.2km</span>
                    <span class="activity-time">7:30 AM</span>
                </li>
                <li class="activity-item">
                    <span>Blood Pressure Check</span>
                    <span class="activity-time">9:00 AM</span>
                </li>
                <li class="activity-item">
                    <span>Water Intake - 500ml</span>
                    <span class="activity-time">10:30 AM</span>
                </li>
                <li class="activity-item">
                    <span>Heart Rate Measurement</span>
                    <span class="activity-time">12:00 PM</span>
                </li>
                <li class="activity-item">
                    <span>Lunch - 650 calories</span>
                    <span class="activity-time">1:00 PM</span>
                </li>
            </ul>
        </div>

        <div id="goals" class="tab-content">
            <div class="card">
                <h3>🎯 Daily Goals Progress</h3>
                <div style="margin-top: 20px;">
                    <div style="margin-bottom: 15px;">
                        <div style="display: flex; justify-content: space-between; margin-bottom: 5px;">
                            <span>Steps</span>
                            <span>8,542 / 10,000</span>
                        </div>
                        <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                            <div style="width: 85%; height: 100%; background: linear-gradient(90deg, #fa709a, #fee140);"></div>
                        </div>
                    </div>
                    <div style="margin-bottom: 15px;">
                        <div style="display: flex; justify-content: space-between; margin-bottom: 5px;">
                            <span>Water</span>
                            <span>2.1L / 3.0L</span>
                        </div>
                        <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                            <div style="width: 70%; height: 100%; background: linear-gradient(90deg, #4facfe, #00f2fe);"></div>
                        </div>
                    </div>
                    <div style="margin-bottom: 15px;">
                        <div style="display: flex; justify-content: space-between; margin-bottom: 5px;">
                            <span>Calories</span>
                            <span>2,150 / 2,200</span>
                        </div>
                        <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                            <div style="width: 97%; height: 100%; background: linear-gradient(90deg, #f093fb, #f5576c);"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <button class="add-data-btn" onclick="openModal()">+</button>

    <div id="modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Add Health Data</h2>
            </div>
            <div class="input-group">
                <label>Heart Rate (bpm)</label>
                <input type="number" id="heartRateInput" placeholder="e.g., 72">
            </div>
            <div class="input-group">
                <label>Blood Pressure</label>
                <input type="text" id="bpInput" placeholder="e.g., 120/80">
            </div>
            <div class="input-group">
                <label>Body Weight (kg)</label>
                <input type="number" id="weightInput" placeholder="e.g., 70">
            </div>
            <div class="input-group">
                <label>Steps</label>
                <input type="number" id="stepsInput" placeholder="e.g., 5000">
            </div>
            <div class="input-group">
                <label>Water Intake (L)</label>
                <input type="number" step="0.1" id="waterInput" placeholder="e.g., 1.5">
            </div>
            <div class="btn-group">
                <button class="btn btn-secondary" onclick="closeModal()">Cancel</button>
                <button class="btn btn-primary" onclick="saveData()">Save Data</button>
            </div>
        </div>
    </div>

    <script>
        // Update date and time
        function updateDateTime() {
            const now = new Date();
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute: '2-digit' };
            document.getElementById('datetime').textContent = now.toLocaleDateString('en-US', options);
        }
        updateDateTime();
        setInterval(updateDateTime, 60000);

        // Tab switching
        function showTab(tabName) {
            const tabs = document.querySelectorAll('.tab-content');
            const navTabs = document.querySelectorAll('.nav-tab');
            
            tabs.forEach(tab => {
                tab.classList.remove('active');
            });
            
            navTabs.forEach(navTab => {
                navTab.classList.remove('active');
            });
            
            document.getElementById(tabName).classList.add('active');
            event.target.classList.add('active');
            
            if (tabName === 'trends') {
                drawTrendsChart();
            }
        }

        // Modal functions
        function openModal() {
            document.getElementById('modal').style.display = 'block';
        }

        function closeModal() {
            document.getElementById('modal').style.display = 'none';
        }

        function saveData() {
            // Get input values
            const heartRate = document.getElementById('heartRateInput').value;
            const bp = document.getElementById('bpInput').value;
            const weight = document.getElementById('weightInput').value;
            const steps = document.getElementById('stepsInput').value;
            const water = document.getElementById('waterInput').value;
            
            // Here you would normally save to a database
            // For now, we'll just show an alert
            alert('Health data saved successfully!');
            closeModal();
            
            // Update the dashboard with new values if provided
            if (heartRate) {
                document.querySelector('.card:nth-child(1) .metric-value').innerHTML = 
                    heartRate + ' <span class="metric-unit">bpm</span>';
            }
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('modal');
            if (event.target === modal) {
                closeModal();
            }
        }

        // Draw mini charts
        function drawMiniChart(canvasId, data, color1, color2) {
            const canvas = document.getElementById(canvasId);
            if (!canvas) return;
            
            const ctx = canvas.getContext('2d');
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            
            const gradient = ctx.createLinearGradient(0, 0, canvas.width, 0);
            gradient.addColorStop(0, color1);
            gradient.addColorStop(1, color2);
            
            ctx.strokeStyle = gradient;
            ctx.lineWidth = 3;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            
            ctx.beginPath();
            const stepX = canvas.width / (data.length - 1);
            const maxVal = Math.max(...data);
            const minVal = Math.min(...data);
            const range = maxVal - minVal || 1;
            
            data.forEach((val, i) => {
                const x = i * stepX;
                const y = canvas.height - ((val - minVal) / range) * canvas.height * 0.8 - canvas.height * 0.1;
                
                if (i === 0) {
                    ctx.moveTo(x, y);
                } else {
                    ctx.lineTo(x, y);
                }
            });
            
            ctx.stroke();
            
            // Add fill
            ctx.lineTo(canvas.width, canvas.height);
            ctx.lineTo(0, canvas.height);
            ctx.closePath();
            
            const fillGradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
            fillGradient.addColorStop(0, color1 + '40');
            fillGradient.addColorStop(1, color2 + '10');
            ctx.fillStyle = fillGradient;
            ctx.fill();
        }
