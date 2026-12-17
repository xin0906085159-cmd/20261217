---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://xin0906085159-cmd.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://xin0906085159-cmd.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/xin0906085159-cmd/20261217
📝 **HackMD 筆記**：https://hackmd.io/@sherryli/r1Bo0ZbZ7x
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:32:31

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、多棟顏色不同的房子（方塊加四角錐屋頂，多邊形方塊與圓形屋頂）、多棵不同顏色的樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子，帶著一隻狗；遊戲在 game/index.html，數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪，主角就會走到那裏，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>
  <style>
    /* 讓整個網頁佔滿螢幕，禁止捲動與長按選取，方便電腦與手機遊玩 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #111;
      font-family: "Noto Sans TC", "Microsoft JhengHei", system-ui, sans-serif;
    }

    /* 3D 畫布全螢幕顯示 */
    #scene-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* 進出電玩店時的黑幕漸變遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕蓋在 3D 畫面上方的 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      display: none;
      z-index: 30;
      background: #222;
    }

    #game-frame.active {
      display: block;
    }

    /* 畫面最上方中央的闖關完成橫幅 */
    #clear-banner {
      position: fixed;
      top: 18px;
      left: 50%;
      transform: translateX(-50%) translateY(-140%);
      background: rgba(24, 16, 42, 0.9);
      color: #ffe66d;
      border: 2px solid #ff4ecd;
      box-shadow: 0 0 20px rgba(255, 78, 205, 0.55);
      padding: 12px 26px;
      border-radius: 999px;
      font-size: clamp(16px, 2.4vw, 24px);
      font-weight: 700;
      letter-spacing: 1px;
      z-index: 25;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      opacity: 0;
      pointer-events: none;
      white-space: nowrap;
    }

    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* 提示文字：電腦版在畫面下方中央 */
    #prompt-box {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 18, 28, 0.78);
      color: #fff;
      padding: 10px 20px;
      border-radius: 12px;
      font-size: clamp(14px, 2vw, 18px);
      border: 1px solid rgba(255, 255, 255, 0.22);
      z-index: 15;
      pointer-events: none;
      text-align: center;
      max-width: 92vw;
    }

    /* 手機 / 觸控 / 窄螢幕模式：提示文字改放畫面上方 */
    body.is-mobile #prompt-box {
      top: 14px;
      bottom: auto;
      font-size: 14px;
      padding: 8px 14px;
    }

    /* 手機左下角方向按鈕群（↑ ↓ ← →） */
    #mobile-dpad {
      display: none;
      position: fixed;
      left: 20px;
      bottom: 20px;
      width: 156px;
      height: 156px;
      z-index: 22;
      touch-action: none;
    }

    body.is-mobile #mobile-dpad {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
    }

    .dpad-btn {
      background: rgba(255, 255, 255, 0.22);
      border: 1.5px solid rgba(255, 255, 255, 0.5);
      border-radius: 12px;
      color: #fff;
      font-size: 20px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      backdrop-filter: blur(4px);
    }

    .dpad-btn:active,
    .dpad-btn.pressed {
      background: rgba(255, 105, 180, 0.72);
      transform: scale(0.95);
    }

    .dpad-empty {
      pointer-events: none;
    }

    /* 手機右下角圓形「E」開門按鈕 */
    #mobile-e-btn {
      display: none;
      position: fixed;
      right: 24px;
      bottom: 34px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 62, 165, 0.78);
      border: 2.5px solid #ffd6ee;
      color: #fff;
      font-size: 26px;
      font-weight: 800;
      box-shadow: 0 6px 18px rgba(255, 62, 165, 0.45);
      z-index: 22;
      touch-action: none;
      align-items: center;
      justify-content: center;
    }

    body.is-mobile #mobile-e-btn {
      display: flex;
    }

    #mobile-e-btn:active {
      transform: scale(0.93);
      background: rgba(255, 120, 195, 0.95);
    }
  </style>

  <!-- 設定本機 three.module.js 的 importmap，不連外網 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- Three.js 3D 場景畫布 -->
  <canvas id="scene-canvas"></canvas>

  <!-- 進出電玩店轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 闖關完成上方橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 互動提示文字 -->
  <div id="prompt-box">使用方向鍵或 WASD 走路，也可點擊地面移動；靠近電玩店按 E 開門</div>

  <!-- 手機左下角方向鍵 -->
  <div id="mobile-dpad" aria-label="方向控制">
    <div class="dpad-empty"></div>
    <button type="button" class="dpad-btn" data-dir="up" aria-label="向上">↑</button>
    <div class="dpad-empty"></div>
    <button type="button" class="dpad-btn" data-dir="left" aria-label="向左">←</button>
    <div class="dpad-empty"></div>
    <button type="button" class="dpad-btn" data-dir="right" aria-label="向右">→</button>
    <div class="dpad-empty"></div>
    <button type="button" class="dpad-btn" data-dir="down" aria-label="向下">↓</button>
    <div class="dpad-empty"></div>
  </div>

  <!-- 手機右下角圓形 E 按鈕 -->
  <button type="button" id="mobile-e-btn" aria-label="開門">E</button>

  <!-- 載入 p5.js 闖關測驗的全螢幕 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <script type="module">
    import * as THREE from 'three';

    // ==========================================
    // 1. 基本場景、相機與渲染器初始化
    // ==========================================
    const canvas = document.getElementById('scene-canvas');
    const fadeOverlay = document.getElementById('fade-overlay');
    const clearBanner = document.getElementById('clear-banner');
    const promptBox = document.getElementById('prompt-box');
    const gameFrame = document.getElementById('game-frame');
    const mobileEBtn = document.getElementById('mobile-e-btn');

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 清朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 28, 65);  // 遠景微霧增加深度感

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;

    // 燈光設定：環境光 + 平行日光（產生陰影）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfff7e0, 1.15);
    dirLight.position.set(16, 26, 14);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 70;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // ==========================================
    // 2. 小鎮地面（40×40 草地）與十字道路
    // ==========================================
    const TOWN_HALF = 20; // 40×40 範圍為 [-20, 20]
    const WALK_LIMIT = 18.8; // 主角不可走出小鎮邊界

    const groundGeo = new THREE.PlaneGeometry(40, 40);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0x5cb85c, // 草地綠
      roughness: 0.9
    });
    const groundMesh = new THREE.Mesh(groundGeo, groundMat);
    groundMesh.rotation.x = -Math.PI / 2;
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    // 十字道路材質（深灰柏油路）
    const roadMat = new THREE.MeshStandardMaterial({
      color: 0x3b4048,
      roughness: 0.85
    });

    // 東西向道路（沿 X 軸）
    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 5.2), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.015;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 南北向道路（沿 Z 軸）
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5.2, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.015;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 道路中央白色虛線標記
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xf8f9fa });
    for (let p = -17.5; p <= 17.5; p += 3.5) {
      // 避開中心十字路口
      if (Math.abs(p) < 2.2) continue;
      const lineX = new THREE.Mesh(new THREE.PlaneGeometry(1.5, 0.16), lineMat);
      lineX.rotation.x = -Math.PI / 2;
      lineX.position.set(p, 0.025, 0);
      scene.add(lineX);

      const lineZ = new THREE.Mesh(new THREE.PlaneGeometry(0.16, 1.5), lineMat);
      lineZ.rotation.x = -Math.PI / 2;
      lineZ.position.set(0, 0.025, p);
      scene.add(lineZ);
    }

    // 存放所有建築物的碰撞箱（AABB: { minX, maxX, minZ, maxZ }）
    const colliders = [];

    // ==========================================
    // 3. 電玩店（深紫色大房子 + 霓虹粉紅招牌 + 可轉開的門）
    // ==========================================
    const arcadeGroup = new THREE.Group();
    const arcadePos = new THREE.Vector3(-9.5, 0, -9.5);
    arcadeGroup.position.copy(arcadePos);
    scene.add(arcadeGroup);

    const shopW = 6.6;
    const shopD = 5.4;
    const shopH = 3.6;

    // 深紫色主建築牆體
    const purpleWallMat = new THREE.MeshStandardMaterial({
      color: 0x4b167a,
      roughness: 0.55
    });
    const shopBody = new THREE.Mesh(
      new THREE.BoxGeometry(shopW, shopH, shopD),
      purpleWallMat
    );
    shopBody.position.y = shopH / 2;
    shopBody.castShadow = true;
    shopBody.receiveShadow = true;
    arcadeGroup.add(shopBody);

    // 屋頂（深紫偏暗屋頂底座 + 霓虹邊框條）
    const shopRoofMat = new THREE.MeshStandardMaterial({
      color: 0x2a0845,
      roughness: 0.6
    });
    const shopRoof = new THREE.Mesh(
      new THREE.BoxGeometry(shopW + 0.5, 0.45, shopD + 0.5),
      shopRoofMat
    );
    shopRoof.position.y = shopH + 0.22;
    shopRoof.castShadow = true;
    arcadeGroup.add(shopRoof);

    // 用 CanvasTexture 繪製屋頂招牌「GAME 電玩店」（霓虹粉紅字）
    function createArcadeSignTexture() {
      const c = document.createElement('canvas');
      c.width = 1024;
      c.height = 256;
      const ctx = c.getContext('2d');

      // 深色招牌底板與霓虹粉紅邊框
      ctx.fillStyle = '#160526';
      ctx.fillRect(0, 0, c.width, c.height);

      ctx.strokeStyle = '#ff2a9d';
      ctx.lineWidth = 12;
      ctx.strokeRect(12, 12, c.width - 24, c.height - 24);

      // 霓虹粉紅發光文字「GAME 電玩店」
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = '#ff4ec9';
      ctx.shadowBlur = 28;
      ctx.fillStyle = '#ff77d4';
      ctx.font = 'bold 84px "Microsoft JhengHei", "Noto Sans TC", sans-serif';
      ctx.fillText('GAME 電玩店', c.width / 2, c.height / 2 + 4);

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    const signMat = new THREE.MeshStandardMaterial({
      map: createArcadeSignTexture(),
      emissive: new THREE.Color(0xff2a9d),
      emissiveMap: createArcadeSignTexture(),
      emissiveIntensity: 0.65,
      roughness: 0.3
    });

    const signMesh = new THREE.Mesh(
      new THREE.BoxGeometry(5.8, 1.35, 0.28),
      signMat
    );
    // 架在屋頂上方並略往前突出，讓站在小鎮上就能清楚看到招牌
    signMesh.position.set(0, shopH + 1.05, shopD / 2 - 0.3);
    signMesh.castShadow = true;
    arcadeGroup.add(signMesh);

    // 招牌支架
    const postGeo = new THREE.CylinderGeometry(0.08, 0.08, 0.7, 10);
    const postMat = new THREE.MeshStandardMaterial({ color: 0x888888 });
    [-2.0, 2.0].forEach((px) => {
      const post = new THREE.Mesh(postGeo, postMat);
      post.position.set(px, shopH + 0.35, shopD / 2 - 0.3);
      arcadeGroup.add(post);
    });

    // 電玩店門框與「可繞著門邊轉開」的門樞紐（pivot）
    const doorW = 1.5;
    const doorH = 2.4;
    const doorZLocal = shopD / 2 + 0.06;

    // 門的旋轉軸心放在門的左邊緣 (-doorW / 2)
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorW / 2, 0, doorZLocal);
    arcadeGroup.add(doorPivot);

    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(doorW, doorH, 0.14),
      new THREE.MeshStandardMaterial({
        color: 0xff66b3,
        roughness: 0.4,
        metalness: 0.15
      })
    );
    // 門板相對於門邊軸心向右延伸 doorW，底部貼齊地面 y = 0
    doorMesh.position.set(doorW / 2, doorH / 2, 0);
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);

    // 門把手上在門板右側
    const handleMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.09, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffe066, metalness: 0.6, roughness: 0.25 })
    );
    handleMesh.position.set(doorW - 0.22, doorH * 0.48, 0.11);
    doorPivot.add(handleMesh);

    // 電玩店碰撞箱（留出門口前方一小塊空間方便靠近開門）
    colliders.push({
      minX: arcadePos.x - shopW / 2 - 0.2,
      maxX: arcadePos.x + shopW / 2 + 0.2,
      minZ: arcadePos.z - shopD / 2 - 0.2,
      maxZ: arcadePos.z + shopD / 2 - 0.25
    });

    // 電玩店門口世界座標（距離此點 2 公尺內顯示「按 E 開門」）
    const doorWorldPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + shopD / 2 + 0.45
    );

    // ==========================================
    // 4. 多棟顏色不同的房子（方塊＋四角錐屋頂、多邊形方塊與圓形屋頂）
    // ==========================================
    function createHouse({ x, z, w, d, h, wallColor, roofColor, roofType = 'pyramid' }) {
      const g = new THREE.Group();
      g.position.set(x, 0, z);

      const wallMat = new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 });
      const roofMat = new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.6 });

      if (roofType === 'poly-round') {
        // 多邊形方塊牆體（6邊形柱體）＋ 圓形屋頂（半球體）
        const radius = Math.max(w, d) * 0.56;
        const polyBody = new THREE.Mesh(
          new THREE.CylinderGeometry(radius, radius * 1.04, h, 6),
          wallMat
        );
        polyBody.position.y = h / 2;
        polyBody.rotation.y = Math.PI / 6;
        polyBody.castShadow = true;
        polyBody.receiveShadow = true;
        g.add(polyBody);

        const roundRoof = new THREE.Mesh(
          new THREE.SphereGeometry(radius * 1.12, 20, 14, 0, Math.PI * 2, 0, Math.PI / 2),
          roofMat
        );
        roundRoof.position.y = h;
        roundRoof.castShadow = true;
        g.add(roundRoof);
      } else {
        // 方塊身體 ＋ 四角錐屋頂（ConeGeometry 4 邊形）
        const body = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), wallMat);
        body.position.y = h / 2;
        body.castShadow = true;
        body.receiveShadow = true;
        g.add(body);

        const roofRadius = Math.hypot(w, d) * 0.54;
        const roofH = Math.max(1.5, h * 0.58);
        const coneRoof = new THREE.Mesh(
          new THREE.ConeGeometry(roofRadius, roofH, 4),
          roofMat
        );
        coneRoof.position.y = h + roofH / 2;
        coneRoof.rotation.y = Math.PI / 4; // 讓四角錐對齊方塊邊緣
        coneRoof.castShadow = true;
        g.add(coneRoof);
      }

      // 裝飾用小門
      const miniDoor = new THREE.Mesh(
        new THREE.BoxGeometry(0.9, 1.6, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x6d4c41 })
      );
      miniDoor.position.set(0, 0.8, d * 0.45);
      g.add(miniDoor);

      scene.add(g);

      colliders.push({
        minX: x - w / 2 - 0.25,
        maxX: x + w / 2 + 0.25,
        minZ: z - d / 2 - 0.25,
        maxZ: z + d / 2 + 0.25
      });
    }

    // 放置 4 棟風格與顏色不同的房子（加上電玩店共 5 棟）
    createHouse({
      x: 9.5, z: -9.5, w: 4.6, d: 4.4, h: 2.8,
      wallColor: 0xf4a261, roofColor: 0xc1121f, roofType: 'pyramid'
    });
    createHouse({
      x: -9.5, z: 9.5, w: 4.8, d: 4.4, h: 2.7,
      wallColor: 0x90be6d, roofColor: 0x277da1, roofType: 'pyramid'
    });
    createHouse({
      x: 9.5, z: 9.5, w: 4.5, d: 4.5, h: 2.6,
      wallColor: 0xf9c74f, roofColor: 0xe76f51, roofType: 'poly-round'
    });
    createHouse({
      x: 14.5, z: 4.5, w: 3.8, d: 3.8, h: 2.4,
      wallColor: 0xa8dadc, roofColor: 0x457b9d, roofType: 'poly-round'
    });

    // ==========================================
    // 5. 多棵不同顏色的樹
    // ==========================================
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x7f5539, roughness: 0.9 });
    const treeConfigs = [
      { x: -4.2, z: -4.2, color: 0x2d6a4f, scale: 1.0 },
      { x: 4.2, z: -4.5, color: 0x40916c, scale: 1.15 },
      { x: -4.5, z: 4.2, color: 0x52b788, scale: 0.95 },
      { x: 4.5, z: 4.5, color: 0x74c69d, scale: 1.1 },
      { x: -15.5, z: -4.2, color: 0x38b000, scale: 1.05 },
      { x: -15.0, z: 5.0, color: 0x80b918, scale: 0.9 },
      { x: 15.2, z: -5.2, color: 0x2b9348, scale: 1.2 },
      { x: -5.5, z: -15.5, color: 0x55a630, scale: 1.0 },
      { x: 5.5, z: -15.0, color: 0xaacc00, scale: 0.95 },
      { x: -5.2, z: 15.2, color: 0x1b4332, scale: 1.15 }
    ];

    treeConfigs.forEach((t) => {
      const tree = new THREE.Group();
      tree.position.set(t.x, 0, t.z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.18 * t.scale, 0.25 * t.scale, 1.3 * t.scale, 8),
        trunkMat
      );
      trunk.position.y = 0.65 * t.scale;
      trunk.castShadow = true;
      tree.add(trunk);

      const crownMat = new THREE.MeshStandardMaterial({ color: t.color, roughness: 0.75 });
      const crown = new THREE.Mesh(
        new THREE.ConeGeometry(1.15 * t.scale, 2.3 * t.scale, 8),
        crownMat
      );
      crown.position.y = 2.2 * t.scale;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
    });

    // ==========================================
    // 6. 主角（方塊身體、球形頭、圓柱手腳、紅帽）與一隻小狗
    // ==========================================
    const heroGroup = new THREE.Group();
    heroGroup.position.set(0, 0, 6.5); // 初始站在十字道路南側附近
    scene.add(heroGroup);

    // 方塊身體
    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.95, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3a86ff, roughness: 0.5 })
    );
    bodyMesh.position.y = 1.22;
    bodyMesh.castShadow = true;
    heroGroup.add(bodyMesh);

    // 球形頭
    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdbac, roughness: 0.5 })
    );
    headMesh.position.y = 2.1;
    headMesh.castShadow = true;
    heroGroup.add(headMesh);

    // 紅色帽子（圓錐帽頂 + 圓柱帽簷）
    const redHatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.45 });
    const hatCone = new THREE.Mesh(new THREE.ConeGeometry(0.46, 0.48, 16), redHatMat);
    hatCone.position.y = 2.62;
    hatCone.castShadow = true;
    heroGroup.add(hatCone);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.54, 0.54, 0.06, 16), redHatMat);
    hatBrim.position.y = 2.38;
    heroGroup.add(hatBrim);

    // 圓柱手臂（掛在肩關節 pivot 方便擺動與舉手）
    const armGeo = new THREE.CylinderGeometry(0.11, 0.11, 0.72, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0xffbe0b, roughness: 0.5 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.62, 0);
    const leftArmMesh = new THREE.Mesh(armGeo, armMat);
    leftArmMesh.position.y = -0.32;
    leftArmMesh.castShadow = true;
    leftArmPivot.add(leftArmMesh);
    heroGroup.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.62, 0);
    const rightArmMesh = new THREE.Mesh(armGeo, armMat);
    rightArmMesh.position.y = -0.32;
    rightArmMesh.castShadow = true;
    rightArmPivot.add(rightArmMesh);
    heroGroup.add(rightArmPivot);

    // 圓柱腿部（掛在髖關節 pivot 方便走路擺動）
    const legGeo = new THREE.CylinderGeometry(0.13, 0.13, 0.75, 10);
    const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.6 });

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.75, 0);
    const leftLegMesh = new THREE.Mesh(legGeo, legMat);
    leftLegMesh.position.y = -0.375;
    leftLegMesh.castShadow = true;
    leftLegPivot.add(leftLegMesh);
    heroGroup.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.75, 0);
    const rightLegMesh = new THREE.Mesh(legGeo, legMat);
    rightLegMesh.position.y = -0.375;
    rightLegMesh.castShadow = true;
    rightLegPivot.add(rightLegMesh);
    heroGroup.add(rightLegPivot);

    // 陪伴主角的一隻小狗
    const dogGroup = new THREE.Group();
    dogGroup.position.set(1.2, 0, 7.2);
    scene.add(dogGroup);

    const dogFurMat = new THREE.MeshStandardMaterial({ color: 0xc68b59, roughness: 0.75 });
    const dogDarkMat = new THREE.MeshStandardMaterial({ color: 0x3d2314, roughness: 0.8 });

    const dogBody = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.42, 0.85), dogFurMat);
    dogBody.position.y = 0.45;
    dogBody.castShadow = true;
    dogGroup.add(dogBody);

    const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.4, 0.42), dogFurMat);
    dogHead.position.set(0, 0.78, 0.42);
    dogHead.castShadow = true;
    dogGroup.add(dogHead);

    // 小狗垂耳
    [-0.22, 0.22].forEach((ex) => {
      const ear = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.25, 0.18), dogDarkMat);
      ear.position.set(ex, 0.78, 0.42);
      dogGroup.add(ear);
    });

    // 小狗尾巴
    const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.07, 0.35, 8), dogDarkMat);
    dogTail.position.set(0, 0.68, -0.48);
    dogTail.rotation.x = -0.6;
    dogGroup.add(dogTail);

    // 小狗四條腿
    const dogLegs = [];
    [
      [-0.15, 0.28],
      [0.15, 0.28],
      [-0.15, -0.28],
      [0.15, -0.28]
    ].forEach(([lx, lz]) => {
      const l = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 0.28, 8), dogFurMat);
      l.position.set(lx, 0.14, lz);
      l.castShadow = true;
      dogGroup.add(l);
      dogLegs.push(l);
    });

    // ==========================================
    // 7. 操控輸入（鍵盤、滑鼠點擊地面、手機觸控按鈕）
    // ==========================================
    const keys = {
      up: false,
      down: false,
      left: false,
      right: false
    };

    let clickTarget = null; // 滑鼠點擊地面後的目标點 { x, z }
    const raycaster = new THREE.Raycaster();
    const pointerNDC = new THREE.Vector2();

    // 狀態機：'explore' 自由探索 | 'entering' 開門並走進店裡 | 'playing' 在 p5.js 遊戲中 | 'exiting' 破關跑出店外並慶祝
    let state = 'explore';
    let doorOpenProgress = 0; // 0 = 關門, 1 = 轉開約 95 度
    let walkPhase = 0;
    let celebrateTimer = 0;
    let lastScore = 0;

    // 判斷是否為手機 / 觸控 / 窄螢幕（例如 F12 切手機模式）
    function syncMobileMode() {
      const isMobile =
        window.innerWidth <= 820 ||
        window.matchMedia('(pointer: coarse)').matches ||
        navigator.maxTouchPoints > 0;
      document.body.classList.toggle('is-mobile', isMobile);
    }
    syncMobileMode();

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      syncMobileMode();
    });

    // 鍵盤按下
    window.addEventListener('keydown', (e) => {
      if (state === 'playing') return;
      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space'].includes(e.code)) {
        e.preventDefault();
      }
      if (e.code === 'ArrowUp' || e.code === 'KeyW') { keys.up = true; clickTarget = null; }
      if (e.code === 'ArrowDown' || e.code === 'KeyS') { keys.down = true; clickTarget = null; }
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') { keys.left = true; clickTarget = null; }
      if (e.code === 'ArrowRight' || e.code === 'KeyD') { keys.right = true; clickTarget = null; }
      if (e.code === 'KeyE') {
        tryOpenArcadeDoor();
      }
    });

    // 鍵盤放開
    window.addEventListener('keyup', (e) => {
      if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.up = false;
      if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = false;
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
    });

    // 滑鼠或觸控點擊地面：計算射線交點讓主角走過去
    canvas.addEventListener('pointerdown', (e) => {
      if (state !== 'explore') return;
      if (e.button !== undefined && e.button !== 0 && e.pointerType === 'mouse') return;

      const rect = canvas.getBoundingClientRect();
      pointerNDC.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
      pointerNDC.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;

      raycaster.setFromCamera(pointerNDC, camera);
      const hits = raycaster.intersectObject(groundMesh);
      if (hits.length > 0) {
        const pt = hits[0].point;
        clickTarget = {
          x: THREE.MathUtils.clamp(pt.x, -WALK_LIMIT, WALK_LIMIT),
          z: THREE.MathUtils.clamp(pt.z, -WALK_LIMIT, WALK_LIMIT)
        };
      }
    });

    // 手機方向按鈕事件綁定
    document.querySelectorAll('.dpad-btn[data-dir]').forEach((btn) => {
      const dir = btn.dataset.dir;
      const press = (ev) => {
        ev.preventDefault();
        if (state !== 'explore') return;
        keys[dir] = true;
        clickTarget = null;
        btn.classList.add('pressed');
      };
      const release = (ev) => {
        ev.preventDefault();
        keys[dir] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', press);
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointerleave', release);
      btn.addEventListener('pointercancel', release);
    });

    // 手機圓形「E」按鈕開門
    mobileEBtn.addEventListener('pointerdown', (ev) => {
      ev.preventDefault();
      if (state === 'explore') {
        tryOpenArcadeDoor();
      }
    });

    // ==========================================
    // 8. 碰撞偵測與開門 / 進店 / 破關回小鎮流程
    // ==========================================
    const HERO_RADIUS = 0.45;

    function canOccupy(x, z) {
      if (Math.abs(x) > WALK_LIMIT || Math.abs(z) > WALK_LIMIT) return false;
      for (const box of colliders) {
        const closestX = THREE.MathUtils.clamp(x, box.minX, box.maxX);
        const closestZ = THREE.MathUtils.clamp(z, box.minZ, box.maxZ);
        const dx = x - closestX;
        const dz = z - closestZ;
        if (dx * dx + dz * dz < HERO_RADIUS * HERO_RADIUS) {
          return false;
        }
      }
      return true;
    }

    function moveHeroWithCollision(dx, dz) {
      let moved = false;
      const nextX = heroGroup.position.x + dx;
      if (canOccupy(nextX, heroGroup.position.z)) {
        heroGroup.position.x = nextX;
        moved = true;
      }
      const nextZ = heroGroup.position.z + dz;
      if (canOccupy(heroGroup.position.x, nextZ)) {
        heroGroup.position.z = nextZ;
        moved = true;
      }
      return moved;
    }

    function distanceToDoor() {
      return Math.hypot(
        heroGroup.position.x - doorWorldPos.x,
        heroGroup.position.z - doorWorldPos.z
      );
    }

    function tryOpenArcadeDoor() {
      if (state !== 'explore') return;
      if (distanceToDoor() <= 2.2) {
        state = 'entering';
        clickTarget = null;
        promptBox.textContent = '開門中，正在走進電玩店...';
      }
    }

    // 啟動 p5.js 闖關遊戲 iframe 並取得鍵盤焦點
    function openGameIframe() {
      state = 'playing';
      gameFrame.src = 'game/index.html';
      gameFrame.classList.add('active');
      gameFrame.onload = () => {
        try {
          gameFrame.contentWindow.focus();
        } catch (_) {}
      };
      setTimeout(() => {
        try {
          gameFrame.contentWindow.focus();
        } catch (_) {}
      }, 150);
    }

    // 接收 p5.js 遊戲走到出口後送出的 postMessage
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      lastScore = typeof data.score === 'number' ? data.score : 0;

      // 關閉遊戲 iframe
      gameFrame.classList.remove('active');
      gameFrame.src = '';

      // 主角放在電玩店門口，門打開，畫面淡出黑幕並讓主角往外跑
      heroGroup.position.set(doorWorldPos.x, 0, doorWorldPos.z - 0.3);
      heroGroup.rotation.y = 0; // 面向 +Z 往外走
      doorOpenProgress = 1;
      doorPivot.rotation.y = -Math.PI * 0.55;

      state = 'exiting';
      celebrateTimer = 0;
      fadeOverlay.classList.remove('active');

      // 顯示畫面上方中央過關橫幅
      clearBanner.textContent = `闖關完成！得分 ${lastScore} / 3`;
      clearBanner.classList.add('show');
    });

    // ==========================================
    // 9. 動畫更新與主迴圈
    // ==========================================
    const clock = new THREE.Clock();

    function updateHeroLimbs(isWalking, dt, isCelebrating) {
      if (isCelebrating) {
        // 舉起雙手歡呼
        leftArmPivot.rotation.z = THREE.MathUtils.lerp(leftArmPivot.rotation.z, 2.75, dt * 12);
        rightArmPivot.rotation.z = THREE.MathUtils.lerp(rightArmPivot.rotation.z, -2.75, dt * 12);
        leftLegPivot.rotation.x = 0;
        rightLegPivot.rotation.x = 0;
        return;
      }

      // 雙手放下恢復自然角度
      leftArmPivot.rotation.z = THREE.MathUtils.lerp(leftArmPivot.rotation.z, 0, dt * 10);
      rightArmPivot.rotation.z = THREE.MathUtils.lerp(rightArmPivot.rotation.z, 0, dt * 10);

      if (isWalking) {
        walkPhase += dt * 11;
        const swing = Math.sin(walkPhase) * 0.72;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else {
        walkPhase = 0;
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 12);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 12);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 12);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 12);
      }
    }

    function updateDog(dt, heroWalking) {
      // 小狗跟隨在主角左後方
      const desiredOffset = new THREE.Vector3(-1.15, 0, -1.1).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        heroGroup.rotation.y
      );
      const targetX = THREE.MathUtils.clamp(
        heroGroup.position.x + desiredOffset.x,
        -WALK_LIMIT,
        WALK_LIMIT
      );
      const targetZ = THREE.MathUtils.clamp(
        heroGroup.position.z + desiredOffset.z,
        -WALK_LIMIT,
        WALK_LIMIT
      );

      const dx = targetX - dogGroup.position.x;
      const dz = targetZ - dogGroup.position.z;
      const dist = Math.hypot(dx, dz);

      if (dist > 0.25) {
        const step = Math.min(dist, 5.2 * dt);
        dogGroup.position.x += (dx / dist) * step;
        dogGroup.position.z += (dz / dist) * step;
        dogGroup.rotation.y = Math.atan2(dx, dz);
      }

      // 尾巴搖擺與小狗步伐
      dogTail.rotation.z = Math.sin(clock.elapsedTime * 14) * 0.45;
      const legSwing = heroWalking || dist > 0.25 ? Math.sin(clock.elapsedTime * 16) * 0.45 : 0;
      dogLegs.forEach((leg, idx) => {
        leg.rotation.x = idx % 2 === 0 ? legSwing : -legSwing;
      });
    }

    function updateCamera(dt) {
      // 相機在主角後上方跟隨
      const backDist = 6.2;
      const heightOffset = 4.3;
      const desiredCamPos = new THREE.Vector3(
        heroGroup.position.x - Math.sin(heroGroup.rotation.y) * backDist,
        heroGroup.position.y + heightOffset,
        heroGroup.position.z - Math.cos(heroGroup.rotation.y) * backDist
      );
      camera.position.lerp(desiredCamPos, 1 - Math.exp(-7 * dt));

      const lookTarget = new THREE.Vector3(
        heroGroup.position.x,
        heroGroup.position.y + 1.35,
        heroGroup.position.z
      );
      camera.lookAt(lookTarget);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      let isWalking = false;
      let isCelebrating = false;

      if (state === 'explore') {
        // 門緩慢關上
        doorOpenProgress = Math.max(0, doorOpenProgress - dt * 2.2);
        doorPivot.rotation.y = -Math.PI * 0.55 * doorOpenProgress;

        let moveX = 0;
        let moveZ = 0;

        if (keys.up) moveZ -= 1;
        if (keys.down) moveZ += 1;
        if (keys.left) moveX -= 1;
        if (keys.right) moveX += 1;

        if (moveX !== 0 || moveZ !== 0) {
          const len = Math.hypot(moveX, moveZ);
          moveX /= len;
          moveZ /= len;
          const speed = 5.4;
          isWalking = moveHeroWithCollision(moveX * speed * dt, moveZ * speed * dt);
          heroGroup.rotation.y = Math.atan2(moveX, moveZ);
        } else if (clickTarget) {
          const dx = clickTarget.x - heroGroup.position.x;
          const dz = clickTarget.z - heroGroup.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.18) {
            const speed = 5.4;
            const step = Math.min(dist, speed * dt);
            const vx = (dx / dist) * step;
            const vz = (dz / dist) * step;
            const prevX = heroGroup.position.x;
            const prevZ = heroGroup.position.z;
            moveHeroWithCollision(vx, vz);
            const movedDist = Math.hypot(
              heroGroup.position.x - prevX,
              heroGroup.position.z - prevZ
            );
            isWalking = movedDist > 0.002;
            heroGroup.rotation.y = Math.atan2(dx, dz);
            // 若被房子擋住無法前進，取消點擊目標
            if (!isWalking) clickTarget = null;
          } else {
            clickTarget = null;
          }
        }

        // 靠近電玩店門口 2 公尺內顯示「按 E 開門」
        if (distanceToDoor() <= 2.0) {
          promptBox.textContent = '按 E 開門';
        } else {
          promptBox.textContent = '方向鍵 / WASD 或點擊地面走路；靠近電玩店按 E 開門';
        }
      } else if (state === 'entering') {
        // 1. 門繞著門邊轉開
        doorOpenProgress = Math.min(1, doorOpenProgress + dt * 2.4);
        doorPivot.rotation.y = -Math.PI * 0.55 * doorOpenProgress;

        // 2. 門轉開一半後，主角自動走進門裡並淡出黑幕
        if (doorOpenProgress >= 0.45) {
          const targetInX = doorWorldPos.x;
          const targetInZ = doorWorldPos.z - 1.35;
          const dx = targetInX - heroGroup.position.x;
          const dz = targetInZ - heroGroup.position.z;
          const dist = Math.hypot(dx, dz);

          if (dist > 0.1) {
            const step = Math.min(dist, 3.6 * dt);
            heroGroup.position.x += (dx / dist) * step;
            heroGroup.position.z += (dz / dist) * step;
            heroGroup.rotation.y = Math.atan2(dx, dz);
            isWalking = true;
          }

          fadeOverlay.classList.add('active');

          if (doorOpenProgress >= 1 && dist <= 0.18) {
            setTimeout(() => {
              if (state === 'entering') {
                openGameIframe();
              }
            }, 350);
          }
        }
      } else if (state === 'exiting') {
        celebrateTimer += dt;
        // 破關回到小鎮：主角從門裡往外跑、跳一下並舉起雙手
        if (celebrateTimer < 0.85) {
          heroGroup.position.z += 3.8 * dt;
          heroGroup.rotation.y = 0;
          isWalking = true;
          // 跳一下的垂直拋物線高度
          const jumpT = Math.min(1, celebrateTimer / 0.65);
          heroGroup.position.y = Math.sin(jumpT * Math.PI) * 1.15;
          isCelebrating = celebrateTimer > 0.25;
        } else {
          heroGroup.position.y = 0;
          isCelebrating = celebrateTimer < 2.2;
        }

        // 約 2.6 秒後關上門、收起橫幅並恢復自由走動
        if (celebrateTimer >= 2.6) {
          clearBanner.classList.remove('show');
          state = 'explore';
        }
      }

      updateHeroLimbs(isWalking, dt, isCelebrating);
      updateDog(dt, isWalking);
      updateCamera(dt);

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:20）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
