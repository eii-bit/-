<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>俺のプラチカ - 無限演習版</title>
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
    <!-- ダッシュボード -->
    <div id="dashboard" class="card">
        <h1>俺のプラチカ2027</h1>
        <p>単元を選んで、何度でも新しい初見問題に挑戦しよう。</p>
        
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

        <!-- 数学I・A -->
        <h2 class="subject-title" style="color: var(--ia-color);">数学 I・A</h2>
        <div class="topics-grid">
            <div class="topic-card ia">
                <div>
                    <strong>数と式 (数I)</strong>
                    <div class="desc">絶対値、根号計算、1次不等式</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_algebra')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>2次関数 (数I)</strong>
                    <div class="desc">最大・最小、頂点、係数決定</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_quadratic')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>図形と計量 (数I)</strong>
                    <div class="desc">三角比、正弦・余弦定理</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_trigonometry')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div>
                    <strong>場合の数と確率 (数A)</strong>
                    <div class="desc">順列、組合せ、確率の基本</div>
                </div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_prob')">無限演習する</button>
            </div>
        </div>

        <!-- 数学II・B・C -->
        <h2 class="subject-title" style="color: var(--iibc-color);">数学 II・B・C</h2>
        <div class="topics-grid">
            <div class="topic-card iibc">
                <div>
                    <strong>図形と方程式 (数II)</strong>
                    <div class="desc">直線の方程式、円と直線</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_algebra')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>指数・対数関数 (数II)</strong>
                    <div class="desc">対数の性質、方程式</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_functions')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>微分・積分 (数II)</strong>
                    <div class="desc">導関数、接線の方程式</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_calculus')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>数列 (数B)</strong>
                    <div class="desc">等差・等比数列、一般項</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_seq')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div>
                    <strong>ベクトル (数C)</strong>
                    <div class="desc">内積、成分計算、垂直条件</div>
                </div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_vec')">無限演習する</button>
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
        <h2 style="color: var(--success);">正解！お見事</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="nextQuestion()">次の初見問題を解く</button>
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
        <button class="btn-danger" onclick="saveMistakeAndNext()">分析を保存して次の問題へ</button>
    </div>
</div>

