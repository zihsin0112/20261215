---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/15 09:57:58

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，繼續行走在城鎮中。
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、多條道路、多棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方。滑鼠按下某個地方，主角就要走到該點。
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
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
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>
  <style>
    /* 1. 讓整個網頁滿版無捲軸，並禁止手機長按選取文字或雙擊放大 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      touch-action: none;
    }

    /* 3D 畫布佔滿全螢幕 */
    #scene-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
    }

    /* 2. 互動提示文字（電腦版預設放在畫面下方中央） */
    #prompt-box {
      position: fixed;
      left: 50%;
      bottom: 36px;
      transform: translateX(-50%);
      background: rgba(15, 15, 30, 0.85);
      color: #ffea79;
      border: 2px solid #ff66cc;
      padding: 12px 26px;
      border-radius: 30px;
      font-size: 20px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.45);
      display: none;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 3. 闖關完成橫幅（放在畫面上方中央） */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #2b1055, #7597de);
      color: #ffffff;
      border: 3px solid #ffd700;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 24px;
      font-weight: bold;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 25;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 4. 進店轉場黑幕（淡入淡出） */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.5s ease;
      z-index: 30;
    }

    /* 5. 全螢幕 p5.js 遊戲視窗（iframe 蓋在 3D 畫面上） */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 40;
      background: #222222;
    }

    /* 6. 手機虛擬方向鍵（左下角）與開門 E 按鈕（右下角） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 22;
    }

    /* 方向鍵十字配置 */
    .dpad {
      position: fixed;
      left: 20px;
      bottom: 20px;
      width: 156px;
      height: 156px;
      pointer-events: auto;
    }
    .dpad button {
      position: absolute;
      width: 50px;
      height: 50px;
      border-radius: 12px;
      border: 2px solid rgba(255, 255, 255, 0.8);
      background: rgba(25, 25, 45, 0.65);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      cursor: pointer;
    }
    .dpad button:active, .dpad button.active {
      background: rgba(255, 102, 204, 0.85);
    }
    #btn-up    { left: 53px; top: 0; }
    #btn-down  { left: 53px; bottom: 0; }
    #btn-left  { left: 0;    top: 53px; }
    #btn-right { right: 0;   top: 53px; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: fixed;
      right: 28px;
      bottom: 42px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      border: 3px solid #ff66cc;
      background: rgba(45, 15, 75, 0.82);
      color: #ffea79;
      font-size: 28px;
      font-weight: bold;
      pointer-events: auto;
      cursor: pointer;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
    }
    #btn-action:active {
      transform: scale(0.93);
      background: #ff66cc;
      color: #ffffff;
    }

    /* 手機版或小螢幕（包含 F12 切換手機模式）的版面調整 */
    @media (max-width: 820px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 需求規格：手機時提示文字改放畫面上方，避免被下方虛擬按鈕擋住 */
      #prompt-box {
        top: 22px;
        bottom: auto;
        font-size: 17px;
        padding: 10px 20px;
      }
      #clear-banner {
        top: 72px;
        font-size: 19px;
        padding: 10px 20px;
      }
    }
  </style>

  <!-- 設定 importmap，讓程式可以直接從本機 lib/three.module.js 載入 three -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="scene-container"></div>

  <!-- 靠近電玩店門口的提示框 -->
  <div id="prompt-box">按 E 開門</div>

  <!-- 闖關完成分數橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 進店轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 電動玩具遊戲 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <!-- 手機觸控按鈕區 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="前進">↑</button>
      <button id="btn-down" aria-label="後退">↓</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-right" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================================
    // 一、取得網頁介面元素與基本狀態變數
    // =========================================================================
    const container = document.getElementById('scene-container');
    const promptBox = document.getElementById('prompt-box');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 遊戲流程狀態：
    // 'explore'（自由探索）、'entering'（開門走進店裡）、'playing'（玩 p5.js 遊戲）、'exiting'（過關跑出來歡呼）
    let gameState = 'explore';
    let stateTimer = 0; // 用來計算過場動畫經過的時間（秒）
    let clearBannerTimeout = null;

    // 儲存所有房子的碰撞箱（用來防止主角穿牆）
    const houseColliders = [];

    // =========================================================================
    // 二、建立 Three.js 場景、相機、渲染器與燈光
    // =========================================================================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 晴朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 28, 72);  // 遠處柔和霧氣，增加立體感

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 150);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true; // 開啟陰影效果
    container.appendChild(renderer.domElement);

    // 環境光：讓陰影處不會全黑
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    // 太陽光（平行光）：產生立體明暗與地面投影
    const dirLight = new THREE.DirectionalLight(0xfff5e4, 0.95);
    dirLight.position.set(18, 30, 20);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 1;
    dirLight.shadow.camera.far = 80;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================================
    // 三、建立 40×40 草地與十字道路
    // =========================================================================
    const TOWN_HALF = 19.2; // 主角可活動的邊界（40×40 草地扣掉身體半徑，避免走出小鎮）

    // 40×40 綠色草地
    const groundGeo = new THREE.PlaneGeometry(40, 40);
    const groundMat = new THREE.MeshStandardMaterial({ color: 0x5da149, roughness: 0.9 });
    const ground = new THREE.Mesh(groundGeo, groundMat);
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 柏油道路材質與白色虛線材質
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x3b3f46, roughness: 0.85 });
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xf5f5f5 });

    // 東西向道路（寬 40、深 4.4）
    const roadX = new THREE.Mesh(new THREE.PlaneGeometry(40, 4.4), roadMat);
    roadX.rotation.x = -Math.PI / 2;
    roadX.position.y = 0.01;
    roadX.receiveShadow = true;
    scene.add(roadX);

    // 南北向道路（寬 4.4、深 40）
    const roadZ = new THREE.Mesh(new THREE.PlaneGeometry(4.4, 40), roadMat);
    roadZ.rotation.x = -Math.PI / 2;
    roadZ.position.y = 0.012;
    roadZ.receiveShadow = true;
    scene.add(roadZ);

    // 畫出道路中央的白色虛線標線
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2.5) continue; // 十字路口中央留空
      const dashH = new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.16), lineMat);
      dashH.rotation.x = -Math.PI / 2;
      dashH.position.set(i, 0.02, 0);
      scene.add(dashH);

      const dashV = new THREE.Mesh(new THREE.PlaneGeometry(0.16, 1.4), lineMat);
      dashV.rotation.x = -Math.PI / 2;
      dashV.position.set(0, 0.02, i);
      scene.add(dashV);
    }

    // =========================================================================
    // 四、建立一般民宅函式（方塊屋身 + 四角錐屋頂 + 門窗 + 碰撞箱）
    // =========================================================================
    function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotY = 0 }) {
      const houseGroup = new THREE.Group();
      houseGroup.position.set(x, 0, z);
      houseGroup.rotation.y = rotY;

      // 1. 方塊屋身
      const wallGeo = new THREE.BoxGeometry(width, height, depth);
      const wallMat = new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 });
      const wall = new THREE.Mesh(wallGeo, wallMat);
      wall.position.y = height / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      houseGroup.add(wall);

      // 2. 四角錐屋頂（ConeGeometry 設定 4 邊就是四角錐，旋轉 45 度對齊方塊四邊）
      const roofRadius = Math.max(width, depth) * 0.74;
      const roofHeight = height * 0.65;
      const roofGeo = new THREE.ConeGeometry(roofRadius, roofHeight, 4);
      const roofMat = new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.6 });
      const roof = new THREE.Mesh(roofGeo, roofMat);
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      houseGroup.add(roof);

      // 3. 大門裝飾（在房子的 +Z 正面）
      const doorGeo = new THREE.BoxGeometry(1.1, 2.0, 0.12);
      const doorMat = new THREE.MeshStandardMaterial({ color: 0x5c3a21 });
      const door = new THREE.Mesh(doorGeo, doorMat);
      door.position.set(0, 1.0, depth / 2 + 0.04);
      houseGroup.add(door);

      // 4. 兩扇小窗戶
      const winGeo = new THREE.BoxGeometry(0.9, 0.9, 0.12);
      const winMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, emissive: 0x332200 });
      const winL = new THREE.Mesh(winGeo, winMat);
      winL.position.set(-width * 0.28, height * 0.58, depth / 2 + 0.04);
      const winR = new THREE.Mesh(winGeo, winMat);
      winR.position.set(width * 0.28, height * 0.58, depth / 2 + 0.04);
      houseGroup.add(winL, winR);

      scene.add(houseGroup);

      // 依照旋轉角度計算世界座標的包圍盒，加入碰撞清單
      const swap = Math.abs(Math.sin(rotY)) > 0.5;
      const halfW = (swap ? depth : width) / 2;
      const halfD = (swap ? width : depth) / 2;
      houseColliders.push({
        minX: x - halfW,
        maxX: x + halfW,
        minZ: z - halfD,
        maxZ: z + halfD
      });
    }

    // 擺放 3 棟不同顏色的一般房子（分散在道路兩旁）
    createHouse({ x: -10, z: -9,  width: 5.2, height: 3.6, depth: 4.8, wallColor: 0xf4a261, roofColor: 0xe76f51, rotY: 0 });
    createHouse({ x: -10, z: 9.5, width: 5.0, height: 3.4, depth: 5.0, wallColor: 0x8ecae6, roofColor: 0x219ebc, rotY: Math.PI });
    createHouse({ x: 10.5, z: 9.5, width: 5.6, height: 3.8, depth: 4.8, wallColor: 0xffe66d, roofColor: 0xd62828, rotY: Math.PI });

    // =========================================================================
    // 五、建立主角「電玩店」（深紫色大房子 + 霓虹招牌 + 可旋轉開關的門）
    // =========================================================================
    const ARCADE_POS = { x: 9.5, z: -9.5 }; // 電玩店中心位置（面向南方 +Z 的馬路）
    const ARCADE_SIZE = { w: 7.4, h: 4.8, d: 6.2 };

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_POS.x, 0, ARCADE_POS.z);
    scene.add(arcadeGroup);

    // 1. 深紫色大屋身
    const arcadeWallGeo = new THREE.BoxGeometry(ARCADE_SIZE.w, ARCADE_SIZE.h, ARCADE_SIZE.d);
    const arcadeWallMat = new THREE.MeshStandardMaterial({ color: 0x3b185f, roughness: 0.55 });
    const arcadeWall = new THREE.Mesh(arcadeWallGeo, arcadeWallMat);
    arcadeWall.position.y = ARCADE_SIZE.h / 2;
    arcadeWall.castShadow = true;
    arcadeWall.receiveShadow = true;
    arcadeGroup.add(arcadeWall);

    // 2. 四角錐屋頂（深紫羅蘭色）
    const arcadeRoofGeo = new THREE.ConeGeometry(5.5, 2.6, 4);
    const arcadeRoofMat = new THREE.MeshStandardMaterial({ color: 0x240046, roughness: 0.5 });
    const arcadeRoof = new THREE.Mesh(arcadeRoofGeo, arcadeRoofMat);
    arcadeRoof.position.y = ARCADE_SIZE.h + 1.3;
    arcadeRoof.rotation.y = Math.PI / 4;
    arcadeRoof.castShadow = true;
    arcadeGroup.add(arcadeRoof);

    // 3. 使用 CanvasTexture 製作霓虹招牌「GAME 電玩店」（霓虹粉紅字）
    function createArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');

      // 深色招牌底板
      ctx.fillStyle = '#120428';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // 霓虹外框
      ctx.strokeStyle = '#ff33cc';
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

      // 霓虹粉紅發光文字
      ctx.font = 'bold 56px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = '#ff1493';
      ctx.shadowBlur = 22;
      ctx.fillStyle = '#ff66d9';
      ctx.fillText('GAME 電玩店', canvas.width / 2, canvas.height / 2);

      // 再疊一層亮粉白核心讓字更清晰
      ctx.shadowBlur = 0;
      ctx.fillStyle = '#ffcce6';
      ctx.fillText('GAME 電玩店', canvas.width / 2, canvas.height / 2);

      const texture = new THREE.CanvasTexture(canvas);
      texture.colorSpace = THREE.SRGBColorSpace;
      return texture;
    }

    const signBoardGeo = new THREE.BoxGeometry(5.6, 1.7, 0.35);
    const signMaterials = [
      new THREE.MeshStandardMaterial({ color: 0x1a0636 }), // 右
      new THREE.MeshStandardMaterial({ color: 0x1a0636 }), // 左
      new THREE.MeshStandardMaterial({ color: 0x1a0636 }), // 上
      new THREE.MeshStandardMaterial({ color: 0x1a0636 }), // 下
      new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() }), // 正面招牌
      new THREE.MeshStandardMaterial({ color: 0x1a0636 })  // 背面
    ];
    const signMesh = new THREE.Mesh(signBoardGeo, signMaterials);
    signMesh.position.set(0, ARCADE_SIZE.h + 0.65, ARCADE_SIZE.d / 2 + 0.25);
    arcadeGroup.add(signMesh);

    // 4. 門框、黑色門洞（主角走進去時看起來像進入室內）與「繞著門邊轉開」的門片
    const doorWidth = 1.5;
    const doorHeight = 2.4;
    const frontZ = ARCADE_SIZE.d / 2;

    // 門洞背景（深黑內裡）
    const doorHole = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x05020a })
    );
    doorHole.position.set(0, doorHeight / 2, frontZ + 0.02);
    arcadeGroup.add(doorHole);

    // 門框裝飾
    const frameMat = new THREE.MeshStandardMaterial({ color: 0xff44cc, emissive: 0x550033 });
    const frameTop = new THREE.Mesh(new THREE.BoxGeometry(doorWidth + 0.3, 0.16, 0.2), frameMat);
    frameTop.position.set(0, doorHeight + 0.08, frontZ + 0.06);
    const frameL = new THREE.Mesh(new THREE.BoxGeometry(0.15, doorHeight, 0.2), frameMat);
    frameL.position.set(-doorWidth / 2 - 0.075, doorHeight / 2, frontZ + 0.06);
    const frameR = new THREE.Mesh(new THREE.BoxGeometry(0.15, doorHeight, 0.2), frameMat);
    frameR.position.set(doorWidth / 2 + 0.075, doorHeight / 2, frontZ + 0.06);
    arcadeGroup.add(frameTop, frameL, frameR);

    // 門軸樞紐（放在門的左邊緣，這樣旋轉 pivot.rotation.y 就會繞著門邊真實打開！）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, frontZ + 0.06);
    arcadeGroup.add(doorPivot);

    const doorPanelGeo = new THREE.BoxGeometry(doorWidth, doorHeight, 0.1);
    const doorPanelMat = new THREE.MeshStandardMaterial({ color: 0x00d4ff, roughness: 0.3, metalness: 0.2 });
    const doorPanel = new THREE.Mesh(doorPanelGeo, doorPanelMat);
    // 門片中心向右偏移半個門寬，使左邊緣剛好落在 doorPivot 原點上
    doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
    doorPanel.castShadow = true;
    doorPivot.add(doorPanel);

    // 金色門把手
    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.09, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.7, roughness: 0.2 })
    );
    knob.position.set(doorWidth - 0.22, doorHeight * 0.48, 0.08);
    doorPivot.add(knob);

    // 門前迎賓地墊（讓玩家一眼認出門口位置）
    const matMesh = new THREE.Mesh(
      new THREE.BoxGeometry(2.0, 0.04, 1.3),
      new THREE.MeshStandardMaterial({ color: 0xff33aa })
    );
    matMesh.position.set(0, 0.02, frontZ + 0.8);
    arcadeGroup.add(matMesh);

    // 計算電玩店門口的世界座標（用來判斷主角是否走到門口 2 公尺內）
    const DOOR_WORLD_POS = new THREE.Vector3(ARCADE_POS.x, 0, ARCADE_POS.z + frontZ + 1.0);
    const INSIDE_WORLD_POS = new THREE.Vector3(ARCADE_POS.x, 0, ARCADE_POS.z + frontZ - 0.6);

    // 把電玩店也加入建築物碰撞箱
    houseColliders.push({
      minX: ARCADE_POS.x - ARCADE_SIZE.w / 2,
      maxX: ARCADE_POS.x + ARCADE_SIZE.w / 2,
      minZ: ARCADE_POS.z - ARCADE_SIZE.d / 2,
      maxZ: ARCADE_POS.z + ARCADE_SIZE.d / 2
    });

    // =========================================================================
    // 六、建立 8 棵樹（圓柱樹幹 + 圓錐/球形樹冠）
    // =========================================================================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      // 樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.24, 0.34, 1.8, 10),
        new THREE.MeshStandardMaterial({ color: 0x6f4e37 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      // 下層樹冠
      const leaves1 = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 2.2, 10),
        new THREE.MeshStandardMaterial({ color: 0x2d6a4f })
      );
      leaves1.position.y = 2.5;
      leaves1.castShadow = true;
      tree.add(leaves1);

      // 上層樹冠
      const leaves2 = new THREE.Mesh(
        new THREE.ConeGeometry(1.05, 1.8, 10),
        new THREE.MeshStandardMaterial({ color: 0x40916c })
      );
      leaves2.position.y = 3.7;
      leaves2.castShadow = true;
      tree.add(leaves2);

      scene.add(tree);
    }

    // 在小鎮四周擺放 8 棵樹
    const treeCoords = [
      [-16, -15], [-4.5, -15], [16.5, -15], [16.5, -4.5],
      [-16.5, 4.5], [-16, 15.5], [4.5, 15.5], [16.5, 15.5]
    ];
    treeCoords.forEach(([tx, tz]) => createTree(tx, tz));

    // =========================================================================
    // 七、建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================================
    const hero = new THREE.Group();
    // 主角初始站在小鎮中央路口偏南，面向電玩店方向
    hero.position.set(0, 0, 4);
    hero.rotation.y = Math.PI * 0.85;
    scene.add(hero);

    // 1. 方塊身體（藍色上衣）
    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.9, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x2563eb })
    );
    bodyMesh.position.y = 1.05;
    bodyMesh.castShadow = true;
    hero.add(bodyMesh);

    // 2. 球形頭（膚色）
    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffd1a9 })
    );
    headMesh.position.y = 1.88;
    headMesh.castShadow = true;
    hero.add(headMesh);

    // 眼睛（讓同學看得出主角面向哪邊）
    const eyeGeo = new THREE.SphereGeometry(0.045, 8, 8);
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const eyeL = new THREE.Mesh(eyeGeo, eyeMat);
    eyeL.position.set(-0.12, 1.92, 0.33);
    const eyeR = new THREE.Mesh(eyeGeo, eyeMat);
    eyeR.position.set(0.12, 1.92, 0.33);
    hero.add(eyeL, eyeR);

    // 3. 紅色帽子（帽冠 + 帽簷）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xdc2626 });
    const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.37, 0.24, 16), hatMat);
    hatCrown.position.y = 2.18;
    hatCrown.castShadow = true;
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.48, 0.05, 16), hatMat);
    hatBrim.position.set(0, 2.08, 0.05);
    hero.add(hatCrown, hatBrim);

    // 4. 圓柱左手、右手（使用樞紐 Group 放在肩膀處，擺動才自然）
    const armGeo = new THREE.CylinderGeometry(0.11, 0.11, 0.72, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0x3b82f6 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.42, 0);
    const leftArm = new THREE.Mesh(armGeo, armMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    hero.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.42, 0);
    const rightArm = new THREE.Mesh(armGeo, armMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    hero.add(rightArmPivot);

    // 5. 圓柱左腳、右腳（樞紐放在髖關節處）
    const legGeo = new THREE.CylinderGeometry(0.13, 0.13, 0.65, 10);
    const legMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.62, 0);
    const leftLeg = new THREE.Mesh(legGeo, legMat);
    leftLeg.position.y = -0.31;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    hero.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.62, 0);
    const rightLeg = new THREE.Mesh(legGeo, legMat);
    rightLeg.position.y = -0.31;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    hero.add(rightLegPivot);

    // =========================================================================
    // 八、輸入控制（鍵盤 WASD/方向鍵、手機觸控按鈕、滑鼠點擊地面導航）
    // =========================================================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面後要前往的目標座標

    // 鍵盤按下監聽
    window.addEventListener('keydown', (e) => {
      if (gameState !== 'explore') return;
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w') { keys.up = true; clickTarget = null; }
      if (e.key === 'ArrowDown' || k === 's') { keys.down = true; clickTarget = null; }
      if (e.key === 'ArrowLeft' || k === 'a') { keys.left = true; clickTarget = null; }
      if (e.key === 'ArrowRight' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e') tryEnterArcade();
    });

    // 鍵盤放開監聽
    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w') keys.up = false;
      if (e.key === 'ArrowDown' || k === 's') keys.down = false;
      if (e.key === 'ArrowLeft' || k === 'a') keys.left = false;
      if (e.key === 'ArrowRight' || k === 'd') keys.right = false;
    });

    // 綁定手機虛擬方向按鈕的觸控與滑鼠按住事件
    function bindHoldButton(btnId, keyName) {
      const btn = document.getElementById(btnId);
      const start = (e) => {
        e.preventDefault();
        if (gameState !== 'explore') return;
        keys[keyName] = true;
        clickTarget = null;
        btn.classList.add('active');
      };
      const end = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('active');
      };
      btn.addEventListener('touchstart', start, { passive: false });
      btn.addEventListener('touchend', end);
      btn.addEventListener('touchcancel', end);
      btn.addEventListener('mousedown', start);
      btn.addEventListener('mouseup', end);
      btn.addEventListener('mouseleave', end);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    // 手機右下角「E」按鈕點擊開門
    const btnAction = document.getElementById('btn-action');
    btnAction.addEventListener('touchstart', (e) => {
      e.preventDefault();
      tryEnterArcade();
    }, { passive: false });
    btnAction.addEventListener('click', () => tryEnterArcade());

    // 滑鼠點擊地面某處，主角自動走到該點（使用 Raycaster 射線偵測地面）
    const raycaster = new THREE.Raycaster();
    const pointerNDC = new THREE.Vector2();
    const clickMarker = new THREE.Mesh(
      new THREE.RingGeometry(0.25, 0.42, 24),
      new THREE.MeshBasicMaterial({ color: 0xffea79, side: THREE.DoubleSide })
    );
    clickMarker.rotation.x = -Math.PI / 2;
    clickMarker.position.y = 0.04;
    clickMarker.visible = false;
    scene.add(clickMarker);

    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (gameState !== 'explore') return;
      // 計算標準化設備座標 (-1 ~ +1)
      pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointerNDC, camera);

      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) {
        const pt = hits[0].point;
        // 限制目標點在小鎮邊界內
        const tx = THREE.MathUtils.clamp(pt.x, -TOWN_HALF, TOWN_HALF);
        const tz = THREE.MathUtils.clamp(pt.z, -TOWN_HALF, TOWN_HALF);
        clickTarget = new THREE.Vector3(tx, 0, tz);
        clickMarker.position.set(tx, 0.04, tz);
        clickMarker.visible = true;
      }
    });

    // =========================================================================
    // 九、碰撞檢測與靠近門口檢查
    // =========================================================================
    const HERO_RADIUS = 0.55; // 主角碰撞半徑

    // 檢查某個 (x, z) 位置是否合法（沒有走出小鎮，也沒有撞到任何房子）
    function canMoveTo(x, z) {
      if (x < -TOWN_HALF || x > TOWN_HALF || z < -TOWN_HALF || z > TOWN_HALF) {
        return false;
      }
      for (const box of houseColliders) {
        if (
          x + HERO_RADIUS > box.minX &&
          x - HERO_RADIUS < box.maxX &&
          z + HERO_RADIUS > box.minZ &&
          z - HERO_RADIUS < box.maxZ
        ) {
          return false; // 撞到房子了
        }
      }
      return true;
    }

    // 判斷主角是否走到電玩店門口 2 公尺內
    function isNearArcadeDoor() {
      const dx = hero.position.x - DOOR_WORLD_POS.x;
      const dz = hero.position.z - DOOR_WORLD_POS.z;
      return Math.hypot(dx, dz) <= 2.0;
    }

    // =========================================================================
    // 十、進出電玩店與 p5.js 遊戲串接（postMessage 雙向溝通）
    // =========================================================================
    function tryEnterArcade() {
      if (gameState !== 'explore') return;
      if (!isNearArcadeDoor()) return;

      // 切換為「進店中」狀態，清空按鍵與點擊目標
      gameState = 'entering';
      stateTimer = 0;
      clickTarget = null;
      clickMarker.visible = false;
      promptBox.style.display = 'none';
      keys.up = keys.down = keys.left = keys.right = false;
    }

    // 顯示全螢幕 p5.js 遊戲並將鍵盤焦點交給 iframe
    function openGameIframe() {
      gameState = 'playing';
      gameFrame.src = 'game/index.html';
      gameFrame.style.display = 'block';
      gameFrame.onload = () => {
        gameFrame.focus();
        if (gameFrame.contentWindow) {
          gameFrame.contentWindow.focus();
        }
      };
    }

    // 監聽來自 game/sketch.js 的過關訊息：{ type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      // 1. 關閉 p5.js 遊戲 iframe，黑幕淡出回到 3D 小鎮
      gameFrame.style.display = 'none';
      gameFrame.src = 'about:blank';
      fadeOverlay.style.opacity = '0';

      // 2. 更新上方過關橫幅分數
      const finalScore = typeof data.score === 'number' ? data.score : 0;
      clearBanner.textContent = `闖關完成！得分 ${finalScore} / 3`;
      clearBanner.style.display = 'block';
      if (clearBannerTimeout) clearTimeout(clearBannerTimeout);
      clearBannerTimeout = setTimeout(() => {
        clearBanner.style.display = 'none';
      }, 6000);

      // 3. 設定主角從門內往外跑的起始位置與狀態
      hero.position.copy(INSIDE_WORLD_POS);
      hero.rotation.y = 0; // 面向南方（門外馬路方向）
      doorPivot.rotation.y = -Math.PI * 0.55; // 門保持打開讓主角跑出來
      gameState = 'exiting';
      stateTimer = 0;
      window.focus();
    });

    // =========================================================================
    // 十一、動畫更新（主角走路擺手腳、過場動畫、跟隨相機）
    // =========================================================================
    let walkCycle = 0; // 走路擺動相位

    function updateLimbs(isMoving, dt) {
      if (isMoving) {
        walkCycle += dt * 11;
        const swing = Math.sin(walkCycle) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else {
        // 停下來時手腳平滑回到自然垂放姿勢
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
      }
      leftArmPivot.rotation.z = 0;
      rightArmPivot.rotation.z = 0;
    }

    function updateExplore(dt) {
      const moveSpeed = 6.2;
      const turnSpeed = 2.6;
      let isMoving = false;

      // 1. 鍵盤或觸控方向鈕控制
      if (keys.left)  hero.rotation.y += turnSpeed * dt;
      if (keys.right) hero.rotation.y -= turnSpeed * dt;

      let forwardInput = 0;
      if (keys.up)   forwardInput += 1;
      if (keys.down) forwardInput -= 1;

      if (forwardInput !== 0) {
        const step = forwardInput * moveSpeed * dt;
        const nextX = hero.position.x + Math.sin(hero.rotation.y) * step;
        const nextZ = hero.position.z + Math.cos(hero.rotation.y) * step;

        // 分開檢查 X 與 Z，這樣斜向撞牆時可以沿著牆壁滑動，不會卡死
        if (canMoveTo(nextX, hero.position.z)) hero.position.x = nextX;
        if (canMoveTo(hero.position.x, nextZ)) hero.position.z = nextZ;
        isMoving = true;
      }

      // 2. 滑鼠點擊地面自動走過去
      if (clickTarget) {
        const dx = clickTarget.x - hero.position.x;
        const dz = clickTarget.z - hero.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist > 0.2) {
          // 轉向目標點
          const targetAngle = Math.atan2(dx, dz);
          let diff = targetAngle - hero.rotation.y;
          while (diff > Math.PI) diff -= Math.PI * 2;
          while (diff < -Math.PI) diff += Math.PI * 2;
          hero.rotation.y += diff * Math.min(1, dt * 10);

          const step = Math.min(dist, moveSpeed * dt);
          const nextX = hero.position.x + (dx / dist) * step;
          const nextZ = hero.position.z + (dz / dist) * step;

          let moved = false;
          if (canMoveTo(nextX, hero.position.z)) { hero.position.x = nextX; moved = true; }
          if (canMoveTo(hero.position.x, nextZ)) { hero.position.z = nextZ; moved = true; }

          if (moved) {
            isMoving = true;
          } else {
            // 若前方被房子擋住則停止自動尋路
            clickTarget = null;
            clickMarker.visible = false;
          }
        } else {
          clickTarget = null;
          clickMarker.visible = false;
        }
      }

      updateLimbs(isMoving, dt);

      // 檢查是否靠近電玩店門口，顯示或隱藏提示框
      if (isNearArcadeDoor()) {
        promptBox.style.display = 'block';
      } else {
        promptBox.style.display = 'none';
      }
    }

    // 進店演出：0~0.7秒門轉開 → 0.7~1.7秒主角走進門裡、畫面淡黑 → 開啟遊戲
    function updateEntering(dt) {
      stateTimer += dt;

      if (stateTimer <= 0.7) {
        // 門繞著門邊轉開（0 到 -100 度）
        const p = stateTimer / 0.7;
        doorPivot.rotation.y = -Math.PI * 0.55 * p;
        // 主角同時對準門口中心
        hero.position.x = THREE.MathUtils.lerp(hero.position.x, DOOR_WORLD_POS.x, dt * 6);
        hero.rotation.y = Math.PI; // 面向北方（店內）
        updateLimbs(false, dt);
      } else if (stateTimer <= 1.7) {
        // 主角走進門裡，畫面慢慢變黑
        const p = (stateTimer - 0.7) / 1.0;
        hero.position.x = DOOR_WORLD_POS.x;
        hero.position.z = THREE.MathUtils.lerp(DOOR_WORLD_POS.z, INSIDE_WORLD_POS.z, p);
        updateLimbs(true, dt);
        fadeOverlay.style.opacity = String(Math.min(1, p * 1.2));
      } else {
        openGameIframe();
      }
    }

    // 出店慶祝演出：0~0.7秒從門裡往外跑 → 0.7~1.4秒跳一下舉起雙手 → 1.4~1.9秒門關上恢復自由行動
    function updateExiting(dt) {
      stateTimer += dt;
      const runOutPos = new THREE.Vector3(ARCADE_POS.x, 0, ARCADE_POS.z + frontZ + 1.8);

      if (stateTimer <= 0.7) {
        // 從門裡往外跑
        const p = stateTimer / 0.7;
        hero.position.lerpVectors(INSIDE_WORLD_POS, runOutPos, p);
        updateLimbs(true, dt);
      } else if (stateTimer <= 1.4) {
        // 跳一下並高舉雙手歡呼！
        const p = (stateTimer - 0.7) / 0.7;
        hero.position.copy(runOutPos);
        hero.position.y = Math.sin(p * Math.PI) * 0.95; // 拋物線跳躍高度

        // 雙手高舉
        leftArmPivot.rotation.x = Math.PI;
        rightArmPivot.rotation.x = Math.PI;
        leftArmPivot.rotation.z = -0.25;
        rightArmPivot.rotation.z = 0.25;
        leftLegPivot.rotation.x = 0;
        rightLegPivot.rotation.x = 0;
      } else if (stateTimer <= 1.9) {
        // 落地站穩，門慢慢關上
        const p = (stateTimer - 1.4) / 0.5;
        hero.position.copy(runOutPos);
        hero.position.y = 0;
        doorPivot.rotation.y = -Math.PI * 0.55 * (1 - p);
        updateLimbs(false, dt);
      } else {
        // 門完全關好，回到自由探索模式
        doorPivot.rotation.y = 0;
        hero.position.y = 0;
        gameState = 'explore';
      }
    }

    // 相機平滑跟隨在主角後上方
    function updateCamera(dt) {
      // 計算主角正後方 6.2 公尺、上方 4.2 公尺的位置
      const backDist = 6.2;
      const heightOffset = 4.2;
      const idealX = hero.position.x - Math.sin(hero.rotation.y) * backDist;
      const idealZ = hero.position.z - Math.cos(hero.rotation.y) * backDist;
      const idealPos = new THREE.Vector3(idealX, hero.position.y + heightOffset, idealZ);

      camera.position.lerp(idealPos, Math.min(1, dt * 6));
      camera.lookAt(hero.position.x, hero.position.y + 1.4, hero.position.z);
    }

    // =========================================================================
    // 十二、主渲染迴圈與視窗縮放適應
    // =========================================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05); // 限制最大時間步長避免切換分頁後瞬移

      if (gameState === 'explore') {
        updateExplore(dt);
      } else if (gameState === 'entering') {
        updateEntering(dt);
      } else if (gameState === 'exiting') {
        updateExiting(dt);
      }

      updateCamera(dt);
      renderer.render(scene, camera);
    }

    // 視窗大小改變時（包含按 F12 切換手機模擬器）自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // 啟動 3D 小鎮主迴圈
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

> 完成 3 / 8 項（打包時間：2026/12/15 11:28:32）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
