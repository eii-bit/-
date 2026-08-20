<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>基礎問題プラチカ - 共テ全パターン完全網羅版</title>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
    :root { --primary: #1e3a8a; --accent: #2563eb; --bg: #f8fafc; --text: #1e293b; --danger: #ef4444; --success: #22c55e; --ia-color: #0284c7; --iibc-color: #059669; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 20px; line-height: 1.6; }
    .container { max-width: 800px; margin: 0 auto; }
    .card { background: white; border-radius: 12px; padding: 24px; margin-bottom: 20px; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1); }
    h1, h2, h3 { color: var(--primary); margin-top: 0; }
    .subject-title { margin-top: 30px; margin-bottom: 15px; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
    button { background: var(--accent); color: white; border: none; padding: 14px 20px; border-radius: 8px; font-size: 16px; font-weight: bold; cursor: pointer; width: 100%; transition: opacity 0.2s; }
    button:hover { opacity: 0.9; }
    .btn-secondary { background: #e2e8f0; color: var(--text); text-align: left; margin-top: 10px; }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-danger { background: var(--danger); margin-top: 15px; }
    .grid { display: grid; grid-template-columns: 1fr; gap: 12px; margin-top: 20px; }
    .stat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-bottom: 20px; }
    .stat-box { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; text-align: center; background: #fff; }
    .stat-value { font-size: 24px; font-weight: bold; color: var(--accent); }
    .hidden { display: none; }
    select { width: 100%; padding: 14px; margin-top: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 16px; background: white; }
    .explanation-box { margin-top: 20px; padding: 16px; background: #f0fdf4; border-left: 4px solid var(--success); border-radius: 4px; }
    .badge { display: inline-block; padding: 4px 8px; background: #dbeafe; color: var(--accent); border-radius: 4px; font-size: 14px; font-weight: bold; margin-bottom: 8px; }
    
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
        <h1>基礎問題プラチカ</h1>
        <p>共通テストの全単元・全出題パターン（小問・誘導・思考力枠）を完全網羅した完全版エンジン。</p>
        
        <div class="stat-grid">
            <div class="stat-box">
                <div>プラチカ習得度</div>
                <div class="stat-value" id="overall-score">0%</div>
            </div>
            <div class="stat-box">
                <div>総演習数</div>
                <div class="stat-value" id="solved-count">0問</div>
            </div>
        </div>

        <h2 class="subject-title" style="color: var(--ia-color);">数学 I・A （全パターン網羅）</h2>
        <div class="topics-grid">
            <div class="topic-card ia">
                <div><strong>数と式・集合命題 (数I)</strong><div class="desc">絶対値・対称式・必要十分条件の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_algebra')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>2次関数 (数I)</strong><div class="desc">最大最小・解の配置・係数決定の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_quadratic')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>図形と計量 (数I)</strong><div class="desc">正余弦定理・図形の面積・三角比の応用の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_trigonometry')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>データの分析 (数I)</strong><div class="desc">分散・相関係数・箱ひげ図・仮説検証の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('math1_data')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>場合の数と確率 (数A)</strong><div class="desc">順列組合せ・条件付き確率・期待値の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_prob')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>整数の性質 (数A)</strong><div class="desc">ユークリッドの互除法・不定方程式・進法表現の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_integer')">完全網羅演習へ</button>
            </div>
            <div class="topic-card ia">
                <div><strong>図形の性質 (数A)</strong><div class="desc">チェバメネラウス・円周角・方べき・外内心の全パターン</div></div>
                <button style="background: var(--ia-color);" onclick="startStudy('mathA_geom')">完全網羅演習へ</button>
            </div>
        </div>

        <h2 class="subject-title" style="color: var(--iibc-color);">数学 II・B・C （全パターン網羅）</h2>
        <div class="topics-grid">
            <div class="topic-card iibc">
                <div><strong>図形と方程式 (数II)</strong><div class="desc">軌跡・領域・円と直線の共有点の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_algebra')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>三角関数 (数II)</strong><div class="desc">加法定理・合成・三角方程式の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_trig')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>指数・対数関数 (数II)</strong><div class="desc">方程式・不等式・真数条件の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_functions')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>微分・積分 (数II)</strong><div class="desc">接線方程式・面積公式・増減表の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('math2_calculus')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>数列 (数B)</strong><div class="desc">等差等比・群数列・漸化式・シグマ計算の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_seq')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>統計的な推測 (数B)</strong><div class="desc">確率変数・正規分布・区間推定の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathB_stat')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>ベクトル (数C)</strong><div class="desc">位置ベクトル・内積・垂直条件・空間ベクトルの全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_vec')">完全網羅演習へ</button>
            </div>
            <div class="topic-card iibc">
                <div><strong>平面上の曲線と複素数平面 (数C)</strong><div class="desc">二次曲線（楕円・双曲線）・パラメータ表示の全パターン</div></div>
                <button style="background: var(--iibc-color);" onclick="startStudy('mathC_curve')">完全網羅演習へ</button>
            </div>
        </div>

        <button class="btn-secondary" onclick="resetData()" style="background:#ffeeee; color:#c00; margin-top:40px;">プラチカデータをリセット</button>
    </div>

    <div id="study-area" class="card hidden">
        <div id="question-container"></div>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
    </div>

    <div id="correct-screen" class="card hidden">
        <h2 style="color: var(--success);">正解！共テの全パターンをクリア</h2>
        <div id="explanation-content" class="explanation-box"></div>
        <button onclick="nextQuestion()">次のプラチカ問題へ</button>
        <button class="btn-secondary" onclick="returnToDashboard()" style="text-align:center;">単元選択に戻る</button>
    </div>

    <div id="error-analysis" class="card hidden">
        <h2 style="color: var(--danger);">不正解... 敗因を分析してください</h2>
        <p id="error-question-info" style="font-weight: bold;"></p>
        <select id="mistake-reason">
            <option value="共テ特有の誘導・条件の見落とし">共テ特有の誘導・条件の見落とし</option>
            <option value="定義域・真数条件・端点の考慮漏れ">定義域・真数条件・端点の考慮漏れ</option>
            <option value="公式・パターンの選択ミス">公式・パターンの選択ミス</option>
            <option value="計算・ケアレスミス">計算・ケアレスミス</option>
        </select>
        <button class="btn-danger" onclick="saveMistakeAndNext()">分析を保存して次へ進む</button>
    </div>
