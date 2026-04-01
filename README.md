<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Health Companion Pro - منصة الرعاية الصحية المتكاملة</title>
    <style>
        /* ============================================
           CORE VARIABLES & THEME
           ============================================ */
        :root {
            --primary: #4F6DF7;
            --primary-dark: #3A56D4;
            --primary-light: #6B8CFF;
            --secondary: #06B6D4;
            --accent: #F59E0B;
            --success: #10B981;
            --danger: #EF4444;
            --warning: #FB923C;
            --background: #F8FAFC;
            --surface: #FFFFFF;
            --surface-hover: #F1F5F9;
            --text-primary: #1E293B;
            --text-secondary: #64748B;
            --text-muted: #94A3B8;
            --border: #E2E8F0;
            --shadow-sm: 0 1px 2px 0 rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -1px rgba(0,0,0,0.06);
            --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -2px rgba(0,0,0,0.05);
            --shadow-xl: 0 20px 25px -5px rgba(0,0,0,0.1), 0 10px 10px -5px rgba(0,0,0,0.04);
            --radius-sm: 6px;
            --radius-md: 10px;
            --radius-lg: 16px;
            --radius-xl: 24px;
            --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
            --transition-base: 300ms cubic-bezier(0.4, 0, 0.2, 1);
            --transition-slow: 500ms cubic-bezier(0.4, 0, 0.2, 1);
            
            /* Typography Scale */
            --font-xs: 0.75rem;
            --font-sm: 0.875rem;
            --font-base: 1rem;
            --font-lg: 1.125rem;
            --font-xl: 1.25rem;
            --font-2xl: 1.5rem;
            --font-3xl: 1.875rem;
            --font-4xl: 2.25rem;
        }

        /* Dark Mode Support */
        @media (prefers-color-scheme: dark) {
            :root {
                --background: #0F172A;
                --surface: #1E293B;
                --surface-hover: #334155;
                --text-primary: #F1F5F9;
                --text-secondary: #CBD5E1;
                --text-muted: #64748B;
                --border: #334155;
            }
        }

        /* ============================================
           RESET & BASE STYLES
           ============================================ */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--background);
            color: var(--text-primary);
            line-height: 1.6;
            min-height: 100vh;
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        button {
            cursor: pointer;
            border: none;
            outline: none;
            font-family: inherit;
        }

        input, textarea, select {
            font-family: inherit;
        }

        /* ============================================
           LAYOUT STRUCTURE
           ============================================ */
        .app-container {
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* Header Section */
        .app-header {
            position: sticky;
            top: 0;
            z-index: 100;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            box-shadow: var(--shadow-lg);
        }

        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 1.5rem;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            font-weight: 700;
            font-size: 1.25rem;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: white;
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .header-actions {
            display: flex;
            gap: 0.75rem;
            align-items: center;
        }

        .icon-btn {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.2);
            border-radius: var(--radius-sm);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition-fast);
            font-size: 1.25rem;
            position: relative;
        }

        .icon-btn:hover {
            background: rgba(255,255,255,0.3);
            transform: scale(1.05);
        }

        .notification-badge {
            position: absolute;
            top: -2px;
            right: -2px;
            width: 16px;
            height: 16px;
            background: var(--danger);
            border-radius: 50%;
            font-size: 0.65rem;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid var(--primary);
        }

        .header-title {
            text-align: center;
            padding: 1.5rem 1rem;
        }

        .header-title h1 {
            font-size: var(--font-3xl);
            margin-bottom: 0.5rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header-title p {
            opacity: 0.95;
            font-size: var(--font-base);
        }

        /* Navigation Tabs */
        .nav-tabs {
            background: var(--surface);
            padding: 0.75rem 1rem;
            box-shadow: var(--shadow-sm);
            position: sticky;
            top: 0;
            z-index: 90;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
        }

        .nav-tabs-wrapper {
            display: flex;
            gap: 0.5rem;
            max-width: 100%;
            padding: 0.25rem 0;
        }

        .nav-tab {
            padding: 0.75rem 1.25rem;
            background: var(--surface-hover);
            border-radius: var(--radius-lg);
            font-weight: 600;
            font-size: var(--font-sm);
            white-space: nowrap;
            transition: var(--transition-base);
            cursor: pointer;
            border: 2px solid transparent;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-tab:hover {
            background: var(--surface);
        }

        .nav-tab.active {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            border-color: var(--primary);
        }

        /* Main Content Area */
        .main-content {
            flex: 1;
            padding: 1.5rem;
            max-width: 1400px;
            margin: 0 auto;
            width: 100%;
        }

        /* Sections */
        .content-section {
            display: none;
            animation: fadeIn var(--transition-base);
        }

        .content-section.active {
            display: block;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(-30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        /* ============================================
           DASHBOARD COMPONENTS
           ============================================ */
        
        /* Stats Cards Row */
        .stats-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--surface);
            padding: 1.5rem;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
            transition: var(--transition-base);
            position: relative;
            overflow: hidden;
        }

        .stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 4px;
            height: 100%;
            background: var(--primary);
        }

        .stat-card.blue::before { background: var(--primary); }
        .stat-card.green::before { background: var(--success); }
        .stat-card.orange::before { background: var(--accent); }
        .stat-card.purple::before { background: var(--secondary); }

        .stat-card:hover {
            transform: translateY(-4px);
            box-shadow: var(--shadow-xl);
        }

        .stat-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 0.75rem;
        }

        .stat-icon {
            width: 48px;
            height: 48px;
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .stat-value {
            font-size: var(--font-2xl);
            font-weight: 700;
            color: var(--text-primary);
        }

        .stat-label {
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        .stat-trend {
            display: flex;
            align-items: center;
            gap: 0.25rem;
            font-size: var(--font-xs);
            margin-top: 0.5rem;
        }

        .stat-trend.up { color: var(--success); }
        .stat-trend.down { color: var(--danger); }

        /* Feature Grid */
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 1.5rem;
        }

        .feature-card {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem;
            box-shadow: var(--shadow-md);
            transition: var(--transition-base);
            border: 1px solid var(--border);
        }

        .feature-card:hover {
            box-shadow: var(--shadow-xl);
            border-color: var(--primary);
        }

        .feature-card-header {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.25rem;
        }

        .feature-icon {
            width: 56px;
            height: 56px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.75rem;
            color: white;
            flex-shrink: 0;
        }

        .feature-icon.red { background: linear-gradient(135deg, #EF4444 0%, #F97316 100%); }
        .feature-icon.green { background: linear-gradient(135deg, #10B981 0%, #06B6D4 100%); }
        .feature-icon.orange { background: linear-gradient(135deg, #F59E0B 0%, #FB923C 100%); }
        .feature-icon.purple { background: linear-gradient(135deg, #8B5CF6 0%, #6366F1 100%); }

        .feature-title {
            font-size: var(--font-xl);
            font-weight: 600;
            color: var(--text-primary);
        }

        .feature-description {
            color: var(--text-secondary);
            margin-bottom: 1.5rem;
            line-height: 1.7;
        }

        .feature-actions {
            display: flex;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 0.75rem 1.5rem;
            border-radius: var(--radius-md);
            font-weight: 600;
            font-size: var(--font-sm);
            transition: var(--transition-base);
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            text-align: center;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
        }

        .btn-primary:hover {
            transform: scale(1.02);
            box-shadow: var(--shadow-lg);
        }

        .btn-secondary {
            background: var(--surface-hover);
            color: var(--text-primary);
            border: 1px solid var(--border);
        }

        .btn-secondary:hover {
            background: var(--border);
        }

        .btn-success {
            background: linear-gradient(135deg, var(--success) 0%, #059669 100%);
            color: white;
        }

        .btn-danger {
            background: linear-gradient(135deg, var(--danger) 0%, #DC2626 100%);
            color: white;
        }

        /* ============================================
           FORMS & INPUTS
           ============================================ */
        .form-container {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem;
            box-shadow: var(--shadow-lg);
            margin-bottom: 2rem;
        }

        .form-section-title {
            font-size: var(--font-xl);
            font-weight: 600;
            margin-bottom: 1.5rem;
            color: var(--text-primary);
            border-bottom: 2px solid var(--border);
            padding-bottom: 0.75rem;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.25rem;
            margin-bottom: 1.5rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .form-label {
            font-weight: 600;
            color: var(--text-primary);
            font-size: var(--font-sm);
        }

        .form-input {
            padding: 0.875rem 1rem;
            border: 2px solid var(--border);
            border-radius: var(--radius-md);
            font-size: var(--font-base);
            transition: var(--transition-fast);
            background: var(--surface);
        }

        .form-input:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(79, 109, 247, 0.1);
            outline: none;
        }

        .form-select {
            appearance: none;
            background-image: url("image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='20' height='20' viewBox='0 0 24 24' fill='none' stroke='%2364748B' stroke-width='2'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: left 1rem center;
            background-size: 20px;
        }

        /* Custom Slider */
        .range-slider {
            -webkit-appearance: none;
            width: 100%;
            height: 8px;
            border-radius: 4px;
            background: var(--border);
            outline: none;
            transition: var(--transition-fast);
        }

        .range-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            cursor: pointer;
            box-shadow: var(--shadow-md);
            transition: var(--transition-fast);
        }

        .range-slider::-webkit-slider-thumb:hover {
            transform: scale(1.1);
        }

        .range-value {
            text-align: center;
            font-weight: 700;
            color: var(--primary);
            margin-top: 0.5rem;
        }

        /* Emotion Picker */
        .emotion-picker {
            display: flex;
            justify-content: space-between;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .emotion-btn {
            width: 50px;
            height: 50px;
            font-size: 1.75rem;
            border: 2px solid var(--border);
            border-radius: var(--radius-md);
            background: var(--surface);
            cursor: pointer;
            transition: var(--transition-fast);
        }

        .emotion-btn:hover {
            transform: scale(1.1);
            border-color: var(--primary);
        }

        .emotion-btn.selected {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            border-color: var(--primary);
            transform: scale(1.15);
        }

        /* ============================================
           MEDICATION SECTION
           ============================================ */
        .medication-item {
            background: linear-gradient(135deg, #EFF6FF 0%, #DBEAFE 100%);
            border-right: 4px solid var(--primary);
            padding: 1.25rem;
            border-radius: var(--radius-lg);
            margin-bottom: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: var(--transition-base);
        }

        .medication-item:hover {
            transform: translateX(-4px);
            box-shadow: var(--shadow-md);
        }

        .med-info {
            flex: 1;
        }

        .med-name {
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 0.25rem;
        }

        .med-dose {
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        .med-time-badge {
            background: var(--accent);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: var(--radius-full);
            font-size: var(--font-xs);
            font-weight: 600;
            white-space: nowrap;
        }

        .med-status {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--border);
            margin-left: 0.75rem;
        }

        .med-status.taken {
            background: var(--success);
            box-shadow: 0 0 8px var(--success);
        }

        .med-status.missed {
            background: var(--danger);
            box-shadow: 0 0 8px var(--danger);
        }

        /* Add Medication Form */
        .add-med-form {
            background: var(--surface);
            padding: 1.5rem;
            border-radius: var(--radius-lg);
            margin-bottom: 1.5rem;
            border: 1px dashed var(--border);
        }

        /* ============================================
           TASK MANAGEMENT (Caregiver)
           ============================================ */
        .task-item {
            background: var(--surface);
            padding: 1.25rem;
            border-radius: var(--radius-lg);
            margin-bottom: 0.75rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            border: 1px solid var(--border);
            transition: var(--transition-base);
        }

        .task-item:hover {
            border-color: var(--primary);
            box-shadow: var(--shadow-sm);
        }

        .task-checkbox {
            width: 28px;
            height: 28px;
            border: 2px solid var(--border);
            border-radius: var(--radius-sm);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition-fast);
            flex-shrink: 0;
        }

        .task-checkbox.checked {
            background: linear-gradient(135deg, var(--success) 0%, #059669 100%);
            color: white;
            border-color: var(--success);
        }

        .task-details {
            flex: 1;
        }

        .task-name {
            font-weight: 600;
            color: var(--text-primary);
            transition: var(--transition-fast);
        }

        .task-item.completed .task-name {
            text-decoration: line-through;
            color: var(--text-muted);
        }

        .task-assignee {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--text-secondary);
            font-size: var(--font-sm);
            margin-top: 0.25rem;
        }

        .task-avatar {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: var(--primary);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: var(--font-xs);
            font-weight: 600;
        }

        .task-priority {
            padding: 0.25rem 0.75rem;
            border-radius: var(--radius-full);
            font-size: var(--font-xs);
            font-weight: 600;
            white-space: nowrap;
        }

        .task-priority.high { background: #FEE2E2; color: var(--danger); }
        .task-priority.medium { background: #FEF3C7; color: var(--accent); }
        .task-priority.low { background: #DCFCE7; color: var(--success); }

        /* Progress Bar */
        .progress-bar {
            width: 100%;
            height: 8px;
            background: var(--border);
            border-radius: 4px;
            overflow: hidden;
            margin-top: 0.75rem;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: 4px;
            transition: width 1s ease-out;
            width: 0%;
        }

        /* ============================================
           CIRCLE CHARTS
           ============================================ */
        .chart-container {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem;
            box-shadow: var(--shadow-lg);
            margin-bottom: 1.5rem;
        }

        .circle-chart {
            width: 200px;
            height: 200px;
            margin: 0 auto 1rem;
            position: relative;
        }

        .circle-chart svg {
            transform: rotate(-90deg);
            width: 100%;
            height: 100%;
        }

        .circle-bg {
            fill: none;
            stroke: var(--border);
            stroke-width: 12;
        }

        .circle-progress {
            fill: none;
            stroke: var(--primary);
            stroke-width: 12;
            stroke-linecap: round;
            stroke-dasharray: 440;
            stroke-dashoffset: 220;
            transition: stroke-dashoffset 1.5s ease-out;
        }

        .circle-center-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
        }

        .circle-percent {
            font-size: var(--font-2xl);
            font-weight: 700;
            color: var(--text-primary);
        }

        .circle-label {
            font-size: var(--font-sm);
            color: var(--text-secondary);
            margin-top: 0.25rem;
        }

        /* Bar Chart Container */
        .bar-chart {
            display: flex;
            align-items: flex-end;
            justify-content: space-around;
            height: 200px;
            margin-top: 1.5rem;
            padding-bottom: 0.5rem;
            border-bottom: 1px solid var(--border);
        }

        .bar-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.5rem;
        }

        .bar {
            width: 40px;
            background: linear-gradient(180deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: var(--radius-sm) var(--radius-sm) 0 0;
            transition: height 1s ease-out;
            min-height: 4px;
        }

        .bar-label {
            font-size: var(--font-xs);
            color: var(--text-secondary);
            font-weight: 600;
        }

        /* ============================================
           STORY CARDS (Community)
           ============================================ */
        .story-card {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem;
            box-shadow: var(--shadow-md);
            margin-bottom: 1.5rem;
            border: 1px solid var(--border);
            transition: var(--transition-base);
        }

        .story-card:hover {
            border-color: var(--primary);
            box-shadow: var(--shadow-lg);
        }

        .story-header {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.25rem;
        }

        .story-avatar {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.75rem;
            font-weight: 700;
            color: white;
            flex-shrink: 0;
        }

        .story-meta {
            flex: 1;
        }

        .story-author {
            font-weight: 600;
            color: var(--text-primary);
            font-size: var(--font-base);
        }

        .story-date {
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        .story-content {
            color: var(--text-secondary);
            line-height: 1.8;
            padding: 1rem;
            background: var(--surface-hover);
            border-radius: var(--radius-md);
            border-right: 3px solid var(--primary);
            margin-bottom: 1.5rem;
        }

        .story-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
        }

        .story-stats {
            display: flex;
            gap: 1.5rem;
        }

        .story-stat {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        /* ============================================
           CHAT INTERFACE
           ============================================ */
        .chat-container {
            background: var(--surface);
            border-radius: var(--radius-xl);
            overflow: hidden;
            box-shadow: var(--shadow-lg);
            height: 450px;
            display: flex;
            flex-direction: column;
        }

        .chat-header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 1rem 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .chat-status {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: var(--font-sm);
            background: rgba(255,255,255,0.2);
            padding: 0.5rem 1rem;
            border-radius: var(--radius-full);
        }

        .status-dot {
            width: 10px;
            height: 10px;
            background: var(--success);
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 1rem;
            background: var(--background);
        }

        .message {
            max-width: 80%;
            padding: 1rem 1.25rem;
            border-radius: var(--radius-lg);
            margin-bottom: 0.75rem;
            line-height: 1.5;
            animation: messageSlide var(--transition-base);
        }

        @keyframes messageSlide {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.sent {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            margin-right: auto;
            border-bottom-right-radius: var(--radius-sm);
        }

        .message.received {
            background: var(--surface);
            color: var(--text-primary);
            margin-left: auto;
            border: 1px solid var(--border);
            border-bottom-left-radius: var(--radius-sm);
            box-shadow: var(--shadow-sm);
        }

        .message-time {
            font-size: var(--font-xs);
            opacity: 0.7;
            margin-top: 0.5rem;
            text-align: left;
        }

        .chat-input-area {
            padding: 1rem;
            background: var(--surface);
            border-top: 1px solid var(--border);
            display: flex;
            gap: 0.75rem;
        }

        .chat-input {
            flex: 1;
            padding: 0.875rem 1.25rem;
            border: 2px solid var(--border);
            border-radius: var(--radius-full);
            font-size: var(--font-base);
            transition: var(--transition-fast);
        }

        .chat-input:focus {
            border-color: var(--primary);
            outline: none;
        }

        .send-btn {
            width: 48px;
            height: 48px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: 50%;
            color: white;
            font-size: 1.25rem;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition-base);
        }

        .send-btn:hover {
            transform: scale(1.1) rotate(-10deg);
            box-shadow: var(--shadow-lg);
        }

        /* ============================================
           DOCTOR Q&A SECTION
           ============================================ */
        .doctor-card {
            background: var(--surface);
            padding: 1.5rem;
            border-radius: var(--radius-lg);
            margin-bottom: 1rem;
            border: 1px solid var(--border);
            transition: var(--transition-base);
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .doctor-card:hover {
            border-color: var(--primary);
            box-shadow: var(--shadow-md);
            transform: translateX(-4px);
        }

        .doctor-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: 700;
            color: white;
            flex-shrink: 0;
        }

        .doctor-info {
            flex: 1;
        }

        .doctor-name {
            font-weight: 600;
            color: var(--text-primary);
            font-size: var(--font-base);
        }

        .doctor-specialty {
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        .doctor-status {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: var(--font-xs);
            font-weight: 600;
        }

        .status-online {
            color: var(--success);
        }

        .status-busy {
            color: var(--warning);
        }

        /* ============================================
           MODALS
           ============================================ */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 1rem;
            opacity: 0;
            visibility: hidden;
            transition: var(--transition-base);
        }

        .modal-overlay.active {
            opacity: 1;
            visibility: visible;
        }

        .modal {
            background: var(--surface);
            border-radius: var(--radius-xl);
            padding: 2rem;
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            transform: scale(0.9);
            transition: var(--transition-base);
        }

        .modal-overlay.active .modal {
            transform: scale(1);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .modal-title {
            font-size: var(--font-xl);
            font-weight: 700;
            color: var(--text-primary);
        }

        .close-modal {
            width: 36px;
            height: 36px;
            background: var(--surface-hover);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
            color: var(--text-secondary);
            transition: var(--transition-fast);
        }

        .close-modal:hover {
            background: var(--border);
            color: var(--text-primary);
        }

        /* ============================================
           TOAST NOTIFICATIONS
           ============================================ */
        .toast-container {
            position: fixed;
            bottom: 2rem;
            left: 2rem;
            z-index: 2000;
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
        }

        .toast {
            background: var(--surface);
            padding: 1rem 1.5rem;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-xl);
            display: flex;
            align-items: center;
            gap: 0.75rem;
            animation: slideUp var(--transition-base);
            border-right: 4px solid var(--primary);
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .toast.success { border-right-color: var(--success); }
        .toast.error { border-right-color: var(--danger); }
        .toast.warning { border-right-color: var(--accent); }

        /* ============================================
           FOOTER
           ============================================ */
        .app-footer {
            background: var(--text-primary);
            color: white;
            padding: 2.5rem 1.5rem;
            margin-top: auto;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .footer-section h4 {
            font-size: var(--font-base);
            margin-bottom: 1rem;
            opacity: 0.9;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.5rem;
        }

        .footer-links a {
            color: var(--text-secondary);
            font-size: var(--font-sm);
            transition: var(--transition-fast);
        }

        .footer-links a:hover {
            color: white;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            margin-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        .footer-bottom p {
            color: var(--text-secondary);
            font-size: var(--font-sm);
        }

        /* ============================================
           FLOATING ACTION BUTTON
           ============================================ */
        .fab {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            width: 64px;
            height: 64px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            font-size: 1.75rem;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: var(--shadow-xl);
            transition: var(--transition-base);
            z-index: 150;
        }

        .fab:hover {
            transform: scale(1.1) rotate(90deg);
        }

        .fab-add {
            background: linear-gradient(135deg, var(--success) 0%, #059669 100%);
        }

        /* ============================================
           RESPONSIVE DESIGN
           ============================================ */
        @media (max-width: 1024px) {
            .stats-row {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .feature-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .header-title h1 {
                font-size: var(--font-2xl);
            }
            
            .stats-row {
                grid-template-columns: 1fr;
            }
            
            .feature-grid {
                grid-template-columns: 1fr;
            }
            
            .nav-tabs {
                padding: 0.75rem 0.5rem;
            }
            
            .nav-tab {
                padding: 0.65rem 1rem;
                font-size: var(--font-xs);
            }
            
            .main-content {
                padding: 1rem;
            }
            
            .fab {
                width: 56px;
                height: 56px;
                font-size: 1.5rem;
                bottom: 1.5rem;
                right: 1.5rem;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
                text-align: center;
            }
        }

        @media (max-width: 480px) {
            .header-top {
                padding: 0.75rem 1rem;
            }
            
            .header-title {
                padding: 1rem 0.5rem;
            }
            
            .header-title h1 {
                font-size: var(--font-xl);
            }
            
            .stat-card {
                padding: 1rem;
            }
            
            .feature-card {
                padding: 1.25rem;
            }
            
            .chat-container {
                height: 350px;
            }
        }

        /* ============================================
           UTILITY CLASSES
           ============================================ */
        .text-center { text-align: center; }
        .text-right { text-align: right; }
        .text-left { text-align: left; }
        .hidden { display: none !important; }
        .mb-1 { margin-bottom: 0.5rem; }
        .mb-2 { margin-bottom: 1rem; }
        .mb-3 { margin-bottom: 1.5rem; }
        .mt-1 { margin-top: 0.5rem; }
        .mt-2 { margin-top: 1rem; }
        .mt-3 { margin-top: 1.5rem; }
        .flex { display: flex; }
        .flex-center { 
            display: flex; 
            align-items: center; 
            justify-content: center;
        }
        .gap-1 { gap: 0.5rem; }
        .gap-2 { gap: 1rem; }
        .w-full { width: 100%; }
        
        /* Loading Spinner */
        .spinner {
            width: 24px;
            height: 24px;
            border: 3px solid var(--border);
            border-top-color: var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Pulse Animation */
        .pulse {
            animation: pulse-anim 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
        
        @keyframes pulse-anim {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
    </style>
</head>
<body>
    <!-- App Container -->
    <div class="app-container">
        
        <!-- Application Header -->
        <header class="app-header">
            <div class="header-top">
                <div class="logo">
                    <div class="logo-icon">🏥</div>
                    <span>Health Companion</span>
                </div>
                <div class="header-actions">
                    <button class="icon-btn" onclick="openSettings()" title="الإعدادات">⚙️</button>
                    <button class="icon-btn" onclick="openNotifications()" title="الإشعارات">🔔
                        <span class="notification-badge">3</span>
                    </button>
                    <button class="icon-btn" onclick="openProfile()" title="الملف الشخصي">👤</button>
                </div>
            </div>
            <div class="header-title">
                <h1>مرافق الرعاية الصحية المتقدم</h1>
                <p>رفيقك الذكي في رحلة العلاج والرعاية المستمرة</p>
            </div>
        </header>

        <!-- Navigation Tabs -->
        <nav class="nav-tabs">
            <div class="nav-tabs-wrapper">
                <button class="nav-tab active" onclick="switchTab('dashboard')" id="tab-dashboard">
                    <span>📊</span> لوحة القيادة
                </button>
                <button class="nav-tab" onclick="switchTab('patient')" id="tab-patient">
                    <span>👤</span> المريض
                </button>
                <button class="nav-tab" onclick="switchTab('caregiver')" id="tab-caregiver">
                    <span>❤️</span> سند (الرعاية)
                </button>
                <button class="nav-tab" onclick="switchTab('community')" id="tab-community">
                    <span>🌟</span> الأمل والمجتمع
                </button>
                <button class="nav-tab" onclick="switchTab('analytics')" id="tab-analytics">
                    <span>📈</span> التحليلات
                </button>
                <button class="nav-tab" onclick="switchTab('settings')" id="tab-settings">
                    <span>⚙️</span> الإعدادات
                </button>
            </div>
        </nav>

        <!-- Main Content Area -->
        <main class="main-content">
            
            <!-- Dashboard Section -->
            <section id="dashboard" class="content-section active">
                <div class="stats-row">
                    <div class="stat-card blue">
                        <div class="stat-header">
                            <div class="stat-icon">💊</div>
                            <span class="stat-label">الالتزام اليوم</span>
                        </div>
                        <div class="stat-value">85%</div>
                        <div class="stat-trend up">
                            <span>↑</span> 12% هذا الأسبوع
                        </div>
                    </div>
                    
                    <div class="stat-card green">
                        <div class="stat-header">
                            <div class="stat-icon">✅</div>
                            <span class="stat-label">المهام المنجزة</span>
                        </div>
                        <div class="stat-value">7/10</div>
                        <div class="stat-trend up">
                            <span>↑</span> 3 مهام جديدة
                        </div>
                    </div>
                    
                    <div class="stat-card orange">
                        <div class="stat-header">
                            <div class="stat-icon">⏰</div>
                            <span class="stat-label">التنبيهات القادمة</span>
                        </div>
                        <div class="stat-value">3</div>
                        <div class="stat-trend down">
                            <span>↓</span> خلال الساعة
                        </div>
                    </div>
                    
                    <div class="stat-card purple">
                        <div class="stat-header">
                            <div class="stat-icon">😊</div>
                            <span class="stat-label">تحسن الحالة</span>
                        </div>
                        <div class="stat-value">+2</div>
                        <div class="stat-trend up">
                            <span>↑</span> أفضل من الأسبوع الماضي
                        </div>
                    </div>
                </div>

                <div class="feature-grid">
                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon">💊</div>
                            <h3 class="feature-title">الأدوية والتنبيهات</h3>
                        </div>
                        <p class="feature-description">
                            تتبع جرعاتك اليومية واحصل على تنبيهات ذكية لم تفوت أي موعد.
                        </p>
                        <div class="feature-actions">
                            <button class="btn btn-primary" onclick="switchTab('patient')">إدارة الأدوية</button>
                            <button class="btn btn-secondary" onclick="openAddMedModal()">+ إضافة</button>
                        </div>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon red">📊</div>
                            <h3 class="feature-title">تتبع الأعراض</h3>
                        </div>
                        <p class="feature-description">
                            سجل الأعراض اليومية واحصل على تقارير مفصلة للطبيب المعالج.
                        </p>
                        <div class="feature-actions">
                            <button class="btn btn-primary" onclick="switchTab('patient')">سجل الآن</button>
                            <button class="btn btn-secondary">التقارير</button>
                        </div>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon green">✅</div>
                            <h3 class="feature-title">مهام الأسرة</h3>
                        </div>
                        <p class="feature-description">
                            وزع المهام بين أفراد العائلة وتابع إنجازها بسهولة.
                        </p>
                        <div class="feature-actions">
                            <button class="btn btn-primary" onclick="switchTab('caregiver')">المهام العائلية</button>
                            <button class="btn btn-secondary">إضافة مهمة</button>
                        </div>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon orange">💬</div>
                            <h3 class="feature-title">مجتمع الدعم</h3>
                        </div>
                        <p class="feature-description">
                            تواصل مع مرضى آخرين وشارك تجاربك في بيئة آمنة وداعمة.
                        </p>
                        <div class="feature-actions">
                            <button class="btn btn-primary" onclick="switchTab('community')">الدردشة</button>
                            <button class="btn btn-secondary">قصص النجاح</button>
                        </div>
                    </div>
                </div>

                <div class="chart-container mt-3">
                    <h3 class="form-section-title mb-3">نظرة عامة على صحتك الأسبوعية</h3>
                    <div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: center; justify-content: center;">
                        <div class="circle-chart">
                            <svg viewBox="0 0 200 200">
                                <circle cx="100" cy="100" r="90" class="circle-bg"/>
                                <circle cx="100" cy="100" r="90" class="circle-progress" id="healthCircle"/>
                            </svg>
                            <div class="circle-center-text">
                                <div class="circle-percent" id="healthPercent">78%</div>
                                <div class="circle-label">مؤشر الصحة العام</div>
                            </div>
                        </div>
                        <div class="bar-chart" id="weeklyChart">
                            <!-- Bars generated by JavaScript -->
                        </div>
                    </div>
                </div>

                <div class="feature-grid mt-3">
                    <div class="feature-card">
                        <h3 class="form-section-title">النشاط الأخير</h3>
                        <div style="display: flex; flex-direction: column; gap: 0.75rem;" id="activityFeed">
                            <!-- Activity items generated by JS -->
                        </div>
                    </div>
                    
                    <div class="feature-card">
                        <h3 class="form-section-title">نصيحة اليوم</h3>
                        <div class="tip-card" style="background: linear-gradient(135deg, #FFF7ED 0%, #FFEDD5 100%); border-left: 4px solid var(--accent); padding: 1.5rem; border-radius: var(--radius-lg);">
                            <h4 style="color: var(--accent); margin-bottom: 0.5rem; display: flex; align-items: center; gap: 0.5rem;">
                                💡 نصيحة صحية يومية
                            </h4>
                            <p style="line-height: 1.7;">تناول وجبات صغيرة ومتكررة بدلاً من 3 وجبات كبيرة، واشرب الماء بكميات كافية طوال اليوم للحفاظ على رطوبة الجسم.</p>
                        </div>
                        <button class="btn btn-secondary w-full mt-3" onclick="showNextTip()">🔄 نصيحة أخرى</button>
                    </div>
                </div>
            </section>

            <!-- Patient Section -->
            <section id="patient" class="content-section">
                <div class="form-container">
                    <h3 class="form-section-title">📋 تسجيل الأعراض اليومي</h3>
                    
                    <div class="form-grid">
                        <div class="form-group">
                            <label class="form-label">درجة الحرارة</label>
                            <input type="number" class="form-input" placeholder="°C" value="36.8" step="0.1">
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">مستوى الألم (1-10)</label>
                            <input type="range" class="range-slider" min="1" max="10" value="3" onchange="updateSliderValue(this)">
                            <div class="range-value"><span id="painValue">3</span>/10</div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">مستوى الغثيان (1-10)</label>
                            <input type="range" class="range-slider" min="1" max="10" value="2" onchange="updateSliderValue(this)">
                            <div class="range-value"><span id="nauseaValue">2</span>/10</div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">مستوى التعب (1-10)</label>
                            <input type="range" class="range-slider" min="1" max="10" value="5" onchange="updateSliderValue(this)">
                            <div class="range-value"><span id="fatigueValue">5</span>/10</div>
                        </div>
                    </div>

                    <div class="form-group mb-3">
                        <label class="form-label">حالة المزاج</label>
                        <div class="emotion-picker">
                            <button class="emotion-btn" onclick="selectEmotion(this)">😭</button>
                            <button class="emotion-btn" onclick="selectEmotion(this)">☹️</button>
                            <button class="emotion-btn selected" onclick="selectEmotion(this)">😐</button>
                            <button class="emotion-btn" onclick="selectEmotion(this)">🙂</button>
                            <button class="emotion-btn" onclick="selectEmotion(this)">😊</button>
                        </div>
                    </div>

                    <div class="form-group mb-3">
                        <label class="form-label">ملاحظات إضافية</label>
                        <textarea class="form-input" rows="3" placeholder="اكتب أي أعراض أو ملاحظات إضافية هنا..."></textarea>
                    </div>

                    <button class="btn btn-primary w-full" onclick="saveSymptoms()" style="padding: 1rem;">
                        ✅ حفظ وتأكيد التسجيل
                    </button>
                </div>

                <div class="feature-grid">
                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon">💊</div>
                            <h3 class="feature-title">جدول الأدوية</h3>
                        </div>
                        
                        <div class="medication-item">
                            <div class="med-info">
                                <div class="med-name">باراسيتامول 500mg</div>
                                <div class="med-dose">قرص واحد عند الحاجة للألم</div>
                            </div>
                            <span class="med-time-badge">🕐 08:00 ص</span>
                            <div class="med-status taken"></div>
                        </div>

                        <div class="medication-item">
                            <div class="med-info">
                                <div class="med-name">فيتامين د 1000IU</div>
                                <div class="med-dose">جرعة واحدة يومياً</div>
                            </div>
                            <span class="med-time-badge">🕐 12:00 م</span>
                            <div class="med-status missed"></div>
                        </div>

                        <div class="medication-item">
                            <div class="med-info">
                                <div class="med-name">مضاد غثيان</div>
                                <div class="med-dose">قبل الوجبات الرئيسية</div>
                            </div>
                            <span class="med-time-badge">🕐 02:00 م</span>
                            <div class="med-status"></div>
                        </div>

                        <div class="medication-item">
                            <div class="med-info">
                                <div class="med-name">أوميغا 3</div>
                                <div class="med-dose">كبسولة واحدة</div>
                            </div>
                            <span class="med-time-badge">🕐 08:00 م</span>
                            <div class="med-status"></div>
                        </div>

                        <button class="btn btn-primary w-full mt-3" onclick="openAddMedModal()">
                            + إضافة دواء جديد
                        </button>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon green">📈</div>
                            <h3 class="feature-title">السجل الصحي</h3>
                        </div>
                        <div class="feature-description">
                            شاهد تطور حالتك الصحية عبر الزمن مع رسوم بيانية تفاعلية وتقارير جاهزة للطبيب.
                        </div>
                        <div class="chart-container" style="margin-bottom: 1rem; padding: 1rem;">
                            <h4 style="margin-bottom: 1rem; font-size: var(--font-base);">تطور الأعراض هذا الأسبوع</h4>
                            <div style="height: 150px; display: flex; align-items: flex-end; gap: 8px; padding-bottom: 8px; border-bottom: 1px solid var(--border);" id="symptomTrendChart">
                                <!-- Chart bars -->
                            </div>
                        </div>
                        <button class="btn btn-secondary w-full" onclick="generateReport()">
                            📄 توليد تقرير طبي PDF
                        </button>
                        <button class="btn btn-primary w-full mt-1" onclick="shareWithDoctor()">
                            🔗 مشاركة مع الطبيب
                        </button>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon orange">💡</div>
                        <h3 class="feature-title">نصائح للعناية الذاتية</h3>
                    </div>
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1rem;" id="selfCareTips">
                        <!-- Tips will be populated by JS -->
                    </div>
                </div>
            </section>

            <!-- Caregiver Section -->
            <section id="caregiver" class="content-section">
                <div class="feature-grid">
                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon green">✅</div>
                            <h3 class="feature-title">جدول المهام العائلية</h3>
                        </div>
                        
                        <div style="position: relative; margin-bottom: 1rem;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                                <span class="stat-label">إنجاز المهام</span>
                                <span class="stat-value" style="font-size: var(--font-lg);">60%</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: 60%;"></div>
                            </div>
                        </div>

                        <div id="familyTasks">
                            <!-- Tasks generated by JS -->
                        </div>

                        <button class="btn btn-primary w-full mt-3" onclick="openTaskModal()">
                            + إضافة مهمة جديدة
                        </button>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon purple">🧠</div>
                            <h3 class="feature-title">الدعم النفسي للرعاة</h3>
                        </div>
                        <p class="feature-description">
                            رعاية مقدم الرعاية مهمة بنفس أهمية رعاية المريض. نقدم لك أدوات للاسترخاء وإدارة التوتر.
                        </p>
                        
                        <div class="form-container" style="padding: 1.5rem; margin-bottom: 1rem;">
                            <h4 style="margin-bottom: 1rem;">🌿 تمارين التنفس السريع</h4>
                            <div style="text-align: center; padding: 2rem; background: linear-gradient(135deg, #ECFDF5 0%, #D1FAE5 100%); border-radius: var(--radius-lg);">
                                <div style="font-size: 4rem;" id="breathingCircle">🫁</div>
                                <p style="margin-top: 1rem; font-weight: 600;" id="breathingText">جاهز للتنفس؟</p>
                                <button class="btn btn-success" onclick="startBreathingExercise()" style="margin-top: 1rem;">ابدأ الجلسة</button>
                            </div>
                        </div>

                        <div class="form-container" style="padding: 1.5rem;">
                            <h4 style="margin-bottom: 1rem;">📚 مقالات للدعم</h4>
                            <ul style="list-style: none; display: flex; flex-direction: column; gap: 0.75rem;">
                                <li style="background: var(--surface-hover); padding: 1rem; border-radius: var(--radius-md); display: flex; align-items: center; gap: 0.75rem;">
                                    <span>📖</span>
                                    <div>
                                        <strong>كيفية إدارة التوتر</strong>
                                        <div style="color: var(--text-secondary); font-size: var(--font-sm);">دليل عملي لمقدمي الرعاية</div>
                                    </div>
                                </li>
                                <li style="background: var(--surface-hover); padding: 1rem; border-radius: var(--radius-md); display: flex; align-items: center; gap: 0.75rem;">
                                    <span>💪</span>
                                    <div>
                                        <strong>العناية بنفسك أولاً</strong>
                                        <div style="color: var(--text-secondary); font-size: var(--font-sm);">لماذا مهم لراحتك أنت أيضاً</div>
                                    </div>
                                </li>
                                <li style="background: var(--surface-hover); padding: 1rem; border-radius: var(--radius-md); display: flex; align-items: center; gap: 0.75rem;">
                                    <span>🤝</span>
                                    <div>
                                        <strong>الدعم العائلي الجماعي</strong>
                                        <div style="color: var(--text-secondary); font-size: var(--font-sm);">كيف نساعد بعضنا البعض</div>
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon orange">📘</div>
                            <h3 class="feature-title">دليل الإرشاد العملي</h3>
                        </div>
                        
                        <div class="tip-card" style="margin-bottom: 1rem;">
                            <h4>💬 كيف أتحدث مع المريض؟</h4>
                            <p>استخدم عبارات إيجابية مثل "أنا هنا لدعمك" و"نحن في هذه الرحلة معاً"، تجنب المقارنات بأشخاص آخرين.</p>
                        </div>
                        
                        <div class="tip-card" style="margin-bottom: 1rem;">
                            <h4>😔 التعامل مع التقلبات المزاجية</h4>
                            <p>استمع دون حكم، اعترف بمشاعره، لا تحاول "حل" الموقف فوراً، فقط كن موجوداً في الوقت المناسب.</p>
                        </div>
                        
                        <div class="tip-card">
                            <h4>⏰ متى أطلب المساعدة المهنية؟</h4>
                            <p>إذا استمرت الأعراض لأسبوعين أو أكثر: الاكتئاب الشديد، القلق المفرط، تغييرات في النوم أو الشهية.</p>
                        </div>

                        <button class="btn btn-primary w-full mt-3" onclick="downloadGuide()">
                            📥 تحميل الدليل الكامل
                        </button>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon blue">☎️</div>
                            <h3 class="feature-title">خطوط المساعدة السريعة</h3>
                        </div>
                        <div class="doctor-card" style="margin-bottom: 0.75rem;">
                            <div class="doctor-avatar" style="width: 48px; height: 48px; font-size: 1.25rem;">📞</div>
                            <div class="doctor-info">
                                <div class="doctor-name">خط الطوارئ الطبي</div>
                                <div class="doctor-specialty">متاح 24/7 - طوارئ فورية</div>
                            </div>
                            <button class="btn btn-primary" onclick="callEmergency()">اتصال</button>
                        </div>
                        <div class="doctor-card" style="margin-bottom: 0.75rem;">
                            <div class="doctor-avatar" style="background: linear-gradient(135deg, #F59E0B, #FB923C);">💬</div>
                            <div class="doctor-info">
                                <div class="doctor-name">مساعدة نفسية</div>
                                <div class="doctor-specialty">أخصائيون متطوعون</div>
                            </div>
                            <button class="btn btn-secondary" onclick="chatWithHelper()">تواصل الآن</button>
                        </div>
                        <div class="doctor-card">
                            <div class="doctor-avatar" style="background: linear-gradient(135deg, #10B981, #059669);">🚑</div>
                            <div class="doctor-info">
                                <div class="doctor-name">خدمة المواصلات الطبية</div>
                                <div class="doctor-specialty">للذهاب للمواعيد الطبية</div>
                            </div>
                            <button class="btn btn-success" onclick="requestTransport()">طلب خدمة</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Community Section -->
            <section id="community" class="content-section">
                <div class="feature-card">
                    <div class="feature-card-header">
                        <div class="feature-icon">🌟</div>
                        <h3 class="feature-title">قصص الناجين والمبدعين</h3>
                    </div>
                    <p class="feature-description">
                        قصص ملهمة من أشخاص تجاوزوا التحديات بنجاح وقد يمنحوك الأمل والقوة.
                    </p>
                </div>

                <div id="storiesContainer">
                    <!-- Stories generated by JavaScript -->
                </div>

                <div class="feature-grid mt-3">
                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon purple">💬</div>
                            <h3 class="feature-title">غرفة الدردشة الآمنة</h3>
                        </div>
                        <div class="chat-container" style="height: 400px;">
                            <div class="chat-header">
                                <span>💬 غرفة الدعم النفسي</span>
                                <div class="chat-status">
                                    <span class="status-dot"></span>
                                    <span>متواجدون: 47</span>
                                </div>
                            </div>
                            <div class="chat-messages" id="supportChat">
                                <!-- Messages -->
                            </div>
                            <div class="chat-input-area">
                                <input type="text" class="chat-input" placeholder="اكتب رسالتك..." id="chatInput">
                                <button class="send-btn" onclick="sendSupportMessage()">➤</button>
                            </div>
                        </div>
                    </div>

                    <div class="feature-card">
                        <div class="feature-card-header">
                            <div class="feature-icon green">❓</div>
                            <h3 class="feature-title">اسأل أطباء متطوعين</h3>
                        </div>
                        
                        <div id="doctorsList">
                            <!-- Doctors -->
                        </div>

                        <div class="form-container" style="padding: 1.5rem; margin-top: 1rem;">
                            <h4 style="margin-bottom: 1rem;">❓ طرح سؤال عام</h4>
                            <textarea class="form-input" rows="4" placeholder="اكتب سؤالك هنا وسيتم الإجابة عليه من قبل فريق الأطباء المتطوعين..."></textarea>
                            <button class="btn btn-primary w-full" onclick="submitQuestion()">
                                إرسال للسؤال
                            </button>
                        </div>

                        <div class="form-container" style="padding: 1.5rem;">
                            <h4 style="margin-bottom: 1rem;">📊 الأسئلة الأكثر شيوعاً</h4>
                            <div style="display: flex; flex-direction: column; gap: 0.75rem;" id="faqList">
                                <!-- FAQs -->
                            </div>
                        </div>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon orange">📢</div>
                        <h3 class="feature-title">آخر النشاطات المجتمعية</h3>
                    </div>
                    <div style="display: flex; flex-direction: column; gap: 0.75rem;" id="activityFeedCommunity">
                        <!-- Activity items -->
                    </div>
                </div>
            </section>

            <!-- Analytics Section -->
            <section id="analytics" class="content-section">
                <div class="feature-card">
                    <div class="feature-card-header">
                        <div class="feature-icon">📈</div>
                        <h3 class="feature-title">التقارير والتحليلات الشاملة</h3>
                    </div>
                    <p class="feature-description">
                        تحليل شامل للبيانات الصحية لمساعدتك والطبيب في اتخاذ القرارات الأفضل.
                    </p>
                </div>

                <div class="feature-grid">
                    <div class="feature-card">
                        <h3 class="form-section-title">الصحة العامة</h3>
                        <div class="chart-container" style="padding: 1rem; margin-bottom: 1rem;">
                            <h4 style="margin-bottom: 1rem; font-size: var(--font-sm);">مؤشر الصحة (آخر 30 يوم)</h4>
                            <div style="height: 200px; display: flex; align-items: flex-end; gap: 4px;" id="overallHealthChart">
                                <!-- Chart -->
                            </div>
                        </div>
                    </div>

                    <div class="feature-card">
                        <h3 class="form-section-title">الأعراض حسب النوع</h3>
                        <div class="chart-container" style="padding: 1rem; margin-bottom: 1rem;">
                            <h4 style="margin-bottom: 1rem; font-size: var(--font-sm);">معدل ظهور الأعراض</h4>
                            <div style="display: flex; align-items: center; gap: 2rem; justify-content: center; height: 200px;" id="symptomsPieChart">
                                <!-- Pie chart simulation -->
                            </div>
                        </div>
                    </div>

                    <div class="feature-card">
                        <h3 class="form-section-title">التزام الأدوية</h3>
                        <div class="chart-container" style="padding: 1rem; margin-bottom: 1rem;">
                            <h4 style="margin-bottom: 1rem; font-size: var(--font-sm);">نسبة الالتزام بالأدوية</h4>
                            <div style="display: flex; align-items: flex-end; gap: 1rem; height: 200px;" id="medicationAdherenceChart">
                                <!-- Adherence chart -->
                            </div>
                        </div>
                    </div>

                    <div class="feature-card">
                        <h3 class="form-section-title">التوزيع الزمني للأعراض</h3>
                        <div class="chart-container" style="padding: 1rem; margin-bottom: 1rem;">
                            <h4 style="margin-bottom: 1rem; font-size: var(--font-sm);">متى تظهر الأعراض غالباً؟</h4>
                            <div style="display: flex; align-items: flex-end; gap: 8px; height: 200px; padding-bottom: 8px; border-bottom: 1px solid var(--border);" id="hourlyChart">
                                <!-- Hourly chart -->
                            </div>
                        </div>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon blue">📄</div>
                        <h3 class="feature-title">تحميل التقارير الكاملة</h3>
                    </div>
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem;" id="reportOptions">
                        <!-- Report options -->
                    </div>
                </div>
            </section>

            <!-- Settings Section -->
            <section id="settings" class="content-section">
                <div class="feature-card">
                    <div class="feature-card-header">
                        <div class="feature-icon">⚙️</div>
                        <h3 class="feature-title">إعدادات الحساب</h3>
                    </div>
                    
                    <div class="form-grid">
                        <div class="form-group">
                            <label class="form-label">الاسم الكامل</label>
                            <input type="text" class="form-input" value="محمد أحمد" id="userName">
                        </div>
                        <div class="form-group">
                            <label class="form-label">البريد الإلكتروني</label>
                            <input type="email" class="form-input" value="ahmed@example.com" id="userEmail">
                        </div>
                        <div class="form-group">
                            <label class="form-label">رقم الهاتف</label>
                            <input type="tel" class="form-input" value="+966 5X XXX XX XX">
                        </div>
                        <div class="form-group">
                            <label class="form-label">تاريخ الميلاد</label>
                            <input type="date" class="form-input">
                        </div>
                    </div>

                    <button class="btn btn-primary" onclick="saveSettings()">حفظ التعديلات</button>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon purple">🔔</div>
                        <h3 class="feature-title">إعدادات التنبيهات</h3>
                    </div>
                    
                    <div style="display: flex; flex-direction: column; gap: 1rem;" class="mb-3">
                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 1rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                            <div>
                                <strong>تنبيهات الأدوية</strong>
                                <div style="color: var(--text-secondary); font-size: var(--font-sm);">تذكير بمواعيد الجرعات</div>
                            </div>
                            <label class="switch">
                                <input type="checkbox" checked id="medToggle" onchange="toggleSetting('medToggle', this)">
                                <span class="slider"></span>
                            </label>
                        </div>

                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 1rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                            <div>
                                <strong>تنبيهات المواعيد</strong>
                                <div style="color: var(--text-secondary); font-size: var(--font-sm);">تذكير بالمواعيد الطبية</div>
                            </div>
                            <label class="switch">
                                <input type="checkbox" checked id="appointToggle" onchange="toggleSetting('appointToggle', this)">
                                <span class="slider"></span>
                            </label>
                        </div>

                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 1rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                            <div>
                                <strong>تنبيهات المجتمع</strong>
                                <div style="color: var(--text-secondary); font-size: var(--font-sm);">رسائل جديدة ونشاطات</div>
                            </div>
                            <label class="switch">
                                <input type="checkbox" id="communityToggle" onchange="toggleSetting('communityToggle', this)">
                                <span class="slider"></span>
                            </label>
                        </div>

                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 1rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                            <div>
                                <strong>نسخ احتياطي تلقائي</strong>
                                <div style="color: var(--text-secondary); font-size: var(--font-sm);">حفظ البيانات على السحابة</div>
                            </div>
                            <label class="switch">
                                <input type="checkbox" checked id="backupToggle" onchange="toggleSetting('backupToggle', this)">
                                <span class="slider"></span>
                            </label>
                        </div>
                    </div>

                    <div class="form-container" style="padding: 1rem;">
                        <h4 style="margin-bottom: 1rem;">⏰ توقيت التنبيهات</h4>
                        <div class="form-grid">
                            <div class="form-group">
                                <label class="form-label">تكرار تنبيهات الأدوية</label>
                                <select class="form-select form-input" id="medFreq">
                                    <option value="daily">كل يوم</option>
                                    <option value="twice">مرتين يومياً</option>
                                    <option value="custom">مخصص</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label class="form-label">وقت التنبيه الأول</label>
                                <input type="time" class="form-input" value="07:30">
                            </div>
                            <div class="form-group">
                                <label class="form-label">وقت التنبيه الثاني</label>
                                <input type="time" class="form-input" value="19:30">
                            </div>
                        </div>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon red">🔒</div>
                        <h3 class="feature-title">الأمان والخصوصية</h3>
                    </div>
                    
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem;">
                        <button class="btn btn-secondary w-full" onclick="changePassword()">
                            🔄 تغيير كلمة المرور
                        </button>
                        <button class="btn btn-secondary w-full" onclick="enableBiometric()">
                            🔓 تمكين البصمة/الوجه
                        </button>
                        <button class="btn btn-secondary w-full" onclick="exportData()">
                            📤 تصدير البيانات
                        </button>
                        <button class="btn btn-danger w-full" onclick="deleteAccount()">
                            🗑️ حذف الحساب
                        </button>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon orange">🌗</div>
                        <h3 class="feature-title">المظهر</h3>
                    </div>
                    
                    <div style="display: flex; gap: 1rem; flex-wrap: wrap;">
                        <button class="btn btn-primary" id="themeLight" onclick="setTheme('light')">☀️ الوضع الفاتح</button>
                        <button class="btn btn-secondary" id="themeDark" onclick="setTheme('dark')">🌙 الوضع الداكن</button>
                        <button class="btn btn-secondary" id="themeSystem" onclick="setTheme('system')">🖥️ النظام الافتراضي</button>
                    </div>
                </div>

                <div class="feature-card mt-3">
                    <div class="feature-card-header">
                        <div class="feature-icon blue">ℹ️</div>
                        <h3 class="feature-title">حول التطبيق</h3>
                    </div>
                    <div style="text-align: center; padding: 2rem;">
                        <div style="font-size: 4rem;">🏥</div>
                        <h4 style="margin: 1rem 0;">Health Companion Pro</h4>
                        <p style="color: var(--text-secondary);">الإصدار: 2.0.0</p>
                        <p style="color: var(--text-secondary);">بناء: 2024.01.15</p>
                        <button class="btn btn-secondary mt-3" onclick="checkUpdates()">
                            🔍 التحقق من التحديثات
                        </button>
                    </div>
                </div>
            </section>

        </main>

        <!-- Floating Action Buttons -->
        <button class="fab fab-add" onclick="quickActions()" title="إجراءات سريعة">+</button>

        <!-- Toast Container -->
        <div class="toast-container" id="toastContainer"></div>

        <!-- Footer -->
        <footer class="app-footer">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>Health Companion</h4>
                    <p style="color: var(--text-secondary); font-size: var(--font-sm);">
                        منصة شاملة لدعم المرضى ومقدمي الرعاية في رحلتهم العلاجية.
                    </p>
                </div>
                <div class="footer-section">
                    <h4>روابط سريعة</h4>
                    <ul class="footer-links">
                        <li><a href="#" onclick="switchTab('dashboard')">لوحة القيادة</a></li>
                        <li><a href="#" onclick="switchTab('patient')">قسم المريض</a></li>
                        <li><a href="#" onclick="switchTab('caregiver')">قسم الرعاية</a></li>
                        <li><a href="#" onclick="switchTab('community')">المجتمع</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>المساعدة</h4>
                    <ul class="footer-links">
                        <li><a href="#"> مركز المساعدة</a></li>
                        <li><a href="#"> اتصل بنا</a></li>
                        <li><a href="#"> أسئلة شائعة</a></li>
                        <li><a href="#"> سياسة الخصوصية</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>تابعنا</h4>
                    <div style="display: flex; gap: 1rem;">
                        <a href="#" style="font-size: 1.5rem;">📘</a>
                        <a href="#" style="font-size: 1.5rem;">📷</a>
                        <a href="#" style="font-size: 1.5rem;">🐦</a>
                        <a href="#" style="font-size: 1.5rem;">▶️</a>
                    </div>
                </div>
            </div>
            <div class="footer-bottom">
                <p>© 2024 Health Companion Pro. جميع الحقوق محفوظة ❤️</p>
                <p style="margin-top: 0.5rem; font-size: var(--font-xs);">تم التصميم بحب لمساندة المرضى ومقدمي الرعاية</p>
            </div>
        </footer>

    </div>

    <!-- Modals -->
    <div class="modal-overlay" id="medModal">
        <div class="modal">
            <div class="modal-header">
                <h3 class="modal-title">إضافة دواء جديد</h3>
                <button class="close-modal" onclick="closeModal('medModal')">×</button>
            </div>
            <div class="form-group">
                <label class="form-label">اسم الدواء</label>
                <input type="text" class="form-input" id="medName" placeholder="مثال: باراسيتامول">
            </div>
            <div class="form-group mt-2">
                <label class="form-label">الجرعة</label>
                <input type="text" class="form-input" id="medDose" placeholder="مثال: 500mg">
            </div>
            <div class="form-group mt-2">
                <label class="form-label">التوقيت</label>
                <input type="time" class="form-input" id="medTime">
            </div>
            <div class="form-group mt-2">
                <label class="form-label">التكرار</label>
                <select class="form-select form-input" id="medFreq">
                    <option value="daily">يوماً</option>
                    <option value="twice">مرتين يومياً</option>
                    <option value="thrice">ثلاث مرات يومياً</option>
                    <option value="custom">حسب الحاجة</option>
                </select>
            </div>
            <button class="btn btn-primary w-full mt-3" onclick="addMedication()">حفظ الدواء</button>
        </div>
    </div>

    <div class="modal-overlay" id="taskModal">
        <div class="modal">
            <div class="modal-header">
                <h3 class="modal-title">إضافة مهمة جديدة</h3>
                <button class="close-modal" onclick="closeModal('taskModal')">×</button>
            </div>
            <div class="form-group">
                <label class="form-label">اسم المهمة</label>
                <input type="text" class="form-input" id="taskName" placeholder="مثال: زيارة الصيدلية">
            </div>
            <div class="form-group mt-2">
                <label class="form-label">المسؤول</label>
                <select class="form-select form-input" id="taskAssignee">
                    <option value="">اختر المسؤول...</option>
                    <option value="Ahmed">أحمد</option>
                    <option value="Fatima">فاطمة</option>
                    <option value="Mom">الأم</option>
                    <option value="Brother">الأخ</option>
                    <option value="Sister">الأخت</option>
                </select>
            </div>
            <div class="form-group mt-2">
                <label class="form-label">الأولوية</label>
                <select class="form-select form-input" id="taskPriority">
                    <option value="high">عالية</option>
                    <option value="medium" selected">متوسطة</option>
                    <option value="low">منخفضة</option>
                </select>
            </div>
            <div class="form-group mt-2">
                <label class="form-label">الموعد النهائي</label>
                <input type="datetime-local" class="form-input" id="taskDue">
            </div>
            <button class="btn btn-primary w-full mt-3" onclick="addTask()">حفظ المهمة</button>
        </div>
    </div>

    <script>
        // ============================================
        // STATE MANAGEMENT
        // ============================================
        const AppState = {
            currentTab: 'dashboard',
            tasks: [
                { id: 1, name: 'زيارة الصيدلية', assignee: 'أحمد', priority: 'high', completed: false },
                { id: 2, name: 'مرافقة الموعد الطبي', assignee: 'فاطمة', priority: 'high', completed: true },
                { id: 3, name: 'إعداد الوجبات', assignee: 'الأم', priority: 'medium', completed: false },
                { id: 4, name: 'المساعدة في الحركة', assignee: 'الأخ', priority: 'low', completed: false },
                { id: 5, name: 'تشغيل الهواء المضغوط', assignee: 'الأخت', priority: 'low', completed: false }
            ],
            medications: [],
            symptoms: [],
            stories: [
                {
                    author: 'سارة محمد',
                    date: '2024-01-10',
                    avatar: 'س',
                    experience: 'سرطان الثدي',
                    recoveryYear: 2022,
                    years: 3,
                    story: 'في البداية كنت خائفة جداً، لكن كل يوم مر كان يمنحني قوة أكبر. تذكرت دائماً لماذا كنت أحارب. لأهلي، لأطفالي، لحياة جديدة. اليوم أنا هنا وأقول لكم: يمكنكم أن تفعلوا ذلك أيضاً!'
                },
                {
                    author: 'أحمد علي',
                    date: '2024-01-08',
                    avatar: 'ع',
                    experience: 'سرطانات الدم',
                    recoveryYear: 2021,
                    years: 2.5,
                    story: 'العلاج الكيميائي كان أصعب جزء، لكن الدعم العائلي والأصدقاء جعل الأمر قابلاً للتحمّل. لا تخفوا طلب المساعدة، فهذا ليس ضعفاً بل قوة.'
                },
                {
                    author: 'نورة عبد الله',
                    date: '2024-01-05',
                    avatar: 'ن',
                    experience: 'التهابات مزمنة',
                    recoveryYear: 2023,
                    years: 1,
                    story: 'كانت الرحلة طويلة وصعبة، لكن الصبر والثقة بالله هي المفتاح. لا تستسلموا أبداً، فالأيام تتغير والشفاء قريب إن شاء الله.'
                }
            ],
            doctors: [
                { name: 'د. منى أحمد', specialty: 'أخصائية الأورام', status: 'online', msg: 'الغثيوم شائع، جربي الزنجبيل' },
                { name: 'د. خالد عمر', specialty: 'أخصائي تغذية', status: 'busy', msg: 'الحفاظ على وزن صحي مهم' },
                { name: 'د. سعاد حسين', specialty: 'طبية نفسية', status: 'online', msg: 'الدعم النفسي مهم جداً' }
            ],
            activity: []
        };

        // ============================================
        // INITIALIZATION
        // ============================================
        document.addEventListener('DOMContentLoaded', () => {
            initializeApp();
        });

        function initializeApp() {
            // Load from storage if available
            loadFromStorage();
            
            // Initial render
            renderAll();
            
            // Start notifications loop
            startNotifications();
        }

        function loadFromStorage() {
            try {
                const saved = localStorage.getItem('healthCompanionData');
                if (saved) {
                    const parsed = JSON.parse(saved);
                    Object.assign(AppState, parsed);
                }
            } catch (e) {
                console.log('No saved data found');
            }
        }

        function saveToStorage() {
            try {
                localStorage.setItem('healthCompanionData', JSON.stringify(AppState));
            } catch (e) {
                console.log('Could not save to storage');
            }
        }

        function renderAll() {
            renderTasks();
            renderStories();
            renderDoctors();
            renderFAQs();
            renderActivityFeed();
            renderWeeklyChart();
            renderSymptomTrend();
            renderOverallHealth();
            renderHourlyChart();
            renderReportOptions();
            updateNavigation();
        }

        // ============================================
        // NAVIGATION
        // ============================================
        function switchTab(tabId) {
            // Hide all sections
            document.querySelectorAll('.content-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active from all nav buttons
            document.querySelectorAll('.nav-tab').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            const targetSection = document.getElementById(tabId);
            if (targetSection) {
                targetSection.classList.add('active');
                AppState.currentTab = tabId;
                
                // Scroll to top
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
            
            // Update nav button
            const targetNav = document.getElementById(`tab-${tabId}`);
            if (targetNav) {
                targetNav.classList.add('active');
            }
            
            // Save current tab
            sessionStorage.setItem('lastTab', tabId);
        }

        function updateNavigation() {
            // Check previous tab
            const lastTab = sessionStorage.getItem('lastTab');
            if (lastTab && lastTab !== AppState.currentTab) {
                switchTab(lastTab);
            }
        }

        // ============================================
        // TASK MANAGEMENT
        // ============================================
        function renderTasks() {
            const container = document.getElementById('familyTasks');
            if (!container) return;
            
            container.innerHTML = AppState.tasks.map(task => `
                <div class="task-item ${task.completed ? 'completed' : ''}">
                    <div class="task-checkbox ${task.completed ? 'checked' : ''}" 
                         onclick="toggleTask(${task.id})">
                        ${task.completed ? '✓' : ''}
                    </div>
                    <div class="task-details">
                        <div class="task-name">${task.name}</div>
                        <div class="task-assignee">
                            <div class="task-avatar">${getFirstLetter(task.assignee)}</div>
                            <span>${task.assignee}</span>
                        </div>
                    </div>
                    <span class="task-priority ${task.priority}">${getPriorityText(task.priority)}</span>
                </div>
            `).join('');
        }

        function toggleTask(id) {
            const task = AppState.tasks.find(t => t.id === id);
            if (task) {
                task.completed = !task.completed;
                showToast(task.completed ? '✅ تم إنهاء المهمة' : '📝 أعيد تفعيل المهمة', 'success');
                renderTasks();
                saveToStorage();
            }
        }

        function openTaskModal() {
            document.getElementById('taskModal').classList.add('active');
        }

        function addTask() {
            const name = document.getElementById('taskName').value.trim();
            const assignee = document.getElementById('taskAssignee').value;
            const priority = document.getElementById('taskPriority').value;
            const dueDate = document.getElementById('taskDue').value;
            
            if (!name || !assignee) {
                showToast('⚠️ يرجى تعبئة الحقول المطلوبة', 'error');
                return;
            }
            
            const newTask = {
                id: Date.now(),
                name,
                assignee,
                priority,
                completed: false,
                dueDate
            };
            
            AppState.tasks.push(newTask);
            closeModal('taskModal');
            showToast('✅ تم إضافة المهمة بنجاح', 'success');
            renderTasks();
            saveToStorage();
        }

        // ============================================
        // MEDICATION MANAGEMENT
        // ============================================
        function renderMeds() {
            const medsContainer = document.querySelectorAll('.medication-item');
            // Render can be done dynamically
            
            // For now, we'll keep hardcoded medication items
        }

        function openAddMedModal() {
            document.getElementById('medModal').classList.add('active');
        }

        function addMedication() {
            const name = document.getElementById('medName').value.trim();
            const dose = document.getElementById('medDose').value.trim();
            const time = document.getElementById('medTime').value;
            const freq = document.getElementById('medFreq').value;
            
            if (!name || !dose || !time) {
                showToast('⚠️ يرجى تعبئة جميع الحقول', 'error');
                return;
            }
            
            const med = { name, dose, time, freq };
            AppState.medications.push(med);
            
            closeModal('medModal');
            showToast('✅ تم إضافة الدواء بنجاح', 'success');
            
            // Reset form
            document.getElementById('medName').value = '';
            document.getElementById('medDose').value = '';
            document.getElementById('medTime').value = '';
            
            // Refresh visualization would go here
        }

        // ============================================
        // SYMPTOM TRACKING
        // ============================================
        function updateSliderValue(slider) {
            const display = slider.nextElementSibling.querySelector('span');
            if (display) {
                display.textContent = slider.value;
            }
        }

        function selectEmotion(btn) {
            document.querySelectorAll('.emotion-btn').forEach(b => b.classList.remove('selected'));
            btn.classList.add('selected');
        }

        function saveSymptoms() {
            showToast('✅ تم حفظ الأعراض بنجاح', 'success');
            
            // Simulate saving to history
            const today = new Date().toISOString().split('T')[0];
            AppState.symptoms.push({
                date: today,
                pain: parseInt(document.querySelector('[onchange*="painValue"]').value) || 5,
                nausea: 2,
                fatigue: 5,
                mood: 'neutral'
            });
            
            saveToStorage();
        }

        // ============================================
        // COMMUNITY & STORIES
        // ============================================
        function renderStories() {
            const container = document.getElementById('storiesContainer');
            if (!container) return;
            
            container.innerHTML = AppState.stories.map((story, index) => `
                <div class="story-card" style="animation-delay: ${index * 0.1}s">
                    <div class="story-header">
                        <div class="story-avatar" style="background: linear-gradient(135deg, ${getRandomGradient(index)});">
                            ${story.avatar}
                        </div>
                        <div class="story-meta">
                            <div class="story-author">${story.author}</div>
                            <div class="story-date">
                                📅 ${story.date} | ⭐ ${story.experience} | 🎯 تعافت ${story.years} سنوات
                            </div>
                        </div>
                    </div>
                    <div class="story-content">
                        "${story.story}"
                    </div>
                    <div class="story-footer">
                        <div class="story-stats">
                            <span class="story-stat">❤️ ${47 + index * 10}</span>
                            <span class="story-stat">💬 ${12 + index * 5}</span>
                            <span class="story-stat">👁️ ${230 + index * 50}</span>
                        </div>
                        <button class="btn btn-primary" onclick="shareStory('${story.author}')">مشاركة</button>
                    </div>
                </div>
            `).join('');
        }

        function getRandomGradient(index) {
            const gradients = ['var(--primary)', '#F59E0B', '#10B981', '#8B5CF6'];
            return gradients[index % gradients.length];
        }

        function shareStory(author) {
            showToast(`🔗 رابط قصة ${author} تم نسخه`, 'success');
        }

        // ============================================
        // DOCTORS & Q&A
        // ============================================
        function renderDoctors() {
            const container = document.getElementById('doctorsList');
            if (!container) return;
            
            container.innerHTML = AppState.doctors.map(doc => `
                <div class="doctor-card">
                    <div class="doctor-avatar">
                        ${doc.name.charAt(1)}${doc.name.charAt(3)}
                    </div>
                    <div class="doctor-info">
                        <div class="doctor-name">${doc.name}</div>
                        <div class="doctor-specialty">${doc.specialty}</div>
                    </div>
                    <div class="doctor-status">
                        <span class="${doc.status === 'online' ? 'status-online' : 'status-busy'}">●</span>
                        <span style="font-size: var(--font-sm);">${doc.status === 'online' ? 'متاح الآن' : 'مشغول'}</span>
                    </div>
                </div>
            `).join('');
        }

        function renderFAQs() {
            const faqs = [
                { q: 'كيف أتعامل مع الغثيان بعد الكيماوي؟', a: 'استخدمي الزنجبيل والنعناع، تناولي وجبات صغيرة' },
                { q: 'ما هو أفضل نظام غذائي أثناء العلاج؟', a: 'بروتين كافٍ، خضروات ملونة، ماء بكثرة' },
                { q: 'كيف أعالج تقرحات الفم؟', a: 'اشطفي بخلطة الماء والملح، تجنب الطعام الحار' },
                { q: 'متى يجب الاتصال بالطبيب؟', a: 'ارتفاع حرارة >38 درجة، ألم شديد، قيء مستمر' }
            ];
            
            const container = document.getElementById('faqList');
            if (!container) return;
            
            container.innerHTML = faqs.map((faq, i) => `
                <details style="background: var(--surface-hover); padding: 1rem; border-radius: var(--radius-md);">
                    <summary style="font-weight: 600; cursor: pointer; color: var(--text-primary);">
                        ${faq.q}
                    </summary>
                    <p style="margin-top: 0.5rem; color: var(--text-secondary);">${faq.a}</p>
                </details>
            `).join('');
        }

        function submitQuestion() {
            showToast('✅ تم إرسال سؤالك! سيتم الرد قريباً', 'success');
        }

        // ============================================
        // CHAT FUNCTIONALITY
        // ============================================
        function sendSupportMessage() {
            const input = document.getElementById('chatInput');
            const message = input.value.trim();
            const container = document.getElementById('supportChat');
            
            if (!message) return;
            
            // Add sent message
            const sentMsg = document.createElement('div');
            sentMsg.className = 'message sent';
            sentMsg.innerHTML = `${message}<div class="message-time">${new Date().toLocaleTimeString('ar-SA')}</div>`;
            container.appendChild(sentMsg);
            
            input.value = '';
            container.scrollTop = container.scrollHeight;
            
            // Simulate reply after 2 seconds
            setTimeout(() => {
                const replies = [
                    'شكراً لمشاركتك! نحن هنا لدعمك دائماً 💙',
                    'لا بأس، سنمر بهذا سويًا! يمكنك فعل ذلك!',
                    'أنت قوي جداً، لا تيأس! 🌟',
                    'شكراً لتقبلك للمشورة، نحن ندعمك!',
                    'خذ وقتك، كل خطوة مهمة في طريقك للشفاء'
                ];
                const reply = replies[Math.floor(Math.random() * replies.length)];
                
                const replyMsg = document.createElement('div');
                replyMsg.className = 'message received';
                replyMsg.innerHTML = `${reply}<div class="message-time">فوري • دعم</div>`;
                container.appendChild(replyMsg);
                container.scrollTop = container.scrollHeight;
            }, 2000);
        }

        // ============================================
        // ACTIVITY FEED
        // ============================================
        function renderActivityFeed() {
            const feed = document.getElementById('activityFeed');
            if (!feed) return;
            
            const activities = [
                { icon: '💊', text: 'تم تناول الدواء الصباحي', time: 'منذ 2 ساعة' },
                { icon: '✅', text: 'تم إنجاز مهمة: زيارة الطبيب', time: 'منذ 4 ساعات' },
                { icon: '😊', text: 'تم تسجيل حالة المزاج: جيد', time: 'منذ 5 ساعات' },
                { icon: '📊', text: 'تم تحديث التقرير الطبي', time: 'منذ يوم' }
            ];
            
            feed.innerHTML = activities.map(a => `
                <div style="display: flex; align-items: center; gap: 1rem; padding: 0.75rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                    <span style="font-size: 1.5rem;">${a.icon}</span>
                    <div style="flex: 1;">
                        <div style="font-size: var(--font-sm); font-weight: 600;">${a.text}</div>
                        <div style="color: var(--text-secondary); font-size: var(--font-xs);">${a.time}</div>
                    </div>
                </div>
            `).join('');
        }

        function renderActivityFeedCommunity() {
            const feed = document.getElementById('activityFeedCommunity');
            if (!feed) return;
            
            const activities = [
                { icon: '🌟', text: 'سارة شاركت قصتها الجديدة', user: 'سارة محمد' },
                { icon: '❓', text: 'محمد طرح سؤال جديد', user: 'أحمد علي' },
                { icon: '💪', text: 'نورة أنجزت تمرين التنفس', user: 'نورة عبد الله' }
            ];
            
            feed.innerHTML = activities.map(a => `
                <div style="display: flex; align-items: center; gap: 0.75rem; padding: 0.75rem; background: var(--surface-hover); border-radius: var(--radius-md);">
                    <span style="font-size: 1.25rem;">${a.icon}</span>
                    <div>
                        <div style="font-size: var(--font-sm);">${a.text}</div>
                        <div style="color: var(--text-secondary); font-size: var(--font-xs);">@${a.user}</div>
                    </div>
                </div>
            `).join('');
        }

        // ============================================
        // CHARTS & VISUALIZATIONS
        // ============================================
        function renderWeeklyChart() {
            const chart = document.getElementById('weeklyChart');
            if (!chart) return;
            
            const days = ['السبت', 'الأحد', 'الاثنين', 'الثلاثاء', 'الأربعاء', 'الخميس', 'الجمعة'];
            const values = [65, 72, 68, 85, 78, 82, 75];
            
            const max = Math.max(...values);
            
            chart.innerHTML = days.map((day, i) => {
                const height = (values[i] / max) * 140;
                return `
                    <div class="bar-item">
                        <div class="bar" style="height: ${Math.max(height, 4)}px;"></div>
                        <span class="bar-label">${day}</span>
                    </div>
                `;
            }).join('');
        }

        function renderSymptomTrend() {
            const chart = document.getElementById('symptomTrendChart');
            if (!chart) return;
            
            const values = [3, 4, 2, 5, 3, 4, 2];
            const max = Math.max(...values);
            
            chart.innerHTML = values.map((val, i) => {
                const height = (val / max) * 120;
                const colors = ['#EF4444', '#F97316', '#F59E0B', '#10B981', '#06B6D4', '#8B5CF6', '#EC4899'];
                return `<div style="flex: 1; background: ${colors[i % colors.length]}; border-radius: var(--radius-sm) var(--radius-sm) 0 0; height: ${Math.max(height, 8)}px;"></div>`;
            }).join('');
        }

        function renderOverallHealth() {
            const chart = document.getElementById('overallHealthChart');
            if (!chart) return;
            
            const values = Array.from({length: 30}, () => Math.floor(Math.random() * 40) + 60);
            const max = Math.max(...values);
            
            chart.innerHTML = values.map(val => {
                const height = (val / 100) * 180;
                return `<div style="flex: 1; background: linear-gradient(180deg, var(--primary) 0%, var(--secondary) 100%); border-radius: var(--radius-sm) var(--radius-sm) 0 0; height: ${height}px; transition: height 0.3s;"></div>`;
            }).join('');
        }

        function renderHourlyChart() {
            const chart = document.getElementById('hourlyChart');
            if (!chart) return;
            
            const hours = ['6ص', '9ص', '12م', '3م', '6م', '9م', '12م'];
            const values = [45, 60, 35, 55, 40, 50, 30];
            
            chart.innerHTML = hours.map((hour, i) => {
                const height = (values[i] / 100) * 180;
                return `
                    <div style="flex: 1; display: flex; flex-direction: column; align-items: center;">
                        <div style="background: linear-gradient(180deg, var(--accent) 0%, var(--warning) 100%); border-radius: var(--radius-sm) var(--radius-sm) 0 0; height: ${height}px; transition: height 0.5s;"></div>
                        <span style="font-size: var(--font-xs); color: var(--text-secondary); margin-top: 4px;">${hour}</span>
                    </div>
                `;
            }).join('');
        }

        function renderReportOptions() {
            const container = document.getElementById('reportOptions');
            if (!container) return;
            
            const reports = [
                { icon: '📊', name: 'تقرير الأعراض', desc: 'آخر 30 يوم' },
                { icon: '💊', name: 'التزام الأدوية', desc: 'نسبة % adherence' },
                { icon: '📄', name: 'ملف طبي كامل', desc: 'PDF قابل للمشاركة' },
                { icon: '📈', name: 'تحليلات متقدمة', desc: 'رسوم بيانية تفاعلية' }
            ];
            
            container.innerHTML = reports.map(r => `
                <div style="background: var(--surface-hover); padding: 1.5rem; border-radius: var(--radius-lg); text-align: center; cursor: pointer; transition: var(--transition-fast);" onclick="downloadReport('${r.name}')">
                    <div style="font-size: 2rem;">${r.icon}</div>
                    <div style="font-weight: 600; margin: 0.5rem 0;">${r.name}</div>
                    <div style="color: var(--text-secondary); font-size: var(--font-sm);">${r.desc}</div>
                </div>
            `).join('');
        }

        function downloadReport(type) {
            showToast(`📥 يتم تنزيل ${type}...`, 'success');
        }

        // ============================================
        // BREATHING EXERCISE
        // ============================================
        let breathingInterval;
        
        function startBreathingExercise() {
            const circle = document.getElementById('breathingCircle');
            const text = document.getElementById('breathingText');
            let phase = 'inhale';
            let count = 0;
            
            clearInterval(breathingInterval);
            text.textContent = 'شهيق...';
            
            breathingInterval = setInterval(() => {
                if (phase === 'inhale') {
                    text.textContent = 'شهيق...';
                    circle.style.transform = 'scale(1.2)';
                    phase = 'hold';
                    setTimeout(() => {
                        phase = 'exhale';
                        text.textContent = 'زفير...';
                        circle.style.transform = 'scale(1)';
                    }, 4000);
                } else {
                    text.textContent = 'زفير...';
                    circle.style.transform = 'scale(1)';
                    phase = 'inhale';
                }
                
                count++;
                if (count >= 4) {
                    clearInterval(breathingInterval);
                    text.textContent = '✨ جلسة مكتملة!';
                    showToast('✅ تم الانتهاء من جلسة التنفس', 'success');
                }
            }, 4000);
        }

        // ============================================
        // UTILITIES
        // ============================================
        function showToast(message, type = 'success') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            toast.textContent = message;
            container.appendChild(toast);
            
            setTimeout(() => {
                toast.style.animation = 'slideUp 0.5s reverse';
                setTimeout(() => toast.remove(), 500);
            }, 3000);
        }

        function openModal(id) {
            document.getElementById(id).classList.add('active');
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('active');
        }

        function getFirstLetter(name) {
            return name.split(' ').map(n => n[0]).join('');
        }

        function getPriorityText(priority) {
            const texts = { high: 'عالية', medium: 'متوسطة', low: 'منخفضة' };
            return texts[priority] || priority;
        }

        function generateReport() {
            showToast('📄 يتم توليد التقرير... قد يستغرق قليلاً', 'warning');
            setTimeout(() => {
                showToast('✅ تم توليد التقرير بنجاح', 'success');
            }, 2000);
        }

        function shareWithDoctor() {
            showToast('🔗 تم إنشاء رابط للمشاركة مع الطبيب', 'success');
        }

        function showNextTip() {
            const tips = [
                'تناول وجبات صغيرة ومتكررة للحفاظ على طاقتك',
                'اشرب كمية كافية من الماء يومياً (8-10 أكواب)',
                'مارس رياضة خفيفة حسب قدرتك لتحسين الدورة الدموية',
                'احرص على النوم الجيد والاسترخاء الكافي',
                'استشر طبيبك حول المكملات الغذائية المناسبة'
            ];
            const tip = tips[Math.floor(Math.random() * tips.length)];
            showToast(`💡 ${tip}`, 'info');
        }

        function callEmergency() {
            alert('سيتم الاتصال بخط الطوارئ... رقم 911 أو الرقم المحلي للطوارئ');
        }

        function chatWithHelper() {
            switchTab('community');
            showToast('💬 فتح غرفة الدردشة', 'success');
        }

        function requestTransport() {
            showToast('🚑 تم إرسال طلب النقل! قريباً سيكون هناك اتصال', 'success');
        }

        function downloadGuide() {
            showToast('📥 يتم تحميل دليل الإرشاد...', 'success');
        }

        function quickActions() {
            showToast('🚀 فتح قائمة الإجراءات السريعة', 'info');
        }

        function toggleSetting(id, checkbox) {
            showToast(`${checkbox.checked ? 'تم تفعيل' : 'تم تعطيل'} ${id}`, 'success');
        }

        function changePassword() {
            showToast('🔒 سيتم نقلك لصفحة تغيير كلمة المرور', 'info');
        }

        function enableBiometric() {
            showToast('🔓 تم تمكين قفل البصمة/الوجه', 'success');
        }

        function exportData() {
            showToast('📤 يتم تصدير بياناتك...', 'success');
        }

        function deleteAccount() {
            if (confirm('هل أنت متأكد؟ هذا الإجراء لا يمكن التراجع عنه!')) {
                showToast('⚠️ سيتم حذف الحساب', 'error');
            }
        }

        function setTheme(theme) {
            localStorage.setItem('theme', theme);
            const lightBtn = document.getElementById('themeLight');
            const darkBtn = document.getElementById('themeDark');
            const sysBtn = document.getElementById('themeSystem');
            
            [lightBtn, darkBtn, sysBtn].forEach(btn => btn.classList.remove('active'));
            
            if (theme === 'light') {
                lightBtn.classList.add('active');
            } else if (theme === 'dark') {
                darkBtn.classList.add('active');
            } else {
                sysBtn.classList.add('active');
            }
            
            showToast(`🎨 تم تغيير المظهر إلى ${theme === 'light' ? 'فاتح' : theme === 'dark' ? 'داكن' : 'نظام'}`, 'success');
        }

        function checkUpdates() {
            showToast('✅ أحدث إصدار مثبت بالفعل', 'success');
        }

        function openSettings() {
            switchTab('settings');
        }

        function openNotifications() {
            showToast('🔔 لديك 3 إشعارات غير مقروءة', 'info');
        }

        function openProfile() {
            showToast('👤 عرض الملف الشخصي', 'info');
        }

        function saveSettings() {
            const name = document.getElementById('userName').value;
            const email = document.getElementById('userEmail').value;
            showToast('✅ تم حفظ الإعدادات', 'success');
        }

        function startNotifications() {
            // Simulated notification loop
            setInterval(() => {
                // Could add real notification logic here
            }, 3600000); // Every hour
        }

        // Close modals on outside click
        document.querySelectorAll('.modal-overlay').forEach(overlay => {
            overlay.addEventListener('click', (e) => {
                if (e.target === overlay) {
                    overlay.classList.remove('active');
                }
            });
        });

        // Enter key for chat
        document.getElementById('chatInput')?.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                sendSupportMessage();
            }
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>

