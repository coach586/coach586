<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CoachBoard - Basketball Team Manager</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .court {
            background-color: #c26910;
            touch-action: none; /* Verhindert Wischen/Scrollen beim Zeichnen auf Touchscreens */
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 font-sans min-h-screen flex flex-col md:flex-row">

    <!-- SIDEBAR NAVIGATION -->
    <aside class="w-full md:w-64 bg-slate-950 border-r border-slate-800 flex flex-col">
        <div class="p-6 flex items-center gap-3 border-b border-slate-800">
            <i class="fa-solid fa-basketball text-orange-500 text-2xl"></i>
            <h1 class="text-xl font-bold tracking-wider">COACH<span class="text-orange-500">BOARD</span></h1>
        </div>
        <nav class="flex-1 p-4 space-y-1">
            <button onclick="switchTab('tactics', this)" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium hover:bg-slate-800 transition bg-slate-800 text-orange-400">
                <i class="fa-solid fa-chalkboard-user"></i> Taktiktafel
            </button>
            <button onclick="switchTab('stats', this)" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium hover:bg-slate-800 transition text-slate-400">
                <i class="fa-solid fa-chart-simple"></i> Spielauswertung & Stats
            </button>
            <button onclick="switchTab('schedule', this)" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium hover:bg-slate-800 transition text-slate-400">
                <i class="fa-solid fa-calendar-days"></i> Spielplan & Scouting
            </button>
            <button onclick="switchTab('roster', this)" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium hover:bg-slate-800 transition text-slate-400">
                <i class="fa-solid fa-users"></i> Spielerliste
            </button>
        </nav>
        <div class="p-4 border-t border-slate-800 text-xs text-slate-500">
            CoachBoard v1.2 &bull; Saison 2025/26
        </div>
    </aside>

    <!-- HAUPTINHALT -->
    <main class="flex-1 p-4 md:p-6 overflow-y-auto max-h-screen">

        <!-- 1. TAKTIKTAFEL -->
        <section id="tactics" class="tab-content">
            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6">
                <div>
                    <h2 class="text-2xl font-bold">Taktik-Whiteboard</h2>
                    <p class="text-slate-400 text-sm">Zeichne Spielzüge, Cuts und Defense-Konzepte</p>
                </div>
                <div class="flex gap-2 w-full sm:w-auto">
                    <button onclick="clearCanvas()" class="flex-1 sm:flex-none px-4 py-2 bg-slate-800 hover:bg-slate-700 text-sm rounded-lg flex items-center justify-center gap-2">
                        <i class="fa-solid fa-trash"></i> Löschen
                    </button>
                    <button onclick="downloadPlay()" class="flex-1 sm:flex-none px-4 py-2 bg-orange-600 hover:bg-orange-500 text-white text-sm rounded-lg flex items-center justify-center gap-2 font-medium">
                        <i class="fa-solid fa-download"></i> Speichern
                    </button>
                </div>
            </div>

            <!-- Werkzeuge & Court -->
            <div class="bg-slate-950 p-4 rounded-xl border border-slate-800 flex flex-col items-center">
                <div class="flex flex-wrap gap-4 mb-4 items-center justify-center">
                    <span class="text-xs text-slate-400">Farbe:</span>
                    <button onclick="setPenColor('#ffffff')" class="w-6 h-6 rounded-full bg-white border-2 border-slate-600 hover:scale-110 transition" title="Weiß"></button>
                    <button onclick="setPenColor('#ef4444')" class="w-6 h-6 rounded-full bg-red-500 hover:scale-110 transition" title="Offense (Rot)"></button>
                    <button onclick="setPenColor('#3b82f6')" class="w-6 h-6 rounded-full bg-blue-500 hover:scale-110 transition" title="Defense (Blau)"></button>
                    <button onclick="setPenColor('#eab308')" class="w-6 h-6 rounded-full bg-yellow-500 hover:scale-110 transition" title="Ball (Gelb)"></button>
                    <div class="h-4 w-px bg-slate-700 mx-2 hidden sm:block"></div>
                    <span class="text-xs text-slate-400">Stärke:</span>
                    <input type="range" min="2" max="10" value="4" id="brushSize" class="accent-orange-500 w-24">
                </div>

                <!-- Canvas Basketball Half-Court -->
                <div class="w-full max-w-[600px]">
                    <canvas id="tacticsCanvas" width="600" height="450" class="court rounded-lg shadow-xl w-full h-auto cursor-crosshair border-2 border-orange-500/50"></canvas>
                </div>
            </div>
        </section>

        <!-- 2. SPIELAUSWERTUNG & STATISTIK -->
        <section id="stats" class="tab-content hidden">
            <h2 class="text-2xl font-bold mb-2">Spielauswertung & Box Score</h2>
            <p class="text-slate-400 text-sm mb-6">Letztes Spiel: <span class="text-white font-semibold">Heim vs. TSV Baskets (86 : 74)</span></p>

            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <div class="text-slate-400 text-xs font-semibold uppercase">Feldwurfquote (FG%)</div>
                    <div class="text-2xl font-bold text-white mt-1">47.8%</div>
                    <div class="text-xs text-green-400 mt-1">33/69 Treffer</div>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <div class="text-slate-400 text-xs font-semibold uppercase">3-Punkt Quote (3P%)</div>
                    <div class="text-2xl font-bold text-white mt-1">36.0%</div>
                    <div class="text-xs text-slate-400 mt-1">9/25 Treffer</div>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <div class="text-slate-400 text-xs font-semibold uppercase">Freiwürfe (FT%)</div>
                    <div class="text-2xl font-bold text-white mt-1">73.3%</div>
                    <div class="text-xs text-slate-400 mt-1">11/15 Treffer</div>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <div class="text-slate-400 text-xs font-semibold uppercase">Rebounds (Total)</div>
                    <div class="text-2xl font-bold text-white mt-1">42</div>
                    <div class="text-xs text-slate-400 mt-1">12 Off / 30 Def</div>
                </div>
            </div>

            <!-- Box Score Tabelle -->
            <div class="bg-slate-950 rounded-xl border border-slate-800 overflow-x-auto">
                <table class="w-full text-left text-sm whitespace-nowrap">
                    <thead class="bg-slate-900 border-b border-slate-800 text-slate-400 text-xs uppercase">
                        <tr>
                            <th class="p-3">#</th>
                            <th class="p-3">Spieler</th>
                            <th class="p-3 text-center">PTS</th>
                            <th class="p-3 text-center">2PM/A</th>
                            <th class="p-3 text-center">3PM/A</th>
                            <th class="p-3 text-center">REB</th>
                            <th class="p-3 text-center">AST</th>
                            <th class="p-3 text-center">STL</th>
                            <th class="p-3 text-center">BLK</th>
                            <th class="p-3 text-center">TO</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-800 text-slate-200">
                        <tr class="hover:bg-slate-900/50">
                            <td class="p-3 font-semibold text-orange-400">#4</td>
                            <td class="p-3 font-medium">Lukas Meier (PG)</td>
                            <td class="p-3 text-center font-bold text-white">18</td>
                            <td class="p-3 text-center">4/7</td>
                            <td class="p-3 text-center">3/6</td>
                            <td class="p-3 text-center">3</td>
                            <td class="p-3 text-center">8</td>
                            <td class="p-3 text-center">2</td>
                            <td class="p-3 text-center">0</td>
                            <td class="p-3 text-center">3</td>
                        </tr>
                        <tr class="hover:bg-slate-900/50">
                            <td class="p-3 font-semibold text-orange-400">#7</td>
                            <td class="p-3 font-medium">Marc Weber (SG)</td>
                            <td class="p-3 text-center font-bold text-white">22</td>
                            <td class="p-3 text-center">5/8</td>
                            <td class="p-3 text-center">4/9</td>
                            <td class="p-3 text-center">4</td>
                            <td class="p-3 text-center">3</td>
                            <td class="p-3 text-center">1</td>
                            <td class="p-3 text-center">0</td>
                            <td class="p-3 text-center">1</td>
                        </tr>
                        <tr class="hover:bg-slate-900/50">
                            <td class="p-3 font-semibold text-orange-400">#15</td>
                            <td class="p-3 font-medium">Jonas Wagner (C)</td>
                            <td class="p-3 text-center font-bold text-white">14</td>
                            <td class="p-3 text-center">6/10</td>
                            <td class="p-3 text-center">0/0</td>
                            <td class="p-3 text-center">14</td>
                            <td class="p-3 text-center">2</td>
                            <td class="p-3 text-center">1</td>
                            <td class="p-3 text-center">3</td>
                            <td class="p-3 text-center">2</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- 3. SPIELPLAN, SCOUTING & BASKETBALL.NET -->
        <section id="schedule" class="tab-content hidden">
            <div class="flex justify-between items-center mb-6">
                <div>
                    <h2 class="text-2xl font-bold">Spielplan & Scouting-Report</h2>
                    <p class="text-slate-400 text-sm">Spielansetzungen, Gegneranalyse & DBB-Spielberichte</p>
                </div>
            </div>

            <div class="space-y-6">
                <!-- SPIELTAG MIT SCOUTING-REPORT -->
                <div class="bg-slate-950 border border-slate-800 rounded-xl p-5 shadow-lg">
                    <div class="flex flex-col md:flex-row md:items-center justify-between pb-4 border-b border-slate-800 gap-3">
                        <div class="flex items-center gap-3">
                            <span class="px-3 py-1 bg-orange-500/20 text-orange-400 text-xs font-bold rounded-md uppercase">Nächstes Spiel</span>
                            <span class="text-slate-400 text-sm">19. Okt | 16:30 Uhr</span>
                            <span class="text-slate-600">&bull;</span>
                            <span class="text-slate-300 text-sm">Carl-Diem-Halle, München</span>
                        </div>
                        <a href="https://www.basketball-bund.net" target="_blank" class="self-start md:self-auto px-3 py-1.5 bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs text-slate-200 rounded-lg flex items-center gap-2">
                            <i class="fa-solid fa-arrow-up-right-from-square text-orange-400"></i> basketball.net Report
                        </a>
                    </div>

                    <div class="my-4">
                        <h3 class="text-xl font-bold text-white">TuS City Baskets <span class="text-slate-500 font-normal">vs.</span> Eigener Verein</h3>
                    </div>

                    <!-- Scouting Kacheln -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 bg-slate-900/60 p-4 rounded-lg border border-slate-800/80">
                        <div>
                            <div class="text-xs font-bold uppercase text-red-400 flex items-center gap-2 mb-2">
                                <i class="fa-solid fa-bolt"></i> Stärken des Gegners
                            </div>
                            <ul class="text-xs text-slate-300 space-y-1.5 list-disc list-inside">
                                <li><strong>Transition:</strong> Schneller Fastbreak nach Ballgewinn.</li>
                                <li><strong>Offensiv-Rebound:</strong> Physisch sehr präsenter Frontcourt.</li>
                                <li><strong>Corner-Three:</strong> Treffen über 40% aus den Ecken.</li>
                            </ul>
                        </div>

                        <div>
                            <div class="text-xs font-bold uppercase text-amber-400 flex items-center gap-2 mb-2">
                                <i class="fa-solid fa-star"></i> Key Players (Gegner)
                            </div>
                            <ul class="text-xs text-slate-300 space-y-1.5">
                                <li><strong>#11 PG:</strong> Zieht bevorzugt über rechts zum Korb.</li>
                                <li><strong>#23 PF:</strong> Pick-and-Pop Gefahr von der Dreierlinie.</li>
                            </ul>
                        </div>

                        <div>
                            <div class="text-xs font-bold uppercase text-emerald-400 flex items-center gap-2 mb-2">
                                <i class="fa-solid fa-shield-halved"></i> Defensiv-Gameplan
                            </div>
                            <ul class="text-xs text-slate-300 space-y-1.5 list-disc list-inside">
                                <li>Schneller Rückzug: Beide Guards sichern sofort hinten ab.</li>
                                <li>Pick & Roll auf #11 hart „Drop“ spielen.</li>
                                <li>Box-Out Disziplin: Alle 5 blocken am Brett aus.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Abgeschlossenes Spiel -->
                <div class="bg-slate-950 border border-slate-800 rounded-xl p-5 opacity-80">
                    <div class="flex flex-col md:flex-row md:items-center justify-between pb-3 border-b border-slate-800 gap-2">
                        <div class="flex items-center gap-3">
                            <span class="px-2.5 py-0.5 bg-emerald-500/20 text-emerald-400 text-xs font-bold rounded">Heimsieg (86 : 74)</span>
                            <span class="text-slate-400 text-xs">12. Okt &bull; vs. BG Lions</span>
                        </div>
                        <a href="https://www.basketball-bund.net" target="_blank" class="text-xs text-slate-400 hover:text-white flex items-center gap-1">
                            <i class="fa-solid fa-link"></i> DBB-Bogen öffnen
                        </a>
                    </div>
                    <div class="mt-3 text-xs text-slate-400">
                        <strong class="text-slate-300">Analyse:</strong> Presse gut überspielt. Schwachstelle des Gegners war die Foulanfälligkeit unter dem Korb.
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. SPIELERLISTE (ROSTER) -->
        <section id="roster" class="tab-content hidden">
            <div class="flex justify-between items-center mb-6">
                <div>
                    <h2 class="text-2xl font-bold">Kader & Spielerliste</h2>
                    <p class="text-slate-400 text-sm">Aktive Spieler, Positionen und Trikotnummern</p>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-slate-800 flex items-center justify-center font-bold text-orange-400 text-lg border border-slate-700">
                            #4
                        </div>
                        <div>
                            <div class="font-bold text-white">Lukas Meier</div>
                            <div class="text-xs text-slate-400">Point Guard &bull; 1.84m &bull; 24 J.</div>
                            <span class="inline-block mt-1 px-2 py-0.5 text-[10px] font-semibold bg-green-500/20 text-green-400 rounded">Fit / Aktiv</span>
                        </div>
                    </div>
                </div>

                <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-slate-800 flex items-center justify-center font-bold text-orange-400 text-lg border border-slate-700">
                            #7
                        </div>
                        <div>
                            <div class="font-bold text-white">Marc Weber</div>
                            <div class="text-xs text-slate-400">Shooting Guard &bull; 1.91m &bull; 22 J.</div>
                            <span class="inline-block mt-1 px-2 py-0.5 text-[10px] font-semibold bg-green-500/20 text-green-400 rounded">Fit / Aktiv</span>
                        </div>
                    </div>
                </div>

                <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-slate-800 flex items-center justify-center font-bold text-orange-400 text-lg border border-slate-700">
                            #15
                        </div>
                        <div>
                            <div class="font-bold text-white">Jonas Wagner</div>
                            <div class="text-xs text-slate-400">Center &bull; 2.05m &bull; 28 J.</div>
                            <span class="inline-block mt-1 px-2 py-0.5 text-[10px] font-semibold bg-yellow-500/20 text-yellow-400 rounded">Fraglich (Knie)</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- JAVASCRIPT: LOGIK, TOUCH & CANVAS -->
    <script>
        // Tab Umschaltung
        function switchTab(tabId, btnElement) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(tabId).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-slate-800', 'text-orange-400');
                btn.classList.add('text-slate-400');
            });
            if (btnElement) {
                btnElement.classList.add('bg-slate-800', 'text-orange-400');
                btnElement.classList.remove('text-slate-400');
            }
        }

        // Taktik-Board (Canvas Logik)
        const canvas = document.getElementById('tacticsCanvas');
        const ctx = canvas.getContext('2d');
        let isDrawing = false;
        let penColor = '#ffffff';

        function setPenColor(color) {
            penColor = color;
        }

        // Halbfeld zeichnen
        function drawCourtLines() {
            ctx.save();
            ctx.strokeStyle = "rgba(255, 255, 255, 0.75)";
            ctx.lineWidth = 3;

            // Umrandung
            ctx.strokeRect(20, 20, 560, 410);

            // Dreierlinie
            ctx.beginPath();
            ctx.moveTo(60, 20);
            ctx.lineTo(60, 100);
            ctx.arc(300, 70, 240, 0.15 * Math.PI, 0.85 * Math.PI, false);
            ctx.lineTo(540, 100);
            ctx.lineTo(540, 20);
            ctx.stroke();

            // Freiwurfzone (Key)
            ctx.strokeRect(200, 20, 200, 180);

            // Freiwurfkreis
            ctx.beginPath();
            ctx.arc(300, 200, 60, 0, Math.PI, false);
            ctx.stroke();
            
            // Korb & Backboard
            ctx.beginPath();
            ctx.moveTo(270, 40);
            ctx.lineTo(330, 40);
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(300, 55, 15, 0, 2 * Math.PI);
            ctx.stroke();

            ctx.restore();
        }

        drawCourtLines();

        // Koordinaten-Umrechnung für Touch & Maus
        function getPos(e) {
            const rect = canvas.getBoundingClientRect();
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            return {
                x: (clientX - rect.left) * (canvas.width / rect.width),
                y: (clientY - rect.top) * (canvas.height / rect.height)
            };
        }

        function startDrawing(e) {
            isDrawing = true;
            const pos = getPos(e);
            ctx.beginPath();
            ctx.moveTo(pos.x, pos.y);
            if (e.cancelable) e.preventDefault();
        }

        function draw(e) {
            if (!isDrawing) return;
            const pos = getPos(e);
            ctx.strokeStyle = penColor;
            ctx.lineWidth = document.getElementById('brushSize').value;
            ctx.lineCap = 'round';
            ctx.lineTo(pos.x, pos.y);
            ctx.stroke();
            if (e.cancelable) e.preventDefault();
        }

        function stopDrawing() {
            isDrawing = false;
        }

        // Maus-Events (PC)
        canvas.addEventListener('mousedown', startDrawing);
        canvas.addEventListener('mousemove', draw);
        canvas.addEventListener('mouseup', stopDrawing);
        canvas.addEventListener('mouseleave', stopDrawing);

        // Touch-Events (Smartphone/Tablet)
        canvas.addEventListener('touchstart', startDrawing, { passive: false });
        canvas.addEventListener('touchmove', draw, { passive: false });
        canvas.addEventListener('touchend', stopDrawing);

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            drawCourtLines();
        }

        function downloadPlay() {
            const link = document.createElement('a');
            link.download = 'spielzug.png';
            link.href = canvas.toDataURL();
            link.click();
        }
    </script>
</body>
</html>