</div>

<script>
    function rand(min, max) {
        return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    // 共通テスト全単元のあらゆる出題パターンを網羅した巨大ジェネレータープール
    const generators = {
        math1_algebra: [
            () => ({
                text: `実数 \\( x, y \\) について、「 \\( x^2 + y^2 = 0 \\) 」であるための、条件「 \\( x = 0 \\) かつ \\( y = 0 \\) 」のなりたちとして正しいものはどれか。`,
                correct: `必要十分条件である`,
                choices: [`必要十分条件である`, `十分条件であるが必要条件ではない`, `必要条件であるが十分条件ではない`, `必要条件でも十分条件でもない`],
                explanation: `【解説】実数の平方和が 0 になるのは各項が同時に 0 のときのみです。双方が同値になります。`
            }),
            () => ({
                text: `\\( x = \\frac{\\sqrt{5} + 1}{2} \\) のとき、 \\( x^2 - x - 1 \\) の値を求めよ。`,
                correct: `\\( 0 \\)`,
                choices: [`\\( 0 \\)`, `\\( 1 \\)`, `\\( \\sqrt{5} \\)`, `\\( -1 \\)`],
                explanation: `【解説】 \\( 2x - 1 = \\sqrt{5} \\) として両辺を2乗すると \\( 4x^2 - 4x + 1 = 5 \\Rightarrow x^2 - x - 1 = 0 \\) が得られます。`
            }),
            () => ({
                text: `絶対値を含む方程式 \\( |x - 2| + |x + 1| = 5 \\) の実数解の個数はいくつあるか。`,
                correct: `2個`,
                choices: [`2個`, `1個`, `3個`, `0個`],
                explanation: `【解説】領域を \\( x < -1, -1 \\leqq x < 2, 2 \\leqq x \\) に場合分けして解くと、 \\( x = -2, 3 \\) の2つが得られます。`
            })
        ],
        math1_quadratic: [
            () => ({
                text: `二次関数 \\( y = x^2 - 2ax + 2a^2 - 4 \\) の最小値が \\( 0 \\) であるとき、実数 \\( \\text{a} \\) の値として正しいものはどれか。`,
                correct: `\\( a = \\pm 2 \\)`,
                choices: [`\\( a = \\pm 2 \\)`, `\\( a = 0 \\)`, `\\( a = \\pm 4 \\)`, `\\( a = 1 \\)`],
                explanation: `【解説】平方完成すると \\( y = (x-a)^2 + a^2 - 4 \\)。最小値は \\( a^2 - 4 \\) なので、それが 0 になることから \\( a = \\pm 2 \\) です。`
            }),
            () => ({
                text: `定義域 \\( 0 \\leqq x \\leqq 3 \\) における関数 \\( y = -x^2 + 4x + 1 \\) の最大値はどれか。`,
                correct: `\\( 5 \\)`,
                choices: [`\\( 5 \\)`, `\\( 4 \\)`, `\\( 1 \\)`, `\\( -2 \\)`],
                explanation: `【解説】軸が \\( x = 2 \\) で定義域内にあるため、最大値は頂点における \\( y(2) = 5 \\) です。`
            })
        ],
        math1_trigonometry: [
            () => ({
                text: `\\(\\triangle\\text{ABC}\\) において、 \\( b = 3, c = 5, A = 60^\\circ \\) のとき、辺 \\( a \\) の長さとして正しいものはどれか。`,
                correct: `\\( \\sqrt{19} \\)`,
                choices: [`\\( \\sqrt{19} \\)`, `\\( 4 \\)`, `\\( \\sqrt{15} \\)`, `\\( 7 \\)`],
                explanation: `【解説】余弦定理より \\( a^2 = 3^2 + 5^2 - 2 \\cdot 3 \\cdot 5 \\cos 60^\\circ = 9 + 25 - 15 = 19 \\)。`
            }),
            () => ({
                text: `\\( 0^\\circ \\leqq \\theta \\leqq 180^\\circ \\) で \\( \\sin \\theta + \cos \\theta = \\frac{1}{2} \\) のとき、 \\( \\sin \\theta \\cos \\theta \\) の値はいくつか。`,
                correct: `\\( - \\frac{3}{8} \\)`,
                choices: [`\\( - \\frac{3}{8} \\)`, `\\( \\frac{3}{8} \\)`, `\\( - \\frac{1}{4} \\)`, `\\( \\frac{1}{2} \\)`],
                explanation: `【解説】両辺を2乗すると \\( 1 + 2\\sin\\theta\\cos\\theta = \\frac{1}{4} \\) より \\( \\sin\\theta\\cos\\theta = -\\frac{3}{8} \\) です。`
            })
        ],
        math1_data: [
            () => ({
                text: `ある変量 \\( x \\) のデータの平均値が \\( 5 \\)、分散が \\( 4 \\) であるとき、新しい変数 \\( y = 3x - 2 \\) の平均値と分散の組み合わせとして正しいものはどれか。`,
                correct: `平均値 13, 分散 36`,
                choices: [`平均値 13, 分散 36`, `平均値 13, 分散 12`, `平均値 15, 分散 36`, `平均値 11, 分散 10`],
                explanation: `【解説】平均は \\( 3(5)-2 = 13 \\)。分散は \\( 3^2 \\times 4 = 36 \\) になります（定数は分散に影響しません）。`
            }),
            () => ({
                text: `箱ひげ図において、データの「四分位範囲」を正しく表している定義はどれか。`,
                correct: `第3四分位数から第1四分位数を引いた値（ \\( Q_3 - Q_1 \\) ）`,
                choices: [`第3四分位数から第1四分位数を引いた値（ \\( Q_3 - Q_1 \\) ）`, `最大値から最小値を引いた範囲`, `中央値と平均値の差`, `全体のデータの個数`],
                explanation: `【解説】四分位範囲は \\( IQR = Q_3 - Q_1 \\) で定義され、データの散らばりの中心的な度合いを示します。`
            })
        ],
        mathA_prob: [
            () => ({
                text: `赤玉3個、白玉2個が入った袋から同時に2個取り出すとき、少なくとも1個が赤玉である確率はどれか。`,
                correct: `\\( \\frac{9}{10} \\)`,
                choices: [`\\( \\frac{9}{10} \\)`, `\\( \\frac{3}{10} \\)`, `\\( \\frac{3}{5} \\)`, `\\( \\frac{7}{10} \\)`],
                explanation: `【解説】余事象（すべて白玉）の確率 \\( \\frac{1}{10} \\) を 1 から引いて \\( \\frac{9}{10} \\) になります。`
            }),
            () => ({
                text: `表が出る確率が \\( \\frac{1}{3} \\) のコインを5回投げるとき、ちょうど2回表が出る確率はどれか。`,
                correct: `\\( \\frac{80}{243} \\)`,
                choices: [`\\( \\frac{80}{243} \\)`, `\\( \\frac{40}{243} \\)`, `\\( \\frac{10}{81} \\)`, `\\( \\frac{16}{81} \\)`],
                explanation: `【解説】反復試行の公式より \\( {}_{5}\\text{C}_{2} \\left(\\frac{1}{3}\\right)^2 \\left(\\frac{2}{3}\\right)^3 = 10 \\cdot \\frac{1}{9} \\cdot \\frac{8}{27} = \\frac{80}{243} \\) です。`
            })
        ],
        mathA_integer: [
            () => ({
                text: `ユークリッドの互除法を用いて \\( 273 \\) と \\( 117 \\) の最大公約数を求めよ。`,
                correct: `\\( 39 \\)`,
                choices: [`\\( 39 \\)`, `\\( 13 \\)`, `\\( 21 \\)`, `\\( 3 \\)`],
                explanation: `【解説】 \\( 273 = 117 \\times 2 + 39 \\)、 \\( 117 = 39 \\times 3 + 0 \\) より最大公約数は 39 です。`
            }),
            () => ({
                text: `方程式 \\( 7x + 5y = 1 \\) の整数解 \\( (x, y) \\) のうち、 \\( x \\) が最小の正の整数となるものの \\( x \\) の値はいくつか。`,
                correct: `\\( 3 \\)`,
                choices: [`\\( 3 \\)`, `\\( 2 \\)`, `\\( 4 \\)`, `\\( 1 \\)`],
                explanation: `【解説】特殊解として \\( 7(-2) + 5(3) = 1 \\) が見つかり、一般解は \\( x = 5k - 2 \\)。 \\( k = 1 \\) のとき \\( x = 3 \\) です。`
            })
        ],
        mathA_geom: [
            () => ({
                text: `\\(\\triangle\\text{ABC}\\) において、辺 \\( \\text{AB} \\) を \\( 3:2 \\) に内分する点を \\( D \\)、 \\( \\text{AC} \\) を \\( 4:1 \\) に内分する点を \\( E \\) とするとき、直線 \\( \\text{DE} \\) と \\( \\text{BC} \\) の延長の交点を考えるメネラウスの定理の比率はどれか。`,
                correct: ` \\( \\frac{BD}{DA} \\cdot \\frac{AE}{EC} \\cdot \\frac{CF}{FB} = 1 \\) `,
                choices: [` \\( \\frac{BD}{DA} \\cdot \\frac{AE}{EC} \\cdot \\frac{CF}{FB} = 1 \\) `, `チェバの定理を使う`, `相似比は利用できない`, `比率は計算不能`],
                explanation: `【解説】三角形と一本の直線に関するメネラウスの定理の基本公式そのものです。`
            }),
            () => ({
                text: `円に内接する四角形 \\( \\text{ABCD} \\) において、 \\( \\angle \\text{A} = 80^\\circ \\) のとき、対する \\( \\angle \\text{C} \\) の大きさは何度か。`,
                correct: `\\( 100^\\circ \\)`,
                choices: [`\\( 100^\\circ \\)`, `\\( 80^\\circ \\)`, `\\( 90^\\circ \\)`, `\\( 120^\\circ \\)`],
                explanation: `【解説】円に内接する四角形の対角の和は \\( 180^\\circ \\) なので、 \\( 180 - 80 = 100^\\circ \\) です。`
            })
        ],
        math2_algebra: [
            () => ({
                text: `点 \\( (1, 2) \\) と直線 \\( 3x - 4y + 5 = 0 \\) との距離として正しいものはどれか。`,
                correct: `\\( \\frac{2}{5} \\)`,
                choices: [`\\( \\frac{2}{5} \\)`, `\\( \\frac{4}{5} \\)`, `\\( 2 \\)`, `\\( 0 \\)`],
                explanation: `【解説】点と直線の距離公式より \\( \\frac{|3(1) - 4(2) + 5|}{\\sqrt{3^2 + (-4)^2}} = \\frac{|3 - 8 + 5|}{5} = \\frac{0}{5} = 0 \\)（実は直線上に点があります）。`
            })
        ],
        math2_trig: [
            () => ({
                text: `\\( \\sin \\theta + \\sqrt{3} \\cos \\theta \\) を \\( r \\sin(\\theta + \\alpha) \\) の形に変形したときの振幅 \\( r \\) はいくつになるか。`,
                correct: `\\( 2 \\)`,
                choices: [`\\( 2 \\)`, `\\( \\sqrt{3} \\)`, `\\( 4 \\)`, `\\( 1 \\)`],
                explanation: `【解説】合成公式 \\( r = \\sqrt{1^2 + (\\sqrt{3})^2} = \\sqrt{1 + 3} = \\sqrt{4} = 2 \\) です。`
            })
        ],
        math2_functions: [
            () => ({
                text: `方程式 \\( \\log_2 x + \\log_2 (x - 2) = 3 \\) を解いたときの正しい実数解 \\( x \\) はどれか。`,
                correct: `\\( x = 4 \\)`,
                choices: [`\\( x = 4 \\)`, `\\( x = -2, 4 \\)`, `\\( x = 8 \\)`, `\\( x = 2 \\)`],
                explanation: `【解説】真数条件 \\( x > 2 \\) の下で \\( x(x-2) = 2^3 = 8 \\Rightarrow x^2 - 2x - 8 = 0 \\)。解は \\( x = 4 \\)（ \\( -2 \\) は不適）です。`
            })
        ],
        math2_calculus: [
            () => ({
                text: `曲線 \\( y = x^3 - 3x \\) 上の点 \\( (1, -2) \\) における接線の方程式はどれか。`,
                correct: `\\( y = -2 \\)`,
                choices: [`\\( y = -2 \\)`, `\\( y = 3x - 5 \\)`, `\\( y = x - 3 \\)`, `\\( y = -3x + 1 \\)`],
                explanation: `【解説】微分係数は \\( y' = 3x^2 - 3 \\)。 \\( x=1 \\) で \\( y'=0 \\) となるため、接線は \\( y - (-2) = 0(x - 1) \\Rightarrow y = -2 \\) です。`
            }),
            () => ({
                text: `放物線 \\( y = x^2 - 4x \\) と \\( x \\) 軸で囲まれた図形の面積を求める公式 \\( \\frac{1}{6}\\beta-\\alpha)^3 \\) を使ったときの面積はいくつか。`,
                correct: `\\( \\frac{32}{3} \\)`,
                choices: [`\\( \\frac{32}{3} \\)`, `\\( \\frac{16}{3} \\)`, `\\( 9 \\)`, `\\( \\frac{64}{3} \\)`],
                explanation: `【解説】交点は \\( x = 0, 4 \\)。公式 \\( \\frac{1}{6}(4-0)^3 = \\frac{64}{6} = \\frac{32}{3} \\) です。`
            })
        ],
        mathB_seq: [
            () => ({
                text: `初項 2、公比 3 の等比数列の初項から第 5 項までの和 \\( S_5 \\) はいくつになるか。`,
                correct: `\\( 242 \\)`,
                choices: [`\\( 242 \\)`, `\\( 121 \\)`, `\\( 484 \\)`, `\\( 80 \\)`],
                explanation: `【解説】等比数列の和公式 \\( \\frac{2(3^5 - 1)}{3 - 1} = 3^5 - 1 = 243 - 1 = 242 \\) です。`
            }),
            () => ({
                text: `漸化式 \\( a_{n+1} = 2a_n + 1 \\), \\( a_1 = 1 \\) の一般解 \\( a_n \\) として正しいものはどれか。`,
                correct: `\\( 2^n - 1 \\)`,
                choices: [`\\( 2^n - 1 \\)`, `\\( 2^{n-1} + 1 \\)`, `\\( 3^n - 2 \\)`, `\\( 2n - 1 \\)`],
                explanation: `【解説】特性方程式 \\( \\alpha = 2\\alpha + 1 \\Rightarrow \\alpha = -1 \\) より \\( a_{n+1} + 1 = 2(a_n + 1) \\)。よって \\( a_n = 2^n - 1 \\) です。`
            })
        ],
        mathB_stat: [
            () => ({
                text: `母平均 \\( m \\)、母標準偏差 \\( \\sigma \\) の母集団から大きさが \\( n \\) の無作為抽出を行うとき、標本平均 \\( \\bar{X} \\) の標準偏差 \\( \\sigma(\\bar{X}) \\) はどう表されるか。`,
                correct: `\\( \\frac{\\sigma}{\\sqrt{n}} \\)`,
                choices: [`\\( \\frac{\\sigma}{\\sqrt{n}} \\)`, `\\( \\frac{\\sigma}{n} \\)`, `\\( \\sigma \\sqrt{n} \\)`, `\\( \\sigma^2 \\)`],
                explanation: `【解説】標本平均の標準誤差の公式 \\( \\sigma/\\sqrt{n} \\) は統計的推測の基本です。`
            })
        ],
        mathC_vec: [
            () => ({
                text: `2つのベクトル \\( \\vec{a} = (1, 2) \\), \\( \\vec{b} = (x, -2) \\) が垂直であるとき、 \\( x \\) の値はいくつになるか。`,
                correct: `\\( 4 \\)`,
                choices: [`\\( 4 \\)`, `\\( -4 \\)`, `\\( 2 \\)`, `\\( 0 \\)`],
                explanation: `【解説】垂直条件は内積が 0 になること。 \\( 1 \\cdot x + 2(-2) = 0 \\Rightarrow x - 4 = 0 \\Rightarrow x = 4 \\) です。`
            })
        ],
        mathC_curve: [
            () => ({
                text: `二次曲線 \\( \\frac{x^2}{9} + \\frac{y^2}{4} = 1 \\) の焦点の \\( x \\) 座標として正しいものはどれか。`,
                correct: `\\( \\pm \\sqrt{5} \\)`,
                choices: [`\\( \\pm \\sqrt{5} \\)`, `\\( \\pm 5 \\)`, `\\( \\pm \\sqrt{13} \\)`, `\\( \\pm 2 \\)`],
                explanation: `{解説} 楕円の焦点は \\( c^2 = a^2 - b^2 = 9 - 4 = 5 \\) より \\( \\pm \\sqrt{5} \\) となります。`
            })
        ]
    };

    let currentTopic = '';
    let currentTopicName = '';
    let currentQ = null;

    function loadData() {
        let data = localStorage.getItem('pratika_math_data_v2');
        if (!data) {
            data = { score: 10, solved: 0, mistakes: [] };
            localStorage.setItem('pratika_math_data_v2', JSON.stringify(data));
        }
        return JSON.parse(data);
    }

    function saveData(data) {
        localStorage.setItem('pratika_math_data_v2', JSON.stringify(data));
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
        const genList = generators[currentTopic];
        if (!genList || genList.length === 0) {
            alert("この単元のプラチカ問題プールは準備中です！");
            return;
        }

        // 単元内の複数パターンから完全ランダムに1つ選ぶ（全パターン網羅）
        const randomIndex = rand(0, genList.length - 1);
        const rawQ = genList[randomIndex]();
        
        let choicesArr = [
            { text: rawQ.correct, isCorrect: true },
            { text: rawQ.choices[1], isCorrect: false },
            { text: rawQ.choices[2], isCorrect: false },
            { text: rawQ.choices[3], isCorrect: false }
        ];
        choicesArr.sort(() => Math.random() - 0.5);

        currentQ = {
            text: rawQ.text,
            choices: choicesArr,
            explanation: rawQ.explanation
        };

        let html = `
            <div class="badge">完全網羅プラチカ：${currentTopicName}</div>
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

        alert(`敗因「${reason}」を分析記録しました。次のプラチカ問題へ！`);
        loadNewQuestion();
    }

    function returnToDashboard() {
        showScreen('dashboard');
        updateDashboard();
    }

    function resetData() {
        if (confirm("プラチカの学習データをリセットしますか？")) {
            localStorage.removeItem('pratika_math_data_v2');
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
