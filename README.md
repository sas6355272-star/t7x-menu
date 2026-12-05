<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>t7x Loading</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: transparent;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: "Segoe UI", Arial, sans-serif;
      overflow: hidden;
      user-select: none;
    }

    .card {
      width: 440px;
      max-width: 92vw;
      padding: 28px 32px 26px;
      border-radius: 18px;
      background: rgba(128, 128, 128, 0.78);
      border: 1.5px solid rgba(0, 229, 255, 0.55);
      box-shadow:
        0 0 24px rgba(0, 229, 255, 0.45),
        inset 0 0 14px rgba(0, 229, 255, 0.12);
      text-align: center;
      backdrop-filter: blur(4px);
    }

    .title {
      font-size: 42px;
      font-weight: 800;
      color: #ffffff;
      letter-spacing: 1px;
      text-shadow:
        0 0 14px rgba(0, 229, 255, 0.85),
        0 2px 6px rgba(0, 0, 0, 0.45);
      margin-bottom: 8px;
    }

    .subtitle {
      font-size: 20px;
      font-weight: 700;
      color: #18e6ff;
      text-shadow: 0 0 12px rgba(24, 230, 255, 0.75);
      margin-bottom: 24px;
    }

    .status-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .status-text {
      color: #18e6ff;
      text-shadow: 0 0 10px rgba(24, 230, 255, 0.65);
      transition: color 0.25s ease, text-shadow 0.25s ease;
    }

    .status-text.done {
      color: #1aff66;
      text-shadow: 0 0 14px rgba(26, 255, 102, 0.9);
    }

    .percent-text {
      color: #18e6ff;
      text-shadow: 0 0 10px rgba(24, 230, 255, 0.65);
    }

    .bar-track {
      width: 100%;
      height: 11px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      overflow: hidden;
      box-shadow: 0 2px 10px rgba(0, 200, 255, 0.25);
    }

    .bar-fill {
      width: 0%;
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #1ae6ff 0%, #0077ff 100%);
      box-shadow: 0 0 14px rgba(26, 230, 255, 0.8);
      transition: width 0.05s linear;
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="title">t7x</div>
    <div class="subtitle">Discord.gg/t7x</div>

    <div class="status-row">
      <span id="statusText" class="status-text">Loading...</span>
      <span id="percentText" class="percent-text">0%</span>
    </div>

    <div class="bar-track">
      <div id="barFill" class="bar-fill"></div>
    </div>
  </div>

  <script>
    const duration = 10000;
    const startTime = performance.now();

    const barFill = document.getElementById("barFill");
    const percentText = document.getElementById("percentText");
    const statusText = document.getElementById("statusText");

    function updateLoading(now) {
      const elapsed = now - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const percent = Math.floor(progress * 100);

      barFill.style.width = `${progress * 100}%`;
      percentText.textContent = `${percent}%`;

      if (progress < 1) {
        requestAnimationFrame(updateLoading);
      } else {
        percentText.textContent = "100%";
        statusText.textContent = "Done ✓";
        statusText.classList.add("done");
      }
    }

    requestAnimationFrame(updateLoading);
  </script>
</body>
</html>
