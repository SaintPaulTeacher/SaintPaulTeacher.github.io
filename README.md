[dakota_mdewakanton_regional_migration_map (1).html](https://github.com/user-attachments/files/29276150/dakota_mdewakanton_regional_migration_map.1.html)
# SaintPaulTeacher.github.io
Dakota Migration Map
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dakota Mdewakanton Regional Migration Map - Seesaw Classroom Pack</title>
    <!-- Tailwind CSS for high-fidelity responsive styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts for friendly, legible typography -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #0f172a;
        }
        
        .student-font {
            font-family: 'Fredoka', sans-serif;
        }

        /* Customize scrollbars */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #1e293b;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 99px;
        }

        /* Pulse and shake animations for matching game feedback */
        @keyframes pulse-green {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7); }
            50% { transform: scale(1.05); box-shadow: 0 0 0 10px rgba(16, 185, 129, 0); }
        }
        .success-pulse {
            animation: pulse-green 1s ease-in-out;
        }
        
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }
        .error-shake {
            animation: shake 0.3s ease-in-out;
        }

        /* Smooth vector map styling */
        .map-target {
            cursor: pointer;
            transition: all 0.2s ease-in-out;
        }
        .map-target:hover {
            fill-opacity: 0.8;
            stroke-width: 3px !important;
        }

        /* Landmark styling */
        .landmark-target {
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .landmark-target:hover {
            transform: scale(1.15) translateY(-2px);
            filter: drop-shadow(0 10px 15px rgba(245, 158, 11, 0.4));
        }

        /* Compass pointer hover states */
        .compass-pointer {
            cursor: pointer;
            transition: transform 0.2s ease, fill 0.2s ease;
        }
        .compass-pointer:hover {
            transform: scale(1.08);
            fill: #6366f1 !important;
        }
    </style>
</head>
<body class="text-slate-100 min-h-screen flex flex-col antialiased student-font">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Top Navigation Header -->
    <header class="border-b border-slate-800 bg-slate-900/90 backdrop-blur px-6 py-4 sticky top-0 z-50 flex flex-wrap items-center justify-between gap-4">
        <div class="flex items-center space-x-3">
            <div class="bg-indigo-600 text-white p-2.5 rounded-2xl shadow-lg font-bold text-xl flex items-center justify-center shadow-indigo-600/20">
                🧭
            </div>
            <div>
                <h1 class="text-xl font-extrabold tracking-tight text-white flex items-center gap-2">
                    Dakota Mdewakanton Regional Migration Map <span class="bg-indigo-500/20 text-indigo-300 text-[11px] font-bold px-2 py-0.5 rounded-full uppercase tracking-wider">Compass Edition</span>
                </h1>
                <p class="text-xs text-slate-400 font-medium font-sans">Dakota Seasonal Migration Cycles, Cardinal Directions (Tatúye Tópa) &amp; Modern Landmarks</p>
            </div>
        </div>

        <!-- Tab Controls -->
        <div class="flex items-center gap-2 bg-slate-950 p-1.5 rounded-2xl border border-slate-800">
            <button id="tab-btn-explorer" onclick="switchTab('explorer')" class="bg-amber-500 text-slate-950 px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200">
                🌍 1. Student Explorer
            </button>
            <button id="tab-btn-game" onclick="switchTab('game')" class="text-slate-400 hover:text-white hover:bg-slate-900 px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200">
                ✏️ 2. Practice Board
            </button>
            <button id="tab-btn-teacher" onclick="switchTab('teacher')" class="text-slate-400 hover:text-white hover:bg-slate-900 px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200">
                📋 3. Seesaw Teacher Hub
            </button>
        </div>
    </header>

    <!-- Main Workspace Container -->
    <main class="flex-1 p-6 overflow-hidden">
        
        <!-- TAB 1: STUDENT EXPLORER MAP -->
        <section id="tab-explorer" class="grid grid-cols-1 lg:grid-cols-12 gap-6 h-full">
            
            <!-- Map Card (7/12 cols) -->
            <div class="lg:col-span-7 bg-slate-950/60 border border-slate-800 rounded-3xl flex flex-col shadow-2xl overflow-hidden relative min-h-[480px]">
                <div class="p-4 border-b border-slate-800 bg-slate-900/40 flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-400 flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-indigo-500 animate-pulse"></span>
                        Map Explorer: Learn, Listen &amp; Navigate Regional Lands
                    </span>
                    <span class="text-xs text-slate-500 font-sans font-semibold">Hover pins 📍 for landmarks, directions 🧭 or camps!</span>
                </div>

                <!-- Interactive SVG Map Canvas -->
                <div class="flex-1 relative bg-slate-950/20 p-4 flex items-center justify-center">
                    <!-- Glassmorphic Live Tooltip for landmarks, directions and campsites -->
                    <div id="landmark-tooltip" class="absolute pointer-events-none opacity-0 bg-slate-900/95 border border-indigo-500/30 text-white rounded-2xl p-3 shadow-2xl transition-all duration-200 z-40 max-w-[280px]">
                        <h4 id="tooltip-title" class="font-bold text-sm text-indigo-400">Landmark</h4>
                        <p id="tooltip-desc" class="text-xs text-slate-300 mt-1 font-sans leading-relaxed">Description goes here.</p>
                        <span id="tooltip-footer" class="text-[9px] text-slate-500 mt-1.5 block font-sans uppercase tracking-wider">📍 Modern Twin Cities Landmark</span>
                    </div>

                    <svg id="tc-student-svg-map" class="w-full h-full max-h-[480px] select-none" viewBox="0 0 800 550" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <pattern id="explorer-grid" width="40" height="40" patternUnits="userSpaceOnUse">
                                <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#334155" stroke-width="0.5" stroke-opacity="0.1"/>
                            </pattern>
                        </defs>
                        <rect width="100%" height="100%" fill="url(#explorer-grid)" />

                        <!-- Waterways -->
                        <!-- Lake Minnetonka -->
                        <path d="M 30 200 Q 50 170 80 180 T 110 210 T 80 250 T 40 230 Z" fill="#1e293b" stroke="#38bdf8" stroke-width="3" opacity="0.9" />
                        <text x="75" y="215" fill="#38bdf8" font-size="11" font-weight="800" text-anchor="middle">LAKE MINNETONKA</text>

                        <!-- Bde Maka Ska -->
                        <ellipse cx="280" cy="220" rx="16" ry="12" fill="#1e293b" stroke="#38bdf8" stroke-width="2" />
                        <text x="280" y="244" fill="#38bdf8" font-size="9" font-weight="600" text-anchor="middle">Bde Maka Ska</text>

                        <!-- Minnesota River -->
                        <path d="M 60 520 Q 150 510 230 480 T 320 440 T 410 390 T 450 330" fill="none" stroke="#38bdf8" stroke-width="8" stroke-linecap="round" opacity="0.4"/>
                        <path id="exp-mn-river" d="M 60 520 Q 150 510 230 480 T 320 440 T 410 390 T 450 330" fill="none" stroke="#0284c7" stroke-width="3" stroke-linecap="round"/>
                        <text fill="#38bdf8" font-size="11" font-weight="700" opacity="0.8">
                            <textPath href="#exp-mn-river" startOffset="30%">MINNESOTA RIVER</textPath>
                        </text>

                        <!-- Mississippi River -->
                        <path d="M 280 40 Q 300 130 330 180 T 450 330 T 490 350 T 560 320 T 630 350 T 780 400" fill="none" stroke="#38bdf8" stroke-width="10" stroke-linecap="round" opacity="0.4"/>
                        <path id="exp-ms-river" d="M 280 40 Q 300 130 330 180 T 450 330 T 490 350 T 560 320 T 630 350 T 780 400" fill="none" stroke="#0284c7" stroke-width="4" stroke-linecap="round" />
                        <text fill="#38bdf8" font-size="11" font-weight="700" opacity="0.8">
                            <textPath href="#exp-ms-river" startOffset="15%">MISSISSIPPI RIVER</textPath>
                        </text>

                        <!-- Cities (Minneapolis / St Paul) -->
                        <g transform="translate(330, 150)">
                            <circle cx="0" cy="0" r="4" fill="#ffffff" stroke="#475569" stroke-width="1.5"/>
                            <text x="8" y="-5" fill="#94a3b8" font-size="10" font-weight="700">MINNEAPOLIS</text>
                        </g>
                        <g transform="translate(560, 250)">
                            <circle cx="0" cy="0" r="4" fill="#ffffff" stroke="#475569" stroke-width="1.5"/>
                            <text x="8" y="-5" fill="#94a3b8" font-size="10" font-weight="700">SAINT PAUL</text>
                        </g>

                        <!-- Modern Landmarks Layer -->
                        <!-- Landmark A: Stone Arch Bridge (Mpls) -->
                        <g class="landmark-target" transform="translate(310, 130)"
                           onmouseover="showLandmarkTooltip(event, 'stonearch')" 
                           onmousemove="moveLandmarkTooltip(event)" 
                           onmouseout="hideLandmarkTooltip()">
                            <circle cx="0" cy="0" r="16" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
                            <text y="4" font-size="12" text-anchor="middle">🌉</text>
                            <text y="24" fill="#f59e0b" font-size="8" font-weight="700" text-anchor="middle" font-family="sans-serif">Stone Arch</text>
                        </g>

                        <!-- Landmark B: Minnesota State Capitol (St Paul) -->
                        <g class="landmark-target" transform="translate(550, 215)"
                           onmouseover="showLandmarkTooltip(event, 'capitol')" 
                           onmousemove="moveLandmarkTooltip(event)" 
                           onmouseout="hideLandmarkTooltip()">
                            <circle cx="0" cy="0" r="16" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
                            <text y="4" font-size="12" text-anchor="middle">🏛️</text>
                            <text y="24" fill="#f59e0b" font-size="8" font-weight="700" text-anchor="middle" font-family="sans-serif">Capitol</text>
                        </g>

                        <!-- Landmark C: Mall of America (Bloomington) -->
                        <g class="landmark-target" transform="translate(350, 440)"
                           onmouseover="showLandmarkTooltip(event, 'moa')" 
                           onmousemove="moveLandmarkTooltip(event)" 
                           onmouseout="hideLandmarkTooltip()">
                            <circle cx="0" cy="0" r="16" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
                            <text y="4" font-size="12" text-anchor="middle">🎡</text>
                            <text y="24" fill="#f59e0b" font-size="8" font-weight="700" text-anchor="middle" font-family="sans-serif">MoA</text>
                        </g>

                        <!-- Landmark D: Minnehaha Falls (Mpls) -->
                        <g class="landmark-target" transform="translate(390, 250)"
                           onmouseover="showLandmarkTooltip(event, 'minnehaha')" 
                           onmousemove="moveLandmarkTooltip(event)" 
                           onmouseout="hideLandmarkTooltip()">
                            <circle cx="0" cy="0" r="16" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
                            <text y="4" font-size="12" text-anchor="middle">🌊</text>
                            <text y="24" fill="#f59e0b" font-size="8" font-weight="700" text-anchor="middle" font-family="sans-serif">Minnehaha</text>
                        </g>

                        <!-- Map Interactive Hotspot Bubbles -->
                        <!-- 1. SPRING: Bdote -->
                        <g onclick="selectExplorerSite('spring')" class="map-target group" transform="translate(450, 330)">
                            <circle cx="0" cy="0" r="28" fill="#1e3a8a" fill-opacity="0.6" stroke="#3b82f6" stroke-width="2" class="transition-all duration-300 group-hover:scale-110"/>
                            <circle cx="0" cy="0" r="18" fill="#3b82f6"/>
                            <text y="4" font-family="Fredoka" font-size="14" font-weight="700" fill="#ffffff" text-anchor="middle">🌸</text>
                        </g>

                        <!-- 2. EARLY SUMMER: Indian Mounds -->
                        <g onclick="selectExplorerSite('early-summer')" class="map-target group" transform="translate(590, 255)">
                            <circle cx="0" cy="0" r="28" fill="#064e3b" fill-opacity="0.6" stroke="#10b981" stroke-width="2" class="transition-all duration-300 group-hover:scale-110"/>
                            <circle cx="0" cy="0" r="18" fill="#10b981"/>
                            <text y="4" font-family="Fredoka" font-size="14" font-weight="700" fill="#ffffff" text-anchor="middle">☀️</text>
                        </g>

                        <!-- 3. LATE SUMMER: Kaposia Landing -->
                        <g onclick="selectExplorerSite('later-summer')" class="map-target group" transform="translate(580, 335)">
                            <circle cx="0" cy="0" r="28" fill="#022c22" fill-opacity="0.6" stroke="#059669" stroke-width="2" class="transition-all duration-300 group-hover:scale-110"/>
                            <circle cx="0" cy="0" r="18" fill="#059669"/>
                            <text y="4" font-family="Fredoka" font-size="14" font-weight="700" fill="#ffffff" text-anchor="middle">🌿</text>
                        </g>

                        <!-- 4. FALL: Lake Minnetonka -->
                        <g onclick="selectExplorerSite('fall')" class="map-target group" transform="translate(95, 230)">
                            <circle cx="0" cy="0" r="28" fill="#78350f" fill-opacity="0.6" stroke="#f59e0b" stroke-width="2" class="transition-all duration-300 group-hover:scale-110"/>
                            <circle cx="0" cy="0" r="18" fill="#f59e0b"/>
                            <text y="4" font-family="Fredoka" font-size="14" font-weight="700" fill="#ffffff" text-anchor="middle">🍂</text>
                        </g>

                        <!-- 5. WINTER: Minnesota River Bluffs -->
                        <g onclick="selectExplorerSite('winter')" class="map-target group" transform="translate(240, 470)">
                            <circle cx="0" cy="0" r="28" fill="#701a75" fill-opacity="0.6" stroke="#ec4899" stroke-width="2" class="transition-all duration-300 group-hover:scale-110"/>
                            <circle cx="0" cy="0" r="18" fill="#ec4899"/>
                            <text y="4" font-family="Fredoka" font-size="14" font-weight="700" fill="#ffffff" text-anchor="middle">❄️</text>
                        </g>

                        <!-- High Fidelity Dakota Compass Rose (Tatúye Tópa) -->
                        <g transform="translate(710, 85)" class="select-none">
                            <circle cx="0" cy="0" r="32" fill="#0f172a" stroke="#475569" stroke-width="1.5" />
                            <!-- Axis lines -->
                            <line x1="0" y1="-26" x2="0" y2="26" stroke="#334155" stroke-dasharray="2 2" stroke-width="1"/>
                            <line x1="-26" y1="0" x2="26" y2="0" stroke="#334155" stroke-dasharray="2 2" stroke-width="1"/>
                            
                            <!-- North Arrow: Wazíyata -->
                            <g class="compass-pointer" onclick="selectExplorerSite('north')"
                               onmouseover="showDirectionTooltip(event, 'dir-north')" 
                               onmousemove="moveLandmarkTooltip(event)" 
                               onmouseout="hideLandmarkTooltip()">
                                <polygon points="0,-26 5,-5 0,0" fill="#ef4444"/>
                                <polygon points="0,-26 -5,-5 0,0" fill="#b91c1c"/>
                                <text x="0" y="-31" fill="#ef4444" font-size="8" font-weight="900" text-anchor="middle">N</text>
                            </g>
                            
                            <!-- South Arrow: Itókaǧata -->
                            <g class="compass-pointer" onclick="selectExplorerSite('south')"
                               onmouseover="showDirectionTooltip(event, 'dir-south')" 
                               onmousemove="moveLandmarkTooltip(event)" 
                               onmouseout="hideLandmarkTooltip()">
                                <polygon points="0,26 5,5 0,0" fill="#f8fafc"/>
                                <polygon points="0,26 -5,5 0,0" fill="#cbd5e1"/>
                                <text x="0" y="38" fill="#f8fafc" font-size="8" font-weight="900" text-anchor="middle">S</text>
                            </g>

                            <!-- East Arrow: Wiyóhiŋyaŋpata -->
                            <g class="compass-pointer" onclick="selectExplorerSite('east')"
                               onmouseover="showDirectionTooltip(event, 'dir-east')" 
                               onmousemove="moveLandmarkTooltip(event)" 
                               onmouseout="hideLandmarkTooltip()">
                                <polygon points="26,0 5,5 0,0" fill="#eab308"/>
                                <polygon points="26,0 5,-5 0,0" fill="#ca8a04"/>
                                <text x="32" y="3" fill="#eab308" font-size="8" font-weight="900" text-anchor="start">E</text>
                            </g>

                            <!-- West Arrow: Wiyóȟpeyata -->
                            <g class="compass-pointer" onclick="selectExplorerSite('west')"
                               onmouseover="showDirectionTooltip(event, 'dir-west')" 
                               onmousemove="moveLandmarkTooltip(event)" 
                               onmouseout="hideLandmarkTooltip()">
                                <polygon points="-26,0 -5,5 0,0" fill="#64748b"/>
                                <polygon points="-26,0 -5,-5 0,0" fill="#334155"/>
                                <text x="-32" y="3" fill="#94a3b8" font-size="8" font-weight="900" text-anchor="end">W</text>
                            </g>

                            <!-- Inner Ring -->
                            <circle cx="0" cy="0" r="6" fill="#1e293b" stroke="#475569" stroke-width="1"/>
                        </g>
                    </svg>
                </div>
            </div>

            <!-- Details Panel (5/12 cols) -->
            <div class="lg:col-span-5 flex flex-col justify-between bg-slate-900 border border-slate-850 p-6 rounded-3xl shadow-xl min-h-[400px]">
                <div id="explorer-default-msg" class="flex flex-col items-center justify-center text-center py-12 flex-1">
                    <div class="w-16 h-16 rounded-2xl bg-slate-800 border border-slate-700 flex items-center justify-center mb-4 text-slate-400">
                        🧭
                    </div>
                    <h3 class="text-lg font-bold text-slate-100 mb-2">Tap a Season Camp or Compass Pointer!</h3>
                    <p class="text-sm text-slate-400 max-w-sm leading-relaxed">Select any colorful campground bubble, or tap the directions on the compass rose to learn the traditional Dakota terms, hear proper pronunciation guides, and understand indigenous geographical relationships.</p>
                </div>

                <div id="explorer-content" class="hidden flex-col flex-1 justify-between gap-4">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span id="exp-badge" class="px-3 py-1 rounded-full text-xs font-bold tracking-wider uppercase"></span>
                            <!-- Audio Pronunciation Button -->
                            <button id="exp-audio-btn" onclick="playExplorerAudio()" class="bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold px-4 py-2 rounded-xl text-xs flex items-center gap-2 transition-all">
                                <span id="exp-audio-icon">🔊</span> Hear Pronunciation
                            </button>
                        </div>
                        <h2 id="exp-dakota-title" class="text-2xl font-extrabold text-white"></h2>
                        <p id="exp-pronunciation-guide" class="text-xs text-amber-400 font-sans font-semibold"></p>
                        <h4 id="exp-modern-title" class="text-sm text-slate-400 font-sans font-medium flex items-center gap-1.5 mt-1"></h4>
                    </div>

                    <div class="space-y-4">
                        <div class="bg-slate-950/50 p-4 rounded-2xl border border-slate-800/60">
                            <h5 id="story-header-traditional" class="text-xs font-bold text-amber-400 uppercase tracking-widest mb-1.5">⛺ Historical Camp Story</h5>
                            <p id="exp-story-past" class="text-sm text-slate-300 leading-relaxed"></p>
                        </div>

                        <div class="bg-slate-950/50 p-4 rounded-2xl border border-slate-800/60">
                            <h5 id="story-header-modern" class="text-xs font-bold text-emerald-400 uppercase tracking-widest mb-1.5">🌳 Today's Land Use</h5>
                            <p id="exp-story-present" class="text-sm text-slate-300 leading-relaxed"></p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 2: INTERACTIVE PRACTICE BOARD -->
        <section id="tab-game" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-6 h-full">
            <!-- Sandbox Map (7/12 cols) -->
            <div class="lg:col-span-7 bg-slate-950/60 border border-slate-800 rounded-3xl flex flex-col shadow-2xl overflow-hidden relative min-h-[480px]">
                <div class="p-4 border-b border-slate-800 bg-slate-900/40 flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-400">
                        📍 2. Practice matching camps &amp; directions before submitting!
                    </span>
                    <button onclick="resetGame()" class="text-xs text-slate-400 hover:text-white bg-slate-900 border border-slate-850 px-3 py-1.5 rounded-xl transition">
                        🔄 Reset Practice Board
                    </button>
                </div>

                <!-- Sandbox Coordinates Outline Map -->
                <div class="flex-1 relative bg-slate-950/20 p-4 flex items-center justify-center">
                    <svg id="tc-game-svg-map" class="w-full h-full max-h-[480px] select-none" viewBox="0 0 800 550" xmlns="http://www.w3.org/2000/svg">
                        <rect width="100%" height="100%" fill="#0a0f1d" />

                        <!-- Waterways (Simplified outline format) -->
                        <path d="M 30 200 Q 50 170 80 180 T 110 210 T 80 250 T 40 230 Z" fill="#131b2e" stroke="#1d4ed8" stroke-width="2" opacity="0.6"/>
                        <ellipse cx="280" cy="220" rx="16" ry="12" fill="#131b2e" stroke="#1d4ed8" stroke-width="1.5" opacity="0.6"/>
                        <path d="M 60 520 Q 150 510 230 480 T 320 440 T 410 390 T 450 330" fill="none" stroke="#1d4ed8" stroke-width="5" stroke-linecap="round" opacity="0.4"/>
                        <path d="M 280 40 Q 300 130 330 180 T 450 330 T 490 350 T 560 320 T 630 350 T 780 400" fill="none" stroke="#1d4ed8" stroke-width="6" stroke-linecap="round" opacity="0.4"/>

                        <!-- Cities -->
                        <g transform="translate(330, 150)" opacity="0.4">
                            <circle cx="0" cy="0" r="3" fill="#ffffff" />
                            <text x="8" y="-5" fill="#64748b" font-size="9" font-weight="700">MINNEAPOLIS</text>
                        </g>
                        <g transform="translate(560, 250)" opacity="0.4">
                            <circle cx="0" cy="0" r="3" fill="#ffffff" />
                            <text x="8" y="-5" fill="#64748b" font-size="9" font-weight="700">SAINT PAUL</text>
                        </g>

                        <!-- Dotted directional guide lines -->
                        <g opacity="0.15">
                            <line x1="400" y1="70" x2="400" y2="480" stroke="#3b82f6" stroke-width="2" stroke-dasharray="5 5"/>
                            <line x1="75" y1="275" x2="725" y2="275" stroke="#3b82f6" stroke-width="2" stroke-dasharray="5 5"/>
                        </g>

                        <!-- Dotted outlines for landmarks to aid map reading -->
                        <g opacity="0.3">
                            <circle cx="310" cy="130" r="8" fill="none" stroke="#64748b" stroke-dasharray="2 2" stroke-width="1.5"/>
                            <text x="310" y="145" fill="#64748b" font-size="7" font-weight="600" text-anchor="middle">Stone Arch Bridge</text>
                            
                            <circle cx="550" cy="215" r="8" fill="none" stroke="#64748b" stroke-dasharray="2 2" stroke-width="1.5"/>
                            <text x="550" y="230" fill="#64748b" font-size="7" font-weight="600" text-anchor="middle">Capitol</text>

                            <circle cx="350" cy="440" r="8" fill="none" stroke="#64748b" stroke-dasharray="2 2" stroke-width="1.5"/>
                            <text x="350" y="455" fill="#64748b" font-size="7" font-weight="600" text-anchor="middle">MOA</text>

                            <circle cx="390" cy="250" r="8" fill="none" stroke="#64748b" stroke-dasharray="2 2" stroke-width="1.5"/>
                            <text x="390" y="265" fill="#64748b" font-size="7" font-weight="600" text-anchor="middle">Minnehaha</text>
                        </g>

                        <!-- Campsites Hotspot Labels (A, B, C, D, E) -->
                        <!-- A: Fall (Lake Minnetonka) -->
                        <g id="hotspot-fall" onclick="clickMapHotspot('fall')" class="cursor-pointer group" transform="translate(95, 230)">
                            <circle cx="0" cy="0" r="28" fill="#1e293b" stroke="#475569" stroke-width="2" stroke-dasharray="4 4" id="circle-fall" class="transition-all duration-350"/>
                            <text id="text-fall" y="5" font-family="Fredoka" font-size="16" font-weight="700" fill="#94a3b8" text-anchor="middle">A</text>
                        </g>

                        <!-- B: Winter (Minnesota River Bluffs) -->
                        <g id="hotspot-winter" onclick="clickMapHotspot('winter')" class="cursor-pointer group" transform="translate(240, 470)">
                            <circle cx="0" cy="0" r="28" fill="#1e293b" stroke="#475569" stroke-width="2" stroke-dasharray="4 4" id="circle-winter" class="transition-all duration-350"/>
                            <text id="text-winter" y="5" font-family="Fredoka" font-size="16" font-weight="700" fill="#94a3b8" text-anchor="middle">B</text>
                        </g>

                        <!-- C: Spring (Bdote) -->
                        <g id="hotspot-spring" onclick="clickMapHotspot('spring')" class="cursor-pointer group" transform="translate(450, 330)">
                            <circle cx="0" cy="0" r="28" fill="#1e293b" stroke="#475569" stroke-width="2" stroke-dasharray="4 4" id="circle-spring" class="transition-all duration-350"/>
                            <text id="text-spring" y="5" font-family="Fredoka" font-size="16" font-weight="700" fill="#94a3b8" text-anchor="middle">C</text>
                        </g>

                        <!-- D: Early Summer (Indian Mounds) -->
                        <g id="hotspot-early-summer" onclick="clickMapHotspot('early-summer')" class="cursor-pointer group" transform="translate(590, 255)">
                            <circle cx="0" cy="0" r="28" fill="#1e293b" stroke="#475569" stroke-width="2" stroke-dasharray="4 4" id="circle-early-summer" class="transition-all duration-350"/>
                            <text id="text-early-summer" y="5" font-family="Fredoka" font-size="16" font-weight="700" fill="#94a3b8" text-anchor="middle">D</text>
                        </g>

                        <!-- E: Late Summer (Kaposia Landing) -->
                        <g id="hotspot-later-summer" onclick="clickMapHotspot('later-summer')" class="cursor-pointer group" transform="translate(580, 335)">
                            <circle cx="0" cy="0" r="28" fill="#1e293b" stroke="#475569" stroke-width="2" stroke-dasharray="4 4" id="circle-later-summer" class="transition-all duration-350"/>
                            <text id="text-later-summer" y="5" font-family="Fredoka" font-size="16" font-weight="700" fill="#94a3b8" text-anchor="middle">E</text>
                        </g>

                        <!-- Cardinal Directions Interactive Hotspots (N, S, E, W) -->
                        <!-- North Hotspot -->
                        <g id="hotspot-north" onclick="clickMapHotspot('north')" class="cursor-pointer group" transform="translate(400, 45)">
                            <circle cx="0" cy="0" r="24" fill="#0f172a" stroke="#818cf8" stroke-width="2" stroke-dasharray="3 3" id="circle-north" class="transition-all duration-350"/>
                            <text id="text-north" y="4" font-family="Fredoka" font-size="12" font-weight="700" fill="#818cf8" text-anchor="middle">N</text>
                        </g>

                        <!-- South Hotspot -->
                        <g id="hotspot-south" onclick="clickMapHotspot('south')" class="cursor-pointer group" transform="translate(400, 505)">
                            <circle cx="0" cy="0" r="24" fill="#0f172a" stroke="#818cf8" stroke-width="2" stroke-dasharray="3 3" id="circle-south" class="transition-all duration-350"/>
                            <text id="text-south" y="4" font-family="Fredoka" font-size="12" font-weight="700" fill="#818cf8" text-anchor="middle">S</text>
                        </g>

                        <!-- East Hotspot -->
                        <g id="hotspot-east" onclick="clickMapHotspot('east')" class="cursor-pointer group" transform="translate(750, 275)">
                            <circle cx="0" cy="0" r="24" fill="#0f172a" stroke="#818cf8" stroke-width="2" stroke-dasharray="3 3" id="circle-east" class="transition-all duration-350"/>
                            <text id="text-east" y="4" font-family="Fredoka" font-size="12" font-weight="700" fill="#818cf8" text-anchor="middle">E</text>
                        </g>

                        <!-- West Hotspot -->
                        <g id="hotspot-west" onclick="clickMapHotspot('west')" class="cursor-pointer group" transform="translate(50, 275)">
                            <circle cx="0" cy="0" r="24" fill="#0f172a" stroke="#818cf8" stroke-width="2" stroke-dasharray="3 3" id="circle-west" class="transition-all duration-350"/>
                            <text id="text-west" y="4" font-family="Fredoka" font-size="12" font-weight="700" fill="#818cf8" text-anchor="middle">W</text>
                        </g>
                    </svg>
                </div>
            </div>

            <!-- Word Bank Panel (5/12 cols) -->
            <div class="lg:col-span-5 flex flex-col justify-between bg-slate-900 border border-slate-850 p-6 rounded-3xl shadow-xl overflow-y-auto max-h-[640px]">
                <div>
                    <h3 class="text-base font-bold text-amber-400 mb-1 flex items-center gap-1.5">🎯 Word Bank challenges</h3>
                    <p class="text-xs text-slate-400 mb-4 font-sans leading-relaxed">Match all 5 Seasonal Campsites (A-E) and the 4 Cardinal Directions (N, S, E, W) by selecting a card, then tapping its slot on the map outline!</p>
                    
                    <!-- Section A: Campgrounds -->
                    <div class="mb-5">
                        <h4 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2 flex items-center gap-2">
                            <span>⛺</span> Campsites &amp; Seasonal Regions
                        </h4>
                        <div class="space-y-2.5" id="word-bank-container">
                            <!-- Card: Spring (C) -->
                            <div id="card-spring" onclick="selectGameCard('spring')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-slate-750 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">🌸</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-blue-400">Bdóte</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">Maple Sugar &amp; River Confluence (Spring)</p>
                                    </div>
                                </div>
                                <span id="label-spring" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Early Summer (D) -->
                            <div id="card-early-summer" onclick="selectGameCard('early-summer')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-slate-750 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">☀️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-emerald-400">Wic̣aḣapi</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">Ancient Bluff Burial Sites (Early Summer)</p>
                                    </div>
                                </div>
                                <span id="label-early-summer" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Late Summer (E) -->
                            <div id="card-later-summer" onclick="selectGameCard('later-summer')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-slate-750 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">🌿</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-teal-400">Kapóža</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">River Farming Villages (Late Summer)</p>
                                    </div>
                                </div>
                                <span id="label-later-summer" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Fall (A) -->
                            <div id="card-fall" onclick="selectGameCard('fall')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-slate-750 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">🍂</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-amber-400">Psíŋ</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">Wild Rice Harvest &amp; Deer Hunts (Fall)</p>
                                    </div>
                                </div>
                                <span id="label-fall" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Winter (B) -->
                            <div id="card-winter" onclick="selectGameCard('winter')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-slate-750 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">❄️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-pink-400">Waŋyáŋka</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">Winter Bluffs Protection (Winter)</p>
                                    </div>
                                </div>
                                <span id="label-winter" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>
                        </div>
                    </div>

                    <!-- Section B: Cardinal Directions -->
                    <div class="mb-4">
                        <h4 class="text-xs font-bold text-indigo-400 uppercase tracking-widest mb-2 flex items-center gap-2">
                            <span>🧭</span> Tatúye Tópa (Cardinal Directions)
                        </h4>
                        <div class="space-y-2.5" id="direction-bank-container">
                            <!-- Card: Wazíyata (N) -->
                            <div id="card-north" onclick="selectGameCard('north')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-indigo-950/40 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">⬆️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-indigo-400">Wazíyata</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">North Wind • Hardship &amp; Cleansing</p>
                                    </div>
                                </div>
                                <span id="label-north" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Itókaǧata (S) -->
                            <div id="card-south" onclick="selectGameCard('south')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-indigo-950/40 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">⬇️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-indigo-400">Itókaǧata</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">South Wind • Warmth &amp; Life Growth</p>
                                    </div>
                                </div>
                                <span id="label-south" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Wiyóhiŋyaŋpata (E) -->
                            <div id="card-east" onclick="selectGameCard('east')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-indigo-950/40 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">➡️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-indigo-400">Wiyóhiŋyaŋpata</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">East • Sunrise, New Light &amp; Wisdom</p>
                                    </div>
                                </div>
                                <span id="label-east" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>

                            <!-- Card: Wiyóȟpeyata (W) -->
                            <div id="card-west" onclick="selectGameCard('west')" class="p-2.5 bg-slate-950 border border-slate-800 rounded-2xl flex items-center justify-between cursor-pointer hover:border-indigo-950/40 transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="text-lg">⬅️</span>
                                    <div>
                                        <h4 class="font-bold text-xs text-indigo-400">Wiyóȟpeyata</h4>
                                        <p class="text-[10px] text-slate-500 font-sans">West • Thunderbird &amp; Rainwater Cycles</p>
                                    </div>
                                </div>
                                <span id="label-west" class="text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg">Unplaced</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Seesaw Activity Simulation Box -->
                <div class="bg-slate-950 p-4 rounded-2xl border border-slate-850 space-y-3 mt-4">
                    <h4 class="text-xs font-bold text-slate-300 flex items-center gap-1.5 font-sans">
                        🎤 Voice Answer Practice Recording
                    </h4>
                    <p class="text-[11px] text-slate-400 font-sans leading-relaxed">
                        In Seesaw, students click the microphone <span class="bg-slate-800 text-[10px] px-1.5 py-0.5 rounded-md text-white border border-slate-700">🎤</span> to read their answers. Click the speaker script to practice reading the campsites and Tatúye Tópa:
                    </p>
                    <button id="practice-cue-btn" onclick="playSpeechCue()" class="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-bold py-2.5 rounded-xl text-xs flex items-center justify-center gap-2 transition">
                        Practice Speaking Lesson Script 📢
                    </button>
                </div>
            </div>
        </section>

        <!-- TAB 3: SEESAW TEACHER HUB & RESOURCES -->
        <section id="tab-teacher" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-6 h-full overflow-y-auto">
            
            <!-- Seesaw Copy Paste Instructions Card (7/12 cols) -->
            <div class="lg:col-span-7 bg-slate-900 border border-slate-850 p-6 rounded-3xl shadow-xl flex flex-col justify-between gap-6">
                <div>
                    <h3 class="text-lg font-bold text-amber-400 mb-2 flex items-center gap-2">
                        📋 Seesaw Activity Copy-Paste Instructions
                    </h3>
                    <p class="text-xs text-slate-400 font-sans mb-4 leading-relaxed">
                        Copy these ready-made instructions containing official Seesaw shortcut codes to paste directly into your <strong>Seesaw Activity Creator</strong>.
                    </p>

                    <!-- Instruction Box -->
                    <div class="bg-slate-950 p-4 rounded-2xl border border-slate-850 space-y-4">
                        <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                            <span class="text-xs font-bold text-slate-300 uppercase tracking-widest font-sans">Seesaw Student Prompts</span>
                            <button onclick="copyInstructions()" class="bg-indigo-600 hover:bg-indigo-500 text-white font-bold px-3 py-1.5 rounded-xl text-xs transition">
                                Copy Text 📋
                            </button>
                        </div>
                        <textarea id="seesaw-instruction-text" readonly class="w-full h-48 bg-slate-950 text-slate-300 text-xs font-sans leading-relaxed resize-none focus:outline-none">
1. Tap the :add: button to start this activity.
2. Use the :label: tool to label the letters A, B, C, D, and E with the correct Dakota campground name from the word bank.
3. Label the cardinal directions N, S, E, and W with their traditional Dakota terms:
   - Wazíyata (North) ❄️
   - Itókaǧata (South) ☀️
   - Wiyóhiŋyaŋpata (East) 🌅
   - Wiyóȟpeyata (West) ⛈️
4. Use the :draw: tool (pencil or pen) to sketch simple geographic elements like trees, lodges, or wild rice stalks near their camps.
5. Identify the modern landmarks (Stone Arch Bridge 🌉, State Capitol 🏛️, Mall of America 🎡, and Minnehaha Falls 🌊) to connect ancestral geography with modern cities.
6. Tap the :mic: tool and practice reading the campsite and direction terms out loud:
   - "Campsites: A (Psíŋ), B (Waŋyáŋka), C (Bdóte), D (Wic̣aḣapi), E (Kapóža)"
   - "Tatúye Tópa: Wazíyata, Itókaǧata, Wiyóhiŋyaŋpata, Wiyóȟpeyata"
7. Tap the :check: button to post your work!</textarea>
                    </div>
                </div>

                <!-- Seesaw Shortcut Codes Guide -->
                <div class="bg-slate-950 p-4 rounded-2xl border border-slate-850">
                    <h4 class="text-xs font-bold text-slate-300 mb-3 font-sans">✨ Seesaw Shortcut Icon Cheat Sheet</h4>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-[11px] text-slate-400 font-sans">
                        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-850 p-1.5 rounded-xl">
                            <strong class="text-slate-200">:add:</strong> ➕ Add Response
                        </div>
                        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-850 p-1.5 rounded-xl">
                            <strong class="text-slate-200">:mic:</strong> 🎤 Microphone
                        </div>
                        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-850 p-1.5 rounded-xl">
                            <strong class="text-slate-200">:label:</strong> 📝 Label Tool
                        </div>
                        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-850 p-1.5 rounded-xl">
                            <strong class="text-slate-200">:draw:</strong> ✏️ Drawing Tools
                        </div>
                    </div>
                </div>
            </div>

            <!-- Template Exporter Card (5/12 cols) -->
            <div class="lg:col-span-5 bg-slate-900 border border-slate-850 p-6 rounded-3xl shadow-xl flex flex-col justify-between gap-6">
                <div>
                    <h3 class="text-lg font-bold text-emerald-400 mb-2">📁 Download Seesaw Student Worksheet</h3>
                    <p class="text-xs text-slate-400 font-sans mb-4 leading-relaxed">
                        Export this high-contrast outline worksheet. Upload it inside Seesaw as the <strong>Student Canvas Template</strong> so students can easily write, draw, and label their seasons and directions.
                    </p>

                    <!-- Preview of Template Canvas -->
                    <div class="border-2 border-dashed border-slate-700 bg-slate-950 p-4 rounded-2xl flex items-center justify-center relative group overflow-hidden">
                        <!-- Canvas Node -->
                        <canvas id="template-canvas" width="400" height="280" class="w-full h-auto bg-white rounded-lg"></canvas>
                        
                        <div class="absolute inset-0 bg-slate-950/80 backdrop-blur-sm opacity-0 group-hover:opacity-100 flex items-center justify-center transition-all duration-300">
                            <p class="text-xs font-bold text-white text-center p-4">Optimized high-contrast outline worksheet featuring both campsite (A-E) and cardinal direction (N, S, E, W) label zones.</p>
                        </div>
                    </div>
                </div>

                <div class="space-y-3">
                    <button onclick="downloadSeesawTemplate()" class="w-full bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-3 rounded-2xl text-xs flex items-center justify-center gap-2 transition shadow-lg shadow-emerald-500/10">
                        💾 Download Seesaw Template (PNG)
                    </button>
                    <p class="text-[10px] text-slate-500 text-center font-sans">Exports as a standard PNG. Directly importable to the Seesaw Student Template.</p>
                </div>
            </div>
        </section>

    </main>

    <!-- Page Footer -->
    <footer class="border-t border-slate-800 bg-slate-950/85 px-6 py-4 text-center text-xs text-slate-500 font-medium">
        <p>&copy; 2026 Dakota Seasonal Cycles &amp; Tatúye Tópa Seesaw Workspace. Fully self-contained classroom pack.</p>
    </footer>

    <!-- Interactive Map Controls & Logic -->
    <script>
        const apiKey = ""; 
        let activeAudioElement = null;
        let selectedExplorerSiteId = null;

        // Landmarks metadata registry
        const landmarkDetails = {
            'stonearch': {
                title: 'Stone Arch Bridge 🌉',
                desc: 'Built in 1883 over St. Anthony Falls (Owámniyomni), which was a sacred Dakota place of water power, spiritual offerings, and summer portage.'
            },
            'capitol': {
                title: 'Minnesota State Capitol 🏛️',
                desc: 'Completed in 1905, sitting on the high bluffs overlooking the Mississippi valley where Dakota scouts kept watch.'
            },
            'moa': {
                title: 'Mall of America 🎡',
                desc: 'Opened in 1992 in Bloomington. Located near ancient Minnesota River bluff camps used as protection from winter winds.'
            },
            'minnehaha': {
                title: 'Minnehaha Falls 🌊',
                desc: 'Dakota name: Mníȟaȟa ("Curling Water"). A historic 53-foot waterfall, seasonal fishing stream, and prominent native treaty encampment grounds.'
            }
        };

        // Directions metadata registry for Tooltips
        const directionDetails = {
            'dir-north': {
                title: 'Wazíyata (North) ❄️',
                desc: 'Brings cold, cleansing winter winds. Symbolizes endurance, patience, and facing hard trials with strength. Associated with winter (Waniyetu).'
            },
            'dir-south': {
                title: 'Itókaǧata (South) ☀️',
                desc: 'The source of warmth, growth, and pleasant summer winds. Symbolizes compassion, joy, and the path that leads to happiness.'
            },
            'dir-east': {
                title: 'Wiyóhiŋyaŋpata (East) 🌅',
                desc: 'Where the sun rises and light spreads. Symbolizes new beginnings, clear understanding, wisdom, and guiding people to live good lives.'
            },
            'dir-west': {
                title: 'Wiyóȟpeyata (West) ⛈️',
                desc: 'Where the sun sets and the day ends. Home of the sacred Thunderbird (Wakíŋyaŋ) who brings life-giving rain, clean water, and storms.'
            }
        };

        // Structuring traditional Dakota words, locations, and actual phonetic guidelines
        const siteData = {
            'spring': {
                badgeColor: 'bg-blue-500/20 text-blue-300 border border-blue-500/30',
                badgeText: '🌸 Spring Season',
                dakotaTitle: 'Bdóte (The Confluence)',
                modernTitle: '📍 Fort Snelling State Park',
                word: 'Bdóte',
                pronunciationGuidance: 'bdó-te (A combined double consonant where the "b" is extremely quick, directly flowing into the "d" on the tongue, ending in a short clean "te" sound like "pet")',
                phoneticSpoken: 'Bdóte',
                historic: 'Bdóte is the sacred center of the Dakota universe and the birthplace of the Dakota people. In the spring (Wétu), families gathered here to harvest maple sap for sugar camps and gather fresh river fish.',
                modern: 'Today, Bdóte is protected within Fort Snelling State Park. It remains a deeply significant place of remembrance, education, and cultural community gatherings.'
            },
            'early-summer': {
                badgeColor: 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30',
                badgeText: '☀️ Early Summer',
                dakotaTitle: 'Wic̣aḣapi (Ancient Burial Cemetery)',
                modernTitle: '📍 Wic̣aḣapi (Indian Mounds Park)',
                word: 'Wic̣aḣapi',
                pronunciationGuidance: 'wi-čá-ȟa-pi / wee-CHÁ-ȟah-pee (The "c̣" represents the soft "ch" sound, and the "ȟ" is a deep guttural friction sound from the throat, like the "ch" in the Scottish "loch")',
                phoneticSpoken: 'Wic̣aḣapi',
                historic: 'During early summer, families set up camp high on the river bluffs. This elevated area was breezy, flood-safe, and allowed the Dakota to watch over and honor ancestors buried in the sacred cemetery mounds.',
                modern: 'In 2025, the City of Saint Paul officially restored the ancestral name Wic̣aḣapi to this sacred cemetery landscape, honoring the Dakota nation.'
            },
            'later-summer': {
                badgeColor: 'bg-teal-500/20 text-teal-300 border border-teal-500/30',
                badgeText: '🌿 Late Summer',
                dakotaTitle: 'Kapóža (Light-Burdened Village)',
                modernTitle: '📍 Kaposia Landing Park',
                word: 'Kapóža',
                pronunciationGuidance: 'ka-pó-ža / kah-POH-zha (The "ž" is a soft friction sound, pronounced exactly like the "s" in "measure" or "treasure")',
                phoneticSpoken: 'Kapóža',
                historic: 'This was a massive summer village of Mdewakanton agriculturalists. Women cultivated extensive crops of corn (waȟmíza), squash, and beans along the river bottomlands while living in robust bark lodges.',
                modern: 'The location in South St. Paul is now preserved as Kaposia Landing Park, containing educational heritage sites and continuous multi-use riverfront trails.'
            },
            'fall': {
                badgeColor: 'bg-amber-500/20 text-amber-300 border border-amber-500/30',
                badgeText: '🍂 Fall Harvest',
                dakotaTitle: 'Psíŋ (Wild Rice Fields)',
                modernTitle: '📍 Lake Minnetonka Regional Basin',
                word: 'Psíŋ',
                pronunciationGuidance: 'psíŋ / pseeŋ (The "p" is a soft, crisp lip release, and the "íŋ" is a nasalized vowel where sound passes purely through the nose without the tongue touching the roof of the mouth)',
                phoneticSpoken: 'Psíŋ',
                historic: 'During autumn (Ptanyétu), Dakota bands moved west to lakes like Minnetonka to harvest wild rice in canoes. They also hunted deer in the thick Big Woods to stock up meat and warm hides for winter.',
                modern: 'Lake Minnetonka is now a highly residential and recreational suburban basin, though indigenous groups still work to restore traditional wild rice ecosystems.'
            },
            'winter': {
                badgeColor: 'bg-pink-500/20 text-pink-300 border border-pink-500/30',
                badgeText: '❄️ Winter Refuge',
                dakotaTitle: 'Waŋyáŋka (To See / Watch)',
                modernTitle: '📍 Minnesota River Valley Bluffs',
                word: 'Waŋyáŋka',
                pronunciationGuidance: 'waŋ-yáŋ-ka / wahn-YAHN-kah (Both "aŋ" syllables are nasalized, similar to the French word "bon", where the sound resonates inside the nose rather than the mouth)',
                phoneticSpoken: 'Waŋyáŋka',
                historic: 'Winter (Waniyetu) drove families down from the freezing prairies into the deep river valleys. The high bluffs of Waŋyáŋka blocked bitter blizzards, providing timber, firewood, and deer.',
                modern: 'This valley is now the Minnesota Valley National Wildlife Refuge, offering vast protected forests, wildlife education, and trails in Bloomington.'
            },
            // Cardinal Directions Dakota Definitions
            'north': {
                badgeColor: 'bg-indigo-500/20 text-indigo-300 border border-indigo-500/30',
                badgeText: '🧭 Cardinal Direction (North)',
                dakotaTitle: 'Wazíyata',
                modernTitle: '🌬️ Cold Winter Winds & Cleansing',
                word: 'Wazíyata',
                pronunciationGuidance: 'wa-zée-yah-tah (Short, crisp syllables with gentle emphasis on the second "zee" syllable)',
                phoneticSpoken: 'Wazíyata',
                historic: 'Wazíyata represents the North direction. It brings the cold, powerful cleansing winds of winter. In Dakota philosophy, facing into the cold North winds—like the buffalo do—teaches a person patience, quiet endurance, and internal strength.',
                modern: 'Points directly towards the Northern Minnesota evergreen forests and the upper Mississippi headwaters.'
            },
            'south': {
                badgeColor: 'bg-indigo-500/20 text-indigo-300 border border-indigo-500/30',
                badgeText: '🧭 Cardinal Direction (South)',
                dakotaTitle: 'Itókaǧata',
                modernTitle: '☀️ Warmth, Growth & Summer Winds',
                word: 'Itókaǧata',
                pronunciationGuidance: 'ee-tó-kah-gah-tah (The "ǧ" is a voiced velar fricative: a soft, gurgling sound made in the back of the throat, resembling the French "r" sound)',
                phoneticSpoken: 'Itókaǧata',
                historic: 'Itókaǧata represents the South direction, the source of summer warmth, pleasant breezes, and biological growth. It symbolizes compassion, love, and the natural path leading to happiness and physical thriving.',
                modern: 'Points downstream along the Mississippi river path towards traditional agricultural lowlands.'
            },
            'east': {
                badgeColor: 'bg-indigo-500/20 text-indigo-300 border border-indigo-500/30',
                badgeText: '🧭 Cardinal Direction (East)',
                dakotaTitle: 'Wiyóhiŋyaŋpata',
                modernTitle: '🌅 Sunrise, Wisdom & New Light',
                word: 'Wiyóhiŋyaŋpata',
                pronunciationGuidance: 'wee-yó-heen-yahn-pah-tah (Features the nasalized "iŋ" and "yaŋ" vowels, where the voice hums through the nose without the tongue closing the mouth roof)',
                phoneticSpoken: 'Wiyóhiŋyaŋpata',
                historic: 'Wiyóhiŋyaŋpata is the East, where the morning sun rises and light spreads across the earth. It is the direction of beginning a new day, finding wisdom, clear understanding, and learning how to help our community.',
                modern: 'Directly aligns with the rising dawn overlooking the high limestone bluffs of modern Saint Paul.'
            },
            'west': {
                badgeColor: 'bg-indigo-500/20 text-indigo-300 border border-indigo-500/30',
                badgeText: '🧭 Cardinal Direction (West)',
                dakotaTitle: 'Wiyóȟpeyata',
                modernTitle: '⛈️ Sunset, Rainwater & Thunderbird',
                word: 'Wiyó_peyata',
                pronunciationGuidance: 'wee-yó-hpeh-yah-tah (The "ȟ" represents a deep, scraping guttural friction sound from the throat, like the "ch" in the Scottish word "loch" or German "Bach")',
                phoneticSpoken: 'Wiyóȟpeyata',
                historic: 'Wiyóȟpeyata is the West, where the sun sets to close each day. It is the sacred dwelling place of the Thunderbird (Wakíŋyaŋ) who commands life-giving rains, storms, and the clean water cycle feeding the lakes and streams.',
                modern: 'Points towards the western lake basins and wide prairies where buffalo herds historically grazed.'
            }
        };

        // Special tooltip triggers for Explorer Map directions
        function showDirectionTooltip(event, dirId) {
            const data = directionDetails[dirId];
            if (!data) return;

            const tooltip = document.getElementById('landmark-tooltip');
            const titleEl = document.getElementById('tooltip-title');
            const descEl = document.getElementById('tooltip-desc');
            const footerEl = document.getElementById('tooltip-footer');

            titleEl.innerText = data.title;
            descEl.innerText = data.desc;
            footerEl.innerText = '🧭 Traditional Dakota Cardinal Direction';

            tooltip.classList.remove('opacity-0');
            tooltip.classList.add('opacity-100');
            moveLandmarkTooltip(event);
        }

        // Live Tooltip Functions for landmarks
        function showLandmarkTooltip(event, landmarkId) {
            const data = landmarkDetails[landmarkId];
            if (!data) return;

            const tooltip = document.getElementById('landmark-tooltip');
            const titleEl = document.getElementById('tooltip-title');
            const descEl = document.getElementById('tooltip-desc');
            const footerEl = document.getElementById('tooltip-footer');

            titleEl.innerText = data.title;
            descEl.innerText = data.desc;
            footerEl.innerText = '📍 Modern Twin Cities Landmark';

            tooltip.classList.remove('opacity-0');
            tooltip.classList.add('opacity-100');
            moveLandmarkTooltip(event);
        }

        function moveLandmarkTooltip(event) {
            const tooltip = document.getElementById('landmark-tooltip');
            tooltip.style.left = (event.offsetX + 20) + 'px';
            tooltip.style.top = (event.offsetY - 40) + 'px';
        }

        function hideLandmarkTooltip() {
            const tooltip = document.getElementById('landmark-tooltip');
            tooltip.classList.remove('opacity-100');
            tooltip.classList.add('opacity-0');
        }

        function base64ToArrayBuffer(base64) {
            const binaryString = window.atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        function pcmToWav(pcm16, sampleRate) {
            const buffer = new ArrayBuffer(44 + pcm16.length * 2);
            const view = new DataView(buffer);

            writeString(view, 0, 'RIFF');
            view.setUint32(4, 36 + pcm16.length * 2, true);
            writeString(view, 8, 'WAVE');
            
            writeString(view, 12, 'fmt ');
            view.setUint32(16, 16, true);
            view.setUint16(20, 1, true); 
            view.setUint16(22, 1, true); 
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, sampleRate * 2, true); 
            view.setUint16(32, 2, true); 
            view.setUint16(34, 16, true); 
            
            writeString(view, 36, 'data');
            view.setUint32(40, pcm16.length * 2, true);

            for (let i = 0; i < pcm16.length; i++) {
                view.setInt16(44 + i * 2, pcm16[i], true);
            }

            return new Blob([buffer], { type: 'audio/wav' });
        }

        function writeString(view, offset, string) {
            for (let i = 0; i < string.length; i++) {
                view.setUint8(offset + i, string.charCodeAt(i));
            }
        }

        async function fetchGeminiTTS(textToSpeak, voiceName = "Zephyr") {
            const payload = {
                contents: [{
                    parts: [{ text: `Say clearly, slowly, and authentically with correct Dakota phonology and accurate pronunciation: ${textToSpeak}. Speak like an indigenous Dakota speaker, focusing on exact pronunciation rules without English phonetic approximations.` }]
                }],
                generationConfig: {
                    responseModalities: ["AUDIO"],
                    speechConfig: {
                        voiceConfig: {
                            prebuiltVoiceConfig: { voiceName: voiceName }
                        }
                    }
                }
            };

            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
            let delay = 1000;

            for (let attempt = 0; attempt < 3; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (response.ok) {
                        return await response.json();
                    }
                } catch (e) {
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
            throw new Error("Gemini TTS API failed after retries.");
        }

        function switchTab(tabId) {
            document.getElementById('tab-explorer').classList.add('hidden');
            document.getElementById('tab-game').classList.add('hidden');
            document.getElementById('tab-teacher').classList.add('hidden');

            document.querySelectorAll('header button').forEach(btn => {
                btn.className = "text-slate-400 hover:text-white hover:bg-slate-900 px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200";
            });

            document.getElementById(`tab-${tabId}`).classList.remove('hidden');
            
            const activeBtn = document.getElementById(`tab-btn-${tabId}`);
            if (activeBtn) {
                if (tabId === 'explorer') activeBtn.className = "bg-amber-500 text-slate-950 px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200";
                else if (tabId === 'game') activeBtn.className = "bg-indigo-600 text-white px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200";
                else if (tabId === 'teacher') activeBtn.className = "bg-emerald-600 text-white px-4 py-2 rounded-xl text-xs font-bold transition-all duration-200";
            }

            stopCurrentlyPlaying();
            resetAudioButtonsVisual();
        }

        async function playExplorerAudio() {
            if (!selectedExplorerSiteId) return;
            const data = siteData[selectedExplorerSiteId];
            if (!data) return;

            stopCurrentlyPlaying();
            
            const btn = document.getElementById('exp-audio-btn');
            const icon = document.getElementById('exp-audio-icon');
            btn.classList.add('opacity-70', 'animate-pulse');
            icon.innerText = "⏳";

            try {
                const result = await fetchGeminiTTS(data.phoneticSpoken, "Zephyr");
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType && mimeType.startsWith("audio/")) {
                    const sampleRate = parseInt(mimeType.match(/rate=(\d+)/)[1], 10);
                    const pcmData = base64ToArrayBuffer(audioData);
                    const pcm16 = new Int16Array(pcmData);
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);
                    
                    activeAudioElement = new Audio(audioUrl);
                    activeAudioElement.onended = () => {
                        btn.classList.remove('opacity-70', 'animate-pulse');
                        icon.innerText = "🔊";
                    };
                    activeAudioElement.play();
                } else {
                    throw new Error("No valid audio stream received.");
                }
            } catch (err) {
                console.warn("Gemini TTS API failed, running local browser speech fallback...", err);
                if (window.speechSynthesis) {
                    window.speechSynthesis.cancel();
                    const utterance = new SpeechSynthesisUtterance(data.phoneticSpoken);
                    utterance.rate = 0.65;
                    utterance.pitch = 0.9;
                    utterance.onend = () => {
                        btn.classList.remove('opacity-70', 'animate-pulse');
                        icon.innerText = "🔊";
                    };
                    window.speechSynthesis.speak(utterance);
                } else {
                    showToast("Speech audio not supported on this device.", "error");
                    btn.classList.remove('opacity-70', 'animate-pulse');
                    icon.innerText = "🔊";
                }
            }
        }

        async function playSpeechCue() {
            stopCurrentlyPlaying();

            const practiceBtn = document.getElementById('practice-cue-btn');
            practiceBtn.classList.add('opacity-70', 'animate-pulse');
            practiceBtn.innerText = "⏳ Preparing Pronunciation Script...";

            const lessonPrompt = "Let's practice our Dakota pronunciation together. First, say our campsites: Bdóte. Wic̣aḣapi. Kapóža. Psíŋ. Waŋyáŋka. Now repeat our cardinal directions, the Tatúye Tópa: Wazíyata. Itókaǧata. Wiyóhiŋyaŋpata. Wiyóȟpeyata.";

            try {
                const result = await fetchGeminiTTS(lessonPrompt, "Zephyr");
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType && mimeType.startsWith("audio/")) {
                    const sampleRate = parseInt(mimeType.match(/rate=(\d+)/)[1], 10);
                    const pcmData = base64ToArrayBuffer(audioData);
                    const pcm16 = new Int16Array(pcmData);
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);
                    
                    activeAudioElement = new Audio(audioUrl);
                    activeAudioElement.onended = () => {
                        practiceBtn.classList.remove('opacity-70', 'animate-pulse');
                        practiceBtn.innerText = "Practice Speaking Lesson Script 📢";
                    };
                    activeAudioElement.play();
                    showToast("🔊 Playing guided Dakota pronunciation script!", "success");
                } else {
                    throw new Error("No audio payload.");
                }
            } catch (err) {
                console.warn("Gemini Lesson TTS failed, running browser fallback...", err);
                if (window.speechSynthesis) {
                    window.speechSynthesis.cancel();
                    const utterance = new SpeechSynthesisUtterance(lessonPrompt);
                    utterance.rate = 0.70;
                    utterance.onend = () => {
                        practiceBtn.classList.remove('opacity-70', 'animate-pulse');
                        practiceBtn.innerText = "Practice Speaking Lesson Script 📢";
                    };
                    window.speechSynthesis.speak(utterance);
                    showToast("🔊 Playing local browser practice script!", "info");
                } else {
                    showToast("Browser speech synthesis is not available.", "error");
                    practiceBtn.classList.remove('opacity-70', 'animate-pulse');
                    practiceBtn.innerText = "Practice Speaking Lesson Script 📢";
                }
            }
        }

        function selectExplorerSite(siteId) {
            selectedExplorerSiteId = siteId;
            const data = siteData[siteId];
            if (!data) return;

            // Highlight selected map coordinates
            document.querySelectorAll('.map-target circle').forEach(c => {
                c.setAttribute('stroke-width', '2');
            });

            document.getElementById('explorer-default-msg').classList.add('hidden');
            const content = document.getElementById('explorer-content');
            content.classList.remove('hidden');
            content.classList.add('flex');

            const badge = document.getElementById('exp-badge');
            badge.className = `px-3 py-1 rounded-full text-xs font-bold tracking-wider uppercase ${data.badgeColor}`;
            badge.innerText = data.badgeText;

            // Update details headers depending on season vs cardinal direction
            const storyHeadPast = document.getElementById('story-header-traditional');
            const storyHeadPres = document.getElementById('story-header-modern');
            if (['north', 'south', 'east', 'west'].includes(siteId)) {
                storyHeadPast.innerText = '🧭 Dakota Cultural Meaning';
                storyHeadPres.innerText = '🗺️ Regional Directional Context';
            } else {
                storyHeadPast.innerText = '⛺ Historical Camp Story';
                storyHeadPres.innerText = '🌳 Today\'s Land Use';
            }

            document.getElementById('exp-dakota-title').innerText = data.dakotaTitle;
            document.getElementById('exp-pronunciation-guide').innerText = `Pronunciation: ${data.pronunciationGuidance}`;
            document.getElementById('exp-modern-title').innerText = data.modernTitle;
            document.getElementById('exp-story-past').innerText = data.historic;
            document.getElementById('exp-story-present').innerText = data.modern;
        }

        // ==========================================
        // SEESAW PRACTICE GAME STATE
        // ==========================================
        let selectedGameCardId = null;
        const gameMatches = {
            'fall': 'fall',             
            'winter': 'winter',         
            'spring': 'spring',         
            'early-summer': 'early-summer', 
            'later-summer': 'later-summer',
            'north': 'north',
            'south': 'south',
            'east': 'east',
            'west': 'west'
        };
        let completedMatches = {};

        function selectGameCard(cardId) {
            if (completedMatches[cardId]) {
                showToast("This item is already placed correctly!", "info");
                return;
            }

            document.querySelectorAll('#word-bank-container > div, #direction-bank-container > div').forEach(c => {
                c.classList.remove('border-amber-400', 'bg-amber-950/20', 'border-indigo-400', 'bg-indigo-950/20', 'scale-[1.02]');
            });

            selectedGameCardId = cardId;
            const selectedCard = document.getElementById(`card-${cardId}`);
            if (selectedCard) {
                const isDirection = ['north', 'south', 'east', 'west'].includes(cardId);
                const borderClass = isDirection ? 'border-indigo-400' : 'border-amber-400';
                const bgClass = isDirection ? 'bg-indigo-950/20' : 'bg-amber-950/20';
                selectedCard.classList.add(borderClass, bgClass, 'scale-[1.02]');
            }
            showToast(`Selected: ${siteData[cardId].word}. Now tap its coordinate letter on the map!`, "info");
        }

        function clickMapHotspot(hotspotId) {
            if (!selectedGameCardId) {
                showToast("First select a campsite or direction card below!", "error");
                return;
            }

            const isMatch = (selectedGameCardId === hotspotId);
            const circle = document.getElementById(`circle-${hotspotId}`);
            const labelText = document.getElementById(`text-${hotspotId}`);

            if (isMatch) {
                completedMatches[selectedGameCardId] = true;
                
                circle.setAttribute('fill', '#10b981'); // Emerald green
                circle.setAttribute('stroke', '#34d399');
                circle.setAttribute('stroke-dasharray', '0');
                
                const emoji = getEmojiForCampsite(selectedGameCardId);
                labelText.textContent = emoji;

                const cardLabel = document.getElementById(`label-${selectedGameCardId}`);
                cardLabel.innerText = "Placed! ✅";
                cardLabel.className = "text-[10px] font-bold text-emerald-400 bg-emerald-950/30 border border-emerald-900/40 px-2 py-1 rounded-lg animate-bounce";

                const matchedCard = document.getElementById(`card-${selectedGameCardId}`);
                matchedCard.classList.add('opacity-50', 'pointer-events-none');
                matchedCard.classList.remove('border-amber-400', 'bg-amber-950/20', 'border-indigo-400', 'bg-indigo-950/20', 'scale-[1.02]');

                const letterLabel = hotspotId.replace('later-summer', 'e').replace('early-summer', 'd').replace('spring', 'c').replace('winter', 'b').replace('fall', 'a').toUpperCase();
                showToast(`Excellent! ${siteData[selectedGameCardId].word} matches slot ${letterLabel}!`, "success");
                
                if (Object.keys(completedMatches).length === 9) {
                    triggerWinFireworks();
                }

                selectedGameCardId = null;
            } else {
                circle.classList.add('error-shake');
                circle.setAttribute('fill', '#991b1b'); // Red error flash
                setTimeout(() => {
                    circle.classList.remove('error-shake');
                    if (!completedMatches[hotspotId]) {
                        circle.setAttribute('fill', ['north', 'south', 'east', 'west'].includes(hotspotId) ? '#0f172a' : '#1e293b');
                    }
                }, 400);

                showToast("Try again! Read the hints carefully to match the coordinates.", "error");
            }
        }

        function getEmojiForCampsite(siteId) {
            if (siteId === 'spring') return '🌸';
            if (siteId === 'early-summer') return '☀️';
            if (siteId === 'later-summer') return '🌿';
            if (siteId === 'fall') return '🍂';
            if (siteId === 'winter') return '❄️';
            if (siteId === 'north') return '⬆️';
            if (siteId === 'south') return '⬇️';
            if (siteId === 'east') return '➡️';
            if (siteId === 'west') return '⬅️';
            return '📍';
        }

        function resetGame() {
            completedMatches = {};
            selectedGameCardId = null;

            const hotspots = ['fall', 'winter', 'spring', 'early-summer', 'later-summer', 'north', 'south', 'east', 'west'];
            const letters = { 
                'fall': 'A', 'winter': 'B', 'spring': 'C', 'early-summer': 'D', 'later-summer': 'E',
                'north': 'N', 'south': 'S', 'east': 'E', 'west': 'W'
            };

            hotspots.forEach(id => {
                const circle = document.getElementById(`circle-${id}`);
                const text = document.getElementById(`text-${id}`);
                if (circle && text) {
                    const isDirection = ['north', 'south', 'east', 'west'].includes(id);
                    circle.setAttribute('fill', isDirection ? '#0f172a' : '#1e293b');
                    circle.setAttribute('stroke', isDirection ? '#818cf8' : '#475569');
                    circle.setAttribute('stroke-dasharray', isDirection ? '3 3' : '4 4');
                    text.textContent = letters[id];
                }
            });

            hotspots.forEach(id => {
                const card = document.getElementById(`card-${id}`);
                const label = document.getElementById(`label-${id}`);
                if (card && label) {
                    card.classList.remove('opacity-50', 'pointer-events-none', 'border-amber-400', 'bg-amber-950/20', 'border-indigo-400', 'bg-indigo-950/20', 'scale-[1.02]');
                    label.innerText = "Unplaced";
                    label.className = "text-[10px] font-bold text-slate-500 bg-slate-900 border border-slate-850 px-2 py-1 rounded-lg";
                }
            });

            showToast("Practice board reset! Direction and campground nodes cleared.", "info");
        }

        function triggerWinFireworks() {
            showToast("🎉 Perfect Job! You matched all 5 camps and 4 directions! You are fully prepared to record on Seesaw.", "success");
        }

        // ==========================================
        // TEACHER TEMPLATE OUTLINE EXPORTER
        // ==========================================
        function drawTemplateCanvas() {
            const canvas = document.getElementById('template-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw Rivers in Soft Slate Gray
            ctx.strokeStyle = '#cbd5e1'; 
            ctx.lineWidth = 14;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';

            // Draw Mississippi River
            ctx.beginPath();
            ctx.moveTo(canvas.width * 0.3, 0);
            ctx.bezierCurveTo(canvas.width * 0.4, canvas.height * 0.2, canvas.width * 0.3, canvas.height * 0.4, canvas.width * 0.5, canvas.height * 0.55);
            ctx.bezierCurveTo(canvas.width * 0.7, canvas.height * 0.65, canvas.width * 0.7, canvas.height * 0.4, canvas.width * 0.8, canvas.height * 0.5);
            ctx.lineTo(canvas.width, canvas.height * 0.8);
            ctx.stroke();

            // Draw Minnesota River
            ctx.beginPath();
            ctx.moveTo(0, canvas.height * 0.85);
            ctx.quadraticCurveTo(canvas.width * 0.3, canvas.height * 0.75, canvas.width * 0.5, canvas.height * 0.58);
            ctx.stroke();

            ctx.fillStyle = '#0f172a';
            ctx.font = 'bold 11px sans-serif';
            ctx.textBaseline = 'middle';
            ctx.textAlign = 'center';
            ctx.fillText('Dakota Mdewakanton Regional Migration Map', canvas.width / 2, 20);

            ctx.font = 'italic 7px sans-serif';
            ctx.fillStyle = '#94a3b8';
            ctx.fillText('Mississippi River', canvas.width * 0.7, canvas.height * 0.2);
            ctx.fillText('Minnesota River', canvas.width * 0.2, canvas.height * 0.85);

            // Modern Landmark reference nodes
            const landmarks = [
                { id: 'Bridge 🌉', x: canvas.width * 0.38, y: canvas.height * 0.26 },
                { id: 'Capitol 🏛️', x: canvas.width * 0.68, y: canvas.height * 0.42 },
                { id: 'MoA 🎡', x: canvas.width * 0.43, y: canvas.height * 0.80 },
                { id: 'Falls 🌊', x: canvas.width * 0.48, y: canvas.height * 0.48 }
            ];

            landmarks.forEach(lm => {
                ctx.fillStyle = '#475569';
                ctx.font = 'normal 6px sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText(lm.id, lm.x, lm.y);
                ctx.beginPath();
                ctx.arc(lm.x, lm.y - 5, 2, 0, Math.PI * 2);
                ctx.fill();
            });

            // Campsites nodes (A-E)
            const coords = [
                { id: 'A', x: canvas.width * 0.15, y: canvas.height * 0.4 },
                { id: 'B', x: canvas.width * 0.32, y: canvas.height * 0.78 },
                { id: 'C', x: canvas.width * 0.50, y: canvas.height * 0.58 },
                { id: 'D', x: canvas.width * 0.76, y: canvas.height * 0.44 },
                { id: 'E', x: canvas.width * 0.82, y: canvas.height * 0.65 }
            ];

            coords.forEach(pt => {
                ctx.strokeStyle = '#0f172a';
                ctx.lineWidth = 1.5;
                ctx.setLineDash([3, 3]);
                ctx.beginPath();
                ctx.arc(pt.x, pt.y, 11, 0, Math.PI * 2);
                ctx.stroke();
                ctx.setLineDash([]); 

                ctx.fillStyle = '#0f172a';
                ctx.font = 'bold 8px sans-serif';
                ctx.textBaseline = 'middle';
                ctx.fillText(pt.id, pt.x, pt.y + 0.5);
            });

            // Cardinal Directions nodes (N, S, E, W)
            const directionCoords = [
                { id: 'N', x: canvas.width / 2, y: 38 },
                { id: 'S', x: canvas.width / 2, y: 228 },
                { id: 'E', x: canvas.width - 20, y: 135 },
                { id: 'W', x: 20, y: 135 }
            ];

            directionCoords.forEach(pt => {
                ctx.strokeStyle = '#4f46e5'; // Indigo color theme for directions
                ctx.lineWidth = 1.2;
                ctx.setLineDash([2, 2]);
                ctx.beginPath();
                ctx.arc(pt.x, pt.y, 10, 0, Math.PI * 2);
                ctx.stroke();
                ctx.setLineDash([]); 

                ctx.fillStyle = '#4f46e5';
                ctx.font = 'bold 8px sans-serif';
                ctx.textBaseline = 'middle';
                ctx.fillText(pt.id, pt.x, pt.y + 0.5);
            });

            // Word Bank Box
            ctx.fillStyle = '#f8fafc';
            ctx.fillRect(10, canvas.height - 45, canvas.width - 20, 35);
            ctx.strokeStyle = '#cbd5e1';
            ctx.lineWidth = 1;
            ctx.strokeRect(10, canvas.height - 45, canvas.width - 20, 35);

            ctx.fillStyle = '#0f172a';
            ctx.font = 'bold 6px sans-serif';
            ctx.textAlign = 'left';
            ctx.fillText('WORD BANK:', 15, canvas.height - 30);
            
            ctx.font = 'normal 6px sans-serif';
            ctx.fillText('• Bdóte (Spring)   • Wic̣aḣapi (E. Summer)   • Kapóža (L. Summer)   • Psíŋ (Fall)   • Waŋyáŋka (Winter)', 70, canvas.height - 34);
            ctx.fillText('• Wazíyata (North)      • Itókaǧata (South)      • Wiyóhiŋyaŋpata (East)      • Wiyóȟpeyata (West)', 70, canvas.height - 20);
        }

        function downloadSeesawTemplate() {
            const canvas = document.getElementById('template-canvas');
            if (!canvas) return;

            const dataUrl = canvas.toDataURL('image/png');
            const link = document.createElement('a');
            link.download = 'seesaw_twin_cities_cardinal_worksheet.png';
            link.href = dataUrl;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            showToast("Upgraded worksheet downloaded! Import this PNG directly into your Seesaw activity template.", "success");
        }

        function copyInstructions() {
            const copyText = document.getElementById("seesaw-instruction-text");
            copyText.select();
            copyText.setSelectionRange(0, 99999);
            
            try {
                document.execCommand('copy');
                showToast("Detailed Seesaw prompts successfully copied!", "success");
            } catch (err) {
                console.error("Copy failed: ", err);
                showToast("Could not copy directly. Please highlight manually.", "error");
            }
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;

            const toast = document.createElement('div');
            toast.className = `p-4 rounded-2xl shadow-2xl border flex items-center gap-3 max-w-sm transition-all duration-300 transform translate-y-2 opacity-0 pointer-events-auto ${
                type === 'error' 
                ? 'bg-rose-950 border-rose-500/30 text-rose-200' 
                : type === 'success'
                ? 'bg-emerald-950 border-emerald-500/30 text-emerald-200'
                : 'bg-slate-900 border-slate-700 text-slate-100'
            }`;

            const icon = type === 'error' 
                ? `<span class="text-rose-400">🚨</span>`
                : type === 'success'
                ? `<span class="text-emerald-400">✨</span>`
                : `<span class="text-indigo-400">📢</span>`;

            toast.innerHTML = `
                ${icon}
                <div class="text-xs font-semibold leading-normal font-sans">${message}</div>
            `;

            container.appendChild(toast);

            setTimeout(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            }, 10);

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-1');
                setTimeout(() => toast.remove(), 300);
            }, 5000);
        }

        function stopCurrentlyPlaying() {
            if (activeAudioElement) {
                activeAudioElement.pause();
                activeAudioElement = null;
            }
            if (window.speechSynthesis) {
                window.speechSynthesis.cancel();
            }
        }

        function resetAudioButtonsVisual() {
            const btn = document.getElementById('exp-audio-btn');
            const icon = document.getElementById('exp-audio-icon');
            if (btn && icon) {
                btn.classList.remove('opacity-70', 'animate-pulse');
                icon.innerText = "🔊";
            }
        }

        window.onload = function() {
            selectExplorerSite('spring');
            drawTemplateCanvas();
            if (window.speechSynthesis) {
                window.speechSynthesis.getVoices();
            }
        }
    </script>
</body>
</html>
