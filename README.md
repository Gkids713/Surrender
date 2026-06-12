# Surrender
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Surrender // Devoted Stewardship</title>
    
    <!-- TailWind CSS & FontAwesome for Premium Sleek UI -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Google Fonts for Clean Faith & Tech Typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;800&family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700;800&display=swap" rel="stylesheet">
    
    <!-- Apple Web App Meta Tags for iPhone Standalone Mode -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Surrender">
    <link rel="apple-touch-icon" href="https://placehold.co/192x192/b45309/ffffff?text=Surrender">
    
    <!-- Placeholder link for manifest injection -->
    <link id="manifest-placeholder" rel="manifest">

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #02030a;
            -webkit-tap-highlight-color: transparent;
        }
        .font-serif-cinzel {
            font-family: 'Cinzel', serif;
        }
        .font-mono {
            font-family: 'JetBrains Mono', monospace;
        }
        /* Premium Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #040512;
        }
        ::-webkit-scrollbar-thumb {
            background: #1e1b4b;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #2e266b;
        }
        @keyframes pulse-glow {
            0%, 100% { opacity: 0.15; transform: scale(1); }
            50% { opacity: 0.40; transform: scale(1.05); }
        }
        .active-pulse {
            animation: pulse-glow 3s infinite ease-in-out;
        }
        @keyframes border-glow {
            0%, 100% { border-color: rgba(245, 158, 11, 0.2); }
            50% { border-color: rgba(245, 158, 11, 0.6); }
        }
        .glow-border {
            animation: border-glow 4s infinite ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fadeIn {
            animation: fadeIn 0.3s ease-out forwards;
        }
        .recording-dot {
            animation: pulse-glow 1s infinite;
        }
    </style>
</head>
<body class="text-slate-200 min-h-screen pb-24 md:pb-8">

    <header class="bg-slate-950/80 border-b border-amber-950/40 sticky top-0 z-40 backdrop-blur-md px-4 py-3">
        <div class="max-w-6xl mx-auto flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-8 h-8 rounded-lg bg-gradient-to-tr from-amber-600 to-yellow-500 flex items-center justify-center shadow-lg shadow-amber-500/10">
                    <i class="fa-solid fa-cross text-white text-xs"></i>
                </div>
                <div>
                    <h1 class="text-xs font-bold tracking-wider text-slate-100 uppercase font-mono">Surrender</h1>
                    <p class="text-[9px] text-amber-500 font-bold tracking-widest uppercase font-mono">Devoted Stewardship & Daily Alignment</p>
                </div>
            </div>
            
            <!-- Stewardship Alignment Tracker -->
            <div class="flex items-center gap-3">
                <!-- Alignment Level -->
                <div class="flex items-center gap-2 bg-slate-900/60 border border-slate-800/80 px-3 py-1 rounded-xl">
                    <div class="relative w-7 h-7 flex items-center justify-center">
                        <svg class="absolute inset-0 w-full h-full transform -rotate-90">
                            <circle cx="14" cy="14" r="12" stroke="#1e1b4b" stroke-width="2.5" fill="transparent" />
                            <circle cx="14" cy="14" r="12" stroke="#f59e0b" stroke-width="2.5" fill="transparent" stroke-dasharray="75.3" id="xp-circle-bar" stroke-dashoffset="75.3" />
                        </svg>
                        <span class="text-[10px] font-black font-mono text-amber-500" id="header-level-num">1</span>
                    </div>
                    <div class="hidden sm:flex flex-col">
                        <span class="text-[8px] text-slate-500 uppercase font-black font-mono leading-none">Stewardship Rank</span>
                        <span class="text-[10px] font-extrabold text-slate-200 font-mono tracking-tight leading-normal" id="header-rank-title">The Seeker</span>
                    </div>
                </div>

                <div class="bg-amber-950/30 border border-amber-500/20 px-3 py-1.5 rounded-xl flex items-center gap-2">
                    <i class="fa-solid fa-fire text-amber-500 animate-pulse text-xs"></i>
                    <span class="text-xs font-extrabold font-mono text-slate-100" id="header-streak-count">0D</span>
                </div>
                
                <button onclick="toggleGlobalAudio()" id="btn-audio-mute" class="text-slate-400 hover:text-slate-100 p-2 rounded-xl bg-slate-900 border border-slate-800 transition">
                    <i id="audio-icon" class="fa-solid fa-volume-high text-xs"></i>
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-6xl mx-auto p-4 grid grid-cols-1 md:grid-cols-4 gap-6">
        
        <!-- Left Side Dynamic Navigation & Scriptural Banner -->
        <div class="col-span-1 flex flex-col gap-4">
            
            <!-- Divine Surrender Banner -->
            <div class="bg-gradient-to-b from-slate-950/80 to-slate-950/40 border border-amber-500/15 p-4 rounded-xl flex flex-col gap-2 relative overflow-hidden">
                <div class="absolute -bottom-12 -left-12 w-28 h-28 bg-amber-500/5 rounded-full blur-2xl"></div>
                <div class="flex items-center gap-1.5 text-amber-500">
                    <i class="fa-solid fa-bible text-[10px]"></i>
                    <span class="text-[10px] font-bold uppercase tracking-widest font-mono">The Law of Surrender</span>
                </div>
                <p class="text-xs text-slate-300 leading-relaxed italic font-serif-cinzel" id="scripture-quote">
                    "Trust in the Lord with all your heart, and lean not on your own understanding; in all your ways acknowledge Him, and He shall direct your paths."
                </p>
                <span class="text-[9px] text-amber-600/80 font-bold font-mono self-end uppercase" id="scripture-ref">Proverbs 3:5-6</span>
            </div>

            <!-- View Navigation Menu -->
            <nav class="flex flex-col gap-1">
                <button onclick="switchView('today')" id="nav-today" class="flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 bg-amber-500/10 text-amber-400 border border-amber-500/20">
                    <div class="flex items-center gap-3">
                        <i class="fa-solid fa-calendar-day w-5 text-center text-xs"></i>
                        <span>Today's Devotion</span>
                    </div>
                    <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
                </button>
                <button onclick="switchView('blueprint')" id="nav-blueprint" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-network-wired w-5 text-center text-xs"></i>
                    <span>Covenant Blueprint</span>
                </button>
                <button onclick="switchView('testimony')" id="nav-testimony" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-video w-5 text-center text-xs text-amber-500"></i>
                    <span class="flex items-center justify-between w-full">
                        <span>Testimony Vault</span>
                        <span id="nav-badge-testimony" class="hidden bg-rose-500 text-white text-[9px] font-bold px-1.5 py-0.2 rounded-full leading-none">1</span>
                    </span>
                </button>
                <button onclick="switchView('analytics')" id="nav-analytics" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-chart-simple w-5 text-center text-xs"></i>
                    <span>Stewardship Metrics</span>
                </button>
                <button onclick="switchView('coach')" id="nav-coach" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-dove w-5 text-center text-xs"></i>
                    <span>Covenant Counsel <span class="bg-amber-500/10 text-amber-400 border border-amber-500/20 text-[8px] font-black px-1 py-0.2 rounded ml-1 tracking-wider">AI</span></span>
                </button>
                <button onclick="switchView('soundscape')" id="nav-soundscape" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-headphones w-5 text-center text-xs"></i>
                    <span>Selah Focus Drone</span>
                </button>
                <button onclick="switchView('logs')" id="nav-logs" class="flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent">
                    <i class="fa-solid fa-clipboard-list w-5 text-center text-xs"></i>
                    <span>Stewardship Ledger</span>
                </button>
            </nav>

            <!-- iPhone Standalone Control Panel -->
            <div class="bg-slate-950/40 border border-slate-900/80 p-4 rounded-xl flex flex-col gap-3">
                <h3 class="text-[10px] font-bold uppercase tracking-widest font-mono text-slate-400">iOS System Control</h3>
                <div class="flex flex-col gap-2">
                    <button onclick="requestNotificationPermissions()" class="w-full bg-slate-900 hover:bg-slate-800 border border-slate-800 text-xs py-2 rounded-lg font-mono font-bold text-slate-300 transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-bell text-xs"></i>
                        <span id="push-status-label">Turn On Reminders</span>
                    </button>
                    <button onclick="triggerDiagnosticAlert()" class="w-full bg-slate-900 hover:bg-slate-800 border border-slate-800 text-[10px] py-1.5 rounded-lg font-mono text-slate-400 transition">
                        Test Reminder Notification
                    </button>
                </div>
            </div>
        </div>

        <div class="col-span-1 md:col-span-3 flex flex-col gap-6">
            
            <!-- iOS PWA Install Banner -->
            <div id="ios-pwa-banner" class="hidden bg-gradient-to-r from-amber-950/15 to-slate-950/60 border border-amber-500/20 p-4 rounded-xl shadow-lg flex items-start gap-3 animate-fadeIn">
                <div class="bg-amber-500/10 text-amber-400 p-2 rounded-lg">
                    <i class="fa-solid fa-mobile-screen-button text-lg"></i>
                </div>
                <div class="flex-grow">
                    <h3 class="text-xs font-bold text-slate-200 uppercase tracking-wide font-mono">Install Surrender on Your iPhone Home Screen</h3>
                    <p class="text-[11px] text-slate-300 mt-1 leading-relaxed font-sans">
                        To receive transition alerts and use this seamlessly offline:
                        <br><strong class="text-amber-400">iOS Safari:</strong> Tap the <strong class="text-slate-100">Share icon</strong> (box with arrow) -> Select <strong class="text-slate-100">"Add to Home Screen"</strong>.
                        <br><strong class="text-amber-400">Android Chrome:</strong> Tap the <strong class="text-slate-100">Three dots icon</strong> -> Select <strong class="text-slate-100">"Add to Home Screen"</strong> or <strong class="text-slate-100">"Install"</strong>.
                    </p>
                </div>
                <button onclick="dismissIosBanner()" class="text-slate-400 hover:text-slate-100 p-1">
                    <i class="fa-solid fa-xmark text-sm"></i>
                </button>
            </div>

            <!-- VIEW: TODAY'S EXECUTION -->
            <section id="view-today" class="view-panel flex flex-col gap-6">
                
                <!-- Daily Testimony Recording Call-Out -->
                <div id="today-testimony-prompt" class="bg-gradient-to-r from-amber-950/30 to-slate-900/60 border border-amber-500/25 p-4 rounded-xl flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 animate-fadeIn">
                    <div class="flex items-start gap-3">
                        <div class="w-10 h-10 rounded-xl bg-amber-500/10 text-amber-400 border border-amber-500/20 flex items-center justify-center flex-shrink-0">
                            <i class="fa-solid fa-circle-play text-lg animate-pulse text-rose-500"></i>
                        </div>
                        <div>
                            <h3 class="text-xs font-bold text-slate-100 uppercase tracking-wider font-mono flex items-center gap-1.5">
                                <span>Process Over Publicity</span>
                                <span class="bg-rose-500/10 text-rose-400 text-[8px] font-black font-mono border border-rose-500/20 px-1 rounded uppercase tracking-widest">Document Daily</span>
                            </h3>
                            <p class="text-[11px] text-slate-300 mt-1 leading-relaxed">
                                Record your raw transformation and testimony today. Capture the wilderness times and praises alike to give absolute glory to the King of Kings.
                            </p>
                        </div>
                    </div>
                    <button onclick="switchToRecordingState()" class="whitespace-nowrap w-full sm:w-auto bg-amber-600 hover:bg-amber-500 text-slate-950 font-bold font-mono text-[10px] uppercase tracking-widest px-4 py-2.5 rounded-lg transition shadow-lg shadow-amber-600/10 flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-video text-xs"></i> Record Today's Journey
                    </button>
                </div>

                <!-- Clock & Arena Header -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <div class="md:col-span-1 bg-slate-950/60 border border-slate-900/80 p-4 rounded-xl flex flex-col items-center justify-center text-center relative overflow-hidden">
                        <div class="absolute -top-10 -right-10 w-24 h-24 bg-amber-500/5 rounded-full blur-xl active-pulse"></div>
                        <span class="text-[9px] text-slate-500 font-bold uppercase tracking-widest font-mono">Present Hour</span>
                        <div class="text-3xl font-black font-mono text-slate-100 my-1 tracking-tighter" id="clock-display">00:00:00</div>
                        <span class="text-[10px] text-amber-500 font-bold font-mono" id="date-display">CALIBRATING TIME</span>
                    </div>

                    <!-- Current Focused Covenant Arena -->
                    <div id="current-block-card" class="md:col-span-2 bg-gradient-to-r from-amber-950/10 to-indigo-950/10 border border-amber-500/10 p-5 rounded-xl flex flex-col justify-between gap-4 relative overflow-hidden">
                        <div class="absolute inset-0 bg-amber-500/5 active-pulse pointer-events-none"></div>
                        <div class="flex items-start justify-between relative z-10">
                            <div class="flex flex-col gap-1">
                                <span class="bg-amber-500/10 text-amber-400 border border-amber-500/20 text-[9px] font-bold font-mono uppercase px-2 py-0.5 rounded-full w-max">Active Covenant Block</span>
                                <h2 class="text-xl font-extrabold text-slate-100 mt-1" id="current-block-title">Surrendering in Quiet</h2>
                                <p class="text-xs text-slate-400 font-mono" id="current-block-times">No schedule active currently.</p>
                            </div>
                            <div class="flex flex-col items-end">
                                <span class="text-[9px] text-slate-500 uppercase font-bold font-mono">Remaining</span>
                                <span class="text-2xl font-black font-mono text-amber-500" id="current-block-countdown">00:00</span>
                            </div>
                        </div>

                        <!-- Focus Progress Bar -->
                        <div class="flex flex-col gap-1 relative z-10">
                            <div class="w-full bg-slate-900/80 h-2 rounded-full overflow-hidden border border-slate-800">
                                <div id="current-block-progress" class="bg-gradient-to-r from-amber-600 to-amber-400 h-full transition-all duration-1000" style="width: 0%"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Daily Order List -->
                <div class="flex flex-col gap-4">
                    <div class="flex justify-between items-center">
                        <h3 class="text-sm font-bold text-slate-100 tracking-tight flex items-center gap-2">
                            <i class="fa-solid fa-scroll text-amber-500"></i> Devoted Daily Alignment
                        </h3>
                        <span class="text-xs text-slate-400 font-mono" id="today-stats-compliance">Stewardship: 0%</span>
                    </div>

                    <div class="flex flex-col gap-3" id="timeline-container">
                        <!-- Today's execution blocks loaded dynamically -->
                    </div>
                </div>
            </section>

            <!-- VIEW: TESTIMONY VAULT -->
            <section id="view-testimony" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">The Testimony Vault</h2>
                    <p class="text-xs text-slate-400">Record and review daily updates of your transformation journey. Kept completely private on this device, prepared for future public witnessing to show how God carries you through.</p>
                </div>

                <!-- Active Recording Deck and Vault Timeline Container -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    
                    <!-- Recorder & Simple Editor Deck -->
                    <div class="lg:col-span-5 bg-slate-950/50 p-5 rounded-xl border border-slate-900 flex flex-col gap-4 h-max">
                        <div class="flex items-center justify-between border-b border-slate-900 pb-2">
                            <h3 id="testimony-pane-title" class="text-xs font-bold uppercase text-slate-300 font-mono tracking-wider flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-rose-500 recording-dot"></span> Capture Today's Chapter
                            </h3>
                            <button onclick="toggleVideoSourceMode()" id="btn-video-toggle" class="text-[10px] text-amber-500 hover:text-amber-400 font-mono uppercase tracking-wider font-bold">Use Local Clip File</button>
                        </div>

                        <!-- Live Camera / File Input Frame -->
                        <div class="relative w-full aspect-video bg-slate-900 rounded-xl overflow-hidden border border-slate-800 flex flex-col items-center justify-center">
                            
                            <!-- Video Camera Stream Element -->
                            <video id="recorder-preview" autoplay playsinline muted class="w-full h-full object-cover hidden"></video>
                            
                            <!-- Recorded Video Playback Element with Trim Loop Watcher -->
                            <video id="testimony-playback" controls playsinline class="w-full h-full object-cover hidden"></video>

                            <!-- Placeholder State -->
                            <div id="camera-placeholder" class="text-center p-6 flex flex-col items-center gap-3">
                                <div class="w-12 h-12 rounded-full bg-slate-950 border border-slate-800 flex items-center justify-center text-slate-400">
                                    <i class="fa-solid fa-camera-retro text-lg"></i>
                                </div>
                                <div class="flex flex-col gap-1">
                                    <span class="text-xs font-bold text-slate-300">No active video selected</span>
                                    <span class="text-[10px] text-slate-500">Enable live camera or select a local testimony file below.</span>
                                </div>
                            </div>

                            <!-- Recording Overlays Display Indicator -->
                            <div id="recording-overlay-preview" class="absolute top-3 left-3 bg-slate-950/70 border border-amber-500/20 text-amber-500 text-[10px] font-bold font-mono px-2 py-0.5 rounded tracking-widest uppercase hidden">
                                Solo Deo Gloria
                            </div>

                            <div id="recording-timer" class="absolute bottom-3 right-3 bg-rose-600/90 text-white font-mono text-[10px] font-bold px-2 py-0.5 rounded flex items-center gap-1.5 hidden">
                                <span class="w-1.5 h-1.5 rounded-full bg-white animate-ping"></span> <span id="recording-time-span">00:00</span>
                            </div>
                        </div>

                        <!-- Video Controls Deck -->
                        <div class="flex flex-col gap-3">
                            <!-- Raw File Selector Mode -->
                            <div id="file-uploader-row" class="hidden">
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Select Transformation Video</label>
                                <input type="file" id="testimony-file-input" accept="video/*" onchange="handleFileSelected(event)" class="w-full bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-xs text-slate-300 focus:outline-none focus:border-amber-500 mt-1">
                            </div>

                            <!-- Camera Operations Buttons -->
                            <div id="camera-action-row" class="flex gap-2">
                                <button onclick="initializeCameraStream()" id="btn-camera-init" class="flex-grow bg-slate-900 hover:bg-slate-800 border border-slate-800 hover:border-amber-500/30 text-xs py-2.5 rounded-lg font-mono font-bold text-slate-200 transition flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-video"></i> Launch Camera
                                </button>
                                <button onclick="toggleRecording()" id="btn-camera-record" disabled class="flex-grow bg-rose-950/20 text-rose-500 border border-rose-500/10 text-xs py-2.5 rounded-lg font-mono font-bold transition flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-microphone-lines"></i> Record Clip
                                </button>
                            </div>

                            <!-- Video Simple Trimming Tool (Only appears when video exists) -->
                            <div id="testimony-trimmer-box" class="hidden bg-slate-900/60 p-3 rounded-lg border border-slate-800 flex flex-col gap-2">
                                <div class="flex justify-between items-center text-[10px] font-mono text-slate-400">
                                    <span>TRIM TIMING BOUNDS</span>
                                    <span id="trim-indicators">0.0s - 0.0s</span>
                                </div>
                                <div class="grid grid-cols-2 gap-2">
                                    <div>
                                        <label class="text-[9px] text-slate-500 font-mono uppercase font-bold">Start (sec)</label>
                                        <input type="number" id="trim-start" step="0.5" min="0" value="0" onchange="updateTrimBounds()" class="w-full bg-slate-950 border border-slate-800 rounded px-2 py-1 text-xs text-slate-200 font-mono mt-0.5">
                                    </div>
                                    <div>
                                        <label class="text-[9px] text-slate-500 font-mono uppercase font-bold">End (sec)</label>
                                        <input type="number" id="trim-end" step="0.5" min="0" value="0" onchange="updateTrimBounds()" class="w-full bg-slate-950 border border-slate-800 rounded px-2 py-1 text-xs text-slate-200 font-mono mt-0.5">
                                    </div>
                                </div>
                            </div>

                            <!-- Video Overlay Filter Selector -->
                            <div>
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Testimony Stamp Overlay</label>
                                <select id="testimony-overlay" onchange="updateOverlayText()" class="w-full bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-xs text-slate-100 focus:outline-none focus:border-amber-500 mt-1">
                                    <option value="">None (Raw Witness)</option>
                                    <option value="Soli Deo Gloria">Soli Deo Gloria (Glory to God Alone)</option>
                                    <option value="Wilderness Trial">In the Wilderness (Faithful Under Trial)</option>
                                    <option value="Covenant Triumphs">Covenant Triumphs (Praise Report)</option>
                                    <option value="Day by Day Process">The Daily Process (Grace Standard)</option>
                                </select>
                            </div>

                            <!-- Testimony Journal/Reflections Content Input -->
                            <div>
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Today's Testimony Notes</label>
                                <textarea id="testimony-notes" rows="3" placeholder="Write down how He is showing His strength during your trials or how you gave glory to Him today..." class="w-full bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-xs text-slate-100 focus:outline-none focus:border-amber-500 mt-1.5 resize-none"></textarea>
                            </div>

                            <!-- Save to IndexedDB Testimony Vault -->
                            <button onclick="commitTestimony()" id="btn-save-testimony" disabled class="w-full bg-amber-950/30 text-amber-500 border border-amber-500/20 hover:bg-amber-600 hover:text-slate-950 py-2.5 rounded-lg transition duration-150 text-xs font-mono font-bold uppercase tracking-widest mt-1 flex items-center justify-center gap-1">
                                <i class="fa-solid fa-cloud-arrow-up text-xs"></i> Save to Private Vault
                            </button>
                        </div>
                    </div>

                    <!-- Complete Testimony Vault Chronology Feed -->
                    <div class="lg:col-span-7 bg-slate-950/50 p-5 rounded-xl border border-slate-900 flex flex-col gap-4">
                        <div class="flex items-center justify-between border-b border-slate-900 pb-2">
                            <h3 class="text-xs font-bold uppercase text-slate-300 font-mono tracking-wider">Testimony Chronology Vault</h3>
                            <span id="vault-count-label" class="text-[10px] text-slate-500 font-mono font-bold">0 CHAPTERS</span>
                        </div>

                        <!-- Timeline Container -->
                        <div id="testimony-timeline-vault" class="flex flex-col gap-4 max-h-[580px] overflow-y-auto pr-1">
                            <!-- Injected Chronological recorded chapters -->
                        </div>
                    </div>
                </div>
            </section>

            <!-- VIEW: WEEKLY BLUEPRINT -->
            <section id="view-blueprint" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">Covenant Blueprint</h2>
                    <p class="text-xs text-slate-400">Plan your weekly order in advance. Seek first the Kingdom, lock in family devotion, fatherhood commitments, and honorable work parameters.</p>
                </div>

                <div class="flex flex-wrap gap-1 bg-slate-950/60 p-1 rounded-xl border border-slate-900/60">
                    <button onclick="setBlueprintDay('Monday')" id="btn-blue-Mon" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">MON</button>
                    <button onclick="setBlueprintDay('Tuesday')" id="btn-blue-Tue" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">TUE</button>
                    <button onclick="setBlueprintDay('Wednesday')" id="btn-blue-Wed" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">WED</button>
                    <button onclick="setBlueprintDay('Thursday')" id="btn-blue-Thu" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">THU</button>
                    <button onclick="setBlueprintDay('Friday')" id="btn-blue-Fri" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">FRI</button>
                    <button onclick="setBlueprintDay('Saturday')" id="btn-blue-Sat" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">SAT</button>
                    <button onclick="setBlueprintDay('Sunday')" id="btn-blue-Sun" class="flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition">SUN</button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <!-- Setup New Block Form -->
                    <div class="lg:col-span-1 bg-slate-950/50 p-5 rounded-xl border border-slate-900/60 flex flex-col gap-4">
                        <h3 class="text-xs font-bold uppercase text-slate-300 font-mono border-b border-slate-800/60 pb-2">Establish Routine</h3>
                        
                        <form id="blueprint-form" onsubmit="saveBlueprintBlock(event)" class="flex flex-col gap-3">
                            <div>
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Routine Name</label>
                                <input id="block-title" type="text" placeholder="e.g. Prayer & Bible, Marriage Date, Business Stewardship" required class="w-full bg-slate-900/80 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-amber-500 mt-1">
                            </div>

                            <div class="grid grid-cols-2 gap-2">
                                <div>
                                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Start Time</label>
                                    <input id="block-start" type="time" required class="w-full bg-slate-900/80 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-amber-500 mt-1 font-mono">
                                </div>
                                <div>
                                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">End Time</label>
                                    <input id="block-end" type="time" required class="w-full bg-slate-900/80 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-amber-500 mt-1 font-mono">
                                </div>
                            </div>

                            <div>
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Kingdom Calling Category</label>
                                <select id="block-category" class="w-full bg-slate-900/80 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-amber-500 mt-1">
                                    <option value="Devotion">Devotion (Prayer, Word, Lord First)</option>
                                    <option value="Husbandry">Husbandry (Loving Your Wife)</option>
                                    <option value="Fatherhood">Fatherhood (Leading & Playing with Children)</option>
                                    <option value="Business">Business Stewardship (Honorable Labor)</option>
                                    <option value="Physical">Physical Temple (Exercise & Strength)</option>
                                    <option value="Learning">Intellectual Growth (Learning & Wisdom)</option>
                                    <option value="Sabbath">Sabbath Rest (Quiet & Recovery)</option>
                                </select>
                            </div>

                            <div>
                                <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Apply to Days</label>
                                <div class="grid grid-cols-4 gap-1.5 mt-1" id="blueprint-days-checkboxes">
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Monday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Mon</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Tuesday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Tue</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Wednesday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Wed</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Thursday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Thu</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Friday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Fri</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Saturday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Sat</span>
                                    </label>
                                    <label class="flex items-center gap-1.5 bg-slate-900 border border-slate-800 rounded px-2 py-1 text-[10px] text-slate-300 cursor-pointer hover:border-amber-500 transition">
                                        <input type="checkbox" value="Sunday" class="blueprint-day-cb accent-amber-500"> <span class="font-mono">Sun</span>
                                    </label>
                                </div>
                            </div>

                            <button type="submit" class="w-full bg-amber-600 hover:bg-amber-500 text-white font-bold py-2.5 rounded-lg transition duration-150 text-xs uppercase tracking-widest font-mono mt-2 flex items-center justify-center gap-1">
                                <i class="fa-solid fa-plus text-xs"></i> Log Routine Blocks
                            </button>
                        </form>
                    </div>

                    <!-- Current Routine List -->
                    <div class="lg:col-span-2 bg-slate-950/50 p-5 rounded-xl border border-slate-900/60 flex flex-col gap-4">
                        <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                            <h3 class="text-xs font-bold uppercase text-slate-300 font-mono" id="blueprint-day-title">Monday Routine Blocks</h3>
                            <button onclick="clearAllBlueprintBlocks()" class="text-[10px] text-rose-400 hover:text-rose-300 font-bold uppercase tracking-widest font-mono transition">Wipe Day Blocks</button>
                        </div>
                        
                        <div id="blueprint-blocks-list" class="flex flex-col gap-3 max-h-[420px] overflow-y-auto pr-1">
                            <!-- Injected weekly routine entries -->
                        </div>
                    </div>
                </div>
            </section>

            <!-- VIEW: STEWARDSHIP METRICS -->
            <section id="view-analytics" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">Stewardship Ledger Metrics</h2>
                    <p class="text-xs text-slate-400">Examine how faithfully you honor your vocations. "His grace is sufficient, yet our dedication should remain absolute."</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <div class="bg-slate-950/50 border border-slate-900/80 p-4 rounded-xl flex items-center gap-4">
                        <div class="bg-amber-500/10 text-amber-400 p-3 rounded-xl border border-amber-500/20">
                            <i class="fa-solid fa-fire text-2xl"></i>
                        </div>
                        <div>
                            <span class="text-[10px] text-slate-400 uppercase tracking-widest font-semibold font-mono">Consistent Days</span>
                            <h4 class="text-2xl font-extrabold font-mono text-slate-100" id="stats-streak">0 Days</h4>
                        </div>
                    </div>
                    <div class="bg-emerald-500/10 text-emerald-400 p-3 rounded-xl border border-emerald-500/20 flex items-center gap-4">
                        <i class="fa-solid fa-circle-check text-2xl"></i>
                        <div>
                            <span class="text-[10px] text-slate-400 uppercase tracking-widest font-semibold font-mono">Alignment Score</span>
                            <h4 class="text-2xl font-extrabold font-mono text-slate-100" id="stats-adherence">0%</h4>
                        </div>
                    </div>
                    <div class="bg-blue-500/10 text-blue-400 p-3 rounded-xl border border-blue-500/20 flex items-center gap-4">
                        <i class="fa-solid fa-crown text-2xl"></i>
                        <div>
                            <span class="text-[10px] text-slate-400 uppercase tracking-widest font-semibold font-mono">Covenants Completed</span>
                            <h4 class="text-2xl font-extrabold font-mono text-slate-100" id="stats-completed">0</h4>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-5 gap-6">
                    <div class="md:col-span-3 bg-slate-950/50 border border-slate-900/60 p-5 rounded-xl flex flex-col gap-4">
                        <div class="flex items-center justify-between border-b border-slate-900/80 pb-2">
                            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 font-mono">Faithful Continuity</h3>
                            <div class="flex bg-slate-900 p-0.5 rounded-lg border border-slate-800">
                                <button onclick="setAnalyticsTimeframe('week')" id="btn-timeframe-week" class="text-[10px] font-bold font-mono px-2.5 py-1 rounded bg-amber-500/10 text-amber-400 border border-amber-500/20 transition-all">7-DAY</button>
                                <button onclick="setAnalyticsTimeframe('month')" id="btn-timeframe-month" class="text-[10px] font-bold font-mono px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-all">MONTH</button>
                            </div>
                        </div>

                        <!-- 7-Day Curve -->
                        <div class="flex items-end justify-between h-48 w-full px-2 pt-6" id="compliance-chart-container">
                            <!-- Custom chart elements dynamically injected -->
                        </div>

                        <!-- Monthly Calendar View -->
                        <div class="hidden flex-col gap-3" id="monthly-calendar-view">
                            <div class="flex justify-between items-center text-xs font-semibold px-1 text-slate-400 font-mono">
                                <button onclick="changeMonth(-1)" class="hover:text-amber-500 transition p-1"><i class="fa-solid fa-chevron-left text-xs"></i></button>
                                <span id="calendar-month-year">June 2026</span>
                                <button onclick="changeMonth(1)" class="hover:text-amber-500 transition p-1"><i class="fa-solid fa-chevron-right text-xs"></i></button>
                            </div>
                            <div class="grid grid-cols-7 gap-1 text-center text-[9px] font-bold font-mono uppercase tracking-wider text-slate-500 border-b border-slate-900 pb-1">
                                <span>Su</span><span>Mo</span><span>Tu</span><span>We</span><span>Th</span><span>Fr</span><span>Sa</span>
                            </div>
                            <div class="grid grid-cols-7 gap-1 animate-fadeIn" id="calendar-grid">
                                <!-- Days injected here -->
                            </div>
                            <div class="flex items-center gap-3 justify-center mt-2 text-[8px] font-mono font-bold uppercase tracking-wider text-slate-400 flex-wrap">
                                <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-emerald-500/20 border border-emerald-500/30"></span> High Surrender (>=75%)</span>
                                <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-rose-500/20 border border-rose-500/30"></span> Straying Focus (<75%)</span>
                                <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-slate-900 border border-slate-800"></span> Unrecorded</span>
                            </div>
                        </div>
                    </div>

                    <div class="md:col-span-2 bg-slate-950/50 border border-slate-900/60 p-5 rounded-xl flex flex-col gap-4">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 font-mono border-b border-slate-900/80 pb-2">Stewardship Allotment</h3>
                        <div class="flex flex-col gap-4" id="category-bars">
                            <!-- Custom category progress indicators -->
                        </div>
                    </div>
                </div>
            </section>

            <!-- VIEW: COVENANT COUNSEL (AI CRITIQUE) -->
            <section id="view-coach" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <div class="flex items-center gap-2">
                        <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">The Covenant Counsel</h2>
                        <span class="bg-gradient-to-r from-amber-600 to-yellow-500 text-slate-950 text-[9px] font-black px-2 py-0.5 rounded-full uppercase tracking-wider font-mono shadow">Counsel Active</span>
                    </div>
                    <p class="text-xs text-slate-400">A scripture-grounded, faithful mentor built to help you review schedule records. Realign your marriage, fatherhood duties, and business integrity with Him.</p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-1 bg-slate-950/50 p-5 border border-slate-900/80 rounded-xl flex flex-col gap-4">
                        <div class="flex flex-col text-center items-center py-4 relative">
                            <div class="w-16 h-16 rounded-full bg-gradient-to-b from-amber-500 to-yellow-600 flex items-center justify-center shadow-lg shadow-amber-500/10 mb-3 animate-pulse glow-border text-slate-950">
                                <i class="fa-solid fa-dove text-2xl"></i>
                            </div>
                            <h3 class="text-sm font-bold text-slate-200">Request Alignment Counsel</h3>
                            <p class="text-[11px] text-slate-400 mt-1">Submit your daily success logs and failure notes to receive counsel on balancing your business, fatherhood, and marriage under His grace.</p>
                        </div>
                        <button onclick="requestAIAudit()" id="btn-request-audit" class="w-full bg-gradient-to-r from-amber-600 to-amber-500 hover:brightness-110 text-slate-950 font-bold py-2.5 rounded-lg transition font-mono text-xs uppercase tracking-widest">
                            Receive Counsel
                        </button>
                    </div>

                    <div class="lg:col-span-2 bg-slate-950/50 p-5 border border-slate-900/80 rounded-xl flex flex-col gap-4 min-h-[250px] relative">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 font-mono border-b border-slate-900 pb-2">The Covenant Counsel Verdict</h3>
                        
                        <!-- AI Loading Screen -->
                        <div id="ai-loading" class="hidden absolute inset-0 bg-slate-950/80 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-10 rounded-xl">
                            <div class="w-10 h-10 border-2 border-amber-500 border-t-transparent rounded-full animate-spin mb-4"></div>
                            <span class="text-xs font-bold font-mono uppercase text-amber-500 tracking-widest">Counsel is weighing your records...</span>
                            <span class="text-[10px] text-slate-500 mt-1 italic">"He who is faithful in what is least is faithful also in much."</span>
                        </div>

                        <!-- Counsel Verdict Response Container -->
                        <div id="ai-verdict-content" class="text-xs text-slate-300 leading-relaxed font-sans space-y-4">
                            <div class="text-center py-10 text-slate-500 flex flex-col items-center gap-2">
                                <i class="fa-solid fa-church text-2xl"></i>
                                <span>No alignment audit conducted yet. Let your Stewardship records build and click left to start.</span>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- VIEW: SELAH FOCUS SOUNDSCAPE -->
            <section id="view-soundscape" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">Selah Meditation Drones</h2>
                    <p class="text-xs text-slate-400">Natively synthesized focus frequencies. Remove distraction, quiet your mind, and anchor your focus on devotional scripture and business stewardship.</p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-1 bg-slate-950/50 p-5 border border-slate-900/80 rounded-xl flex flex-col gap-4">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 font-mono border-b border-slate-900 pb-2">Devotional Drone Deck</h3>
                        
                        <div class="flex flex-col gap-2">
                            <button onclick="startSoundscape('binaural')" id="btn-sound-binaural" class="w-full bg-slate-900 hover:bg-slate-800 border border-slate-800 rounded-xl px-4 py-3 flex items-center justify-between text-left transition group flex-wrap">
                                <div class="flex items-center gap-3">
                                    <i class="fa-solid fa-heart text-amber-500 text-sm"></i>
                                    <div>
                                        <h4 class="text-xs font-bold text-slate-200">Selah Silence (Binaural)</h4>
                                        <p class="text-[10px] text-slate-500 mt-0.5">Dual-ear 6Hz theta frequency for serene scripture immersion</p>
                                    </div>
                                </div>
                                <span class="text-[9px] font-mono uppercase bg-amber-500/10 text-amber-400 px-1.5 py-0.5 rounded opacity-0 group-hover:opacity-100 transition duration-150">Play</span>
                            </button>

                            <button onclick="startSoundscape('cosmic')" id="btn-sound-cosmic" class="w-full bg-slate-900 hover:bg-slate-800 border border-slate-800 rounded-xl px-4 py-3 flex items-center justify-between text-left transition group flex-wrap">
                                <div class="flex items-center gap-3">
                                    <i class="fa-solid fa-circle-nodes text-blue-400 text-sm"></i>
                                    <div>
                                        <h4 class="text-xs font-bold text-slate-200">Sanctuary Drone</h4>
                                        <p class="text-[10px] text-slate-500 mt-0.5">Heavy low-harmonic resonance to quiet external chaos</p>
                                    </div>
                                </div>
                                <span class="text-[9px] font-mono uppercase bg-blue-500/10 text-blue-400 px-1.5 py-0.5 rounded opacity-0 group-hover:opacity-100 transition duration-150">Play</span>
                            </button>

                            <button onclick="stopSoundscape()" id="btn-sound-stop" class="w-full bg-slate-900/40 border border-red-500/10 text-red-400/80 hover:text-red-400 hover:bg-red-500/10 rounded-xl px-4 py-3 flex items-center justify-center gap-2 font-mono text-xs uppercase font-bold tracking-wider transition">
                                <i class="fa-solid fa-circle-stop text-sm"></i> Silence Acoustics
                            </button>
                        </div>
                    </div>

                    <div class="lg:col-span-2 bg-slate-950/50 p-5 border border-slate-900/80 rounded-xl flex flex-col justify-between items-center min-h-[250px] relative overflow-hidden">
                        <div class="absolute inset-0 bg-amber-950/5 pointer-events-none active-pulse"></div>
                        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 font-mono border-b border-slate-900 w-full pb-2 z-10">Resonance Visualization</h3>
                        
                        <!-- Acoustic Visualizer -->
                        <div class="flex-grow flex items-center justify-center w-full min-h-[160px] relative z-10">
                            <canvas id="audio-visualizer" class="w-full h-32 block opacity-80"></canvas>
                        </div>

                        <div class="text-[10px] text-slate-500 text-center z-10 font-mono uppercase tracking-wide">
                            All audio features run completely locally inside your device.
                        </div>
                    </div>
                </div>
            </section>

            <!-- VIEW: ACCOUNTABILITY LEDGER -->
            <section id="view-logs" class="view-panel hidden flex flex-col gap-6">
                <div class="flex flex-col gap-2">
                    <h2 class="text-2xl font-extrabold text-slate-100 tracking-tight">The Stewardship Ledger</h2>
                    <p class="text-xs text-slate-400">An honest, grace-filled chronicle of daily actions. Analyze the straying steps, and give thanks for moments of faithful execution.</p>
                </div>

                <div class="flex gap-2 border-b border-slate-900 pb-3">
                    <button onclick="toggleLogTab('success')" id="btn-tab-success" class="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 text-xs font-bold font-mono px-4 py-2 rounded-lg transition">Faithful Successes</button>
                    <button onclick="toggleLogTab('failure')" id="btn-tab-failure" class="text-slate-400 hover:text-slate-200 text-xs font-bold font-mono px-4 py-2 rounded-lg transition border border-transparent">Straying Reflections</button>
                </div>

                <div id="logs-container" class="flex flex-col gap-4 min-h-[300px]">
                    <!-- Injected success and failure logs -->
                </div>
            </section>

        </div>
    </main>

    <!-- MODAL: ACCOUNTABILITY REFLECTION (FAILURES) -->
    <div id="failure-modal" class="hidden fixed inset-0 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 z-50 animate-fadeIn">
        <div class="bg-slate-950 border border-amber-500/20 w-full max-w-md rounded-2xl overflow-hidden shadow-2xl">
            <div class="p-5 border-b border-slate-900">
                <h3 class="text-sm font-extrabold text-slate-200 flex items-center gap-2"><i class="fa-solid fa-circle-exclamation text-rose-400"></i> Covenant Stewardship Reflection</h3>
                <p class="text-[11px] text-slate-400 mt-1">Factual check of straying focus. Ask yourself: "Where did the heart lose focus on His will?"</p>
            </div>
            <div class="p-5 flex flex-col gap-4">
                <div>
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Uncompleted Calling</label>
                    <div class="text-xs font-bold text-slate-100 mt-1" id="failure-modal-block-title">Task Block Name</div>
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Why did your focus stray from stewardship?</label>
                    <textarea id="failure-reason-input" rows="3" placeholder="e.g. Procrastinated on mobile screen, lost focus, did not prepare for husbandry time honestly." required class="w-full bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-rose-500 mt-1.5 resize-none"></textarea>
                </div>
                <div class="flex gap-2 justify-end">
                    <button onclick="closeFailureModal()" class="px-4 py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-slate-200 transition">Discard</button>
                    <button onclick="submitFailureModal()" class="px-4 py-2 rounded-lg text-xs font-bold bg-rose-600 hover:bg-rose-500 text-white transition font-mono uppercase tracking-widest">Commit Straying Reflection</button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL: PERFORMANCE VERIFICATION (SUCCESSES) -->
    <div id="success-modal" class="hidden fixed inset-0 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 z-50 animate-fadeIn">
        <div class="bg-slate-950 border border-amber-500/20 w-full max-w-md rounded-2xl overflow-hidden shadow-2xl">
            <div class="p-5 border-b border-slate-900">
                <h3 class="text-sm font-extrabold text-slate-200 flex items-center gap-2"><i class="fa-solid fa-circle-check text-emerald-400"></i> Faithful Alignment Verifier</h3>
                <p class="text-[11px] text-slate-400 mt-1">Mark this block as successfully completed. Record achievements below to give glory.</p>
            </div>
            <div class="p-5 flex flex-col gap-4">
                <div>
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Completed Calling</label>
                    <div class="text-xs font-bold text-slate-100 mt-1" id="success-modal-block-title">Task Block Name</div>
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">Alignment Target Achieved</label>
                    <div class="text-[11px] text-amber-500 italic bg-slate-900/50 p-2.5 rounded border border-slate-900 mt-1" id="success-modal-specific-target">No custom target defined.</div>
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest font-mono">How did you honor God in this moment?</label>
                    <textarea id="success-notes-input" rows="3" placeholder="e.g. Read Colossians 3, prayed with wife, completed client deliverables as unto the Lord." class="w-full bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-100 focus:outline-none focus:border-emerald-500 mt-1.5 resize-none"></textarea>
                </div>
                <div class="flex gap-2 justify-end">
                    <button onclick="closeSuccessModal()" class="px-4 py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-slate-200 transition">Cancel</button>
                    <button onclick="submitSuccessModal()" class="px-4 py-2 rounded-lg text-xs font-bold bg-emerald-600 hover:bg-emerald-500 text-white transition font-mono uppercase tracking-widest">Log Alignment</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="notification-toast" class="opacity-0 translate-y-4 pointer-events-none fixed bottom-4 right-4 z-50 bg-slate-950 border border-amber-500/20 p-4 rounded-xl shadow-2xl flex items-center gap-3 transition-all duration-300 max-w-sm">
        <div class="text-lg" id="toast-icon-wrapper">
            <i class="fa-solid fa-circle-check text-emerald-400"></i>
        </div>
        <div>
            <h4 class="text-[10px] font-extrabold text-slate-200 font-mono uppercase tracking-wider" id="toast-title">Covenant Alert</h4>
            <p class="text-[11px] text-slate-400 mt-0.5 leading-tight" id="toast-desc">Execution parameters have been synced.</p>
        </div>
    </div>

    <!-- Sticky Mobile Navigation Menu -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-slate-950/95 border-t border-slate-900/90 backdrop-blur-md grid grid-cols-7 py-2 z-40">
        <button onclick="switchView('today')" id="mob-nav-today" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-amber-500">
            <i class="fa-solid fa-calendar-day text-sm"></i>
            <span>Today</span>
        </button>
        <button onclick="switchView('blueprint')" id="mob-nav-blueprint" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-network-wired text-sm"></i>
            <span>Plan</span>
        </button>
        <button onclick="switchView('testimony')" id="mob-nav-testimony" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-video text-sm"></i>
            <span>Vault</span>
        </button>
        <button onclick="switchView('analytics')" id="mob-nav-analytics" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-chart-simple text-sm"></i>
            <span>Stats</span>
        </button>
        <button onclick="switchView('coach')" id="mob-nav-coach" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-dove text-sm"></i>
            <span>Counsel</span>
        </button>
        <button onclick="switchView('soundscape')" id="mob-nav-soundscape" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-headphones text-sm"></i>
            <span>Selah</span>
        </button>
        <button onclick="switchView('logs')" id="mob-nav-logs" class="flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500">
            <i class="fa-solid fa-clipboard-list text-sm"></i>
            <span>Ledger</span>
        </button>
    </div>

    <script>
        // Core application state
        let state = {
            blueprint: {
                Monday: [], Tuesday: [], Wednesday: [], Thursday: [], Friday: [], Saturday: [], Sunday: []
            },
            history: {}, // 'YYYY-MM-DD': { tasks: [ { id, label, start, end, category, specificTarget, status, notes, reason } ], complianceRatio: 0 }
            streak: 0,
            xp: 0,
            level: 1,
            failures: [], 
            successes: [], 
            activeDay: 'Monday',
            currentView: 'today',
            currentLogTab: 'success',
            audioAlertsEnabled: true,
            bannerAlertsEnabled: true,
            lastCheckedBlock: null
        };

        const scriptureDatabase = [
            { quote: "Seek first the Kingdom of God and His righteousness, and all these things shall be added to you.", ref: "Matthew 6:33" },
            { quote: "Trust in the Lord with all your heart, and lean not on your own understanding.", ref: "Proverbs 3:5" },
            { quote: "Commit your works to the Lord, and your thoughts will be established.", ref: "Proverbs 16:3" },
            { quote: "Whatever you do, work heartily, as for the Lord and not for men.", ref: "Colossians 3:23" },
            { quote: "As for me and my house, we will serve the Lord.", ref: "Joshua 24:15" },
            { quote: "Husbands, love your wives, just as Christ also loved the church and gave Himself for her.", ref: "Ephesians 5:25" },
            { quote: "Fathers, do not provoke your children to wrath, but bring them up in the training and admonition of the Lord.", ref: "Ephesians 6:4" }
        ];

        let currentCalendarDate = new Date();
        const weekDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
        let targetResolvingBlockId = null;

        // Acoustic Synthesizer Node State
        let audioCtx = null;
        let mainOsc = null;
        let subOsc = null;
        let noiseNode = null;
        let audioGain = null;
        let animationFrameId = null;
        let canvas = null;
        let canvasCtx = null;

        // Video Recording & IndexedDB State parameters
        let indexedDbInstance = null;
        let cameraStream = null;
        let mediaRecorder = null;
        let recordedVideoChunks = [];
        let isRecording = false;
        let recordingSecondsInterval = null;
        let recordingTimeElapsed = 0;
        let activeVideoBlob = null;
        let videoMode = 'camera'; // 'camera' or 'file'
        let playIntervalWatcher = null; // Bound trimmer listener loop

        // Connect and build local storage tables for high storage video limits
        function initIndexedDB() {
            return new Promise((resolve, reject) => {
                const request = indexedDB.open('SurrenderTestimonyDB', 1);
                request.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains('testimonies')) {
                        db.createObjectStore('testimonies', { keyPath: 'id' });
                    }
                };
                request.onsuccess = (e) => {
                    indexedDbInstance = e.target.result;
                    resolve(indexedDbInstance);
                };
                request.onerror = (e) => {
                    console.error("IndexedDB blocked/unsupported.", e.target.error);
                    reject(e.target.error);
                };
            });
        }

        // Initialize Audio Canvas Visualizer
        function initVisualizer() {
            canvas = document.getElementById('audio-visualizer');
            if (canvas) {
                canvasCtx = canvas.getContext('2d');
                resizeCanvas();
                window.addEventListener('resize', resizeCanvas);
            }
        }

        function resizeCanvas() {
            if (canvas) {
                canvas.width = canvas.parentElement.clientWidth;
                canvas.height = canvas.parentElement.clientHeight;
            }
        }

        // Custom Faith-Centered Chimes (Synthesized Waves)
        function playChime(type) {
            if (!state.audioAlertsEnabled) return;
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.connect(gain);
                gain.connect(ctx.destination);
                
                if (type === 'success') {
                    // Celestial Harmonic Chord
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(523.25, ctx.currentTime); // C5
                    osc.frequency.setValueAtTime(659.25, ctx.currentTime + 0.12); // E5
                    osc.frequency.setValueAtTime(783.99, ctx.currentTime + 0.24); // G5
                    gain.gain.setValueAtTime(0.12, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.85);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.9);
                } else if (type === 'transition') {
                    // Soft Temple Bell
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(440, ctx.currentTime); // A4
                    osc.frequency.setValueAtTime(554.37, ctx.currentTime + 0.1); // C#5
                    gain.gain.setValueAtTime(0.15, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.6);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.65);
                } else {
                    // Low reflective tone
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(180, ctx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(120, ctx.currentTime + 0.4);
                    gain.gain.setValueAtTime(0.18, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.5);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.55);
                }
            } catch (e) {
                console.error("Audio generation was blocked on page load.", e);
            }
        }

        function startSoundscape(type) {
            try {
                if (!audioCtx) {
                    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                }
                
                stopSoundscape();

                audioGain = audioCtx.createGain();
                audioGain.gain.setValueAtTime(0.08, audioCtx.currentTime);
                audioGain.connect(audioCtx.destination);

                if (type === 'binaural') {
                    // Left ear: 150Hz
                    const oscLeft = audioCtx.createOscillator();
                    const pannerLeft = audioCtx.createStereoPanner ? audioCtx.createStereoPanner() : null;
                    oscLeft.type = 'sine';
                    oscLeft.frequency.setValueAtTime(150, audioCtx.currentTime);

                    if (pannerLeft) {
                        pannerLeft.pan.setValueAtTime(-1, audioCtx.currentTime);
                        oscLeft.connect(pannerLeft).connect(audioGain);
                    } else {
                        oscLeft.connect(audioGain);
                    }

                    // Right ear: 156Hz (creates peaceful 6Hz Alpha/Theta waves)
                    const oscRight = audioCtx.createOscillator();
                    const pannerRight = audioCtx.createStereoPanner ? audioCtx.createStereoPanner() : null;
                    oscRight.type = 'sine';
                    oscRight.frequency.setValueAtTime(156, audioCtx.currentTime);

                    if (pannerRight) {
                        pannerRight.pan.setValueAtTime(1, audioCtx.currentTime);
                        oscRight.connect(pannerRight).connect(audioGain);
                    } else {
                        oscRight.connect(audioGain);
                    }

                    oscLeft.start();
                    oscRight.start();
                    mainOsc = oscLeft;
                    subOsc = oscRight;

                    document.getElementById('btn-sound-binaural').classList.add('ring-2', 'ring-amber-500');
                    document.getElementById('btn-sound-cosmic').classList.remove('ring-2', 'ring-blue-500');
                    showNotice("Selah Meditation Active", "Peaceful binaural theta waves launched.", "fa-dove text-amber-500");
                } 
                else if (type === 'cosmic') {
                    // Deep Sanctuary Organ Harmonic
                    mainOsc = audioCtx.createOscillator();
                    mainOsc.type = 'sine';
                    mainOsc.frequency.setValueAtTime(110, audioCtx.currentTime); // A2

                    subOsc = audioCtx.createOscillator();
                    subOsc.type = 'triangle';
                    subOsc.frequency.setValueAtTime(220, audioCtx.currentTime); // A3
                    
                    const subGain = audioCtx.createGain();
                    subGain.gain.setValueAtTime(0.04, audioCtx.currentTime);

                    subOsc.connect(subGain).connect(audioGain);
                    mainOsc.connect(audioGain);

                    subOsc.start();
                    mainOsc.start();

                    document.getElementById('btn-sound-cosmic').classList.add('ring-2', 'ring-blue-500');
                    document.getElementById('btn-sound-binaural').classList.remove('ring-2', 'ring-amber-500');
                    showNotice("Sanctuary Drone Active", "Low harmonic sanctuary frequency loaded.", "fa-church text-blue-400");
                }

                drawVisualizer(type);
            } catch (err) {
                console.error("Audio block failure", err);
                showNotice("Soundscape Alert", "Interact with the workspace to allow audio synthesis.", "fa-exclamation text-amber-500");
            }
        }

        function stopSoundscape() {
            if (mainOsc) {
                try { mainOsc.stop(); } catch(e){}
                mainOsc = null;
            }
            if (subOsc) {
                try { subOsc.stop(); } catch(e){}
                subOsc = null;
            }
            if (noiseNode) {
                try { noiseNode.stop(); } catch(e){}
                noiseNode = null;
            }
            if (animationFrameId) {
                cancelAnimationFrame(animationFrameId);
                animationFrameId = null;
            }
            if (canvasCtx && canvas) {
                canvasCtx.clearRect(0, 0, canvas.width, canvas.height);
            }

            document.getElementById('btn-sound-binaural').classList.remove('ring-2', 'ring-amber-500');
            document.getElementById('btn-sound-cosmic').classList.remove('ring-2', 'ring-blue-500');
        }

        function drawVisualizer(type) {
            if (!canvasCtx || !canvas) return;

            function draw() {
                animationFrameId = requestAnimationFrame(draw);
                canvasCtx.clearRect(0, 0, canvas.width, canvas.height);
                
                const time = Date.now() * 0.002;
                const midY = canvas.height / 2;
                const width = canvas.width;

                canvasCtx.beginPath();
                canvasCtx.lineWidth = 2;

                if (type === 'binaural') {
                    canvasCtx.strokeStyle = 'rgba(245, 158, 11, 0.4)'; // Amber wave
                    for (let x = 0; x < width; x++) {
                        const y = midY + Math.sin(x * 0.015 + time) * 12 * Math.sin(x * 0.004);
                        if (x === 0) canvasCtx.moveTo(x, y);
                        else canvasCtx.lineTo(x, y);
                    }
                    canvasCtx.stroke();
                } else {
                    canvasCtx.strokeStyle = 'rgba(96, 165, 250, 0.4)'; // Blue wave
                    for (let x = 0; x < width; x++) {
                        const y = midY + Math.sin(x * 0.01 + time) * 18 * Math.cos(time * 0.15);
                        if (x === 0) canvasCtx.moveTo(x, y);
                        else canvasCtx.lineTo(x, y);
                    }
                    canvasCtx.stroke();
                }
            }
            draw();
        }

        async function requestAIAudit() {
            const btn = document.getElementById('btn-request-audit');
            const loader = document.getElementById('ai-loading');
            const verdictBox = document.getElementById('ai-verdict-content');

            loader.classList.remove('hidden');
            btn.disabled = true;

            // Gather recent history
            const historyData = [];
            const sortedDates = Object.keys(state.history).sort().reverse().slice(0, 7);
            
            sortedDates.forEach(date => {
                const dayRecord = state.history[date];
                if (dayRecord && dayRecord.tasks.length > 0) {
                    const dayTasks = dayRecord.tasks.map(t => ({
                        calling: t.label,
                        status: t.status,
                        category: t.category,
                        specificTarget: t.specificTarget || "none",
                        notes: t.notes || "",
                        strayingReason: t.reason || ""
                    }));
                    historyData.push({ date, stewardshipCompliance: dayRecord.complianceRatio + "%", actions: dayTasks });
                }
            });

            if (historyData.length === 0) {
                loader.classList.add('hidden');
                btn.disabled = false;
                verdictBox.innerHTML = `
                    <div class="text-center py-10 text-slate-500">
                        <i class="fa-solid fa-triangle-exclamation text-amber-500/80 text-xl"></i>
                        <p class="mt-2 text-xs">The Ledger is currently empty. Define schedule blocks, log successes/failures, and then seek counsel.</p>
                    </div>
                `;
                return;
            }

            const promptText = `Here are my recent daily stewardship details:\n${JSON.stringify(historyData, null, 2)}`;
            const systemPrompt = "You are a wise, grace-filled, and encouraging Christian spiritual mentor called 'The Covenant Counsel'. Your purpose is to audit the user's daily stewardship logs (focusing on their roles as a husband, father, and business owner putting God first). Give direct, compassionate feedback. Avoid secular corporate jargon. Emphasize integrity, faithful stewardship, and reliance on God's grace. Outline 3 highly specific, compassionate adjustments to help them balance their business with loving devotion to their family and daily alignment with God. Conclude with a warm, encouraging scriptural blessing. Wrap your response in paragraphs with key takeaways in <strong> tags.";
            
            const apiKey = ""; 
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{ parts: [{ text: promptText }] }],
                systemInstruction: {
                    parts: [{ text: systemPrompt }]
                }
            };

            let delay = 1000;
            let success = false;
            let responseText = "";

            for (let attempt = 0; attempt < 3; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (response.ok) {
                        const result = await response.json();
                        responseText = result.candidates?.[0]?.content?.parts?.[0]?.text;
                        if (responseText) {
                            success = true;
                            break;
                        }
                    }
                } catch (e) {
                    console.debug(`Counsel API Retry ${attempt + 1} initiated...`);
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }

            loader.classList.add('hidden');
            btn.disabled = false;

            if (success && responseText) {
                const formattedHtml = responseText
                    .replace(/\n\n/g, '<p class="mb-3"></p>')
                    .replace(/\n/g, '<br>')
                    .replace(/\*\*(.*?)\*\*/g, '<strong class="text-amber-400 font-bold">$1</strong>')
                    .replace(/^- (.*)/gm, '<li class="ml-4 list-disc text-slate-300 mt-1">$1</li>');

                verdictBox.innerHTML = `
                    <div class="animate-fadeIn font-mono text-slate-300 leading-relaxed text-[11px] p-3 bg-slate-900/40 rounded-lg border border-slate-800/80">
                        ${formattedHtml}
                        <div class="mt-4 pt-3 border-t border-slate-900 flex justify-between items-center">
                            <span class="text-[9px] text-amber-500 font-bold uppercase tracking-wider font-mono">Grace & Guidance Counsel Applied</span>
                            <span class="text-[9px] text-slate-500 font-mono">${new Date().toLocaleDateString()}</span>
                        </div>
                    </div>
                `;
                showNotice("Counsel Given", "Wisdom and alignment guidance has been loaded.", "fa-dove text-amber-500");
                addDisciplineXP(150); 
            } else {
                verdictBox.innerHTML = `
                    <div class="text-center py-10 text-rose-400">
                        <i class="fa-solid fa-cloud-bolt text-xl mb-2"></i>
                        <p class="text-xs">Connection issue. Re-evaluate and request counsel again in a moment.</p>
                    </div>
                `;
            }
        }

        function addDisciplineXP(amount) {
            state.xp += amount;
            const threshold = state.level * 1000;
            
            if (state.xp >= threshold) {
                state.xp -= threshold;
                state.level++;
                playChime('success');
                showNotice("STEWARDSHIP PROMOTION!", `You have progressed to Level ${state.level}!`, "fa-crown text-amber-500");
            }
            
            saveState();
            updateHeaderBadges();
        }

        function subtractDisciplineXP(amount) {
            state.xp = Math.max(0, state.xp - amount);
            saveState();
            updateHeaderBadges();
        }

        function getRankTitle(level) {
            if (level >= 10) return "Good & Faithful Servant";
            if (level >= 7) return "Covenant Builder";
            if (level >= 4) return "Faithful Steward";
            if (level >= 2) return "Willing Disciple";
            return "The Seeker";
        }

        // Standard Notification Setup
        function requestNotificationPermissions() {
            if (!('Notification' in window)) {
                showNotice("iOS System", "Safari PWA must be installed to support push notifications.", "fa-triangle-exclamation text-amber-500");
                return;
            }
            Notification.requestPermission().then(permission => {
                updatePushPermissionsLabel();
                if (permission === 'granted') {
                    showNotice("Reminders Granted", "Notifications are active on your device.", "fa-bell text-emerald-400");
                }
            });
        }

        function updatePushPermissionsLabel() {
            const label = document.getElementById('push-status-label');
            if ('Notification' in window) {
                if (Notification.permission === 'granted') {
                    label.innerText = "Reminders Active";
                    label.parentElement.classList.add('opacity-75');
                } else {
                    label.innerText = "Turn On Reminders";
                }
            }
        }

        function triggerDiagnosticAlert() {
            playChime('transition');
            if ('Notification' in window && Notification.permission === 'granted') {
                new Notification("Surrender Devotional System", {
                    body: "Stewardship alerts are calibrated properly.",
                    icon: "https://placehold.co/192x192/b45309/ffffff?text=Surrender"
                });
            } else {
                showNotice("Acoustic Alert Test", "Chime sounded fine. Banner notifications are off or waiting for iOS standalone launch.", "fa-volume-high text-amber-500");
            }
        }

        function toggleGlobalAudio() {
            state.audioAlertsEnabled = !state.audioAlertsEnabled;
            const icon = document.getElementById('audio-icon');
            if (state.audioAlertsEnabled) {
                icon.className = "fa-solid fa-volume-high text-xs";
                showNotice("Audio Alerts Enabled", "Bells and focus chimes are active.", "fa-volume-high text-amber-500");
            } else {
                icon.className = "fa-solid fa-volume-xmark text-xs";
                showNotice("Audio Deactivated", "All synthesized audio muted.", "fa-volume-xmark text-slate-500");
            }
            saveState();
        }

        function showNotice(title, text, iconClass) {
            const toast = document.getElementById('notification-toast');
            document.getElementById('toast-title').innerText = title;
            document.getElementById('toast-desc').innerText = text;
            document.getElementById('toast-icon-wrapper').innerHTML = `<i class="fa-solid ${iconClass}"></i>`;
            
            toast.classList.remove('opacity-0', 'translate-y-4', 'pointer-events-none');
            toast.classList.add('opacity-100', 'translate-y-0');
            
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-4', 'pointer-events-none');
                toast.classList.remove('opacity-100', 'translate-y-0');
            }, 3500);
        }

        function saveState() {
            localStorage.setItem('surrender_devotion_state_v2', JSON.stringify(state));
        }

        function loadState() {
            const stored = localStorage.getItem('surrender_devotion_state_v2');
            if (stored) {
                try {
                    const parsed = JSON.parse(stored);
                    state = { ...state, ...parsed };
                } catch (e) {
                    console.error("Local state recovery triggered.", e);
                }
            } else {
                const defaultBlocks = [
                    { id: 'b_dev', label: 'Morning Devotion & Word', start: '05:30', end: '06:15', category: 'Devotion' },
                    { id: 'b_phy', label: 'Physical Temple (Strength & Exercise Training)', start: '06:15', end: '07:15', category: 'Physical' },
                    { id: 'b_biz1', label: 'Business Labor (Focused Production)', start: '08:30', end: '12:00', category: 'Business' },
                    { id: 'b_learn', label: 'Intellectual Growth (Skill Mastery & Study)', start: '13:00', end: '14:00', category: 'Learning' },
                    { id: 'b_biz2', label: 'Administrative & Client Operations', start: '14:00', end: '17:00', category: 'Business' },
                    { id: 'b_fath', label: 'Fatherhood Dinner & Discipleship', start: '17:30', end: '19:00', category: 'Fatherhood' },
                    { id: 'b_husb', label: 'Husbandry Focus (Loving Connections)', start: '20:30', end: '21:30', category: 'Husbandry' },
                    { id: 'b_refl', label: 'Selah Meditation & Night Prayer', start: '21:30', end: '22:00', category: 'Devotion' }
                ];
                
                ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'].forEach(day => {
                    state.blueprint[day] = defaultBlocks.map(b => ({
                        ...b,
                        id: b.id + '_' + day.substring(0,3)
                    }));
                });
                
                const weekendBlocks = [
                    { id: 'b_dev_we', label: 'Morning Prayer & Scripture Walk', start: '06:30', end: '07:30', category: 'Devotion' },
                    { id: 'b_phy_we', label: 'Outdoor Physical Hike & Training', start: '08:00', end: '09:30', category: 'Physical' },
                    { id: 'b_fath_we', label: 'Kids Physical Play & Outing', start: '10:00', end: '13:00', category: 'Fatherhood' },
                    { id: 'b_learn_we', label: 'Biblical Devotional & Wisdom Studies', start: '14:00', end: '15:30', category: 'Learning' },
                    { id: 'b_husb_we', label: 'Marriage Connection Date Night', start: '18:00', end: '21:30', category: 'Husbandry' },
                    { id: 'b_sab_we', label: 'Sabbath Praise & Deep Sabbath Rest', start: '21:30', end: '22:30', category: 'Sabbath' }
                ];
                
                ['Saturday', 'Sunday'].forEach(day => {
                    state.blueprint[day] = weekendBlocks.map(b => ({
                        ...b,
                        id: b.id + '_' + day.substring(0,3)
                    }));
                });
                
                saveState();
            }
        }

        function getTodayString() {
            const d = new Date();
            let month = '' + (d.getMonth() + 1);
            let day = '' + d.getDate();
            const year = d.getFullYear();
            if (month.length < 2) month = '0' + month;
            if (day.length < 2) day = '0' + day;
            return [year, month, day].join('-');
        }

        function getMinutes(timeStr) {
            const parts = timeStr.split(':');
            return parseInt(parts[0]) * 60 + parseInt(parts[1]);
        }

        function initializeToday() {
            const todayStr = getTodayString();
            const todayDayName = weekDays[new Date().getDay()];

            if (!state.history[todayStr]) {
                const dayBlueprint = state.blueprint[todayDayName] || [];
                const sortedBlueprint = [...dayBlueprint].sort((a, b) => getMinutes(a.start) - getMinutes(b.start));
                
                const tasksInstance = sortedBlueprint.map(block => ({
                    id: block.id + '_' + Date.now() + '_' + Math.floor(Math.random() * 1000),
                    blueprintId: block.id,
                    label: block.label,
                    start: block.start,
                    end: block.end,
                    category: block.category,
                    specificTarget: '',
                    status: 'pending',
                    notes: '',
                    reason: ''
                }));

                state.history[todayStr] = {
                    tasks: tasksInstance,
                    complianceRatio: 0
                };
                
                // Switch scripture quote randomly
                const randomScripture = scriptureDatabase[Math.floor(Math.random() * scriptureDatabase.length)];
                document.getElementById('scripture-quote').innerText = `"${randomScripture.quote}"`;
                document.getElementById('scripture-ref').innerText = randomScripture.ref;
                
                saveState();
            }
            
            autoCheckFailures();
            recalculateStreak();
            updateDailyTestimonyBadge();
        }

        function autoCheckFailures() {
            const todayStr = getTodayString();
            const d = new Date();
            const currentMins = d.getHours() * 60 + d.getMinutes();
            let changed = false;

            if (state.history[todayStr]) {
                state.history[todayStr].tasks.forEach(task => {
                    const endMins = getMinutes(task.end);
                    if (currentMins >= endMins && task.status === 'pending') {
                        task.status = 'failed';
                        task.reason = "Stewardship Window Closed: Ended without manual completion/resolution.";
                        
                        state.failures.push({
                            date: todayStr,
                            time: task.end,
                            taskTitle: task.label,
                            category: task.category,
                            reason: task.reason
                        });
                        
                        subtractDisciplineXP(100); 
                        changed = true;
                    }
                });
            }

            if (changed) {
                calculateCompliance(todayStr);
                recalculateStreak();
                saveState();
                renderTodayTimeline();
                renderAnalytics();
                renderFailuresLog();
                updateHeaderBadges();
            }
        }

        function calculateCompliance(dateStr) {
            const record = state.history[dateStr];
            if (!record || record.tasks.length === 0) return;

            const completed = record.tasks.filter(t => t.status === 'success').length;
            const total = record.tasks.length;
            record.complianceRatio = Math.round((completed / total) * 100);
        }

        function recalculateStreak() {
            const todayStr = getTodayString();
            let activeStreak = 0;
            let checkDate = new Date();

            while (true) {
                let month = '' + (checkDate.getMonth() + 1);
                let day = '' + checkDate.getDate();
                const year = checkDate.getFullYear();
                if (month.length < 2) month = '0' + month;
                if (day.length < 2) day = '0' + day;
                const formatted = [year, month, day].join('-');

                const record = state.history[formatted];
                if (record && record.tasks.length > 0) {
                    if (record.complianceRatio >= 75) {
                        activeStreak++;
                    } else if (formatted === todayStr) {
                        const failedTasks = record.tasks.filter(t => t.status === 'failed').length;
                        const maxAllowedFailures = Math.floor(record.tasks.length * 0.25);
                        if (failedTasks > maxAllowedFailures) {
                            break;
                        }
                    } else {
                        break;
                    }
                } else if (formatted === todayStr) {
                    // Slide if no tasks built yet
                } else {
                    break;
                }
                
                checkDate.setDate(checkDate.getDate() - 1);
            }

            state.streak = activeStreak;
            saveState();
        }

        function switchView(viewName) {
            state.currentView = viewName;
            
            document.querySelectorAll('.view-panel').forEach(panel => {
                panel.classList.add('hidden');
            });
            const selectedPanel = document.getElementById(`view-${viewName}`);
            if (selectedPanel) selectedPanel.classList.remove('hidden');

            const navElements = ['today', 'blueprint', 'testimony', 'analytics', 'coach', 'soundscape', 'logs'];
            navElements.forEach(item => {
                const btn = document.getElementById(`nav-${item}`);
                const mobBtn = document.getElementById(`mob-nav-${item}`);
                
                if (item === viewName) {
                    if (btn) btn.className = "flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 bg-amber-500/10 text-amber-400 border border-amber-500/20";
                    if (mobBtn) mobBtn.className = "flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-amber-500";
                } else {
                    if (btn) btn.className = "flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-150 text-slate-400 hover:text-slate-100 hover:bg-slate-900/60 border border-transparent";
                    if (mobBtn) mobBtn.className = "flex flex-col items-center gap-1 text-[8px] font-bold font-mono text-slate-500";
                }
            });

            // Handle clean shutdown of camera stream when exiting testimony tab
            if (viewName !== 'testimony') {
                disableCameraStream();
            }

            if (viewName === 'today') {
                renderTodayTimeline();
            } else if (viewName === 'blueprint') {
                renderBlueprintBlocks();
            } else if (viewName === 'analytics') {
                renderAnalytics();
            } else if (viewName === 'logs') {
                renderFailuresLog();
            } else if (viewName === 'soundscape') {
                initVisualizer();
            } else if (viewName === 'testimony') {
                renderTestimonyVaultFeed();
            }
        }

        function updateSpecificTarget(taskId, inputElement) {
            const todayStr = getTodayString();
            if (state.history[todayStr]) {
                const task = state.history[todayStr].tasks.find(t => t.id === taskId);
                if (task) {
                    task.specificTarget = inputElement.value;
                    saveState();
                    showNotice("Stewardship Target Set", `Calling updated with exact daily target.`, "fa-crosshairs text-amber-500");
                }
            }
        }

        function startSuccessResolution(taskId) {
            const todayStr = getTodayString();
            const task = state.history[todayStr].tasks.find(t => t.id === taskId);
            if (!task) return;

            targetResolvingBlockId = taskId;
            document.getElementById('success-modal-block-title').innerText = task.label;
            document.getElementById('success-modal-specific-target').innerText = task.specificTarget ? task.specificTarget : "No dynamic daily target was defined.";
            document.getElementById('success-notes-input').value = '';
            
            document.getElementById('success-modal').classList.remove('hidden');
        }

        function closeSuccessModal() {
            document.getElementById('success-modal').classList.add('hidden');
            targetResolvingBlockId = null;
        }

        function submitSuccessModal() {
            const todayStr = getTodayString();
            const notes = document.getElementById('success-notes-input').value;

            if (state.history[todayStr] && targetResolvingBlockId) {
                const task = state.history[todayStr].tasks.find(t => t.id === targetResolvingBlockId);
                if (task) {
                    task.status = 'success';
                    task.notes = notes || "Honored successfully in full dedication.";
                    
                    state.successes.push({
                        date: todayStr,
                        time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
                        taskTitle: task.label,
                        category: task.category,
                        specificTarget: task.specificTarget,
                        notes: task.notes
                    });

                    calculateCompliance(todayStr);
                    recalculateStreak();
                    addDisciplineXP(200); 
                    playChime('success');
                    
                    showNotice("Stewardship Met", `Faithfully honored: ${task.label}.`, "fa-circle-check text-emerald-400");
                    
                    renderTodayTimeline();
                    updateHeaderBadges();
                }
            }
            closeSuccessModal();
        }

        // Failure reflection modal operations
        function startFailureResolution(taskId) {
            const todayStr = getTodayString();
            const task = state.history[todayStr].tasks.find(t => t.id === taskId);
            if (!task) return;

            targetResolvingBlockId = taskId;
            document.getElementById('failure-modal-block-title').innerText = task.label;
            document.getElementById('failure-reason-input').value = '';
            
            document.getElementById('failure-modal').classList.remove('hidden');
        }

        function closeFailureModal() {
            document.getElementById('failure-modal').classList.add('hidden');
            targetResolvingBlockId = null;
        }

        function submitFailureModal() {
            const todayStr = getTodayString();
            const reason = document.getElementById('failure-reason-input').value;

            if (!reason.trim()) {
                showNotice("Reflection Needed", "Stewardship accountability requires honest reflection.", "fa-circle-exclamation text-amber-500");
                return;
            }

            if (state.history[todayStr] && targetResolvingBlockId) {
                const task = state.history[todayStr].tasks.find(t => t.id === targetResolvingBlockId);
                if (task) {
                    task.status = 'failed';
                    task.reason = reason;

                    state.failures.push({
                        date: todayStr,
                        time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
                        taskTitle: task.label,
                        category: task.category,
                        reason: reason
                    });

                    calculateCompliance(todayStr);
                    recalculateStreak();
                    subtractDisciplineXP(150); 
                    playChime('failure');

                    showNotice("Reflection Logged", "Take note of straying steps. Seek His strength.", "fa-circle-xmark text-rose-400");
                    
                    renderTodayTimeline();
                    updateHeaderBadges();
                }
            }
            closeFailureModal();
        }

        function renderTodayTimeline() {
            const container = document.getElementById('timeline-container');
            container.innerHTML = '';

            const todayStr = getTodayString();
            const record = state.history[todayStr];

            if (!record || record.tasks.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 bg-slate-950/20 border border-dashed border-slate-900 rounded-xl flex flex-col items-center gap-2">
                        <i class="fa-solid fa-folder-open text-2xl text-slate-700"></i>
                        <span class="text-xs text-slate-400 font-mono">No active calling blocks configured for today.</span>
                        <button onclick="switchView('blueprint')" class="mt-2 bg-amber-600 hover:bg-amber-500 text-slate-950 font-mono font-bold text-[10px] px-3 py-1.5 rounded uppercase tracking-wider transition">Setup Routine Blueprint</button>
                    </div>
                `;
                document.getElementById('today-stats-compliance').innerText = `Stewardship: 0%`;
                return;
            }

            document.getElementById('today-stats-compliance').innerText = `Stewardship: ${record.complianceRatio}%`;

            record.tasks.forEach(task => {
                let statusBadge = '';
                let borderTheme = 'border-slate-900 bg-slate-950/20';
                let actionControls = '';

                if (task.status === 'success') {
                    statusBadge = `<span class="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 text-[9px] font-bold font-mono px-2 py-0.5 rounded-full">HONORED</span>`;
                    borderTheme = 'border-emerald-500/20 bg-emerald-950/5';
                    actionControls = `
                        <div class="text-xs font-mono text-slate-400 max-w-xs text-right italic">
                            "${task.notes}"
                        </div>
                    `;
                } else if (task.status === 'failed') {
                    statusBadge = `<span class="bg-rose-500/10 text-rose-400 border border-rose-500/20 text-[9px] font-bold font-mono px-2 py-0.5 rounded-full">STRAYED</span>`;
                    borderTheme = 'border-rose-500/10 bg-rose-950/5';
                    actionControls = `
                        <div class="text-xs font-mono text-rose-400/80 max-w-xs text-right italic font-semibold">
                            "${task.reason}"
                        </div>
                    `;
                } else {
                    statusBadge = `<span class="bg-slate-900 text-slate-400 border border-slate-800 text-[9px] font-bold font-mono px-2 py-0.5 rounded-full">PENDING</span>`;
                    actionControls = `
                        <div class="flex items-center gap-2">
                            <button onclick="startFailureResolution('${task.id}')" class="bg-rose-500/10 hover:bg-rose-500/20 text-rose-400 border border-rose-500/20 rounded-lg px-3 py-1.5 text-xs font-bold font-mono uppercase tracking-widest transition">Strayed</button>
                            <button onclick="startSuccessResolution('${task.id}')" class="bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-400 border border-emerald-500/20 rounded-lg px-3 py-1.5 text-xs font-bold font-mono uppercase tracking-widest transition">Honored</button>
                        </div>
                    `;
                }

                let colorIndicator = "bg-amber-500"; // Devotion
                if (task.category === 'Husbandry') colorIndicator = "bg-rose-500";
                if (task.category === 'Fatherhood') colorIndicator = "bg-emerald-500";
                if (task.category === 'Business') colorIndicator = "bg-blue-500";
                if (task.category === 'Physical') colorIndicator = "bg-orange-500";
                if (task.category === 'Learning') colorIndicator = "bg-cyan-500";
                if (task.category === 'Sabbath') colorIndicator = "bg-indigo-500";

                const isCurrentlyActive = checkIfBlockIsActive(task.start, task.end);
                const activeStateHighlight = isCurrentlyActive ? 'ring-1 ring-amber-500 glow-border' : '';

                container.innerHTML += `
                    <div class="border ${borderTheme} ${activeStateHighlight} p-4 rounded-xl flex flex-col md:flex-row md:items-center justify-between gap-4 transition-all duration-200 animate-fadeIn">
                        <div class="flex items-start gap-3 w-full md:w-auto">
                            <div class="w-1.5 h-10 rounded-full ${colorIndicator} mt-0.5"></div>
                            <div class="flex flex-col gap-1 w-full max-w-md">
                                <div class="flex items-center gap-2 flex-wrap">
                                    <h4 class="font-bold text-slate-200 text-sm">${task.label}</h4>
                                    ${statusBadge}
                                    ${isCurrentlyActive ? '<span class="bg-amber-500/20 text-amber-400 text-[8px] font-mono font-bold px-1.5 py-0.2 rounded tracking-widest animate-pulse font-mono">ACTIVE TIME</span>' : ''}
                                </div>
                                <span class="text-[11px] text-slate-400 font-mono font-bold">${task.start} - ${task.end} <span class="text-amber-500/80">(${task.category})</span></span>
                                
                                <div class="mt-2 w-full">
                                    <div class="flex items-center gap-2 bg-slate-900 border border-slate-800/80 rounded px-2 py-1">
                                        <span class="text-[9px] font-mono text-slate-500 font-bold uppercase tracking-wider">DAILY TARGET:</span>
                                        <input type="text" value="${task.specificTarget || ''}" placeholder="Define specific objective to honor today..." 
                                            onchange="updateSpecificTarget('${task.id}', this)"
                                            ${task.status !== 'pending' ? 'disabled' : ''}
                                            class="bg-transparent border-none text-[11px] text-slate-200 focus:outline-none w-full placeholder:text-slate-600 disabled:opacity-50">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center justify-end">
                            ${actionControls}
                        </div>
                    </div>
                `;
            });
        }

        function checkIfBlockIsActive(startStr, endStr) {
            const d = new Date();
            const currentMins = d.getHours() * 60 + d.getMinutes();
            return currentMins >= getMinutes(startStr) && currentMins < getMinutes(endStr);
        }

        function dismissIosBanner() {
            document.getElementById('ios-pwa-banner').classList.add('hidden');
        }

        window.onload = function() {
            loadState();
            setupDynamicPWA();
            
            // Connect to IndexedDB testimony storage before loading records
            initIndexedDB().then(() => {
                initializeToday();
                renderTodayTimeline();
                renderBlueprintBlocks();
                renderAnalytics();
                renderFailuresLog();
                updateHeaderBadges();
                updatePushPermissionsLabel();
                updateDailyTestimonyBadge();
            }).catch(err => {
                console.error("Critical: Could not connect local IndexedDB repository.", err);
                initializeToday();
            });

            document.querySelectorAll('.blueprint-day-cb').forEach(cb => {
                cb.checked = (cb.value === state.activeDay);
            });
            
            setInterval(tickEngine, 1000);
        };

        function setBlueprintDay(dayName) {
            state.activeDay = dayName;
            
            const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'];
            days.forEach(day => {
                const btn = document.getElementById(`btn-blue-${day.substring(0,3)}`);
                if (day === dayName) {
                    btn.className = "flex-grow text-xs font-bold py-2.5 rounded-lg font-mono transition bg-amber-500 text-slate-950";
                } else {
                    btn.className = "flex-grow text-xs font-semibold py-2.5 rounded-lg font-mono transition text-slate-400 hover:text-slate-100 hover:bg-slate-900";
                }
            });

            document.querySelectorAll('.blueprint-day-cb').forEach(cb => {
                cb.checked = (cb.value === dayName);
            });

            document.getElementById('blueprint-day-title').innerText = `${dayName} Routine Blocks`;
            renderBlueprintBlocks();
        }

        function renderBlueprintBlocks() {
            const container = document.getElementById('blueprint-blocks-list');
            container.innerHTML = '';

            const dayBlocks = state.blueprint[state.activeDay] || [];
            const sorted = [...dayBlocks].sort((a, b) => getMinutes(a.start) - getMinutes(b.start));

            if (sorted.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 border border-dashed border-slate-900 rounded-xl">
                        <span class="text-xs text-slate-400 font-mono">No calling routines configured for ${state.activeDay}.</span>
                    </div>
                `;
                return;
            }

            sorted.forEach(block => {
                let colorClass = "bg-amber-500";
                if (block.category === 'Husbandry') colorClass = "bg-rose-500";
                if (block.category === 'Fatherhood') colorClass = "bg-emerald-500";
                if (block.category === 'Business') colorClass = "bg-blue-500";
                if (block.category === 'Physical') colorClass = "bg-orange-500";
                if (block.category === 'Learning') colorClass = "bg-cyan-500";
                if (block.category === 'Sabbath') colorClass = "bg-indigo-500";

                container.innerHTML += `
                    <div class="bg-slate-900/60 border border-slate-800 p-3.5 rounded-lg flex items-center justify-between gap-4 animate-fadeIn">
                        <div class="flex items-center gap-3">
                            <div class="w-1.5 h-8 rounded-full ${colorClass}"></div>
                            <div class="flex flex-col">
                                <h4 class="font-bold text-xs text-slate-200">${block.label}</h4>
                                <span class="text-[10px] text-slate-400 font-mono font-semibold">${block.start} - ${block.end} <span class="text-slate-600">(${block.category})</span></span>
                            </div>
                        </div>
                        <button onclick="removeBlueprintBlock('${block.id}')" class="text-slate-500 hover:text-rose-400 p-2 rounded transition">
                            <i class="fa-solid fa-trash-can text-sm"></i>
                        </button>
                    </div>
                `;
            });
        }

        function saveBlueprintBlock(e) {
            e.preventDefault();
            const label = document.getElementById('block-title').value;
            const start = document.getElementById('block-start').value;
            const end = document.getElementById('block-end').value;
            const category = document.getElementById('block-category').value;

            if (start >= end) {
                showNotice("Blueprint Issue", "The start time must precede the scheduled end time.", "fa-circle-exclamation text-rose-400");
                return;
            }

            const checkedDays = Array.from(document.querySelectorAll('.blueprint-day-cb:checked')).map(cb => cb.value);

            if (checkedDays.length === 0) {
                showNotice("Days Needed", "Select at least one day to establish this routine block.", "fa-circle-exclamation text-rose-400");
                return;
            }

            checkedDays.forEach(day => {
                const newBlock = {
                    id: 'b' + Math.random().toString(36).substring(2, 9),
                    label: label,
                    start: start,
                    end: end,
                    category: category
                };
                if (!state.blueprint[day]) {
                    state.blueprint[day] = [];
                }
                state.blueprint[day].push(newBlock);
            });

            saveState();
            renderBlueprintBlocks();

            document.getElementById('block-title').value = '';
            document.getElementById('block-start').value = '';
            document.getElementById('block-end').value = '';
            
            document.querySelectorAll('.blueprint-day-cb').forEach(cb => {
                cb.checked = (cb.value === state.activeDay);
            });

            const currentDayName = weekDays[new Date().getDay()];
            if (checkedDays.includes(currentDayName)) {
                reSyncActiveDayExecution();
            }

            showNotice("Covenant Formulated", `Routine block synchronized across: ${checkedDays.join(', ')}.`, "fa-circle-check text-emerald-400");
        }

        function removeBlueprintBlock(blockId) {
            const dayBlocks = state.blueprint[state.activeDay] || [];
            state.blueprint[state.activeDay] = dayBlocks.filter(b => b.id !== blockId);
            
            saveState();
            renderBlueprintBlocks();
            
            const currentDayName = weekDays[new Date().getDay()];
            if (state.activeDay === currentDayName) {
                reSyncActiveDayExecution();
            }

            showNotice("Block Wiped", "Blueprint routine removed.", "fa-trash-can text-slate-500");
        }

        function clearAllBlueprintBlocks() {
            if (confirm(`Do you wish to completely clear all routine blocks for ${state.activeDay}?`)) {
                state.blueprint[state.activeDay] = [];
                saveState();
                renderBlueprintBlocks();
                
                const currentDayName = weekDays[new Date().getDay()];
                if (state.activeDay === currentDayName) {
                    reSyncActiveDayExecution();
                }

                showNotice("Day Cleared", `Routine blueprint wiped for ${state.activeDay}.`, "fa-eraser text-yellow-500");
            }
        }

        function reSyncActiveDayExecution() {
            const todayStr = getTodayString();
            const todayDayName = weekDays[new Date().getDay()];
            const dayBlueprint = state.blueprint[todayDayName] || [];

            if (!state.history[todayStr]) {
                initializeToday();
                return;
            }

            const currentTasks = state.history[todayStr].tasks;
            const updatedTasks = [];
            const sortedBlueprint = [...dayBlueprint].sort((a, b) => getMinutes(a.start) - getMinutes(b.start));

            sortedBlueprint.forEach(bp => {
                const existing = currentTasks.find(t => t.blueprintId === bp.id);
                if (existing) {
                    updatedTasks.push(existing);
                } else {
                    updatedTasks.push({
                        id: bp.id + '_' + Date.now() + '_' + Math.floor(Math.random() * 1000),
                        blueprintId: bp.id,
                        label: bp.label,
                        start: bp.start,
                        end: bp.end,
                        category: bp.category,
                        specificTarget: '',
                        status: 'pending',
                        notes: '',
                        reason: ''
                    });
                }
            });

            currentTasks.forEach(task => {
                if (!task.blueprintId && (task.status === 'success' || task.status === 'failed')) {
                    updatedTasks.push(task);
                }
            });

            state.history[todayStr].tasks = updatedTasks;
            calculateCompliance(todayStr);
            saveState();
            renderTodayTimeline();
        }

        function renderAnalytics() {
            const chartContainer = document.getElementById('compliance-chart-container');
            chartContainer.innerHTML = '';

            const dates = [];
            for (let i = 6; i >= 0; i--) {
                const d = new Date();
                d.setDate(d.getDate() - i);
                let month = '' + (d.getMonth() + 1);
                let day = '' + d.getDate();
                if (month.length < 2) month = '0' + month;
                if (day.length < 2) day = '0' + day;
                dates.push([d.getFullYear(), month, day].join('-'));
            }

            dates.forEach(dateStr => {
                const record = state.history[dateStr];
                const complianceVal = record ? record.complianceRatio : 0;
                
                const d = new Date(dateStr + "T00:00:00");
                const dayLabel = d.toLocaleDateString([], { weekday: 'short' });

                let barColor = "bg-slate-800";
                let textCol = "text-slate-500";
                if (record) {
                    if (complianceVal >= 75) {
                        barColor = "bg-gradient-to-t from-emerald-600 to-emerald-400 shadow-md shadow-emerald-500/10";
                        textCol = "text-emerald-400";
                    } else if (complianceVal > 0) {
                        barColor = "bg-gradient-to-t from-rose-600 to-rose-400 shadow-md shadow-rose-500/10";
                        textCol = "text-rose-400";
                    }
                }

                chartContainer.innerHTML += `
                    <div class="flex flex-col items-center gap-2 h-full flex-grow">
                        <span class="text-[9px] font-mono font-bold ${textCol}">${complianceVal}%</span>
                        <div class="w-8 rounded-t-md ${barColor} transition-all duration-300" style="height: ${Math.max(8, complianceVal)}%"></div>
                        <span class="text-[9px] font-mono uppercase tracking-wider text-slate-400">${dayLabel}</span>
                    </div>
                `;
            });

            const catMap = { Devotion: 0, Husbandry: 0, Fatherhood: 0, Business: 0, Physical: 0, Learning: 0, Sabbath: 0 };
            let totalAllocatedHours = 0;

            Object.values(state.blueprint).forEach(day => {
                day.forEach(block => {
                    const startArr = block.start.split(':');
                    const endArr = block.end.split(':');
                    const hs = parseFloat(startArr[0]) + parseFloat(startArr[1])/60;
                    const he = parseFloat(endArr[0]) + parseFloat(endArr[1])/60;
                    const duration = he - hs;
                    if (duration > 0 && catMap[block.category] !== undefined) {
                        catMap[block.category] += duration;
                        totalAllocatedHours += duration;
                    }
                });
            });

            const barContainer = document.getElementById('category-bars');
            barContainer.innerHTML = '';

            const keys = Object.keys(catMap);
            keys.forEach(cat => {
                const value = catMap[cat];
                const percentage = totalAllocatedHours > 0 ? Math.round((value / totalAllocatedHours) * 100) : 0;
                let colorClass = "bg-amber-500";
                if (cat === 'Husbandry') colorClass = "bg-rose-500";
                if (cat === 'Fatherhood') colorClass = "bg-emerald-500";
                if (cat === 'Business') colorClass = "bg-blue-500";
                if (cat === 'Physical') colorClass = "bg-orange-500";
                if (cat === 'Learning') colorClass = "bg-cyan-500";
                if (cat === 'Sabbath') colorClass = "bg-indigo-500";

                let catLabel = cat;
                if (cat === 'Physical') catLabel = 'Physical Temple (Exercise)';
                if (cat === 'Learning') catLabel = 'Intellectual (Learning)';

                barContainer.innerHTML += `
                    <div class="flex flex-col gap-1">
                        <div class="flex justify-between text-[10px] font-mono">
                            <span class="text-slate-300">${catLabel}</span>
                            <span class="text-slate-400">${Math.round(value)} Hrs/Wk (${percentage}%)</span>
                        </div>
                        <div class="w-full bg-slate-900 h-1.5 rounded-full overflow-hidden border border-slate-800">
                            <div class="h-full ${colorClass}" style="width: ${percentage}%"></div>
                        </div>
                    </div>
                `;
            });

            renderMonthlyCalendar();
        }

        function setAnalyticsTimeframe(timeframe) {
            const btnWeek = document.getElementById('btn-timeframe-week');
            const btnMonth = document.getElementById('btn-timeframe-month');
            const weekContainer = document.getElementById('compliance-chart-container');
            const monthContainer = document.getElementById('monthly-calendar-view');

            if (timeframe === 'week') {
                btnWeek.className = "text-[10px] font-bold font-mono px-2.5 py-1 rounded bg-amber-500/10 text-amber-400 border border-amber-500/20 transition-all";
                btnMonth.className = "text-[10px] font-bold font-mono px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-all";
                weekContainer.classList.remove('hidden');
                weekContainer.classList.add('flex');
                monthContainer.classList.add('hidden');
            } else {
                btnWeek.className = "text-[10px] font-bold font-mono px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-all";
                btnMonth.className = "text-[10px] font-bold font-mono px-2.5 py-1 rounded bg-amber-500/10 text-amber-400 border border-amber-500/20 transition-all";
                weekContainer.classList.remove('flex');
                weekContainer.classList.add('hidden');
                monthContainer.classList.remove('hidden');
                renderMonthlyCalendar();
            }
        }

        function changeMonth(direction) {
            currentCalendarDate.setMonth(currentCalendarDate.getMonth() + direction);
            renderMonthlyCalendar();
        }

        function renderMonthlyCalendar() {
            const year = currentCalendarDate.getFullYear();
            const month = currentCalendarDate.getMonth();
            
            const monthNames = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
            document.getElementById('calendar-month-year').innerText = `${monthNames[month]} ${year}`;

            const firstDay = new Date(year, month, 1);
            const startingDayOfWeek = firstDay.getDay();
            const daysInMonth = new Date(year, month + 1, 0).getDate();

            const grid = document.getElementById('calendar-grid');
            grid.innerHTML = '';

            for (let i = 0; i < startingDayOfWeek; i++) {
                grid.innerHTML += `<div class="aspect-square bg-transparent"></div>`;
            }

            for (let dayNum = 1; dayNum <= daysInMonth; dayNum++) {
                const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(dayNum).padStart(2, '0')}`;
                const record = state.history[dateStr];
                
                let dayBg = "bg-slate-950/40 border border-slate-900";
                let dayText = "text-slate-500 font-mono";
                let badgeDot = "";

                if (record && record.tasks.length > 0) {
                    if (record.complianceRatio >= 75) {
                        dayBg = "bg-emerald-500/10 border border-emerald-500/20";
                        dayText = "text-emerald-400 font-bold font-mono";
                        badgeDot = `<span class="w-1 h-1 rounded-full bg-emerald-400 mt-1"></span>`;
                    } else {
                        dayBg = "bg-rose-500/10 border border-rose-500/20";
                        dayText = "text-rose-400 font-bold font-mono";
                        badgeDot = `<span class="w-1 h-1 rounded-full bg-rose-400 mt-1"></span>`;
                    }
                }

                const today = new Date();
                const isToday = today.getFullYear() === year && today.getMonth() === month && today.getDate() === dayNum;
                if (isToday) {
                    dayBg += " ring-1 ring-amber-500 ring-offset-1 ring-offset-slate-950";
                    dayText += " underline decoration-amber-500 decoration-2";
                }

                grid.innerHTML += `
                    <div class="aspect-square flex flex-col items-center justify-center rounded-lg p-1 text-[10px] ${dayBg} ${dayText} cursor-help transition hover:brightness-125" title="${dateStr}${record ? ' // Stewardship: ' + record.complianceRatio + '%' : ' // No Records'}">
                        <span>${dayNum}</span>
                        ${badgeDot}
                    </div>
                `;
            }
        }

        function toggleLogTab(tabName) {
            state.currentLogTab = tabName;
            const btnS = document.getElementById('btn-tab-success');
            const btnF = document.getElementById('btn-tab-failure');

            if (tabName === 'success') {
                btnS.className = "bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 text-xs font-bold font-mono px-4 py-2 rounded-lg transition";
                btnF.className = "text-slate-400 hover:text-slate-200 text-xs font-bold font-mono px-4 py-2 rounded-lg transition border border-transparent";
            } else {
                btnF.className = "bg-rose-500/10 text-rose-400 border border-rose-500/20 text-xs font-bold font-mono px-4 py-2 rounded-lg transition";
                btnS.className = "text-slate-400 hover:text-slate-200 text-xs font-bold font-mono px-4 py-2 rounded-lg transition border border-transparent";
            }
            renderFailuresLog();
        }

        function renderFailuresLog() {
            const container = document.getElementById('logs-container');
            container.innerHTML = '';

            if (state.currentLogTab === 'success') {
                const logs = [...state.successes].reverse();
                if (logs.length === 0) {
                    container.innerHTML = `
                        <div class="text-center py-10 bg-slate-950/20 border border-dashed border-slate-900 rounded-xl">
                            <span class="text-xs text-slate-500 font-mono font-bold">No successes logged in your ledger yet.</span>
                        </div>
                    `;
                    return;
                }

                logs.forEach(log => {
                    container.innerHTML += `
                        <div class="bg-slate-950/40 border border-slate-900 p-4 rounded-xl flex flex-col gap-1.5 animate-fadeIn">
                            <div class="flex justify-between items-center flex-wrap gap-2">
                                <span class="bg-emerald-500/10 text-emerald-400 text-[9px] font-bold font-mono px-2 py-0.5 rounded border border-emerald-500/20">FAITHFUL COVENANT LOG</span>
                                <span class="text-[10px] text-slate-500 font-mono">${log.date} @ ${log.time}</span>
                            </div>
                            <h4 class="text-xs font-bold text-slate-200 mt-1">${log.taskTitle} <span class="text-slate-500 font-normal">(${log.category})</span></h4>
                            ${log.specificTarget ? `<p class="text-[11px] text-slate-400 font-mono"><strong class="text-amber-500">Stewardship Target Set:</strong> ${log.specificTarget}</p>` : ''}
                            <p class="text-xs text-slate-300 italic bg-slate-900/40 p-2.5 border border-slate-900/60 rounded mt-1">"${log.notes}"</p>
                        </div>
                    `;
                });
            } else {
                const logs = [...state.failures].reverse();
                if (logs.length === 0) {
                    container.innerHTML = `
                        <div class="text-center py-10 bg-slate-950/20 border border-dashed border-slate-900 rounded-xl">
                            <span class="text-xs text-slate-500 font-mono font-bold text-emerald-500/80">Ledger is clear. Complete faithfulness holds today.</span>
                        </div>
                    `;
                    return;
                }

                logs.forEach(log => {
                    container.innerHTML += `
                        <div class="bg-slate-950/40 border border-slate-900 p-4 rounded-xl flex flex-col gap-1.5 animate-fadeIn">
                            <div class="flex justify-between items-center flex-wrap gap-2">
                                <span class="bg-rose-500/10 text-rose-400 text-[9px] font-bold font-mono px-2 py-0.5 rounded border border-rose-500/20">STRAYING HEART REFLECTION</span>
                                <span class="text-[10px] text-slate-500 font-mono">${log.date} @ ${log.time}</span>
                            </div>
                            <h4 class="text-xs font-bold text-slate-200 mt-1">${log.taskTitle} <span class="text-slate-500 font-normal">(${log.category})</span></h4>
                            <p class="text-xs text-rose-300 italic bg-slate-900/40 p-2.5 border border-slate-900/60 rounded mt-1">"${log.reason}"</p>
                        </div>
                    `;
                });
            }
        }

        function updateHeaderBadges() {
            document.getElementById('header-streak-count').innerText = `${state.streak}D`;
            document.getElementById('stats-streak').innerText = `${state.streak} Days`;

            let totalDaysEvaluated = 0;
            let sumCompliance = 0;
            let totalBlocksResolved = 0;

            Object.values(state.history).forEach(record => {
                if (record.tasks && record.tasks.length > 0) {
                    totalDaysEvaluated++;
                    sumCompliance += record.complianceRatio;
                    totalBlocksResolved += record.tasks.filter(t => t.status === 'success').length;
                }
            });

            const rawAverage = totalDaysEvaluated > 0 ? Math.round(sumCompliance / totalDaysEvaluated) : 0;
            document.getElementById('stats-adherence').innerText = `${rawAverage}%`;
            document.getElementById('stats-completed').innerText = totalBlocksResolved;

            // Alignment Level Updates
            const levelText = document.getElementById('header-level-num');
            const levelTitle = document.getElementById('header-rank-title');
            const xpCircle = document.getElementById('xp-circle-bar');
            
            if (levelText && levelTitle && xpCircle) {
                levelText.innerText = state.level;
                levelTitle.innerText = getRankTitle(state.level);
                
                // SVG circular indicators calculations
                const threshold = state.level * 1000;
                const ratio = Math.min(1, state.xp / threshold);
                const circumference = 2 * Math.PI * 12; // 75.39
                const offset = circumference - (ratio * circumference);
                xpCircle.setAttribute('stroke-dashoffset', offset);
            }
        }

        function tickEngine() {
            const now = new Date();
            
            const hh = String(now.getHours()).padStart(2, '0');
            const mm = String(now.getMinutes()).padStart(2, '0');
            const ss = String(now.getSeconds()).padStart(2, '0');
            
            const clockEl = document.getElementById('clock-display');
            if (clockEl) clockEl.innerText = `${hh}:${mm}:${ss}`;

            const dateDisplayEl = document.getElementById('date-display');
            if (dateDisplayEl) {
                const dayString = now.toLocaleDateString([], { weekday: 'long', month: 'short', day: 'numeric' });
                dateDisplayEl.innerText = dayString.toUpperCase();
            }

            const todayStr = getTodayString();
            const record = state.history[todayStr];

            if (record && record.tasks.length > 0) {
                const currentMins = now.getHours() * 60 + now.getMinutes();
                let activeTask = null;

                record.tasks.forEach(task => {
                    const sm = getMinutes(task.start);
                    const em = getMinutes(task.end);
                    if (currentMins >= sm && currentMins < em) {
                        activeTask = task;
                    }
                });

                if (activeTask) {
                    document.getElementById('current-block-title').innerText = activeTask.label;
                    document.getElementById('current-block-times').innerText = `${activeTask.start} - ${activeTask.end} (${activeTask.category})`;
                    
                    const targetEndMins = getMinutes(activeTask.end);
                    const remainingMinutes = targetEndMins - currentMins - 1;
                    const remainingSeconds = 60 - now.getSeconds();

                    const formattedMin = String(remainingMinutes).padStart(2, '0');
                    const formattedSec = String(remainingSeconds === 60 ? 0 : remainingSeconds).padStart(2, '0');
                    document.getElementById('current-block-countdown').innerText = `${formattedMin}:${formattedSec}`;

                    const durationMins = getMinutes(activeTask.end) - getMinutes(activeTask.start);
                    const elapsedMins = currentMins - getMinutes(activeTask.start);
                    const totalElapsedSecs = (elapsedMins * 60) + now.getSeconds();
                    const totalDurationSecs = durationMins * 60;
                    const percent = Math.min(100, Math.max(0, (totalElapsedSecs / totalDurationSecs) * 100));
                    document.getElementById('current-block-progress').style.width = `${percent}%`;

                    if (state.lastCheckedBlock !== activeTask.id) {
                        state.lastCheckedBlock = activeTask.id;
                        
                        playChime('transition');
                        if ('Notification' in window && Notification.permission === 'granted') {
                            new Notification("Covenant Transition Shifting", {
                                body: `Calling shifted to: ${activeTask.label} until ${activeTask.end}. Honor your focus.`,
                                icon: "https://placehold.co/192x192/b45309/ffffff?text=Surrender"
                            });
                        }
                        showNotice("Covenant Shifting", `Shift focus: ${activeTask.label}`, "fa-clock text-amber-500");
                        autoCheckFailures();
                    }
                } else {
                    document.getElementById('current-block-title').innerText = "Quiet Unscheduled Time";
                    document.getElementById('current-block-times').innerText = "Guard your focus. Live intentionally.";
                    document.getElementById('current-block-countdown').innerText = "00:00";
                    document.getElementById('current-block-progress').style.width = '0%';
                    state.lastCheckedBlock = null;
                }
            } else {
                document.getElementById('current-block-title').innerText = "No Routine Set Up";
                document.getElementById('current-block-times').innerText = "Weekly blueprint holds no scheduled items today.";
                document.getElementById('current-block-countdown').innerText = "00:00";
                document.getElementById('current-block-progress').style.width = '0%';
            }

            if (now.getSeconds() === 0) {
                autoCheckFailures();
            }
        }

        function setupDynamicPWA() {
            const manifest = {
                "name": "Surrender // Devoted Stewardship",
                "short_name": "Surrender",
                "start_url": window.location.href,
                "display": "standalone",
                "background_color": "#02030a",
                "theme_color": "#02030a",
                "icons": [
                    {
                        "src": "https://placehold.co/192x192/b45309/ffffff?text=Surrender",
                        "sizes": "192x192",
                        "type": "image/png"
                    },
                    {
                        "src": "https://placehold.co/512x512/b45309/ffffff?text=Surrender",
                        "sizes": "512x512",
                        "type": "image/png"
                    }
                ]
            };
            const stringManifest = JSON.stringify(manifest);
            const blobManifest = new Blob([stringManifest], {type: 'application/json'});
            const manifestURL = URL.createObjectURL(blobManifest);
            document.getElementById('manifest-placeholder').setAttribute('href', manifestURL);

            if ('serviceWorker' in navigator) {
                const swCode = `
                    self.addEventListener('install', (e) => {
                        self.skipWaiting();
                    });
                    self.addEventListener('activate', (e) => {
                        e.waitUntil(clients.claim());
                    });
                    self.addEventListener('fetch', (e) => {
                        e.respondWith(
                            fetch(e.request).catch(() => {
                                return new Response("Running completely offline.");
                            })
                        );
                    });
                `;
                const blobSw = new Blob([swCode], {type: 'application/javascript'});
                const swUrl = URL.createObjectURL(blobSw);
                navigator.serviceWorker.register(swUrl)
                    .then(() => console.log('Stewardship PWA operational.'))
                    .catch((err) => console.log('Deferred sw registration: ', err));
            }

            const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
            const isPWAStandalone = window.navigator.standalone === true || window.matchMedia('(display-mode: standalone)').matches;
            
            if (isMobile && !isPWAStandalone) {
                document.getElementById('ios-pwa-banner').classList.remove('hidden');
            }
        }

        // Setup direct toggle controls between camera feeds and raw file imports
        function toggleVideoSourceMode() {
            disableCameraStream();
            clearActiveVideoSelection();

            const fileRow = document.getElementById('file-uploader-row');
            const camRow = document.getElementById('camera-action-row');
            const toggleBtn = document.getElementById('btn-video-toggle');
            const paneTitle = document.getElementById('testimony-pane-title');

            if (videoMode === 'camera') {
                videoMode = 'file';
                fileRow.classList.remove('hidden');
                camRow.classList.add('hidden');
                toggleBtn.innerText = "Use Live Camera";
                paneTitle.innerHTML = `<i class="fa-solid fa-file-video text-amber-500 animate-pulse"></i> Import Testimony Chapter`;
            } else {
                videoMode = 'camera';
                fileRow.classList.add('hidden');
                camRow.classList.remove('hidden');
                toggleBtn.innerText = "Use Local Clip File";
                paneTitle.innerHTML = `<span class="w-2 h-2 rounded-full bg-rose-500 recording-dot"></span> Capture Today's Chapter`;
            }
        }

        function clearActiveVideoSelection() {
            activeVideoBlob = null;
            document.getElementById('testimony-file-input').value = '';
            
            const playback = document.getElementById('testimony-playback');
            playback.pause();
            playback.src = '';
            playback.classList.add('hidden');

            document.getElementById('camera-placeholder').classList.remove('hidden');
            document.getElementById('testimony-trimmer-box').classList.add('hidden');
            document.getElementById('btn-save-testimony').disabled = true;

            if (playIntervalWatcher) {
                clearInterval(playIntervalWatcher);
                playIntervalWatcher = null;
            }
        }

        async function initializeCameraStream() {
            try {
                disableCameraStream();
                clearActiveVideoSelection();

                cameraStream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: 'user', width: { ideal: 640 }, height: { ideal: 480 } },
                    audio: true
                });

                const preview = document.getElementById('recorder-preview');
                preview.srcObject = cameraStream;
                preview.classList.remove('hidden');
                document.getElementById('camera-placeholder').classList.add('hidden');

                document.getElementById('btn-camera-record').disabled = false;
                document.getElementById('btn-camera-init').innerText = "Recalibrate Camera";
                showNotice("Camera Active", "Live testimony recording stream loaded.", "fa-camera text-emerald-400");
            } catch (err) {
                console.error("Camera access denied.", err);
                showNotice("Hardware Blocked", "Allow camera access or toggle to File Import Mode.", "fa-triangle-exclamation text-amber-500");
            }
        }

        function disableCameraStream() {
            if (cameraStream) {
                cameraStream.getTracks().forEach(track => track.stop());
                cameraStream = null;
            }
            const preview = document.getElementById('recorder-preview');
            preview.srcObject = null;
            preview.classList.add('hidden');
            
            document.getElementById('btn-camera-record').disabled = true;
            document.getElementById('btn-camera-record').innerText = "Record Clip";
            document.getElementById('btn-camera-record').className = "flex-grow bg-rose-950/20 text-rose-500 border border-rose-500/10 text-xs py-2.5 rounded-lg font-mono font-bold transition flex items-center justify-center gap-2";
            isRecording = false;

            if (recordingSecondsInterval) {
                clearInterval(recordingSecondsInterval);
                recordingSecondsInterval = null;
            }
            document.getElementById('recording-timer').classList.add('hidden');
        }

        function toggleRecording() {
            if (!cameraStream) return;

            const recBtn = document.getElementById('btn-camera-record');

            if (!isRecording) {
                // START RECORDING
                recordedVideoChunks = [];
                let options = { mimeType: 'video/webm;codecs=vp9,opus' };
                if (!MediaRecorder.isTypeSupported(options.mimeType)) {
                    options = { mimeType: 'video/webm;codecs=vp8,opus' };
                }
                if (!MediaRecorder.isTypeSupported(options.mimeType)) {
                    options = { mimeType: 'video/webm' };
                }

                try {
                    mediaRecorder = new MediaRecorder(cameraStream, options);
                } catch(e) {
                    mediaRecorder = new MediaRecorder(cameraStream);
                }

                mediaRecorder.ondataavailable = (e) => {
                    if (e.data && e.data.size > 0) {
                        recordedVideoChunks.push(e.data);
                    }
                };

                mediaRecorder.onstop = () => {
                    activeVideoBlob = new Blob(recordedVideoChunks, { type: 'video/webm' });
                    setupPlaybackForEdit(activeVideoBlob);
                };

                mediaRecorder.start(10); // Capture chunk intervals
                isRecording = true;

                // Configure timer UI
                recordingTimeElapsed = 0;
                document.getElementById('recording-time-span').innerText = "00:00";
                document.getElementById('recording-timer').classList.remove('hidden');
                
                recordingSecondsInterval = setInterval(() => {
                    recordingTimeElapsed++;
                    const mm = String(Math.floor(recordingTimeElapsed / 60)).padStart(2, '0');
                    const ss = String(recordingTimeElapsed % 60).padStart(2, '0');
                    document.getElementById('recording-time-span').innerText = `${mm}:${ss}`;
                }, 1000);

                recBtn.innerHTML = `<i class="fa-solid fa-square text-xs animate-pulse"></i> End Capture`;
                recBtn.className = "flex-grow bg-rose-600 hover:bg-rose-500 text-white border border-transparent text-xs py-2.5 rounded-lg font-mono font-bold transition flex items-center justify-center gap-2";
            } else {
                // STOP RECORDING
                mediaRecorder.stop();
                disableCameraStream();
                showNotice("Recording Captured", "Review and trim your clip before vault deposit.", "fa-circle-check text-emerald-400");
            }
        }

        // Handle uploaded/imported local testimony video
        function handleFileSelected(event) {
            const file = event.target.files[0];
            if (file) {
                activeVideoBlob = file;
                setupPlaybackForEdit(file);
                showNotice("Video Imported", "Ready for trim calibration and notes.", "fa-file-video text-amber-500");
            }
        }

        function setupPlaybackForEdit(blob) {
            const playback = document.getElementById('testimony-playback');
            const objectUrl = URL.createObjectURL(blob);
            
            playback.src = objectUrl;
            playback.classList.remove('hidden');
            document.getElementById('camera-placeholder').classList.add('hidden');
            document.getElementById('recorder-preview').classList.add('hidden');

            // Wait for video meta duration metadata to adjust trim bounds
            playback.onloadedmetadata = () => {
                const duration = playback.duration;
                if (!isNaN(duration) && isFinite(duration)) {
                    document.getElementById('trim-start').value = 0;
                    document.getElementById('trim-start').max = duration;
                    document.getElementById('trim-end').value = duration.toFixed(1);
                    document.getElementById('trim-end').max = duration;
                    document.getElementById('trim-indicators').innerText = `0.0s - ${duration.toFixed(1)}s`;
                    document.getElementById('testimony-trimmer-box').classList.remove('hidden');
                }
            };

            document.getElementById('btn-save-testimony').disabled = false;

            // Initialize trimmer watcher logic loop (Trims video playback locally)
            if (playIntervalWatcher) clearInterval(playIntervalWatcher);
            playIntervalWatcher = setInterval(() => {
                const start = parseFloat(document.getElementById('trim-start').value) || 0;
                const end = parseFloat(document.getElementById('trim-end').value) || playback.duration;
                
                if (playback.currentTime < start) {
                    playback.currentTime = start;
                }
                if (playback.currentTime > end) {
                    playback.currentTime = start;
                }
            }, 100);
        }

        function updateTrimBounds() {
            const playback = document.getElementById('testimony-playback');
            const startInput = document.getElementById('trim-start');
            const endInput = document.getElementById('trim-end');

            let start = parseFloat(startInput.value) || 0;
            let end = parseFloat(endInput.value) || playback.duration;

            if (start >= end) {
                start = Math.max(0, end - 0.5);
                startInput.value = start.toFixed(1);
            }

            document.getElementById('trim-indicators').innerText = `${start.toFixed(1)}s - ${end.toFixed(1)}s`;
            playback.currentTime = start;
        }

        function updateOverlayText() {
            const selector = document.getElementById('testimony-overlay');
            const overlayDisplay = document.getElementById('recording-overlay-preview');
            
            if (selector.value) {
                overlayDisplay.innerText = selector.value;
                overlayDisplay.classList.remove('hidden');
            } else {
                overlayDisplay.classList.add('hidden');
            }
        }

        function switchToRecordingState() {
            switchView('testimony');
            if (videoMode === 'camera') {
                initializeCameraStream();
            }
        }

        function commitTestimony() {
            if (!activeVideoBlob) {
                showNotice("Missing Asset", "Cannot save. Record or import a testimony clip first.", "fa-triangle-exclamation text-amber-500");
                return;
            }

            const todayStr = getTodayString();
            const notes = document.getElementById('testimony-notes').value || "No detailed notes entered.";
            const overlay = document.getElementById('testimony-overlay').value;
            const start = parseFloat(document.getElementById('trim-start').value) || 0;
            const end = parseFloat(document.getElementById('trim-end').value) || 0;

            const testimonyRecord = {
                id: 't_' + todayStr + '_' + Date.now(),
                date: todayStr,
                timestamp: Date.now(),
                blob: activeVideoBlob, // Stored directly as a binary video blob!
                notes: notes,
                overlayText: overlay,
                trimStart: start,
                trimEnd: end
            };

            const transaction = indexedDbInstance.transaction(['testimonies'], 'readwrite');
            const store = transaction.objectStore(['testimonies']);
            const request = store.add(testimonyRecord);

            request.onsuccess = () => {
                showNotice("Vault Entry Stored", "Testimony Chapter deposited securely.", "fa-vault text-amber-500");
                addDisciplineXP(250); // Generous reward for documentation integrity
                
                // Reset inputs and deck state
                document.getElementById('testimony-notes').value = '';
                document.getElementById('testimony-overlay').value = '';
                document.getElementById('recording-overlay-preview').classList.add('hidden');
                clearActiveVideoSelection();
                
                renderTestimonyVaultFeed();
                updateDailyTestimonyBadge();
            };

            request.onerror = (e) => {
                console.error("Failed to commit testimony in device store.", e);
                showNotice("Storage Error", "IndexedDB write failed. Verify storage space.", "fa-triangle-exclamation text-rose-500");
            };
        }

        function renderTestimonyVaultFeed() {
            const container = document.getElementById('testimony-timeline-vault');
            container.innerHTML = '';

            const transaction = indexedDbInstance.transaction(['testimonies'], 'readonly');
            const store = transaction.objectStore('testimonies');
            const request = store.getAll();

            request.onsuccess = (e) => {
                const records = e.target.result || [];
                // Sort chronologically (newest first)
                records.sort((a, b) => b.timestamp - a.timestamp);

                document.getElementById('vault-count-label').innerText = `${records.length} CHAPTER${records.length === 1 ? '' : 'S'}`;

                if (records.length === 0) {
                    container.innerHTML = `
                        <div class="text-center py-16 border border-dashed border-slate-900 rounded-xl flex flex-col items-center gap-2">
                            <i class="fa-solid fa-video-slash text-2xl text-slate-700"></i>
                            <span class="text-xs text-slate-500 font-mono font-bold">The Testimony Vault holds no chapters yet.</span>
                            <span class="text-[10px] text-slate-600 max-w-xs mt-1">Begin documenting the wilderness trials and victories as proof of His grace.</span>
                        </div>
                    `;
                    return;
                }

                records.forEach(rec => {
                    const objectUrl = URL.createObjectURL(rec.blob);
                    const formattedDate = new Date(rec.timestamp).toLocaleDateString([], { weekday: 'long', year: 'numeric', month: 'short', day: 'numeric' });
                    
                    // Create dynamic trim bound triggers for playback inside the feed list
                    const cardVideoId = `vault-video-${rec.id}`;

                    container.innerHTML += `
                        <div class="bg-slate-900/40 border border-slate-900 p-4 rounded-xl flex flex-col gap-3 animate-fadeIn">
                            <div class="flex justify-between items-start flex-wrap gap-2">
                                <div class="flex flex-col gap-0.5">
                                    <span class="text-[10px] text-amber-500 font-bold font-mono uppercase tracking-wider">${formattedDate}</span>
                                    <span class="text-[8px] text-slate-500 font-mono">FILE: ${rec.blob.type} (${(rec.blob.size / (1024 * 1024)).toFixed(2)} MB)</span>
                                </div>
                                <div class="flex gap-1">
                                    <button onclick="downloadTestimonyClip('${rec.id}')" title="Download original clip" class="bg-slate-950 hover:bg-slate-800 text-slate-400 hover:text-slate-200 text-[10px] font-mono px-2 py-1 rounded border border-slate-800 transition flex items-center gap-1">
                                        <i class="fa-solid fa-download"></i> Export
                                    </button>
                                    <button onclick="deleteTestimonyRecord('${rec.id}')" title="Delete record" class="bg-rose-950/20 text-rose-400 hover:bg-rose-500 hover:text-slate-950 text-[10px] font-mono px-2 py-1 rounded border border-rose-500/10 transition flex items-center gap-1">
                                        <i class="fa-solid fa-trash-can"></i> Wipe
                                    </button>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                                <div class="md:col-span-5 aspect-video bg-slate-950 rounded-lg overflow-hidden border border-slate-800 relative">
                                    <video id="${cardVideoId}" controls playsinline class="w-full h-full object-cover" src="${objectUrl}" onloadedmetadata="applyCardTrimBindings('${cardVideoId}', ${rec.trimStart}, ${rec.trimEnd})"></video>
                                    
                                    ${rec.overlayText ? `
                                        <div class="absolute top-2 left-2 bg-slate-950/80 border border-amber-500/20 text-amber-500 text-[8px] font-bold font-mono px-1.5 py-0.2 rounded uppercase tracking-widest">
                                            ${rec.overlayText}
                                        </div>
                                    ` : ''}
                                </div>
                                
                                <div class="md:col-span-7 flex flex-col justify-between">
                                    <div class="flex flex-col gap-1.5">
                                        <span class="text-[9px] font-mono font-bold text-slate-500 uppercase tracking-widest">TESTIMONY REFLECTION:</span>
                                        <p class="text-xs text-slate-300 italic leading-relaxed bg-slate-950/20 p-2.5 rounded border border-slate-950/60">
                                            "${rec.notes}"
                                        </p>
                                    </div>
                                    
                                    ${rec.trimEnd > 0 ? `
                                        <div class="mt-2 text-[9px] font-mono text-amber-500/80 flex items-center gap-1">
                                            <i class="fa-solid fa-scissors"></i> Playback trim active: ${rec.trimStart.toFixed(1)}s - ${rec.trimEnd.toFixed(1)}s
                                        </div>
                                    ` : ''}
                                </div>
                            </div>
                        </div>
                    `;
                });
            };
        }

        // Apply active local trim restrictions to library preview videos
        function applyCardTrimBindings(videoElId, trimStart, trimEnd) {
            const video = document.getElementById(videoElId);
            if (!video || trimEnd <= 0) return;

            video.addEventListener('timeupdate', () => {
                if (video.currentTime < trimStart) {
                    video.currentTime = trimStart;
                }
                if (video.currentTime > trimEnd) {
                    video.currentTime = trimStart;
                }
            });
        }

        function downloadTestimonyClip(recordId) {
            const transaction = indexedDbInstance.transaction(['testimonies'], 'readonly');
            const store = transaction.objectStore('testimonies');
            const request = store.get(recordId);

            request.onsuccess = (e) => {
                const rec = e.target.result;
                if (rec) {
                    const objectUrl = URL.createObjectURL(rec.blob);
                    const link = document.createElement('a');
                    link.href = objectUrl;
                    link.download = `Surrender_Testimony_${rec.date}_${recordId.substring(2,6)}.webm`;
                    document.body.appendChild(link);
                    link.click();
                    document.body.removeChild(link);
                    showNotice("Clip Exported", "Video downloaded to system files successfully.", "fa-file-arrow-down text-emerald-400");
                }
            };
        }

        function deleteTestimonyRecord(recordId) {
            if (confirm("Are you absolutely sure you want to delete this recorded testimony from your secure device database? This cannot be undone.")) {
                const transaction = indexedDbInstance.transaction(['testimonies'], 'readwrite');
                const store = transaction.objectStore('testimonies');
                const request = store.delete(recordId);

                request.onsuccess = () => {
                    showNotice("Record Removed", "Video permanently deleted from vault.", "fa-trash text-slate-500");
                    renderTestimonyVaultFeed();
                    updateDailyTestimonyBadge();
                };
            }
        }

        function updateDailyTestimonyBadge() {
            if (!indexedDbInstance) return;

            const todayStr = getTodayString();
            const transaction = indexedDbInstance.transaction(['testimonies'], 'readonly');
            const store = transaction.objectStore('testimonies');
            const request = store.getAll();

            request.onsuccess = (e) => {
                const records = e.target.result || [];
                const doneToday = records.some(rec => rec.date === todayStr);

                const prompt = document.getElementById('today-testimony-prompt');
                const navBadge = document.getElementById('nav-badge-testimony');

                if (doneToday) {
                    if (prompt) {
                        prompt.className = "bg-gradient-to-r from-emerald-950/20 to-slate-900/60 border border-emerald-500/25 p-4 rounded-xl flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 animate-fadeIn";
                        prompt.innerHTML = `
                            <div class="flex items-start gap-3">
                                <div class="w-10 h-10 rounded-xl bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 flex items-center justify-center flex-shrink-0">
                                    <i class="fa-solid fa-circle-check text-lg"></i>
                                </div>
                                <div>
                                    <h3 class="text-xs font-bold text-emerald-400 uppercase tracking-wider font-mono flex items-center gap-1.5">
                                        <span>Testimony Recorded Today</span>
                                        <span class="bg-emerald-500/10 text-emerald-400 text-[8px] font-black font-mono border border-emerald-500/20 px-1 rounded uppercase tracking-widest">Documented</span>
                                    </h3>
                                    <p class="text-[11px] text-slate-300 mt-1 leading-relaxed">
                                        You have successfully captured today's chapter. Continue holding integrity in your Devotion, Husbandry, and Business covenants. All glory to the King!
                                    </p>
                                </div>
                            </div>
                            <button onclick="switchView('testimony')" class="whitespace-nowrap w-full sm:w-auto bg-slate-900 border border-slate-800 text-slate-300 font-bold font-mono text-[10px] uppercase tracking-widest px-4 py-2.5 rounded-lg transition shadow-lg hover:bg-slate-800 flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-vault"></i> Open Vault
                            </button>
                        `;
                    }
                    if (navBadge) navBadge.classList.add('hidden');
                } else {
                    if (navBadge) {
                        navBadge.classList.remove('hidden');
                        navBadge.innerText = "1";
                    }
                }
            };
        }
    </script>
</body>
</html>
