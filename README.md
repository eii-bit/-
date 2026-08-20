<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>共テ数学2027</title>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
    :root { --primary: #2563eb; --bg: #f8fafc; --text: #1e293b; --danger: #ef4444; --success: #22c55e; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 20px; line-height: 1.6; }
    .container { max-width: 800px; margin: 0 auto; }
    .card { background: white; border-radius: 12px; padding: 24px; margin-bottom: 20px; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
    h1, h2, h3 { color: var(--primary); margin-top: 0; }
    button { background: var(--primary); color: white; border: none; padding: 14px 20px; border-radius: 8px; font-size: 16px; font-weight: bold; cursor: pointer; width: 100%; margin-top: 12px; transition: opacity 0.2s; }
    button:hover { opacity: 0.9; }
    .btn-secondary { background: #e2e8f0; color: var(--text); text-align: left; }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-danger { background: var(--danger); }
    .grid { display: grid; grid-template-columns: 1fr; gap: 12px; margin-top: 20px; }
    .stat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-bottom: 20px; }
    .stat-box { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; text-align: center; background: #fff; }
    .stat-value { font-size: 24px; font-weight: bold; color: var(--primary); }
    .hidden { display: none; }
    select { width: 100%; padding: 14px; margin-top: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 16px; background: white; }
    .explanation-box { margin-top: 20px; padding: 16px; background: #f0fdf4; border-left: 4px solid var(--success); border-radius: 4px; }
    .badge { display: inline-block; padding: 4px 8px; background: #dbeafe; color: var(--primary); border-radius: 4px; font-size: 14px; font-weight: bold; margin-bottom: 8px; }
</style>
</head>
<body>
<div class="container">
    <!-- ダッシュボード -->
    <div id="dashboard" class="card">
        <h1>共通テスト数学 2027</h1>
        <p>基礎を完全に固めて7割を確実に取るための専用アプリ</p>
        
        <div class="stat-grid">
            <div class="stat-box">
                <div>基礎完成度</div>
                <div class="stat-value" id="overall-score">0%</div>
            </div>
            <div class="stat-box">
                <div>解答数</div>
                <div class="stat-value" id="solved-count">0問</div>
            </div>
        </div>

        <button onclick="startStudy()">ランダム特訓を始める（1問）</button>
        <button class="btn-secondary" onclick="resetData()" style="background:#ffeeee; color:#c00; margin-top:20px;">学習データをリセット</button>
    </div>

    <!-- 問題出題画面 -->
    <div id="study-area" class="card hidden">
        <div id="question-container"></div>
    </div>

    <!-- 正解・解説画面 -->
    <div id="correct-screen" class="card hidden">
        <h2 style="color: var(--success);">正解！よくできました</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="returnToDashboard()">ダッシュボードに戻る</button>
        <button class="btn-secondary" onclick="startStudy()" style="text-align:center;">次の問題を解く</button>
    </div>

    <!-- ミス分析画面 -->
    <div id="error-analysis" class="card hidden">
        <h2 style="color: var(--danger);">不正解... ミスの原因は何ですか？</h2>
        <p id="error-question-info" style="font-weight: bold;"></p>
        <select id="mistake-reason">
            <option value="知識不足・公式忘れ">知識不足・公式忘れ</option>
            <option value="条件見落とし・問題文誤読">条件見落とし・問題文誤読</option>
            <option value="計算ミス">計算ミス</option>
            <option value="時間切れ・焦り">時間切れ・焦り</option>
        </select>
        <button class="btn-danger" onclick="saveMistakeAndReturn()">分析を保存してダッシュボードへ</button>
    </div>
</div>

<script>
    // 2027年共通テスト出題範囲に基づく問題データベース
    const questionBank = [
        {
            id: 1,
            topic: "二次関数 (数I)",
            level: "Lv2: 典型問題",
            text: "関数 \\( y = x^2 - 4x + 3 \\ (0 \\leqq x \\leqq 3) \\) の最小値とそのときの \\( x \\) の値を求めよ。",
            choices: [
                { text: "\\( x=2 \\) のとき 最小値 \\( -1 \\)", isCorrect: true },
                { text: "\\( x=0 \\) のとき 最小値 \\( 3 \\)", isCorrect: false },
                { text: "\\( x=3 \\) のとき 最小値 \\( 0 \\)", isCorrect: false },
                { text: "\\( x=1 \\) のとき 最小値 \\( 0 \\)", isCorrect: false }
            ],
            explanation: "【解説】平方完成すると \\( y = (x-2)^2 - 1 \\) となります。定義域 \\( 0 \\leqq x \\leqq 3 \\) の中に頂点の \\( x=2 \\) が含まれているため、頂点で最小値 \\( -1 \\) をとります。"
        },
        {
            id: 2,
            topic: "数列 (数B)",
            level: "Lv2: 典型問題",
            text: "初項 3, 公差 4 の等差数列 \\( \\{a_n\\} \\) の一般項 \\( a_n \\) を求めよ。",
            choices: [
                { text: "\\( a_n = 4n - 1 \\)", isCorrect: true },
                { text: "\\( a_n = 4n + 3 \\)", isCorrect: false },
                { text: "\\( a_n = 3n + 4 \\)", isCorrect: false },
                { text: "\\( a_n = 3n - 1 \\)", isCorrect: false }
            ],
            explanation: "【解説】等差数列の一般項の公式 \\( a_n = a + (n-1)d \\) に \\( a=3, d=4 \\) を代入します。\\( a_n = 3 + 4(n-1) = 4n - 1 \\) となります。"
        },
        {
            id: 3,
            topic: "ベクトル (数C)",
            level: "Lv1: 基礎確認",
            text: "\\( |\\vec{a}| = 2 \\), \\( |\\vec{b}| = 3 \\) で、\\( \\vec{a} \\) と \\( \\vec{b} \\) のなす角が \\( 60^\\circ \\) のとき、内積 \\( \\vec{a} \\cdot \\vec{b} \\) を求めよ。",
            choices: [
                { text: "\\( 3 \\)", isCorrect: true },
                { text: "\\( 6 \\)", isCorrect: false },
                { text: "\\( 3\\sqrt{3} \\)", isCorrect: false },
                { text: "\\( \\sqrt{3} \\)", isCorrect: false }
            ],
            explanation: "【解説】内積の定義 \\( \\vec{a} \\cdot \\vec{b} = |\\vec{a}||\\vec{b}| \\cos\\theta \\) より、\\( 2 \\times 3 \\times \\cos 60^\\circ = 6 \\times \\frac{1}{2} = 3 \\) です。"
        },
        {
            id: 4,
            topic: "場合の数と確率 (数A)",
            level: "Lv1: 基礎確認",
            text: "8人の中から3人の委員を選ぶ方法は何通りあるか。",
            choices: [
                { text: "\\( 56 \\) 通り", isCorrect: true },
                { text: "\\( 336 \\) 通り", isCorrect: false },
                { text: "\\( 24 \\) 通り", isCorrect: false },
                { text: "\\( 21 \\) 通り", isCorrect: false }
            ],
            explanation: "【解説】「選ぶだけ（順序を問わない）」なので組合せ \\( \\mathrm{C} \\) を使います。\\( {}_8\\mathrm{C}_3 = \\frac{8 \\times 7 \\times 6}{3 \\times 2 \\times 1} = 56 \\) です。"
        }
    ];

    let currentQ = null;

    // データ読み込み・初期化
    function loadData() {
        let data = localStorage.getItem('math_app_data');
        if (!data) {
            data = { score: 10, solved: 0, mistakes: [] };
            localStorage.setItem('math_app_data', JSON.stringify(data));
        }
        return JSON.parse(data);
    }

    function saveData(data) {
        localStorage.setItem('math_app_data', JSON.stringify(data));
    }

    function updateDashboard() {
        const data = loadData();
        document.getElementById('overall-score').innerText = `${data.score}%`;
        document.getElementById('solved-count').innerText = `${data.solved}問`;
    }

    // 学習開始（ランダム抽出 ＆ 選択肢シャッフル）
    function startStudy() {
        const randomIndex = Math.floor(Math.random() * questionBank.length);
        currentQ = questionBank[randomIndex];

        // 選択肢をディープコピーしてシャッフル
        let shuffledChoices = [...currentQ.choices].sort(() => Math.random() - 0.5);

        let html = `
            <div class="badge">${currentQ.topic} / ${currentQ.level}</div>
            <p style="font-size: 18px; font-weight: bold; margin-top: 10px;">${currentQ.text}</p>
            <div class="grid">
        `;

        shuffledChoices.forEach(choice => {
            // エスケープやコールバックの安全な引き渡し
            html += `<button class="btn-secondary" onclick='handleAnswer(${choice.isCorrect})'>${choice.text}</button>`;
        });

        html += `</div>`;

        document.getElementById('question-container').innerHTML = html;
        showScreen('study-area');

        if (window.MathJax) {
            MathJax.typesetPromise();
        }
    }

    // 答え合わせの処理
    function handleAnswer(isCorrect) {
        let data = loadData();
        data.solved += 1;

        if (isCorrect) {
            data.score = Math.min(100, data.score + 2);
            saveData(data);
            
            document.getElementById('explanation-content').innerHTML = `<p>${currentQ.explanation}</p>`;
            showScreen('correct-screen');
            if (window.MathJax) MathJax.typesetPromise();
        } else {
            saveData(data);
            document.getElementById('error-question-info').innerText = `単元: ${currentQ.topic}`;
            showScreen('error-analysis');
        }
    }

    // ミス原因の保存
    function saveMistakeAndReturn() {
        const reason = document.getElementById('mistake-reason').value;
        let data = loadData();
        data.mistakes.push({ topic: currentQ.topic, reason: reason, time: new Date().toISOString() });
        saveData(data);

        alert(`原因「${reason}」を記録しました。復習リストに反映されます。`);
        returnToDashboard();
    }

    function returnToDashboard() {
        showScreen('dashboard');
        updateDashboard();
    }

    function resetData() {
        if (confirm("学習データをリセットしますか？")) {
            localStorage.removeItem('math_app_data');
            updateDashboard();
            alert("リセットしました。");
        }
    }

    function showScreen(screenId) {
        ['dashboard', 'study-area', 'correct-screen', 'error-analysis'].forEach(id => {
            document.getElementById(id).classList.add('hidden');
        });
        document.getElementById(screenId).classList.remove('hidden');
    }

    // 初回起動時
    updateDashboard();
</script>
</body>
</html>