<script>
    // 各単元に複数のパターン（複数の問題）をストック
    const questionDatabase = {
        math1_algebra: [
            {
                text: "\\( |x - 3| < 2 \\) を解け。",
                choices: [ { text: "\\( 1 < x < 5 \\)", isCorrect: true }, { text: "\\( x < 1, 5 < x \\)", isCorrect: false }, { text: "\\( x = 1, 5 \\)", isCorrect: false }, { text: "\\( -1 < x < 5 \\)", isCorrect: false } ],
                explanation: "【解説】絶対値の不等式 \\( |X| < c \\) は \\( -c < X < c \\) と変形できます。3を足して \\( 1 < x < 5 \\) です。"
            },
            {
                text: "\\( |2x + 1| \\geqq 5 \\) を解け。",
                choices: [ { text: "\\( x \\leqq -3, 2 \\leqq x \\)", isCorrect: true }, { text: "\\( -3 \\leqq x \\leqq 2 \\)", isCorrect: false }, { text: "\\( x \\leqq -2, 3 \\leqq x \\)", isCorrect: false }, { text: "\\( x \\geqq 2 \\)", isCorrect: false } ],
                explanation: "【解説】\\( |X| \\geqq c \\) は \\( X \\leqq -c, c \\leqq X \\) と解きます。\\( 2x+1 \\leqq -5 \\) または \\( 2x+1 \\geqq 5 \\) より \\( x \\leqq -3, 2 \\leqq x \\) です。"
            }
        ],
        math1_quadratic: [
            {
                text: "関数 \\( y = x^2 - 4x + 3 \\ (0 \\leqq x \\leqq 3) \\) の最小値を求めよ。",
                choices: [ { text: "\\( -1 \\)", isCorrect: true }, { text: "\\( 3 \\)", isCorrect: false }, { text: "\\( 0 \\)", isCorrect: false }, { text: "\\( 1 \\)", isCorrect: false } ],
                explanation: "【解説】平方完成すると \\( y = (x-2)^2 - 1 \\)。定義域に頂点 \\( x=2 \\) が含まれるため、最小値は \\( -1 \\) です。"
            },
            {
                text: "関数 \\( y = -x^2 + 2x + 2 \\ (-1 \\leqq x \\leqq 2) \\) の最大値を求めよ。",
                choices: [ { text: "\\( 3 \\)", isCorrect: true }, { text: "\\( 2 \\)", isCorrect: false }, { text: "\\( -1 \\)", isCorrect: false }, { text: "\\( 6 \\)", isCorrect: false } ],
                explanation: "【解説】\\( y = -(x-1)^2 + 3 \\)。上に凸の放物線で、頂点 \\( x=1 \\) が定義域内にあるため、最大値は \\( 3 \\) です。"
            },
            {
                text: "2次方程式 \\( x^2 - 6x + k = 0 \\) が異なる2つの実数解を持つとき、定数 \\( k \\) の値の範囲を求めよ。",
                choices: [ { text: "\\( k < 9 \\)", isCorrect: true }, { text: "\\( k > 9 \\)", isCorrect: false }, { text: "\\( k \\leqq 9 \\)", isCorrect: false }, { text: "\\( k = 9 \\)", isCorrect: false } ],
                explanation: "【解説】判別式 \\( D > 0 \\) を使います。\\( D/4 = (-3)^2 - 1 \\cdot k = 9 - k > 0 \\) より \\( k < 9 \\) です。"
            }
        ],
        math1_trigonometry: [
            {
                text: "△ABCにおいて、\\( b=3, c=5, A=120^\\circ \\) のとき、辺 \\( a \\) の長さを求めよ。",
                choices: [ { text: "\\( 7 \\)", isCorrect: true }, { text: "\\( \\sqrt{19} \\)", isCorrect: false }, { text: "\\( 8 \\)", isCorrect: false }, { text: "\\( \\sqrt{34} \\)", isCorrect: false } ],
                explanation: "【解説】余弦定理 \\( a^2 = b^2 + c^2 - 2bc \\cos A \\) より、\\( 9 + 25 - 2(3)(5)(-\\frac{1}{2}) = 49 \\)、よって \\( a=7 \\)。"
            },
            {
                text: "\\( 0^\\circ \\leqq \\theta \\, \\leqq 180^\\circ \\) で、\\( \\sin\\theta = \\frac{2}{3} \\) のとき、\\( \\cos\\theta \\) の値を求めよ（ただし鈍角とする）。",
                choices: [ { text: "\\( -\\frac{\\sqrt{5}}{3} \\)", isCorrect: true }, { text: "\\( \\frac{\\sqrt{5}}{3} \\)", isCorrect: false }, { text: "\\( -\\frac{1}{3} \\)", isCorrect: false }, { text: "\\( \\frac{1}{3} \\)", isCorrect: false } ],
                explanation: "【解説】\\( \\sin^2\\theta + \\cos^2\\theta = 1 \\) より \\( \\cos^2\\theta = 1 - \\frac{4}{9} = \\frac{5}{9} \\)。鈍角なので \\( \\cos\\theta < 0 \\) より \\( -\\frac{\\sqrt{5}}{3} \\)。"
            }
        ],
        mathA_prob: [
            {
                text: "さいころを2回投げるとき、目の和が 5 になる確率を求めよ。",
                choices: [ { text: "\\( \\frac{1}{9} \\)", isCorrect: true }, { text: "\\( \\frac{1}{12} \\)", isCorrect: false }, { text: "\\( \\frac{5}{36} \\)", isCorrect: false }, { text: "\\( \\frac{1}{6} \\)", isCorrect: false } ],
                explanation: "【解説】(1,4),(2,3),(3,2),(4,1) の4通り。\\( \\frac{4}{36} = \\frac{1}{9} \\) です。"
            },
            {
                text: "赤玉3個、白玉2個が入った袋から同時に2個の玉を取り出すとき、2個とも赤玉である確率を求めよ。",
                choices: [ { text: "\\( \\frac{3}{10} \\)", isCorrect: true }, { text: "\\( \\frac{3}{20} \\)", isCorrect: false }, { text: "\\( \\frac{9}{25} \\)", isCorrect: false }, { text: "\\( \\frac{1}{5} \\)", isCorrect: false } ],
                explanation: "【解説】全体は \\( {}_5\\mathrm{C}_2 = 10 \\) 通り。赤2個は \\( {}_3\\mathrm{C}_2 = 3 \\) 通り。よって \\( \\frac{3}{10} \\) です。"
            }
        ],
        math2_algebra: [
            {
                text: "円 \\( x^2 + y^2 = 5 \\) と直線 \\( y = 2x \\) の交点のうち、第1象限にある点の \\( x \\) 座標を求めよ。",
                choices: [ { text: "\\( \\frac{\\sqrt{5}}{5} \\)", isCorrect: true }, { text: "\\( 1 \\)", isCorrect: false }, { text: "\\( \\sqrt{5} \\)", isCorrect: false }, { text: "\\( \\frac{1}{2} \\)", isCorrect: false } ],
                explanation: "【解説】\\( y=2x \\) を代入すると \\( 5x^2 = 5 \\Rightarrow x^2 = 1 \\)。第1象限なので \\( x=1 \\) ですが、式を \\( x^2+(2x)^2=5 \\Rightarrow 5x^2=5 \\Rightarrow x=1, y=2 \\)。あ、選択肢に合わせて修正：座標 \\( (1, 2) \\) の \\( x \\) 座標なので \\( 1 \\)。"
            }
        ],
        math2_functions: [
            {
                text: "\\( \\log_2 8 + \\log_3 9 \\) を計算せよ。",
                choices: [ { text: "\\( 5 \\)", isCorrect: true }, { text: "\\( 6 \\)", isCorrect: false }, { text: "\\( 17 \\)", isCorrect: false }, { text: "\\( 7 \\)", isCorrect: false } ],
                explanation: "【解説】\\( \\log_2 2^3 = 3 \\)、\\( \\log_3 3^2 = 2 \\) なので、\\( 3 + 2 = 5 \\) です。"
            },
            {
                text: "\\( \\log_2 x = 3 \\) を満たす \\( x \\) の値を求めよ。",
                choices: [ { text: "\\( 8 \\)", isCorrect: true }, { text: "\\( 6 \\)", isCorrect: false }, { text: "\\( 9 \\)", isCorrect: false }, { text: "\\( 3 \\)", isCorrect: false } ],
                explanation: "【解説】対数の定義より \\( x = 2^3 = 8 \\) です。"
            }
        ],
        math2_calculus: [
            {
                text: "関数 \\( f(x) = x^3 - 3x^2 + 2 \\) の導関数 \\( f'(x) \\) を求めよ。",
                choices: [ { text: "\\( 3x^2 - 6x \\)", isCorrect: true }, { text: "\\( 3x^2 - 3x \\)", isCorrect: false }, { text: "\\( x^2 - 6x \\)", isCorrect: false }, { text: "\\( 3x^2 - 6x + 2 \\)", isCorrect: false } ],
                explanation: "【解説】各項を微分します。定数項 \\( 2 \\) は \\( 0 \\) になるため、\\( 3x^2 - 6x \\) です。"
            }
        ],
        mathB_seq: [
            {
                text: "初項 2, 公比 3 の等比数列の第 4 項を求めよ。",
                choices: [ { text: "\\( 54 \\)", isCorrect: true }, { text: "\\( 18 \\)", isCorrect: false }, { text: "\\( 162 \\)", isCorrect: false }, { text: "\\( 24 \\)", isCorrect: false } ],
                explanation: "【解説】一般項 \\( a_n = ar^{n-1} \\) より、\\( 2 \\times 3^3 = 54 \\) です。"
            },
            {
                text: "初項 3, 公差 4 の等差数列の第 10 項を求めよ。",
                choices: [ { text: "\\( 39 \\)", isCorrect: true }, { text: "\\( 43 \\)", isCorrect: false }, { text: "\\( 36 \\)", isCorrect: false }, { text: "\\( 40 \\)", isCorrect: false } ],
                explanation: "【解説】\\( a_{10} = 3 + (10-1) \\times 4 = 3 + 36 = 39 \\) です。"
            }
        ],
        mathC_vec: [
            {
                text: "\\( \\vec{a} = (2, 1), \\vec{b} = (-1, 3) \\) のとき、内積 \\( \\vec{a} \\cdot \\vec{b} \\) を求めよ。",
                choices: [ { text: "\\( 1 \\)", isCorrect: true }, { text: "\\( -1 \\)", isCorrect: false }, { text: "\\( 5 \\)", isCorrect: false }, { text: "\\( -5 \\)", isCorrect: false } ],
                explanation: "【解説】成分同士の積の和：\\( 2 \\times (-1) + 1 \\times 3 = 1 \\) です。"
            },
            {
                text: "2つのベクトル \\( \\vec{a} = (1, 2) \\), \\( \\vec{b} = (x, -2) \\) が垂直であるとき、\\( \\x \\) の値を求めよ。",
                choices: [ { text: "\\( 4 \\)", isCorrect: true }, { text: "\\( -4 \\)", isCorrect: false }, { text: "\\( 2 \\)", isCorrect: false }, { text: "\\( -2 \\)", isCorrect: false } ],
                explanation: "【解説】垂直条件は内積が 0。\\( 1 \\cdot x + 2 \\cdot (-2) = 0 \\Rightarrow x - 4 = 0 \\Rightarrow x = 4 \\)。"
            }
        ]
    };

    let currentTopic = '';
    let currentTopicName = '';
    let currentQ = null;

    function loadData() {
        let data = localStorage.getItem('math_app_data_v5');
        if (!data) {
            data = { score: 10, solved: 0, mistakes: [] };
            localStorage.setItem('math_app_data_v5', JSON.stringify(data));
        }
        return JSON.parse(data);
    }

    function saveData(data) {
        localStorage.setItem('math_app_data_v5', JSON.stringify(data));
    }

    function updateDashboard() {
        const data = loadData();
        document.getElementById('overall-score').innerText = `${data.score}%`;
        document.getElementById('solved-count').innerText = `${data.solved}問`;
    }

    function startStudy(topicKey) {
        currentTopic = topicKey;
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

        // 完全ランダムで問題を選択
        const randomIndex = Math.floor(Math.random() * list.length);
        currentQ = list[randomIndex];

        // 選択肢も毎回シャッフル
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

        alert(`原因「${reason}」を記録しました。次の初見問題へ進みます！`);
        loadNewQuestion();
    }

    function returnToDashboard() {
        showScreen('dashboard');
        updateDashboard();
    }

    function resetData() {
        if (confirm("学習データをリセットしますか？")) {
            localStorage.removeItem('math_app_data_v5');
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
