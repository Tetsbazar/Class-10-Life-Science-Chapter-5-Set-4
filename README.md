<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>জীবন বিজ্ঞান কুইজ - অধ্যায় ৫ (সেট ৪ - ১০ মিনিট)</title>
    <style>
        :root {
            --primary-color: #27ae60;
            --primary-hover: #1e8449;
            --bg-color: #f4f9f4;
            --text-color: #2c3e50;
            --card-bg: #ffffff;
            --correct-color: #2ecc71;
            --wrong-color: #e74c3c;
            --timer-color: #d35400;
            --admin-color: #8e44ad;
            --next-set-color: #2980b9;
            --next-set-hover: #3498db;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: var(--card-bg);
            width: 100%;
            max-width: 800px;
            padding: 40px 30px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(39, 174, 96, 0.08);
            position: relative;
            height: fit-content;
        }

        h1 {
            text-align: center;
            color: var(--primary-hover);
            margin-bottom: 5px;
            font-size: 1.8em;
        }

        .subtitle {
            text-align: center;
            color: #7f8c8d;
            margin-bottom: 25px;
            font-size: 1em;
        }

        /* Login Section Styles */
        #login-section {
            display: block;
            max-width: 400px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #555;
        }

        .form-group input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            font-size: 1.1em;
            box-sizing: border-box;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus {
            border-color: var(--primary-color);
            outline: none;
        }

        .error-message {
            color: var(--wrong-color);
            text-align: center;
            font-weight: bold;
            margin-bottom: 15px;
            display: none;
        }

        /* Quiz, Admin & Limit Block Sections */
        #quiz-section, #admin-section, #limit-section {
            display: none;
        }

        .limit-box {
            text-align: center;
            padding: 30px;
            background-color: #fce4d6;
            border: 2px solid #f1948a;
            border-radius: 8px;
            color: #c0392b;
            font-size: 1.2em;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .question-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            font-weight: bold;
            color: #7f8c8d;
        }

        .timer-box {
            background-color: #fdf2e9;
            color: var(--timer-color);
            padding: 6px 15px;
            border-radius: 20px;
            border: 1px solid #fadbd8;
            font-size: 1.1em;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .question-text {
            font-size: 1.25em;
            font-weight: 600;
            margin-bottom: 20px;
            line-height: 1.5;
        }

        .options-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .option-item {
            background-color: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            padding: 15px 20px;
            margin-bottom: 12px;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .option-item:hover {
            border-color: var(--primary-color);
            background-color: #f4fbf6;
        }

        .option-item.selected {
            background-color: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1em;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            margin-top: 10px;
            transition: background-color 0.3s ease;
        }

        .btn:hover {
            background-color: var(--primary-hover);
        }

        /* Next Set Link Button */
        .btn-next-set {
            background-color: var(--next-set-color);
            text-align: center;
            text-decoration: none;
            display: block;
            box-sizing: border-box;
            font-size: 1.1em;
            font-weight: bold;
            color: white;
            padding: 15px 30px;
            border-radius: 8px;
            margin-top: 10px;
            transition: background-color 0.3s ease;
        }

        .btn-next-set:hover {
            background-color: var(--next-set-hover);
        }

        /* Admin Dashboard Table */
        .admin-title {
            color: var(--admin-color) !important;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            font-size: 1.05em;
        }

        th, td {
            border: 1px solid #e2e8f0;
            padding: 12px 15px;
            text-align: left;
        }

        th {
            background-color: #f1f5f9;
            color: #334155;
            font-weight: bold;
        }

        tr:nth-child(even) {
            background-color: #f8fafc;
        }

        /* Results Display */
        #result-section {
            display: none;
        }

        .score-board {
            text-align: center;
            padding: 20px;
            background: linear-gradient(135deg, #eaf2e8, #d5ebd5);
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .score-board h2 {
            margin: 0;
            color: #2c3e50;
            font-size: 1.8em;
        }

        .review-item {
            background-color: #fdfdfd;
            border: 1px solid #e0e0e0;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.02);
        }

        .review-q {
            font-size: 1.1em;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .review-ans {
            margin-bottom: 8px;
            font-size: 1em;
        }

        .ans-correct { color: var(--correct-color); font-weight: bold; }
        .ans-wrong { color: var(--wrong-color); font-weight: bold; }

        .explanation {
            background-color: #fff9e6;
            border-left: 4px solid #f1c40f;
            padding: 12px 15px;
            margin-top: 15px;
            font-size: 0.95em;
            color: #555;
            border-radius: 0 4px 4px 0;
        }

        .welcome-text {
            color: var(--primary-hover);
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="container">

    <!-- Login Section -->
    <div id="login-section">
        <h1>স্টুডেন্ট ও অ্যাডমিন লগইন</h1>
        <p class="subtitle">জীবন বিজ্ঞান প্র্যাকটিস সেট শুরু করতে নিচে লগইন করুন</p>

        <div class="form-group">
            <label for="username">ইউজারনেম (Username)</label>
            <input type="text" id="username" placeholder="আপনার ইউজারনেম দিন" autocomplete="off">
        </div>

        <div class="form-group">
            <label for="password">পাসওয়ার্ড (Password)</label>
            <input type="password" id="password" placeholder="আপনার গোপন পাসওয়ার্ড দিন">
        </div>

        <div class="error-message" id="error-message">ইউজারনেম অথবা পাসওয়ার্ড ভুল হয়েছে!</div>

        <button class="btn" id="login-btn">লগইন করুন</button>
    </div>

    <!-- Attempt Limit Exceeded Section -->
    <div id="limit-section">
        <div class="limit-box">
            ⚠️ দুঃখিত, আপনার এই সেটের জন্য নির্ধারিত ১০ বার পরীক্ষার লিমিট শেষ হয়ে গেছে!
        </div>
        <p style="text-align: center; color: #555;">আপনি আর নতুন করে এই কুইজটিতে অংশগ্রহণ করতে পারবেন না। পরবর্তী সুযোগের জন্য আপনার শিক্ষকের সাথে যোগাযোগ করুন।</p>
        <button class="btn" onclick="location.reload()">লগ আউট ও ফিরে যান</button>
    </div>

    <!-- Admin Panel Section -->
    <div id="admin-section">
        <h1 class="admin-title">📊 শিক্ষক ড্যাশবোর্ড (Admin Panel)</h1>
        <p class="subtitle">পরীক্ষার্থীদের লাইভ পারফরম্যান্স ও মক টেস্টের ফুল রিপোর্ট (সর্বোচ্চ ১০ বার লিমিট)</p>
        
        <table>
            <thead>
                <tr>
                    <th>ছাত্রের নাম (Username)</th>
                    <th>সর্বোচ্চ স্কোর (Best Score)</th>
                    <th>মোট কতবার দিয়েছে (Total Attempts)</th>
                    <th>স্ট্যাটাস (Status)</th>
                </tr>
            </thead>
            <tbody id="admin-table-body">
                <!-- Data injected via JS -->
            </tbody>
        </table>
        
        <button class="btn" style="background-color: var(--admin-color); margin-top: 30px;" onclick="clearReports()">সমস্ত রেকর্ড ও লিমিট রিসেট করুন</button>
        <button class="btn" onclick="location.reload()">লগ আউট করুন</button>
    </div>

    <!-- Quiz Section -->
    <div id="quiz-section">
        <h1>জীবন বিজ্ঞান কুইজ: অধ্যায় ৫</h1>
        <div class="subtitle">
            <span class="welcome-text">পরীক্ষার্থী: <span id="student-name"></span></span> | সেট ৪: পরিবেশ দূষণ (মাটি ও শব্দদূষণ)
        </div>

        <div class="question-header">
            <span id="q-counter">প্রশ্ন: ১ / ১৫</span>
            <div class="timer-box">
                ⏱️ সময় বাকি: <span id="timer-display">10:00</span>
            </div>
        </div>

        <div class="question-text" id="question-text">এখানে প্রশ্ন আসবে</div>
        <ul class="options-list" id="options-list">
            <!-- Options via JS -->
        </ul>

        <button class="btn" id="next-btn">পরবর্তী প্রশ্ন</button>
    </div>

    <!-- Result Section -->
    <div id="result-section">
        <div class="score-board">
            <h2>পরীক্ষা সম্পন্ন হয়েছে, <span id="result-student-name"></span>!</h2>
            <h1 style="margin-top: 10px;" id="final-score">স্কোর: 0 / 15</h1>
        </div>

        <!-- Set 5 Real Link Added Here -->
        <a href="https://tetsbazar.github.io/Class-10-Life-Science-Chapter-5-set-5/" target="_blank" class="btn-next-set">
            👉 পরবর্তী মক টেস্ট (সেট - ৫) দেওয়ার জন্য এখানে ক্লিক করুন
        </a>

        <h3 style="margin-top: 30px;">প্রশ্নের বিস্তারিত পর্যালোচনা:</h3>
        <div id="review-container">
            <!-- Review items via JS -->
        </div>
        <button class="btn" onclick="location.reload()">লগ আউট করুন</button>
    </div>

</div>

<script>
    // --- Login System Database ---
    const approvedStudents = {
        "anil7890": "12345677",
        "samir7890": "12345666",
        "rahul2024": "pass1234",
        "rohit999": "88889999",
        "suman007": "abcdef12",
        "Dhiren": "Dhiren1234",
        "Pradip": "Pradip1234",
        "Bijay": "Bijay1234",
        "admin": "admin1234" 
    };

    const attemptLimit = 10; // Maximum allowed exam attempts per student

    const loginSection = document.getElementById("login-section");
    const quizSection = document.getElementById("quiz-section");
    const adminSection = document.getElementById("admin-section");
    const limitSection = document.getElementById("limit-section");
    const adminTableBody = document.getElementById("admin-table-body");
    const usernameInput = document.getElementById("username");
    const passwordInput = document.getElementById("password");
    const loginBtn = document.getElementById("login-btn");
    const errorMessage = document.getElementById("error-message");
    const studentNameDisplay = document.getElementById("student-name");
    const resultStudentName = document.getElementById("result-student-name");

    let currentUsername = "";

    loginBtn.addEventListener("click", () => {
        const username = usernameInput.value.trim();
        const password = passwordInput.value.trim();

        if (approvedStudents[username] && approvedStudents[username] === password) {
            errorMessage.style.display = "none";
            loginSection.style.display = "none";
            currentUsername = username;

            if (username === "admin") {
                adminSection.style.display = "block";
                loadAdminData();
            } else {
                // Check Attempt Limit before starting
                const userReport = JSON.parse(localStorage.getItem(`quiz_report_ch5_s4_${currentUsername}`)) || { bestScore: 0, attempts: 0 };
                
                if (userReport.attempts >= attemptLimit) {
                    limitSection.style.display = "block";
                } else {
                    quizSection.style.display = "block";
                    studentNameDisplay.innerText = username;
                    resultStudentName.innerText = username;

                    loadQuestion();
                    startTimer(10 * 60); // 10 Minutes Timer
                }
            }
        } else {
            errorMessage.style.display = "block";
        }
    });

    // --- Admin Dashboard Storage ---
    function loadAdminData() {
        adminTableBody.innerHTML = "";
        Object.keys(approvedStudents).forEach(user => {
            if (user !== "admin") {
                const userReport = JSON.parse(localStorage.getItem(`quiz_report_ch5_s4_${user}`)) || { bestScore: "পরীক্ষা দেয়নি", attempts: 0 };
                
                let statusText = "চলমান";
                let statusColor = "#27ae60";
                if (userReport.attempts >= attemptLimit) {
                    statusText = "লকড (সীমা শেষ)";
                    statusColor = "var(--wrong-color)";
                } else if (userReport.attempts === 0) {
                    statusText = "অংশগ্রহণ করেনি";
                    statusColor = "#7f8c8d";
                }

                const row = document.createElement("tr");
                row.innerHTML = `
                    <td><strong>${user}</strong></td>
                    <td style="color: ${typeof userReport.bestScore === 'number' ? 'var(--primary-color)' : '#7f8c8d'}; font-weight: bold;">
                        ${typeof userReport.bestScore === 'number' ? userReport.bestScore + ' / 15' : userReport.bestScore}
                    </td>
                    <td><span style="background: #e2e8f0; padding: 3px 10px; border-radius: 10px; font-weight: bold;">${userReport.attempts} / ${attemptLimit} বার</span></td>
                    <td style="color: ${statusColor}; font-weight: bold;">${statusText}</td>
                `;
                adminTableBody.appendChild(row);
            }
        });
    }

    function clearReports() {
        if (confirm("আপনি কি নিশ্চিতভাবে সমস্ত ছাত্র-ছাত্রীর পরীক্ষার রেকর্ড ও অ্যাটেম্পট হিস্ট্রি ডিলিট করে লিমিট নতুন করে রিসেট করতে চান?")) {
            Object.keys(approvedStudents).forEach(user => {
                if (user !== "admin") {
                    localStorage.removeItem(`quiz_report_ch5_s4_${user}`);
                }
            });
            loadAdminData();
            alert("সমস্ত ডাটা এবং পরীক্ষার লিমিট সফলভাবে রিসেট করা হয়েছে।");
        }
    }

    // --- Life Science Chapter 5 Set 4 Question Data Bank ---
    const quizData = [
        {
            question: "১. মানুষের কানের জন্য শব্দের গ্রহণযোগ্য ও নিরাপদ মাত্রা কত ডেসিবেল (dB)?",
            options: ["২০ dB", "৬০ dB (ডেসিবেল)", "১০০ dB", "১৪০ dB"],
            answer: "৬০ dB (ডেসিবেল)",
            explanation: "৬০ ডেসিবেল পর্যন্ত শব্দ আমাদের কানের জন্য সম্পূর্ণ নিরাপদ। এর বেশি মাত্রার শব্দ নিয়মিত শুনলে মানসিক ও শারীরিক ক্ষতি হতে পারে।"
        },
        {
            question: "২. শব্দের কম্পাঙ্ক কত ডেসিবেল ছাড়িয়ে গেলে কানের পর্দা ফেটে গিয়ে স্থায়ী বধিরতা হতে পারে?",
            options: ["৩০-৪০ dB", "৫০-৬০ dB", "৯০-১২০ dB বা তার বেশি", "৭০ dB"],
            answer: "৯০-১২০ dB বা তার বেশি",
            explanation: "কারখানার ভারী মেশিন বা জেট প্লেনের তীব্র উচ্চ শব্দ (৯০ থেকে ১২০ dB-এর ওপরে) কানের পর্দাকে সরাসরি ক্ষতিগ্রস্ত করে স্থায়ী বধিরতা আনতে পারে।"
        },
        {
            question: "৩. মাটিতে উপস্থিত পারদ (Mercury) খাদ্যশৃঙ্খলের মাধ্যমে মানুষের দেহে গেলে কোন রোগ সৃষ্টি করে?",
            options: ["ডিসলেক্সিয়া", "মিনামাটা (Minamata)", "ইটাই ইটাই", "টাইফয়েড"],
            answer: "মিনামাটা (Minamata)",
            explanation: "জৈব পরিবর্ধনের কারণে পারদ খাদ্যশৃঙ্খলে প্রবেশ করে মানুষের স্নায়ুতন্ত্রের মারাত্মক ক্ষতি করে, যা ইতিহাসে জাপানের 'মিনামাটা' মহামারি নামে পরিচিত।"
        },
        {
            question: "৪. কাইটে বা মাটিতে উপস্থিত ক্যাডমিয়াম (Cd) দূষণের ফলে মানবদেহে কোন মারাত্মক রোগ হয়?",
            options: ["ইটাই ইটাই (Itai-itai)", "ব্ল্যাক লাং", "মিনামাটা", "ডিসলেক্সিয়া"],
            answer: "ইটাই ইটাই (Itai-itai)",
            explanation: "ক্যাডমিয়াম দূষণের ফলে মানুষের হাড় অত্যন্ত ভঙ্গুর হয়ে যায় এবং কিডনি নষ্ট হয়ে যায়। এই যন্ত্রণাদায়ক রোগটিকে ইটাই ইটাই বা আউচ-আউচ রোগ বলা হয়।"
        },
        {
            question: "৫. সিসা (Lead) দূষণের ফলে মানুষের শরীরে কোন রোগটি দেখা যায়?",
            options: ["ইটাই ইটাই", "ডিসলেক্সিয়া (Dyslexia)", "মিনামাটা", "কলেরা"],
            answer: "ডিসলেক্সিয়া (Dyslexia)",
            explanation: "সিসা মানবদেহে বিশেষ করে শিশুদের কেন্দ্রীয় স্নায়ুতন্ত্র ও মস্তিষ্কের বিকাশ ব্যাহত করে, যার ফলে পড়াশোনা শেখার অক্ষমতা বা ডিসলেক্সিয়া রোগটি ঘটে।"
        },
        {
            question: "৬.游戏中 বা মাটিতে উপস্থিত 'ক্লসট্রিডিয়াম টিটেনি' নামক ব্যাকটেরিয়া মানুষের কাটা বা ক্ষতস্থান দিয়ে শরীরে প্রবেশ করলে কোন রোগ হয়?",
            options: ["টিটেনাস (Tetanus)", "ক্যানসার", "ব্রঙ্কাইটিস", "টাইফয়েড"],
            answer: "টিটেনাস (Tetanus)",
            explanation: "টিটেনাস বা ধনুষ্টংকার রোগটি মাটি থেকে ক্ষতস্থানের মাধ্যমে ছড়ায়। এটি স্নায়ুতন্ত্রকে অকেজো করে পেশিতে তীব্র ও যন্ত্রণাদায়ক খিঁচুনি সৃষ্টি করে।"
        },
        {
            question: "৭. কৃষিজমিতে ব্যবহৃত আগাছানাশকের (Weedicide) একটি উদাহরণ হলো—",
            options: ["ইউরিয়া", "BHC", "সিমাজিন বা 2,4-D", "গোবর সার"],
            answer: "সিমাজিন বা 2,4-D",
            explanation: "সিমাজিন এবং 2,4-D (ডাইক্লোরোফেনক্সি অ্যাসিটিক অ্যাসিড) হলো কৃত্রিম আগাছানাশক। এগুলো ক্ষতিকারক উদ্ভিদ মারলেও মাটিতে মিশে দীর্ঘস্থায়ী মাটি দূষণ ঘটায়।"
        },
        {
            question: "৮. শব্দদূষণের ফলে মানুষের হৃৎপিণ্ড বা রক্তসংবহনতন্ত্রে কী প্রভাব পড়ে?",
            options: ["রক্তচাপ কমে যায়", "রক্তচাপ (Blood pressure) এবং হৃৎস্পন্দন বৃদ্ধি পায়", "রক্তাল্পতা দেখা যায়", "কোনো প্রভাব পড়ে না"],
            answer: "রক্তচাপ (Blood pressure) এবং হৃৎস্পন্দন বৃদ্ধি পায়",
            explanation: "তীব্র শব্দের কারণে শরীরের সিমপ্যাথেটিক স্নায়ুতন্ত্র উত্তেজিত হয় এবং বেশি পরিমাণে অ্যাড্রিনালিন হরমোন ক্ষরণের ফলে রক্তচাপ ও হার্টবিট তাৎক্ষণিক বেড়ে যায়।"
        },
        {
            question: "৯. তীব্র শব্দদূষণের কারণে পরিপাকতন্ত্রের ওপর কী কুপ্রভাব পড়তে পারে?",
            options: ["হজম দ্রুত হয়", "অধিক HCl ক্ষরণের ফলে গ্যাস্ট্রিক আলসারের সম্ভাবনা বাড়ে", "ডায়ারিয়া হয়", "লালা ক্ষরণ বাড়ে"],
            answer: "অধিক HCl ক্ষরণের ফলে গ্যাস্ট্রিক আলসারের সম্ভাবনা বাড়ে",
            explanation: "ক্রমাগত শব্দদূষণ শরীরে এক ধরণের মানসিক চাপ (Stress) তৈরি করে, যার ফলে পাকস্থলীতে পরিপাক রস হিসেবে অতিরিক্ত হাইড্রোক্লোরিক অ্যাসিড (HCl) ক্ষরিত হয়ে আলসার তৈরি করে।"
        },
        {
            question: "১০. বন্যপ্রাণীদের ওপর শব্দদূষণের প্রভাব সম্পর্কে কোনটি সঠিক?",
            options: ["পাখিরা বেশি গান গায়", "বন্যজন্তুদের স্নায়ুযন্ত্র ক্ষতিগ্রস্ত হয় এবং পরিযায়ী পাখিরা নির্দিষ্ট এলাকায় আসা বন্ধ করে দেয়", "প্রাণীদের প্রজনন বাড়ে", "বাঘের সংখ্যা বাড়ে"],
            answer: "বন্যজন্তুদের স্নায়ুযন্ত্র ক্ষতিগ্রস্ত হয় এবং পরিযায়ী পাখিরা নির্দিষ্ট এলাকায় আসা বন্ধ করে দেয়",
            explanation: "উচ্চ শব্দ বন্যপ্রাণীদের স্বাভাবিক আচার-আচরণ ব্যাহত করে। তারা ভয় পেয়ে মাইগ্রেশনের পথ পরিবর্তন করে বা নিজেদের সুরক্ষিত আশ্রয় ছেড়ে পালিয়ে যায়।"
        },
        {
            question: "১১. BHC, প্যারাথিয়ন, ম্যালাথিয়ন ইত্যাদি আসলে কী ধরনের রাসায়নিক?",
            options: ["আগাছানাশক", "ছত্রাকনাশক", "রাসায়নিক সার", "রাসায়নিক কীটনাশক"],
            answer: "রাসায়নিক কীটনাশক",
            explanation: "এগুলো ক্ষতিকারক পোকা ধ্বংস করতে ব্যবহৃত তীব্র রাসায়নিক কীটনাশক (Insecticide)। এগুলো বৃষ্টির জলের সাথে ধুয়ে মাটিতে ও জলাশয়ে মিশে মারাত্মক দূষণ ঘটায়।"
        },
        {
            question: "১২. গর্ভবতী মহিলাদের ওপর তীব্র শব্দদূষণের একটি ভয়ংকর প্রভাব কী হতে পারে?",
            options: ["মানসিক ও শারীরিক বিকলাঙ্গ শিশুর জন্মহার বাড়তে পারে", "শিশু দ্রুত হাঁটে", "শিশুর শ্রবণশক্তি খুব ভালো হয়", "কোনো প্রভাব পড়ে না"],
            answer: "মানসিক ও শারীরিক বিকলাঙ্গ শিশুর জন্মহার বাড়তে পারে",
            explanation: "গর্ভস্থ ভ্রূণ উচ্চ শব্দের কারণে মারাত্মকভাবে প্রভাবিত হয়। মায়ের উচ্চ রক্তচাপ ও মানসিক দুশ্চিন্তার কারণে ভ্রূণের রক্ত সঞ্চালন ব্যাহত হয়ে বিকলাঙ্গ শিশুর জন্মের ঝুঁকি বাড়ে।"
        },
        {
            question: "১৩. শব্দদূষণের একটি মানসিক বা মনস্তাত্ত্বিক প্রভাব কোনটি?",
            options: ["স্মৃতিশক্তি বৃদ্ধি পাওয়া", "খিটখিটে মেজাজ বেড়ে যাওয়া এবং কৌতূহল কমে যাওয়া", "ভালো ঘুম হওয়া", "মন শান্ত হওয়া"],
            answer: "খিটখিটে মেজাজ বেড়ে যাওয়া এবং কৌতূহল কমে যাওয়া",
            explanation: "একটানা উচ্চ শব্দের মধ্যে থাকলে মানুষের ক্লান্তি ও অনিদ্রা দেখা দেয়। এর ফলে চিন্তাশক্তি হ্রাস পায়, মেজাজ অত্যন্ত খিটখিটে হয় এবং কাজে মনোযোগ দেওয়া অসম্ভব হয়ে পড়ে।"
        },
        {
            question: "১৪. নিচের কোনটি মাটি দূষণের একটি প্রধান কারণ?",
            options: ["গাছের পাতা পচে যাওয়া", "কেঁচোর উপস্থিতি", "মাটিতে প্লাস্টিক ও পলিথিন জমা হওয়া", "বৃষ্টি হওয়া"],
            answer: "মাটিতে প্লাস্টিক ও পলিথিন জমা হওয়া",
            explanation: "প্লাস্টিক ও পলিথিন হলো নন-বায়োডিগ্রেডেবল বা অভঙ্গুর বর্জ্য। এগুলো মাটির কণার বন্ধন আলগা করে দেয়, উদ্ভিদের মূলের স্বাভাবিক বৃদ্ধিতে বাধা দেয় এবং মাটি বন্ধ্যা করে তোলে।"
        },
        {
            question: "১৫. জনবিস্ফোরণ বা ক্রমবর্ধমান জনসংখ্যার ফলে নিচের কোন সমস্যাটি প্রধান হয়ে দাঁড়াচ্ছে?",
            options: ["অরণ্য ও জলাভূমি ধ্বংস করে কৃষিজমি ও বাসগৃহ নির্মাণ", "বায়ুদূষণ কমে যাওয়া", "বন্যপ্রাণীর সংখ্যা বৃদ্ধি", "ভূগর্ভস্থ জলের স্তর ওপরে উঠে আসা"],
            answer: "অরণ্য ও জলাভূমি ধ্বংস করে কৃষিজমি ও বাসগৃহ নির্মাণ",
            explanation: "মানুষের ক্রমবর্ধমান অতিরিক্ত আবাসন ও খাদ্যের জোগান দিতে প্রতিদিন পৃথিবীর বুক থেকে সবুজ বনভূমি উজাড় করা হচ্ছে এবং মূল্যবান প্রাকৃতিক জলাভূমিগুলো মাটি ফেলে ভরাট করে ফেলা হচ্ছে।"
        }
    ];

    let currentQuestionIndex = 0;
    let score = 0;
    let selectedOption = "";
    let userAnswers = [];
    let timerInterval;

    const questionTextEl = document.getElementById("question-text");
    const optionsListEl = document.getElementById("options-list");
    const nextBtn = document.getElementById("next-btn");
    const qCounterEl = document.getElementById("q-counter");
    const timerDisplayEl = document.getElementById("timer-display");

    const resultSection = document.getElementById("result-section");
    const reviewContainer = document.getElementById("review-container");
    const finalScoreEl = document.getElementById("final-score");

    function startTimer(durationInSeconds) {
        let timeRemaining = durationInSeconds;
        
        timerInterval = setInterval(() => {
            let minutes = Math.floor(timeRemaining / 60);
            let seconds = timeRemaining % 60;

            minutes = minutes < 10 ? "0" + minutes : minutes;
            seconds = seconds < 10 ? "0" + seconds : seconds;

            timerDisplayEl.innerText = `${minutes}:${seconds}`;

            if (timeRemaining <= 0) {
                clearInterval(timerInterval);
                alert("আপনার কুইজের নির্ধারিত ১০ মিনিট সময় শেষ হয়ে গেছে! কুইজটি স্বয়ংক্রিয়ভাবে সাবমিট করা হচ্ছে।");
                showResults();
            }
            timeRemaining--;
        }, 1000);
    }

    function loadQuestion() {
        selectedOption = "";
        const currentData = quizData[currentQuestionIndex];

        qCounterEl.innerText = `প্রশ্ন: ${currentQuestionIndex + 1} / ${quizData.length}`;
        questionTextEl.innerText = currentData.question;
        optionsListEl.innerHTML = "";

        if(currentQuestionIndex === quizData.length - 1) {
            nextBtn.innerText = "কুইজ সম্পূর্ণ সাবমিট করুন";
            nextBtn.style.backgroundColor = "#27ae60";
        } else {
            nextBtn.innerText = "পরবর্তী প্রশ্ন";
            nextBtn.style.backgroundColor = "var(--primary-color)";
        }

        currentData.options.forEach(option => {
            const li = document.createElement("li");
            li.classList.add("option-item");
            li.innerText = option;
            li.onclick = () => selectOption(li, option);
            optionsListEl.appendChild(li);
        });
    }

    function selectOption(li, option) {
        const allOptions = document.querySelectorAll(".option-item");
        allOptions.forEach(opt => opt.classList.remove("selected"));
        li.classList.add("selected");
        selectedOption = option;
    }

    function saveStudentReport(finalScore) {
        let userReport = JSON.parse(localStorage.getItem(`quiz_report_ch5_s4_${currentUsername}`)) || { bestScore: 0, attempts: 0 };
        
        userReport.attempts += 1; 
        if (finalScore > userReport.bestScore) {
            userReport.bestScore = finalScore; 
        }

        localStorage.setItem(`quiz_report_ch5_s4_${currentUsername}`, JSON.stringify(userReport));
    }

    function showResults() {
        clearInterval(timerInterval);
        quizSection.style.display = "none";
        resultSection.style.display = "block";
        finalScoreEl.innerText = `স্কোর: ${score} / ${quizData.length}`;

        saveStudentReport(score);

        reviewContainer.innerHTML = ""; 
        quizData.forEach((item, index) => {
            const userAnswer = userAnswers[index];
            const isCorrect = userAnswer === item.answer;

            const reviewHtml = `
                <div class="review-item">
                    <div class="review-q">${item.question}</div>
                    <div class="review-ans">
                        আপনার উত্তর: <span class="${isCorrect ? 'ans-correct' : 'ans-wrong'}">
                            ${userAnswer ? userAnswer : 'উত্তর দেননি (Skipped/Time Out)'}
                        </span>
                    </div>
                    ${!isCorrect ? `<div class="review-ans">সঠিক উত্তর: <span class="ans-correct">${item.answer}</span></div>` : ''}
                    <div class="explanation">
                        <strong>ব্যাখ্যা:</strong> ${item.explanation}
                    </div>
                </div>
            `;
            reviewContainer.innerHTML += reviewHtml;
        });
    }

    nextBtn.addEventListener("click", () => {
        if (selectedOption === "") {
            const confirmSkip = confirm("আপনি কোনো অপশন সিলেক্ট করেননি। আপনি কি এই প্রশ্নটি স্কিপ (Skip) করতে চান?");
            if (!confirmSkip) {
                return; 
            }
            userAnswers[currentQuestionIndex] = null; 
        } else {
            userAnswers[currentQuestionIndex] = selectedOption;
            if (selectedOption === quizData[currentQuestionIndex].answer) {
                score++;
            }
        }

        currentQuestionIndex++;

        if (currentQuestionIndex < quizData.length) {
            loadQuestion();
        } else {
            showResults();
        }
    });
</script>

</body>
</html>
