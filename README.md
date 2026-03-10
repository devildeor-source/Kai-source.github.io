<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Nexus Interface</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        /* Base Glassmorphism */
        .glass {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        /* The Neon Shading / Glow effect */
        .neon-shaded {
            /* This mimics the hatched lines from your sketch with a glow */
            box-shadow: 
                0 0 10px rgba(129, 140, 248, 0.3), /* Inner soft glow */
                15px 0 35px -5px rgba(129, 140, 248, 0.6); /* The prominent right-side shading */
        }

        /* Basic reset and scroll behavior */
        html, body {
            height: 100%;
            margin: 0;
            overflow: hidden;
            background-color: #0b0e14;
        }

        /* Hide standard scrollbar but keep functionality */
        ::-webkit-scrollbar { width: 0px; background: transparent; }
    </style>
</head>
<body class="text-gray-200 font-sans flex items-center justify-center p-4">

    <div class="w-full max-w-[380px] h-[780px] bg-[#11141b] rounded-[40px] shadow-2xl border-4 border-gray-800 p-3 flex flex-col relative overflow-hidden">
        
        <div class="flex justify-between text-xs px-5 py-2 text-gray-400 font-mono">
            <span>07:39</span>
            <div class="flex gap-1.5 items-center">
                <i class="fa-solid fa-signal"></i>
                <i class="fa-solid fa-wifi"></i>
                <span>97%</span>
            </div>
        </div>

        <div class="h-10 w-full flex justify-center items-center mb-6">
            <div class="w-20 h-6 bg-black rounded-full border border-gray-900"></div> </div>

        <div class="flex-1 flex flex-col items-center justify-center px-4 relative">
            
            <div class="glass w-full max-w-[280px] p-8 rounded-3xl flex flex-col items-center gap-6 relative neon-shaded">
                
                <h1 class="text-6xl text-white font-serif tracking-tight" style="font-family: 'Brush Script MT', cursive; transform: rotate(-5deg);">
                    hello
                </h1>

                <div class="w-20 h-20 text-gray-300">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                        <circle cx="12" cy="12" r="10"></circle>
                        <line x1="8" y1="12" x2="16" y2="12"></line>
                    </svg>
                </div>
            </div>

        </div>

        <div class="h-28 w-full px-4 flex flex-col items-center justify-start gap-4">
            
            <button class="w-full max-w-[300px] h-14 glass rounded-full flex items-center justify-center px-6 gap-3 group hover:border-indigo-500 transition-all">
                <i class="fa-solid fa-search text-gray-400 group-hover:text-indigo-400"></i>
                <span class="text-gray-300 font-medium">Tap to Search</span>
            </button>
            
            <div class="flex justify-between w-full px-6 pt-2 text-gray-500 text-xl">
                <i class="fa-regular fa-check-circle hover:text-white cursor-pointer"></i>
                <i class="fa-solid fa-microphone hover:text-white cursor-pointer"></i>
                <i class="fa-solid fa-pencil hover:text-white cursor-pointer"></i>
                <i class="fa-solid fa-plus-circle hover:text-white cursor-pointer"></i>
            </div>
        </div>

    </div>
    </body>
</html>
