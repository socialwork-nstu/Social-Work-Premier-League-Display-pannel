<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SWPL Cricket Scoreboard - Live Display</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Chart.js for Statistics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-database-compat.js"></script>
    <script>
      const firebaseConfig = {
        apiKey: "AIzaSyB3BHYtXbNoZuqFb6xtqLELnN7hEczTAmQ",
        authDomain: "mycontrolpanel-cade5.firebaseapp.com",
        databaseURL: "https://mycontrolpanel-cade5-default-rtdb.firebaseio.com",
        projectId: "mycontrolpanel-cade5",
        storageBucket: "mycontrolpanel-cade5.firebasestorage.app",
        messagingSenderId: "1029963828166",
        appId: "1:1029963828166:web:010e5f8e3f92f1322f00c7",
        measurementId: "G-SECPJ665RK"
      };

      firebase.initializeApp(firebaseConfig);
      const database = firebase.database();
    </script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            background: #000;
            color: white;
            min-height: 100vh;
            overflow: hidden;
        }
        
        .scoreboard-container {
            width: 100%;
            height: 100vh;
            position: relative;
            background: linear-gradient(135deg, #0a0a2a 0%, #1a1a40 100%);
        }
        
        /* ট্যাব মেনু */
        .tab-menu {
            display: flex;
            background: rgba(255, 255, 255, 0.1);
            padding: 0 20px;
            border-bottom: 2px solid #283593;
        }
        
        .tab-button {
            flex: 1;
            background: transparent;
            border: none;
            color: #ccc;
            padding: 15px 20px;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-bottom: 3px solid transparent;
        }
        
        .tab-button:hover {
            background: rgba(255, 255, 255, 0.05);
            color: white;
        }
        
        .tab-button.active {
            background: rgba(255, 255, 255, 0.1);
            color: #ffd700;
            border-bottom: 3px solid #ffd700;
        }
        
        .tab-content {
            display: none;
            height: calc(100vh - 160px);
            overflow-y: auto;
            padding: 20px;
        }
        
        .tab-content.active {
            display: block;
        }
        
        /* মেইন স্কোর ট্যাব */
        .main-tab-content {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        /* হেডার সেকশন */
        .header-section {
            background: linear-gradient(90deg, #1a237e 0%, #283593 50%, #1a237e 100%);
            padding: 15px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
            border-bottom: 4px solid #ffd700;
        }
        
        .tournament-title {
            font-size: 3.5rem;
            font-weight: 900;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: white;
            text-shadow: 
                0 0 10px rgba(255, 215, 0, 0.8),
                0 0 20px rgba(255, 215, 0, 0.6),
                0 0 30px rgba(255, 215, 0, 0.4);
            animation: glow 2s ease-in-out infinite alternate;
            margin-bottom: 5px;
        }
        
        @keyframes glow {
            from {
                text-shadow: 
                    0 0 10px rgba(255, 215, 0, 0.8),
                    0 0 20px rgba(255, 215, 0, 0.6),
                    0 0 30px rgba(255, 215, 0, 0.4);
            }
            to {
                text-shadow: 
                    0 0 15px rgba(255, 215, 0, 1),
                    0 0 25px rgba(255, 215, 0, 0.8),
                    0 0 35px rgba(255, 215, 0, 0.6),
                    0 0 45px rgba(255, 215, 0, 0.4);
            }
        }
        
        .tournament-subtitle {
            font-size: 1.2rem;
            font-weight: 600;
            color: #ffd700;
            letter-spacing: 1px;
        }
        
        /* ম্যাচ ইনফো */
        .match-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, 0.3);
            padding: 10px 30px;
            border-bottom: 2px solid #283593;
        }
        
        .team-names {
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }
        
        .vs-text {
            color: #ffd700;
            margin: 0 20px;
            font-size: 1.5rem;
        }
        
        .batting-team-display {
            font-size: 1.3rem;
            color: #4CAF50;
            font-weight: 700;
            background: rgba(76, 175, 80, 0.2);
            padding: 8px 20px;
            border-radius: 20px;
            animation: pulse 2s infinite;
        }
        
        .match-status {
            background: #4CAF50;
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 1.1rem;
            animation: statusPulse 2s infinite;
        }
        
        @keyframes statusPulse {
            0% { opacity: 1; }
            50% { opacity: 0.8; }
            100% { opacity: 1; }
        }
        
        /* ✅ বিশাল রান ডিসপ্লে - বিশেষ এনিমেশন সহ */
        .big-score-display {
            background: linear-gradient(135deg, #c2185b 0%, #e91e63 100%);
            border-radius: 25px;
            padding: 40px 30px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.6);
            border: 5px solid #ff80ab;
            position: relative;
            overflow: hidden;
            text-align: center;
            animation: borderGlow 3s infinite alternate;
        }
        
        /* সিক্স এনিমেশন */
        .six-animation {
            background: linear-gradient(135deg, #ffd700 0%, #ff9800 100%);
            animation: sixGlow 1s ease-in-out;
        }
        
        @keyframes sixGlow {
            0% { 
                transform: scale(1);
                box-shadow: 0 0 0 rgba(255, 215, 0, 0);
            }
            50% { 
                transform: scale(1.1);
                box-shadow: 0 0 50px rgba(255, 215, 0, 0.8),
                           0 0 100px rgba(255, 215, 0, 0.6);
            }
            100% { 
                transform: scale(1);
                box-shadow: 0 0 0 rgba(255, 215, 0, 0);
            }
        }
        
        /* উইকেট এনিমেশন */
        .wicket-animation {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
            animation: wicketShake 1s ease-in-out;
        }
        
        @keyframes wicketShake {
            0%, 100% { transform: translateX(0); }
            10%, 30%, 50%, 70%, 90% { transform: translateX(-5px); }
            20%, 40%, 60%, 80% { transform: translateX(5px); }
        }
        
        /* ফোর এনিমেশন */
        .four-animation {
            background: linear-gradient(135deg, #2196F3 0%, #1976D2 100%);
            animation: fourPulse 1s ease-in-out;
        }
        
        @keyframes fourPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .big-score-title {
            font-size: 2.5rem;
            color: white;
            margin-bottom: 20px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        
        .big-score-value {
            font-size: 10rem;
            font-weight: 900;
            color: white;
            line-height: 0.9;
            margin-bottom: 10px;
            animation: scorePulse 0.5s ease-out;
            text-shadow: none !important;
            font-weight: 900;
            letter-spacing: -2px;
        }
        
        @keyframes scorePulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .big-score-wickets {
            font-size: 3rem;
            font-weight: 800;
            color: white;
            margin-bottom: 15px;
            opacity: 0.9;
        }
        
        .big-score-overs {
            font-size: 2.5rem;
            font-weight: 700;
            color: white;
            margin-bottom: 10px;
            opacity: 0.9;
        }
        
        .big-score-runrate {
            font-size: 2rem;
            font-weight: 600;
            color: white;
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 20px;
            border-radius: 15px;
            display: inline-block;
        }
        
        .wickets-badge {
            position: absolute;
            top: 20px;
            right: 20px;
            background: #ff5252;
            color: white;
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 1.5rem;
            font-weight: 700;
            animation: badgePulse 1.5s infinite;
        }
        
        @keyframes badgePulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .innings-badge {
            position: absolute;
            top: 20px;
            left: 20px;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 1.5rem;
            font-weight: 700;
        }
        
        /* টার্গেট ডিসপ্লে */
        .target-display-box {
            background: linear-gradient(135deg, #0d47a1 0%, #1565c0 100%);
            border-radius: 20px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(13, 71, 161, 0.4);
            border: 3px solid #64b5f6;
            animation: targetPulse 2s infinite alternate;
        }
        
        @keyframes targetPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.02); }
        }
        
        .target-title {
            font-size: 2rem;
            color: white;
            margin-bottom: 15px;
            font-weight: 800;
        }
        
        .target-value {
            font-size: 5rem;
            font-weight: 900;
            color: #bbdefb;
            text-shadow: 3px 3px 5px rgba(0,0,0,0.7);
            margin-bottom: 15px;
        }
        
        .target-info {
            font-size: 1.8rem;
            color: white;
            background: linear-gradient(135deg, #ff9800 0%, #ff5722 100%);
            padding: 15px 20px;
            border-radius: 15px;
            font-weight: 800;
            margin-bottom: 12px;
            box-shadow: 0 5px 15px rgba(255, 87, 34, 0.3);
            text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
            animation: targetInfoPulse 2s infinite alternate;
        }
        
        @keyframes targetInfoPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.03); }
        }
        
        .target-details {
            font-size: 2.5rem;
            font-weight: 900;
            color: white;
            background: linear-gradient(135deg, #4CAF50 0%, #2E7D32 100%);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(76, 175, 80, 0.4);
            text-align: center;
            margin-top: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            animation: targetDetailsGlow 2s infinite alternate;
            border: 3px solid #81c784;
        }
        
        @keyframes targetDetailsGlow {
            0% {
                box-shadow: 0 8px 20px rgba(76, 175, 80, 0.4),
                            0 0 10px rgba(76, 175, 80, 0.2);
            }
            100% {
                box-shadow: 0 8px 25px rgba(76, 175, 80, 0.6),
                            0 0 20px rgba(76, 175, 80, 0.4),
                            0 0 30px rgba(76, 175, 80, 0.2);
            }
        }
        
        /* ম্যাচ রেজাল্ট */
        .match-result-display {
            background: linear-gradient(135deg, #ff9800 0%, #ff5722 100%);
            border-radius: 20px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(255, 87, 34, 0.4);
            border: 3px solid #ffcc80;
            animation: resultPulse 1s infinite alternate;
        }
        
        @keyframes resultPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.03); }
        }
        
        /* প্লেয়ার সেকশন */
        .players-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }
        
        .player-box {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .player-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        .player-title {
            font-size: 1.2rem;
            color: #ffd700;
            font-weight: 700;
        }
        
        .player-name {
            font-size: 1.8rem;
            font-weight: 700;
            color: white;
            margin-bottom: 15px;
        }
        
        .player-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            text-align: center;
        }
        
        .stat-item {
            background: rgba(0, 0, 0, 0.3);
            padding: 10px;
            border-radius: 10px;
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 5px;
        }
        
        .stat-value {
            font-size: 1.3rem;
            font-weight: 700;
            color: white;
        }
        
        .striker-indicator {
            background: #ff5722;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 700;
            animation: strikerBlink 1s infinite;
        }
        
        @keyframes strikerBlink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }
        
        /* রাইট প্যানেল */
        .right-panel {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        /* বোলার সেকশন */
        .bowler-section {
            background: linear-gradient(135deg, #00838f 0%, #0097a7 100%);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 20px rgba(0, 131, 143, 0.3);
        }
        
        .bowler-title {
            font-size: 1.5rem;
            color: white;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .bowler-name {
            font-size: 2rem;
            font-weight: 700;
            color: white;
            text-align: center;
            margin-bottom: 20px;
        }
        
        .bowler-info {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            text-align: center;
        }
        
        .bowler-stat {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
        }
        
        .bowler-stat-label {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 5px;
        }
        
        .bowler-stat-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: white;
        }
        
        /* শেষ ৬ বলের ডিসপ্লে */
        .recent-balls-section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 25px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .recent-balls-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .recent-balls-container {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            text-align: center;
        }
        
        .ball-item {
            background: rgba(0, 0, 0, 0.3);
            padding: 15px 5px;
            border-radius: 10px;
            border: 2px solid transparent;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        
        .ball-item.latest {
            border-color: #4CAF50;
            animation: ballPulse 1s infinite;
        }
        
        @keyframes ballPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .ball-item.wicket {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
        }
        
        .ball-item.four {
            background: linear-gradient(135deg, #3949ab 0%, #3f51b5 100%);
        }
        
        .ball-item.six {
            background: linear-gradient(135deg, #c2185b 0%, #e91e63 100%);
        }
        
        .ball-item.wide {
            background: linear-gradient(135deg, #1976d2 0%, #2196f3 100%);
        }
        
        .ball-item.noball {
            background: linear-gradient(135deg, #f57c00 0%, #ff9800 100%);
        }
        
        .ball-number {
            position: absolute;
            top: 5px;
            left: 5px;
            font-size: 0.7rem;
            color: rgba(255, 255, 255, 0.7);
        }
        
        .ball-value {
            font-size: 1.8rem;
            font-weight: 800;
            color: white;
            margin-bottom: 5px;
        }
        
        .ball-type {
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.8);
            text-transform: uppercase;
        }
        
        /* রিসেন্ট অ্যাকটিভিটি */
        .recent-activity {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 25px;
            flex-grow: 1;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .activity-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .activity-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            max-height: 200px;
            overflow-y: auto;
            padding-right: 10px;
        }
        
        .activity-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid #4CAF50;
            animation: slideIn 0.3s ease;
        }
        
        @keyframes slideIn {
            from { transform: translateX(-100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        .activity-runs {
            font-size: 1.2rem;
            font-weight: 700;
            color: #4CAF50;
        }
        
        .activity-player {
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* স্ট্যাটিস্টিক্স ট্যাব স্টাইল */
        .stats-tab-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .stats-section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .stats-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
            padding-bottom: 10px;
        }
        
        .chart-container {
            width: 100%;
            height: 300px;
            margin-bottom: 20px;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }
        
        .stat-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-card-title {
            font-size: 1rem;
            color: #aaa;
            margin-bottom: 10px;
        }
        
        .stat-card-value {
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }
        
        /* নতুন ট্যাব স্টাইলস */
        
        /* উপসেকশন টাইটেল */
        .subsection-title {
            color: #ffd700;
            font-size: 1.5rem;
            font-weight: 700;
            margin: 25px 0 15px 0;
            padding-bottom: 10px;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        /* কারেন্ট ব্যাটসম্যান গ্রিড */
        .current-batsmen-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .current-batsman-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .batsman-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .batsman-name {
            font-size: 1.8rem;
            font-weight: 700;
            color: white;
        }
        
        .striker-badge {
            background: #ff5722;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 700;
            animation: strikerBlink 1s infinite;
        }
        
        .striker-badge:not(.active) {
            background: #607D8B;
            animation: none;
        }
        
        .batsman-stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }
        
        .batsman-stat {
            background: rgba(0, 0, 0, 0.3);
            padding: 10px;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 5px;
        }
        
        .stat-value {
            font-size: 1.3rem;
            font-weight: 700;
            color: white;
        }
        
        /* টেবিল স্টাইলস */
        .batsmen-table-container, .bowlers-table-container {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            overflow-x: auto;
            margin-bottom: 30px;
        }
        
        .batsmen-table, .bowlers-table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .batsmen-table th, .bowlers-table th {
            background: rgba(255, 215, 0, 0.2);
            color: #ffd700;
            padding: 15px;
            text-align: left;
            font-weight: 700;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        .batsmen-table td, .bowlers-table td {
            padding: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .batsmen-table tr:hover, .bowlers-table tr:hover {
            background: rgba(255, 255, 255, 0.05);
        }
        
        .status-batting {
            background: #4CAF50;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-out {
            background: #f44336;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-yet-to-bat {
            background: #607D8B;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-bowling {
            background: #2196F3;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-bowled {
            background: #9C27B0;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        /* কারেন্ট বোলার কার্ড */
        .current-bowler-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 25px;
            border: 2px solid rgba(33, 150, 243, 0.3);
            margin-bottom: 30px;
        }
        
        .bowler-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .bowler-name {
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }
        
        .bowler-badge {
            background: #2196F3;
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 1rem;
            font-weight: 700;
            animation: badgePulse 1s infinite;
        }
        
        .bowler-stats-grid {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 15px;
        }
        
        .bowler-stat {
            background: rgba(0, 0, 0, 0.3);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        
        /* বড় এনিমেশন ওভারলে */
        .fullscreen-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 10000;
            display: flex;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        @keyframes fadeOut {
            from { opacity: 1; }
            to { opacity: 0; }
        }
        
        /* সিক্স এনিমেশন */
        .six-animation-overlay {
            background: linear-gradient(135deg, #ffd700 0%, #ff9800 100%);
        }
        
        .six-animation-content {
            text-align: center;
            animation: sixGlowBig 2s ease-in-out;
        }
        
        @keyframes sixGlowBig {
            0% { 
                transform: scale(0.5);
                opacity: 0;
            }
            20% { 
                transform: scale(1.2);
                opacity: 1;
            }
            40% { transform: scale(1); }
            60% { transform: scale(1.1); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }
        
        .six-animation-content h1 {
            font-size: 10rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(255, 215, 0, 0.8),
                0 0 60px rgba(255, 215, 0, 0.6),
                0 0 90px rgba(255, 215, 0, 0.4);
            margin-bottom: 30px;
        }
        
        .six-animation-content h2 {
            font-size: 4rem;
            color: white;
            font-weight: 700;
        }
        
        /* ফোর এনিমেশন */
        .four-animation-overlay {
            background: linear-gradient(135deg, #2196F3 0%, #1976D2 100%);
        }
        
        .four-animation-content {
            text-align: center;
            animation: fourPulseBig 2s ease-in-out;
        }
        
        @keyframes fourPulseBig {
            0% { transform: scale(0.5); opacity: 0; }
            20% { transform: scale(1.2); opacity: 1; }
            40% { transform: scale(0.9); }
            60% { transform: scale(1.1); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }
        
        .four-animation-content h1 {
            font-size: 10rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(33, 150, 243, 0.8),
                0 0 60px rgba(33, 150, 243, 0.6),
                0 0 90px rgba(33, 150, 243, 0.4);
            margin-bottom: 30px;
        }
        
        /* উইকেট এনিমেশন */
        .wicket-animation-overlay {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
        }
        
        .wicket-animation-content {
            text-align: center;
            animation: wicketShakeBig 2s ease-in-out;
        }
        
        @keyframes wicketShakeBig {
            0% { transform: translateX(0) scale(0.5); opacity: 0; }
            20% { transform: translateX(0) scale(1.2); opacity: 1; }
            25% { transform: translateX(-30px) rotate(-5deg); }
            35% { transform: translateX(30px) rotate(5deg); }
            45% { transform: translateX(-20px) rotate(-3deg); }
            55% { transform: translateX(20px) rotate(3deg); }
            65% { transform: translateX(-10px) rotate(-2deg); }
            75% { transform: translateX(10px) rotate(2deg); }
            85% { transform: translateX(0) rotate(0); }
            100% { transform: translateX(0) scale(1); }
        }
        
        .wicket-animation-content h1 {
            font-size: 8rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(244, 67, 54, 0.8),
                0 0 60px rgba(244, 67, 54, 0.6),
                0 0 90px rgba(244, 67, 54, 0.4);
            margin-bottom: 30px;
        }
        
        .wicket-animation-content h2 {
            font-size: 4rem;
            color: white;
            font-weight: 700;
        }
        
        /* ফুটার */
        .footer-section {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0, 0, 0, 0.5);
            padding: 10px 30px;
            text-align: center;
            border-top: 2px solid #283593;
        }
        
        .last-updated {
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* রেসপন্সিভ ডিজাইন */
        @media (max-width: 1200px) {
            .main-score-section {
                grid-template-columns: 1fr;
                height: auto;
            }
            
            .tournament-title {
                font-size: 2.5rem;
            }
            
            .big-score-value {
                font-size: 8rem;
            }
            
            .stats-tab-content {
                grid-template-columns: 1fr;
            }
            
            .players-section {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 768px) {
            .tournament-title {
                font-size: 2rem;
            }
            
            .team-names {
                font-size: 1.5rem;
            }
            
            .big-score-value {
                font-size: 6rem;
            }
            
            .target-value {
                font-size: 4rem;
            }
            
            .tab-button {
                font-size: 1rem;
                padding: 12px 10px;
            }
            
            .recent-balls-container {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .current-batsmen-grid {
                grid-template-columns: 1fr;
            }
            
            .batsman-stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .bowler-stats-grid {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .six-animation-content h1,
            .four-animation-content h1,
            .wicket-animation-content h1 {
                font-size: 5rem;
            }
            
            .six-animation-content h2,
            .wicket-animation-content h2 {
                font-size: 2.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .tournament-title {
                font-size: 1.5rem;
            }
            
            .big-score-value {
                font-size: 4rem;
            }
            
            .target-value {
                font-size: 3rem;
            }
            
            .tab-button {
                font-size: 0.9rem;
                padding: 10px 5px;
            }
            
            .recent-balls-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .player-stats {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="scoreboard-container">
        <!-- ট্যাব মেনু -->
        <div class="tab-menu">
            <button class="tab-button active" data-tab="main">🏏 LIVE SCORE</button>
            <button class="tab-button" data-tab="stats">📊 MATCH STATS</button>
            <button class="tab-button" data-tab="batting">🎯 BATTING</button>
            <button class="tab-button" data-tab="bowling">🎾 BOWLING</button>
        </div>
        
        <!-- হেডার সেকশন -->
        <div class="header-section">
            <div class="tournament-title">
                SOCIAL WORK PREMIER LEAGUE - SWPL
            </div>
            <div class="tournament-subtitle">
                LIVE CRICKET SCOREBOARD
            </div>
        </div>
        
        <!-- ম্যাচ ইনফো -->
        <div class="match-info">
            <div class="team-names">
                <span id="team1Display">TEAM A</span>
                <span class="vs-text">VS</span>
                <span id="team2Display">TEAM B</span>
            </div>
            <div class="batting-team-display" id="battingTeamDisplay">
                Team A Batting
            </div>
            <div class="match-status" id="matchStatusDisplay">MATCH STARTING SOON</div>
        </div>
        
        <!-- মেইন ট্যাব কন্টেন্ট -->
        <div class="tab-content active" id="main-tab">
            <div class="main-score-section">
                <!-- লেফট প্যানেল -->
                <div class="left-panel">
                    <!-- ✅ বিশাল রান ডিসপ্লে -->
                    <div class="big-score-display" id="bigScoreDisplay">
                        <div class="innings-badge" id="inningsBadge">1st INNINGS</div>
                        <div class="wickets-badge" id="wicketsBadge">0 WICKETS</div>
                        
                        <div class="big-score-title">TOTAL SCORE</div>
                        <div class="big-score-value" id="totalRunsDisplay">0</div>
                        <div class="big-score-wickets" id="totalWicketsDisplay">for 0</div>
                        <div class="big-score-overs" id="totalOversDisplay">0.0 overs</div>
                        <div class="big-score-runrate" id="runRateDisplay">Run Rate: 0.00</div>
                    </div>
                    
                    <!-- ✅ টার্গেট ডিসপ্লে -->
                    <div class="target-display-box" id="targetDisplayBox" style="display: none;">
                        <div class="target-title">TARGET TO WIN</div>
                        <div class="target-value" id="targetDisplay">-</div>
                        
                        <div class="target-info" id="targetInfoDisplay">1st innings in progress</div>
                        
                        <div class="target-details" id="targetDetailsDisplay">
                        </div>
                    </div>
                    
                    <!-- ✅ ম্যাচ রেজাল্ট -->
                    <div class="match-result-display" id="matchResultBox" style="display: none;">
                        <div class="result-title" id="resultTitle">MATCH RESULT</div>
                        <div class="result-winner" id="resultWinnerDisplay">-</div>
                        <div class="result-margin" id="resultMarginDisplay">-</div>
                    </div>
                    
                    <!-- প্লেয়ার সেকশন -->
                    <div class="players-section">
                        <!-- ব্যাটসম্যান ১ -->
                        <div class="player-box">
                            <div class="player-header">
                                <div class="player-title">BATSMAN 1</div>
                                <div class="striker-indicator" id="striker1Indicator">STRIKER</div>
                            </div>
                            <div class="player-name" id="batsman1NameDisplay">PLAYER 1</div>
                            <div class="player-stats">
                                <div class="stat-item">
                                    <div class="stat-label">RUNS</div>
                                    <div class="stat-value" id="batsman1RunsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">BALLS</div>
                                    <div class="stat-value" id="batsman1BallsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">S/R</div>
                                    <div class="stat-value" id="batsman1SRDisplay">0.00</div>
                                </div>
                            </div>
                        </div>
                        
                        <!-- ব্যাটসম্যান ২ -->
                        <div class="player-box">
                            <div class="player-header">
                                <div class="player-title">BATSMAN 2</div>
                                <div class="striker-indicator" id="striker2Indicator" style="display: none;">STRIKER</div>
                            </div>
                            <div class="player-name" id="batsman2NameDisplay">PLAYER 2</div>
                            <div class="player-stats">
                                <div class="stat-item">
                                    <div class="stat-label">RUNS</div>
                                    <div class="stat-value" id="batsman2RunsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">BALLS</div>
                                    <div class="stat-value" id="batsman2BallsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">S/R</div>
                                    <div class="stat-value" id="batsman2SRDisplay">0.00</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- রাইট প্যানেল -->
                <div class="right-panel">
                    <!-- বোলার সেকশন -->
                    <div class="bowler-section">
                        <div class="bowler-title">CURRENT BOWLER</div>
                        <div class="bowler-name" id="bowlerNameDisplay">BOWLER 1</div>
                        <div class="bowler-info">
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">OVERS</div>
                                <div class="bowler-stat-value" id="bowlerOversDisplay">0.0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">RUNS</div>
                                <div class="bowler-stat-value" id="bowlerRunsDisplay">0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">WICKETS</div>
                                <div class="bowler-stat-value" id="bowlerWicketsDisplay">0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">ECON</div>
                                <div class="bowler-stat-value" id="bowlerEconDisplay">0.00</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- শেষ ৬ বলের ডিসপ্লে -->
                    <div class="recent-balls-section">
                        <div class="recent-balls-title">LAST 6 BALLS</div>
                        <div class="recent-balls-container" id="recentBallsContainer">
                            <!-- বলগুলো ডায়নামিকভাবে লোড হবে -->
                            <div class="ball-item">
                                <div class="ball-number">1</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">2</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">3</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">4</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">5</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">6</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- রিসেন্ট অ্যাকটিভিটি -->
                    <div class="recent-activity">
                        <div class="activity-title">RECENT ACTIVITY</div>
                        <div class="activity-list" id="activityList">
                            <div class="activity-item">
                                <span class="activity-runs">Match Started</span>
                                <span class="activity-player">Ready</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- স্ট্যাটিস্টিক্স ট্যাব -->
        <div class="tab-content" id="stats-tab">
            <div class="stats-tab-content">
                <div class="stats-section">
                    <h2 class="stats-title">MATCH OVERVIEW</h2>
                    <div class="chart-container">
                        <canvas id="matchChart"></canvas>
                    </div>
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-card-title">TOTAL RUNS</div>
                            <div class="stat-card-value" id="statsTotalRuns">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">TOTAL WICKETS</div>
                            <div class="stat-card-value" id="statsTotalWickets">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">RUN RATE</div>
                            <div class="stat-card-value" id="statsRunRate">0.00</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">REQUIRED RR</div>
                            <div class="stat-card-value" id="statsRequiredRR">0.00</div>
                        </div>
                    </div>
                </div>
                
                <div class="stats-section">
                    <h2 class="stats-title">RUN DISTRIBUTION</h2>
                    <div class="chart-container">
                        <canvas id="runsChart"></canvas>
                    </div>
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-card-title">4s</div>
                            <div class="stat-card-value" id="statsFours">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">6s</div>
                            <div class="stat-card-value" id="statsSixes">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">DOT BALLS</div>
                            <div class="stat-card-value" id="statsDotBalls">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">EXTRAS</div>
                            <div class="stat-card-value" id="statsExtras">0</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- ব্যাটিং পারফরম্যান্স ট্যাব -->
        <div class="tab-content" id="batting-tab">
            <div class="stats-section">
                <h2 class="stats-title">BATTING PERFORMANCE</h2>
                
                <!-- কারেন্ট ব্যাটসম্যান -->
                <div class="current-batsmen-section">
                    <h3 class="subsection-title">CURRENT BATSMEN</h3>
                    <div class="current-batsmen-grid">
                        <!-- ব্যাটসম্যান ১ -->
                        <div class="current-batsman-card">
                            <div class="batsman-header">
                                <span class="batsman-name" id="currentBatsman1Name">PLAYER 1</span>
                                <span class="striker-badge active" id="currentBatsman1StrikerBadge">STRIKER</span>
                            </div>
                            <div class="batsman-stats-grid">
                                <div class="batsman-stat">
                                    <span class="stat-label">Runs</span>
                                    <span class="stat-value" id="currentBatsman1Runs">0</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">Balls</span>
                                    <span class="stat-value" id="currentBatsman1Balls">0</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">S/R</span>
                                    <span class="stat-value" id="currentBatsman1SR">0.00</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">4s/6s</span>
                                    <span class="stat-value" id="currentBatsman1Boundaries">0/0</span>
                                </div>
                            </div>
                        </div>
                        
                        <!-- ব্যাটসম্যান ২ -->
                        <div class="current-batsman-card">
                            <div class="batsman-header">
                                <span class="batsman-name" id="currentBatsman2Name">PLAYER 2</span>
                                <span class="striker-badge" id="currentBatsman2StrikerBadge">NON-STRIKER</span>
                            </div>
                            <div class="batsman-stats-grid">
                                <div class="batsman-stat">
                                    <span class="stat-label">Runs</span>
                                    <span class="stat-value" id="currentBatsman2Runs">0</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">Balls</span>
                                    <span class="stat-value" id="currentBatsman2Balls">0</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">S/R</span>
                                    <span class="stat-value" id="currentBatsman2SR">0.00</span>
                                </div>
                                <div class="batsman-stat">
                                    <span class="stat-label">4s/6s</span>
                                    <span class="stat-value" id="currentBatsman2Boundaries">0/0</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- সমস্ত ব্যাটসম্যানের তালিকা -->
                <div class="all-batsmen-section">
                    <h3 class="subsection-title">ALL BATSMEN</h3>
                    <div class="batsmen-table-container">
                        <table class="batsmen-table">
                            <thead>
                                <tr>
                                    <th>Batsman</th>
                                    <th>Runs</th>
                                    <th>Balls</th>
                                    <th>4s</th>
                                    <th>6s</th>
                                    <th>S/R</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody id="allBatsmenTable">
                                <!-- ডাইনামিকভাবে লোড হবে -->
                                <tr>
                                    <td>PLAYER 1</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0.00</td>
                                    <td><span class="status-batting">Batting</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                
                <!-- ব্যাটিং চার্ট -->
                <div class="chart-section">
                    <h3 class="subsection-title">BATTING PROGRESS</h3>
                    <div class="chart-container">
                        <canvas id="battingProgressChart"></canvas>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- বোলিং পারফরম্যান্স ট্যাব -->
        <div class="tab-content" id="bowling-tab">
            <div class="stats-section">
                <h2 class="stats-title">BOWLING PERFORMANCE</h2>
                
                <!-- কারেন্ট বোলার -->
                <div class="current-bowler-section">
                    <h3 class="subsection-title">CURRENT BOWLER</h3>
                    <div class="current-bowler-card">
                        <div class="bowler-header">
                            <span class="bowler-name" id="currentBowlerName">BOWLER 1</span>
                            <span class="bowler-badge">BOWLING</span>
                        </div>
                        <div class="bowler-stats-grid">
                            <div class="bowler-stat">
                                <span class="stat-label">Overs</span>
                                <span class="stat-value" id="currentBowlerOvers">0.0</span>
                            </div>
                            <div class="bowler-stat">
                                <span class="stat-label">Runs</span>
                                <span class="stat-value" id="currentBowlerRuns">0</span>
                            </div>
                            <div class="bowler-stat">
                                <span class="stat-label">Wickets</span>
                                <span class="stat-value" id="currentBowlerWickets">0</span>
                            </div>
                            <div class="bowler-stat">
                                <span class="stat-label">Econ</span>
                                <span class="stat-value" id="currentBowlerEcon">0.00</span>
                            </div>
                            <div class="bowler-stat">
                                <span class="stat-label">Maidens</span>
                                <span class="stat-value" id="currentBowlerMaidens">0</span>
                            </div>
                            <div class="bowler-stat">
                                <span class="stat-label">Dot Balls</span>
                                <span class="stat-value" id="currentBowlerDotBalls">0</span>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- সমস্ত বোলারের তালিকা -->
                <div class="all-bowlers-section">
                    <h3 class="subsection-title">ALL BOWLERS</h3>
                    <div class="bowlers-table-container">
                        <table class="bowlers-table">
                            <thead>
                                <tr>
                                    <th>Bowler</th>
                                    <th>Overs</th>
                                    <th>Runs</th>
                                    <th>Wickets</th>
                                    <th>Maidens</th>
                                    <th>Econ</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody id="allBowlersTable">
                                <!-- ডাইনামিকভাবে লোড হবে -->
                                <tr>
                                    <td>BOWLER 1</td>
                                    <td>0.0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0.00</td>
                                    <td><span class="status-bowling">Bowling</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                
                <!-- বোলিং চার্ট -->
                <div class="chart-section">
                    <h3 class="subsection-title">BOWLING PROGRESS</h3>
                    <div class="chart-container">
                        <canvas id="bowlingProgressChart"></canvas>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- ফুটার -->
        <div class="footer-section">
            <div class="last-updated" id="lastUpdatedDisplay">
                Last Updated: <span id="lastUpdatedTime">00:00:00</span>
            </div>
        </div>
    </div>

    <script>
        // ট্যাব সিস্টেম
        function setupTabs() {
            const tabButtons = document.querySelectorAll('.tab-button');
            const tabContents = document.querySelectorAll('.tab-content');
            
            tabButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const tabId = button.getAttribute('data-tab');
                    
                    // সব ট্যাব থেকে active ক্লাস রিমুভ
                    tabButtons.forEach(btn => btn.classList.remove('active'));
                    tabContents.forEach(content => content.classList.remove('active'));
                    
                    // নির্বাচিত ট্যাব একটিভেট
                    button.classList.add('active');
                    document.getElementById(`${tabId}-tab`).classList.add('active');
                    
                    // গ্রাফ রিসাইজ
                    setTimeout(() => {
                        window.dispatchEvent(new Event('resize'));
                    }, 100);
                });
            });
        }
        
        // গ্রাফ ইনিশিয়ালাইজেশন
        let matchChart, runsChart, battingProgressChart, bowlingProgressChart;
        
        function initializeCharts() {
            // ম্যাচ ওভারভিউ চার্ট
            const matchCtx = document.getElementById('matchChart').getContext('2d');
            matchChart = new Chart(matchCtx, {
                type: 'line',
                data: {
                    labels: ['0', '5', '10', '15', '20'],
                    datasets: [{
                        label: 'Runs',
                        data: [0, 0, 0, 0, 0],
                        borderColor: '#4CAF50',
                        backgroundColor: 'rgba(76, 175, 80, 0.1)',
                        borderWidth: 3,
                        fill: true
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            labels: {
                                color: '#fff',
                                font: {
                                    size: 14
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#fff'
                            }
                        },
                        y: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#fff'
                            }
                        }
                    }
                }
            });
            
            // রান ডিস্ট্রিবিউশন চার্ট
            const runsCtx = document.getElementById('runsChart').getContext('2d');
            runsChart = new Chart(runsCtx, {
                type: 'pie',
                data: {
                    labels: ['0 runs', '1 run', '2 runs', '3 runs', '4 runs', '6 runs', 'Extras'],
                    datasets: [{
                        data: [0, 0, 0, 0, 0, 0, 0],
                        backgroundColor: [
                            '#f44336',
                            '#2196F3',
                            '#4CAF50',
                            '#FF9800',
                            '#9C27B0',
                            '#FFC107',
                            '#607D8B'
                        ],
                        borderWidth: 2,
                        borderColor: '#000'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                color: '#fff',
                                font: {
                                    size: 12
                                }
                            }
                        }
                    }
                }
            });
            
            // ব্যাটিং প্রগ্রেস চার্ট
            const battingCtx = document.getElementById('battingProgressChart').getContext('2d');
            battingProgressChart = new Chart(battingCtx, {
                type: 'bar',
                data: {
                    labels: [],
                    datasets: [{
                        label: 'Runs',
                        data: [],
                        backgroundColor: '#4CAF50',
                        borderColor: '#388E3C',
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            labels: {
                                color: '#fff'
                            }
                        }
                    },
                    scales: {
                        x: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#fff'
                            }
                        },
                        y: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#fff'
                            }
                        }
                    }
                }
            });
            
            // বোলিং প্রগ্রেস চার্ট
            const bowlingCtx = document.getElementById('bowlingProgressChart').getContext('2d');
            bowlingProgressChart = new Chart(bowlingCtx, {
                type: 'radar',
                data: {
                    labels: ['Overs', 'Economy', 'Wickets', 'Dot Balls', 'Boundaries'],
                    datasets: [{
                        label: 'Bowler Performance',
                        data: [0, 0, 0, 0, 0],
                        backgroundColor: 'rgba(33, 150, 243, 0.2)',
                        borderColor: '#2196F3',
                        borderWidth: 2
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            pointLabels: {
                                color: '#fff'
                            },
                            ticks: {
                                color: '#fff',
                                backdropColor: 'transparent'
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            labels: {
                                color: '#fff'
                            }
                        }
                    }
                }
            });
        }
        
        // বড় এনিমেশন শো করার ফাংশন
        function showFullscreenAnimation(type, batsmanName = null, bowlerName = null) {
            // কোনো এক্টিভ এনিমেশন থাকলে বন্ধ করো
            hideFullscreenAnimation();
            
            const overlay = document.createElement('div');
            overlay.className = 'fullscreen-animation';
            
            let content = '';
            
            if (type === 'six') {
                overlay.classList.add('six-animation-overlay');
                content = `
                    <div class="six-animation-content">
                        <h1>🎉 SIX! 🎉</h1>
                        <h2>${batsmanName || 'Batsman'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">What a massive hit!</h3>
                    </div>
                `;
            } else if (type === 'four') {
                overlay.classList.add('four-animation-overlay');
                content = `
                    <div class="four-animation-content">
                        <h1>🔥 FOUR! 🔥</h1>
                        <h2>${batsmanName || 'Batsman'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">Beautiful shot!</h3>
                    </div>
                `;
            } else if (type === 'wicket') {
                overlay.classList.add('wicket-animation-overlay');
                content = `
                    <div class="wicket-animation-content">
                        <h1>🏏 WICKET! 🏏</h1>
                        <h2>${batsmanName || 'Batsman'} ✕ ${bowlerName || 'Bowler'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">OUT!</h3>
                    </div>
                `;
            }
            
            overlay.innerHTML = content;
            document.body.appendChild(overlay);
            
            // 3 সেকেন্ড পর এনিমেশন সরানো
            setTimeout(() => {
                hideFullscreenAnimation();
            }, 3000);
        }
        
        // এনিমেশন সরানোর ফাংশন
        function hideFullscreenAnimation() {
            const existingAnimation = document.querySelector('.fullscreen-animation');
            if (existingAnimation) {
                existingAnimation.style.animation = 'fadeOut 0.5s ease';
                setTimeout(() => {
                    if (existingAnimation.parentNode) {
                        existingAnimation.parentNode.removeChild(existingAnimation);
                    }
                }, 500);
            }
        }
        
        // ট্যাব কন্টেন্ট আপডেট করার ফাংশন
        function updateTabContent(matchData) {
            // ব্যাটিং ট্যাব আপডেট
            updateBattingTab(matchData);
            
            // বোলিং ট্যাব আপডেট
            updateBowlingTab(matchData);
        }
        
        // ব্যাটিং ট্যাব আপডেট
        function updateBattingTab(matchData) {
            // কারেন্ট ব্যাটসম্যান
            const batsman1 = matchData.batsman1 || {};
            const batsman2 = matchData.batsman2 || {};
            
            document.getElementById('currentBatsman1Name').textContent = batsman1.name || 'PLAYER 1';
            document.getElementById('currentBatsman1Runs').textContent = batsman1.runs || 0;
            document.getElementById('currentBatsman1Balls').textContent = batsman1.balls || 0;
            document.getElementById('currentBatsman1SR').textContent = batsman1.strikerate ? batsman1.strikerate.toFixed(2) : '0.00';
            document.getElementById('currentBatsman1Boundaries').textContent = `${batsman1.fours || 0}/${batsman1.sixes || 0}`;
            
            document.getElementById('currentBatsman2Name').textContent = batsman2.name || 'PLAYER 2';
            document.getElementById('currentBatsman2Runs').textContent = batsman2.runs || 0;
            document.getElementById('currentBatsman2Balls').textContent = batsman2.balls || 0;
            document.getElementById('currentBatsman2SR').textContent = batsman2.strikerate ? batsman2.strikerate.toFixed(2) : '0.00';
            document.getElementById('currentBatsman2Boundaries').textContent = `${batsman2.fours || 0}/${batsman2.sixes || 0}`;
            
            // স্ট্রাইকার ব্যাজ আপডেট
            if (batsman1.isStriker) {
                document.getElementById('currentBatsman1StrikerBadge').classList.add('active');
                document.getElementById('currentBatsman2StrikerBadge').classList.remove('active');
                document.getElementById('currentBatsman2StrikerBadge').textContent = 'NON-STRIKER';
            } else {
                document.getElementById('currentBatsman2StrikerBadge').classList.add('active');
                document.getElementById('currentBatsman1StrikerBadge').classList.remove('active');
                document.getElementById('currentBatsman1StrikerBadge').textContent = 'NON-STRIKER';
            }
            
            // সমস্ত ব্যাটসম্যানের টেবিল আপডেট
            const batsmenList = matchData.batsmenList || [];
            const tableBody = document.getElementById('allBatsmenTable');
            tableBody.innerHTML = '';
            
            batsmenList.forEach(batsman => {
                const row = document.createElement('tr');
                
                // বর্তমান ব্যাটসম্যান চেক
                const isBatting = batsman.name === batsman1.name || batsman.name === batsman2.name;
                const isOut = batsman.isOut;
                
                let status = '';
                if (isBatting && !isOut) {
                    status = '<span class="status-batting">Batting</span>';
                } else if (isOut) {
                    status = '<span class="status-out">Out</span>';
                } else if (batsman.balls > 0) {
                    status = '<span class="status-out">Out</span>';
                } else {
                    status = '<span class="status-yet-to-bat">Yet to Bat</span>';
                }
                
                row.innerHTML = `
                    <td>${batsman.name}</td>
                    <td>${batsman.runs || 0}</td>
                    <td>${batsman.balls || 0}</td>
                    <td>${batsman.fours || 0}</td>
                    <td>${batsman.sixes || 0}</td>
                    <td>${batsman.strikerate ? batsman.strikerate.toFixed(2) : '0.00'}</td>
                    <td>${status}</td>
                `;
                
                tableBody.appendChild(row);
            });
            
            // ব্যাটিং চার্ট আপডেট
            if (battingProgressChart) {
                const topBatsmen = batsmenList
                    .sort((a, b) => b.runs - a.runs)
                    .slice(0, 5);
                
                battingProgressChart.data.labels = topBatsmen.map(b => b.name);
                battingProgressChart.data.datasets[0].data = topBatsmen.map(b => b.runs);
                battingProgressChart.update();
            }
        }
        
        // বোলিং ট্যাব আপডেট
        function updateBowlingTab(matchData) {
            // কারেন্ট বোলার
            const bowler = matchData.bowler || {};
            const currentBowlerName = bowler.name || 'BOWLER 1';
            
            document.getElementById('currentBowlerName').textContent = currentBowlerName;
            document.getElementById('currentBowlerOvers').textContent = bowler.overs || '0.0';
            document.getElementById('currentBowlerRuns').textContent = bowler.runs || 0;
            document.getElementById('currentBowlerWickets').textContent = bowler.wickets || 0;
            document.getElementById('currentBowlerEcon').textContent = bowler.economy ? bowler.economy.toFixed(2) : '0.00';
            document.getElementById('currentBowlerMaidens').textContent = bowler.maidens || 0;
            
            // ডট বল ক্যালকুলেশন
            const dotBalls = bowler.balls ? (bowler.balls - bowler.runs) : 0;
            document.getElementById('currentBowlerDotBalls').textContent = dotBalls;
            
            // সমস্ত বোলারের টেবিল আপডেট
            const bowlersList = matchData.bowlersList || [];
            const tableBody = document.getElementById('allBowlersTable');
            tableBody.innerHTML = '';
            
            bowlersList.forEach(bowler => {
                if (bowler.balls > 0) {
                    const row = document.createElement('tr');
                    
                    const isBowling = bowler.name === currentBowlerName;
                    const status = isBowling ? 
                        '<span class="status-bowling">Bowling</span>' : 
                        '<span class="status-bowled">Bowled</span>';
                    
                    row.innerHTML = `
                        <td>${bowler.name}</td>
                        <td>${bowler.overs || '0.0'}</td>
                        <td>${bowler.runs || 0}</td>
                        <td>${bowler.wickets || 0}</td>
                        <td>${bowler.maidens || 0}</td>
                        <td>${bowler.economy ? bowler.economy.toFixed(2) : '0.00'}</td>
                        <td>${status}</td>
                    `;
                    
                    tableBody.appendChild(row);
                }
            });
            
            // বোলিং চার্ট আপডেট
            if (bowlingProgressChart) {
                const currentBowler = bowlersList.find(b => b.name === currentBowlerName) || bowlersList[0];
                
                if (currentBowler) {
                    const overs = parseFloat(currentBowler.overs) || 0;
                    const economy = currentBowler.economy || 0;
                    const wickets = currentBowler.wickets || 0;
                    const dotBalls = currentBowler.balls ? (currentBowler.balls - currentBowler.runs) : 0;
                    const boundaries = currentBowler.runs / 4;
                    
                    bowlingProgressChart.data.datasets[0].data = [
                        Math.min(overs, 10),
                        Math.min(economy, 15),
                        Math.min(wickets, 5),
                        Math.min(dotBalls, 30),
                        Math.min(boundaries, 10)
                    ];
                    bowlingProgressChart.update();
                }
            }
        }
        
        // ✅ Firebase থেকে ডাটা লোড এবং ডিসপ্লে আপডেট
        function updateDisplay() {
            try {
                database.ref('matchData').on('value', (snapshot) => {
                    if (snapshot.exists()) {
                        const matchData = snapshot.val();
                        const previousData = window.previousMatchData || {};
                        
                        // টিম নাম
                        document.getElementById('team1Display').textContent = matchData.team1 || "TEAM A";
                        document.getElementById('team2Display').textContent = matchData.team2 || "TEAM B";
                        
                        // ব্যাটিং দল ডিসপ্লে
                        document.getElementById('battingTeamDisplay').textContent = 
                            `${matchData.battingTeam || "TEAM A"} Batting`;
                        
                        // ম্যাচ স্ট্যাটাস
                        document.getElementById('matchStatusDisplay').textContent = matchData.matchStatus || "MATCH STARTING SOON";
                        
                        // ✅ বিশাল রান ডিসপ্লে এনিমেশন
                        const bigScoreDisplay = document.getElementById('bigScoreDisplay');
                        const runsElement = document.getElementById('totalRunsDisplay');
                        const oldRuns = parseInt(runsElement.textContent) || 0;
                        const newRuns = matchData.totalRuns || 0;
                        
                        // বিশেষ এনিমেশন চেক
                        if (matchData.specialEvents?.currentAnimation) {
                            const animation = matchData.specialEvents.currentAnimation;
                            const previousAnimation = previousData.specialEvents?.currentAnimation;
                            
                            if (animation && animation !== previousAnimation) {
                                // ৪, ৬, বা উইকেট এর জন্য বড় এনিমেশন শো
                                if (animation === 'six') {
                                    const batsman = matchData.specialEvents?.lastSix?.batsman;
                                    showFullscreenAnimation('six', batsman);
                                } else if (animation === 'four') {
                                    const batsman = matchData.specialEvents?.lastFour?.batsman;
                                    showFullscreenAnimation('four', batsman);
                                } else if (animation === 'wicket') {
                                    const batsman = matchData.specialEvents?.lastWicket?.batsman;
                                    const bowler = matchData.specialEvents?.lastWicket?.bowler;
                                    showFullscreenAnimation('wicket', batsman, bowler);
                                }
                            }
                            
                            bigScoreDisplay.classList.remove('six-animation', 'wicket-animation', 'four-animation');
                            
                            if (animation === 'six') {
                                bigScoreDisplay.classList.add('six-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('six-animation');
                                }, 1000);
                            } else if (animation === 'wicket') {
                                bigScoreDisplay.classList.add('wicket-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('wicket-animation');
                                }, 1000);
                            } else if (animation === 'four') {
                                bigScoreDisplay.classList.add('four-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('four-animation');
                                }, 1000);
                            }
                        }
                        
                        if (oldRuns !== newRuns) {
                            runsElement.style.animation = 'none';
                            setTimeout(() => {
                                runsElement.style.animation = 'scorePulse 0.5s ease-out';
                            }, 10);
                        }
                        runsElement.textContent = newRuns;
                        
                        // উইকেটস
                        document.getElementById('totalWicketsDisplay').textContent = `for ${matchData.totalWickets || 0}`;
                        document.getElementById('wicketsBadge').textContent = `${matchData.totalWickets || 0} WICKET${matchData.totalWickets !== 1 ? 'S' : ''}`;
                        
                        // ইনিংস ব্যাজ
                        document.getElementById('inningsBadge').textContent = (matchData.innings === 1) ? "1st INNINGS" : "2nd INNINGS";
                        
                        // মোট বল থেকে ওভার ক্যালকুলেশন
                        const totalBalls = matchData.totalBalls || 0;
                        const fullOvers = Math.floor(totalBalls / 6);
                        const remainingBalls = totalBalls % 6;
                        const totalOvers = parseFloat(fullOvers + (remainingBalls / 10)).toFixed(1);
                        document.getElementById('totalOversDisplay').textContent = `${totalOvers} overs`;
                        
                        // রান রেট
                        const totalOversDecimal = totalBalls / 6;
                        const runRate = totalOversDecimal > 0 ? ((matchData.totalRuns || 0) / totalOversDecimal).toFixed(2) : "0.00";
                        document.getElementById('runRateDisplay').textContent = `Run Rate: ${runRate}`;
                        
                        // ✅ টার্গেট ডিসপ্লে
                        const targetBox = document.getElementById('targetDisplayBox');
                        const resultBox = document.getElementById('matchResultBox');
                        const targetDetails = document.getElementById('targetDetailsDisplay');
                        
                        if (matchData.matchStatus === "MATCH ENDED" && matchData.matchResult) {
                            // ম্যাচ রেজাল্ট দেখানো
                            targetBox.style.display = 'none';
                            resultBox.style.display = 'block';
                            
                            document.getElementById('resultWinnerDisplay').textContent = matchData.matchResult.winner || "-";
                            document.getElementById('resultMarginDisplay').textContent = 
                                `Won by ${matchData.matchResult.winBy || "-"}`;
                        } else if (matchData.innings === 2 && matchData.target) {
                            // ২য় ইনিংস টার্গেট দেখানো
                            targetBox.style.display = 'block';
                            resultBox.style.display = 'none';
                            
                            document.getElementById('targetDisplay').textContent = matchData.target;
                            
                            const ballsRemaining = ((matchData.totalOvers || 20) * 6) - totalBalls;
                            const runsNeeded = matchData.target - (matchData.totalRuns || 0);
                            const oversRemaining = (ballsRemaining / 6).toFixed(1);
                            
                            if (runsNeeded > 0) {
                                document.getElementById('targetInfoDisplay').textContent = 
                                    `Chasing ${matchData.target} runs`;
                                
                                targetDetails.innerHTML = `
                                    <div style="font-size: 2.8rem; margin-bottom: 5px;">
                                        <span style="color: #ffeb3b;">NEED</span> 
                                        <span style="color: #fff; text-shadow: 2px 2px 4px rgba(0,0,0,0.7);">${runsNeeded}</span> 
                                        <span style="color: #ffeb3b;">RUNS</span>
                                    </div>
                                    <div style="font-size: 2.2rem;">
                                        <span style="color: #81c784;">IN</span> 
                                        <span style="color: #fff; text-shadow: 2px 2px 4px rgba(0,0,0,0.7);">${ballsRemaining}</span> 
                                        <span style="color: #81c784;">BALLS</span>
                                        <span style="color: #bbdefb;">(${oversRemaining} overs)</span>
                                    </div>
                                `;
                            } else {
                                document.getElementById('targetInfoDisplay').textContent = `TARGET ACHIEVED!`;
                                
                                targetDetails.innerHTML = `
                                    <div style="font-size: 3rem; color: #ffd700; text-shadow: 2px 2px 8px rgba(255, 215, 0, 0.7);">
                                        🏆 MATCH WON! 🏆
                                    </div>
                                    <div style="font-size: 2.2rem; margin-top: 10px; color: #fff;">
                                        ${matchData.totalRuns || 0}/${matchData.totalWickets || 0}
                                    </div>
                                `;
                            }
                        } else {
                            targetBox.style.display = 'none';
                            resultBox.style.display = 'none';
                        }
                        
                        // ব্যাটসম্যান ১
                        document.getElementById('batsman1NameDisplay').textContent = matchData.batsman1?.name || "PLAYER 1";
                        document.getElementById('batsman1RunsDisplay').textContent = matchData.batsman1?.runs || 0;
                        document.getElementById('batsman1BallsDisplay').textContent = matchData.batsman1?.balls || 0;
                        document.getElementById('batsman1SRDisplay').textContent = (matchData.batsman1?.strikerate || 0).toFixed(2);
                        
                        // ব্যাটসম্যান ২
                        document.getElementById('batsman2NameDisplay').textContent = matchData.batsman2?.name || "PLAYER 2";
                        document.getElementById('batsman2RunsDisplay').textContent = matchData.batsman2?.runs || 0;
                        document.getElementById('batsman2BallsDisplay').textContent = matchData.batsman2?.balls || 0;
                        document.getElementById('batsman2SRDisplay').textContent = (matchData.batsman2?.strikerate || 0).toFixed(2);
                        
                        // স্ট্রাইকার ইন্ডিকেটর
                        if (matchData.batsman1?.isStriker) {
                            document.getElementById('striker1Indicator').style.display = 'block';
                            document.getElementById('striker2Indicator').style.display = 'none';
                        } else {
                            document.getElementById('striker1Indicator').style.display = 'none';
                            document.getElementById('striker2Indicator').style.display = 'block';
                        }
                        
                        // বোলার
                        document.getElementById('bowlerNameDisplay').textContent = matchData.bowler?.name || "BOWLER 1";
                        document.getElementById('bowlerOversDisplay').textContent = matchData.bowler?.overs || "0.0";
                        document.getElementById('bowlerRunsDisplay').textContent = matchData.bowler?.runs || 0;
                        document.getElementById('bowlerWicketsDisplay').textContent = matchData.bowler?.wickets || 0;
                        document.getElementById('bowlerEconDisplay').textContent = (matchData.bowler?.economy || 0).toFixed(2);
                        
                        // ✅ শেষ ৬ বলের ডিসপ্লে আপডেট
                        updateRecentBalls(matchData.recentBalls || []);
                        
                        // রিসেন্ট অ্যাকটিভিটি
                        updateActivityList(matchData.runLog || []);
                        
                        // লাস্ট আপডেটেড
                        document.getElementById('lastUpdatedTime').textContent = matchData.lastUpdated || new Date().toLocaleTimeString();
                        
                        // স্ট্যাটিস্টিক্স আপডেট
                        updateStatistics(matchData);
                        
                        // ট্যাব কন্টেন্ট আপডেট
                        updateTabContent(matchData);
                        
                        // প্রিভিয়াস ডাটা সেভ
                        window.previousMatchData = matchData;
                        
                        document.getElementById('matchStatusDisplay').style.background = '#4CAF50';
                    }
                }, (error) => {
                    console.error("Error loading from Firebase:", error);
                    document.getElementById('matchStatusDisplay').style.background = '#f44336';
                    document.getElementById('matchStatusDisplay').textContent = "DISCONNECTED";
                });
            } catch (e) {
                console.log("Error in updateDisplay:", e);
            }
        }
        
        // স্ট্যাটিস্টিক্স আপডেট
        function updateStatistics(matchData) {
            // ম্যাচ ওভারভিউ স্ট্যাটস
            document.getElementById('statsTotalRuns').textContent = matchData.totalRuns || 0;
            document.getElementById('statsTotalWickets').textContent = matchData.totalWickets || 0;
            
            // রান রেট
            const totalBalls = matchData.totalBalls || 0;
            const totalOversDecimal = totalBalls / 6;
            const runRate = totalOversDecimal > 0 ? ((matchData.totalRuns || 0) / totalOversDecimal).toFixed(2) : "0.00";
            document.getElementById('statsRunRate').textContent = runRate;
            
            // রিকোয়ার্ড রান রেট
            if (matchData.innings === 2 && matchData.target) {
                const ballsRemaining = ((matchData.totalOvers || 20) * 6) - totalBalls;
                const runsNeeded = matchData.target - (matchData.totalRuns || 0);
                const requiredRR = ballsRemaining > 0 ? ((runsNeeded / ballsRemaining) * 6).toFixed(2) : "0.00";
                document.getElementById('statsRequiredRR').textContent = requiredRR;
            } else {
                document.getElementById('statsRequiredRR').textContent = "0.00";
            }
            
            // রান ডিস্ট্রিবিউশন ক্যালকুলেশন
            const runLog = matchData.runLog || [];
            let dotBalls = 0, singles = 0, doubles = 0, triples = 0, fours = 0, sixes = 0, extras = 0;
            
            runLog.forEach(log => {
                if (!log.isWicket && log.extraType === 'none') {
                    if (log.runs === 0) dotBalls++;
                    else if (log.runs === 1) singles++;
                    else if (log.runs === 2) doubles++;
                    else if (log.runs === 3) triples++;
                    else if (log.runs === 4) fours++;
                    else if (log.runs === 6) sixes++;
                }
                if (log.extraType !== 'none' || log.extraRuns > 0) {
                    extras++;
                }
            });
            
            document.getElementById('statsFours').textContent = fours;
            document.getElementById('statsSixes').textContent = sixes;
            document.getElementById('statsDotBalls').textContent = dotBalls;
            document.getElementById('statsExtras').textContent = extras;
            
            // চার্ট আপডেট
            updateCharts(matchData);
        }
        
        // চার্ট আপডেট
        function updateCharts(matchData) {
            // ম্যাচ প্রোগ্রেস চার্ট
            if (matchChart) {
                const totalBalls = matchData.totalBalls || 0;
                const overs = totalBalls / 6;
                const runs = matchData.totalRuns || 0;
                
                // ডাইনামিক ডেটা আপডেট
                const labels = ['0', '5', '10', '15', '20'];
                const dataPoints = [];
                
                for (let i = 0; i < labels.length; i++) {
                    const overPoint = parseInt(labels[i]);
                    if (overs >= overPoint) {
                        // রিয়েল-টাইম প্রোজেকশন
                        dataPoints.push(runs * (overPoint / Math.max(overs, 1)));
                    } else {
                        dataPoints.push(null);
                    }
                }
                
                matchChart.data.datasets[0].data = dataPoints;
                matchChart.update();
            }
            
            // রান ডিস্ট্রিবিউশন চার্ট
            if (runsChart) {
                const runLog = matchData.runLog || [];
                let distribution = [0, 0, 0, 0, 0, 0, 0];
                
                runLog.forEach(log => {
                    if (!log.isWicket && log.extraType === 'none') {
                        if (log.runs === 0) distribution[0]++;
                        else if (log.runs === 1) distribution[1]++;
                        else if (log.runs === 2) distribution[2]++;
                        else if (log.runs === 3) distribution[3]++;
                        else if (log.runs === 4) distribution[4]++;
                        else if (log.runs === 6) distribution[5]++;
                    }
                    if (log.extraType !== 'none' || log.extraRuns > 0) {
                        distribution[6]++;
                    }
                });
                
                runsChart.data.datasets[0].data = distribution;
                runsChart.update();
            }
        }
        
        // শেষ ৬ বলের ডিসপ্লে আপডেট
        function updateRecentBalls(recentBalls) {
            const container = document.getElementById('recentBallsContainer');
            container.innerHTML = '';
            
            const ballsToShow = [...recentBalls].reverse().slice(0, 6);
            
            if (ballsToShow.length === 0) {
                for (let i = 1; i <= 6; i++) {
                    const ballItem = document.createElement('div');
                    ballItem.className = 'ball-item';
                    ballItem.innerHTML = `
                        <div class="ball-number">${i}</div>
                        <div class="ball-value">-</div>
                        <div class="ball-type">-</div>
                    `;
                    container.appendChild(ballItem);
                }
                return;
            }
            
            ballsToShow.forEach((ball, index) => {
                const ballItem = document.createElement('div');
                ballItem.className = 'ball-item';
                
                if (ball === 'W') {
                    ballItem.classList.add('wicket');
                } else if (ball === '4') {
                    ballItem.classList.add('four');
                } else if (ball === '6') {
                    ballItem.classList.add('six');
                } else if (ball.startsWith('WD')) {
                    ballItem.classList.add('wide');
                } else if (ball.startsWith('NB')) {
                    ballItem.classList.add('noball');
                }
                
                if (index === 0) {
                    ballItem.classList.add('latest');
                }
                
                let ballValue = ball;
                let ballType = "run";
                
                if (ball === 'W') {
                    ballValue = 'W';
                    ballType = 'wicket';
                } else if (ball === '0') {
                    ballValue = '0';
                    ballType = 'dot';
                } else if (ball.startsWith('WD')) {
                    ballValue = ball.replace('WD+', '');
                    ballType = 'wide';
                } else if (ball.startsWith('NB')) {
                    ballValue = ball.replace('NB+', '');
                    ballType = 'noball';
                } else {
                    ballType = 'run';
                }
                
                ballItem.innerHTML = `
                    <div class="ball-number">${ballsToShow.length - index}</div>
                    <div class="ball-value">${ballValue}</div>
                    <div class="ball-type">${ballType}</div>
                `;
                
                container.appendChild(ballItem);
            });
            
            const emptySlots = 6 - ballsToShow.length;
            for (let i = 1; i <= emptySlots; i++) {
                const ballItem = document.createElement('div');
                ballItem.className = 'ball-item';
                ballItem.innerHTML = `
                    <div class="ball-number">${ballsToShow.length + i}</div>
                    <div class="ball-value">-</div>
                    <div class="ball-type">-</div>
                `;
                container.appendChild(ballItem);
            }
        }
        
        // অ্যাকটিভিটি লিস্ট আপডেট
        function updateActivityList(runLog) {
            const activityList = document.getElementById('activityList');
            activityList.innerHTML = '';
            
            const recentLogs = runLog.slice(-8).reverse();
            
            if (recentLogs.length === 0) {
                const emptyItem = document.createElement('div');
                emptyItem.className = 'activity-item';
                emptyItem.innerHTML = `
                    <span class="activity-runs">No activity yet</span>
                    <span class="activity-player">-</span>
                `;
                activityList.appendChild(emptyItem);
                return;
            }
            
            recentLogs.forEach(log => {
                const activityItem = document.createElement('div');
                activityItem.className = 'activity-item';
                
                let runsText = "";
                if (log.isWicket) {
                    runsText = 'Wicket';
                } else if (log.runs === 0 && log.extraType === 'none') {
                    runsText = 'Dot ball';
                } else if (log.runs > 0) {
                    runsText = `${log.runs} run${log.runs !== 1 ? 's' : ''}`;
                } else if (log.extraType === 'wide') {
                    runsText = `Wide +${log.extraRuns}`;
                } else if (log.extraType === 'noball') {
                    runsText = `No ball +${log.extraRuns}`;
                } else if (log.extraType === 'bye') {
                    runsText = `Bye +${log.runs || 1}`;
                } else if (log.extraType === 'legbye') {
                    runsText = `Leg bye +${log.runs || 1}`;
                } else {
                    runsText = `${log.extraType}`;
                }
                
                activityItem.innerHTML = `
                    <span class="activity-runs">${runsText}</span>
                    <span class="activity-player">${log.batsman}</span>
                `;
                
                activityList.appendChild(activityItem);
            });
        }
        
        // পেজ লোড হলে
        document.addEventListener('DOMContentLoaded', function() {
            console.log("Display panel loaded, initializing...");
            
            // ট্যাব সিস্টেম সেটআপ
            setupTabs();
            
            // গ্রাফ ইনিশিয়ালাইজেশন
            initializeCharts();
            
            // প্রিভিয়াস ডাটা স্টোরেজ ইনিশিয়ালাইজ
            window.previousMatchData = {};
            
            // প্রথম আপডেট
            updateDisplay();
            
            // প্রতি সেকেন্ডে আপডেট চেক
            setInterval(updateDisplay, 1000);
            
            // রিসাইজ ইভেন্টে গ্রাফ আপডেট
            window.addEventListener('resize', function() {
                if (matchChart) matchChart.resize();
                if (runsChart) runsChart.resize();
                if (battingProgressChart) battingProgressChart.resize();
                if (bowlingProgressChart) bowlingProgressChart.resize();
            });
            
            console.log("Display panel initialized successfully");
        });
    </script>
</body>
</html>
