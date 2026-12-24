# physical-yokoshima
physics question

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PHYSICAL YOKOSHIMA</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #f5f6f8;
  color: #202b3a;
  font-family: sans-serif;
}

header {
  background: #14283f;
  color: white;
  padding: 65px 25px;
}

header small {
  letter-spacing: 3px;
  color: #9db5ce;
}

header h1 {
  font-size: 32px;
  letter-spacing: 2px;
  margin: 25px 0 12px;
}

header p {
  color: #c6d2df;
  line-height: 1.8;
}

main {
  max-width: 760px;
  margin: auto;
  padding: 35px 22px;
}

h2 {
  font-size: 20px;
  border-bottom: 1px solid #d8dfe7;
  padding-bottom: 12px;
  margin-top: 35px;
}

.card {
  background: white;
  padding: 22px;
  margin: 15px 0;
  border: 1px solid #e0e5eb;
  border-radius: 7px;
}

.card h3 {
  margin-top: 0;
}

.card p {
  color: #697789;
  font-size: 14px;
}

footer {
  text-align: center;
  padding: 35px;
  color: #8993a0;
  font-size: 12px;
}
  .card p {
  font-size: 14px;
  color: #64748b;
}

  .new-badge {
  display: inline-block;
  margin-left: 8px;
  padding: 2px 8px;
  font-size: 0.72em;
  font-weight: bold;
  color: #ffffff;
  background-color: #e63946;
  border-radius: 999px;
  vertical-align: middle;
}

</style>
</head>

<body>

<header>
  <small>ORIGINAL PHYSICS PROBLEMS</small>
  <h1>PHYSICAL<br>YOKOSHIMA</h1>
  <p>物理を考え、物理を楽しむ。</p>
</header>

<main>

  <h2>ABOUT</h2>
  <p>
    オリジナルの物理問題を制作・公開する
    個人サイトです。作ったやつから載せていきます。勉強、趣味にどうぞ。また、印刷する場合に合わせて問題を書いているので、ドキュメントの設定から印刷レイアウトの配置にした方が問題が見やすいです。教えておきます。
  </p>

  <h2>PROBLEMS</h2>

  <div class="card">
  <h3>
    <a href="https://docs.google.com/document/d/11Lq1VkreIcIXbeMycLwrwd2QMQxPEstwyKXYEWX475M/edit?usp=drivesdk" target="_blank">
      01. ヨーヨーの運動
    </a>
  </h3>
  <p>MECHANICS / 力学</p>
  <p><a href="https://docs.google.com/document/d/16bNSic9jgA1D6e8AVBOISZvvhZpDJu71fu_dImGuEk8/edit?usp=drivesdk">解答、解説</a> ←Click to View </p>
    </div>

    <div class="card">
      <h3>
<a href="https://docs.google.com/document/d/12ratJOU51r_ReYPkUfhV-QQYscv6cs8DwgDEt2F-bds/edit?usp=drivesdk">
          02. 直列回路と過渡現象
        </a>
      </h3>
      <p>ELECTROMAGNETISM / 電磁気</p>
      <p><a href="https://docs.google.com/document/d/18GPQ_Nk08KFmdUJN-ro9qx62tECCbJF0i9va0xqzE7E/edit?usp=drivesdk">解答、解説</a> ←Click to View </p>
    </div>


     <div class="card">
      <h3>
<a href="https://docs.google.com/document/d/13gsx3JBrc7FRWf9WY_Vhx_4Wfk6Jmj23AQly8xppcGs/edit?usp=drivesdk">
          03. 弦の振動と気柱の共鳴
        </a>
      </h3>
      <p>WAVES / 波動</p>
      <p><a href="https://docs.google.com/document/d/1B4253FwMsuiyuZxF3KVBZzwUW-KCBUnKtkMfG_5cIpc/edit?usp=drivesdk">解答、解説</a> ←Click to View </p>
    </div>

        <div class="card">
            <h3>
<a href="https://docs.google.com/document/d/159uGh29qXHuzzjdhPyjWUy2Yb0O0POfnBEHClV8veZo/edit?usp=drivesdk">
                    04. 熱量
                </a>
            </h3>
            <p>THERMODYNAMICS / 熱力学</p>
            <p><a href="https://docs.google.com/document/d/1BRrenpebpB01t7rXC42mW8mbAGXMStEnBvqVqI1Xf1w/edit?usp=drivesdk">解答、解説</a> ←Click to View </p>
        </div>

        <div class="card">
            <h3> 
<a href="https://docs.google.com/document/d/16aBL3Y601gELsSC0AOKN37mdNbe2CNTDPe7hABSHgMM/edit?usp=drivesdk">
                    05. ドップラーと速度
                </a>
            </h3>
            <p>WAVES・MECHANICS / 波動・力学</p>
            <p><a href="https://docs.google.com/document/d/1BnW7fUu4EFhGMnHOBsBhMcB5KNrXbM2KNVgBSEZXZLA/edit?usp=drivesdk">解答、解説</a> ←Click to View </p>
        </div>


</main>

<footer>
  PHYSICAL YOKOSHIMA

<script>
  const cards = document.querySelectorAll('.card');
  let maxNum = -1;
  let latestHeading = null;

  cards.forEach((card) => {
    const h3 = card.querySelector('h3');
    if (!h3) return;
    const match = h3.textContent.trim().match(/^(\d+)\./);
    if (!match) return;

    const num = Number(match[1]);
    if (num > maxNum) {
      maxNum = num;
      latestHeading = h3;
    }
  });

  if (latestHeading) {
    const badge = document.createElement('span');
    badge.className = 'new-badge';
    badge.textContent = 'New！';
    latestHeading.appendChild(badge);
  }
</script>
