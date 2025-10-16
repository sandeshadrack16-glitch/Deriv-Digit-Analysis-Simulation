<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Real-Time Deriv Digit Analysis</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    
    <!-- CSS STYLES (Tailwind for aesthetics and responsiveness) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        :root {
            --bg-primary: #1e1e2f;
            --bg-secondary: #27293d;
            --text-primary: #ffffff;
            --text-secondary: #a0a8b9;
            --accent-color: #ff6e40; /* Orange/Coral */
            --success-color: #4CAF50;
            --danger-color: #f44336;
        }

        /* Custom styles override Tailwind for dark theme */
        body { background-color: var(--bg-primary); font-family: 'Inter', sans-serif; }
        .card { background-color: var(--bg-secondary); }
        .btn-primary { background-color: var(--accent-color); }
        .btn-success { background-color: var(--success-color); }
        .btn-danger { background-color: var(--danger-color); }

        /* Custom Styles for Tick History */
        .history-list {
            overflow-x: auto;
            white-space: nowrap;
            scrollbar-width: none; /* Hide scrollbar for Firefox */
            -ms-overflow-style: none; /* Hide scrollbar for IE and Edge */
        }
        .history-list::-webkit-scrollbar { display: none; }
        .tick-digit {
            background-color: #4a4d6b;
            color: var(--text-primary);
            width: 28px;
            height: 28px;
            font-weight: 600;
            flex-shrink: 0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .tick-digit:last-child {
            background-color: var(--accent-color); 
            transform: scale(1.1);
            box-shadow: 0 0 5px rgba(255, 110, 64, 0.5);
        }
    </style>
</head>
<body class="text-white min-h-screen p-4 sm:p-8">

    <!-- Configuration Modal (Hidden by default) -->
    <div id="configModal" class="fixed inset-0 bg-black bg-opacity-70 z-50 flex items-center justify-center hidden">
        <div class="card p-8 rounded-xl shadow-2xl max-w-md w-full border border-gray-700">
            <h2 class="text-2xl font-bold text-accent-color mb-4 border-b pb-2">API Configuration</h2>
            <p class="text-sm text-text-secondary mb-4">
                This app requires a **Deriv App ID** to connect to the live market data stream.
                Please obtain your App ID from the Deriv Developer site.
            </p>
            <label for="appIdInput" class="block text-text-secondary mb-2">Deriv App ID:</label>
            <input type="text" id="appIdInput" placeholder="Enter your 4-6 digit App ID"
                   class="w-full p-3 bg-[#3b3d52] rounded-lg border border-gray-600 focus:ring-accent-color focus:border-accent-color text-white mb-6">
            <button id="saveConfigBtn" class="w-full btn-primary p-3 rounded-lg font-bold hover:opacity-90 transition">
                Start Live Analysis
            </button>
        </div>
    </div>

    <!-- Main Application UI -->
    <div class="container mx-auto max-w-5xl">
        <header class="text-center mb-8">
            <h1 class="text-4xl font-extrabold text-accent-color">Real-Time Digit Analyzer</h1>
            <p class="text-lg text-text-secondary">Live Ticks via Deriv WebSocket API (Must be hosted publicly)</p>
        </header>

        <!-- Status Message -->
        <div id="statusMessage" class="status-msg p-3 mb-6 rounded-lg font-medium text-sm text-center bg-gray-700/50">
            Loading...
        </div>

        <!-- Controls Grid -->
        <div class="controls grid grid-cols-1 sm:grid-cols-4 gap-4 bg-bg-secondary p-5 rounded-xl shadow-lg mb-8">
            <div class="flex flex-col">
                <label for="marketSelect" class="text-text-secondary mb-1">Market:</label>
                <select id="marketSelect" class="p-3 bg-[#3b3d52] rounded-lg text-white">
                    <option value="R_100">Volatility 100 Index</option>
                    <option value="R_75">Volatility 75 Index</option>
                    <option value="R_50">Volatility 50 Index</option>
                    <option value="R_25" selected>Volatility 25 Index</option>
                    <option value="R_10">Volatility 10 Index</option>
                </select>
            </div>
            
            <div class="flex flex-col col-span-2">
                <label for="ticksInput" class="text-text-secondary mb-1">
                    Window Size: <span id="windowSizeDisplay" class="font-bold text-accent-color">64</span> Ticks
                </label>
                <input type="range" id="ticksInput" min="10" max="100" value="64" step="1"
                       class="h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer range-lg accent-accent-color">
            </div>

            <button id="startStopBtn" class="btn btn-danger p-3 rounded-lg font-bold self-end transition disabled:opacity-50">
                Stop
            </button>
        </div>

        <!-- Dashboard Grid -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <!-- Latest Tick and Signal -->
            <div class="card p-6 rounded-xl shadow-md text-center md:col-span-1">
                <h3 class="text-xl font-semibold text-accent-color border-b border-gray-700 pb-3 mb-4">Latest Tick</h3>
                <div id="signalDigit" class="text-6xl font-extrabold text-green-400">--</div>
                <div id="signalText" class="text-lg text-text-secondary mt-2">Connecting...</div>
                
                <div id="entrySignal" class="p-3 mt-4 rounded-lg bg-gray-800 font-bold">
                    Awaiting App ID
                </div>
            </div>
            
            <!-- Frequency and History -->
            <div class="card p-6 rounded-xl shadow-md md:col-span-2">
                <h3 class="text-xl font-semibold text-accent-color border-b border-gray-700 pb-3 mb-4">Frequency Data (Window: <span id="currentWindowSize">0</span>)</h3>
                
                <!-- History -->
                <h4 class="text-md font-semibold text-text-secondary mb-2">Tick History (Latest to Right)</h4>
                <div id="tickHistory" class="history-list flex gap-1 p-2 bg-gray-800 rounded-lg mb-4 h-10">
                    <!-- Digits inserted here -->
                </div>

                <!-- Probability Table -->
                <div id="probabilityTableContainer">
                    <!-- Table inserted here -->
                </div>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT LOGIC (WebSockets, Analysis, and UI) -->
    <script>
        // =======================================================
        // 1. CONFIGURATION & STATE
        // =======================================================

        let APP_ID = localStorage.getItem('derivAppId') || null;
        let ws = null; // Global WebSocket instance
        let isRunning = false;
        let tickHistory = []; 
        let windowSize = parseInt(localStorage.getItem('windowSize') || 64, 10);
        let currentMarket = localStorage.getItem('market') || 'R_25';

        // Cycle Constants
        const PREPARATION_TIME_SEC = 20; 
        const ENTRY_TIME_SEC = 16;      
        let predictionCycleInterval = null;
        let currentPhase = 'ANALYSIS'; 
        let cycleTimer = 0;
        let predictedDigit = null; 
        const SIGNAL_THRESHOLD_PERCENT = 12.5; 

        // UI Element References 
        const D = (id) => document.getElementById(id);
        const modalEl = D('configModal');
        const appIdInput = D('appIdInput');
        const saveConfigBtn = D('saveConfigBtn');
        const startStopBtn = D('startStopBtn');
        const marketSelect = D('marketSelect');
        const ticksInput = D('ticksInput');
        const windowSizeDisplay = D('windowSizeDisplay');
        const tickHistoryEl = D('tickHistory');
        const probabilityTableContainer = D('probabilityTableContainer');
        const signalDigitEl = D('signalDigit');
        const signalTextEl = D('signalText');
        const entrySignalEl = D('entrySignal');
        const statusMessageEl = D('statusMessage');
        const currentWindowSizeEl = D('currentWindowSize');
        
        // --- Initialize UI from localStorage ---
        marketSelect.value = currentMarket;
        ticksInput.value = windowSize;
        windowSizeDisplay.textContent = windowSize;

        // =======================================================
        // 2. WEBSOCKET & DATA LOGIC
        // =======================================================

        function getWebSocketUrl(appId) {
            return `wss://ws.derivws.com/websockets/v3?app_id=${appId}`;
        }

        /**
         * Connects to the Deriv WebSocket API and subscribes to the market.
         */
        function connectWebSocket() {
            if (!APP_ID) {
                setStatus("Error: App ID not found. Please enter it in the configuration.", 'var(--danger-color)');
                showModal();
                return;
            }

            const url = getWebSocketUrl(APP_ID);
            ws = new WebSocket(url); 
            
            ws.onopen = () => {
                setStatus(`Connected! Subscribing to ${currentMarket}...`, 'var(--success-color)');
                startStopBtn.disabled = false;
                startStopBtn.classList.remove('btn-primary');
                startStopBtn.classList.add('btn-danger');

                // Request to subscribe to the price ticks for the selected market
                const subscribeRequest = {
                    "ticks": currentMarket,
                    "subscribe": 1
                };
                ws.send(JSON.stringify(subscribeRequest));
            };

            ws.onmessage = (msg) => {
                const data = JSON.parse(msg.data);
                
                if (data.tick) {
                    const price = data.tick.quote;
                    const priceString = price.toString();
                    const lastDigitChar = priceString.slice(-1);
                    const newDigit = parseInt(lastDigitChar, 10);
                    
                    updateTick(newDigit);
                }
                
                if (data.error) {
                    setStatus(`API Error: ${data.error.message}`, 'var(--danger-color)');
                    // If it's an authorization/app ID error, prompt for re-entry
                    if (data.error.code === 'AppValidationFailed') {
                        showModal();
                        setStatus("App ID Validation Failed. Please re-enter a valid ID.", 'var(--danger-color)');
                    }
                    stopStream(); 
                }
            };

            ws.onclose = () => {
                if(isRunning) { 
                    setStatus("Connection lost. Press Start to reconnect.", 'var(--danger-color)');
                    stopStream(); 
                }
            };
            
            ws.onerror = (error) => {
                console.error("WebSocket Error:", error);
                setStatus("Fatal WebSocket error. Check console.", 'var(--danger-color)');
                stopStream(); 
            };
        }

        /**
         * Handles incoming real-time ticks, updating history and triggering analysis.
         */
        function updateTick(newDigit) {
            tickHistory.push(newDigit);
            if (tickHistory.length > windowSize) {
                tickHistory.shift();
            }
            analyzeAndDisplay();
        }

        // =======================================================
        // 3. CONTROL FUNCTIONS
        // =======================================================

        function startStream() {
            if (isRunning) return;
            if (!APP_ID) {
                showModal();
                return;
            }

            // Update settings from UI
            currentMarket = marketSelect.value;
            windowSize = parseInt(ticksInput.value, 10);
            
            setStatus(`Connecting to Deriv for ${currentMarket}...`, 'var(--accent-color)');
            startStopBtn.disabled = true;

            // Reset history and start connection
            tickHistory = [];
            connectWebSocket();
            
            // Start the cycle timer
            startPredictionCycle();
            
            isRunning = true;
            updateStartStopButton();
        }

        function stopStream() {
            if (!isRunning) return;
            
            if (ws) {
                // Unsubscribe before closing 
                const unsubscribeRequest = { "forget_all": "ticks" };
                if (ws.readyState === WebSocket.OPEN) {
                    ws.send(JSON.stringify(unsubscribeRequest));
                }
                ws.close();
                ws = null;
            }

            if (predictionCycleInterval) clearInterval(predictionCycleInterval);
            
            predictionCycleInterval = null;
            isRunning = false;
            updateStartStopButton();
            setStatus('Analysis Stopped. Disconnected.', 'var(--danger-color)');
            
            // Reset signal display
            signalDigitEl.textContent = '--';
            signalTextEl.textContent = 'Disconnected';
            entrySignalEl.textContent = 'Press START to connect live';
            entrySignalEl.className = 'p-3 mt-4 rounded-lg bg-gray-800 font-bold';
            renderProbabilityTable([], -1);
        }

        // =======================================================
        // 4. ANALYSIS & UI FUNCTIONS
        // =======================================================

        function analyzeDigits(ticks) {
            const counts = new Array(10).fill(0);
            ticks.forEach(digit => {
                if (digit >= 0 && digit <= 9) {
                    counts[digit]++;
                }
            });

            const frequencies = counts.map((count, digit) => ({
                digit,
                count,
                frequency: (count / ticks.length) * 100
            })).sort((a, b) => b.count - a.count);

            const mostFrequent = frequencies[0];
            const nextMostFrequent = frequencies.length > 1 ? frequencies[1] : frequencies[0];

            return { frequencies, mostFrequent, nextMostFrequent };
        }
        
        function startPredictionCycle() {
            if (predictionCycleInterval) clearInterval(predictionCycleInterval);
            currentPhase = 'ANALYSIS';
            cycleTimer = 0;
            predictionCycleInterval = setInterval(handleCycleTick, 1000);
        }

        function handleCycleTick() {
            if (!isRunning || tickHistory.length < windowSize) {
                entrySignalEl.textContent = `Awaiting ${windowSize} ticks to fill window (${tickHistory.length}/${windowSize}).`;
                return;
            }

            const { nextMostFrequent } = analyzeDigits(tickHistory);
            const isSignalFound = nextMostFrequent.frequency >= SIGNAL_THRESHOLD_PERCENT;
            cycleTimer++;

            // STATE 1: ANALYSIS
            if (currentPhase === 'ANALYSIS') {
                if (isSignalFound) {
                    predictedDigit = nextMostFrequent.digit;
                    currentPhase = 'PREPARATION';
                    cycleTimer = 0;
                    setStatus(`Signal Found! Starting ${PREPARATION_TIME_SEC}s Preparation for DIGIT ${predictedDigit}.`, 'var(--accent-color)');
                }
                entrySignalEl.textContent = `Next Hottest: ${nextMostFrequent.digit} at ${nextMostFrequent.frequency.toFixed(2)}% (Target > ${SIGNAL_THRESHOLD_PERCENT}%)`;
                entrySignalEl.classList.remove('bg-success-color', 'bg-accent-color');
                entrySignalEl.classList.add('bg-gray-800');
            }
            // STATE 2: PREPARATION
            else if (currentPhase === 'PREPARATION') {
                const remaining = PREPARATION_TIME_SEC - cycleTimer;
                entrySignalEl.textContent = `PREPARING ENTRY for DIGIT ${predictedDigit} in ${remaining}s`;
                entrySignalEl.classList.remove('bg-gray-800');
                entrySignalEl.classList.add('bg-accent-color');

                if (remaining <= 0) {
                    currentPhase = 'ENTRY';
                    cycleTimer = 0;
                    setStatus(`ENTRY WINDOW OPEN for DIGIT ${predictedDigit}! (${ENTRY_TIME_SEC}s)`, 'var(--success-color)');
                }
            }
            // STATE 3: ENTRY
            else if (currentPhase === 'ENTRY') {
                const remaining = ENTRY_TIME_SEC - cycleTimer;
                entrySignalEl.textContent = `ENTRY NOW! DIGIT ${predictedDigit} (${remaining}s remaining)`;
                entrySignalEl.classList.remove('bg-accent-color');
                entrySignalEl.classList.add('bg-success-color');
                
                if (remaining <= 0) {
                    currentPhase = 'ANALYSIS';
                    cycleTimer = 0;
                    predictedDigit = null;
                    setStatus(`Entry Window Closed. Back to ANALYSIS.`, 'var(--text-secondary)');
                }
            }
        }


        function analyzeAndDisplay() {
            const { frequencies, mostFrequent } = analyzeDigits(tickHistory);
            
            // 1. Update Signal Card
            signalDigitEl.textContent = tickHistory[tickHistory.length - 1] || '--';
            signalTextEl.textContent = `Most Frequent: ${mostFrequent.digit} (${mostFrequent.frequency.toFixed(2)}%)`;
            
            // 2. Update History
            tickHistoryEl.innerHTML = tickHistory.map(d => 
                `<span class="tick-digit rounded-md">${d}</span>`
            ).join('');
            tickHistoryEl.scrollLeft = tickHistoryEl.scrollWidth;

            // 3. Update Table
            currentWindowSizeEl.textContent = tickHistory.length;
            renderProbabilityTable(frequencies, mostFrequent.digit);
        }

        function renderProbabilityTable(frequencies, mostFrequentDigit) {
            let data = frequencies.length > 0 ? frequencies : 
                Array.from({ length: 10 }, (_, i) => ({ digit: i, count: 0, frequency: 0.0 }));

            let html = '<table class="w-full text-left text-sm">';
            html += '<thead><tr class="uppercase text-gray-400 border-b border-gray-700"><th>Digit</th><th>Count</th><th>Frequency (%)</th></tr></thead>';
            html += '<tbody>';

            data.sort((a, b) => a.digit - b.digit).forEach(f => {
                const isMostFrequent = f.digit === mostFrequentDigit;
                const rowClass = isMostFrequent ? 'bg-gray-700' : 'hover:bg-gray-700/50';
                
                html += `<tr class="${rowClass} border-b border-gray-800 transition">
                            <td class="${isMostFrequent ? 'text-accent-color font-bold' : ''} p-2 rounded-l-lg">${f.digit}</td>
                            <td class="p-2">${f.count}</td>
                            <td class="p-2 rounded-r-lg" style="color: ${f.frequency >= SIGNAL_THRESHOLD_PERCENT ? 'var(--success-color)' : (f.frequency < 10.0 ? 'var(--danger-color)' : 'var(--text-light)')}">${f.frequency.toFixed(2)}%</td>
                        </tr>`;
            });

            html += '</tbody></table>';
            probabilityTableContainer.innerHTML = html;
        }


        // =======================================================
        // 5. UTILITY & EVENT HANDLERS
        // =======================================================

        function setStatus(message, color) {
            statusMessageEl.textContent = message;
            statusMessageEl.style.backgroundColor = color ? `${color}40` : 'rgba(255, 255, 255, 0.1)'; 
            statusMessageEl.style.color = color || 'var(--text-primary)';
        }

        function updateStartStopButton() {
            startStopBtn.textContent = isRunning ? 'Stop Analysis' : 'Start Analysis';
            startStopBtn.classList.toggle('btn-danger', isRunning);
            startStopBtn.classList.toggle('btn-primary', !isRunning);
            startStopBtn.disabled = false;
        }
        
        function showModal() {
            modalEl.classList.remove('hidden');
            appIdInput.value = APP_ID || '';
        }

        document.addEventListener('DOMContentLoaded', () => {
            // Initial render of empty table
            renderProbabilityTable([], -1);

            // --- Event Listeners ---
            ticksInput.addEventListener('input', (e) => {
                windowSize = parseInt(e.target.value, 10);
                windowSizeDisplay.textContent = windowSize;
                localStorage.setItem('windowSize', windowSize);
                if (isRunning && tickHistory.length > windowSize) {
                    tickHistory = tickHistory.slice(tickHistory.length - windowSize);
                    analyzeAndDisplay();
                }
            });

            startStopBtn.addEventListener('click', () => {
                if (isRunning) {
                    stopStream();
                } else {
                    startStream();
                }
            });
            
            marketSelect.addEventListener('change', (e) => {
                currentMarket = e.target.value;
                localStorage.setItem('market', currentMarket);
                if (isRunning) {
                    stopStream();
                    startStream();
                } else {
                    setStatus(`Market set to ${currentMarket}. Press START to connect.`, 'var(--text-secondary)');
                }
            });

            saveConfigBtn.addEventListener('click', () => {
                const newAppId = appIdInput.value.trim();
                if (newAppId.length > 3) {
                    APP_ID = newAppId;
                    localStorage.setItem('derivAppId', APP_ID);
                    modalEl.classList.add('hidden');
                    startStream(); 
                } else {
                    setStatus("Please enter a valid App ID (usually 4 to 6 digits).", 'var(--danger-color)');
                }
            });

            // --- Initial State Check ---
            updateStartStopButton();
            if (APP_ID) {
                // If ID exists, try to start immediately
                startStream();
            } else {
                // If no ID, prompt the user via the modal
                setStatus('Ready. Please enter your App ID to start live analysis.', 'var(--text-secondary)');
                showModal();
            }
        });
    </script>
</body>
</html>
