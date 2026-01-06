<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CapCut Pro Tamil Course - Level Up Your Skills</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;900&family=Rajdhani:wght@500;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'obsidian': '#0A0A0A',
                        'neon-blue': '#00F2FF',
                        'neon-purple': '#BC00FF',
                        'neon-green': '#39FF14',
                        'cyber-gray': '#1a1a1a',
                    },
                    fontFamily: {
                        'sans': ['Montserrat', 'sans-serif'],
                        'gaming': ['Rajdhani', 'sans-serif'],
                    },
                    boxShadow: {
                        'neon-blue': '0 0 10px #00F2FF, 0 0 20px #00F2FF',
                        'neon-purple': '0 0 10px #BC00FF, 0 0 20px #BC00FF',
                        'neon-green': '0 0 10px #39FF14, 0 0 20px #39FF14',
                        'crt': 'inset 0 0 100px rgba(0,0,0,0.9)',
                    },
                    animation: {
                        'pulse-fast': 'pulse 1.5s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'float': 'float 3s ease-in-out infinite',
                        'glitch': 'glitch 1s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-10px)' },
                        },
                        glitch: {
                            '2%, 64%': { transform: 'translate(2px,0) skew(0deg)' },
                            '4%, 60%': { transform: 'translate(-2px,0) skew(0deg)' },
                            '62%': { transform: 'translate(0,0) skew(5deg)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #050505;
            color: #fff;
            overflow-x: hidden;
        }
        .bg-grid {
            background-image: linear-gradient(rgba(0, 242, 255, 0.1) 1px, transparent 1px),
            linear-gradient(90deg, rgba(0, 242, 255, 0.1) 1px, transparent 1px);
            background-size: 40px 40px;
            background-position: center top;
        }
        .text-glow {
            text-shadow: 0 0 10px currentColor;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            height: 400px;
            margin: 0 auto;
        }
        ::-webkit-scrollbar { width: 10px; }
        ::-webkit-scrollbar-track { background: #0A0A0A; }
        ::-webkit-scrollbar-thumb { background: #BC00FF; border-radius: 5px; }
        ::-webkit-scrollbar-thumb:hover { background: #00F2FF; }
        .scanline {
            width: 100%;
            height: 100px;
            z-index: 10;
            background: linear-gradient(0deg, rgba(0,0,0,0) 0%, rgba(255, 255, 255, 0.02) 50%, rgba(0,0,0,0) 100%);
            opacity: 0.1;
            position: absolute;
            bottom: 100%;
            animation: scanline 10s linear infinite;
            pointer-events: none;
        }
        @keyframes scanline {
            0% { bottom: 100%; }
            100% { bottom: -100%; }
        }
        .ai-glow {
            box-shadow: 0 0 20px rgba(188, 0, 255, 0.4);
            border: 1px solid rgba(188, 0, 255, 0.6);
        }
    </style>
</head>
<body class="bg-obsidian font-sans antialiased selection:bg-neon-purple selection:text-white relative">

    <div class="fixed inset-0 pointer-events-none z-50 bg-[url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==')] opacity-[0.03]"></div>
    <div class="scanline fixed"></div>

    <!-- HEADER / NAV -->
    <nav class="fixed top-0 w-full z-40 bg-obsidian/90 backdrop-blur-md border-b border-neon-blue/20">
        <div class="max-w-7xl mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-gamepad text-neon-blue text-2xl animate-pulse"></i>
                <span class="font-gaming font-bold text-xl tracking-widest text-white">CAPCUT<span class="text-neon-blue">PRO</span></span>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="scrollToSection('ai-lab')" class="text-xs md:text-sm font-gaming text-neon-purple hover:text-white transition-colors">✨ AI LAB</button>
                <!-- NAVIGATION PAYMENT BUTTON -->
                <button onclick="redirectToPayment()" class="hidden md:block px-6 py-2 bg-transparent border border-neon-green text-neon-green font-gaming font-bold hover:bg-neon-green hover:text-black transition-all duration-300 shadow-neon-green/20 hover:shadow-neon-green rounded-sm">
                    JOIN NOW
                </button>
            </div>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section id="hero" class="relative min-h-screen flex items-center justify-center pt-20 overflow-hidden bg-grid">
        <div class="absolute inset-0 bg-gradient-to-b from-transparent via-obsidian/80 to-obsidian"></div>
        <div class="relative z-10 max-w-4xl mx-auto text-center px-4">
            <div class="inline-block px-4 py-1 mb-6 border border-neon-blue/50 rounded-full bg-neon-blue/10 backdrop-blur-sm">
                <span class="text-neon-blue font-gaming tracking-wider text-sm uppercase"><i class="fa-solid fa-bolt mr-2"></i>New Course Unlocked</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-gaming font-black text-white mb-6 leading-tight">
                MASTER CAPCUT LIKE A <span class="text-transparent bg-clip-text bg-gradient-to-r from-neon-blue to-neon-purple text-glow">PRO</span>
                <br>
                <span class="text-4xl md:text-6xl text-white">JUST ₹999!</span>
            </h1>

            <p class="text-lg md:text-2xl text-gray-300 mb-8 max-w-2xl mx-auto leading-relaxed">
                Zero Editing Experience? No Problem. <br>
                <span class="text-neon-blue font-bold">Tamil-la Full Step-by-Step</span> Recorded Course.
            </p>

            <div class="flex flex-col md:flex-row items-center justify-center gap-6">
                <!-- HERO PAYMENT BUTTON -->
                <button onclick="redirectToPayment()" class="group relative px-8 py-4 bg-neon-green text-black font-black text-xl tracking-wider rounded-sm shadow-neon-green hover:scale-105 transition-transform duration-200 overflow-hidden">
                    <span class="relative z-10 flex items-center gap-2">
                        <i class="fa-solid fa-fire text-red-600 animate-bounce"></i> 
                        BUY NOW – ₹999 ONLY
                    </span>
                    <div class="absolute inset-0 bg-white/20 translate-y-full group-hover:translate-y-0 transition-transform duration-300"></div>
                </button>
                <button onclick="scrollToSection('ai-lab')" class="px-8 py-4 border border-neon-purple text-neon-purple font-gaming font-bold tracking-widest hover:bg-neon-purple hover:text-white transition-all">
                    ✨ TRY AI TOOL
                </button>
            </div>
            <div class="mt-6 text-sm font-gaming tracking-widest text-red-400 animate-pulse">⏳ LIMITED TIME PRICE – 85% OFF</div>
        </div>
    </section>

    <!-- PAIN POINTS -->
    <section class="py-20 bg-cyber-gray border-t border-b border-neon-purple/20 relative">
        <div class="max-w-6xl mx-auto px-4">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="space-y-6">
                    <h2 class="text-3xl font-gaming font-bold text-red-500 mb-8 uppercase tracking-widest flex items-center gap-3">
                        <i class="fa-solid fa-triangle-exclamation"></i> The Boss Fight (Struggle)
                    </h2>
                    <div class="bg-obsidian border-l-4 border-red-500 p-6 rounded-r-lg">
                        <div class="flex items-start gap-4">
                            <i class="fa-solid fa-xmark text-red-500 text-2xl mt-1"></i>
                            <div>
                                <h3 class="text-xl font-bold text-white mb-2">"Editing romba kashtama iruka?"</h3>
                                <p class="text-gray-400">Tools puriyala? Timeline confuse aagudha? Don't worry.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute inset-0 bg-neon-purple/20 blur-3xl rounded-full"></div>
                    <div class="relative bg-obsidian border border-neon-green p-8 rounded-xl shadow-neon-green text-center transform rotate-1 hover:rotate-0 transition-transform duration-300">
                        <i class="fa-solid fa-shield-halved text-5xl text-neon-green mb-6"></i>
                        <h2 class="text-3xl font-gaming font-bold text-white mb-4">SKILL UPGRADE AVAILABLE</h2>
                        <p class="text-xl text-gray-300 mb-6">Stop struggling. <span class="text-neon-purple font-bold">Skill-ah upgrade pannunga.</span></p>
                        <!-- UPGRADE PAYMENT BUTTON -->
                        <div class="inline-block px-6 py-2 bg-neon-green/20 border border-neon-green rounded text-neon-green font-gaming font-bold cursor-pointer" onclick="redirectToPayment()">
                            LEVEL UP NOW
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- AI CREATOR LAB -->
    <section id="ai-lab" class="py-20 bg-grid relative overflow-hidden">
        <div class="absolute inset-0 bg-obsidian/90"></div>
        <div class="max-w-4xl mx-auto px-4 relative z-10">
            <div class="text-center mb-12">
                <span class="px-3 py-1 bg-neon-purple/20 border border-neon-purple text-neon-purple text-xs font-gaming tracking-[0.2em] rounded-full uppercase mb-4 inline-block">Unlocked: Creator Lab</span>
                <h2 class="text-4xl font-gaming font-black text-white text-glow">✨ AI VIRAL HOOK GENERATOR</h2>
                <p class="mt-4 text-gray-400">Unga video topic solunga, AI ungaluku viral scripts panni tharum!</p>
            </div>
            <div class="bg-cyber-gray p-8 rounded-2xl border border-neon-purple/30 ai-glow">
                <div class="space-y-4">
                    <label class="block text-sm font-gaming text-neon-purple tracking-widest uppercase mb-2">Enter Video Topic / Niche:</label>
                    <div class="flex flex-col md:flex-row gap-4">
                        <input id="ai-topic-input" type="text" placeholder="e.g., Street Food, Fitness Tips..." 
                               class="flex-1 bg-obsidian border border-gray-700 p-4 rounded text-white focus:outline-none focus:border-neon-purple transition-all">
                        <button id="generate-ai-btn" onclick="generateViralHooks()" class="bg-neon-purple text-white font-gaming font-bold px-8 py-4 hover:shadow-neon-purple transition-all flex items-center justify-center gap-2">
                            ✨ GENERATE HOOKS
                        </button>
                    </div>
                </div>
                <div id="ai-output" class="mt-10 hidden">
                    <div class="space-y-4" id="hook-container"></div>
                </div>
                <div id="ai-loading" class="mt-10 hidden text-center">
                    <div class="w-12 h-12 border-4 border-neon-purple border-t-transparent rounded-full animate-spin mx-auto"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- PRICING SECTION -->
    <section id="pricing" class="py-24 bg-grid relative flex items-center justify-center">
        <div class="absolute inset-0 bg-gradient-to-t from-neon-purple/10 via-transparent to-transparent"></div>
        <div class="max-w-md w-full mx-4 relative z-10">
            <div class="bg-obsidian border-2 border-yellow-500 rounded-xl p-1 shadow-[0_0_30px_rgba(234,179,8,0.3)] transform hover:scale-105 transition-transform duration-300">
                <div class="bg-cyber-gray rounded-lg p-8 text-center relative overflow-hidden">
                    <div class="absolute top-4 right-[-35px] rotate-45 bg-red-600 text-white px-10 py-1 font-bold text-sm shadow-md z-10">85% OFF</div>
                    <h3 class="text-2xl font-gaming font-bold text-yellow-500 mb-6 tracking-widest uppercase">Ultimate Loot Box</h3>
                    <div class="space-y-4 mb-8 text-left bg-black/30 p-4 rounded-lg">
                        <div class="flex justify-between items-center text-gray-400 text-sm"><span><i class="fa-solid fa-check text-neon-green mr-2"></i> CapCut Masterclass</span><span class="line-through">₹2,499</span></div>
                        <div class="flex justify-between items-center text-gray-400 text-sm"><span><i class="fa-solid fa-check text-neon-green mr-2"></i> Stock Footage Library</span><span class="line-through">₹999</span></div>
                        <div class="h-px bg-gray-700 my-2"></div>
                        <div class="flex justify-between items-center text-white font-bold"><span>Total Value</span><span class="line-through text-red-500">₹3,999</span></div>
                    </div>
                    <div class="text-5xl font-black text-white mb-8 tracking-tighter">₹999 <span class="text-xl text-gray-500 font-normal">ONLY</span></div>
                    <!-- PRICING CARD PAYMENT BUTTON -->
                    <button onclick="redirectToPayment()" class="w-full py-4 bg-neon-green text-black font-black text-xl uppercase tracking-widest rounded shadow-neon-green hover:bg-white hover:shadow-[0_0_20px_#fff] transition-all duration-300 animate-pulse-fast">
                        UNLOCK NOW 🚀
                    </button>
                    <p class="mt-4 text-xs text-red-400 font-mono">⏳ Offer ends soon!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- FINAL BOSS CTA -->
    <section class="py-24 bg-gradient-to-r from-neon-blue/20 to-neon-purple/20 relative text-center">
        <div class="max-w-4xl mx-auto px-4 relative z-10">
            <h2 class="text-3xl md:text-5xl font-gaming font-black text-white mb-6">🔥 Innum yosikiriya? Time is running out!</h2>
            <p class="text-xl text-gray-200 mb-10">Editing skill iruntha, income & growth automatic-aa varum.</p>
            <!-- FINAL CTA PAYMENT BUTTON -->
            <button onclick="redirectToPayment()" class="px-10 py-5 bg-neon-green text-black font-black text-2xl tracking-widest rounded shadow-[0_0_40px_rgba(57,255,20,0.6)] hover:scale-105 transition-transform duration-200">
                START LEARNING NOW – ₹999 💥
            </button>
        </div>
    </section>

    <footer class="bg-obsidian border-t border-gray-800 py-8 text-center text-gray-500 text-sm">
        &copy; 2024 CapCut Pro Tamil Course. All Rights Reserved.
    </footer>

    <script>
        const apiKey = ""; 
        const paymentUrl = "https://imjo.in/fXfWd8";

        // REDIRECT FUNCTION - Optimized for external gateways
        function redirectToPayment() {
            // Using window.top or window.open ensures it bypasses potential iframe blocks
            window.open(paymentUrl, '_blank');
        }

        function scrollToSection(id) {
            const element = document.getElementById(id);
            if (element) {
                element.scrollIntoView({ behavior: 'smooth' });
            }
        }

        // --- AI VIRAL HOOK GENERATOR ---
        async function generateViralHooks() {
            const topic = document.getElementById('ai-topic-input').value;
            const btn = document.getElementById('generate-ai-btn');
            const loading = document.getElementById('ai-loading');
            const output = document.getElementById('ai-output');
            const container = document.getElementById('hook-container');

            if (!topic) { alert("Topic enter pannunga!"); return; }

            btn.disabled = true;
            loading.classList.remove('hidden');
            output.classList.add('hidden');
            container.innerHTML = '';

            const systemPrompt = `You are a viral social media content expert specializing in Tamil and Tanglish content. Generate 3 viral hooks for the topic. Format: JSON array of objects [{"hook": "string", "type": "string"}]`;
            const userPrompt = `Generate viral hooks for the topic: ${topic}`;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: userPrompt }] }],
                        systemInstruction: { parts: [{ text: systemPrompt }] },
                        generationConfig: { responseMimeType: "application/json" }
                    })
                });

                const data = await response.json();
                const hooks = JSON.parse(data.candidates[0].content.parts[0].text);
                
                loading.classList.add('hidden');
                output.classList.remove('hidden');
                btn.disabled = false;

                hooks.forEach((item) => {
                    const div = document.createElement('div');
                    div.className = "p-4 bg-obsidian border-l-4 border-neon-purple rounded";
                    div.innerHTML = `<span class="text-[10px] font-gaming text-neon-purple uppercase">${item.type}</span><p class="text-white text-lg font-bold">"${item.hook}"</p>`;
                    container.appendChild(div);
                });
            } catch (error) {
                loading.classList.add('hidden');
                btn.disabled = false;
                alert("AI error. Check connection.");
            }
        }
    </script>
</body>
</html>
