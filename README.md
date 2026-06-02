<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Chinese Pronunciation Coach</title>
    <style>
        :root {
            --primary: #6366f1;
            --primary-hover: #4f46e5;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --background: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #e0e7ff 0%, #f1f5f9 100%);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .app-card {
            background: var(--card-bg);
            border-radius: 24px;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            width: 100%;
            max-width: 550px;
            padding: 40px;
            transition: all 0.3s ease;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        header h1 {
            font-size: 26px;
            font-weight: 800;
            color: var(--primary);
            letter-spacing: -0.5px;
        }

        header p {
            color: var(--text-muted);
            font-size: 14px;
            margin-top: 5px;
        }

        .display-card {
            background: #f1f5f9;
            border-radius: 16px;
            padding: 30px 20px;
            text-align: center;
            margin-bottom: 25px;
            position: relative;
            border: 1px solid #e2e8f0;
        }

        .zh-text {
            font-size: 42px;
            font-weight: 700;
            color: #000;
            margin-bottom: 8px;
            letter-spacing: 2px;
        }

        .py-text {
            font-size: 18px;
            color: var(--primary);
            font-weight: 500;
        }

        .action-zone {
            display: flex;
            gap: 15px;
            margin-bottom: 25px;
        }

        .btn {
            flex: 1;
            padding: 14px 20px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-listen {
            background-color: #e0e7ff;
            color: var(--primary);
        }

        .btn-listen:hover { background-color: #c7d2fe; }

        .btn-speak {
            background-color: var(--primary);
            color: white;
            flex: 2;
            box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
        }

        .btn-speak:hover { background-color: var(--primary-hover); }

        .btn-speak.recording {
            background-color: var(--danger);
            animation: pulse 1.5s infinite;
            box-shadow: 0 4px 12px rgba(239, 68, 68, 0.3);
        }

        @keyframes pulse {
            0 { transform: scale(1); }
            50% { transform: scale(1.02); }
            100% { transform: scale(1); }
        }

        .result-card {
            background: #fafafa;
            border-radius: 16px;
            padding: 25px;
            border: 1px solid #e2e8f0;
            display: none;
            animation: fadeIn 0.4s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .result-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .score-badge {
            font-size: 36px;
            font-weight: 800;
        }

        .user-say {
            font-size: 15px;
            color: var(--text-muted);
            margin-bottom: 15px;
            line-height: 1.5;
        }

        .user-say span {
            color: var(--text-main);
            font-weight: 600;
            background: #f1f5f9;
            padding: 2px 8px;
            border-radius: 6px;
        }

        .feedback-text {
            font-size: 15px;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .btn-next {
            background-color: var(--success);
            color: white;
            width: 100%;
        }
        .btn-next:hover { opacity: 0.9; }

        .disabled {
            opacity: 0.6;
            cursor: not-allowed !important;
            pointer-events: none;
        }
    </style>
</head>
<body>

<div class="app-card">
    <header>
        <h1>AI 汉语发音 Coach</h1>
        <p>Luyện phát âm tiếng Trung chuẩn xác với AI</p>
    </header>

    <div class="display-card">
        <div class="zh-text" id="zhText">你好</div>
        <div class="py-text" id="pyText">Nǐ hǎo</div>
    </div>

    <div class="action-zone">
        <button class="btn btn-listen" id="listenBtn">🔊 Nghe mẫu</button>
        <button class="btn btn-speak" id="speakBtn">🎙️ Bắt đầu nói</button>
    </div>

    <div class="result-card" id="resultCard">
        <div class="result-header">
            <span style="font-weight: 600; color: var(--text-muted)">Điểm số của bạn:</span>
            <span class="score-badge" id="scoreBadge">0%</span>
        </div>
        <p class="user-say">Hệ thống nghe được: <span id="spokenWords">...</span></p>
        <p class="feedback-text" id="feedbackText">Đang phân tích...</p>
        
        <button class="btn btn-next" id="nextBtn">Câu tiếp theo ➔</button>
    </div>
</div>

<script>
    const DATA_SET = [
        { zh: "你好", py: "Nǐ hǎo" },
        { zh: "谢谢你", py: "Xièxie nǐ" },
        { zh: "今天天气很好", py: "Jīntiān tiānqì hěn hǎo" },
        { zh: "我想学汉语", py: "Wǒ xiǎng xué hànyǔ" },
        { zh: "你吃饭了吗", py: "Nǐ chī fàn le ma?" },
        { zh: "很高兴认识你", py: "Hěn gāoxìng rènshí nǐ" }
    ];

    class PronunciationApp {
        constructor() {
            this.currentIndex = 0;
            this.recognition = null;
            this.isRecording = false;

            this.initElements();
            this.initSpeechRecognition();
            this.initEvents();
            this.renderPhrase();
        }

        initElements() {
            this.zhText = document.getElementById('zhText');
            this.pyText = document.getElementById('pyText');
            this.listenBtn = document.getElementById('listenBtn');
            this.speakBtn = document.getElementById('speakBtn');
            this.resultCard = document.getElementById('resultCard');
            this.scoreBadge = document.getElementById('scoreBadge');
            this.spokenWords = document.getElementById('spokenWords');
            this.feedbackText = document.getElementById('feedbackText');
            this.nextBtn = document.getElementById('nextBtn');
        }

        initSpeechRecognition() {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            if (!SpeechRecognition) {
                alert("Trình duyệt không hỗ trợ Nhận diện giọng nói. Hãy dùng Google Chrome!");
                this.speakBtn.classList.add('disabled');
                return;
            }
            this.recognition = new SpeechRecognition();
            this.recognition.lang = 'zh-CN';
            this.recognition.interimResults = false;
            this.recognition.maxAlternatives = 1;

            this.recognition.onresult = (e) => this.handleSpeechResult(e);
            this.recognition.onerror = (e) => this.handleSpeechError(e);
            this.recognition.onend = () => this.toggleRecordingState(false);
        }

        initEvents() {
            this.listenBtn.addEventListener('click', () => this.playTTS());
            this.speakBtn.addEventListener('click', () => this.handleSpeakClick());
            this.nextBtn.addEventListener('click', () => this.nextPhrase());
        }

        renderPhrase() {
            const current = DATA_SET[this.currentIndex];
            this.zhText.textContent = current.zh;
            this.pyText.textContent = current.py;
            this.resultCard.style.display = 'none';
        }

        playTTS() {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel(); 
                const utterance = new SpeechSynthesisUtterance(DATA_SET[this.currentIndex].zh);
                utterance.lang = 'zh-CN';
                utterance.rate = 0.85; 
                window.speechSynthesis.speak(utterance);
            } else {
                alert("Thiết bị của bạn không hỗ trợ phát âm tiếng!");
            }
        }

        handleSpeakClick() {
            if (!this.recognition) return;
            if (this.isRecording) {
                this.recognition.stop();
            } else {
                this.resultCard.style.display = 'none';
                this.recognition.start();
                this.toggleRecordingState(true);
            }
        }

        toggleRecordingState(isListening) {
            this.isRecording = isListening;
            if (isListening) {
                this.speakBtn.innerHTML = "🛑 Đang nghe... Bấm để dừng";
                this.speakBtn.classList.add('recording');
                this.listenBtn.classList.add('disabled');
            } else {
                this.speakBtn.innerHTML = "🎙️ Bắt đầu nói";
                this.speakBtn.classList.remove('recording');
                this.listenBtn.classList.remove('disabled');
            }
        }

        handleSpeechResult(event) {
            const transcript = event.results[0][0].transcript;
            const cleanSpoken = transcript.replace(/[\s精神。，？！、.,?!]/g, "");
            const cleanTarget = DATA_SET[this.currentIndex].zh.replace(/[\s精神。，？！、.,?!]/g, "");

            this.spokenWords.textContent = transcript;

            const score = this.calculateLevenshteinScore(cleanSpoken, cleanTarget);
            this.displayResults(score);
        }

        calculateLevenshteinScore(s1, s2) {
            if (s1 === s2) return 100;
            if (s1.length === 0) return 0;
            if (s2.length === 0) return 0;

            const matrix = [];
            for (let i = 0; i <= s2.length; i++) matrix[i] = [i];
            for (let j = 0; j <= s1.length; j++) matrix[0][j] = j;

            for (let i = 1; i <= s2.length; i++) {
                for (let j = 1; j <= s1.length; j++) {
                    if (s2.charAt(i - 1) === s1.charAt(j - 1)) {
                        matrix[i][j] = matrix[i - 1][j - 1];
                    } else {
                        matrix[i][j] = Math.min(
                            matrix[i - 1][j - 1] + 1, 
                            matrix[i][j - 1] + 1,     
                            matrix[i - 1][j] + 1      
                        );
                    }
                }
            }

            const distance = matrix[s2.length][s1.length];
            const maxLength = Math.max(s1.length, s2.length);
            const accuracy = ((maxLength - distance) / maxLength) * 100;
            return Math.max(0, Math.round(accuracy));
        }

        displayResults(score) {
            this.scoreBadge.textContent = `${score}%`;
            this.resultCard.style.display = 'block';

            if (score >= 85) {
                this.scoreBadge.style.color = this.getColor('--success');
                this.feedbackText.textContent = "🥳 Quá xuất sắc! Phát âm chuẩn như người bản xứ vậy.";
                this.feedbackText.style.color = this.getColor('--success');
            } else if (score >= 60) {
                this.scoreBadge.style.color = this.getColor('--warning');
                this.feedbackText.textContent = "👍 Khá tốt! Sai sót nhỏ không đáng kể, cố gắng sửa một chút nhé.";
                this.feedbackText.style.color = this.getColor('--warning');
            } else {
                this.scoreBadge.style.color = this.getColor('--danger');
                this.feedbackText.textContent = "😢 Chưa chính xác. Bạn hãy nhấn 'Nghe mẫu' rồi thử phát âm lại xem.";
                this.feedbackText.style.color = this.getColor('--danger');
            }
        }

        handleSpeechError(event) {
            this.toggleRecordingState(false);
            if(event.error !== 'no-speech') {
                alert(`Lỗi hệ thống: ${event.error}. Vui lòng kiểm tra micro!`);
            }
        }

        nextPhrase() {
            this.currentIndex = (this.currentIndex + 1) % DATA_SET.length;
            this.renderPhrase();
        }

        getColor(name) {
            return getComputedStyle(document.documentElement).getPropertyValue(name).trim();
        }
    }

    window.addEventListener('DOMContentLoaded', () => {
        new PronunciationApp();
    });
</script>
</body>
</html>
