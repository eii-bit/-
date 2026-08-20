<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>共テ数学コーチ2027</title>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
    :root { --primary: #2563eb; --bg: #f8fafc; --text: #1e293b; --danger: #ef4444; --success: #22c55e; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 20px; line-height: 1.6; }
    .container { max-width: 800px; margin: 0 auto; }
    .card { background: white; border-radius: 12px; padding: 24px; margin-bottom: 20px; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
    h1, h2, h3 { color: var(--primary); }
    button { background: var(--primary); color: white; border: none; padding: 12px 24px; border-radius: 8px; font-size: 16px; font-weight: bold; cursor: pointer; width: 100%; margin-top: 10px; transition: opacity 0.2s; }
    button:hover { opacity: 0.9; }
    .btn-secondary { background: #e2e8f0; color: var(--text); }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-danger { background: var(--danger); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; }
    .stat-box { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; text-align: center; }
    .stat-value { font-size: 24px; font-weight: bold; color: var(--primary); }
    .hidden { display: none; }
    select { width: 100%; padding: 12px; margin-top: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 16px; }
    .explanation-box { margin-top: 20px; padding: 16px; background: #f0fdf4; border-left: 4px solid var(--success); border-radius: 4px; }
</style>
</head>
<body>
<div class="container">
    <!-- ダッシュボード画面 -->
    <div id="dashboard" class="card">
        <h1>共通テスト数学 コーチ2027</h1>
        <div class="grid">
            <div class="stat-box">
                <div>現在の基礎完成度</div>
                <div class="stat-value" id="overall-score">0%</div>
            </div>
            <div class="stat-box">
                <div>解いた問題数</div>
                <div class="stat-value" id="solved-count">0問</div>
            </div>
        </div>
        <h2>今日やるべきタスク</h2>
        <button onclick="startStudy()">ランダムな弱点補強を始める（10問）</button>
    </div>

    <!-- 問題出題画面 -->
    <div id="study-area" class="card hidden">
        <div id="question-content"></div>
    </div>

    <!-- 正解・解説画面 -->
    <div id="correct-screen" class="card hidden">
        <h2 style="color: var(--success);">正解です！見事！</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="returnToDashboard()">ダッシュボードに戻る</button>
        <button onclick="startStudy()" class="btn-secondary">次の問題を解く</button>
    </div>

    <!-- ミス分析画面 -->
    <div id="error-analysis" class="card hidden">
        <h2 style="color: var(--danger);">不正解... ミスの原因は何ですか？</h2>
        <p>単なる「バツ」で終わらせず、間違えた理由を分析しましょう。</p>
        <select id="mistake-reason">
            <option value="knowledge">知識不足（公式や解法がわからなかった）</option>
            <option value="condition">条件見落とし（問題文を正しく読んでいなかった）</option>
            <option value="calculation">計算ミス（途中で計算を間違えた）</option>
            <option value="time">時間切れ・焦り</option>
        </select>
        <button class="btn-danger" onclick="saveMistakeAndReturn()">分析を保存して次へ</button>
    </div>
</div>

<script>
    // 2027年共通テスト出題範囲に合わせた問題データ（数学I・A / II・B・C）
    const questions = [
        {
            topic: "二次関数 (数I)",
            subtopic: "最大・最小",
            level: "Lv2: 典型問題",
            text: "関数 \\( y = x^2 - 4x + 3 \\ (0 \\leqq x \\leqq 3) \\) の最小値とそのときの \\( x \\) の値を求めよ。",
            choices: [
                { text: "\\( x=2 \\) のとき 最小値 \\( -1 \\)", isCorrect: true },
                { text: "\\( x=0 \\) のとき 最小値 \\( 3 \\)", isCorrect: false },
                { text: "\\( x=3 \\) のとき 最小値 \\( 0 \\)", isCorrect: false },
                { text: "\\( x=2 \\) のとき 最小値 \\( 1 \\)", isCorrect: false }
            ],
            explanation: "平方完成すると \\( y = (x-2)^2 - 1 \\) となります。定義域 \\( 0 \\leqq x \\leqq 3 \\) の中に頂点 \\( x=2 \\) が含まれるため、頂点で最小値 \\( -1 \\) をとります。"
        },
        {
            topic: "数列 (数B)",
            subtopic: "等差数列",
            level: "Lv2: 典型問題",
            text: "初項 3, 公差 4 の等差数列 \\( \\{a_n\\} \\) の一般項を求めよ。",
            choices: [
                { text: "\\( a_n = 4n - 1 \\)", isCorrect: true },
                { text: "\\( a_n = 4n + 3 \\)", isCorrect: false },
                { text: "\\( a_n = 3n + 4 \\)", isCorrect: false },
                { text: "\\( a_n = 3n - 1 \\)", isCorrect: false }
            ],
            explanation: "等差数列の一般項の公式 \\( a_n = a + (n-1)d \\) を使います。\\( a_n = 3 + (n-1) \\times 4 = 4n - 1 \\) となります。\\( n=1 \\) を代入して初項が 3 になるか確認する癖をつけましょう。"
        },
        {
            topic: "ベクトル (数C)",
            subtopic: "内積",
            level: "Lv1: 基礎確認",
            text: "\\( |\\vec{a}| = 2 \\), \\( |\\vec{b}| = 3 \\) で、\\( \\vec{a} \\) と \\( \\vec{b} \\) のなす角が \\( 60^\\circ \\) のとき、内積 \\( \\vec{a} \\cdot \\vec{b} \\) を求めよ。",
            choices: [
                { text: "\\( 3 \\)", isCorrect: true },
                { text: "\\( 6 \\)", isCorrect: false },
                { text: "\\( 3\\sqrt{3} \\)", isCorrect: false },
                { text: "\\( \\sqrt{3} \\)", isCorrect: false }
            ],
            explanation: "内積の定義式 \\( \\vec{a} \\cdot \\vec{b} = |\\vec{a}||\\vec{b}| \\cos \\theta \\) を使います。\\( 2 \\times 3 \\times \\cos 60^\\circ = 6 \\times \\frac{1}{2} = 3 \\) となります。"
        },
        {
            topic: "場合の数 (数A)",
            subtopic: "組合せ",
            level: "Lv1: 基礎確認",
            text: "8人の中から3人の委員を選ぶ方法は何通りあるか。",
            choices: [
                { text: "\\( 56 \\) 通り", isCorrect: true },
                { text: "\\( 336 \\) 通り", isCorrect: false },
                { text: "\\( 24 \\) 通り", isCorrect: false },
                { text: "\\( 21 \\) 通り", isCorrect: false }
            ],
            explanation: "「選ぶだけ」で順番は関係ないため、組合せ(C)を使います。\\( {}_8 \\mathrm{C}_3 = \\frac{8 \\times 7 \\times 6}{3 \\times 2 \\times 1} = 56 \\) 通りです。順列(P)との使い分けを意識しましょう。"
        }
    ];

    let currentQuestion = null;

    // 初期データの読み込み
    if (!localStorage.getItem('math_data_v2')) {
        localStorage.setItem('math_data_v2', JSON.stringify({ mastery: 12, solved: 0, mistakeLogs: [] }));
    }

    function updateDashboard() {
        const data = JSON.parse(localStorage.getItem('math_data_v2'));
        document.getElementById('overall-score').innerText = `${data.mastery}%`;
        document.getElementById('solved-count').innerText = `${data.solved}問`;
    }

    // 学習を始める（ランダム出題）
    function startStudy() {
        // ランダムに問題を1つ選ぶ
        const randomIndex = Math.floor(Math.random() * questions.length);
        currentQuestion = questions[randomIndex];

        // 選択肢の順番をシャッフル
        const shuffledChoices = [...currentQuestion.choices].sort(() => Math.random() - 0.5);

        // 問題画面のHTMLを作成
        let html = `<h2>${currentQuestion.level}（${currentQuestion.topic}：${currentQuestion.subtopic}）</h2>
                    <p>${currentQuestion.text}</p>
                    <div class="grid" style="margin-top: 24px;">`;
        
        shuffledChoices.forEach((choice, index) => {
            html += `<button class="btn-secondary" onclick="checkAnswer(${choice.isCorrect})">${choice.text}</button>`;
        });
        html += `</div>`;

        document.getElementById('question-content').innerHTML = html;
        
        // 画面切り替え
        hideAllScreens();
        document.getElementById('study-area').classList.remove('hidden');

        // 数式を綺麗にレンダリングする
        if (window.MathJax) {
            MathJax.typesetPromise();
        }
    }

    // 答え合わせ
    function checkAnswer(isCorrect) {
        hideAllScreens();
        let data = JSON.parse(localStorage.getItem('math_data_v2'));
        data.solved += 1;

        if (isCorrect) {
            data.mastery = Math.min(100, data.mastery + 1);
            localStorage.setItem('math_data_v2', JSON.stringify(data));
            
            // 正解画面と解説を表示
            document.getElementById('explanation-content').innerHTML = `<p>${currentQuestion.explanation}</p>`;
            document.getElementById('correct-screen').classList.remove('hidden');
            if (window.MathJax) MathJax.typesetPromise();
        } else {
            // 不正解の場合は分析画面へ
            localStorage.setItem('math_data_v2', JSON.stringify(data));
            document.getElementById('error-analysis').classList.remove('hidden');
        }
    }

    // ミスの原因を保存
    function saveMistakeAndReturn() {
        const reason = document.getElementById('mistake-reason').value;
        let data = JSON.parse(localStorage.getItem('math_data_v2'));
        data.mistakeLogs.push({ topic: currentQuestion.subtopic, reason: reason, date: new Date() });
        localStorage.setItem('math_data_v2', JSON.stringify(data));
        
        alert(`原因を記録しました。あとで「${currentQuestion.subtopic}」の復習メニューを作成します。`);
        returnToDashboard();
    }

    function returnToDashboard() {
        hideAllScreens();
        document.getElementById('dashboard').classList.remove('hidden');
        updateDashboard();
    }

    function hideAllScreens() {
        document.getElementById('dashboard').classList.add('hidden');
        document.getElementById('study-area').classList.add('hidden');
        document.getElementById('correct-screen').classList.add('hidden');
        document.getElementById('error-analysis').classList.add('hidden');
    }

    updateDashboard();
</script>
</body>
</html>
