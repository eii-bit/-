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
    .btn-danger { background: var(--danger); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; }
    .stat-box { border: 1px solid #e2e8f0; padding: 16px; border-radius: 8px; text-align: center; }
    .stat-value { font-size: 24px; font-weight: bold; color: var(--primary); }
    .priority-S { border-left: 6px solid var(--danger); padding-left: 12px; }
    .hidden { display: none; }
    select { width: 100%; padding: 12px; margin-top: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 16px; }
</style>
</head>
<body>
<div class="container">
    <!-- Dashboard -->
    <div id="dashboard" class="card">
        <h1>共通テスト数学 コーチ2027</h1>
        <div class="grid">
            <div class="stat-box">
                <div>総合基礎完成度</div>
                <div class="stat-value" id="overall-score">0%</div>
            </div>
            <div class="stat-box">
                <div>連続学習日数</div>
                <div class="stat-value">1日</div>
            </div>
        </div>

        <h2>今日やるべきタスク</h2>
        <div class="card priority-S">
            <h3>S: 二次関数の最大・最小の復習</h3>
            <p>理由：場合分けの処理で2回連続ミスが発生しています。共通テストの誘導に乗るために必須の処理です。</p>
            <button onclick="startStudy('quadratic_max_min')">学習を開始する</button>
        </div>
    </div>

    <!-- Study Area -->
    <div id="study-area" class="card hidden">
        <h2>Lv2: 典型問題（二次関数）</h2>
        <p>以下の関数の最小値を求めよ。</p>
        <p>$$y = x^2 - 4x + 3 \quad (0 \leqq x \leqq 3)$$</p>
        
        <div class="grid" style="margin-top: 24px;">
            <button class="btn-secondary" onclick="checkAnswer(false)">-1</button>
            <button class="btn-secondary" onclick="checkAnswer(true)">-1 (x=2のとき)</button>
            <button class="btn-secondary" onclick="checkAnswer(false)">3</button>
            <button class="btn-secondary" onclick="checkAnswer(false)">0</button>
        </div>
    </div>

    <!-- Error Analysis -->
    <div id="error-analysis" class="card hidden">
        <h2 style="color: var(--danger);">不正解... ミスの原因は何ですか？</h2>
        <p>単なる不正解で終わらせず、原因を特定しましょう。</p>
        <select id="mistake-reason">
            <option value="knowledge">知識不足・平方完成ができなかった</option>
            <option value="condition">条件見落とし・定義域を確認しなかった</option>
            <option value="calculation">計算ミス</option>
            <option value="time">時間が足りず焦った</option>
        </select>
        <button class="btn-danger" onclick="saveMistakeAndReturn()">分析を保存して復習ページへ</button>
    </div>

</div>

<script>
    // Initialize LocalStorage Data
    if (!localStorage.getItem('math_data')) {
        localStorage.setItem('math_data', JSON.stringify({
            mastery: 12,
            mistakeLogs: []
        }));
    }

    function updateDashboard() {
        const data = JSON.parse(localStorage.getItem('math_data'));
        document.getElementById('overall-score').innerText = `${data.mastery}%`;
    }

    function startStudy(topic) {
        document.getElementById('dashboard').classList.add('hidden');
        document.getElementById('study-area').classList.remove('hidden');
        if (window.MathJax) MathJax.typesetPromise();
    }

    function checkAnswer(isCorrect) {
        document.getElementById('study-area').classList.add('hidden');
        if (isCorrect) {
            alert('正解です！基礎事項が使えています。');
            let data = JSON.parse(localStorage.getItem('math_data'));
            data.mastery = Math.min(100, data.mastery + 2);
            localStorage.setItem('math_data', JSON.stringify(data));
            returnToDashboard();
        } else {
            document.getElementById('error-analysis').classList.remove('hidden');
        }
    }

    function saveMistakeAndReturn() {
        const reason = document.getElementById('mistake-reason').value;
        let data = JSON.parse(localStorage.getItem('math_data'));
        data.mistakeLogs.push({ topic: '二次関数', reason: reason, date: new Date() });
        localStorage.setItem('math_data', JSON.stringify(data));
        
        alert(`原因「${reason}」を記録しました。詳細復習教材を自動生成します。`);
        document.getElementById('error-analysis').classList.add('hidden');
        returnToDashboard();
    }

    function returnToDashboard() {
        document.getElementById('dashboard').classList.remove('hidden');
        updateDashboard();
    }

    updateDashboard();
</script>
</body>
</html>
