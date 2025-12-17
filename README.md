<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#4f46e5">
    <title>Password Gen. Pro</title>
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Noto+Naskh+Arabic:wght@400;500;700&family=Noto+Sans+Devanagari:wght@400;500;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
    <style>
        :root {
            /* Default (Light) */
            --primary: #4f46e5;
            --primary-gradient: linear-gradient(135deg, #4f46e5 0%, #6366f1 100%);
            --bg-body: #eff6ff;
            --surface: #ffffff;
            --surface-secondary: #f8fafc;
            --text-main: #1e293b;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --danger: #ef4444;
            --success: #10b981;
            --warning: #f59e0b;
            --info: #3b82f6;
            --header-bg: #4f46e5; 
            --header-text: #ffffff; 
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
            --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.08), 0 4px 6px -2px rgba(0, 0, 0, 0.04);
            --radius-xl: 24px;
            --radius-lg: 16px;
            --font-main: 'Outfit', sans-serif;
            --hidden-vault-bg: #312e81; /* Deep Indigo for Hidden Vault Mode */
        }

        /* Dark Mode / Default Dark */
        body.theme-dark {
            --bg-body: #0f172a;
            --surface: #1e293b;
            --surface-secondary: #334155;
            --text-main: #f1f5f9;
            --text-muted: #94a3b8;
            --border: #334155;
            --header-bg: #1e293b;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.5);
            --hidden-vault-bg: #050505;
        }

        /* Blue Neon Theme */
        body.theme-neon {
            --primary: #06b6d4;
            --primary-gradient: linear-gradient(135deg, #06b6d4 0%, #3b82f6 100%);
            --bg-body: #080c14;
            --surface: #111827;
            --surface-secondary: #1f2937;
            --text-main: #e2e8f0;
            --text-muted: #64748b;
            --border: #1e293b;
            --header-bg: #111827;
            --header-text: #06b6d4;
            --shadow: 0 0 15px rgba(6, 182, 212, 0.15);
            --hidden-vault-bg: #080c14;
        }

        /* Gradient Purple Theme */
        body.theme-purple {
            --primary: #a855f7;
            --primary-gradient: linear-gradient(135deg, #d946ef 0%, #8b5cf6 100%);
            --bg-body: #2e1065;
            --surface: #4c1d95;
            --surface-secondary: #5b21b6;
            --text-main: #f3e8ff;
            --text-muted: #d8b4fe;
            --border: #6d28d9;
            --header-bg: #4c1d95;
            --header-text: #fff;
            --hidden-vault-bg: #1e0b4b;
        }

        /* Cyber Green (Hacker) */
        body.theme-green {
            --primary: #22c55e;
            --primary-gradient: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
            --bg-body: #000000;
            --surface: #0a0a0a;
            --surface-secondary: #171717;
            --text-main: #4ade80;
            --text-muted: #15803d;
            --border: #22c55e;
            --header-bg: #000000;
            --header-text: #22c55e;
            --font-main: 'JetBrains Mono', monospace;
            --radius-xl: 0px;
            --radius-lg: 4px;
            --hidden-vault-bg: #000000;
        }

        /* AMOLED Black */
        body.theme-amoled {
            --primary: #ffffff;
            --primary-gradient: linear-gradient(135deg, #ffffff 0%, #94a3b8 100%);
            --bg-body: #000000;
            --surface: #000000;
            --surface-secondary: #111111;
            --text-main: #ffffff;
            --text-muted: #666666;
            --border: #333333;
            --header-bg: #000000;
            --header-text: #ffffff;
            --hidden-vault-bg: #000000;
        }

        /* Hidden Vault Mode Styling */
        body.mode-hidden {
            --header-bg: var(--hidden-vault-bg) !important;
            --bg-body: var(--hidden-vault-bg) !important;
            --surface: rgba(255, 255, 255, 0.05);
            --surface-secondary: rgba(255, 255, 255, 0.03);
            --text-main: #ffffff;
            --text-muted: #94a3b8;
            --border: rgba(255, 255, 255, 0.1);
        }
        body.mode-hidden .saved-card {
            border-left: 4px solid var(--danger);
            background: rgba(20, 20, 20, 0.6);
        }
        body.mode-hidden header {
            border-bottom: 2px solid var(--danger);
        }
        body.mode-hidden .saved-title {
            color: #f87171;
        }

        /* Privacy Mode (Anti-Screenshot Blur) */
        body.privacy-active.blurred {
            filter: blur(15px);
            pointer-events: none;
            user-select: none;
        }
        body.privacy-active {
            -webkit-user-select: none;
            user-select: none;
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        
        body {
            margin: 0;
            font-family: var(--font-main);
            background-color: var(--bg-body);
            color: var(--text-main);
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            transition: background-color 0.3s, color 0.3s, border-color 0.3s;
        }

        /* RTL & Language Font Support */
        html[dir="rtl"] { direction: rtl; text-align: right; }
        html[dir="rtl"] body { font-family: 'Noto Naskh Arabic', var(--font-main); }
        body.lang-hi { font-family: 'Noto Sans Devanagari', var(--font-main); }

        /* --- Header --- */
        header {
            height: 70px;
            padding: 0 1.5rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-shrink: 0;
            z-index: 10;
            background-color: var(--header-bg);
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            padding-top: env(safe-area-inset-top);
            border-bottom: 1px solid var(--border);
            transition: background-color 0.3s;
        }

        header h1 { 
            font-size: 1.4rem; 
            margin: 0; 
            font-weight: 800; 
            color: var(--header-text); 
            letter-spacing: -0.5px;
        }
        
        .header-actions { display:flex; gap: 8px; }

        .header-btn { 
            background: rgba(255, 255, 255, 0.15); 
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px; 
            width: 40px; height: 40px;
            font-size: 1.1rem; 
            color: var(--header-text); 
            cursor: pointer; 
            display: flex; align-items: center; justify-content: center;
            transition: all 0.2s ease;
        }
        .header-btn:active { transform: scale(0.95); }
        .header-btn.panic { background: #ef4444; border-color: #f87171; }

        /* --- Main Content --- */
        main {
            flex: 1;
            overflow-y: auto;
            overflow-x: hidden;
            padding: 1.5rem 1.5rem 110px 1.5rem;
            scroll-behavior: smooth;
        }

        .screen {
            display: none;
            animation: slideUp 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .screen.active { display: block; }

        @keyframes slideUp { 
            from { opacity: 0; transform: translateY(15px); } 
            to { opacity: 1; transform: translateY(0); } 
        }

        /* --- Components --- */
        .card {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
        }

        .section-header {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--text-muted);
            margin: 1.5rem 0 0.8rem 0.5rem;
            font-weight: 700;
            display: flex; justify-content: space-between; align-items: center;
        }

        /* Generator Tabs */
        .gen-tabs {
            display: flex;
            background: var(--surface-secondary);
            padding: 4px;
            border-radius: 16px;
            margin-bottom: 1rem;
            border: 1px solid var(--border);
        }
        .gen-tab {
            flex: 1;
            padding: 10px;
            border: none;
            background: none;
            border-radius: 12px;
            font-weight: 600;
            color: var(--text-muted);
            cursor: pointer;
            transition: all 0.2s;
        }
        .gen-tab.active {
            background: var(--surface);
            color: var(--primary);
            box-shadow: var(--shadow);
        }

        /* Display Hero */
        .hero-display {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem 1rem;
            text-align: center;
            margin-bottom: 1.5rem;
            box-shadow: var(--shadow-lg);
            border: 1px solid var(--border);
            position: relative;
            overflow: hidden;
        }
        .hero-display::before {
            content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; background: var(--primary-gradient);
        }

        .password-text {
            font-family: 'JetBrains Mono', 'Courier New', monospace;
            font-size: 1.8rem;
            font-weight: 700;
            word-break: break-all;
            line-height: 1.2;
            color: var(--text-main);
            min-height: 2.4rem;
            margin-bottom: 1rem;
        }
        
        .sub-text {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 1.5rem;
            min-height: 1.2rem;
            font-family: monospace;
        }
        
        /* Strength Meter */
        .strength-container {
            background: var(--surface-secondary);
            border-radius: 12px;
            padding: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .strength-info { flex: 1; text-align: start; }
        
        .strength-bars-track {
            flex: 1.5; height: 6px; background: rgba(0,0,0,0.05); border-radius: 4px; overflow: hidden; display: flex;
        }
        body.theme-green .strength-bars-track, body.theme-neon .strength-bars-track { background: rgba(255,255,255,0.1); }
        .s-bar { flex: 1; margin-right: 2px; opacity: 0.2; transition: all 0.3s; background: currentColor; }
        .level-0 { color: var(--text-muted); }
        .level-1 { color: var(--danger); }
        .level-2 { color: var(--warning); }
        .level-3 { color: var(--success); }
        .level-4 { color: #00b894; }
        
        .level-1 .s-bar:nth-child(1) { opacity: 1; }
        .level-2 .s-bar:nth-child(1), .level-2 .s-bar:nth-child(2) { opacity: 1; }
        .level-3 .s-bar:nth-child(1), .level-3 .s-bar:nth-child(2), .level-3 .s-bar:nth-child(3) { opacity: 1; }
        .level-4 .s-bar { opacity: 1; }

        /* Actions */
        .actions-grid { 
            display: grid; grid-template-columns: 1fr 1fr 1fr 1fr; gap: 0.8rem; margin-top: 1.5rem; 
        }
        .action-btn {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            background: var(--surface); border: 1px solid var(--border);
            padding: 0.6rem; border-radius: var(--radius-lg);
            color: var(--text-muted); cursor: pointer; transition: all 0.2s;
        }
        .action-btn i { font-size: 1.2rem; margin-bottom: 0.3rem; color: var(--text-main); }
        .action-btn:hover i { color: var(--primary); }
        .action-btn span { font-size: 0.7rem; }
        
        .gen-btn-group { display: flex; gap: 10px; margin-bottom: 2rem; }
        .btn-generate {
            flex: 3; background: var(--primary-gradient); color: white; border: none; padding: 1.2rem; border-radius: var(--radius-xl); font-size: 1.1rem; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 10px; box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            transition: transform 0.1s;
        }
        .btn-wizard {
            flex: 1; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-xl); color: var(--primary); font-size: 1.2rem; cursor: pointer; display: flex; align-items: center; justify-content: center;
        }
        .btn-generate:active, .btn-wizard:active { transform: scale(0.97); }

        /* Controls */
        .control-group {
            display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; border-bottom: 1px solid var(--border);
        }
        .control-group:last-child { border-bottom: none; }
        
        .slider-wrapper { padding: 1rem 0; }
        .slider-header { display: flex; justify-content: space-between; margin-bottom: 1rem; align-items: center; }
        .slider-val-badge { 
            background: var(--primary); color: var(--bg-body); padding: 0.2rem 0.8rem; border-radius: 20px; font-weight: 700; font-size: 0.9rem; 
            border: 1px solid var(--border);
        }
        input[type="range"] {
            width: 100%; height: 6px; background: var(--surface-secondary); border-radius: 4px; outline: none; -webkit-appearance: none; border: 1px solid var(--border);
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none; width: 22px; height: 22px; border-radius: 50%; background: var(--primary); cursor: pointer; border: 2px solid var(--surface); box-shadow: 0 2px 6px rgba(0,0,0,0.3);
        }

        .toggle-switch { position: relative; width: 50px; height: 30px; }
        .toggle-switch input { opacity: 0; width: 0; height: 0; }
        .toggle-slider {
            position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: var(--surface-secondary); transition: .3s; border-radius: 34px; border: 1px solid var(--border);
        }
        .toggle-slider:before {
            position: absolute; content: ""; height: 22px; width: 22px; left: 3px; bottom: 3px; background-color: var(--text-main); transition: .3s; border-radius: 50%; box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        html[dir="rtl"] .toggle-slider:before { left: auto; right: 3px; }
        input:checked + .toggle-slider { background: var(--primary); border-color: var(--primary); }
        input:checked + .toggle-slider:before { transform: translateX(20px); background-color: white; }
        html[dir="rtl"] input:checked + .toggle-slider:before { transform: translateX(-20px); }

        /* Saved Vault */
        .saved-card {
            background: var(--surface); border-radius: var(--radius-lg); padding: 1rem; margin-bottom: 1rem; border: 1px solid var(--border); display: flex; flex-direction: column; gap: 0.8rem; position: relative; overflow: hidden;
        }
        .saved-card.favorite { border: 1px solid var(--warning); box-shadow: 0 4px 12px rgba(245, 158, 11, 0.1); }
        .saved-card.duplicate { border: 2px solid var(--danger); }
        
        .duplicate-badge { background: var(--danger); color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.7rem; font-weight: 800; margin-left: auto; display: none; }
        .saved-card.duplicate .duplicate-badge { display: inline-block; }

        .saved-card::before {
            content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 4px; background: var(--primary);
        }
        html[dir="rtl"] .saved-card::before { left: auto; right: 0; }
        
        .saved-header { display: flex; justify-content: space-between; align-items: center; }
        .saved-title { font-weight: 700; font-size: 0.95rem; color: var(--primary); display: flex; align-items: center; gap: 6px; width: 100%; }
        
        .saved-pass-content { 
            font-family: monospace; font-size: 1.1rem; font-weight: 600; color: var(--text-main); word-break: break-all; background: var(--surface-secondary); padding: 0.8rem; border-radius: 8px; letter-spacing: 1px;
        }
        .saved-footer { display: flex; justify-content: space-between; align-items: center; }
        .saved-meta { font-size: 0.7rem; color: var(--text-muted); display:flex; gap:10px; align-items:center; }
        .saved-actions { display: flex; gap: 8px; }
        
        .icon-sm-btn {
            width: 34px; height: 34px; border-radius: 10px; border: none; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 0.9rem; transition: background 0.2s;
        }
        .btn-copy { background: rgba(16, 185, 129, 0.1); color: var(--success); }
        .btn-del { background: rgba(239, 68, 68, 0.1); color: var(--danger); }
        .btn-share { background: rgba(59, 130, 246, 0.1); color: var(--info); }
        .btn-star { background: var(--surface-secondary); color: var(--text-muted); }
        .btn-star.active { color: var(--warning); background: rgba(245, 158, 11, 0.1); }
        .btn-restore { background: rgba(245, 158, 11, 0.1); color: var(--warning); }
        .btn-edit { background: rgba(59, 130, 246, 0.1); color: var(--info); }
        .btn-vis { background: var(--surface-secondary); color: var(--text-muted); border: 1px solid var(--border); }
        .btn-hide { background: rgba(99, 102, 241, 0.1); color: var(--primary); }

        /* Lock Screen */
        .lock-overlay {
            position: fixed; top: 0; left: 0; right: 0; bottom: 0;
            background: var(--bg-body); z-index: 200;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            padding: 2rem; text-align: center;
        }
        .lock-back-btn {
            position: absolute; top: 20px; left: 20px; width: 44px; height: 44px;
            background: var(--surface-secondary); border-radius: 12px;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.2rem; color: var(--text-main); cursor: pointer; border: 1px solid var(--border);
        }
        .lock-tabs { display:flex; gap:20px; margin-bottom:2rem; }
        .lock-tab { color: var(--text-muted); font-weight:600; cursor:pointer; padding-bottom:5px; border-bottom:2px solid transparent; }
        .lock-tab.active { color: var(--primary); border-color: var(--primary); }

        .pin-dots { display: flex; gap: 15px; margin: 2rem 0; justify-content: center; }
        .pin-dot { width: 14px; height: 14px; border-radius: 50%; background: var(--border); transition: 0.2s; }
        .pin-dot.filled { background: var(--primary); transform: scale(1.2); }
        
        .pin-pad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; width: 100%; max-width: 280px; }
        .pin-btn { 
            width: 60px; height: 60px; border-radius: 50%; background: var(--surface); border: 1px solid var(--border);
            font-size: 1.5rem; font-weight: 600; display: flex; align-items: center; justify-content: center; margin: 0 auto;
            color: var(--text-main); cursor: pointer; box-shadow: var(--shadow);
        }
        .pin-btn:active { background: var(--surface-secondary); }

        /* Tips & Notes */
        .tip-card { 
            background: var(--surface); padding: 1rem; border-radius: 12px; margin-bottom: 1rem; border: 1px solid var(--border); 
        }
        .tip-title { font-weight: 700; color: var(--primary); margin-bottom: 0.5rem; display: flex; align-items: center; gap: 8px; }
        .tip-content { font-size: 0.9rem; color: var(--text-muted); line-height: 1.5; }
        
        .note-card {
            background: var(--surface); border-radius: var(--radius-lg); padding: 1rem; margin-bottom: 1rem; border: 1px solid var(--border);
            border-left: 4px solid var(--border);
        }
        .note-card.note-red { border-left-color: var(--danger); }
        .note-card.note-yellow { border-left-color: var(--warning); }
        .note-card.note-blue { border-left-color: var(--info); }

        .note-header { font-weight:700; color:var(--text-main); margin-bottom:0.5rem; display:flex; justify-content:space-between; }
        .note-content { font-family: monospace; background: var(--surface-secondary); padding: 0.8rem; border-radius: 8px; font-size: 0.9rem; white-space: pre-wrap; color: var(--text-muted); word-break: break-all; }
        .note-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 10px; }
        
        .color-radios { display: flex; gap: 15px; margin-bottom: 1rem; justify-content: center; }
        .color-radio { width: 30px; height: 30px; border-radius: 50%; cursor: pointer; border: 2px solid transparent; transition: transform 0.2s; }
        .color-radio.selected { transform: scale(1.2); border-color: var(--text-main); }
        .bg-red { background: var(--danger); }
        .bg-yellow { background: var(--warning); }
        .bg-blue { background: var(--info); }

        /* Form Inputs */
        .input-styled {
            width: 100%; padding: 1rem; border: 1px solid var(--border); border-radius: 12px; background: var(--surface-secondary); color: var(--text-main); margin-bottom: 1rem; font-family: inherit; font-size: 16px;
        }
        .input-styled:focus { border-color: var(--primary); outline: none; }
        select.input-styled { appearance: none; }

        /* Navigation */
        .nav-container { position: fixed; bottom: 20px; left: 0; right: 0; display: flex; justify-content: center; z-index: 100; padding-bottom: env(safe-area-inset-bottom); }
        .floating-nav {
            background: rgba(255, 255, 255, 0.9); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.5); padding: 6px; border-radius: 30px; display: flex; box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        body.theme-dark .floating-nav, body.theme-neon .floating-nav, body.theme-purple .floating-nav, body.theme-green .floating-nav, body.theme-amoled .floating-nav { 
            background: rgba(20, 20, 20, 0.85); border: 1px solid rgba(255,255,255,0.1); 
        }

        .nav-pill {
            padding: 0.8rem 1.2rem; border-radius: 24px; border: none; background: none; color: var(--text-muted); font-weight: 600; font-size: 0.9rem; cursor: pointer; display: flex; align-items: center; gap: 8px; transition: all 0.3s;
        }
        .nav-pill.active { background: var(--primary); color: white; box-shadow: 0 4px 12px rgba(0,0,0,0.2); }
        .nav-pill span { display: none; }
        .nav-pill.active span { display: block; }

        /* Modals & Toasts */
        .toast {
            position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%) translateY(20px); background: var(--text-main); color: var(--surface); padding: 0.8rem 1.5rem; border-radius: 30px; font-size: 0.9rem; font-weight: 500; opacity: 0; transition: all 0.3s; pointer-events: none; z-index: 300; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: flex; align-items: center; gap: 8px; width: max-content;
        }
        .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
        
        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 250; backdrop-filter: blur(4px); display: none; align-items: center; justify-content: center;
        }
        .modal-overlay.active { display: flex; animation: fadeIn 0.2s; }
        .modal-box {
            background: var(--surface); width: 85%; max-width: 320px; padding: 2rem; border-radius: 24px; text-align: center; box-shadow: var(--shadow-lg); transform: scale(0.9); transition: transform 0.2s;
        }
        .modal-overlay.active .modal-box { transform: scale(1); }
        .modal-icon { width: 60px; height: 60px; border-radius: 50%; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; font-size: 1.5rem; }
        .modal-btns { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 1.5rem; }
        .btn-modal { padding: 0.8rem; border-radius: 12px; border: none; font-weight: 600; cursor: pointer; }
        .btn-modal-full { grid-column: 1 / -1; margin-top: 5px; }
        
        .empty-state { text-align: center; color: var(--text-muted); margin-top: 4rem; display: none; }
        .history-item {
            display: flex; justify-content: space-between; align-items: center; padding: 10px; border-bottom: 1px solid var(--border);
        }
        .history-text { font-family: monospace; font-size: 1rem; }
        
        .pro-badge { background: linear-gradient(45deg, #f59e0b, #fcd34d); color: #000; font-size: 0.6rem; padding: 2px 6px; border-radius: 6px; font-weight: 800; margin-left: 5px; vertical-align: middle; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    </style>
</head>
<body class="theme-light">

    <header>
        <h1 id="header-title" data-i18n="appName">Password Gen.</h1>
        <div class="header-actions">
            <button class="header-btn" id="settings-btn" title="Settings">
                <i class="fa-solid fa-bars"></i>
            </button>
        </div>
    </header>

    <main>
        <!-- Generator Screen -->
        <div id="screen-generator" class="screen active">
            
            <div class="gen-tabs">
                <button class="gen-tab active" id="tab-pass" data-i18n="tabPass">Password</button>
                <button class="gen-tab" id="tab-identity" data-i18n="tabUsername">Username</button>
            </div>
            
            <input type="text" id="save-title" class="input-styled" data-i18n="genPlaceholder" placeholder="App Name (e.g. Facebook)" style="margin-bottom: 1rem; text-align: center; border-radius: 16px;">

            <div class="hero-display">
                <div class="password-wrapper">
                    <div id="password-output" class="password-text">...</div>
                    <div id="identity-sub" class="sub-text" style="display:none;"></div>
                </div>
                
                <div class="strength-container" id="strength-container">
                    <div class="strength-info">
                        <span class="strength-title" data-i18n="strength">Strength</span>
                        <span class="strength-val" id="strength-text" data-i18n="strWeak">Weak</span>
                    </div>
                    <div class="strength-bars-track level-0" id="strength-meter-color">
                        <div class="s-bar"></div><div class="s-bar"></div><div class="s-bar"></div><div class="s-bar"></div>
                    </div>
                </div>

                <div class="actions-grid">
                    <button class="action-btn" id="action-copy">
                        <i class="fa-regular fa-copy"></i><span data-i18n="btnCopy">Copy</span>
                    </button>
                    <button class="action-btn" id="action-save-direct">
                        <i class="fa-regular fa-bookmark"></i><span data-i18n="btnSave">Save</span>
                    </button>
                    <button class="action-btn" id="action-share">
                        <i class="fa-solid fa-share-nodes"></i><span data-i18n="btnShare">Share</span>
                    </button>
                    <button class="action-btn" id="action-hide">
                        <i class="fa-regular fa-eye-slash" id="vis-icon-gen"></i><span id="vis-text-gen" data-i18n="btnHide">Hide</span>
                    </button>
                </div>
            </div>
            
            <div class="gen-btn-group">
                <button class="btn-generate" id="generate-btn">
                    <i class="fa-solid fa-wand-magic-sparkles"></i> <span data-i18n="btnGen">Generate</span>
                </button>
                <button class="btn-wizard" id="wizard-btn" title="Smart Wizard">
                    <i class="fa-solid fa-magic"></i>
                </button>
            </div>

            <!-- Password Options -->
            <div id="options-password">
                <div class="section-header" data-i18n="config">Configuration</div>
                <div class="card">
                    <div class="slider-wrapper">
                        <div class="slider-header">
                            <span class="control-label" data-i18n="length">Length</span>
                            <span class="slider-val-badge" id="length-val">12</span>
                        </div>
                        <input type="range" id="length-slider" min="4" max="50" value="12">
                    </div>
                </div>

                <div class="section-header" data-i18n="charTypes">Character Types</div>
                <div class="card">
                    <div class="control-group">
                        <span class="control-label" data-i18n="optUpper">Uppercase (A-Z)</span>
                        <label class="toggle-switch"><input type="checkbox" id="opt-upper" checked><span class="toggle-slider"></span></label>
                    </div>
                    <div class="control-group">
                        <span class="control-label" data-i18n="optLower">Lowercase (a-z)</span>
                        <label class="toggle-switch"><input type="checkbox" id="opt-lower" checked><span class="toggle-slider"></span></label>
                    </div>
                    <div class="control-group">
                        <span class="control-label" data-i18n="optNum">Numbers (0-9)</span>
                        <label class="toggle-switch"><input type="checkbox" id="opt-number" checked><span class="toggle-slider"></span></label>
                    </div>
                    <div class="control-group">
                        <span class="control-label" data-i18n="optSym">Symbols (!@#)</span>
                        <label class="toggle-switch"><input type="checkbox" id="opt-symbol" checked><span class="toggle-slider"></span></label>
                    </div>
                </div>
            </div>
            
            <div class="section-header" data-i18n="history">History</div>
            <div class="card" id="history-list" style="padding: 0.5rem 1rem;">
                <div style="text-align:center; padding: 1rem; color:var(--text-muted); font-size:0.9rem;" data-i18n="noHistory">No history yet</div>
            </div>
        </div>

        <!-- Saved Passwords Screen -->
        <div id="screen-saved" class="screen">
            <!-- Lock Overlay -->
            <div id="vault-lock" class="lock-overlay" style="display:none;">
                <button class="lock-back-btn" id="lock-back">
                    <i class="fa-solid fa-arrow-left"></i>
                </button>
                <div class="lock-tabs">
                    <div class="lock-tab active" id="tab-pin">PIN</div>
                </div>
                <h2 data-i18n="vaultLocked">Vault Locked</h2>
                <p id="lock-msg" style="color:var(--text-muted); margin-bottom: 2rem;">Authenticate to access</p>

                <div id="view-pin">
                    <div class="pin-dots">
                        <div class="pin-dot"></div><div class="pin-dot"></div><div class="pin-dot"></div><div class="pin-dot"></div>
                    </div>
                    <div class="pin-pad" id="pin-pad">
                        <div class="pin-btn">1</div><div class="pin-btn">2</div><div class="pin-btn">3</div>
                        <div class="pin-btn">4</div><div class="pin-btn">5</div><div class="pin-btn">6</div>
                        <div class="pin-btn">7</div><div class="pin-btn">8</div><div class="pin-btn">9</div>
                        <div class="pin-btn" style="opacity:0"></div><div class="pin-btn">0</div><div class="pin-btn" id="pin-del"><i class="fa-solid fa-delete-left"></i></div>
                    </div>
                </div>
            </div>

            <div class="section-header">
                <span data-i18n="yourVault" id="vault-title">Your Vault</span>
                <div style="display:flex; gap:15px;">
                     <i class="fa-solid fa-user-secret" id="btn-toggle-hidden" style="cursor:pointer; color:var(--text-muted);"></i>
                     <i class="fa-solid fa-filter" id="filter-fav" style="cursor:pointer; color:var(--text-muted);"></i>
                </div>
            </div>
            <div id="saved-list"></div>
            <div id="empty-state" class="empty-state">
                <div style="width: 80px; height: 80px; background: var(--surface); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 1.5rem; box-shadow: var(--shadow);">
                    <i class="fa-solid fa-folder-open" style="font-size: 2rem; opacity: 0.5;"></i>
                </div>
                <h3 style="margin: 0; color: var(--text-main);" data-i18n="noPasswords">No passwords yet</h3>
            </div>
        </div>

        <!-- Recycle Bin Screen -->
        <div id="screen-recycle" class="screen">
            <div class="section-header" style="display:flex; justify-content:space-between; align-items:center;">
                <span data-i18n="recycleBin">Recycle Bin</span>
                <button id="btn-empty-bin" style="border:none; background:none; color:var(--danger); font-weight:600; font-size:0.8rem;" data-i18n="emptyAll">Empty All</button>
            </div>
            <div id="recycle-list"></div>
            <div id="recycle-empty" class="empty-state">
                <p data-i18n="binEmpty">Recycle Bin is empty</p>
            </div>
        </div>
        
        <!-- Secure Notes Screen -->
        <div id="screen-notes" class="screen">
            <div class="section-header" style="display:flex; justify-content:space-between; align-items:center;">
                <span data-i18n="secureNotes">Secure Notes</span>
                <button id="btn-add-note" style="border:none; background:var(--primary); color:white; padding:5px 12px; border-radius:8px; font-weight:600;"><i class="fa-solid fa-plus"></i></button>
            </div>
            
            <div id="notes-list"></div>
            <div id="notes-empty" class="empty-state">
                <p data-i18n="noNotes">No secure notes yet.</p>
            </div>

            <!-- Add Note Form -->
            <div id="note-form" style="display:none; margin-top:1rem;">
                 <input type="text" id="note-title" class="input-styled" data-i18n="noteTitlePlace" placeholder="Title (e.g. Bank PIN)">
                 <div class="color-radios">
                     <div class="color-radio bg-red" data-color="red" title="Urgent"></div>
                     <div class="color-radio bg-yellow" data-color="yellow" title="Reminder"></div>
                     <div class="color-radio bg-blue selected" data-color="blue" title="Info"></div>
                 </div>
                 <textarea id="note-content" class="input-styled" rows="4" data-i18n="noteContentPlace" placeholder="Secret Content..."></textarea>
                 <div style="display:flex; gap:10px;">
                     <button class="btn-generate" id="save-note-btn" style="flex:1; margin-bottom:0;" data-i18n="btnSave">Save</button>
                     <button class="btn-generate" id="cancel-note-btn" style="flex:1; background:var(--surface-secondary); color:var(--text-main); margin-bottom:0;" data-i18n="btnCancel">Cancel</button>
                 </div>
            </div>
        </div>

        <!-- Tips Screen -->
        <div id="screen-tips" class="screen">
            <div class="section-header">Security Academy <span class="pro-badge">PRO</span></div>
            <div id="tips-list"></div>
        </div>

        <!-- Settings Screen -->
        <div id="screen-settings" class="screen">
            <div class="section-header" data-i18n="general">General</div>
            <div class="card">
                <div class="control-group">
                    <span class="control-label" data-i18n="language">Language</span>
                    <select id="lang-select" class="input-styled" style="width: 120px; padding: 0.5rem; margin:0;">
                        <option value="en">English</option>
                        <option value="ur">اردو</option>
                        <option value="hi">हिंदी</option>
                        <option value="ar">العربية</option>
                    </select>
                </div>
                <div class="control-group">
                    <span class="control-label"><span data-i18n="proTheme">Pro Theme</span> <span class="pro-badge">PRO</span></span>
                    <select id="theme-select" class="input-styled" style="width: 140px; padding: 0.5rem; margin:0;">
                        <option value="light" data-i18n="lightTheme">Light (Default)</option>
                        <option value="dark" data-i18n="darkTheme">Dark Mode</option>
                        <option value="neon" data-i18n="neonTheme">Blue Neon</option>
                        <option value="purple" data-i18n="purpleTheme">Gradient Purple</option>
                        <option value="green" data-i18n="greenTheme">Cyber Green</option>
                        <option value="amoled" data-i18n="amoledTheme">AMOLED Black</option>
                    </select>
                </div>
                <div class="control-group">
                    <span class="control-label"><span data-i18n="haptic">Haptic Feedback</span> <span class="pro-badge">PRO</span></span>
                    <label class="toggle-switch"><input type="checkbox" id="setting-haptic"><span class="toggle-slider"></span></label>
                </div>
            </div>

            <div class="section-header" data-i18n="security">Security</div>
            <div class="card">
                <div class="control-group">
                    <span class="control-label" data-i18n="autoLock">Timer Auto Lock</span>
                    <select id="autolock-select" class="input-styled" style="width: 120px; padding: 0.5rem; margin:0;">
                         <option value="0" data-i18n="never">Never</option>
                         <option value="10" data-i18n="sec10">10 Sec</option>
                         <option value="30" data-i18n="sec30">30 Sec</option>
                         <option value="60" data-i18n="min1">1 Min</option>
                    </select>
                </div>
                <div class="control-group">
                    <span class="control-label" data-i18n="recycleExpiry">Recycle Bin Auto-Delete</span>
                    <select id="expiry-select" class="input-styled" style="width: 120px; padding: 0.5rem; margin:0;">
                        <option value="0" data-i18n="never">Never</option>
                        <option value="30" data-i18n="days30">30 Days</option>
                        <option value="60" data-i18n="days60">60 Days</option>
                        <option value="90" data-i18n="days90">90 Days</option>
                    </select>
                </div>
                <div class="control-group">
                    <span class="control-label" data-i18n="vaultLock">Vault Lock (PIN)</span>
                    <label class="toggle-switch"><input type="checkbox" id="setting-pin-lock"><span class="toggle-slider"></span></label>
                </div>
                 <div class="control-group" id="btn-change-pin" style="cursor:pointer; display:none;">
                    <span class="control-label" data-i18n="changePin">Change PIN</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                <div class="control-group" id="btn-setup-hidden-pin" style="cursor:pointer;">
                    <span class="control-label" data-i18n="setupHiddenPin">Hidden Vault PIN</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                <div class="control-group" id="btn-fake-pin" style="cursor:pointer;">
                    <span class="control-label" data-i18n="fakePin">Set Fake PIN</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                <div class="control-group">
                    <span class="control-label" data-i18n="antiScreen">Anti-Screenshot Mode</span>
                    <label class="toggle-switch"><input type="checkbox" id="setting-privacy"><span class="toggle-slider"></span></label>
                </div>
                 <div class="control-group" id="btn-set-key" style="cursor:pointer;">
                    <span class="control-label" data-i18n="masterKey">Master Encryption Key</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                 <div class="control-group" id="btn-backup" style="cursor:pointer;">
                    <span class="control-label" data-i18n="backup">Backup (Encrypted File)</span>
                    <i class="fa-solid fa-download" style="color:var(--primary)"></i>
                </div>
            </div>

             <div class="section-header" data-i18n="extras">Extras</div>
            <div class="card">
                <div class="control-group" id="btn-open-notes" style="cursor:pointer;">
                    <span class="control-label" data-i18n="secureNotes">Secure Notes</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                <div class="control-group" id="btn-open-tips" style="cursor:pointer;">
                    <span class="control-label" data-i18n="securityTips">Security Tips</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
                <div class="control-group" id="btn-open-recycle" style="cursor:pointer;">
                    <span class="control-label" data-i18n="recycleBin">Recycle Bin</span>
                    <i class="fa-solid fa-chevron-right" style="color:var(--text-muted)"></i>
                </div>
            </div>

            <div class="section-header" data-i18n="support">Support</div>
            <div class="card">
                <textarea class="input-styled" id="contact-msg" data-i18n="msgPlaceholder" placeholder="Write your message..." rows="3" style="resize: none;"></textarea>
                <button class="btn-generate" id="contact-send" style="margin-top: 0; padding: 0.8rem; font-size: 1rem; width: 100%;" data-i18n="btnSend">Send Message</button>
            </div>
            
            <div style="text-align: center; margin-top: 2rem; color: var(--text-muted); font-size: 0.8rem; margin-bottom: 2rem;">
                <p style="font-weight: 600;" data-i18n="appVersion">Password Gen Pro 1.0</p>
            </div>
        </div>
    </main>

    <!-- Floating Nav -->
    <div class="nav-container">
        <div class="floating-nav">
            <button class="nav-pill active" data-target="generator">
                <i class="fa-solid fa-shield-halved"></i><span data-i18n="navGen">Generator</span>
            </button>
            <button class="nav-pill" data-target="saved">
                <i class="fa-solid fa-wallet"></i><span data-i18n="navVault">Vault</span>
            </button>
        </div>
    </div>

    <div id="toast" class="toast"><i class="fa-solid fa-circle-check" style="color: var(--success)"></i> <span id="toast-msg">Copied!</span></div>

    <!-- Delete Confirmation Modal -->
    <div id="confirm-modal" class="modal-overlay">
        <div class="modal-box">
            <div class="modal-icon"><i class="fa-solid fa-trash-can"></i></div>
            <h3 class="modal-title" data-i18n="deleteTitle">Delete?</h3>
            <p class="modal-desc" id="confirm-desc" data-i18n="deleteDesc">Move to Recycle Bin?</p>
            <div class="modal-btns">
                <button class="btn-modal" style="background:var(--surface-secondary); color:var(--text-main);" id="modal-cancel" data-i18n="btnCancel">Cancel</button>
                <button class="btn-modal" style="background:var(--danger); color:white;" id="modal-delete" data-i18n="btnDelete">Delete</button>
            </div>
        </div>
    </div>

    <!-- Wizard Modal -->
    <div id="wizard-modal" class="modal-overlay">
        <div class="modal-box">
            <div class="modal-icon" style="background:var(--surface-secondary); color:var(--primary);"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
            <h3 class="modal-title" data-i18n="wizardTitle">Smart Wizard</h3>
            <p class="modal-desc" data-i18n="wizardDesc">What is this password for?</p>
            
            <button class="btn-modal btn-modal-full" id="wiz-basic" style="background:var(--surface-secondary); border:1px solid var(--border); color:var(--text-main);">
                <i class="fa-brands fa-instagram"></i> <span data-i18n="wizBasic">Social Media (Basic)</span>
            </button>
            <button class="btn-modal btn-modal-full" id="wiz-strong" style="background:var(--surface-secondary); border:1px solid var(--border); color:var(--primary);">
                <i class="fa-solid fa-building-columns"></i> <span data-i18n="wizStrong">Banking (Strong)</span>
            </button>
            <button class="btn-modal btn-modal-full" id="wiz-ultra" style="background:var(--surface-secondary); border:1px solid var(--border); color:var(--danger);">
                <i class="fa-solid fa-shield-cat"></i> <span data-i18n="wizUltra">Ultimate (Fort Knox)</span>
            </button>
            
            <button class="btn-modal" style="margin-top:1rem; width:100%; color:var(--text-muted);" id="wiz-cancel" data-i18n="btnCancel">Cancel</button>
        </div>
    </div>

    <!-- Setup/Verify PIN Modal -->
    <div id="pin-modal" class="modal-overlay">
        <div class="modal-box">
            <div class="modal-icon" style="background:var(--surface-secondary); color:var(--success);"><i class="fa-solid fa-lock"></i></div>
            <h3 class="modal-title" id="pin-modal-title" data-i18n="setupPin">Setup PIN</h3>
            <p class="modal-desc" id="pin-modal-desc" data-i18n="pinDesc">Create 4-digit PIN</p>
            <input type="tel" id="pin-input-field" class="input-styled" maxlength="4" style="text-align:center; letter-spacing:8px; font-size:1.5rem;" data-i18n="pinPlaceholder" placeholder="••••">
            <div class="modal-btns">
                <button class="btn-modal" style="background:var(--surface-secondary);" id="pin-modal-cancel" data-i18n="btnCancel">Cancel</button>
                <button class="btn-modal" style="background:var(--primary); color:white;" id="pin-modal-confirm" data-i18n="btnSave">Confirm</button>
            </div>
        </div>
    </div>
    
    <!-- Encryption Key Modal -->
    <div id="key-modal" class="modal-overlay">
        <div class="modal-box">
            <div class="modal-icon" style="background:var(--surface-secondary); color:var(--primary);"><i class="fa-solid fa-key"></i></div>
            <h3 class="modal-title" data-i18n="masterKey">Master Key</h3>
            <p class="modal-desc" data-i18n="masterKeyDesc">Set a custom key for secure operations.</p>
            <input type="text" id="key-input" class="input-styled" data-i18n="masterKeyPlaceholder" placeholder="Enter Custom Key">
            <div class="modal-btns">
                <button class="btn-modal" style="background:var(--surface-secondary);" id="key-cancel" data-i18n="btnCancel">Cancel</button>
                <button class="btn-modal" style="background:var(--primary); color:white;" id="key-save" data-i18n="btnSave">Save</button>
            </div>
        </div>
    </div>

    <script>
        // --- Translations ---
        const translations = {
            en: {
                appName: "Password Gen.", tabPass: "Password", tabUsername: "Username", strength: "Strength",
                strWeak: "Weak", strGood: "Good", strStrong: "Strong", btnCopy: "Copy", btnSave: "Save",
                btnShare: "Share", btnGen: "Generate", config: "Configuration", length: "Length",
                charTypes: "Character Types", optUpper: "Uppercase (A-Z)", optLower: "Lowercase (a-z)",
                optNum: "Numbers (0-9)", optSym: "Symbols (!@#)", history: "History", noHistory: "No history yet",
                yourVault: "Your Vault", noPasswords: "No saved items",
                general: "General", language: "Language", 
                security: "Security", vaultLock: "Vault Lock (PIN)", recycleBin: "Recycle Bin", support: "Support",
                navGen: "Generator", navVault: "Vault", btnCancel: "Cancel",
                deleteTitle: "Delete?", deleteDesc: "Move to Recycle Bin?", btnDelete: "Delete",
                setupPin: "Setup PIN", pinDesc: "Create 4-digit PIN", vaultLocked: "Vault Locked", enterPin: "Enter PIN",
                emptyAll: "Empty All", binEmpty: "Bin is empty", btnHide: "Hide", btnShow: "Show", 
                changePin: "Change PIN", verifyPin: "Verify PIN", enterCurrentPin: "Enter current PIN", enterNewPin: "Enter new PIN",
                secureNotes: "Secure Notes", noNotes: "No secure notes yet.", btnSend: "Send Message",
                securityTips: "Security Tips", extras: "Extras", masterKey: "Master Encryption Key",
                btnEdit: "Edit", btnRestore: "Restore", noteTitle: "Title", noteContent: "Secret Content",
                confirmPermDelete: "Permanently Delete?", confirmExit: "Confirm",
                recycleExpiry: "Recycle Bin Auto-Delete", never: "Never", days30: "30 Days", days60: "60 Days", days90: "90 Days",
                proTheme: "Pro Theme", haptic: "Haptic Feedback", antiScreen: "Anti-Screenshot Mode",
                lightTheme: "Light (Default)", darkTheme: "Dark Mode", neonTheme: "Blue Neon", purpleTheme: "Gradient Purple",
                greenTheme: "Cyber Green", amoledTheme: "AMOLED Black",
                genPlaceholder: "App Name (e.g. Facebook)", msgPlaceholder: "Write your message...",
                masterKeyDesc: "Set a custom key for secure operations.", masterKeyPlaceholder: "Enter Custom Key",
                noteTitlePlace: "Title (e.g. Bank PIN)", noteContentPlace: "Secret Content...", pinPlaceholder: "••••",
                appVersion: "Password Gen Pro 1.0",
                wizardTitle: "Smart Wizard", wizardDesc: "What is this password for?", wizBasic: "Social Media (Basic)",
                wizStrong: "Banking (Strong)", wizUltra: "Ultimate (Fort Knox)",
                autoLock: "Timer Auto Lock", sec10: "10 Seconds", sec30: "30 Seconds", min1: "1 Minute",
                duplicateError: "Duplicate! Already in Vault.", duplicateFound: "Duplicate",
                fakePin: "Set Fake PIN", setFakePin: "Set Fake PIN", backup: "Backup (Encrypted File)", exportBackup: "Export",
                hackerAlert: "Warning: Unauthorized access attempts detected!",
                hiddenVault: "Hidden Vault", setupHiddenPin: "Hidden Vault PIN", moveToHidden: "Hide", unhide: "Unhide",
                hiddenDesc: "For Banking & Crypto", enterHiddenPin: "Enter Hidden PIN"
            },
            ur: {
                appName: "پاس ورڈ جنریٹر", tabPass: "پاس ورڈ", tabUsername: "یوزر نام", strength: "طاقت",
                strWeak: "کمزور", strGood: "اچھا", strStrong: "مضبوط", btnCopy: "کاپی", btnSave: "محفوظ",
                btnShare: "شیئر", btnGen: "تخلیق کریں", config: "ترتیبات", length: "لمبائی",
                charTypes: "حروف کی اقسام", optUpper: "بڑے حروف (A-Z)", optLower: "چھوٹے حروف (a-z)",
                optNum: "نمبر (0-9)", optSym: "علامات (!@#)", history: "ہسٹری", noHistory: "کوئی ریکارڈ نہیں",
                yourVault: "آپ کا والٹ", noPasswords: "کوئی پاس ورڈ نہیں",
                general: "عام", language: "زبان", 
                security: "سیکیورٹی", vaultLock: "والٹ لاک (PIN)", recycleBin: "ری سائیکل بن", support: "سپورٹ",
                navGen: "جنریٹر", navVault: "والٹ", btnCancel: "منسوخ",
                deleteTitle: "حذف کریں؟", deleteDesc: "ری سائیکل بن میں منتقل؟", btnDelete: "حذف",
                setupPin: "پن سیٹ کریں", pinDesc: "4 ہندسوں کا پن بنائیں", vaultLocked: "والٹ مقفل ہے", enterPin: "پن درج کریں",
                emptyAll: "خالی کریں", binEmpty: "بن خالی ہے", btnHide: "چھپائیں", btnShow: "دکھائیں", 
                changePin: "پن تبدیل کریں", verifyPin: "تصدیق کریں", enterCurrentPin: "موجودہ پن درج کریں", enterNewPin: "نیا پن درج کریں",
                secureNotes: "محفوظ نوٹس", noNotes: "کوئی نوٹس نہیں", btnSend: "پیغام بھیجیں",
                securityTips: "سیکیورٹی ٹپس", extras: "اضافی", masterKey: "ماسٹر انکرپشن کی",
                btnEdit: "ترمیم", btnRestore: "بحال کریں", noteTitle: "عنوان", noteContent: "خفیہ مواد",
                confirmPermDelete: "مستقل طور پر حذف؟", confirmExit: "تصدیق",
                recycleExpiry: "ری سائیکل بن آٹو ڈیلیٹ", never: "کبھی نہیں", days30: "30 دن", days60: "60 دن", days90: "90 دن",
                proTheme: "پرو تھیم", haptic: "ہیپٹک فیڈ بیک", antiScreen: "اینٹی اسکرین شاٹ موڈ",
                lightTheme: "لائٹ (ڈیفالٹ)", darkTheme: "ڈارک موڈ", neonTheme: "نیلا نیین", purpleTheme: "گریڈینٹ پرپل",
                greenTheme: "سائبر گرین", amoledTheme: "AMOLED سیاہ",
                genPlaceholder: "ایپ کا نام (جیسے فیس بک)", msgPlaceholder: "اپنا پیغام لکھیں...",
                masterKeyDesc: "محفوظ آپریشنز کے لیے کسٹم کی سیٹ کریں", masterKeyPlaceholder: "کسٹم کی درج کریں",
                noteTitlePlace: "عنوان (جیسے بینک پن)", noteContentPlace: "خفیہ مواد...", pinPlaceholder: "••••",
                appVersion: "پاس ورڈ جنریٹر پرو 1.0",
                wizardTitle: "اسمارٹ وزرڈ", wizardDesc: "پاس ورڈ کس لیے ہے؟", wizBasic: "سوشل میڈیا",
                wizStrong: "بینکنگ (مضبوط)", wizUltra: "انتہائی محفوظ",
                autoLock: "آٹو لاک ٹائمر", sec10: "10 سیکنڈ", sec30: "30 سیکنڈ", min1: "1 منٹ",
                duplicateError: "ڈپلیکیٹ! والٹ میں موجود ہے۔", duplicateFound: "ڈپلیکیٹ",
                fakePin: "جعلی پن سیٹ کریں", setFakePin: "جعلی پن", backup: "بیک اپ (انکرپٹڈ)", exportBackup: "ایکسپورٹ",
                hackerAlert: "انتباہ: غلط پن کی کوششیں ہوئیں!",
                hiddenVault: "خفیہ والٹ", setupHiddenPin: "خفیہ پن سیٹ کریں", moveToHidden: "چھپائیں", unhide: "ظاہر کریں",
                hiddenDesc: "بینکنگ اور کریپٹو کے لیے", enterHiddenPin: "خفیہ پن درج کریں"
            },
            hi: {
                appName: "पासवर्ड जेनरेटर", tabPass: "पासवर्ड", tabUsername: "उपयोगकर्ता नाम", strength: "शक्ति",
                strWeak: "कमजोर", strGood: "अच्छा", strStrong: "मजबूत", btnCopy: "कॉपी", btnSave: "सहेजें",
                btnShare: "साझा", btnGen: "बनाएं", config: "विन्यास", length: "लंबाई",
                charTypes: "अक्षर प्रकार", optUpper: "बड़े अक्षर (A-Z)", optLower: "छोटे अक्षर (a-z)",
                optNum: "अंक (0-9)", optSym: "प्रतीक (!@#)", history: "इतिहास", noHistory: "कोई इतिहास नहीं",
                yourVault: "आपकी तिजोरी", noPasswords: "कोई पासवर्ड नहीं",
                general: "सामान्य", language: "भाषा", 
                security: "सुरक्षा", vaultLock: "वॉल्ट लॉक (PIN)", recycleBin: "रीसायकल बिन", support: "सहयोग",
                navGen: "जेनरेटर", navVault: "वॉल्ट", btnCancel: "रद्द करें",
                deleteTitle: "हटाएं?", deleteDesc: "रीसायकल बिन में भेजें?", btnDelete: "हटाएं",
                setupPin: "पिन सेट करें", pinDesc: "4 अंकों का पिन बनाएं", vaultLocked: "वॉल्ट लॉक है", enterPin: "पिन दर्ज करें",
                emptyAll: "खाली करें", binEmpty: "बिन खाली है", btnHide: "छिपाएं", btnShow: "दिखाएं", 
                changePin: "पिन बदलें", verifyPin: "पिन सत्यापित करें", enterCurrentPin: "वर्तमान पिन दर्ज करें", enterNewPin: "नया पिन दर्ज करें",
                secureNotes: "सुरक्षित नोट्स", noNotes: "कोई नोट्स नहीं", btnSend: "संदेश भेजें",
                securityTips: "सुरक्षा युक्तियाँ", extras: "अतिरिक्त", masterKey: "मास्टर एन्क्रिप्शन कुंजी",
                btnEdit: "संपादित करें", btnRestore: "पुनर्स्थापित", noteTitle: "शीर्षक", noteContent: "गुप्त सामग्री",
                confirmPermDelete: "स्थायी रूप से हटाएं?", confirmExit: "पुष्टि करें",
                recycleExpiry: "रीसायकल बिन ऑटो-हटाना", never: "कभी नहीं", days30: "30 दिन", days60: "60 दिन", days90: "90 दिन",
                proTheme: "प्रो थीम", haptic: "हैप्टिक फीडबैक", antiScreen: "एंटी-स्क्रीनशॉट मोड",
                lightTheme: "लाइट (डिफ़ॉल्ट)", darkTheme: "डार्क मोड", neonTheme: "नीला नियॉन", purpleTheme: "ग्रेडिएंट पर्पल",
                greenTheme: "साइबर ग्रीन", amoledTheme: "AMOLED काला",
                genPlaceholder: "ऐप का नाम (जैसे फेसबुक)", msgPlaceholder: "अपना संदेश लिखें...",
                masterKeyDesc: "सुरक्षित कार्यों के लिए कस्टम कुंजी सेट करें", masterKeyPlaceholder: "कस्टम कुंजी दर्ज करें",
                noteTitlePlace: "शीर्षक (जैसे बैंक पिन)", noteContentPlace: "गुप्त सामग्री...", pinPlaceholder: "••••",
                appVersion: "पासवर्ड जेनरेटर प्रो 1.0",
                wizardTitle: "स्मार्ट विजार्ड", wizardDesc: "पासवर्ड किस लिए है?", wizBasic: "सोशल मीडिया",
                wizStrong: "बैंकिंग (मजबूत)", wizUltra: "अल्ट्रा सिक्योर",
                autoLock: "ऑटो लॉक टाइमर", sec10: "10 सेकंड", sec30: "30 सेकंड", min1: "1 मिनट",
                duplicateError: "डुप्लीकेट! वॉल्ट में मौजूद है।", duplicateFound: "डुप्लीकेट",
                fakePin: "फर्जी पिन सेट करें", setFakePin: "फर्जी पिन", backup: "बैकअप (एन्क्रिप्टेड)", exportBackup: "निर्यात",
                hackerAlert: "चेतावनी: अनधिकृत पहुंच के प्रयास!",
                hiddenVault: "गुप्त वॉल्ट", setupHiddenPin: "गुप्त वॉल्ट पिन", moveToHidden: "छिपाएं", unhide: "दिखाएं",
                hiddenDesc: "बैंकिंग और क्रिप्टो के लिए", enterHiddenPin: "गुप्त पिन दर्ज करें"
            },
            ar: {
                appName: "مولد كلمة المرور", tabPass: "كلمة المرور", tabUsername: "اسم المستخدم", strength: "القوة",
                strWeak: "ضعيف", strGood: "جيد", strStrong: "قوي", btnCopy: "نسخ", btnSave: "حفظ",
                btnShare: "مشاركة", btnGen: "توليد", config: "الإعدادات", length: "الطول",
                charTypes: "أنواع الأحرف", optUpper: "أحرف كبيرة", optLower: "أحرف صغيرة",
                optNum: "أرقام", optSym: "أرقام", history: "السجل", noHistory: "لا يوجد سجل",
                yourVault: "المحفظة", noPasswords: "لا كلمات مرور",
                general: "عام", language: "اللغة", 
                security: "الأمان", vaultLock: "قفل المحفظة", recycleBin: "سلة المحذوفات", support: "الدعم",
                navGen: "توليد", navVault: "المحفظة", btnCancel: "إلغاء",
                deleteTitle: "حذف؟", deleteDesc: "نقل إلى سلة المحذوفات؟", btnDelete: "حذف",
                setupPin: "تتعيين رمز", pinDesc: "أنشئ رمزًا من 4 أرقام", vaultLocked: "المحفظة مقفلة", enterPin: "أدخل الرمز",
                emptyAll: "إفراغ الكل", binEmpty: "السلة فارغة", btnHide: "إخفاء", btnShow: "عرض", 
                changePin: "تغيير الرمز", verifyPin: "التحقق", enterCurrentPin: "أدخل الرمز الحالي", enterNewPin: "أدخل الرمز الجديد",
                secureNotes: "ملاحظات آمنة", noNotes: "لا ملاحظات", btnSend: "إرسال رسالة",
                securityTips: "نصائح الأمان", extras: "إضافات", masterKey: "مفتاح التشفير الرئيسي",
                btnEdit: "تعديل", btnRestore: "استعادة", noteTitle: "العنوان", noteContent: "محتوى سري",
                confirmPermDelete: "حذف نهائيًا؟", confirmExit: "تأكيد",
                recycleExpiry: "حذف تلقائي للمحذوفات", never: "أبداً", days30: "30 يوم", days60: "60 يوم", days90: "90 يوم",
                proTheme: "سمة احترافية", haptic: "اهتزاز عند اللمس", antiScreen: "منع لقطة الشاشة",
                lightTheme: "فاتح (افتراضي)", darkTheme: "داكن", neonTheme: "نيون أزرق", purpleTheme: "تدرج أرجواني",
                greenTheme: "أخضر سيبراني", amoledTheme: "أسود AMOLED",
                genPlaceholder: "اسم التطبيق (مثل فيسبوك)", msgPlaceholder: "اكتب رسالتك...",
                masterKeyDesc: "تعيين مفتاح مخصص للعمليات الآمنة", masterKeyPlaceholder: "أدخل مفتاح مخصص",
                noteTitlePlace: "العنوان (مثل رقم البنك)", noteContentPlace: "محتوى سري...", pinPlaceholder: "••••",
                appVersion: "مولد كلمة المرور برو 1.0",
                wizardTitle: "المعالج الذكي", wizardDesc: "ما هو الغرض؟", wizBasic: "وسائل التواصل",
                wizStrong: "مصرفية (قوي)", wizUltra: "أمان فائق",
                autoLock: "قفل تلقائي", sec10: "10 ثوان", sec30: "30 ثانية", min1: "1 دقيقة",
                duplicateError: "تكرار! موجود في المحفظة.", duplicateFound: "مكرر",
                fakePin: "تعيين رمز وهمي", setFakePin: "رمز وهمي", backup: "نسخة احتياطية", exportBackup: "تصدير",
                hackerAlert: "تحذير: محاولات وصول غير مصرح بها!",
                hiddenVault: "المحفظة المخفية", setupHiddenPin: "رمز المحفظة المخفية", moveToHidden: "إخفاء", unhide: "إظهار",
                hiddenDesc: "للحسابات المصرفية والعملات المشفرة", enterHiddenPin: "أدخل الرمز السري"
            }
        };

        const tipsContent = [
            { title: "Strong Password Basics", text: "Use at least 12 chars, mix upper/lower cases, numbers & symbols. Avoid 'password123'." },
            { title: "How Hackers Guess", text: "They use 'Brute Force' to try millions of combos or 'Dictionary Attacks' using common words." },
            { title: "Avoid Personal Info", text: "Never use your name, birthday, or pet's name. These are easy to find on social media." },
            { title: "Use Passphrases", text: "String random words together like 'Horse-Battery-Staple-Correct' for high security." },
            { title: "2-Factor Auth (2FA)", text: "Always enable 2FA. Even if your password is stolen, they can't login without your phone." },
            { title: "Unique Passwords", text: "Never reuse passwords. If one site is breached, all your accounts are at risk." },
            { title: "Phishing Awareness", text: "Check URLs carefully. Hackers create fake login pages that look real." },
            { title: "Update Regularly", text: "Change critical passwords every 3-6 months, especially for banking." },
            { title: "Public Wi-Fi", text: "Avoid logging into sensitive accounts on public Wi-Fi without a VPN." },
            { title: "Password Managers", text: "You are using one right now! Let apps remember complex passwords for you." }
        ];

        // --- State ---
        const state = {
            mode: 'password', output: '', subOutput: '', isGenVisible: true,
            options: { upper: true, lower: true, number: true, symbol: true, length: 12 },
            passwords: JSON.parse(localStorage.getItem('pg_saved') || '[]'),
            deleted: JSON.parse(localStorage.getItem('pg_deleted') || '[]'),
            history: JSON.parse(localStorage.getItem('pg_history') || '[]'),
            notes: JSON.parse(localStorage.getItem('pg_notes') || '[]'),
            settings: JSON.parse(localStorage.getItem('pg_settings') || '{"theme":"light", "autoCopy": false, "lang": "en", "pin": null, "hiddenPin": null, "fakePin": null, "pinEnabled": false, "haptic": true, "expiryDays": 0, "privacy": false, "masterKey": "", "autoLock": 0}'),
            tempPin: '', vaultUnlocked: false, fakeMode: false, viewingHidden: false,
            actionId: null, actionType: null, pinCallback: null,
            filterFav: false, editingNoteId: null, selectedColor: 'blue'
        };

        // --- DOM Elements ---
        const $ = (id) => document.getElementById(id);
        const els = {
            screens: document.querySelectorAll('.screen'),
            navPills: document.querySelectorAll('.nav-pill'),
            output: $('password-output'), subOutput: $('identity-sub'),
            lengthSlider: $('length-slider'), lengthVal: $('length-val'),
            langSelect: $('lang-select'), themeSelect: $('theme-select'),
            pinPad: $('pin-pad'), pinModal: $('pin-modal'),
            savedList: $('saved-list')
        };
        
        // Auto Lock Timer
        let idleTimer;
        function resetIdleTimer() {
            clearTimeout(idleTimer);
            const setting = parseInt(state.settings.autoLock) || 0;
            if(setting > 0 && (state.vaultUnlocked || state.viewingHidden)) {
                idleTimer = setTimeout(() => {
                    lockVault();
                }, setting * 1000);
            }
        }
        function lockVault() {
             state.vaultUnlocked = false; 
             state.viewingHidden = false;
             state.fakeMode = false;
             exitHiddenMode();
             
             if(state.settings.pinEnabled && document.getElementById('screen-saved').classList.contains('active')) {
                 $('vault-lock').style.display = 'flex';
                 $('view-pin').style.display = 'block';
                 state.tempPin = ''; updatePinDots();
                 // Reset title
                 const t = translations[state.settings.lang] || translations['en'];
                 $('vault-title').textContent = t.yourVault;
             }
        }

        // --- Init ---
        function init() {
            setLanguage(state.settings.lang);
            applyTheme(state.settings.theme);
            
            $('setting-haptic').checked = state.settings.haptic !== false;
            $('setting-pin-lock').checked = state.settings.pinEnabled;
            $('setting-privacy').checked = state.settings.privacy || false;
            $('expiry-select').value = state.settings.expiryDays || 0;
            $('autolock-select').value = state.settings.autoLock || 0;

            // Auto-Clean Recycle Bin
            const expireDays = parseInt(state.settings.expiryDays);
            if (expireDays > 0) {
                const now = Date.now();
                const initialLen = state.deleted.length;
                state.deleted = state.deleted.filter(item => {
                    const deletedAt = item.deletedAt || 0;
                    if(deletedAt === 0) return true;
                    const diffTime = Math.abs(now - deletedAt);
                    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24)); 
                    return diffDays <= expireDays;
                });
                if(state.deleted.length !== initialLen) saveData();
            }

            setupNav();
            setupGenerator();
            setupSaved();
            setupSettings();
            setupNotes();
            loadTips();
            
            generate();
            updateHistoryUI();
            
            // Privacy (Anti-Screenshot) Listener
            document.addEventListener('visibilitychange', () => {
                if(state.settings.privacy) {
                    if (document.visibilityState === 'hidden') document.body.classList.add('blurred');
                    else document.body.classList.remove('blurred');
                }
            });
            if(state.settings.privacy) document.body.classList.add('privacy-active');
            
            // Auto Lock Listeners
            document.onmousemove = resetIdleTimer;
            document.onkeypress = resetIdleTimer;
            document.ontouchstart = resetIdleTimer;
            document.onclick = resetIdleTimer;
        }

        // --- Localization & Theme ---
        function setLanguage(lang) {
            state.settings.lang = lang;
            els.langSelect.value = lang;
            const isRtl = ['ur', 'ar'].includes(lang);
            document.documentElement.dir = isRtl ? 'rtl' : 'ltr';
            document.documentElement.lang = lang;
            const t = translations[lang] || translations['en'];
            
            document.querySelectorAll('[data-i18n]').forEach(el => {
                if(t[el.dataset.i18n]) {
                    if(el.tagName === 'INPUT' || el.tagName === 'TEXTAREA') {
                        el.placeholder = t[el.dataset.i18n];
                    } else if (el.tagName === 'OPTION') {
                        el.textContent = t[el.dataset.i18n];
                    } else {
                        el.textContent = t[el.dataset.i18n];
                    }
                }
            });
            
            updateVisBtn();
            saveSettings();
        }

        function applyTheme(theme) {
            state.settings.theme = theme;
            $('theme-select').value = theme;
            document.body.className = `theme-${theme}`;
            if(state.settings.privacy) document.body.classList.add('privacy-active');
            saveSettings();
        }

        // --- Generator ---
        function setupGenerator() {
            $('tab-pass').addEventListener('click', () => setMode('password'));
            $('tab-identity').addEventListener('click', () => setMode('username'));
            
            els.lengthSlider.addEventListener('input', (e) => {
                state.options.length = e.target.value;
                els.lengthVal.textContent = state.options.length;
                generate();
            });
            ['upper','lower','number','symbol'].forEach(k => {
                $(`opt-${k}`).addEventListener('change', (e) => {
                    state.options[k] = e.target.checked;
                    if(!Object.values(state.options).some(v => v===true) && typeof state.options[k] === 'boolean') {
                         e.target.checked = true; state.options[k] = true;
                    }
                    generate();
                });
            });

            $('generate-btn').addEventListener('click', () => { generate(); vibrate(); });
            $('wizard-btn').addEventListener('click', () => $('wizard-modal').classList.add('active'));
            $('wiz-cancel').addEventListener('click', () => $('wizard-modal').classList.remove('active'));
            
            // Wizard Steps
            $('wiz-basic').addEventListener('click', () => { updateWizard(8, true, true, true, false); });
            $('wiz-strong').addEventListener('click', () => { updateWizard(14, true, true, true, true); });
            $('wiz-ultra').addEventListener('click', () => { updateWizard(24, true, true, true, true); });

            // Long Press Copy
            let pressTimer;
            $('action-copy').addEventListener('mousedown', () => { pressTimer = setTimeout(() => { copyText(state.output); if(navigator.vibrate) navigator.vibrate(50); }, 600); });
            $('action-copy').addEventListener('touchstart', () => { pressTimer = setTimeout(() => { copyText(state.output); if(navigator.vibrate) navigator.vibrate(50); }, 600); });
            $('action-copy').addEventListener('mouseup', () => clearTimeout(pressTimer));
            $('action-copy').addEventListener('touchend', () => clearTimeout(pressTimer));
            $('action-copy').addEventListener('click', () => copyText(state.output));
            
            $('action-share').addEventListener('click', () => shareItem(state.output, state.mode === 'username' ? "Username" : "Password"));
            
            // Direct Save with Duplicate Check
            $('action-save-direct').addEventListener('click', () => {
                const isDup = state.passwords.some(p => p.password === state.output && p.type === state.mode);
                const t = translations[state.settings.lang] || translations['en'];
                if(isDup) { showToast(t.duplicateError); vibrate(); return; }
                
                const userTitle = $('save-title').value.trim();
                const typeStr = state.mode === 'username' ? "Username" : "Password";
                const date = new Date();
                const timeStr = date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
                const finalTitle = userTitle || `${typeStr} - ${timeStr}`;

                const item = { 
                    id: Date.now(), 
                    password: state.output, 
                    identity: state.subOutput, 
                    title: finalTitle, 
                    type: state.mode, 
                    date: date.toLocaleDateString(), 
                    created: Date.now(), 
                    favorite: false,
                    isHidden: false
                };
                state.passwords.unshift(item);
                saveData(); 
                renderSaved();
                $('save-title').value = ''; 
                showToast("Saved to Vault!");
                vibrate();
            });

            $('action-hide').addEventListener('click', () => { state.isGenVisible = !state.isGenVisible; updateGenOutput(); updateVisBtn(); });
        }
        
        function updateWizard(len, u, l, n, s) {
            state.options.length = len;
            state.options.upper = u; state.options.lower = l; state.options.number = n; state.options.symbol = s;
            els.lengthSlider.value = len; els.lengthVal.textContent = len;
            $('opt-upper').checked = u; $('opt-lower').checked = l; $('opt-number').checked = n; $('opt-symbol').checked = s;
            generate();
            $('wizard-modal').classList.remove('active');
            vibrate();
        }

        function updateVisBtn() {
            const t = translations[state.settings.lang] || translations['en'];
            $('vis-icon-gen').className = state.isGenVisible ? 'fa-regular fa-eye-slash' : 'fa-regular fa-eye';
            $('vis-text-gen').textContent = state.isGenVisible ? t.btnHide : t.btnShow;
        }

        function setMode(m) {
            state.mode = m;
            $('tab-pass').className = m === 'password' ? 'gen-tab active' : 'gen-tab';
            $('tab-identity').className = m === 'username' ? 'gen-tab active' : 'gen-tab';
            $('options-password').style.display = m === 'password' ? 'block' : 'none';
            $('strength-container').style.visibility = m === 'password' ? 'visible' : 'hidden';
            els.subOutput.style.display = m === 'username' ? 'block' : 'none';
            generate();
        }

        function generate() {
            let limit = 0;
            let generated = '';
            let generatedSub = '';
            let isUnique = false;

            while (!isUnique && limit < 10) {
                limit++;
                if(state.mode === 'password') {
                    const chars = { upper: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ', lower: 'abcdefghijklmnopqrstuvwxyz', number: '0123456789', symbol: '!@#$%^&*()_+' };
                    let set = '';
                    if(state.options.upper) set += chars.upper;
                    if(state.options.lower) set += chars.lower;
                    if(state.options.number) set += chars.number;
                    if(state.options.symbol) set += chars.symbol;
                    if(!set) set = 'abcdefghijklmnopqrstuvwxyz1234567890'; 
                    generated = '';
                    const arr = new Uint32Array(state.options.length);
                    window.crypto.getRandomValues(arr);
                    for(let i=0; i<state.options.length; i++) generated += set[arr[i] % set.length];
                } else {
                    const adj = ["Happy", "Blue", "Cool", "Swift", "Bright", "Neo", "Cyber", "Fast", "Iron", "Red", "Dark", "Light", "Hyper", "Mega", "Ultra", "Prime"];
                    const noun = ["Eagle", "Fox", "Bear", "Wolf", "Tiger", "Coder", "Pilot", "Star", "Moon", "Sky", "Ninja", "Falcon", "Panther", "Viper", "Raven"];
                    const rand = Math.floor(Math.random() * 9999);
                    generated = adj[Math.floor(Math.random()*adj.length)] + noun[Math.floor(Math.random()*noun.length)] + rand;
                    generatedSub = `${generated.toLowerCase()}@email.com`;
                }
                const inVault = state.passwords.some(p => p.password === generated);
                const inHistory = state.history.some(h => h.val === generated);
                if (!inVault && !inHistory) isUnique = true;
            }

            state.output = generated;
            state.subOutput = generatedSub;

            if(state.mode === 'password') {
                calcStrength(generated);
                els.subOutput.style.display = 'none';
            } else {
                els.subOutput.textContent = generatedSub;
                els.subOutput.style.display = 'block';
            }
            
            updateGenOutput();
            addToHistory(state.output, state.mode);
        }
        
        function updateGenOutput() {
            els.output.textContent = state.isGenVisible ? state.output : '••••••••';
        }

        function calcStrength(pw) {
            let s = 0;
            if(pw.length > 8) s++; if(pw.length > 12) s++; if(/[A-Z]/.test(pw) && /[0-9]/.test(pw)) s++; if(/[^A-Za-z0-9]/.test(pw)) s++;
            const lvl = Math.min(4, Math.max(0, pw.length < 6 ? 1 : s));
            const t = translations[state.settings.lang] || translations['en'];
            const strLabels = [t.strWeak, t.strWeak, t.strGood, t.strStrong, "Excellent"];
            $('strength-text').textContent = strLabels[lvl];
            $('strength-meter-color').className = `strength-bars-track level-${lvl}`;
        }

        function addToHistory(val, type) {
            if(state.history.length > 0 && state.history[0].val === val) return;
            state.history.unshift({ val, type, date: Date.now() });
            if(state.history.length > 5) state.history.pop();
            localStorage.setItem('pg_history', JSON.stringify(state.history));
            updateHistoryUI();
        }
        function updateHistoryUI() {
            const list = $('history-list'); if(!state.history.length) return;
            list.innerHTML = '';
            state.history.forEach(h => {
                const div = document.createElement('div'); div.className = 'history-item';
                div.innerHTML = `<span class="history-text">${h.val}</span> <i class="fa-regular fa-copy" onclick="copyText('${h.val}')" style="cursor:pointer; color:var(--primary)"></i>`;
                list.appendChild(div);
            });
        }

        // --- Saved / Vault ---
        function setupSaved() {
            $('filter-fav').addEventListener('click', () => {
                state.filterFav = !state.filterFav;
                $('filter-fav').style.color = state.filterFav ? 'var(--warning)' : 'var(--text-muted)';
                renderSaved();
            });
            $('btn-toggle-hidden').addEventListener('click', toggleHiddenVault);
            $('modal-cancel').addEventListener('click', () => $('confirm-modal').classList.remove('active'));
            $('modal-delete').addEventListener('click', () => {
                if(state.actionType === 'delete') {
                    let item;
                    const timestamp = Date.now();
                    
                    if(state.editingNoteId !== null) {
                         const idx = state.notes.findIndex(n => n.id === state.actionId);
                         if(idx !== -1) {
                             item = state.notes.splice(idx, 1)[0];
                             item.dataType = 'note';
                             item.deletedAt = timestamp;
                             state.deleted.unshift(item);
                             localStorage.setItem('pg_notes', JSON.stringify(state.notes));
                             renderNotes();
                         }
                    } else {
                        const idx = state.passwords.findIndex(p => p.id === state.actionId);
                        if(idx !== -1) {
                            item = state.passwords.splice(idx, 1)[0];
                            item.dataType = 'password';
                            item.deletedAt = timestamp;
                            state.deleted.unshift(item);
                        }
                    }
                    saveData(); renderSaved();
                } else if (state.actionType === 'permDelete') {
                     state.deleted.splice(state.actionId, 1);
                     saveData(); renderRecycle();
                }
                $('confirm-modal').classList.remove('active');
            });
            $('lock-back').addEventListener('click', () => {
                // If viewing hidden and locked, go back to normal vault
                if (state.viewingHidden) {
                    state.viewingHidden = false;
                    exitHiddenMode();
                    $('vault-lock').style.display = 'none';
                    renderSaved();
                } else {
                    switchScreen('generator'); 
                }
            });
        }

        // --- Hidden Vault Logic ---
        function toggleHiddenVault() {
             const t = translations[state.settings.lang] || translations['en'];
             
             if (state.viewingHidden) {
                 // Exit Hidden Mode
                 state.viewingHidden = false;
                 exitHiddenMode();
                 renderSaved();
                 return;
             }

             // Enter Hidden Mode
             if (!state.settings.hiddenPin) {
                 // Setup first
                 showPinModal('setup', (code) => {
                     state.settings.hiddenPin = code;
                     saveSettings();
                     showToast("Hidden PIN Set");
                     enterHiddenMode();
                 }, t.setupHiddenPin);
             } else {
                 // Authenticate
                 showPinModal('verify', (code) => {
                     if (code === state.settings.hiddenPin) {
                         enterHiddenMode();
                     } else {
                         showToast("Wrong PIN");
                         vibrate();
                     }
                 }, t.enterHiddenPin);
             }
        }

        function enterHiddenMode() {
             state.viewingHidden = true;
             document.body.classList.add('mode-hidden');
             const t = translations[state.settings.lang] || translations['en'];
             $('vault-title').textContent = t.hiddenVault;
             $('btn-toggle-hidden').style.color = 'var(--danger)';
             $('btn-toggle-hidden').className = 'fa-solid fa-arrow-left'; // Change icon to back
             renderSaved();
             vibrate();
        }

        function exitHiddenMode() {
             document.body.classList.remove('mode-hidden');
             const t = translations[state.settings.lang] || translations['en'];
             $('vault-title').textContent = t.yourVault;
             $('btn-toggle-hidden').style.color = 'var(--text-muted)';
             $('btn-toggle-hidden').className = 'fa-solid fa-user-secret';
        }

        function renderSaved() {
            els.savedList.innerHTML = '';
            const t = translations[state.settings.lang] || translations['en'];
            
            // Fake App Mode check
            if (state.fakeMode) {
                $('empty-state').style.display = 'block';
                return;
            }

            // Filter for Hidden vs Normal
            let filtered = state.passwords.filter(p => !!p.isHidden === state.viewingHidden);
            
            if(state.filterFav) filtered = filtered.filter(p => p.favorite);
            
            // Find Duplicates for Display
            const passwordCounts = {};
            state.passwords.forEach(p => { passwordCounts[p.password] = (passwordCounts[p.password] || 0) + 1; });

            filtered.sort((a, b) => (b.favorite === a.favorite) ? 0 : b.favorite ? 1 : -1);

            // Empty State Logic
            if (filtered.length === 0) {
                 if (state.viewingHidden) {
                     // Specific empty state for Hidden Vault
                     $('empty-state').innerHTML = `
                        <div style="width: 80px; height: 80px; background: var(--surface); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 1.5rem; box-shadow: var(--shadow);">
                            <i class="fa-solid fa-user-shield" style="font-size: 2rem; opacity: 0.5; color: var(--danger);"></i>
                        </div>
                        <h3 style="margin: 0; color: var(--text-main);">Hidden Vault</h3>
                        <p style="color: var(--text-muted); margin-top: 0.5rem; font-size: 0.9rem;">Secure Banking, Crypto & Sensitive logins here.</p>
                     `;
                 } else {
                     // Standard empty state
                     $('empty-state').innerHTML = `
                        <div style="width: 80px; height: 80px; background: var(--surface); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 1.5rem; box-shadow: var(--shadow);">
                            <i class="fa-solid fa-folder-open" style="font-size: 2rem; opacity: 0.5;"></i>
                        </div>
                        <h3 style="margin: 0; color: var(--text-main);">${t.noPasswords}</h3>
                     `;
                 }
                 $('empty-state').style.display = 'block';
            } else {
                $('empty-state').style.display = 'none';
            }
            
            filtered.forEach(p => {
                const isUser = p.type === 'username';
                const isFav = p.favorite;
                const isDup = passwordCounts[p.password] > 1;
                
                const div = document.createElement('div');
                div.className = `saved-card ${isFav ? 'favorite' : ''} ${isDup ? 'duplicate' : ''}`;
                div.innerHTML = `
                    <div class="saved-header">
                        <div class="saved-title">
                            <i class="fa-solid ${isUser ? 'fa-user' : 'fa-key'}"></i> ${p.title}
                            ${isDup ? `<span class="duplicate-badge" data-i18n="duplicateFound">${t.duplicateFound}</span>` : ''}
                        </div>
                        <div class="saved-meta">
                           ${p.date}
                        </div>
                    </div>
                    <div class="saved-pass-content" id="p-${p.id}" onclick="toggleVis(${p.id})">••••••••</div>
                    ${(isUser && p.identity) ? `<div style="font-size:0.8rem; color:var(--text-muted); margin-top:4px;">${p.identity}</div>` : ''}
                    <div class="saved-footer" style="margin-top:0.5rem;">
                        <div class="saved-actions">
                            <button class="icon-sm-btn btn-vis" onclick="toggleVis(${p.id})"><i class="fa-regular fa-eye"></i></button>
                            <button class="icon-sm-btn btn-copy" onclick="copyText('${p.password}')"><i class="fa-solid fa-copy"></i></button>
                            <button class="icon-sm-btn btn-share" onclick="shareSaved(${p.id})"><i class="fa-solid fa-share-nodes"></i></button>
                            <button class="icon-sm-btn btn-hide" onclick="toggleHide(${p.id})"><i class="fa-solid ${p.isHidden ? 'fa-unlock' : 'fa-file-shield'}"></i></button>
                            <button class="icon-sm-btn btn-star ${isFav?'active':''}" onclick="toggleFav(${p.id})"><i class="fa-solid fa-star"></i></button>
                            <button class="icon-sm-btn btn-del" onclick="askDelete(${p.id})"><i class="fa-solid fa-trash"></i></button>
                        </div>
                    </div>
                `;
                els.savedList.appendChild(div);
            });
        }
        
        window.toggleVis = (id) => { const el = document.getElementById(`p-${id}`); const item = state.passwords.find(p => p.id === id); if(el.textContent.includes('•')) el.textContent = item.password; else el.textContent = '••••••••'; };
        window.toggleFav = (id) => { 
            const item = state.passwords.find(p => p.id === id);
            if(item) { item.favorite = !item.favorite; saveData(); renderSaved(); vibrate(); }
        };
        window.toggleHide = (id) => {
            const item = state.passwords.find(p => p.id === id);
            const t = translations[state.settings.lang] || translations['en'];
            
            if (!item.isHidden) {
                // Hiding
                if (!state.settings.hiddenPin) {
                    showPinModal('setup', (code) => {
                        state.settings.hiddenPin = code;
                        saveSettings();
                        item.isHidden = true;
                        saveData();
                        renderSaved();
                        showToast("Moved to Hidden Vault");
                    }, t.setupHiddenPin);
                } else {
                     item.isHidden = true;
                     saveData();
                     renderSaved();
                     showToast("Moved to Hidden Vault");
                }
            } else {
                // Unhiding
                item.isHidden = false;
                saveData();
                renderSaved();
                showToast("Restored to Main Vault");
            }
        };

        window.askDelete = (id) => { 
            state.actionId = id; 
            state.actionType = 'delete';
            state.editingNoteId = null;
            const t = translations[state.settings.lang] || translations['en'];
            $('confirm-desc').textContent = t.deleteDesc;
            $('confirm-modal').classList.add('active'); 
        };
        window.shareSaved = (id) => { const item = state.passwords.find(p => p.id === id); shareItem(item.password, item.title); };
        
        // --- Secure Notes ---
        function setupNotes() {
            $('btn-open-notes').addEventListener('click', () => { switchScreen('notes'); renderNotes(); });
            $('btn-add-note').addEventListener('click', () => { 
                state.editingNoteId = null;
                $('note-title').value = ''; $('note-content').value = ''; state.selectedColor = 'blue';
                updateColorSelection();
                $('note-form').style.display = 'block'; $('notes-list').style.display = 'none'; $('notes-empty').style.display='none'; $('btn-add-note').style.display='none'; 
            });
            $('cancel-note-btn').addEventListener('click', () => { resetNoteForm(); renderNotes(); });
            
            // Color Selection
            document.querySelectorAll('.color-radio').forEach(r => {
                r.addEventListener('click', (e) => {
                    state.selectedColor = e.target.dataset.color;
                    updateColorSelection();
                });
            });

            $('save-note-btn').addEventListener('click', () => {
                const title = $('note-title').value.trim();
                const content = $('note-content').value.trim();
                if(!title || !content) { showToast("Empty fields!"); return; }
                
                if (state.editingNoteId) {
                    const note = state.notes.find(n => n.id === state.editingNoteId);
                    if(note) { note.title = title; note.content = content; note.color = state.selectedColor; }
                } else {
                    state.notes.unshift({ id: Date.now(), title, content, color: state.selectedColor, date: new Date().toLocaleDateString() });
                }
                
                localStorage.setItem('pg_notes', JSON.stringify(state.notes));
                resetNoteForm(); renderNotes(); showToast(state.editingNoteId ? "Note Updated" : "Note Saved");
            });
        }
        function updateColorSelection() {
            document.querySelectorAll('.color-radio').forEach(r => {
                r.classList.toggle('selected', r.dataset.color === state.selectedColor);
            });
        }
        function resetNoteForm() {
            $('note-form').style.display = 'none'; $('notes-list').style.display = 'block'; $('btn-add-note').style.display='block';
            state.editingNoteId = null;
        }
        function renderNotes() {
            const list = $('notes-list'); list.innerHTML = '';
            
            // Fake Mode check for Notes
            if (state.fakeMode) {
                 $('notes-empty').style.display = 'block';
                 return;
            }

            $('notes-empty').style.display = state.notes.length ? 'none' : 'block';
            state.notes.forEach((n) => {
                const div = document.createElement('div'); 
                div.className = `note-card note-${n.color || 'blue'}`;
                div.innerHTML = `
                    <div class="note-header"><span><i class="fa-solid fa-lock"></i> ${n.title}</span> </div>
                    <div class="note-content">${n.content}</div>
                    <div class="note-actions">
                         <button class="icon-sm-btn btn-copy" onclick="copyText('${n.content}')"><i class="fa-solid fa-copy"></i></button>
                         <button class="icon-sm-btn btn-share" onclick="shareNote(${n.id})"><i class="fa-solid fa-share-nodes"></i></button>
                         <button class="icon-sm-btn btn-edit" onclick="editNote(${n.id})"><i class="fa-solid fa-pen"></i></button>
                         <button class="icon-sm-btn btn-del" onclick="deleteNote(${n.id})"><i class="fa-solid fa-trash"></i></button>
                    </div>
                `;
                list.appendChild(div);
            });
        }
        window.editNote = (id) => {
            const note = state.notes.find(n => n.id === id);
            if(note) {
                state.editingNoteId = id;
                $('note-title').value = note.title;
                $('note-content').value = note.content;
                state.selectedColor = note.color || 'blue';
                updateColorSelection();
                $('note-form').style.display = 'block'; $('notes-list').style.display = 'none'; $('notes-empty').style.display='none'; $('btn-add-note').style.display='none';
            }
        };
        window.deleteNote = (id) => {
             state.actionId = id;
             state.actionType = 'delete';
             state.editingNoteId = id; 
             const t = translations[state.settings.lang] || translations['en'];
             $('confirm-desc').textContent = t.deleteDesc;
             $('confirm-modal').classList.add('active');
        };
        window.shareNote = (id) => {
            const note = state.notes.find(n => n.id === id);
            if(note) shareItem(note.content, note.title);
        };

        // --- Recycle Bin ---
        function renderRecycle() {
            const list = $('recycle-list'); list.innerHTML = '';
            $('recycle-empty').style.display = state.deleted.length ? 'none' : 'block';
            state.deleted.forEach((item, idx) => {
                const div = document.createElement('div'); div.className = 'saved-card';
                const icon = item.dataType === 'note' ? 'fa-sticky-note' : 'fa-key';
                const title = item.dataType === 'note' ? `[Note] ${item.title}` : item.title;
                const content = item.dataType === 'note' ? item.content : item.password;
                
                div.innerHTML = `
                   <div class="saved-header"><div class="saved-title"><i class="fa-solid ${icon}"></i> ${title}</div></div>
                   <div class="saved-pass-content" id="r-${idx}" style="font-size:0.9rem; margin-top:0.5rem;">••••••••</div>
                   <div class="saved-footer" style="margin-top:0.5rem;">
                       <div style="display:flex; gap:8px;">
                           <button class="icon-sm-btn btn-vis" onclick="toggleRecycleVis(${idx}, '${content.replace(/'/g, "\\'")}')"><i class="fa-regular fa-eye"></i></button>
                           <button class="icon-sm-btn btn-restore" onclick="restore(${idx})"><i class="fa-solid fa-rotate-left"></i></button>
                           <button class="icon-sm-btn btn-del" onclick="permDelete(${idx})"><i class="fa-solid fa-xmark"></i></button>
                       </div>
                   </div>`;
                list.appendChild(div);
            });
        }
        window.toggleRecycleVis = (idx, content) => {
             const el = document.getElementById(`r-${idx}`);
             if(el.textContent.includes('•')) el.textContent = content;
             else el.textContent = '••••••••';
        };
        window.restore = (idx) => { 
            const item = state.deleted.splice(idx, 1)[0]; 
            if (item.dataType === 'note') {
                state.notes.unshift(item);
                localStorage.setItem('pg_notes', JSON.stringify(state.notes));
            } else {
                state.passwords.unshift(item);
                localStorage.setItem('pg_saved', JSON.stringify(state.passwords));
            }
            saveData(); 
            renderRecycle(); 
        };
        window.permDelete = (idx) => { 
            state.actionId = idx;
            state.actionType = 'permDelete';
            const t = translations[state.settings.lang] || translations['en'];
            $('confirm-desc').textContent = t.confirmPermDelete;
            $('confirm-modal').classList.add('active');
        };
        $('btn-empty-bin').addEventListener('click', () => { if(confirm("Empty bin?")) { state.deleted = []; saveData(); renderRecycle(); } });
        function saveData() { localStorage.setItem('pg_saved', JSON.stringify(state.passwords)); localStorage.setItem('pg_deleted', JSON.stringify(state.deleted)); }

        // --- Tips ---
        function loadTips() {
            const list = $('tips-list');
            tipsContent.forEach(t => {
                const div = document.createElement('div'); div.className = 'tip-card';
                div.innerHTML = `<div class="tip-title"><i class="fa-solid fa-shield-halved"></i> ${t.title}</div><div class="tip-content">${t.text}</div>`;
                list.appendChild(div);
            });
        }

        // --- Settings & PIN ---
        function setupSettings() {
            els.langSelect.addEventListener('change', (e) => setLanguage(e.target.value));
            $('theme-select').addEventListener('change', (e) => applyTheme(e.target.value));
            $('setting-haptic').addEventListener('change', (e) => { state.settings.haptic = e.target.checked; saveSettings(); });
            $('expiry-select').addEventListener('change', (e) => { state.settings.expiryDays = parseInt(e.target.value); saveSettings(); });
            $('autolock-select').addEventListener('change', (e) => { state.settings.autoLock = parseInt(e.target.value); saveSettings(); });
            
            // Privacy
            $('setting-privacy').addEventListener('change', (e) => { 
                state.settings.privacy = e.target.checked; 
                if(state.settings.privacy) document.body.classList.add('privacy-active');
                else document.body.classList.remove('privacy-active');
                saveSettings(); 
            });
            
            // Encryption
            $('btn-set-key').addEventListener('click', () => { $('key-modal').classList.add('active'); $('key-input').value = state.settings.masterKey || ''; });
            $('key-cancel').addEventListener('click', () => $('key-modal').classList.remove('active'));
            $('key-save').addEventListener('click', () => { state.settings.masterKey = $('key-input').value; saveSettings(); $('key-modal').classList.remove('active'); showToast("Master Key Saved"); });
            
            // Backup
            $('btn-backup').addEventListener('click', () => {
                const backupData = { passwords: state.passwords, notes: state.notes, history: state.history, settings: state.settings };
                const blob = new Blob([JSON.stringify(backupData)], {type: "application/json"});
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a'); a.href = url; a.download = `pg_backup_${Date.now()}.json`;
                document.body.appendChild(a); a.click(); document.body.removeChild(a);
            });

            $('setting-pin-lock').addEventListener('click', (e) => handleLockToggle(e, 'pin'));
            
            $('btn-change-pin').addEventListener('click', () => {
                showPinModal('verify', (old) => { if(old === state.settings.pin) setTimeout(()=>showPinModal('setup', (n)=>{state.settings.pin = n; saveSettings(); showToast("PIN Updated");}),300); else showToast("Wrong PIN"); });
            });
            $('btn-fake-pin').addEventListener('click', () => {
                const t = translations[state.settings.lang] || translations['en'];
                showPinModal('setup', (code) => { state.settings.fakePin = code; saveSettings(); showToast("Fake PIN Set"); }, t.setFakePin);
            });
            $('btn-setup-hidden-pin').addEventListener('click', () => {
                 const t = translations[state.settings.lang] || translations['en'];
                 showPinModal('setup', (code) => { state.settings.hiddenPin = code; saveSettings(); showToast("Hidden PIN Set"); }, t.setupHiddenPin);
            });

            $('pin-modal-cancel').addEventListener('click', () => els.pinModal.classList.remove('active'));
            $('pin-modal-confirm').addEventListener('click', () => { if($('pin-input-field').value.length === 4 && state.pinCallback) { state.pinCallback($('pin-input-field').value); els.pinModal.classList.remove('active'); }});
            
            // Link buttons
            $('btn-open-tips').addEventListener('click', () => switchScreen('tips'));
            $('btn-open-recycle').addEventListener('click', () => { switchScreen('recycle'); renderRecycle(); });
            $('contact-send').addEventListener('click', () => { if($('contact-msg').value) window.location.href = `mailto:toolifyeasylifetools@gmail.com?body=${encodeURIComponent($('contact-msg').value)}`; });
            
            // Vault Lock Pad
            els.pinPad.addEventListener('click', (e) => {
                if(e.target.closest('.pin-btn')) {
                    const btn = e.target.closest('.pin-btn');
                    const num = btn.innerText;
                    if(btn.id === 'pin-del') state.tempPin = state.tempPin.slice(0, -1);
                    else if(state.tempPin.length < 4 && num) state.tempPin += num;
                    updatePinDots();
                    if(state.tempPin.length === 4) checkVaultPin();
                }
            });
            
            // Vault Lock Tabs
            $('tab-pin').addEventListener('click', () => toggleLockView('pin'));
        }
        
        function handleLockToggle(e, type) {
            e.preventDefault();
            const isEnabled = type === 'pin' ? state.settings.pinEnabled : false;
            if(!isEnabled) {
                if(type === 'pin') showPinModal('setup', (code) => { state.settings.pin = code; state.settings.pinEnabled = true; finalizeLock(type, true); });
            } else {
                if(type === 'pin') showPinModal('verify', (code) => { if(code === state.settings.pin) { state.settings.pin = null; state.settings.pinEnabled = false; finalizeLock(type, false); } else showToast("Wrong PIN"); });
            }
        }
        function finalizeLock(type, val) {
            saveSettings();
            if(type === 'pin') { $('setting-pin-lock').checked = val; $('btn-change-pin').style.display = val?'flex':'none'; }
            showToast(val ? "Lock Enabled" : "Lock Disabled");
        }
        
        // --- Lock Logic ---
        function showPinModal(type, callback, customTitle) {
            state.pinCallback = callback;
            $('pin-input-field').value = '';
            const t = translations[state.settings.lang] || translations['en'];
            $('pin-modal-title').textContent = type === 'setup' ? (customTitle || t.setupPin) : t.verifyPin;
            els.pinModal.classList.add('active'); $('pin-input-field').focus();
        }
        
        function updatePinDots() {
            document.querySelectorAll('.pin-dot').forEach((d, i) => {
                if(i < state.tempPin.length) d.classList.add('filled'); else d.classList.remove('filled');
            });
        }
        function checkVaultPin() {
            setTimeout(() => {
                const t = translations[state.settings.lang] || translations['en'];
                if(state.settings.fakePin && state.tempPin === state.settings.fakePin) {
                    state.fakeMode = true;
                    unlockVault();
                } else if(state.tempPin === state.settings.pin) { 
                    state.fakeMode = false;
                    const failed = parseInt(localStorage.getItem('pg_failed_attempts') || '0');
                    if(failed > 0) { alert(t.hackerAlert + ` (${failed})`); localStorage.setItem('pg_failed_attempts', '0'); }
                    unlockVault(); 
                } 
                else { 
                    state.tempPin = ''; updatePinDots(); vibrate(); showToast("Wrong PIN"); 
                    let failed = parseInt(localStorage.getItem('pg_failed_attempts') || '0');
                    localStorage.setItem('pg_failed_attempts', failed + 1);
                }
            }, 200);
        }
        function unlockVault() {
            state.vaultUnlocked = true; $('vault-lock').style.display = 'none'; renderSaved(); renderNotes();
            resetIdleTimer();
        }
        function toggleLockView(view) {
            $('tab-pin').classList.toggle('active', view==='pin');
            $('view-pin').style.display = view==='pin'?'block':'none';
        }

        // --- Common ---
        function setupNav() {
            els.navPills.forEach(btn => btn.addEventListener('click', () => switchScreen(btn.dataset.target)));
            $('settings-btn').addEventListener('click', () => switchScreen('settings'));
        }
        function switchScreen(name) {
            els.screens.forEach(s => s.classList.remove('active'));
            $(`screen-${name}`).classList.add('active');
            els.navPills.forEach(p => { if(p.dataset.target === name) p.classList.add('active'); else p.classList.remove('active'); });
            
            if(name === 'saved') {
                const hasPin = state.settings.pinEnabled;
                if((hasPin) && !state.vaultUnlocked) {
                    lockVault();
                } else {
                    $('vault-lock').style.display = 'none'; renderSaved();
                }
            } else { state.vaultUnlocked = false; }
            window.scrollTo(0,0);
        }
        function saveSettings() { localStorage.setItem('pg_settings', JSON.stringify(state.settings)); }
        function copyText(txt, silent) {
            if(!txt) return;
            const t = translations[state.settings.lang] || translations['en'];
            navigator.clipboard.writeText(txt).then(() => { if(!silent) { showToast(t.btnCopy + "!"); vibrate(); } })
            .catch(() => {
                const ta = document.createElement("textarea"); ta.value = txt; document.body.appendChild(ta); ta.select(); document.execCommand('copy'); document.body.removeChild(ta);
                if(!silent) showToast(t.btnCopy + "!");
            });
        }
        function shareItem(text, title) { if(navigator.share) navigator.share({ title: "Password Gen", text: `${title}: ${text}` }).catch(()=>{}); else copyText(text); }
        function showToast(msg) { const t = $('toast'); $('toast-msg').textContent = msg; t.classList.add('show'); setTimeout(() => t.classList.remove('show'), 2000); }
        function vibrate() { if(state.settings.haptic !== false && navigator.vibrate) navigator.vibrate(10); }
        
        init();
    </script>
</body>
</html>
