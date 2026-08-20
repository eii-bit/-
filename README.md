<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>数学の真髄 - 全単元網羅版</title>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
    :root { --primary: #2563eb; --bg: #f8fafc; --text: #1e293b; --danger: #ef4444; --success: #22c55e; --ia-color: #0284c7; --iibc-color: #059669; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 20px; line-height: 1.6; }
    .container { max-width: 800px; margin: 0 auto; }
    .card { background: white; border-radius: 12px; padding: 24px; margin-bottom: 20px; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
    h1, h2, h3 { color: var(--primary); margin-top: 0; }
    .subject-title { margin-top: 30px; margin-bottom: 15px; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
    button { background: var(--primary); color: white; border: none; padding: 14px 20px; border-radius: 8px; font-size: 16px; font-weight: bold; cursor: pointer; width: 100%; transition: opacity 0.2s; }
    button:hover { opacity: 0.9; }
    .btn-secondary { background: #e2e8f0; color: var(--text); text-align: left; margin-top: 10px; }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-danger { background: var(--danger); margin-top: 15px; }
    .grid { display: grid; grid-template-columns: 1fr; gap: 12px; margin-top: 20px; }
    .stat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-bottom: 20px; }
    .stat-box { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; text-align: center; background: #fff; }
    .stat-value { font-size: 24px; font-weight: bold; color: var(--primary); }
    .hidden { display: none; }
    select { width: 100%; padding: 14px; margin-top: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 16px; background: white; }
    .explanation-box { margin-top: 20px; padding: 16px; background: #f0fdf4; border-left: 4px solid var(--success); border-radius: 4px; }
    .badge { display: inline-block; padding: 4px 8px; background: #dbeafe; color: var(--primary); border-radius: 4px; font-size: 14px; font-weight: bold; margin-bottom: 8px; }
    
    /* 単元カードのグリッドレイアウト */
    .topics-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 16px; }
    .topic-card { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; background: #fff; display: flex; flex-direction: column; justify-content: space-between; }
    .topic-card strong { display: block; margin-bottom: 4px; font-size: 16px; }
    .topic-card.ia strong { color: var(--ia-color); }
    .topic-card.iibc strong { color: var(--iibc-color); }
    .topic-card .desc { font-size: 12px; color: #64748b; margin-bottom: 12px; min-height: 36px; }
</style>
</head>
<body>
<div class="container">
    <!-- ダッシュボード（全単元選択） -->
    <div id="dashboard" class="card">
        <h1>数学の真髄2027</h1>
        <p>2027年度出題範囲完全対応。強化したい単元を選択してください。</p>
        
        <div class="stat-grid">
            <div class="stat-box">
                <div>基礎完成度</div>
                <div class="stat-value" id="overall-score">0%</div>
            </div>
            <div class="stat-box">
                <div>総解答数</div>
                <div class="stat-value" id="solved-count">0問</div>
            </div>
        </div>

        <!-- 数学I・A エリア -->
        <h2 class="subject-title" style="color: var(--ia-color);">数学 I・A</h2>
        <div class="topics-grid">
            <div class="topic-card ia">
                <div>
                    <strong>数と式 (数I)</strong>
                    <div class="desc">展開・因数分解、実数、1次不等式、集合と命題</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_algebra')">演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>2次関数 (数I)</strong>
                    <div class="desc">グラフ、最大・最小、2次方程式・不等式</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_quadratic')">演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>図形と計量 (数I)</strong>
                    <div class="desc">三角比、正弦・余弦定理、図形の面積</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_trigonometry')">演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>データの分析 (数I)</strong>
                    <div class="desc">分散、標準偏差、相関係数、仮説検定の考え方</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_data')">演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>場合の数と確率 (数A)</strong>
                    <div class="desc">順列、組合せ、条件付き確率、期待値</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_prob')">演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>図形の性質 (数A)</strong>
                    <div class="desc">三角形の五心、チェバ・メネラウス、円の性質</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_geom')">演習する</button>
            </div>
        </div>

        <!-- 数学II・B・C エリア -->
        <h2 class="subject-title" style="color: var(--iibc-color);">数学 II・B・C</h2>
        <div class="topics-grid">
            <div class="topic-card iibc">
                <div>
                    <strong>いろいろな式・図形 (数II)</strong>
                    <div class="desc">式と証明、複素数、図形と方程式</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_algebra')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>三角・指数・対数関数 (数II)</strong>
                    <div class="desc">加法定理、合成、指数・対数の計算とグラフ</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_functions')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>微分法・積分法 (数II)</strong>
                    <div class="desc">接線、増減と極値、定積分と面積</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_calculus')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>数列 (数B・選択)</strong>
                    <div class="desc">等差・等比数列、Σ計算、漸化式、数学的帰納法</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_seq')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>統計的な推測 (数B・選択)</strong>
                    <div class="desc">確率分布、正規分布、区間推定、仮説検定</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_stat')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>ベクトル (数C・選択)</strong>
                    <div class="desc">平面・空間ベクトル、内積、位置ベクトル、ベクトル方程式</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_vec')">演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>平面上の曲線と複素数 (数C・選択)</strong>
                    <div class="desc">二次曲線、媒介変数表示、極座標、複素数平面</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_complex')">演習する</button>
            </div>
        </div>

        <button class="btn-secondary" onclick="resetData()" style="background:#ffeeee; color:#c00; margin-top:40px;">学習データをリセット</button>
    </div>

    <!-- 問題出題画面 -->
    <div id="study-area" class="card hidden">
        <div id="question-container"></div>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
    </div>

    <!-- 正解・解説画面 -->
    <div id="correct-screen" class="card hidden">
        <h2 style="color: var(--success);">正解！素晴らしい</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="nextQuestion()">次の問題に進む</button>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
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
        <button class="btn-danger" onclick="saveMistakeAndNext()">分析を保存して次へ進む</button>
    </div>
</div>

<script>
    // 全単元の問題データベース（デモとして各単元に1〜2問設定）
    // ※実運用時はここに大量の問題を追加していきます
    const questionDatabase = {
        math1_algebra: [
            {
                text: "\\( |x - 3| < 2 \\) を解け。",
                choices: [ { text: "\\( 1 < x < 5 \\)", isCorrect: true }, { text: "\\( x < 1, 5 < x \\)", isCorrect: false }, { text: "\\( x = 1, 5 \\)", isCorrect: false }, { text: "\\( -1 < x < 5 \\)", isCorrect: false } ],
                explanation: "【解説】絶対値の不等式 \\( |X| < c \\) (c>0) は \\( -c < X < c \\) と外せます。\\( -2 < x - 3 < 2 \\) の各辺に 3 を加えて \\( 1 < x < 5 \\) です。"
            }
        ],
        math1_quadratic: [
            {
                text: "関数 \\( y = x^2 - 4x + 3 \\ (0 \\leqq x \\leqq 3) \\) の最小値を求めよ。",
                choices: [ { text: "\\( -1 \\)", isCorrect: true }, { text: "\\( 3 \\)", isCorrect: false }, { text: "\\( 0 \\)", isCorrect: false }, { text: "\\( 1 \\)", isCorrect: false } ],
                explanation: "【解説】平方完成して \\( y = (x-2)^2 - 1 \\)。定義域内に頂点 \\( x=2 \\) があるので最小値は \\( -1 \\) です。"
            }
        ],
        math1_trigonometry: [
            {
                text: "△ABCにおいて、\\( b=3, c=5, A=120^\\circ \\) のとき、辺 \\( a \\) の長さを求めよ。",
                choices: [ { text: "\\( 7 \\)", isCorrect: true }, { text: "\\( \\sqrt{19} \\)", isCorrect: false }, { text: "\\( 8 \\)", isCorrect: false }, { text: "\\( \\sqrt{34} \\)", isCorrect: false } ],
                explanation: "【解説】余弦定理 \\( a^2 = b^2 + c^2 - 2bc \\cos A \\) を用います。\\( a^2 = 9 + 25 - 2 \\times 3 \\times 5 \\times (-\\frac{1}{2}) = 34 + 15 = 49 \\)。\\( a>0 \\) より \\( a=7 \\)。"
            }
        ],
        math1_data: [
            {
                text: "データ \\( x_1, x_2, \\dots, x_n \\) の分散が 4 である。すべてのデータを 3倍して 2を加えた新しいデータの分散を求めよ。",
                choices: [ { text: "\\( 36 \\)", isCorrect: true }, { text: "\\( 14 \\)", isCorrect: false }, { text: "\\( 12 \\)", isCorrect: false }, { text: "\\( 4 \\)", isCorrect: false } ],
                explanation: "【解説】データ \\( y_i = ax_i + b \\) のとき、分散は元の分散の \\( a^2 \\) 倍になります。よって \\( 3^2 \\times 4 = 36 \\) です（加えた 2 は分散に影響しません）。"
            }
        ],
        mathA_prob: [
            {
                text: "さいころを2回投げるとき、目の和が 5 になる確率を求めよ。",
                choices: [ { text: "\\( \\frac{1}{9} \\)", isCorrect: true }, { text: "\\( \\frac{1}{12} \\)", isCorrect: false }, { text: "\\( \\frac{5}{36} \\)", isCorrect: false }, { text: "\\( \\frac{1}{6} \\)", isCorrect: false } ],
                explanation: "【解説】目の和が5になる組は (1,4), (2,3), (3,2), (4,1) の4通り。全体は 36 通りなので、確率は \\( \\frac{4}{36} = \\frac{1}{9} \\) です。"
            }
        ],
        mathA_geom: [
            {
                text: "円周角の定理において、半円に対する円周角の大きさは何度か。",
                choices: [ { text: "\\( 90^\\circ \\)", isCorrect: true }, { text: "\\( 180^\\circ \\)", isCorrect: false }, { text: "\\( 60^\\circ \\)", isCorrect: false }, { text: "\\( 45^\\circ \\)", isCorrect: false } ],
                explanation: "【解説】半円の弧に対する中心角は \\( 180^\\circ \\) なので、その円周角は半分の \\( 90^\\circ \\) になります。"
            }
        ],
        math2_algebra: [
            {
                text: "\\( x^2 + y^2 = 5 \\) と 直線 \\( y = 2x \\) の交点の座標を求めよ。",
                choices: [ { text: "\\( (1,2), (-1,-2) \\)", isCorrect: true }, { text: "\\( (2,1), (-2,-1) \\)", isCorrect: false }, { text: "\\( (1,4), (-1,-4) \\)", isCorrect: false }, { text: "\\( (\\sqrt{5},0), (0,\\sqrt{5}) \\)", isCorrect: false } ],
                explanation: "【解説】\\( y=2x \\) を円の式に代入。\\( x^2 + (2x)^2 = 5 \\) より \\( 5x^2 = 5 \\)、\\( x^2 = 1 \\)。\\( x = \\pm 1 \\)。対応する \\( y \\) は \\( \\pm 2 \\) です。"
            }
        ],
        math2_functions: [
            {
                text: "\\( \\log_2 8 + \\log_3 9 \\) を計算せよ。",
                choices: [ { text: "\\( 5 \\)", isCorrect: true }, { text: "\\( 6 \\)", isCorrect: false }, { text: "\\( 17 \\)", isCorrect: false }, { text: "\\( 7 \\)", isCorrect: false } ],
                explanation: "【解説】\\( \\log_2 8 = \\log_2 2^3 = 3 \\)。\\( \\log_3 9 = \\log_3 3^2 = 2 \\)。よって \\( 3 + 2 = 5 \\) です。"
            }
        ],
        math2_calculus: [
            {
                text: "関数 \\( f(x) = x^3 - 3x^2 \\) の導関数 \\( f'(x) \\) を求めよ。",
                choices: [ { text: "\\( 3x^2 - 6x \\)", isCorrect: true }, { text: "\\( 3x^2 - 3x \\)", isCorrect: false }, { text: "\\( x^2 - 6x \\)", isCorrect: false }, { text: "\\( 3x^2 - 2 \\)", isCorrect: false } ],
                explanation: "【解説】微分の公式 \\( (x^n)' = nx^{n-1} \\) を使います。\\( (x^3)' = 3x^2 \\)、\\( (-3x^2)' = -6x \\) です。"
            }
        ],
        mathB_seq: [
            {
                text: "初項 2, 公比 3 の等比数列の第 4 項を求めよ。",
                choices: [ { text: "\\( 54 \\)", isCorrect: true }, { text: "\\( 18 \\)", isCorrect: false }, { text: "\\( 162 \\)", isCorrect: false }, { text: "\\( 24 \\)", isCorrect: false } ],
                explanation: "【解説】一般項 \\( a_n = ar^{n-1} \\) より、第4項は \\( 2 \\times 3^{4-1} = 2 \\times 27 = 54 \\) です。"
            }
        ],
        mathB_stat: [
            {
                text: "確率変数 \\( X \\) が正規分布 \\( N(m, \\sigma^2) \\) に従うとき、標準化変数 \\( Z \\) を表す式はどれか。",
                choices: [ { text: "\\( Z = \\frac{X - m}{\\sigma} \\)", isCorrect: true }, { text: "\\( Z = \\frac{X - \\sigma}{m} \\)", isCorrect: false }, { text: "\\( Z = X - m \\)", isCorrect: false }, { text: "\\( Z = \\frac{X - m}{\\sigma^2} \\)", isCorrect: false } ],
                explanation: "【解説】標準化の公式です。平均 \\( m \\) を引き、標準偏差 \\( \\sigma \\) で割ることで、標準正規分布 \\( N(0,1) \\) に変換します。"
            }
        ],
        mathC_vec: [
            {
                text: "\\( \\vec{a} = (2, 1), \\vec{b} = (-1, 3) \\) のとき、内積 \\( \\vec{a} \\cdot \\vec{b} \\) を求めよ。",
                choices: [ { text: "\\( 1 \\)", isCorrect: true }, { text: "\\( -1 \\)", isCorrect: false }, { text: "\\( 5 \\)", isCorrect: false }, { text: "\\( -5 \\)", isCorrect: false } ],
                explanation: "【解説】成分表示の内積は \\( x_1 x_2 + y_1 y_2 \\) です。\\( 2 \\times (-1) + 1 \\times 3 = -2 + 3 = 1 \\) となります。"
            }
        ],
        mathC_complex: [
            {
                text: "複素数 \\( z = 1 + i \\) の絶対値 \\( |z| \\) を求めよ。",
                choices: [ { text: "\\( \\sqrt{2} \\)", isCorrect: true }, { text: "\\( 2 \\)", isCorrect: false }, { text: "\\( 1 \\)", isCorrect: false }, { text: "\\( 0 \\)", isCorrect: false } ],
                explanation: "【解説】複素数 \\( a+bi \\) の絶対値は \\( \\sqrt{a^2 + b^2} \\) です。\\( \\sqrt{1^2 + 1^2} = \\sqrt{2} \\) となります。"
            }
        ]
    };

    let currentTopic = '';
    let currentTopicName = '';
    let currentQ = null;

    function loadData() {
        let data = localStorage.getItem('math_app_data_v4');
        if (!data) {
            data = { score: 10, solved: 0, mistakes: [] };
            localStorage.setItem('math_app_data_v4', JSON.stringify(data));
        }
        return JSON.parse(data);
    }

    function saveData(data) {
        localStorage.setItem('math_app_data_v4', JSON.stringify(data));
    }

    function updateDashboard() {
        const data = loadData();
        document.getElementById('overall-score').innerText = `${data.score}%`;
        document.getElementById('solved-count').innerText = `${data.solved}問`;
    }

    function startStudy(topicKey) {
        currentTopic = topicKey;
        // topicKey から表示名を取得（簡易的）
        const btn = document.querySelector(`button[onclick="startStudy('${topicKey}')"]`);
        currentTopicName = btn ? btn.previousElementSibling.querySelector('strong').innerText : '特訓';
        loadNewQuestion();
    }

    function loadNewQuestion() {
        const list = questionDatabase[currentTopic];
        if (!list || list.length === 0) {
            alert("この単元の問題は準備中です！");
            return;
        }

        const randomIndex = Math.floor(Math.random() * list.length);
        currentQ = list[randomIndex];

        let shuffledChoices = [...currentQ.choices].sort(() => Math.random() - 0.5);

        let html = `
            <div class="badge">単元：${currentTopicName}</div>
            <p style="font-size: 18px; font-weight: bold; margin-top: 10px;">${currentQ.text}</p>
            <div class="grid">
        `;

        shuffledChoices.forEach(choice => {
            html += `<button class="btn-secondary" onclick='handleAnswer(${choice.isCorrect})'>${choice.text}</button>`;
        });
        html += `</div>`;

        document.getElementById('question-container').innerHTML = html;
        showScreen('study-area');

        if (window.MathJax) MathJax.typesetPromise();
    }

    function handleAnswer(isCorrect) {
        let data = loadData();
        data.solved += 1;

        if (isCorrect) {
            data.score = Math.min(100, data.score + 1);
            saveData(data);
            
            document.getElementById('explanation-content').innerHTML = `<p>${currentQ.explanation}</p>`;
            showScreen('correct-screen');
            if (window.MathJax) MathJax.typesetPromise();
        } else {
            saveData(data);
            document.getElementById('error-question-info').innerText = `単元: ${currentTopicName}`;
            showScreen('error-analysis');
        }
    }

    function nextQuestion() { loadNewQuestion(); }

    function saveMistakeAndNext() {
        const reason = document.getElementById('mistake-reason').value;
        let data = loadData();
        data.mistakes.push({ topic: currentTopicName, reason: reason, time: new Date().toISOString() });
        saveData(data);

        alert(`原因「${reason}」を記録しました。`);
        loadNewQuestion();
    }

    function returnToDashboard() {
        showScreen('dashboard');
        updateDashboard();
    }

    function resetData() {
        if (confirm("学習データをリセットしますか？")) {
            localStorage.removeItem('math_app_data_v4');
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

    updateDashboard();
</script>
</body>
</html>
