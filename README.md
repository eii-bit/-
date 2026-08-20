<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>みんなのプラチカ - 無限自動生成版</title>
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
    <div id="dashboard" class="card">
        <h1>みんなのプラチカ</h1>
        <p>自動生成エンジン搭載：何度でも無限に新しい初見問題に挑戦できます。</p>
        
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

        <h2 class="subject-title" style="color: var(--ia-color);">数学 I・A</h2>
        <div class="topics-grid">
            <div class="topic-card ia">
                <div><strong>数と式 (数I)</strong><div class="desc">絶対値の不等式・自動生成</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_algebra')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div><strong>2次関数 (数I)</strong><div class="desc">最大・最小値問題・自動生成</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_quadratic')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div><strong>図形と計量 (数I)</strong><div class="desc">三角比・余弦定理・自動生成</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_trigonometry')">無限演習する</button>
            </div>
            <div class="topic-card ia">
                <div><strong>場合の数と確率 (数A)</strong><div class="desc">確率の基本・自動生成</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_prob')">無限演習する</button>
            </div>
        </div>

        <h2 class="subject-title" style="color: var(--iibc-color);">数学 II・B・C</h2>
        <div class="topics-grid">
            <div class="topic-card iibc">
                <div><strong>図形と方程式 (数II)</strong><div class="desc">円と直線の交点・自動生成</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_algebra')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>指数・対数関数 (数II)</strong><div class="desc">対数の計算・自動生成</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_functions')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>微分・積分 (数II)</strong><div class="desc">導関数の計算・自動生成</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_calculus')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>数列 (数B)</strong><div class="desc">等差・等比数列・自動生成</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_seq')">無限演習する</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>ベクトル (C)</strong><div class="desc">内積・垂直条件・自動生成</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_vec')">無限演習する</button>
            </div>
        </div>

        <button class="btn-secondary" onclick="resetData()" style="background:#ffeeee; color:#c00; margin-top:40px;">学習データをリセット</button>
    </div>

    <div id="study-area" class="card hidden">
        <div id="question-container"></div>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
    </div>

    <div id="correct-screen" class="card hidden">
        <h2 style="color: var(--success);">正解！お見事</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="nextQuestion()">次の新しい初見問題を解く</button>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
    </div>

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
    function rand(min, max) {
        return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    // ランダムな数値を組み込んで「毎回完全に新しい問題」を動的生成する関数群
    const generators = {
        math1_algebra: () => {
            let a = rand(1, 5);
            let c = rand(2, 7);
            let left = -c + a;
            let right = c + a;
            return {
                text: `\\( |x - ${a}| < ${c} \\) を解け。`,
                correct: `\\( ${left} < x < ${right} \\)`,
                choices: [
                    `\\( ${left} < x < ${right} \\)`,
                    `\\( x < ${left}, ${right} < x \\)`,
                    `\\( x = ${left}, ${right} \\)`,
                    `\\( ${-left} < x < ${right} \\)`
                ],
                explanation: `【解説】絶対値の不等式 \\( |X| < c \\) は \\( -c < X < c \\) と変形できます。各辺に ${a} を加えると \\( ${left} < x < ${right} \\) となります。`
            };
        },
        math1_quadratic: () => {
            let p = rand(1, 4);
            let minVal = -rand(1, 5);
            let c = minVal + p*p;
            return {
                text: `関数 \\( y = x^2 - ${2*p}x + ${c} \\ (0 \\leqq x \\leqq ${p+1}) \\) の最小値を求めよ。`,
                correct: `\\( ${minVal} \\)`,
                choices: [
                    `\\( ${minVal} \\)`,
                    `\\( ${minVal + 2} \\)`,
                    `\\( ${c} \\)`,
                    `\\( ${minVal - 2} \\)`
                ],
                explanation: `【解説】平方完成すると \\( y = (x - ${p})^2 + ${minVal} \\)。頂点の \\( x = ${p} \\) は定義域内にあるため、最小値は \\( ${minVal} \\) です。`
            };
        },
        math1_trigonometry: () => {
            let b = rand(2, 4);
            let c = rand(4, 6);
            let cosA = -0.5; // 120度
            let a2 = b*b + c*c - 2*b*c*cosA;
            let a = Math.sqrt(a2);
            return {
                text: `\\(\\triangle\\text{ABC}\\)において、\\( b=${b}, c=${c}, A=120^\\circ \\) のとき、辺 \\( a \\) の長さを求めよ。`,
                correct: `\\( ${a} \\)`,
                choices: [
                    `\\( ${a} \\)`,
                    `\\( ${a + 2} \\)`,
                    `\\( \\sqrt{${a2 - 5}} \\)`,
                    `\\( ${Math.max(1, a - 1)} \\)`
                ],
                explanation: `【解説】余弦定理 \\( a^2 = b^2 + c^2 - 2bc\\cos A \\) より、\\( a^2 = ${b}^2 + ${c}^2 - 2(${b})(${c})(-\\frac{1}{2}) = ${a2} \\)。よって \\( a = ${a} \\) です。`
            };
        },
        mathA_prob: () => {
            let sum = rand(4, 8);
            let count = 0;
            for(let i=1; i<=6; i++){
                for(let j=1; j<=6; j++){
                    if(i+j === sum) count++;
                }
            }
            // 簡易的に分数文字列を作る
            let gcd = (x, y) => y == 0 ? x : gcd(y, x % y);
            let g = gcd(count, 36);
            let n = count / g, d = 36 / g;
            return {
                text: `さいころを2回投げるとき、目の和が \\( ${sum} \\) になる確率を求めよ。`,
                correct: `\\( \\frac{${n}}{${d}} \\)`,
                choices: [
                    `\\( \\frac{${n}}{${d}} \\)`,
                    `\\( \\frac{${n+1}}{${d}} \\)`,
                    `\\( \\frac{1}{${Math.max(2, d-3)}} \\)`,
                    `\\( \\frac{${Math.max(1, n-1)}}{${d}} \\)`
                ],
                explanation: `【解説】目の和が ${sum} になる組み合わせは全部で ${count} 通りあります。全体は 36 通りなので、確率は \\( \\frac{${count}}{36} = \\frac{${n}}{${d}} \\) です。`
            };
        },
        math2_algebra: () => {
            let r2 = rand(4, 10);
            let m = rand(1, 3);
            // y = mx, x^2 + y^2 = r2 => x^2(1+m^2) = r2 -> 調整
            let x2 = 1;
            let total = 1 + m*m;
            let r_sq = total * x2;
            return {
                text: `円 \\( x^2 + y^2 = ${r_sq} \\) と直線 \\( y = ${m}x \\) の第1象限の交点の \\( x \\) 座標を求めよ。`,
                correct: `\\( ${x2} \\)`,
                choices: [
                    `\\( ${x2} \\)`,
                    `\\( ${x2 + 1} \\)`,
                    `\\( \\sqrt{${r_sq}} \\)`,
                    `\\( \\frac{1}{${m}} \\)`
                ],
                explanation: `【解説】\\( y=${m}x \\) を円の式に代入すると \\( x^2 + (${m}x)^2 = ${r_sq} \\) より \\( ${total}x^2 = ${r_sq} \\)。第1象限なので \\( x = ${x2} \\) です。`
            };
        },
        math2_functions: () => {
            let base = rand(2, 4);
            let p1 = rand(2, 4);
            let p2 = rand(2, 3);
            let v1 = Math.pow(base, p1);
            let v2 = Math.pow(base, p2);
            let ans = p1 + p2;
            return {
                text: `\\( \\log_{${base}} ${v1} + \\log_{${base}} ${v2} \\) を計算せよ。`,
                correct: `\\( ${ans} \\)`,
                choices: [
                    `\\( ${ans} \\)`,
                    `\\( ${ans + 1} \\)`,
                    `\\( ${ans * 2} \\)`,
                    `\\( ${Math.max(1, ans - 1)} \\)`
                ],
                explanation: `【解説】底が同じ対数の和は真数の積になります。\\( \\log_{${base}} (${v1} \\times ${v2}) = \\log_{${base}} ${v1*v2} = ${ans} \\) です。`
            };
        },
        math2_calculus: () => {
            let a = rand(2, 4);
            let b = rand(2, 5);
            return {
                text: `関数 \\( f(x) = x^3 - ${a}x^2 + ${b} \\) の導関数 \\( f'(x) \\) を求めよ。`,
                correct: `\\( 3x^2 - ${2*a}x \\)`,
                choices: [
                    `\\( 3x^2 - ${2*a}x \\)`,
                    `\\( 3x^2 - ${a}x \\)`,
                    `\\( x^2 - ${2*a}x \\)`,
                    `\\( 3x^2 - ${2*a}x + ${b} \\)`
                ],
                explanation: `【解説】各項を微分します。\\( (x^3)' = 3x^2 \\)、\\( (-${a}x^2)' = -${2*a}x \\)。定数項は消えるため \\( 3x^2 - ${2*a}x \\) です。`
            };
        },
        mathB_seq: () => {
            let a = rand(1, 4);
            let d = rand(2, 5);
            let n = 10;
            let ans = a + (n - 1) * d;
            return {
                text: `初項 \\( ${a} \\)、公差 \\( ${d} \\) の等差数列の第 \\( ${n} \\) 項を求めよ。`,
                correct: `\\( ${ans} \\)`,
                choices: [
                    `\\( ${ans} \\)`,
                    `\\( ${ans + d} \\)`,
                    `\\( ${ans - d} \\)`,
                    `\\( ${a + n * d} \\)`
                ],
                explanation: `【解説】一般項は \\( a_n = a + (n-1)d \\) です。第${n}項は \\( ${a} + (${n}-1)\\times ${d} = ${ans} \\) となります。`
            };
        },
        mathC_vec: () => {
            let x1 = rand(1, 3);
            let y1 = rand(1, 3);
            let y2 = rand(1, 3);
            let x2 = - (y1 * y2) / x1; // 垂直条件: x1*x2 + y1*y2 = 0 に調整
            // 整数になるように作り直す
            let k = rand(1, 2);
            let X1 = k * y2, Y1 = k;
            let X2 = -Y1, Y2 = X1; // 内積が 0 になる組み合わせ
            return {
                text: `2つのベクトル \\( \\vec{a} = (${X1}, ${Y1}) \\), \\( \\vec{b} = (x, ${Y2}) \\) が垂直であるとき、\\( x \\) の値を求めよ。`,
                correct: `\\( ${X2} \\)`,
                choices: [
                    `\\( ${X2} \\)`,
                    `\\( ${X2 + 2} \\)`,
                    `\\( ${-X2} \\)`,
                    `\\( 0 \\)`
                ],
                explanation: `【解説】垂直な2つのベクトルの内積は 0 になります。\\( ${X1} \\cdot x + ${Y1} \\cdot ${Y2} = 0 \\) を解くと \\( x = ${X2} \\) です。`
            };
        }
    };

    let currentTopic = '';
    let currentTopicName = '';
    let currentQ = null;

    function loadData() {
        let data = localStorage.getItem('math_app_data_v6');
        if (!data) {
            data = { score: 10, solved: 0, mistakes: [] };
            localStorage.setItem('math_app_data_v6', JSON.stringify(data));
        }
        return JSON.parse(data);
    }

    function saveData(data) {
        localStorage.setItem('math_app_data_v6', JSON.stringify(data));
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
        const generator = generators[currentTopic];
        if (!generator) {
            alert("この単元の問題ジェネレーターは準備中です！");
            return;
        }

        // 毎回その場で完全に新しい数値を自動生成
        const rawQ = generator();
        
        let choicesArr = [
            { text: rawQ.correct, isCorrect: true },
            { text: rawQ.choices[1], isCorrect: false },
            { text: rawQ.choices[2], isCorrect: false },
            { text: rawQ.choices[3], isCorrect: false }
        ];
        // 選択肢をシャッフル
        choicesArr.sort(() => Math.random() - 0.5);

        currentQ = {
            text: rawQ.text,
            choices: choicesArr,
            explanation: rawQ.explanation
        };

        let html = `
            <div class="badge">単元：${currentTopicName}（自動生成・初見問題）</div>
            <p style="font-size: 18px; font-weight: bold; margin-top: 10px;">${currentQ.text}</p>
            <div class="grid">
        `;

        currentQ.choices.forEach(choice => {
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
            localStorage.removeItem('math_app_data_v6');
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
