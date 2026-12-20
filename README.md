<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>星露谷風：惜物小木屋</title>
    <style>
        /* ====================================================================
           零外部依賴原生 CSS：星露谷雙層木框羊皮紙 UI 與橫直向自適應
           ==================================================================== */
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-tap-highlight-color: transparent;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            min-height: 100vh;
            overflow: hidden;
            background-color: #261409;
            color: #4a2008;
            font-family: "Courier New", "Noto Sans TC", monospace;
        }
        .hidden { display: none !important; }
        .app-shell {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 6px 8px;
            gap: 6px;
        }
        .sdv-panel {
            background-color: #f5c982;
            border: 4px solid #6e3512;
            box-shadow:
                inset 0 0 0 3px #b5591f,
                inset 0 0 0 6px #fbe3b5,
                0 5px 0 rgba(22, 10, 3, 0.65);
            border-radius: 6px;
        }
        .sdv-slot {
            background-color: #dfa55d;
            border: 3px solid #8c4316;
            box-shadow: inset 2px 2px 0 #b87432, inset -2px -2px 0 #f7d99e;
            border-radius: 4px;
        }
        .sdv-slot-active {
            background-color: #ffe8a3;
            border: 3px solid #d9381e;
            box-shadow: inset 2px 2px 0 #fff7d6, 0 0 0 2px #ffdf4d;
            border-radius: 4px;
        }
        .sdv-btn {
            background-color: #e89b48;
            border: 3px solid #59260b;
            box-shadow: inset 0 3px 0 #ffd28a, inset 0 -3px 0 #b85d19, 0 3px 0 #3a1706;
            color: #3a1706;
            font-weight: 900;
            border-radius: 5px;
            padding: 6px 10px;
            cursor: pointer;
            font-family: inherit;
            font-size: 13px;
            transition: transform 0.06s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }
        .sdv-btn:active:not(:disabled) {
            transform: translateY(3px);
            box-shadow: inset 0 2px 0 #b85d19;
        }
        .sdv-btn:disabled { opacity: 0.45; cursor: not-allowed; }
        .sdv-btn-green {
            background-color: #63b846;
            border-color: #244d17;
            box-shadow: inset 0 3px 0 #a3e887, inset 0 -3px 0 #3f8527, 0 3px 0 #19360f;
            color: #ffffff;
            text-shadow: 1px 1px 0 #1e4212;
        }
        .sdv-btn-blue {
            background-color: #4895e8;
            border-color: #163a66;
            box-shadow: inset 0 3px 0 #96caff, inset 0 -3px 0 #2667b0, 0 3px 0 #0e2642;
            color: #ffffff;
            text-shadow: 1px 1px 0 #14345c;
        }
        .sdv-btn-red {
            background-color: #e04836;
            border-color: #5c160e;
            box-shadow: inset 0 3px 0 #ff8d7d, inset 0 -3px 0 #a82819, 0 3px 0 #3d0d08;
            color: #ffffff;
            text-shadow: 1px 1px 0 #4a1009;
        }
        .hud-header {
            width: 100%;
            max-width: 1280px;
            margin: 0 auto;
            padding: 6px 10px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            z-index: 20;
            flex-shrink: 0;
        }
        .hud-left {
            display: flex;
            align-items: center;
            gap: 8px;
            flex: 1 1 320px;
            min-width: 220px;
            flex-wrap: wrap;
        }
        .space-blocks-row {
            display: flex;
            align-items: center;
            gap: 1px;
            flex-wrap: wrap;
            max-width: 440px;
        }
        .space-cell {
            width: 4px;
            height: 12px;
            border: 1px solid #3a1f0d;
            display: inline-block;
        }
        .hunger-wrap {
            display: flex;
            align-items: center;
            gap: 5px;
            background: #fbe3b5;
            border: 2px solid #8c4316;
            border-radius: 4px;
            padding: 2px 7px;
            font-size: 12px;
            font-weight: 900;
        }
        .hunger-track {
            width: 84px;
            height: 12px;
            background: #59280d;
            border: 2px solid #3a1f0d;
            border-radius: 2px;
            overflow: hidden;
        }
        .hunger-fill {
            height: 100%;
            background: #63b846;
            transition: width 0.2s, background-color 0.2s;
        }
        .urgent-bar {
            display: flex;
            align-items: center;
            gap: 5px;
            background: #ffe8a3;
            border: 2px solid #d9381e;
            border-radius: 4px;
            padding: 2px 7px;
            font-size: 12px;
            font-weight: 900;
            color: #d9381e;
        }
        .hud-controls {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-shrink: 0;
        }
        .cabin-stage {
            position: relative;
            flex: 1 1 auto;
            width: 100%;
            max-width: 1280px;
            min-height: 220px;
            margin: 0 auto;
            border: 4px solid #6e3512;
            border-radius: 6px;
            overflow: hidden;
            background: #c4763b;
            box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55);
        }
        #gameCanvas {
            width: 100%;
            height: 100%;
            display: block;
            cursor: pointer;
            touch-action: none;
        }
        .stage-tip {
            position: absolute;
            left: 8px;
            bottom: 8px;
            background: rgba(58, 31, 13, 0.86);
            color: #ffe8a3;
            border: 2px solid #f5c982;
            border-radius: 4px;
            padding: 3px 8px;
            font-size: 11px;
            font-weight: 900;
            pointer-events: none;
            z-index: 10;
        }
        .hud-footer {
            width: 100%;
            max-width: 1280px;
            margin: 0 auto;
            padding: 6px 10px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            z-index: 20;
            flex-shrink: 0;
        }
        .carried-box { display: flex; align-items: center; gap: 8px; }
        .footer-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
        .dots-row { display: flex; align-items: center; gap: 2px; flex-wrap: wrap; }
        .vol-dot { width: 8px; height: 8px; border: 2px solid #3a1f0d; display: inline-block; }

        @keyframes sdvAlertFlash {
            0%, 100% { box-shadow: inset 0 0 0 12px rgba(235, 45, 30, 0.92); }
            50% { box-shadow: inset 0 0 0 4px rgba(235, 45, 30, 0.22); }
        }
        .sdv-danger-screen {
            position: fixed;
            inset: 0;
            z-index: 40;
            pointer-events: none;
            animation: sdvAlertFlash 0.65s infinite;
        }
        @keyframes sdvRumble {
            0%, 100% { transform: translate(0, 0); }
            25% { transform: translate(-4px, 2px); }
            50% { transform: translate(4px, -3px); }
            75% { transform: translate(-3px, -2px); }
        }
        .sdv-shake { animation: sdvRumble 0.25s infinite; }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.65);
            z-index: 50;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        .modal-box {
            width: 100%;
            max-height: 92dvh;
            overflow-y: auto;
            padding: 12px 14px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .modal-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 3px solid #b5591f;
            padding-bottom: 6px;
            font-weight: 900;
            font-size: 15px;
        }
        .wardrobe-grid-layout {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 10px;
        }
        .tab-bar { display: flex; flex-wrap: wrap; gap: 5px; }
        .swatch-row { display: flex; flex-wrap: wrap; gap: 5px; align-items: center; }
        .swatch-btn {
            width: 24px; height: 24px; border: 3px solid #3a1f0d;
            border-radius: 4px; cursor: pointer; padding: 0;
        }
        .swatch-btn.active { outline: 3px solid #d9381e; transform: scale(1.1); }
        .items-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(112px, 1fr));
            gap: 7px;
            max-height: 290px;
            overflow-y: auto;
            padding: 3px;
        }
        .item-card {
            padding: 6px; display: flex; flex-direction: column;
            align-items: center; gap: 4px; text-align: center;
        }
        .catalog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(92px, 1fr));
            gap: 5px;
            max-height: 220px;
            overflow-y: auto;
            padding: 4px;
            background: #e6b36e;
            border: 3px solid #8c4316;
            border-radius: 4px;
        }
        .catalog-chip {
            padding: 4px; display: flex; flex-direction: column;
            align-items: center; gap: 2px; font-size: 10px;
            font-weight: 900; text-align: center;
        }
        .search-input {
            background: #fff7d6;
            border: 2px solid #8c4316;
            border-radius: 4px;
            padding: 3px 8px;
            font-family: inherit;
            font-size: 11px;
            font-weight: 900;
            color: #3a1706;
            min-width: 140px;
        }
        .toast-banner {
            position: fixed;
            top: 66px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 70;
            background: #3a1f0d;
            color: #ffe8a3;
            border: 3px solid #f5c982;
            border-radius: 6px;
            padding: 6px 14px;
            font-size: 13px;
            font-weight: 900;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.5);
            pointer-events: none;
        }
        @media (max-width: 640px) {
            .space-cell { width: 3px; height: 10px; }
            .hunger-track { width: 60px; }
            .sdv-btn { font-size: 11px; padding: 5px 7px; }
            .stage-tip { font-size: 10px; }
        }
    </style>
</head>
<body>
    <div id="dangerFrame" class="hidden sdv-danger-screen"></div>
    <div id="toastBanner" class="hidden toast-banner"></div>

    <div class="app-shell">
        <header class="sdv-panel hud-header">
            <div class="hud-left">
                <canvas id="hudHouseIcon" width="24" height="24" style="width:28px;height:28px;flex-shrink:0;"></canvas>
                <div id="spaceBlocksRow" class="space-blocks-row"></div>
                <span id="spaceNumberLabel" style="font-size:13px;font-weight:900;">0/100</span>

                <div class="hunger-wrap">
                    <span>飢餓</span>
                    <div class="hunger-track">
                        <div id="hungerFill" class="hunger-fill" style="width:80%;"></div>
                    </div>
                    <span id="hungerLabel">80</span>
                </div>

                <div id="urgentGuideBar" class="hidden urgent-bar">
                    <span>!</span>
                    <canvas id="guideBigToSmall" width="32" height="16" style="width:32px;height:16px;"></canvas>
                    <span>/</span>
                    <canvas id="guideRecycleIcon" width="16" height="16" style="width:16px;height:16px;"></canvas>
                    <span style="color:#2667b0;">惜物籃</span>
                </div>
                <span id="saveBadge" style="font-size:11px;font-weight:900;color:#2d7a19;">已存檔</span>
            </div>

            <div class="hud-controls">
                <button id="btnToggleZoom" class="sdv-btn" type="button">
                    <span id="zoomLabel">1.0x</span>
                </button>
                <button id="btnToggleBgm" class="sdv-btn" type="button">
                    <canvas id="hudMusicIcon" width="16" height="16" style="width:16px;height:16px;"></canvas>
                    <span id="bgmLabel">音樂開</span>
                </button>
                <button id="btnToggleMute" class="sdv-btn" type="button" aria-label="音效">
                    <canvas id="hudSoundIcon" width="16" height="16" style="width:16px;height:16px;"></canvas>
                </button>
            </div>
        </header>

        <main id="cabinStage" class="cabin-stage">
            <canvas id="gameCanvas"></canvas>
            <div class="stage-tip">點門開關(看戶外) / 點窗戶與時鐘切換早午晚夜 / 點水晶球變色 / 連點開物品卡 / 長按0.4秒拖曳</div>
        </main>

        <footer class="sdv-panel hud-footer">
            <div class="carried-box">
                <div class="sdv-slot" style="width:48px;height:48px;display:flex;align-items:center;justify-content:center;">
                    <canvas id="carriedIconCanvas" width="24" height="24" style="width:40px;height:40px;"></canvas>
                </div>
                <div>
                    <div id="carriedDotsRow" class="dots-row"></div>
                    <div id="carriedShortName" style="font-size:13px;font-weight:900;margin-top:2px;">空手</div>
                </div>
            </div>

            <div class="footer-actions">
                <button id="btnDonateCarried" class="hidden sdv-btn sdv-btn-blue" type="button">
                    <canvas id="btnDonateCanvas" width="16" height="16" style="width:18px;height:18px;"></canvas>
                    <span>惜物籃</span>
                </button>
                <button id="btnPutBack" class="hidden sdv-btn" type="button">放回</button>
                <button id="btnOpenWardrobe" class="sdv-btn" type="button">
                    <canvas id="btnWardrobeCanvas" width="16" height="16" style="width:18px;height:18px;"></canvas>
                    <span>衣櫃</span>
                </button>
                <button id="btnOpenChest" class="sdv-btn sdv-btn-green" type="button">
                    <canvas id="btnChestCanvas" width="16" height="16" style="width:18px;height:18px;"></canvas>
                    <span>交換箱</span>
                </button>
            </div>
        </footer>
    </div>

    <div id="wardrobeModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:940px;">
            <div class="modal-header">
                <div style="display:flex;align-items:center;gap:6px;">
                    <canvas id="modalWardrobeTitleIcon" width="16" height="16" style="width:20px;height:20px;"></canvas>
                    <span>衣櫃與可愛造型室</span>
                </div>
                <button id="btnCloseWardrobe" class="sdv-btn sdv-btn-red" type="button">X</button>
            </div>

            <div class="wardrobe-grid-layout">
                <div class="sdv-slot" style="padding:10px;display:flex;flex-direction:column;gap:8px;align-items:center;">
                    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;justify-content:center;">
                        <div style="display:flex;flex-direction:column;gap:5px;">
                            <div class="sdv-slot" style="width:38px;height:38px;display:flex;align-items:center;justify-content:center;" title="頭飾">
                                <canvas id="eqHatCanvas" width="24" height="24" style="width:28px;height:28px;"></canvas>
                            </div>
                            <div class="sdv-slot" style="width:38px;height:38px;display:flex;align-items:center;justify-content:center;" title="耳飾">
                                <canvas id="eqEarringCanvas" width="24" height="24" style="width:28px;height:28px;"></canvas>
                            </div>
                            <div class="sdv-slot" style="width:38px;height:38px;display:flex;align-items:center;justify-content:center;" title="服裝">
                                <canvas id="eqDressCanvas" width="24" height="24" style="width:28px;height:28px;"></canvas>
                            </div>
                            <div class="sdv-slot" style="width:38px;height:38px;display:flex;align-items:center;justify-content:center;" title="鞋靴">
                                <canvas id="eqShoesCanvas" width="24" height="24" style="width:28px;height:28px;"></canvas>
                            </div>
                            <div class="sdv-slot" style="width:38px;height:38px;display:flex;align-items:center;justify-content:center;" title="手持">
                                <canvas id="eqHoldCanvas" width="24" height="24" style="width:28px;height:28px;"></canvas>
                            </div>
                        </div>
                        <div style="background:#6ec6ff;border:3px solid #6e3512;border-radius:4px;padding:4px;">
                            <canvas id="wardrobePortraitCanvas" width="48" height="48" style="width:128px;height:128px;"></canvas>
                        </div>
                        <div style="background:#f9e4b7;border:3px solid #6e3512;border-radius:4px;padding:4px;">
                            <canvas id="wardrobeCharCanvas" width="48" height="64" style="width:88px;height:118px;"></canvas>
                        </div>
                    </div>

                    <div style="width:100%;display:flex;flex-direction:column;gap:5px;font-size:11px;font-weight:900;">
                        <div class="swatch-row">
                            <span>身形:</span>
                            <button id="btnBodyFem" class="sdv-btn" type="button" style="padding:3px 8px;font-size:11px;">女孩</button>
                            <button id="btnBodyMasc" class="sdv-btn" type="button" style="padding:3px 8px;font-size:11px;">男孩</button>
                        </div>
                        <div id="skinSwatches" class="swatch-row"><span>膚色:</span></div>
                        <div id="hairStyleSwatches" class="swatch-row"><span>髮型:</span></div>
                        <div style="font-size:10px;color:#7a3812;">
                            髮色與美瞳需由交換箱取得「一次性染髮劑 / 美瞳」，使用後消耗。
                        </div>
                    </div>
                </div>

                <div style="display:flex;flex-direction:column;gap:7px;">
                    <div id="wardrobeTabs" class="tab-bar">
                        <button class="sdv-btn sdv-btn-green" data-wtab="all" type="button">全部</button>
                        <button class="sdv-btn" data-wtab="dress" type="button">校服/洋裝</button>
                        <button class="sdv-btn" data-wtab="shoes" type="button">靴/涼鞋/跑鞋</button>
                        <button class="sdv-btn" data-wtab="hat" type="button">皇冠夾/帽</button>
                        <button class="sdv-btn" data-wtab="earring" type="button">耳飾</button>
                        <button class="sdv-btn" data-wtab="acc" type="button">其他飾品</button>
                        <button class="sdv-btn" data-wtab="consumable" type="button">染髮/美瞳</button>
                    </div>
                    <div id="wardrobeGrid" class="items-grid"></div>
                </div>
            </div>
        </div>
    </div>

    <div id="chestModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:800px;">
            <div class="modal-header">
                <span>神秘交換箱 (可愛家具與穿搭圖鑑)</span>
                <button id="btnCloseChest" class="sdv-btn sdv-btn-red" type="button">X</button>
            </div>

            <div style="display:grid;grid-template-columns:1fr auto 1fr;gap:8px;align-items:center;">
                <div class="sdv-slot" style="padding:8px;display:flex;flex-direction:column;align-items:center;">
                    <canvas id="chestGiveCanvas" width="24" height="24" style="width:56px;height:56px;"></canvas>
                    <div id="chestGiveDots" class="dots-row" style="margin-top:4px;"></div>
                    <span id="chestGiveName" style="font-size:12px;font-weight:900;margin-top:2px;">空手</span>
                </div>
                <span style="font-size:22px;font-weight:900;color:#8c4316;">&lt;-&gt;</span>
                <div class="sdv-slot-active" style="padding:8px;display:flex;flex-direction:column;align-items:center;">
                    <canvas id="chestOfferCanvas" width="24" height="24" style="width:56px;height:56px;"></canvas>
                    <div id="chestOfferDots" class="dots-row" style="margin-top:4px;"></div>
                    <span id="chestOfferName" style="font-size:12px;font-weight:900;margin-top:2px;">草莓蛋糕</span>
                </div>
            </div>

            <div id="chestPreviewBar" class="sdv-slot" style="padding:6px 10px;text-align:center;font-size:12px;font-weight:900;">
                連點物品可直接開啟物品卡並攜帶交換
            </div>

            <div style="display:flex;gap:8px;">
                <button id="btnRerollOffer" class="sdv-btn" type="button" style="padding:9px 14px;">換一組</button>
                <button id="btnConfirmTrade" class="sdv-btn sdv-btn-green" type="button" style="flex:1;padding:9px;" disabled>
                    確認交換
                </button>
            </div>

            <div style="display:flex;flex-direction:column;gap:5px;">
                <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px;">
                    <span id="catalogCountLabel" style="font-size:12px;font-weight:900;">交換庫圖鑑</span>
                    <input id="catalogSearch" class="search-input" type="search" placeholder="搜尋物品名稱...">
                    <div id="catalogTabs" class="tab-bar">
                        <button class="sdv-btn sdv-btn-green" data-ctab="all" type="button" style="padding:3px 7px;font-size:11px;">全部</button>
                        <button class="sdv-btn" data-ctab="food" type="button" style="padding:3px 7px;font-size:11px;">食物</button>
                        <button class="sdv-btn" data-ctab="seed" type="button" style="padding:3px 7px;font-size:11px;">種子</button>
                        <button class="sdv-btn" data-ctab="furniture" type="button" style="padding:3px 7px;font-size:11px;">家具/牆飾</button>
                        <button class="sdv-btn" data-ctab="decor" type="button" style="padding:3px 7px;font-size:11px;">擺設/書</button>
                        <button class="sdv-btn" data-ctab="pet" type="button" style="padding:3px 7px;font-size:11px;">寵物</button>
                        <button class="sdv-btn" data-ctab="wardrobe" type="button" style="padding:3px 7px;font-size:11px;">服飾鞋飾</button>
                        <button class="sdv-btn" data-ctab="consumable" type="button" style="padding:3px 7px;font-size:11px;">染髮/美瞳</button>
                    </div>
                </div>
                <div id="chestCatalogGrid" class="catalog-grid"></div>
            </div>
        </div>
    </div>

    <div id="itemModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:340px;align-items:center;text-align:center;">
            <div class="sdv-slot" style="width:72px;height:72px;display:flex;align-items:center;justify-content:center;">
                <canvas id="itemModalCanvas" width="24" height="24" style="width:56px;height:56px;"></canvas>
            </div>
            <div id="itemModalDots" class="dots-row" style="justify-content:center;"></div>
            <span id="itemModalName" style="font-size:15px;font-weight:900;"></span>
            <span id="itemModalDesc" style="font-size:11px;font-weight:900;color:#7a3812;"></span>
            <div style="display:flex;flex-direction:column;gap:6px;width:100%;">
                <button id="btnItemSpecial" class="hidden sdv-btn sdv-btn-green" type="button"></button>
                <button id="btnItemEat" class="hidden sdv-btn sdv-btn-green" type="button">吃掉 (補飢餓)</button>
                <button id="btnItemCarry" class="sdv-btn" type="button">攜帶</button>
                <button id="btnItemTradeNow" class="sdv-btn sdv-btn-green" type="button">攜帶並開交換箱</button>
                <button id="btnItemDonate" class="sdv-btn sdv-btn-blue" type="button">放進惜物籃</button>
                <button id="btnItemClose" class="sdv-btn sdv-btn-red" type="button">關閉</button>
            </div>
        </div>
    </div>

    <div id="consumeModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:340px;align-items:center;text-align:center;">
            <div style="font-size:15px;font-weight:900;color:#d9381e;">一次性消耗提示</div>
            <canvas id="consumeIconCanvas" width="24" height="24" style="width:52px;height:52px;"></canvas>
            <div id="consumeDesc" style="font-size:12px;font-weight:900;line-height:1.5;"></div>
            <div style="display:flex;gap:8px;width:100%;">
                <button id="btnConfirmConsume" class="sdv-btn sdv-btn-green" type="button" style="flex:1;">確認使用</button>
                <button id="btnCancelConsume" class="sdv-btn sdv-btn-red" type="button" style="flex:1;">取消</button>
            </div>
        </div>
    </div>

    <div id="plantModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:380px;">
            <div class="modal-header">
                <span>選擇種子種植 (無限種子 / 2 分鐘成熟)</span>
                <button id="btnClosePlant" class="sdv-btn sdv-btn-red" type="button">X</button>
            </div>
            <div id="plantSeedList" style="display:flex;flex-direction:column;gap:6px;"></div>
        </div>
    </div>

    <div id="boomModal" class="hidden modal-backdrop">
        <div class="sdv-panel modal-box" style="max-width:360px;align-items:center;text-align:center;border-color:#d9381e;">
            <div style="background:#e03c28;color:#fff;padding:4px 12px;border-radius:4px;font-weight:900;border:2px solid #fff3a1;">
                砰！超過 100 格爆掉啦！
            </div>
            <canvas id="boomIconCanvas" width="32" height="32" style="width:76px;height:76px;"></canvas>
            <p style="font-size:13px;font-weight:900;line-height:1.5;margin:0;">
                東西塞太滿，全部飛光光囉！<br>
                不可賣盆栽會保留，快滿時可放惜物籃或換小物品！
            </p>
            <button id="btnRestartGame" class="sdv-btn sdv-btn-green" type="button" style="width:100%;padding:10px;">再玩一次</button>
        </div>
    </div>

<script>
const SAVE_KEY = 'sdv_cabin_save_v3';
const MAX_SPACE = 100;
const WARN_SPACE = 80;
const LOW_HUNGER = 30;
const GROW_DURATION_MS = 120000;
const WORLD_W = 1020;
const WORLD_H = 540;
const WALL_H = 220;

const TIME_OF_DAY = [
    { id: 'morning',   name: '早上', sky: '#9be7ff', skyBot: '#ffeef5', sun: '#fff3a1', hill: '#7be06b', ground: '#5ec44b', tint: 'rgba(255, 240, 210, 0.06)' },
    { id: 'noon',      name: '中午', sky: '#38bdf8', skyBot: '#bae6fd', sun: '#ffffff', hill: '#59d147', ground: '#42b832', tint: 'rgba(255, 255, 255, 0.00)' },
    { id: 'afternoon', name: '下午', sky: '#fb7185', skyBot: '#fdba74', sun: '#fde047', hill: '#b45309', ground: '#92400e', tint: 'rgba(255, 145, 77, 0.16)' },
    { id: 'night',     name: '晚上', sky: '#1e1b4b', skyBot: '#312e81', sun: '#fef08a', hill: '#1e3a5f', ground: '#14532d', tint: 'rgba(15, 23, 42, 0.34)' }
];

const CRYSTAL_COLORS = [
    { main: '#67e8f9', glow: 'rgba(103, 232, 249, 0.45)', hi: '#ecfeff' },
    { main: '#f9a8d4', glow: 'rgba(249, 168, 212, 0.45)', hi: '#fdf2f8' },
    { main: '#c4b5fd', glow: 'rgba(196, 181, 253, 0.45)', hi: '#f5f3ff' },
    { main: '#86efac', glow: 'rgba(134, 239, 172, 0.45)', hi: '#f0fdf4' },
    { main: '#fde047', glow: 'rgba(253, 224, 71, 0.45)',  hi: '#fefce8' }
];

const SKIN_TONES = [
    { id: 'fair',   main: '#ffdfc4', shade: '#e8a67b' },
    { id: 'peach',  main: '#f7c59f', shade: '#d4936a' },
    { id: 'warm',   main: '#e0a97d', shade: '#b87d52' },
    { id: 'tan',    main: '#c68652', shade: '#995f34' },
    { id: 'bronze', main: '#9c6238', shade: '#734220' },
    { id: 'cocoa',  main: '#6b3e22', shade: '#472612' }
];

const HAIR_STYLES = [
    { id: 'long_wave', name: '波浪長髮' },
    { id: 'twintail',  name: '雙馬尾' },
    { id: 'bob',       name: '俏皮短髮' },
    { id: 'bun',       name: '丸子頭' },
    { id: 'spiky',     name: '清爽短刺' },
    { id: 'braid',     name: '側邊麻花' }
];

const HAIR_COLORS = {
    amber:  { main: '#ffd924', shade: '#d98a14', hi: '#fff799' },
    sakura: { main: '#ff8cb3', shade: '#d1527d', hi: '#ffc9dc' },
    ocean:  { main: '#4da6ff', shade: '#2563eb', hi: '#bae6fd' },
    forest: { main: '#5ec43b', shade: '#2d7a19', hi: '#bbf7d0' },
    starry: { main: '#b875ff', shade: '#7e22ce', hi: '#e9d5ff' }
};

const EYE_COLORS = {
    blue:    { iris: '#1b66c9', hi: '#6ec6ff' },
    berry:   { iris: '#d6336c', hi: '#ff9ebb' },
    aqua:    { iris: '#0c8599', hi: '#66d9e8' },
    emerald: { iris: '#2b8a3e', hi: '#69db7c' },
    violet:  { iris: '#6741d9', hi: '#b197fc' }
};

const ITEMS = {
    pot_wood: { id: 'pot_wood', name: '木頭盆栽', size: 0, scale: 3.1, cat: 'planter', locked: true, color: '#b5591f', placeOnStand: true },
    pot_bear: { id: 'pot_bear', name: '小熊盆栽', size: 0, scale: 3.1, cat: 'planter', locked: true, color: '#c08552', placeOnStand: true },
    pot_cat:  { id: 'pot_cat',  name: '貓咪盆栽', size: 0, scale: 3.1, cat: 'planter', locked: true, color: '#f59e0b', placeOnStand: true },

    seed_strawberry: { id: 'seed_strawberry', name: '草莓種子',   size: 1, scale: 2.5, cat: 'seed', fruitId: 'fruit_strawberry', color: '#e63926' },
    seed_sunflower:  { id: 'seed_sunflower',  name: '向日葵種子', size: 1, scale: 2.5, cat: 'seed', fruitId: 'fruit_sunflower',  color: '#ffe047' },
    seed_blueberry:  { id: 'seed_blueberry',  name: '藍莓種子',   size: 1, scale: 2.5, cat: 'seed', fruitId: 'fruit_blueberry',  color: '#3b82f6' },
    seed_stardrop:   { id: 'seed_stardrop',   name: '星果種子',   size: 1, scale: 2.5, cat: 'seed', fruitId: 'fruit_stardrop',   color: '#b854e8' },
    seed_peach:      { id: 'seed_peach',      name: '蜜桃種子',   size: 1, scale: 2.5, cat: 'seed', fruitId: 'fruit_peach',      color: '#fb7185' },
    seed_pumpkin:    { id: 'seed_pumpkin',    name: '南瓜種子',   size: 1, scale: 2.5, cat: 'seed', fruitId: 'pumpkin',          color: '#ea580c' },

    fruit_strawberry: { id: 'fruit_strawberry', name: '新鮮草莓', size: 1, scale: 2.6, cat: 'food', hunger: 18, color: '#e63926' },
    fruit_blueberry:  { id: 'fruit_blueberry',  name: '飽滿藍莓', size: 1, scale: 2.6, cat: 'food', hunger: 16, color: '#2563eb' },
    fruit_sunflower:  { id: 'fruit_sunflower',  name: '向日葵花', size: 2, scale: 3.3, cat: 'decor', color: '#ffe047' },
    fruit_stardrop:   { id: 'fruit_stardrop',   name: '星之果實', size: 2, scale: 3.0, cat: 'food', hunger: 35, color: '#b854e8' },
    fruit_peach:      { id: 'fruit_peach',      name: '水蜜桃',   size: 1, scale: 2.6, cat: 'food', hunger: 20, color: '#fb7185' },
    cake:             { id: 'cake',             name: '草莓蛋糕', size: 1, scale: 2.8, cat: 'food', hunger: 25, color: '#ff85a1' },
    waffle:           { id: 'waffle',           name: '蜂蜜鬆餅', size: 2, scale: 2.9, cat: 'food', hunger: 30, color: '#f2b042' },
    apple:            { id: 'apple',            name: '紅蘋果',   size: 1, scale: 2.6, cat: 'food', hunger: 15, color: '#e63926' },
    mushroom:         { id: 'mushroom',         name: '紅蘑菇',   size: 1, scale: 2.7, cat: 'food', hunger: 20, color: '#d9381e' },
    stardrop:         { id: 'stardrop',         name: '星果禮盒', size: 3, scale: 3.1, cat: 'food', hunger: 45, color: '#a855f7' },
    pudding:          { id: 'pudding',          name: '焦糖布丁', size: 1, scale: 2.6, cat: 'food', hunger: 18, color: '#eab308' },
    onigiri:          { id: 'onigiri',          name: '海苔飯糰', size: 1, scale: 2.6, cat: 'food', hunger: 22, color: '#f8fafc' },
    donut:            { id: 'donut',            name: '草莓甜甜圈', size: 1, scale: 2.6, cat: 'food', hunger: 20, color: '#f472b6' },
    milk:             { id: 'milk',             name: '牧場牛奶', size: 1, scale: 2.6, cat: 'food', hunger: 17, color: '#e0f2fe' },

    window:         { id: 'window',         name: '奶油木窗',     size: 2, scale: 4.0, cat: 'furniture', wall: true, interact: 'timeCycle', color: '#8be9fd' },
    window_bay:     { id: 'window_bay',     name: '觀景花窗',     size: 2, scale: 4.0, cat: 'furniture', wall: true, interact: 'timeCycle', color: '#38bdf8' },
    window_arc:     { id: 'window_arc',     name: '圓拱木窗',     size: 2, scale: 4.0, cat: 'furniture', wall: true, interact: 'timeCycle', color: '#fbbf24' },
    door:           { id: 'door',           name: '可愛木門',     size: 3, scale: 5.0, cat: 'furniture', wall: true, doorMount: true, interact: 'doorToggle', color: '#c47b47' },
    clock:          { id: 'clock',          name: '小熊時鐘',     size: 2, scale: 3.4, cat: 'furniture', wall: true, interact: 'timeCycle', color: '#fde68a' },
    painting_cat:   { id: 'painting_cat',   name: '貓咪午睡畫',   size: 1, scale: 3.4, cat: 'decor', wall: true, color: '#fef08a' },
    painting_star:  { id: 'painting_star',  name: '星空小兔畫',   size: 1, scale: 3.4, cat: 'decor', wall: true, color: '#818cf8' },
    painting_flower:{ id: 'painting_flower',name: '向日葵花園畫', size: 1, scale: 3.4, cat: 'decor', wall: true, color: '#86efac' },
    painting_cake:  { id: 'painting_cake',  name: '草莓蛋糕畫',   size: 1, scale: 3.4, cat: 'decor', wall: true, color: '#fbcfe8' },

    rug_strawberry: { id: 'rug_strawberry', name: '草莓愛心毯', size: 2, scale: 5.0, cat: 'furniture', isRug: true, color: '#ff85a1' },
    rug_cloud:      { id: 'rug_cloud',      name: '雲朵藍白毯', size: 2, scale: 5.0, cat: 'furniture', isRug: true, color: '#7dd3fc' },
    rug_checker:    { id: 'rug_checker',    name: '奶油格紋毯', size: 2, scale: 5.0, cat: 'furniture', isRug: true, color: '#fde68a' },
    rug_bear:       { id: 'rug_bear',       name: '小熊圓地毯', size: 2, scale: 5.0, cat: 'furniture', isRug: true, color: '#d4a373' },

    tv_stand:  { id: 'tv_stand',  name: '可愛電視櫃', size: 3, scale: 4.5, cat: 'furniture', isStand: true, color: '#e9c49a' },
    tv:        { id: 'tv',        name: '復古小電視', size: 3, scale: 3.6, cat: 'furniture', interact: 'toggle', placeOnStand: true, color: '#f9a8d4' },
    bed:       { id: 'bed',       name: '草莓小木床', size: 5, scale: 4.8, cat: 'furniture', interact: 'sleep', color: '#ff85a1' },
    chair:     { id: 'chair',     name: '奶油木椅',   size: 2, scale: 3.5, cat: 'furniture', interact: 'sit', color: '#e09f5a' },
    table:     { id: 'table',     name: '圓木茶桌',   size: 3, scale: 3.9, cat: 'furniture', color: '#d48d4c' },
    lamp:      { id: 'lamp',      name: '鬱金香檯燈', size: 1, scale: 3.1, cat: 'furniture', interact: 'toggle', placeOnStand: true, color: '#fde047' },
    fan:       { id: 'fan',       name: '薄荷電風扇', size: 2, scale: 3.5, cat: 'furniture', interact: 'toggle', color: '#67e8f9' },
    bookshelf: { id: 'bookshelf', name: '溫馨木書架', size: 4, scale: 4.6, cat: 'furniture', color: '#b8733b' },
    easel:     { id: 'easel',     name: '小木畫架',   size: 2, scale: 4.1, cat: 'furniture', color: '#d9985a' },
    sofa:      { id: 'sofa',      name: '蜜桃小沙發', size: 4, scale: 4.3, cat: 'furniture', interact: 'sit', color: '#fda4af' },
    doghouse:  { id: 'doghouse',  name: '草莓奶油窩', size: 3, scale: 4.5, cat: 'furniture', isPetBed: true, color: '#ff9ebb' },

    book_magic:   { id: 'book_magic',   name: '魔法繪本',   size: 1, scale: 2.5, cat: 'decor', placeOnStand: true, color: '#a78bfa' },
    book_picture: { id: 'book_picture', name: '小貓圖畫書', size: 1, scale: 2.5, cat: 'decor', placeOnStand: true, color: '#f9a8d4' },
    crystal:      { id: 'crystal',      name: '彩虹水晶球', size: 1, scale: 3.0, cat: 'decor', interact: 'crystalColor', placeOnStand: true, color: '#67e8f9' },
    pumpkin:      { id: 'pumpkin',      name: '大金南瓜',   size: 4, scale: 3.8, cat: 'decor', color: '#eb7817' },
    scarecrow:    { id: 'scarecrow',    name: '稻草人',     size: 5, scale: 4.3, cat: 'decor', color: '#3b7dd8' },
    bonsai:       { id: 'bonsai',       name: '櫻花小盆景', size: 4, scale: 4.0, cat: 'decor', color: '#f9a8d4' },
    potion:       { id: 'potion',       name: '藍藥水',     size: 1, scale: 2.6, cat: 'decor', placeOnStand: true, color: '#4da6ff' },
    musicbox:     { id: 'musicbox',     name: '愛心音樂盒', size: 2, scale: 2.9, cat: 'decor', placeOnStand: true, color: '#f472b6' },
    teapot:       { id: 'teapot',       name: '小兔茶壺',   size: 1, scale: 2.6, cat: 'decor', placeOnStand: true, color: '#bae6fd' },

    dog:      { id: 'dog',      name: '狗狗',   size: 2, scale: 3.4, cat: 'pet', roam: true, color: '#e09f3e' },
    cat:      { id: 'cat',      name: '貓貓',   size: 2, scale: 3.3, cat: 'pet', roam: true, color: '#fff8f0' },
    rabbit:   { id: 'rabbit',   name: '兔子',   size: 1, scale: 3.1, cat: 'pet', roam: true, color: '#fde2e4' },
    shiba:    { id: 'shiba',    name: '小柴犬', size: 2, scale: 3.4, cat: 'pet', roam: true, color: '#f59e0b' },
    hamster:  { id: 'hamster',  name: '小倉鼠', size: 1, scale: 2.8, cat: 'pet', roam: true, color: '#fcd34d' },
    hedgehog: { id: 'hedgehog', name: '小刺蝟', size: 1, scale: 2.9, cat: 'pet', roam: true, color: '#9c6644' },
    penguin:  { id: 'penguin',  name: '小企鵝', size: 2, scale: 3.3, cat: 'pet', roam: true, color: '#334155' },
    fox:      { id: 'fox',      name: '小狐狸', size: 2, scale: 3.4, cat: 'pet', roam: true, color: '#fb7185' },
    panda:    { id: 'panda',    name: '小熊貓', size: 2, scale: 3.4, cat: 'pet', roam: true, color: '#334155' },
    owl:      { id: 'owl',      name: '小貓頭鷹', size: 1, scale: 3.0, cat: 'pet', roam: true, color: '#a47148' },

    dress_school_jk:     { id: 'dress_school_jk',     name: '水手校服裙', size: 2, scale: 2.7, cat: 'dress', color: '#1e3a8a', trim: '#ffffff', bow: '#ef4444' },
    dress_school_blazer: { id: 'dress_school_blazer', name: '學院西裝校服', size: 2, scale: 2.7, cat: 'dress', color: '#451a03', trim: '#fde68a', bow: '#e11d48' },
    dress_blue:          { id: 'dress_blue',          name: '精靈藍裙',   size: 2, scale: 2.7, cat: 'dress', color: '#60a5fa', trim: '#fef08a' },
    dress_pink:          { id: 'dress_pink',          name: '草莓粉裙',   size: 2, scale: 2.7, cat: 'dress', color: '#f9a8d4', trim: '#f43f5e' },
    dress_mint:          { id: 'dress_mint',          name: '薄荷吊帶裙', size: 2, scale: 2.7, cat: 'dress', color: '#6ee7b7', trim: '#fff7ed' },
    dress_purple:        { id: 'dress_purple',        name: '花神紫裙',   size: 3, scale: 2.7, cat: 'dress', color: '#c084fc', trim: '#fef08a' },

    shoes_cute_boots:    { id: 'shoes_cute_boots',    name: '蝴蝶結短靴', size: 1, scale: 2.5, cat: 'shoes', color: '#a47148', sole: '#582f0e', accent: '#ffccd5' },
    shoes_ribbon_sandal: { id: 'shoes_ribbon_sandal', name: '緞帶涼鞋',   size: 1, scale: 2.5, cat: 'shoes', color: '#ffb3c6', sole: '#fff0f3', accent: '#ffffff' },
    shoes_runner:        { id: 'shoes_runner',        name: '馬卡龍跑鞋', size: 1, scale: 2.5, cat: 'shoes', color: '#7dd3fc', sole: '#ffffff', accent: '#f9a8d4' },
    shoes_slippers:      { id: 'shoes_slippers',      name: '兔耳拖鞋',   size: 1, scale: 2.5, cat: 'shoes', color: '#ff9ebb', sole: '#fff5e4', accent: '#ffffff' },

    hat_mini_crown: { id: 'hat_mini_crown', name: '迷你皇冠髮夾', size: 1, scale: 2.6, cat: 'hat', color: '#ffd924', gem: '#ff85a1' },
    hat_crown:      { id: 'hat_crown',      name: '薔薇花冠',     size: 1, scale: 2.6, cat: 'hat', color: '#e63926' },
    hat_straw:      { id: 'hat_straw',      name: '農夫草帽',     size: 1, scale: 2.6, cat: 'hat', color: '#f5b016' },
    hat_beret:      { id: 'hat_beret',      name: '草莓貝雷帽',   size: 1, scale: 2.6, cat: 'hat', color: '#fb7185' },

    ear_cherry: { id: 'ear_cherry', name: '小櫻桃耳飾',   size: 1, scale: 2.5, cat: 'earring', color: '#e11d48', leaf: '#22c55e' },
    ear_star:   { id: 'ear_star',   name: '星星垂墜耳飾', size: 1, scale: 2.5, cat: 'earring', color: '#fde047', leaf: '#bae6fd' },
    ear_pearl:  { id: 'ear_pearl',  name: '愛心珍珠耳飾', size: 1, scale: 2.5, cat: 'earring', color: '#fdf2f8', leaf: '#f472b6' },

    bracelet:  { id: 'bracelet',  name: '星光手鍊', size: 1, scale: 2.5, cat: 'acc', color: '#f472b6' },
    necklace:  { id: 'necklace',  name: '寶石項鍊', size: 1, scale: 2.5, cat: 'acc', color: '#38bdf8' },
    wand_star: { id: 'wand_star', name: '星星法杖', size: 1, scale: 2.7, cat: 'hold', color: '#ffe047' },

    dye_sakura: { id: 'dye_sakura', name: '櫻花粉染髮劑', size: 1, scale: 2.5, cat: 'dye', colorKey: 'sakura', color: '#ff8cb3' },
    dye_ocean:  { id: 'dye_ocean',  name: '海洋藍染髮劑', size: 1, scale: 2.5, cat: 'dye', colorKey: 'ocean',  color: '#4da6ff' },
    dye_forest: { id: 'dye_forest', name: '森林綠染髮劑', size: 1, scale: 2.5, cat: 'dye', colorKey: 'forest', color: '#5ec43b' },
    dye_starry: { id: 'dye_starry', name: '星空紫染髮劑', size: 1, scale: 2.5, cat: 'dye', colorKey: 'starry', color: '#b875ff' },
    dye_amber:  { id: 'dye_amber',  name: '琥珀金染髮劑', size: 1, scale: 2.5, cat: 'dye', colorKey: 'amber',  color: '#ffd924' },
    eye_berry:  { id: 'eye_berry',  name: '莓果美瞳',     size: 1, scale: 2.5, cat: 'eye', colorKey: 'berry',   color: '#d6336c' },
    eye_aqua:   { id: 'eye_aqua',   name: '碧海美瞳',     size: 1, scale: 2.5, cat: 'eye', colorKey: 'aqua',    color: '#0c8599' },
    eye_emerald:{ id: 'eye_emerald',name: '翡翠美瞳',     size: 1, scale: 2.5, cat: 'eye', colorKey: 'emerald', color: '#2b8a3e' },
    eye_violet: { id: 'eye_violet', name: '紫羅蘭美瞳',   size: 1, scale: 2.5, cat: 'eye', colorKey: 'violet',  color: '#6741d9' }
};

const ALL_ITEM_KEYS = Object.keys(ITEMS);
const TRADEABLE_KEYS = ALL_ITEM_KEYS.filter(k => !ITEMS[k].locked);
const FOOD_KEYS = TRADEABLE_KEYS.filter(k => ITEMS[k].cat === 'food');
const SEED_KEYS = ALL_ITEM_KEYS.filter(k => ITEMS[k].cat === 'seed');

class PixelAudioEngine {
    constructor() {
        this.ctx = null;
        this.muted = false;
        this.bgmEnabled = true;
        this.bgmTimer = null;
        this.bgmStep = 0;
        this.lastWarnTime = 0;
    }
    async ensureCtx() {
        try {
            if (!this.ctx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (AudioCtx) this.ctx = new AudioCtx();
            }
            if (this.ctx && this.ctx.state === 'suspended') {
                await this.ctx.resume();
            }
            return this.ctx;
        } catch (err) {
            return null;
        }
    }
    playTone(freq, dur, type = 'triangle', gainVal = 0.06, delay = 0) {
        if (this.muted || !this.ctx || this.ctx.state !== 'running') return;
        try {
            const now = this.ctx.currentTime + delay;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, now);
            gain.gain.setValueAtTime(gainVal, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(now);
            osc.stop(now + dur);
        } catch (err) {}
    }
    woodTap() { this.playTone(220, 0.06, 'triangle', 0.08); }
    doorClick() {
        this.playTone(180, 0.07, 'triangle', 0.09, 0);
        this.playTone(290, 0.09, 'triangle', 0.07, 0.06);
    }
    crystalChime() {
        this.playTone(880, 0.14, 'sine', 0.06, 0);
        this.playTone(1174.66, 0.18, 'triangle', 0.05, 0.07);
    }
    pickUp() {
        this.playTone(440, 0.07, 'square', 0.05, 0);
        this.playTone(660, 0.09, 'square', 0.05, 0.06);
    }
    eatCrunch() {
        this.playTone(320, 0.05, 'square', 0.06, 0);
        this.playTone(520, 0.06, 'triangle', 0.06, 0.05);
        this.playTone(760, 0.08, 'sine', 0.06, 0.1);
    }
    magicTrade() {
        [523.25, 659.25, 783.99, 1046.5].forEach((n, i) => this.playTone(n, 0.13, 'triangle', 0.07, i * 0.07));
    }
    sleepChime() {
        [587.33, 523.25, 440, 392].forEach((n, i) => this.playTone(n, 0.22, 'sine', 0.05, i * 0.14));
    }
    warningBeep() {
        const now = Date.now();
        if (now - this.lastWarnTime < 1500) return;
        this.lastWarnTime = now;
        this.playTone(880, 0.08, 'sawtooth', 0.04, 0);
        this.playTone(660, 0.08, 'sawtooth', 0.04, 0.09);
    }
    explosion() {
        this.playTone(140, 0.25, 'sawtooth', 0.12, 0);
        this.playTone(90, 0.35, 'square', 0.12, 0.08);
        this.playTone(55, 0.45, 'triangle', 0.14, 0.18);
    }
    async startBgm() {
        await this.ensureCtx();
        if (this.bgmTimer) return;
        const notes = [261.63, 329.63, 392.0, 523.25, 440.0, 392.0, 329.63, 293.66];
        const tick = () => {
            if (!this.bgmEnabled || this.muted || !this.ctx || this.ctx.state !== 'running') return;
            const freq = notes[this.bgmStep % notes.length];
            this.bgmStep++;
            this.playTone(freq, 0.42, 'sine', 0.02, 0);
        };
        tick();
        this.bgmTimer = setInterval(tick, 520);
    }
}
const audio = new PixelAudioEngine();

function showToast(msg) {
    const el = document.getElementById('toastBanner');
    el.textContent = msg;
    el.classList.remove('hidden');
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => el.classList.add('hidden'), 2300);
}

function drawSprite16(ctx, key, x, y, scale = 1, opt = {}) {
    if (!ctx || !key) return;
    const info = ITEMS[key];
    if (!info) return;
    const px = Math.round(x);
    const py = Math.round(y);
    const s = scale;
    const r = (gx, gy, gw, gh, col) => {
        ctx.fillStyle = col;
        ctx.fillRect(px + Math.round(gx * s), py + Math.round(gy * s), Math.ceil(gw * s), Math.ceil(gh * s));
    };
    const tod = TIME_OF_DAY[(opt.timeIdx ?? state.timeIdx ?? 0) % TIME_OF_DAY.length];

    if (info.interact === 'timeCycle' && key.startsWith('window')) {
        r(1, 1, 14, 14, '#5c2c12');
        r(2, 2, 12, 12, key === 'window_arc' ? '#f5c982' : '#fff5e4');
        r(3, 3, 10, 6, tod.sky);
        r(3, 9, 10, 4, tod.skyBot);
        if (tod.id === 'night') {
            r(4, 4, 1, 1, '#ffffff'); r(10, 5, 1, 1, '#ffffff'); r(6, 7, 1, 1, '#ffffff');
            r(9, 3.5, 3, 3, tod.sun); r(10, 4, 2, 2, tod.sky);
        } else {
            r(9, 4, 2.5, 2.5, tod.sun);
            r(3, 10, 10, 3, tod.hill);
            r(3, 11.5, 10, 1.5, tod.ground);
        }
        if (key === 'window_bay') {
            r(3, 12, 10, 2, '#f9a8d4'); r(4, 11, 2, 1, '#fde047'); r(9, 11, 2, 1, '#fb7185');
        }
        r(7.5, 2, 1, 12, '#8c4316');
        r(2, 7.5, 12, 1, '#8c4316');
        return;
    }

    if (key === 'door') {
        r(2, 0, 12, 16, '#5c2c12');
        r(3, 1, 10, 15, '#fff5e4');
        if (opt.isOpen) {
            r(4, 2, 8, 9, tod.sky);
            r(4, 11, 8, 2, tod.skyBot);
            if (tod.id === 'night') {
                r(5, 3, 1, 1, '#ffffff'); r(9, 4, 1, 1, '#ffffff');
                r(8, 2.5, 2.5, 2.5, tod.sun);
            } else {
                r(8.5, 3, 2.2, 2.2, tod.sun);
                r(5, 5, 3, 1.2, '#ffffff');
            }
            r(4, 11, 8, 3, tod.hill);
            r(4, 13, 8, 3, tod.ground);
            r(6.5, 13, 3, 3, '#fde68a');
            r(11, 1, 3, 15, '#c47b47');
            r(11, 1, 1, 15, '#8c4316');
        } else {
            r(4, 2, 8, 14, '#d48d56');
            r(5, 3, 6, 4, '#fff7ed');
            r(6, 4, 4, 2, tod.sky);
            r(5, 9, 6, 5, '#b8733b');
            r(9.5, 8, 1.5, 1.5, '#fde047');
        }
        return;
    }

    if (key === 'clock') {
        r(3, 2, 3, 3, '#8c4316'); r(10, 2, 3, 3, '#8c4316');
        r(3, 3, 10, 11, '#8c4316');
        r(4, 4, 8, 9, tod.id === 'night' ? '#312e81' : (tod.id === 'afternoon' ? '#ffedd5' : '#fffbeb'));
        r(7.5, 4.5, 1, 1, '#b45309'); r(7.5, 11.5, 1, 1, '#b45309');
        const col = tod.id === 'night' ? '#fde047' : '#5c2c12';
        r(7.5, 8, 1, 1, '#ef4444');
        if (tod.id === 'morning') { r(7.5, 5.5, 1, 3, col); r(5, 8, 3, 1, col); }
        else if (tod.id === 'noon') { r(7.5, 5, 1, 3.5, col); }
        else if (tod.id === 'afternoon') { r(7.5, 8, 3, 1, col); r(7.5, 5.5, 1, 3, col); }
        else { r(5, 7, 3, 1, col); r(7.5, 8, 1, 2.5, col); }
        return;
    }

    if (key === 'painting_cat') {
        r(2, 3, 12, 10, '#8c4316'); r(3, 4, 10, 8, '#fef9c3');
        r(5, 7, 6, 4, '#f59e0b'); r(4, 6, 2, 2, '#f59e0b'); r(9, 6, 2, 2, '#f59e0b');
        r(5, 8, 1, 1, '#3a1f0d'); r(8, 8, 1, 1, '#3a1f0d');
        r(10, 5, 1.5, 1, '#60a5fa');
        return;
    }
    if (key === 'painting_star') {
        r(2, 3, 12, 10, '#f5c982'); r(3, 4, 10, 8, '#4338ca');
        r(4, 5, 1, 1, '#fef08a'); r(10, 5, 1.5, 1.5, '#fde047');
        r(6, 8, 4, 3, '#fdf2f8'); r(6, 5.5, 1.2, 3, '#fdf2f8'); r(8.8, 5.5, 1.2, 3, '#fdf2f8');
        r(7, 9, 1, 1, '#fb7185');
        return;
    }
    if (key === 'painting_flower') {
        r(2, 3, 12, 10, '#8c4316'); r(3, 4, 10, 8, '#bbf7d0');
        r(7.5, 8, 1, 4, '#16a34a');
        r(6, 5, 4, 4, '#facc15'); r(7, 6, 2, 2, '#92400e');
        r(4, 9, 2, 2, '#f472b6'); r(10, 9, 2, 2, '#60a5fa');
        return;
    }
    if (key === 'painting_cake') {
        r(2, 3, 12, 10, '#fb7185'); r(3, 4, 10, 8, '#fff1f2');
        r(5, 8, 6, 3, '#fde68a'); r(5, 7, 6, 2, '#f9a8d4');
        r(7, 5.5, 2, 2, '#e11d48');
        return;
    }

    if (key === 'rug_strawberry') {
        r(1, 3, 14, 10, '#fda4af'); r(2, 4, 12, 8, '#ffe4e6');
        r(6.5, 6, 3, 3, '#e11d48'); r(7, 5, 2, 1, '#22c55e');
        r(3, 5, 1, 1, '#fb7185'); r(12, 10, 1, 1, '#fb7185');
        return;
    }
    if (key === 'rug_cloud') {
        r(2, 5, 12, 7, '#7dd3fc'); r(4, 3, 8, 10, '#7dd3fc');
        r(3, 6, 10, 5, '#f0f9ff'); r(5, 4, 6, 8, '#f0f9ff');
        return;
    }
    if (key === 'rug_checker') {
        r(1, 3, 14, 10, '#b45309');
        for (let gy = 0; gy < 4; gy++) {
            for (let gx = 0; gx < 6; gx++) {
                r(2 + gx * 2, 4 + gy * 2, 2, 2, (gx + gy) % 2 === 0 ? '#fef3c7' : '#fcd34d');
            }
        }
        return;
    }
    if (key === 'rug_bear') {
        r(3, 3, 10, 10, '#c08552'); r(2, 5, 12, 6, '#c08552');
        r(3, 2, 3, 2, '#c08552'); r(10, 2, 3, 2, '#c08552');
        r(5, 7, 6, 4, '#f3d5b5'); r(7, 8, 2, 1, '#582f0e');
        r(5.5, 6, 1, 1, '#3a1f0d'); r(9.5, 6, 1, 1, '#3a1f0d');
        return;
    }

    if (key === 'tv_stand') {
        r(1, 6, 14, 8, '#5c2c12');
        r(2, 7, 12, 2, '#f5d0a9');
        r(2, 9, 12, 4, '#d49a6a');
        r(3, 10, 4, 2, '#fff5e4'); r(9, 10, 4, 2, '#fff5e4');
        r(2, 14, 2, 2, '#5c2c12'); r(12, 14, 2, 2, '#5c2c12');
        return;
    }

    if (key === 'tv') {
        r(2, 3, 12, 10, '#5c2c12');
        r(3, 4, 10, 8, '#f9a8d4');
        r(4, 5, 7, 6, opt.isOn ? '#7dd3fc' : '#334155');
        if (opt.isOn) { r(5, 6, 2, 2, '#fef08a'); r(8, 8, 2, 2, '#fdf2f8'); }
        r(11.5, 6, 1, 1, '#fde047'); r(11.5, 8.5, 1, 1, '#ffffff');
        r(5, 1, 1, 2, '#64748b'); r(10, 1, 1, 2, '#64748b');
        r(4, 13, 2, 2, '#5c2c12'); r(10, 13, 2, 2, '#5c2c12');
        return;
    }

    if (key === 'bookshelf') {
        r(2, 1, 12, 14, '#5c2c12');
        r(3, 2, 10, 12, '#c4834b');
        r(3, 5, 10, 1, '#5c2c12'); r(3, 9, 10, 1, '#5c2c12');
        r(4, 2, 2, 3, '#f43f5e'); r(6, 2.5, 2, 2.5, '#60a5fa'); r(9, 2, 3, 3, '#fde047');
        r(4, 6, 2, 3, '#a78bfa'); r(7, 6, 2, 3, '#34d399'); r(9, 6.5, 3, 2.5, '#fb923c');
        r(4, 10, 3, 4, '#f9a8d4'); r(8, 10.5, 4, 3.5, '#7dd3fc');
        return;
    }
    if (key === 'book_magic' || key === 'book_picture') {
        r(3, 4, 10, 9, '#3a1f0d');
        r(4, 5, 8, 7, info.color);
        r(5, 11, 7, 1.5, '#fffbeb');
        r(7, 7, 2, 2, key === 'book_magic' ? '#fde047' : '#ffffff');
        return;
    }

    if (key === 'easel') {
        r(4, 11, 1.5, 5, '#8c4316'); r(10.5, 11, 1.5, 5, '#8c4316'); r(7.2, 2, 1.5, 13, '#8c4316');
        r(3, 3, 10, 8, '#5c2c12');
        r(4, 4, 8, 6, '#fffbeb');
        r(5, 5, 3, 3, '#7dd3fc'); r(8, 6, 3, 2, '#f9a8d4'); r(5, 8, 6, 1, '#86efac');
        return;
    }

    if (key === 'crystal') {
        const cObj = CRYSTAL_COLORS[(opt.colorIdx || 0) % CRYSTAL_COLORS.length];
        r(4, 11, 8, 3, '#5c2c12'); r(5, 12, 6, 1, '#fde047');
        r(4, 4, 8, 7, cObj.main); r(3, 5, 10, 5, cObj.main); r(5, 3, 6, 9, cObj.main);
        r(5, 5, 2, 2, cObj.hi); r(9, 8, 1, 1, cObj.hi);
        return;
    }

    if (key === 'doghouse') {
        r(2, 6, 12, 8, '#ff9ebb');
        r(3, 4, 10, 3, '#ff9ebb');
        r(5, 3, 6, 2, '#fff5f7');
        r(5, 8, 6, 6, '#4a1d2c');
        r(6, 7, 4, 2, '#4a1d2c');
        r(2, 13, 12, 2, '#fde2e4');
        r(6, 2, 1.5, 2, '#ff9ebb'); r(8.5, 2, 1.5, 2, '#ff9ebb');
        return;
    }

    if (info.cat === 'planter') {
        r(3, 9, 10, 6, '#3a1f0d'); r(4, 10, 8, 4, info.color || '#b5591f'); r(5, 7, 6, 3, '#4eb835');
        if (key === 'pot_bear') { r(5, 9, 2, 2, '#3a1f0d'); r(9, 9, 2, 2, '#3a1f0d'); }
        if (key === 'pot_cat')  { r(4, 8, 2, 2, '#ffffff'); r(10, 8, 2, 2, '#ffffff'); }
        return;
    }

    if (info.cat === 'seed') {
        r(4, 5, 8, 8, '#3a1f0d'); r(5, 6, 6, 6, '#f5c982');
        r(7, 4, 2, 2, info.color || '#4eb835'); r(6, 8, 4, 3, info.color || '#4eb835');
        return;
    }
    if (info.cat === 'dye') {
        r(6, 2, 4, 2, '#8c4316'); r(4, 4, 8, 10, '#3a1f0d');
        r(5, 5, 6, 8, info.color || '#ff8cb3'); r(6, 6, 2, 3, '#ffffff');
        return;
    }
    if (info.cat === 'eye') {
        r(2, 5, 12, 6, '#3a1f0d'); r(3, 6, 10, 4, '#ffffff');
        r(6, 6, 4, 4, info.color || '#1b66c9'); r(7, 7, 2, 2, '#ffffff');
        return;
    }

    if (key === 'bed') {
        r(1, 3, 2, 12, '#5c2c12'); r(13, 4, 2, 11, '#5c2c12');
        r(2, 4, 12, 3, '#a45a2a'); r(3, 5, 10, 1.5, '#d49a6a');
        r(2, 12, 12, 2, '#8c4316');
        r(2, 14, 2, 1.5, '#3a1f0d'); r(12, 14, 2, 1.5, '#3a1f0d');
        r(3, 6.5, 4.5, 3, '#fff7ed'); r(3.5, 7, 3.5, 2, '#ffccd5');
        r(7, 6.5, 6.5, 6, '#ff7597');
        r(7, 6.5, 6.5, 1.5, '#ffe4e6');
        r(9, 8.5, 1.5, 1.5, '#e11d48'); r(11.5, 9.5, 1.5, 1.5, '#e11d48');
        return;
    }
    if (key === 'sofa') {
        r(1, 5, 14, 9, '#9f1239'); r(2, 6, 12, 7, '#fda4af');
        r(3, 9, 10, 3, '#ffe4e6'); r(2, 13, 2, 2, '#5c2c12'); r(12, 13, 2, 2, '#5c2c12');
        return;
    }
    if (key === 'chair') {
        r(4, 3, 8, 11, '#5c2c12'); r(5, 4, 6, 4, '#f5d0a9');
        r(4, 8, 8, 3, '#e09f5a'); r(5, 11, 2, 3, '#6e3512'); r(9, 11, 2, 3, '#6e3512');
        return;
    }
    if (key === 'lamp') {
        r(4, 3, 8, 5, opt.isOn ? '#fef08a' : '#f9a8d4'); r(7, 8, 2, 4, '#b5591f'); r(5, 12, 6, 2, '#5c2c12');
        return;
    }
    if (key === 'fan') {
        r(7, 8, 2, 6, '#475569'); r(5, 13, 6, 2, '#1e293b'); r(3, 3, 10, 6, '#67e8f9');
        r(opt.spin ? 4 : 6, 5, opt.spin ? 8 : 4, 2, '#ffffff');
        return;
    }

    if (info.cat === 'dress') {
        if (key === 'dress_school_jk') {
            r(4, 3, 8, 6, '#ffffff'); r(4, 3, 8, 2, '#1e3a8a'); r(7, 5, 2, 2, '#ef4444');
            r(3, 9, 10, 5, '#1e3a8a'); r(3, 13, 10, 1, '#ffffff');
            return;
        }
        if (key === 'dress_school_blazer') {
            r(4, 3, 8, 6, '#451a03'); r(6, 3, 4, 3, '#ffffff'); r(7, 5, 2, 2, '#e11d48');
            r(3, 9, 10, 5, '#991b1b'); r(3, 12, 10, 1, '#fde68a');
            return;
        }
        r(6, 3, 4, 2, info.color); r(5, 5, 6, 3, info.color); r(3, 8, 10, 6, info.color);
        r(3, 13, 10, 1, info.trim || '#ffe047');
        return;
    }
    if (info.cat === 'shoes') {
        r(2, 8, 5, 5, info.color); r(9, 8, 5, 5, info.color);
        r(2, 13, 5, 1, info.sole || '#3a1f0d'); r(9, 13, 5, 1, info.sole || '#3a1f0d');
        if (info.accent) { r(3, 9, 2, 1.5, info.accent); r(10, 9, 2, 1.5, info.accent); }
        return;
    }
    if (key === 'hat_mini_crown') {
        r(4, 7, 8, 4, '#ffd924'); r(4, 5, 2, 2, '#ffd924'); r(7, 4, 2, 3, '#ffd924'); r(10, 5, 2, 2, '#ffd924');
        r(7, 8, 2, 2, '#ff85a1');
        return;
    }
    if (info.cat === 'hat') {
        r(2, 8, 12, 2, '#3a1f0d'); r(5, 4, 6, 4, info.color || '#f5b016'); r(6, 6, 4, 2, '#ffe047');
        return;
    }
    if (info.cat === 'earring') {
        r(5, 4, 2, 3, '#fde047'); r(9, 4, 2, 3, '#fde047');
        r(4, 7, 3, 3, info.color); r(9, 7, 3, 3, info.color);
        r(5, 6, 2, 1, info.leaf || '#22c55e'); r(10, 6, 2, 1, info.leaf || '#22c55e');
        return;
    }
    if (info.cat === 'hold') {
        r(4, 11, 2, 3, '#8c471c'); r(8, 7, 2, 3, '#8c471c'); r(8, 2, 6, 6, '#ffe047');
        return;
    }

    if (info.cat === 'pet') {
        const col = info.color || '#e09f3e';
        const hop = opt.hop || 0;
        r(3, 7 - hop, 10, 6, '#3a1f0d');
        r(4, 8 - hop, 8, 4, col);
        r(4, 3 - hop, 8, 5, col);
        r(4, 1 - hop, 2, 2, col); r(10, 1 - hop, 2, 2, col);
        if (opt.sleeping) {
            r(5.5, 5.5 - hop, 2, 1, '#3a1f0d'); r(8.5, 5.5 - hop, 2, 1, '#3a1f0d');
        } else {
            r(5.5, 5 - hop, 1.2, 1.2, '#111111'); r(9.5, 5 - hop, 1.2, 1.2, '#111111');
            r(5, 6.2 - hop, 1, 1, '#ff9ebb'); r(10, 6.2 - hop, 1, 1, '#ff9ebb');
        }
        return;
    }

    if (info.cat === 'food') {
        r(3, 6, 10, 7, '#3a1f0d'); r(4, 7, 8, 5, info.color || '#ff85a1'); r(6, 4, 4, 2, '#4eb835');
        return;
    }
    r(2, 4, 12, 10, '#3a1f0d'); r(3, 5, 10, 8, info.color || '#b5591f'); r(5, 7, 6, 3, '#ffe8a3');
}

function renderSpriteToCanvas(canvas, key, opt = {}) {
    if (!canvas) return;
    const c = canvas.getContext('2d');
    if (!c) return;
    c.imageSmoothingEnabled = false;
    c.clearRect(0, 0, canvas.width, canvas.height);
    if (!key || !ITEMS[key]) return;
    const scale = Math.max(1, Math.floor(Math.min(canvas.width, canvas.height) / 16));
    const ox = Math.floor((canvas.width - 16 * scale) / 2);
    const oy = Math.floor((canvas.height - 16 * scale) / 2);
    drawSprite16(c, key, ox, oy, scale, opt);
}

function drawPortrait48(ctx, player) {
    if (!ctx) return;
    ctx.imageSmoothingEnabled = false;
    ctx.clearRect(0, 0, 48, 48);
    const p = (x, y, w, h, col) => { ctx.fillStyle = col; ctx.fillRect(x, y, w, h); };
    const skin = SKIN_TONES[player.skinIdx] || SKIN_TONES[0];
    const hair = HAIR_COLORS[player.hairColorKey] || HAIR_COLORS.amber;
    const eyes = EYE_COLORS[player.eyeColorKey] || EYE_COLORS.blue;
    const dress = ITEMS[player.equipped.dress] || ITEMS.dress_school_jk;

    p(0, 0, 48, 48, '#9be0ff'); p(0, 35, 48, 13, '#7cd156');
    p(9, 6, 30, 32, hair.shade); p(10, 7, 28, 28, hair.main);
    p(11, 38, 26, 10, '#5c184e');
    if (dress.id === 'dress_school_jk') {
        p(12, 39, 24, 9, '#ffffff'); p(14, 39, 20, 4, '#1e3a8a'); p(22, 42, 4, 4, '#ef4444');
    } else {
        p(12, 39, 24, 9, dress.color);
    }
    p(15, 38, 18, 3, skin.main);
    if (player.equipped.necklace) p(22, 42, 4, 2, '#38bdf8');
    p(14, 14, 20, 22, skin.main); p(15, 35, 18, 2, skin.shade);

    if (player.equipped.earring && ITEMS[player.equipped.earring]) {
        const ear = ITEMS[player.equipped.earring];
        p(12, 26, 2, 3, ear.color); p(34, 26, 2, 3, ear.color);
        p(12, 25, 2, 1, ear.leaf || '#fde047'); p(34, 25, 2, 1, ear.leaf || '#fde047');
    }

    p(16, 22, 6, 5, '#3a1f0d'); p(26, 22, 6, 5, '#3a1f0d');
    p(17, 23, 4, 4, eyes.iris); p(27, 23, 4, 4, eyes.iris);
    p(17, 23, 2, 2, '#ffffff'); p(27, 23, 2, 2, '#ffffff');
    p(19, 25, 2, 2, eyes.hi); p(29, 25, 2, 2, eyes.hi);
    p(15, 28, 3, 2, '#ff8da1'); p(30, 28, 3, 2, '#ff8da1'); p(22, 31, 4, 2, '#d94e67');
    p(14, 10, 20, 8, hair.main); p(16, 11, 4, 6, hair.hi); p(26, 11, 4, 6, hair.hi);

    if (player.equipped.hat === 'hat_mini_crown') {
        p(25, 7, 9, 4, '#ffd924'); p(25, 5, 2, 2, '#ffd924'); p(28.5, 4, 2, 3, '#ffd924'); p(32, 5, 2, 2, '#ffd924');
        p(28.5, 8, 2, 2, '#ff85a1');
    } else if (player.equipped.hat === 'hat_crown') {
        p(15, 8, 18, 3, '#2d7a19'); p(17, 6, 4, 3, '#e63926'); p(22, 5, 4, 3, '#ffe047'); p(27, 6, 4, 3, '#e63926');
    } else if (player.equipped.hat === 'hat_straw') {
        p(8, 9, 32, 3, '#3a1f0d'); p(14, 5, 20, 4, '#f5b016');
    }
}

function drawPlayerChar(ctx, cx, cy, scale, player, walkPhase = 0, isCarrying = false) {
    if (!ctx) return;
    const s = scale;
    const skin = SKIN_TONES[player.skinIdx] || SKIN_TONES[0];
    const hair = HAIR_COLORS[player.hairColorKey] || HAIR_COLORS.amber;
    const eyes = EYE_COLORS[player.eyeColorKey] || EYE_COLORS.blue;
    const dress = ITEMS[player.equipped.dress] || ITEMS.dress_school_jk;
    const shoes = ITEMS[player.equipped.shoes] || ITEMS.shoes_cute_boots;
    const isSleep = player.pose === 'sleep';
    const isSit = player.pose === 'sit';
    const bob = (!isSleep && !isSit && walkPhase > 0) ? Math.abs(Math.sin(walkPhase)) * 2 * s : 0;
    const legSwing = (!isSleep && !isSit && walkPhase > 0) ? Math.sin(walkPhase) * 2.5 * s : 0;
    const bx = Math.round(cx);
    const by = Math.round(cy - bob);
    const p = (dx, dy, dw, dh, col) => {
        ctx.fillStyle = col;
        ctx.fillRect(Math.round(bx + dx * s), Math.round(by + dy * s), Math.ceil(dw * s), Math.ceil(dh * s));
    };

    ctx.fillStyle = 'rgba(58, 31, 13, 0.3)';
    ctx.fillRect(Math.round(bx - 8 * s), Math.round(cy - 1 * s), Math.ceil(16 * s), Math.ceil(3 * s));
    if (isSleep) {
        p(-10, -6, 20, 5, dress.color); p(-14, -8, 7, 7, skin.main); p(-15, -9, 8, 4, hair.main);
        return;
    }
    const bodyW = player.bodyType === 'masc' ? 10 : 8;
    p(-3, -6 + legSwing / s, 2.5, 5, skin.main); p(0.5, -6 - legSwing / s, 2.5, 5, skin.main);
    p(-3.5, -2.5 + legSwing / s, 3.2, 2.5, shoes.color || '#6e3512');
    p(0.5, -2.5 - legSwing / s, 3.2, 2.5, shoes.color || '#6e3512');
    if (shoes.accent) { p(-2.5, -2 + legSwing / s, 1.5, 1, shoes.accent); p(1.5, -2 - legSwing / s, 1.5, 1, shoes.accent); }

    if (dress.id === 'dress_school_jk') {
        p(-bodyW / 2, -14, bodyW, 5, '#ffffff');
        p(-bodyW / 2, -14, bodyW, 1.8, '#1e3a8a');
        p(-1, -12, 2, 2, '#ef4444');
        p(-bodyW / 2 - 0.5, -9, bodyW + 1, 4, '#1e3a8a');
    } else {
        p(-bodyW / 2, -14, bodyW, 9, dress.color);
        p(-bodyW / 2, -6, bodyW, 1.5, dress.trim || '#ffe047');
    }

    if (player.equipped.bracelet) p(-bodyW / 2 - 2, -10, 2, 2, '#f472b6');
    if (isCarrying) {
        p(-6.5, -18, 2.5, 5, skin.main); p(4, -18, 2.5, 5, skin.main);
    } else {
        p(-6, -14, 2.5, 5, skin.main); p(3.5, -14, 2.5, 5, skin.main);
        if (player.equipped.hold === 'wand_star') {
            p(6.5, -21, 1.2, 11, '#8c471c'); p(5, -24, 4, 4, '#ffe047');
        }
    }
    p(-5.5, -23, 11, 9, skin.main); p(-6, -25, 12, 4, hair.main);
    if (player.hairStyle === 'long_wave' || player.hairStyle === 'braid') {
        p(-6.5, -22, 2, 9, hair.main); p(4.5, -22, 2, 9, hair.main);
    } else if (player.hairStyle === 'twintail') {
        p(-9, -23, 3, 8, hair.main); p(6, -23, 3, 8, hair.main);
    } else if (player.hairStyle === 'bun') {
        p(-3, -28, 6, 3, hair.main);
    }
    if (player.equipped.earring && ITEMS[player.equipped.earring]) {
        const ear = ITEMS[player.equipped.earring];
        p(-6.5, -18, 1.5, 2, ear.color); p(5, -18, 1.5, 2, ear.color);
    }
    p(-3, -19, 2, 2.5, eyes.iris); p(1, -19, 2, 2.5, eyes.iris);
    p(-3, -19, 1, 1, '#ffffff'); p(1, -19, 1, 1, '#ffffff');

    if (player.equipped.hat === 'hat_mini_crown') {
        p(1, -27, 5, 2.5, '#ffd924'); p(3, -28.5, 1.5, 1.5, '#ff85a1');
    } else if (player.equipped.hat === 'hat_crown') {
        p(-4.5, -26, 9, 2, '#3d9926'); p(-1, -28.5, 2, 2, '#ffe047');
    } else if (player.equipped.hat === 'hat_straw') {
        p(-8, -25, 16, 2, '#f5b016'); p(-4, -28, 8, 3, '#e08b44');
    }
}

let uidCounter = 1;
const genUid = () => 'it_' + (uidCounter++);

const state = {
    timeIdx: 0,
    zoom: 1.0,
    camera: { x: 0, y: 0 },
    hunger: 80,
    player: {
        x: 420, y: 365, tx: 420, ty: 365,
        walkPhase: 0, pose: 'stand', bodyType: 'fem',
        skinIdx: 0, hairStyle: 'long_wave', hairColorKey: 'amber', eyeColorKey: 'blue',
        equipped: {
            hat: 'hat_mini_crown',
            earring: 'ear_cherry',
            dress: 'dress_school_jk',
            shoes: 'shoes_cute_boots',
            hold: 'wand_star',
            bracelet: null,
            necklace: null
        }
    },
    wardrobeStock: [
        'dress_school_blazer', 'dress_pink', 'shoes_ribbon_sandal', 'shoes_runner',
        'ear_star', 'ear_pearl', 'hat_straw', 'dye_sakura', 'eye_berry'
    ],
    roomItems: [],
    carried: null,
    chestOfferId: 'cake',
    particles: [],
    tradeLightTimer: 0,
    isExploded: false,
    wardrobeTab: 'all',
    catalogTab: 'all',
    catalogQuery: ''
};

function saveGame(label = '已存檔') {
    try {
        localStorage.setItem(SAVE_KEY, JSON.stringify({
            uidCounter,
            timeIdx: state.timeIdx,
            hunger: state.hunger,
            chestOfferId: state.chestOfferId,
            wardrobeStock: state.wardrobeStock,
            roomItems: state.roomItems,
            carried: state.carried,
            player: state.player,
            audio: { muted: audio.muted, bgmEnabled: audio.bgmEnabled }
        }));
        const badge = document.getElementById('saveBadge');
        if (badge) badge.textContent = label;
    } catch (e) {}
}

function loadGame() {
    try {
        const raw = localStorage.getItem(SAVE_KEY);
        if (!raw) return false;
        const d = JSON.parse(raw);
        if (!Array.isArray(d.roomItems) || !d.player) return false;
        uidCounter = Math.max(uidCounter, Number(d.uidCounter) || 1);
        state.timeIdx = Number(d.timeIdx) || 0;
        state.hunger = typeof d.hunger === 'number' ? d.hunger : 80;
        state.chestOfferId = ITEMS[d.chestOfferId] ? d.chestOfferId : 'cake';
        state.wardrobeStock = Array.isArray(d.wardrobeStock) ? d.wardrobeStock.filter(k => ITEMS[k]) : [];
        state.roomItems = d.roomItems.filter(it => ITEMS[it.itemId]).map(it => ({
            ...it, roamTimer: Math.random() * 140 + 60, roamTx: it.x, roamTy: it.y, petState: 'roam'
        }));
        state.carried = (d.carried && ITEMS[d.carried.itemId]) ? d.carried : null;
        Object.assign(state.player, d.player);
        state.player.equipped = Object.assign(
            { hat: null, earring: null, dress: null, shoes: null, hold: null, bracelet: null, necklace: null },
            d.player.equipped || {}
        );
        if (d.audio) { audio.muted = !!d.audio.muted; audio.bgmEnabled = d.audio.bgmEnabled !== false; }
        return true;
    } catch (e) { return false; }
}

function initGame(fromLoad = false) {
    state.isExploded = false;
    if (fromLoad && loadGame()) { syncAllHUD(); checkSpaceLimit(); return; }
    try { localStorage.removeItem(SAVE_KEY); } catch (e) {}
    state.timeIdx = 0;
    state.hunger = 80;
    state.carried = null;
    state.player.pose = 'stand';
    state.player.x = 420; state.player.y = 365; state.player.tx = 420; state.player.ty = 365;
    state.player.bodyType = 'fem'; state.player.skinIdx = 0; state.player.hairStyle = 'long_wave';
    state.player.hairColorKey = 'amber'; state.player.eyeColorKey = 'blue';
    state.player.equipped = {
        hat: 'hat_mini_crown', earring: 'ear_cherry', dress: 'dress_school_jk',
        shoes: 'shoes_cute_boots', hold: 'wand_star', bracelet: null, necklace: null
    };
    state.wardrobeStock = [
        'dress_school_blazer', 'dress_pink', 'shoes_ribbon_sandal', 'shoes_runner',
        'ear_star', 'ear_pearl', 'hat_straw', 'dye_sakura', 'eye_berry'
    ];

    state.roomItems = [
        { uid: genUid(), itemId: 'door',            x: 165, y: 176, isOpen: false },
        { uid: genUid(), itemId: 'window',          x: 315, y: 130 },
        { uid: genUid(), itemId: 'clock',           x: 425, y: 112 },
        { uid: genUid(), itemId: 'painting_cat',    x: 525, y: 122 },
        { uid: genUid(), itemId: 'painting_star',   x: 615, y: 122 },
        { uid: genUid(), itemId: 'painting_flower', x: 705, y: 122 },
        { uid: genUid(), itemId: 'painting_cake',   x: 795, y: 122 },

        { uid: genUid(), itemId: 'rug_strawberry', x: 510, y: 360 },
        { uid: genUid(), itemId: 'rug_cloud',      x: 240, y: 455 },
        { uid: genUid(), itemId: 'rug_checker',    x: 760, y: 455 },
        { uid: genUid(), itemId: 'rug_bear',       x: 510, y: 475 },

        { uid: genUid(), itemId: 'tv_stand',    x: 660, y: 265 },
        { uid: genUid(), itemId: 'tv',          x: 660, y: 230, isOn: true },
        { uid: genUid(), itemId: 'crystal',     x: 715, y: 234, colorIdx: 0 },
        { uid: genUid(), itemId: 'book_magic',  x: 605, y: 238 },
        { uid: genUid(), itemId: 'bookshelf',   x: 840, y: 255 },
        { uid: genUid(), itemId: 'easel',       x: 880, y: 365 },
        { uid: genUid(), itemId: 'pot_wood',    x: 265, y: 250, planted: null },
        { uid: genUid(), itemId: 'pot_bear',    x: 340, y: 250, planted: null },
        { uid: genUid(), itemId: 'pot_cat',     x: 415, y: 250, planted: null },
        { uid: genUid(), itemId: 'bed',         x: 885, y: 455 },
        { uid: genUid(), itemId: 'doghouse',    x: 155, y: 450 },

        { uid: genUid(), itemId: 'dog',    x: 230, y: 465, roamTx: 230, roamTy: 465, roamTimer: 80, petState: 'roam' },
        { uid: genUid(), itemId: 'cat',    x: 360, y: 470, roamTx: 360, roamTy: 470, roamTimer: 110, petState: 'roam' },
        { uid: genUid(), itemId: 'rabbit', x: 525, y: 470, roamTx: 525, roamTy: 470, roamTimer: 95, petState: 'roam' },
        { uid: genUid(), itemId: 'cake',   x: 225, y: 340 }
    ];

    rerollChestOffer();
    syncAllHUD();
    checkSpaceLimit();
    saveGame('已存檔');
}

function calcTotalSpace() {
    let total = 0;
    for (const it of state.roomItems) {
        const info = ITEMS[it.itemId];
        if (info && !info.locked) total += info.size;
        if (it.planted && ITEMS[it.planted.seedId]) total += ITEMS[it.planted.seedId].size;
    }
    for (const id of state.wardrobeStock) { if (ITEMS[id]) total += ITEMS[id].size; }
    const eq = state.player.equipped;
    ['hat', 'earring', 'dress', 'shoes', 'hold', 'bracelet', 'necklace'].forEach(k => {
        if (eq[k] && ITEMS[eq[k]]) total += ITEMS[eq[k]].size;
    });
    if (state.carried && ITEMS[state.carried.itemId]) total += ITEMS[state.carried.itemId].size;
    return total;
}

function rerollChestOffer() {
    const pool = state.hunger <= LOW_HUNGER ? FOOD_KEYS : TRADEABLE_KEYS;
    let next = pool[Math.floor(Math.random() * pool.length)];
    if (next === state.chestOfferId && pool.length > 1) {
        next = pool[(pool.indexOf(next) + 1) % pool.length];
    }
    state.chestOfferId = next;
    updateChestModalUI();
    renderCatalogGrid();
}

function checkSpaceLimit() {
    const used = calcTotalSpace();
    const danger = document.getElementById('dangerFrame');
    const urgent = document.getElementById('urgentGuideBar');
    const stage = document.getElementById('cabinStage');
    if (used > MAX_SPACE) { triggerRoomExplosion(); return; }
    if (used >= WARN_SPACE) {
        danger.classList.remove('hidden'); urgent.classList.remove('hidden');
        stage.classList.add('sdv-shake'); audio.warningBeep();
    } else {
        danger.classList.add('hidden'); urgent.classList.add('hidden');
        stage.classList.remove('sdv-shake');
    }
}

function triggerRoomExplosion() {
    state.isExploded = true;
    audio.explosion();
    for (let i = 0; i < 110; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 1.2 + Math.random() * 4.5;
        state.particles.push({
            x: 510, y: 340, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 2,
            size: 5, color: ['#e63926', '#ff8c24', '#ffe047', '#ffffff'][i % 4], life: 60
        });
    }
    state.roomItems = state.roomItems.filter(it => ITEMS[it.itemId]?.locked).map(it => ({ ...it, planted: null }));
    state.wardrobeStock = [];
    state.carried = null;
    state.player.equipped = { hat: null, earring: null, dress: null, shoes: null, hold: null, bracelet: null, necklace: null };
    try { localStorage.removeItem(SAVE_KEY); } catch (e) {}
    closeModals(); syncAllHUD();
    setTimeout(() => {
        renderSpriteToCanvas(document.getElementById('boomIconCanvas'), 'scarecrow');
        document.getElementById('boomModal').classList.remove('hidden');
    }, 750);
}

function canTradeCarriedItem() {
    if (!state.carried) return { ok: false, reason: '先選擇要交換的物品' };
    const info = ITEMS[state.carried.itemId];
    if (!info) return { ok: false, reason: '無效物品' };
    if (state.hunger <= LOW_HUNGER && info.cat === 'food') {
        return { ok: false, reason: '飢餓值過低 (<=30)，不能把食物換掉！' };
    }
    return { ok: true, reason: '' };
}

function executeTrade() {
    const check = canTradeCarriedItem();
    if (!check.ok) { showToast(check.reason); return; }
    const offerId = state.chestOfferId;
    const offerInfo = ITEMS[offerId];
    state.carried = null;
    state.tradeLightTimer = 45;
    state.hunger = Math.max(0, state.hunger - 2);
    audio.magicTrade();
    for (let i = 0; i < 50; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 1 + Math.random() * 3.5;
        state.particles.push({
            x: 510, y: 340, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 1.5,
            size: 4, color: ['#ffe047', '#ff9ebb', '#4da6ff', '#5ec43b'][i % 4], life: 45
        });
    }
    if (['dress', 'shoes', 'hat', 'earring', 'acc', 'hold', 'dye', 'eye'].includes(offerInfo.cat)) {
        state.wardrobeStock.push(offerId);
    } else {
        const isWall = !!offerInfo.wall;
        const rx = Math.round(160 + Math.random() * 680);
        const ry = isWall ? (offerInfo.doorMount ? 176 : 122) : Math.round(255 + Math.random() * 215);
        state.roomItems.push({
            uid: genUid(), itemId: offerId, x: rx, y: ry,
            roamTx: rx, roamTy: ry, roamTimer: 120, petState: 'roam',
            isOn: true, isOpen: false, colorIdx: 0
        });
    }
    closeModals(); rerollChestOffer(); syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
    showToast(`換到 ${offerInfo.name}！`);
}

const gameCanvas = document.getElementById('gameCanvas');
const ctx = gameCanvas.getContext('2d');

let pointerDownUid = null;
let pointerDownClient = { x: 0, y: 0 };
let pressTimer = null;
let isDragging = false;
let dragItemUid = null;
let currentItemUid = null;
let pendingConsume = null;
let lastTapUid = null;
let lastTapTime = 0;
let singleTapTimer = null;
const DOUBLE_TAP_WINDOW_MS = 320;

function hasDesignedInteraction(item, info) {
    return Boolean(item && info && (info.interact || info.cat === 'planter'));
}

function cycleTimeOfDay() {
    state.timeIdx = (state.timeIdx + 1) % TIME_OF_DAY.length;
    audio.magicTrade();
    showToast('全屋時段切換為：' + TIME_OF_DAY[state.timeIdx].name);
    saveGame('已存檔');
}

function triggerSingleItemInteraction(item) {
    const info = ITEMS[item.itemId];
    if (!info) return;
    if (info.interact === 'timeCycle') {
        cycleTimeOfDay();
    } else if (info.interact === 'doorToggle') {
        item.isOpen = !item.isOpen;
        audio.doorClick();
        showToast(item.isOpen ? '門打開了（看得到外面，但不能走出去喔）' : '門關上了');
        saveGame('已存檔');
    } else if (info.interact === 'crystalColor') {
        item.colorIdx = ((item.colorIdx || 0) + 1) % CRYSTAL_COLORS.length;
        audio.crystalChime();
        showToast('水晶球變換了夢幻光色！');
        saveGame('已存檔');
    } else if (info.cat === 'planter') {
        handlePlanterClick(item);
    } else if (info.interact === 'sleep') {
        state.player.x = item.x; state.player.y = item.y + 8;
        state.player.tx = item.x; state.player.ty = item.y + 8;
        state.player.pose = 'sleep';
        audio.sleepChime();
        showToast('躺上小木床休息中 (連點開物品卡)');
    } else if (info.interact === 'sit') {
        state.player.x = item.x; state.player.y = item.y + 8;
        state.player.tx = item.x; state.player.ty = item.y + 8;
        state.player.pose = 'sit';
        audio.woodTap();
        showToast('坐在' + info.name + '上休息');
    } else if (info.interact === 'toggle') {
        item.isOn = !item.isOn;
        audio.woodTap();
        showToast(info.name + (item.isOn ? '：開啟' : '：關閉'));
        saveGame('已存檔');
    }
}

function getVisibleWorldSize() {
    const rect = gameCanvas.getBoundingClientRect();
    const safeW = Math.max(260, rect.width || window.innerWidth || 640);
    const safeH = Math.max(200, rect.height || window.innerHeight * 0.65 || 400);
    const aspect = safeW / safeH;
    const baseH = 440 / state.zoom;
    const baseW = Math.min(WORLD_W, Math.max(380, baseH * aspect));
    const finalH = Math.min(WORLD_H, Math.max(240, baseW / aspect));
    return { vw: baseW, vh: finalH };
}

function resizeLogicalCanvas() {
    const { vw, vh } = getVisibleWorldSize();
    const tw = Math.max(260, Math.round(vw));
    const th = Math.max(200, Math.round(vh));
    if (gameCanvas.width !== tw) gameCanvas.width = tw;
    if (gameCanvas.height !== th) gameCanvas.height = th;
}

function toWorldCoords(clientX, clientY) {
    const rect = gameCanvas.getBoundingClientRect();
    const { vw, vh } = getVisibleWorldSize();
    const nx = (clientX - rect.left) / Math.max(1, rect.width);
    const ny = (clientY - rect.top) / Math.max(1, rect.height);
    return { x: state.camera.x + nx * vw, y: state.camera.y + ny * vh };
}

function drawCabinBackground(time) {
    ctx.fillStyle = '#c4763b';
    ctx.fillRect(0, 0, WORLD_W, WALL_H);
    for (let y = 0; y < WALL_H; y += 16) {
        ctx.fillStyle = (y % 32 === 0) ? '#d6894b' : '#c27438';
        ctx.fillRect(0, y, WORLD_W, 14);
        ctx.fillStyle = '#854217';
        ctx.fillRect(0, y + 14, WORLD_W, 2);
    }
    ctx.fillStyle = '#6e3512';
    ctx.fillRect(0, WALL_H - 8, WORLD_W, 8);

    ctx.fillStyle = '#3a1f0d'; ctx.fillRect(42, 105, 72, 118);
    ctx.fillStyle = '#9e5220'; ctx.fillRect(46, 109, 64, 110);
    ctx.fillStyle = '#ffe047'; ctx.fillRect(76, 162, 4, 8);

    const fx = 915, fy = 95;
    ctx.fillStyle = '#3a1f0d'; ctx.fillRect(fx, fy, 74, 125);
    ctx.fillStyle = '#b53b24'; ctx.fillRect(fx + 4, fy + 4, 66, 117);
    ctx.fillStyle = '#241107'; ctx.fillRect(fx + 16, fy + 70, 42, 48);
    const flicker = Math.floor(time * 0.012) % 3;
    ctx.fillStyle = '#ff6b1a'; ctx.fillRect(fx + 22, fy + 86 - flicker, 30, 26 + flicker);
    ctx.fillStyle = '#ffe047'; ctx.fillRect(fx + 28, fy + 92 + flicker, 18, 18 - flicker);
    ctx.fillStyle = 'rgba(255, 160, 60, 0.14)';
    ctx.fillRect(fx - 36, fy + 70, 115, 115);

    ctx.fillStyle = '#e8a86b';
    ctx.fillRect(0, WALL_H, WORLD_W, WORLD_H - WALL_H);
    for (let y = WALL_H; y < WORLD_H; y += 22) {
        ctx.fillStyle = '#b87439';
        ctx.fillRect(0, y, WORLD_W, 2);
    }

    const cx = 510, cy = 345;
    ctx.fillStyle = '#3a1f0d'; ctx.fillRect(cx - 28, cy - 18, 56, 42);
    ctx.fillStyle = '#b5591f'; ctx.fillRect(cx - 25, cy - 15, 50, 36);
    ctx.fillStyle = '#ffe047'; ctx.fillRect(cx - 5, cy - 4, 10, 10);
    const bob = Math.round(Math.sin(time * 0.008) * 3);
    ctx.fillStyle = '#ffe047'; ctx.fillRect(cx - 5, cy - 32 + bob, 10, 8);
}

function drawRoomItems(time) {
    const now = Date.now();
    const rugs = state.roomItems.filter(it => ITEMS[it.itemId]?.isRug);
    for (const item of rugs) {
        const info = ITEMS[item.itemId];
        const sc = info.scale || 5.0;
        const sizePx = 16 * sc;
        drawSprite16(ctx, item.itemId, item.x - sizePx / 2, item.y - sizePx / 2, sc);
    }

    const walls = state.roomItems.filter(it => ITEMS[it.itemId]?.wall);
    for (const item of walls) {
        const info = ITEMS[item.itemId];
        const sc = info.scale || 3.4;
        const sizePx = 16 * sc;
        drawSprite16(ctx, item.itemId, item.x - sizePx / 2, item.y - sizePx / 2, sc, {
            timeIdx: state.timeIdx,
            isOpen: !!item.isOpen
        });
        if (info.interact === 'timeCycle') {
            const tod = TIME_OF_DAY[state.timeIdx % TIME_OF_DAY.length];
            ctx.fillStyle = '#3a1f0d'; ctx.fillRect(item.x - 22, item.y - sizePx * 0.62, 44, 13);
            ctx.fillStyle = '#ffe8a3'; ctx.fillRect(item.x - 21, item.y - sizePx * 0.62 + 1, 42, 11);
            ctx.fillStyle = '#3a1f0d'; ctx.font = 'bold 9px monospace'; ctx.textAlign = 'center';
            ctx.fillText(tod.name, item.x, item.y - sizePx * 0.62 + 10);
        }
    }

    const normals = state.roomItems.filter(it => !ITEMS[it.itemId]?.isRug && !ITEMS[it.itemId]?.wall)
        .sort((a, b) => a.y - b.y);
    for (const item of normals) {
        const info = ITEMS[item.itemId];
        if (!info) continue;
        const sc = info.scale || 2.8;
        const sizePx = 16 * sc;
        const ix = Math.round(item.x);
        const iy = Math.round(item.y);

        ctx.fillStyle = 'rgba(58,31,13,0.22)';
        ctx.fillRect(Math.round(ix - sizePx * 0.4), Math.round(item.y + sizePx * 0.36), Math.round(sizePx * 0.8), 5);

        let cIdx = item.colorIdx || 0;
        if (item.itemId === 'crystal') {
            cIdx = (cIdx + Math.floor(time / 1200)) % CRYSTAL_COLORS.length;
            ctx.fillStyle = CRYSTAL_COLORS[cIdx].glow;
            ctx.beginPath(); ctx.arc(ix, iy - 2, 26, 0, Math.PI * 2); ctx.fill();
        }
        if (item.itemId === 'lamp' && item.isOn) {
            ctx.fillStyle = 'rgba(255,240,120,0.32)';
            ctx.fillRect(ix - 38, iy - 38, 76, 76);
        }

        const hop = (info.roam && item.petState === 'roam' && Math.hypot((item.roamTx || item.x) - item.x, (item.roamTy || item.y) - item.y) > 2)
            ? Math.abs(Math.sin(time * 0.015)) * 1.5 : 0;

        drawSprite16(ctx, item.itemId, ix - sizePx / 2, iy - sizePx / 2, sc, {
            isOn: !!item.isOn,
            spin: Math.floor(time * 0.015) % 2 === 0,
            timeIdx: state.timeIdx,
            colorIdx: cIdx,
            hop,
            sleeping: item.petState === 'sleep'
        });

        if (item.petState === 'sleep') {
            const zBob = Math.round(Math.sin(time * 0.005) * 3);
            ctx.fillStyle = '#3a1f0d'; ctx.fillRect(ix - 11, iy - 36 + zBob, 22, 11);
            ctx.fillStyle = '#fff5f7'; ctx.fillRect(ix - 10, iy - 35 + zBob, 20, 9);
            ctx.fillStyle = '#be185d'; ctx.font = 'bold 8px monospace'; ctx.textAlign = 'center';
            ctx.fillText('Zz', ix, iy - 27 + zBob);
        }

        if (info.cat === 'planter') {
            ctx.fillStyle = '#3a1f0d'; ctx.fillRect(ix - 20, iy + sizePx * 0.44, 40, 12);
            ctx.fillStyle = '#fbe3b5'; ctx.fillRect(ix - 19, iy + sizePx * 0.44 + 1, 38, 10);
            ctx.fillStyle = '#4a2008'; ctx.font = 'bold 9px monospace'; ctx.textAlign = 'center';
            ctx.fillText('不可賣', ix, iy + sizePx * 0.44 + 9);
            if (item.planted) {
                const elapsed = now - item.planted.plantedAt;
                const ratio = Math.min(1, elapsed / GROW_DURATION_MS);
                const fruitId = ITEMS[item.planted.seedId]?.fruitId;
                drawSprite16(ctx, ratio >= 1 ? fruitId : item.planted.seedId, ix - 16, iy - 44, 2.0);
                ctx.fillStyle = '#3a1f0d'; ctx.fillRect(ix - 24, iy - 54, 48, 8);
                ctx.fillStyle = ratio >= 1 ? '#63b846' : '#ffe047';
                ctx.fillRect(ix - 23, iy - 53, Math.round(46 * ratio), 6);
            }
        }
    }
}

function drawPlayerAndEffects(time) {
    const p = state.player;
    drawPlayerChar(ctx, p.x, p.y, 2.25, p, p.walkPhase, !!state.carried);
    if (state.carried) {
        const hover = Math.round(Math.sin(time * 0.008) * 2);
        drawSprite16(ctx, state.carried.itemId, p.x - 20, p.y - 98 + hover, 2.5, { isOn: true, timeIdx: state.timeIdx });
    }
    if (p.pose === 'sleep') {
        const zBob = Math.round(Math.sin(time * 0.006) * 6);
        ctx.fillStyle = '#3a1f0d'; ctx.fillRect(p.x - 16, p.y - 68 + zBob, 34, 16);
        ctx.fillStyle = '#fff5e4'; ctx.fillRect(p.x - 15, p.y - 67 + zBob, 32, 14);
        ctx.fillStyle = '#2563eb'; ctx.font = 'bold 11px monospace'; ctx.textAlign = 'center';
        ctx.fillText('Zzz', p.x + 1, p.y - 56 + zBob);
    }
    if (state.tradeLightTimer > 0) {
        ctx.save();
        ctx.globalAlpha = Math.min(0.85, state.tradeLightTimer / 45);
        ctx.fillStyle = '#fff59e';
        ctx.fillRect(490, 60, 40, 290);
        ctx.restore();
        state.tradeLightTimer--;
    }
    for (let i = state.particles.length - 1; i >= 0; i--) {
        const pt = state.particles[i];
        pt.x += pt.vx; pt.y += pt.vy; pt.vy += 0.1; pt.life--;
        ctx.fillStyle = pt.color;
        ctx.fillRect(Math.floor(pt.x), Math.floor(pt.y), pt.size, pt.size);
        if (pt.life <= 0) state.particles.splice(i, 1);
    }
}

function findItemAt(wx, wy) {
    const order = [
        ...state.roomItems.filter(it => ITEMS[it.itemId]?.isRug),
        ...state.roomItems.filter(it => ITEMS[it.itemId]?.wall),
        ...state.roomItems.filter(it => !ITEMS[it.itemId]?.isRug && !ITEMS[it.itemId]?.wall)
    ];
    for (let i = order.length - 1; i >= 0; i--) {
        const it = order[i];
        const r = (ITEMS[it.itemId]?.scale || 2.8) * 9.5;
        if (Math.abs(wx - it.x) <= r && Math.abs(wy - it.y) <= r) return it;
    }
    return null;
}

function carryRoomItemByUid(uid, openChestAfter = false) {
    const idx = state.roomItems.findIndex(x => x.uid === uid);
    if (idx === -1) return;
    const target = state.roomItems[idx];
    if (ITEMS[target.itemId]?.locked) { showToast('造型盆栽不可賣也不可攜帶喔！'); return; }
    if (state.carried) putCarriedBack();
    const [picked] = state.roomItems.splice(idx, 1);
    state.carried = { uid: picked.uid, itemId: picked.itemId, source: 'room', origX: picked.x, origY: picked.y };
    audio.pickUp(); closeModals(); syncAllHUD(); saveGame('已存檔');
    if (openChestAfter) openChest();
}

function putCarriedBack() {
    if (!state.carried) return;
    const c = state.carried;
    if (c.source === 'wardrobe') {
        state.wardrobeStock.push(c.itemId);
    } else {
        state.roomItems.push({
            uid: c.uid, itemId: c.itemId,
            x: c.origX || 450, y: c.origY || 380,
            isOn: true, isOpen: false, colorIdx: 0
        });
    }
    state.carried = null; audio.woodTap(); syncAllHUD(); saveGame('已存檔');
}

gameCanvas.addEventListener('pointerdown', (e) => {
    if (state.isExploded) return;
    audio.startBgm();
    pointerDownClient = { x: e.clientX, y: e.clientY };
    const pt = toWorldCoords(e.clientX, e.clientY);
    const hit = findItemAt(pt.x, pt.y);
    pointerDownUid = hit ? hit.uid : null;
    if (hit) {
        pressTimer = setTimeout(() => {
            if (!ITEMS[hit.itemId]?.locked) {
                isDragging = true; dragItemUid = hit.uid; audio.pickUp();
            }
        }, 400);
    }
});

window.addEventListener('pointermove', (e) => {
    if (pressTimer && Math.hypot(e.clientX - pointerDownClient.x, e.clientY - pointerDownClient.y) > 8) {
        clearTimeout(pressTimer); pressTimer = null;
    }
    if (!isDragging || !dragItemUid) return;
    const pt = toWorldCoords(e.clientX, e.clientY);
    const it = state.roomItems.find(x => x.uid === dragItemUid);
    if (!it) return;
    const info = ITEMS[it.itemId];
    if (info.wall) {
        it.x = Math.max(120, Math.min(890, pt.x));
        it.y = info.doorMount ? 176 : Math.max(85, Math.min(185, pt.y));
    } else {
        it.x = Math.max(55, Math.min(WORLD_W - 55, pt.x));
        it.y = Math.max(232, Math.min(WORLD_H - 35, pt.y));
        if (info.placeOnStand) {
            const stand = state.roomItems.find(s => ITEMS[s.itemId]?.isStand && Math.abs(s.x - it.x) <= 68 && Math.abs(s.y - it.y) <= 55);
            if (stand) it.y = stand.y - 32;
        }
        it.roamTx = it.x; it.roamTy = it.y; it.petState = 'roam';
    }
});

window.addEventListener('pointerup', (e) => {
    if (pressTimer) { clearTimeout(pressTimer); pressTimer = null; }
    if (isDragging) { isDragging = false; dragItemUid = null; audio.woodTap(); saveGame('已存檔'); return; }
    if (e.target !== gameCanvas || state.isExploded) return;
    const pt = toWorldCoords(e.clientX, e.clientY);

    if (pt.x >= 38 && pt.x <= 118 && pt.y >= 100 && pt.y <= 228) {
        state.player.pose = 'stand'; audio.woodTap(); openWardrobe(); return;
    }
    if (Math.hypot(pt.x - 510, pt.y - 345) <= 44) {
        state.player.pose = 'stand'; audio.woodTap(); openChest(); return;
    }
    if (pointerDownUid) {
        const it = state.roomItems.find(x => x.uid === pointerDownUid);
        pointerDownUid = null;
        if (!it) return;
        const now = Date.now();
        const isFastDouble = (lastTapUid === it.uid) && (now - lastTapTime <= DOUBLE_TAP_WINDOW_MS);
        if (isFastDouble) {
            if (singleTapTimer) { clearTimeout(singleTapTimer); singleTapTimer = null; }
            lastTapUid = null; lastTapTime = 0;
            audio.woodTap(); openItemModal(it.uid); return;
        }
        lastTapUid = it.uid; lastTapTime = now;
        const tappedUid = it.uid;
        if (singleTapTimer) clearTimeout(singleTapTimer);
        singleTapTimer = setTimeout(() => {
            singleTapTimer = null;
            const target = state.roomItems.find(x => x.uid === tappedUid);
            if (target && hasDesignedInteraction(target, ITEMS[target.itemId])) {
                triggerSingleItemInteraction(target);
            }
        }, DOUBLE_TAP_WINDOW_MS);
        return;
    }
    if (pt.y >= WALL_H + 6 && pt.y <= WORLD_H - 25) {
        state.player.pose = 'stand';
        state.player.tx = Math.max(50, Math.min(WORLD_W - 50, pt.x));
        state.player.ty = Math.max(WALL_H + 10, Math.min(WORLD_H - 35, pt.y));
    }
});

// 預設無限種子：點盆栽可直接選任意種子種下，不消耗庫存
function handlePlanterClick(planter) {
    if (planter.planted) {
        const elapsed = Date.now() - planter.planted.plantedAt;
        if (elapsed >= GROW_DURATION_MS) {
            const fruitId = ITEMS[planter.planted.seedId]?.fruitId || 'fruit_strawberry';
            planter.planted = null;
            state.roomItems.push({
                uid: genUid(), itemId: fruitId,
                x: Math.min(WORLD_W - 80, planter.x + 25),
                y: Math.min(WORLD_H - 50, planter.y + 52),
                isOn: true
            });
            audio.magicTrade(); showToast('收成 ' + ITEMS[fruitId].name + '！');
            syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
        } else {
            showToast('還在長大中，剩餘 ' + Math.ceil((GROW_DURATION_MS - elapsed) / 1000) + ' 秒');
        }
        return;
    }
    const list = document.getElementById('plantSeedList');
    list.innerHTML = '';
    SEED_KEYS.forEach(seedId => {
        const row = document.createElement('div');
        row.className = 'sdv-slot';
        row.style.cssText = 'display:flex;align-items:center;justify-content:space-between;padding:6px 8px;';
        const cvs = document.createElement('canvas');
        cvs.width = 24; cvs.height = 24; cvs.style.width = '32px'; cvs.style.height = '32px';
        renderSpriteToCanvas(cvs, seedId);
        const lbl = document.createElement('span');
        lbl.style.fontWeight = '900'; lbl.style.fontSize = '12px'; lbl.textContent = ITEMS[seedId].name + ' (∞)';
        const btn = document.createElement('button');
        btn.className = 'sdv-btn sdv-btn-green'; btn.textContent = '種下';
        btn.onclick = () => {
            planter.planted = { seedId, plantedAt: Date.now() };
            audio.pickUp(); document.getElementById('plantModal').classList.add('hidden');
            showToast('已種下 ' + ITEMS[seedId].name + '！');
            syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
        };
        row.append(cvs, lbl, btn); list.appendChild(row);
    });
    document.getElementById('plantModal').classList.remove('hidden');
}

function renderDotsHTML(count) {
    let h = '';
    for (let i = 0; i < count; i++) {
        h += `<span class="vol-dot" style="background:${count >= 4 ? '#e63926' : '#ffe047'};"></span>`;
    }
    return h;
}

function syncAllHUD() {
    const used = calcTotalSpace();
    document.getElementById('spaceNumberLabel').textContent = `${used}/${MAX_SPACE}`;
    const row = document.getElementById('spaceBlocksRow');
    row.innerHTML = '';
    for (let i = 0; i < MAX_SPACE; i++) {
        const sp = document.createElement('span');
        sp.className = 'space-cell';
        sp.style.backgroundColor = i < used ? (used >= WARN_SPACE ? '#e63926' : (used >= 50 ? '#ffae19' : '#5ec43b')) : '#c98a4b';
        row.appendChild(sp);
    }
    const hFill = document.getElementById('hungerFill');
    hFill.style.width = `${state.hunger}%`;
    hFill.style.backgroundColor = state.hunger <= LOW_HUNGER ? '#e63926' : (state.hunger <= 55 ? '#ffae19' : '#63b846');
    document.getElementById('hungerLabel').textContent = String(Math.round(state.hunger));

    const cCanvas = document.getElementById('carriedIconCanvas');
    const dotsRow = document.getElementById('carriedDotsRow');
    const nameLbl = document.getElementById('carriedShortName');
    const btnBack = document.getElementById('btnPutBack');
    const btnDonate = document.getElementById('btnDonateCarried');
    if (state.carried && ITEMS[state.carried.itemId]) {
        const info = ITEMS[state.carried.itemId];
        renderSpriteToCanvas(cCanvas, info.id, { isOn: true, timeIdx: state.timeIdx });
        dotsRow.innerHTML = renderDotsHTML(info.size);
        nameLbl.textContent = info.name;
        btnBack.classList.remove('hidden'); btnDonate.classList.remove('hidden');
    } else {
        renderSpriteToCanvas(cCanvas, null);
        dotsRow.innerHTML = ''; nameLbl.textContent = '空手';
        btnBack.classList.add('hidden'); btnDonate.classList.add('hidden');
    }
}

function openWardrobe() { renderWardrobeUI(); document.getElementById('wardrobeModal').classList.remove('hidden'); }

function renderWardrobeUI() {
    const eq = state.player.equipped;
    renderSpriteToCanvas(document.getElementById('eqHatCanvas'), eq.hat);
    renderSpriteToCanvas(document.getElementById('eqEarringCanvas'), eq.earring);
    renderSpriteToCanvas(document.getElementById('eqDressCanvas'), eq.dress);
    renderSpriteToCanvas(document.getElementById('eqShoesCanvas'), eq.shoes);
    renderSpriteToCanvas(document.getElementById('eqHoldCanvas'), eq.hold);
    drawPortrait48(document.getElementById('wardrobePortraitCanvas').getContext('2d'), state.player);

    const wc = document.getElementById('wardrobeCharCanvas');
    const wctx = wc.getContext('2d');
    wctx.imageSmoothingEnabled = false;
    wctx.clearRect(0, 0, wc.width, wc.height);
    drawPlayerChar(wctx, 24, 60, 1.85, state.player, 0, false);

    const skinRow = document.getElementById('skinSwatches');
    skinRow.innerHTML = '<span>膚色:</span>';
    SKIN_TONES.forEach((s, idx) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'swatch-btn' + (state.player.skinIdx === idx ? ' active' : '');
        b.style.backgroundColor = s.main;
        b.onclick = () => { state.player.skinIdx = idx; audio.woodTap(); renderWardrobeUI(); saveGame('已存檔'); };
        skinRow.appendChild(b);
    });

    const hairRow = document.getElementById('hairStyleSwatches');
    hairRow.innerHTML = '<span>髮型:</span>';
    HAIR_STYLES.forEach(h => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'sdv-btn' + (state.player.hairStyle === h.id ? ' sdv-btn-green' : '');
        b.style.padding = '2px 6px'; b.style.fontSize = '10px';
        b.textContent = h.name;
        b.onclick = () => { state.player.hairStyle = h.id; audio.woodTap(); renderWardrobeUI(); saveGame('已存檔'); };
        hairRow.appendChild(b);
    });

    const grid = document.getElementById('wardrobeGrid');
    grid.innerHTML = '';
    const entries = [];
    ['hat', 'earring', 'dress', 'shoes', 'hold', 'bracelet', 'necklace'].forEach(slot => {
        if (eq[slot] && ITEMS[eq[slot]]) entries.push({ id: eq[slot], slot, worn: true });
    });
    state.wardrobeStock.forEach((id, idx) => {
        if (ITEMS[id]) entries.push({ id, slot: ITEMS[id].cat, worn: false, stockIdx: idx });
    });

    entries.filter(e => {
        if (state.wardrobeTab === 'all') return true;
        if (state.wardrobeTab === 'consumable') return e.slot === 'dye' || e.slot === 'eye';
        return e.slot === state.wardrobeTab;
    }).forEach(entry => {
        const info = ITEMS[entry.id];
        const card = document.createElement('div');
        card.className = (entry.worn ? 'sdv-slot-active' : 'sdv-slot') + ' item-card';
        const cvs = document.createElement('canvas');
        cvs.width = 24; cvs.height = 24; cvs.style.width = '40px'; cvs.style.height = '40px';
        renderSpriteToCanvas(cvs, info.id);
        const name = document.createElement('div');
        name.style.fontSize = '11px'; name.style.fontWeight = '900'; name.textContent = info.name;
        card.append(cvs, name);

        if (entry.worn) {
            const btn = document.createElement('button');
            btn.className = 'sdv-btn'; btn.style.fontSize = '10px'; btn.style.padding = '3px 6px'; btn.textContent = '脫下';
            btn.onclick = () => {
                state.player.equipped[entry.slot] = null;
                state.wardrobeStock.push(entry.id);
                audio.woodTap(); renderWardrobeUI(); syncAllHUD(); saveGame('已存檔');
            };
            card.appendChild(btn);
        } else if (info.cat === 'dye' || info.cat === 'eye') {
            const btn = document.createElement('button');
            btn.className = 'sdv-btn sdv-btn-green'; btn.style.fontSize = '10px'; btn.style.padding = '3px 6px'; btn.textContent = '使用(消耗)';
            btn.onclick = () => {
                pendingConsume = { id: info.id, stockIdx: entry.stockIdx };
                renderSpriteToCanvas(document.getElementById('consumeIconCanvas'), info.id);
                document.getElementById('consumeDesc').textContent = `使用「${info.name}」會立即消耗 1 份，之後若要再換別的顏色需再從交換箱取得。`;
                document.getElementById('consumeModal').classList.remove('hidden');
            };
            card.appendChild(btn);
        } else if (['dress', 'shoes', 'hat', 'earring', 'hold', 'bracelet', 'necklace'].includes(info.cat)) {
            const btn = document.createElement('button');
            btn.className = 'sdv-btn sdv-btn-green'; btn.style.fontSize = '10px'; btn.style.padding = '3px 6px'; btn.textContent = '穿上';
            btn.onclick = () => {
                if (state.player.equipped[info.cat]) state.wardrobeStock.push(state.player.equipped[info.cat]);
                state.player.equipped[info.cat] = info.id;
                state.wardrobeStock.splice(entry.stockIdx, 1);
                audio.pickUp(); renderWardrobeUI(); syncAllHUD(); saveGame('已存檔');
            };
            card.appendChild(btn);
        }
        grid.appendChild(card);
    });
}

function openChest() {
    if (state.hunger <= LOW_HUNGER && !FOOD_KEYS.includes(state.chestOfferId)) {
        state.chestOfferId = FOOD_KEYS[Math.floor(Math.random() * FOOD_KEYS.length)];
    }
    updateChestModalUI(); renderCatalogGrid();
    document.getElementById('chestModal').classList.remove('hidden');
}

function updateChestModalUI() {
    const offer = ITEMS[state.chestOfferId] || ITEMS.cake;
    renderSpriteToCanvas(document.getElementById('chestOfferCanvas'), offer.id, { isOn: true, timeIdx: state.timeIdx });
    document.getElementById('chestOfferDots').innerHTML = renderDotsHTML(offer.size);
    document.getElementById('chestOfferName').textContent = offer.name;

    const btnConfirm = document.getElementById('btnConfirmTrade');
    const bar = document.getElementById('chestPreviewBar');
    if (state.carried && ITEMS[state.carried.itemId]) {
        const give = ITEMS[state.carried.itemId];
        renderSpriteToCanvas(document.getElementById('chestGiveCanvas'), give.id, { isOn: true, timeIdx: state.timeIdx });
        document.getElementById('chestGiveDots').innerHTML = renderDotsHTML(give.size);
        document.getElementById('chestGiveName').textContent = give.name;
        const check = canTradeCarriedItem();
        const cur = calcTotalSpace();
        const next = cur - give.size + offer.size;
        btnConfirm.disabled = !check.ok;
        if (!check.ok) { bar.style.backgroundColor = '#ffcccc'; bar.style.color = '#a81e10'; bar.textContent = check.reason; }
        else if (next > MAX_SPACE) { bar.style.backgroundColor = '#ffcccc'; bar.style.color = '#a81e10'; bar.textContent = `空間 ${cur} -> ${next}/${MAX_SPACE} (會爆掉！)`; }
        else { bar.style.backgroundColor = '#fbe3b5'; bar.style.color = '#244d17'; bar.textContent = `空間 ${cur} -> ${next}/${MAX_SPACE}`; }
    } else {
        renderSpriteToCanvas(document.getElementById('chestGiveCanvas'), null);
        document.getElementById('chestGiveDots').innerHTML = '';
        document.getElementById('chestGiveName').textContent = '空手';
        btnConfirm.disabled = true;
        bar.style.backgroundColor = '#dfa55d'; bar.style.color = '#4a2008';
        bar.textContent = '連點物品可直接開啟物品卡並攜帶交換';
    }
}

function renderCatalogGrid() {
    const grid = document.getElementById('chestCatalogGrid');
    grid.innerHTML = '';
    const q = (state.catalogQuery || '').trim().toLowerCase();
    const list = ALL_ITEM_KEYS.filter(k => {
        const info = ITEMS[k];
        const cat = info.cat;
        const matchTab = state.catalogTab === 'all'
            || (state.catalogTab === 'furniture' && (cat === 'furniture' || cat === 'planter'))
            || (state.catalogTab === 'wardrobe' && ['dress', 'shoes', 'hat', 'earring', 'acc', 'hold'].includes(cat))
            || (state.catalogTab === 'consumable' && (cat === 'dye' || cat === 'eye'))
            || cat === state.catalogTab;
        const matchQuery = !q || info.name.toLowerCase().includes(q) || k.toLowerCase().includes(q);
        return matchTab && matchQuery;
    });
    document.getElementById('catalogCountLabel').textContent = `交換庫圖鑑 (${list.length} 項)`;
    list.forEach(k => {
        const info = ITEMS[k];
        const chip = document.createElement('div');
        chip.className = (k === state.chestOfferId ? 'sdv-slot-active' : 'sdv-slot') + ' catalog-chip';
        const cvs = document.createElement('canvas');
        cvs.width = 24; cvs.height = 24; cvs.style.width = '28px'; cvs.style.height = '28px';
        renderSpriteToCanvas(cvs, k, { isOn: true, timeIdx: state.timeIdx });
        const lbl = document.createElement('span');
        lbl.textContent = info.name;
        chip.append(cvs, lbl);
        grid.appendChild(chip);
    });
}

function openItemModal(uid) {
    const it = state.roomItems.find(x => x.uid === uid);
    if (!it) return;
    currentItemUid = uid;
    const info = ITEMS[it.itemId];
    renderSpriteToCanvas(document.getElementById('itemModalCanvas'), info.id, {
        isOn: !!it.isOn, isOpen: !!it.isOpen, timeIdx: state.timeIdx, colorIdx: it.colorIdx || 0
    });
    document.getElementById('itemModalDots').innerHTML = renderDotsHTML(info.size);
    document.getElementById('itemModalName').textContent = info.name;

    const statusParts = [`體積: ${info.size} 格`];
    if (info.wall) statusParts.push('牆上物品');
    if (info.isRug) statusParts.push('地毯(最底層)');
    if (info.cat === 'food') statusParts.push(`飢餓 +${info.hunger || 15}`);
    if (info.interact === 'timeCycle') statusParts.push(`時段: ${TIME_OF_DAY[state.timeIdx % 4].name}`);
    if (info.interact === 'doorToggle') statusParts.push(it.isOpen ? '狀態: 打開(不可外出)' : '狀態: 關閉');
    if (info.interact === 'toggle') statusParts.push(it.isOn ? '狀態: 開啟' : '狀態: 關閉');
    document.getElementById('itemModalDesc').textContent = statusParts.join(' / ');

    document.getElementById('btnItemEat').classList.toggle('hidden', info.cat !== 'food');
    const sp = document.getElementById('btnItemSpecial');
    if (info.interact === 'timeCycle') { sp.classList.remove('hidden'); sp.textContent = '切換早/中/晚/夜'; }
    else if (info.interact === 'doorToggle') { sp.classList.remove('hidden'); sp.textContent = it.isOpen ? '關門' : '開門(看戶外)'; }
    else if (info.interact === 'crystalColor') { sp.classList.remove('hidden'); sp.textContent = '切換水晶球光色'; }
    else sp.classList.add('hidden');

    const locked = !!info.locked;
    ['btnItemCarry', 'btnItemTradeNow', 'btnItemDonate'].forEach(id => document.getElementById(id).classList.toggle('hidden', locked));
    document.getElementById('itemModal').classList.remove('hidden');
}

function closeModals() {
    ['wardrobeModal', 'chestModal', 'itemModal', 'consumeModal', 'plantModal'].forEach(id => document.getElementById(id).classList.add('hidden'));
}

function initStaticHudIcons() {
    const hc = document.getElementById('hudHouseIcon').getContext('2d');
    hc.imageSmoothingEnabled = false;
    hc.fillStyle = '#3a1f0d'; hc.fillRect(4, 10, 16, 12);
    hc.fillStyle = '#e63926'; hc.fillRect(3, 8, 18, 4); hc.fillRect(8, 3, 8, 5);
    hc.fillStyle = '#e09652'; hc.fillRect(7, 13, 10, 8);
    const gc = document.getElementById('guideBigToSmall').getContext('2d');
    gc.fillStyle = '#e63926'; gc.fillRect(2, 3, 9, 10);
    gc.fillStyle = '#3a1f0d'; gc.fillRect(14, 7, 6, 2);
    gc.fillStyle = '#5ec43b'; gc.fillRect(22, 5, 8, 6);
    const rc = document.getElementById('guideRecycleIcon').getContext('2d');
    rc.fillStyle = '#4895e8'; rc.fillRect(2, 2, 12, 12); rc.fillStyle = '#ffe047'; rc.fillRect(6, 6, 4, 4);

    renderSpriteToCanvas(document.getElementById('btnDonateCanvas'), 'potion');
    renderSpriteToCanvas(document.getElementById('btnWardrobeCanvas'), 'dress_school_jk');
    renderSpriteToCanvas(document.getElementById('modalWardrobeTitleIcon'), 'dress_pink');
    renderSpriteToCanvas(document.getElementById('btnChestCanvas'), 'stardrop');
    drawAudioIcons();
}

function drawAudioIcons() {
    const mc = document.getElementById('hudMusicIcon').getContext('2d');
    mc.clearRect(0, 0, 16, 16);
    mc.fillStyle = audio.bgmEnabled ? '#244d17' : '#a82819';
    mc.fillRect(4, 3, 8, 3); mc.fillRect(4, 6, 2, 7); mc.fillRect(10, 6, 2, 7);
    mc.fillRect(2, 11, 4, 3); mc.fillRect(8, 11, 4, 3);
    document.getElementById('bgmLabel').textContent = audio.bgmEnabled ? '音樂開' : '音樂關';
    const sc = document.getElementById('hudSoundIcon').getContext('2d');
    sc.clearRect(0, 0, 16, 16);
    sc.fillStyle = '#3a1f0d'; sc.fillRect(2, 5, 4, 6); sc.fillRect(6, 3, 3, 10);
    if (!audio.muted) { sc.fillRect(11, 5, 2, 6); sc.fillRect(14, 3, 2, 10); }
    else { sc.fillStyle = '#e63926'; sc.fillRect(11, 5, 4, 2); sc.fillRect(11, 9, 4, 2); }
}

document.getElementById('btnToggleZoom').onclick = () => {
    audio.woodTap();
    state.zoom = state.zoom === 1.0 ? 1.25 : 1.0;
    document.getElementById('zoomLabel').textContent = state.zoom.toFixed(1) + 'x';
};
document.getElementById('btnToggleBgm').onclick = () => {
    audio.bgmEnabled = !audio.bgmEnabled;
    if (audio.bgmEnabled) audio.startBgm();
    drawAudioIcons(); saveGame('已存檔');
};
document.getElementById('btnToggleMute').onclick = () => { audio.muted = !audio.muted; drawAudioIcons(); saveGame('已存檔'); };
document.getElementById('btnDonateCarried').onclick = () => {
    if (!state.carried) return;
    const name = ITEMS[state.carried.itemId]?.name || '物品';
    state.carried = null; audio.magicTrade(); syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
    showToast(`已將「${name}」放入惜物籃`);
};
document.getElementById('btnPutBack').onclick = putCarriedBack;
document.getElementById('btnOpenWardrobe').onclick = () => { audio.woodTap(); openWardrobe(); };
document.getElementById('btnCloseWardrobe').onclick = () => { audio.woodTap(); closeModals(); };
document.getElementById('btnOpenChest').onclick = () => { audio.woodTap(); openChest(); };
document.getElementById('btnCloseChest').onclick = () => { audio.woodTap(); closeModals(); };
document.getElementById('btnRerollOffer').onclick = () => { audio.woodTap(); rerollChestOffer(); saveGame('已存檔'); };
document.getElementById('btnConfirmTrade').onclick = executeTrade;
document.getElementById('catalogSearch').addEventListener('input', (e) => { state.catalogQuery = e.target.value; renderCatalogGrid(); });
document.getElementById('btnBodyFem').onclick = () => { state.player.bodyType = 'fem'; renderWardrobeUI(); saveGame('已存檔'); };
document.getElementById('btnBodyMasc').onclick = () => { state.player.bodyType = 'masc'; renderWardrobeUI(); saveGame('已存檔'); };

document.querySelectorAll('[data-wtab]').forEach(btn => {
    btn.onclick = () => {
        state.wardrobeTab = btn.dataset.wtab;
        document.querySelectorAll('[data-wtab]').forEach(b => b.classList.toggle('sdv-btn-green', b === btn));
        renderWardrobeUI();
    };
});
document.querySelectorAll('[data-ctab]').forEach(btn => {
    btn.onclick = () => {
        state.catalogTab = btn.dataset.ctab;
        document.querySelectorAll('[data-ctab]').forEach(b => b.classList.toggle('sdv-btn-green', b === btn));
        renderCatalogGrid();
    };
});

document.getElementById('btnItemSpecial').onclick = () => {
    const it = state.roomItems.find(x => x.uid === currentItemUid);
    if (!it) return;
    triggerSingleItemInteraction(it);
    openItemModal(it.uid);
};
document.getElementById('btnItemEat').onclick = () => {
    const idx = state.roomItems.findIndex(x => x.uid === currentItemUid);
    if (idx !== -1) {
        const [eaten] = state.roomItems.splice(idx, 1);
        state.hunger = Math.min(100, state.hunger + (ITEMS[eaten.itemId]?.hunger || 18));
        audio.eatCrunch(); showToast('吃下 ' + ITEMS[eaten.itemId].name + '，飢餓值上升！');
    }
    closeModals(); syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
};
document.getElementById('btnItemCarry').onclick = () => { if (currentItemUid) carryRoomItemByUid(currentItemUid, false); };
document.getElementById('btnItemTradeNow').onclick = () => { if (currentItemUid) carryRoomItemByUid(currentItemUid, true); };
document.getElementById('btnItemDonate').onclick = () => {
    const idx = state.roomItems.findIndex(x => x.uid === currentItemUid);
    if (idx !== -1) {
        const [donated] = state.roomItems.splice(idx, 1);
        audio.magicTrade(); showToast(`已將「${ITEMS[donated.itemId]?.name || '物品'}」放入惜物籃`);
    }
    closeModals(); syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
};
document.getElementById('btnItemClose').onclick = () => { audio.woodTap(); closeModals(); };
document.getElementById('btnConfirmConsume').onclick = () => {
    if (!pendingConsume) return;
    const info = ITEMS[pendingConsume.id];
    if (info.cat === 'dye') state.player.hairColorKey = info.colorKey;
    if (info.cat === 'eye') state.player.eyeColorKey = info.colorKey;
    state.wardrobeStock.splice(pendingConsume.stockIdx, 1);
    pendingConsume = null; audio.magicTrade();
    document.getElementById('consumeModal').classList.add('hidden');
    renderWardrobeUI(); syncAllHUD(); checkSpaceLimit(); saveGame('已存檔');
};
document.getElementById('btnCancelConsume').onclick = () => { pendingConsume = null; document.getElementById('consumeModal').classList.add('hidden'); };
document.getElementById('btnClosePlant').onclick = () => document.getElementById('plantModal').classList.add('hidden');
document.getElementById('btnRestartGame').onclick = () => { document.getElementById('boomModal').classList.add('hidden'); initGame(false); };

setInterval(() => {
    if (state.isExploded) return;
    state.hunger = Math.max(0, state.hunger - 0.5);
    syncAllHUD(); saveGame('已存檔');
}, 4000);

function updatePetsAndMovement() {
    const petBed = state.roomItems.find(x => ITEMS[x.itemId]?.isPetBed);
    for (const it of state.roomItems) {
        const info = ITEMS[it.itemId];
        if (!info || !info.roam || (isDragging && dragItemUid === it.uid)) continue;
        it.roamTimer = (it.roamTimer ?? 120) - 1;
        if (it.roamTimer <= 0) {
            if (petBed && Math.random() < 0.35) {
                it.roamTx = petBed.x + (Math.random() - 0.5) * 18;
                it.roamTy = petBed.y + 8;
                it.petState = 'goingToBed';
                it.roamTimer = 260 + Math.floor(Math.random() * 140);
            } else {
                it.roamTx = Math.max(110, Math.min(WORLD_W - 110, it.x + (Math.random() - 0.5) * 180));
                it.roamTy = Math.max(WALL_H + 60, Math.min(WORLD_H - 42, it.y + (Math.random() - 0.5) * 100));
                it.petState = 'roam';
                it.roamTimer = 140 + Math.floor(Math.random() * 200);
            }
        }
        const dx = (it.roamTx ?? it.x) - it.x;
        const dy = (it.roamTy ?? it.y) - it.y;
        const d = Math.hypot(dx, dy);
        if (d > 2) {
            it.x += (dx / d) * 0.72;
            it.y += (dy / d) * 0.72;
        } else if (it.petState === 'goingToBed') {
            it.petState = 'sleep';
        }
    }

    const p = state.player;
    const dx = p.tx - p.x;
    const dy = p.ty - p.y;
    const d = Math.hypot(dx, dy);
    if (d > 2 && p.pose === 'stand') {
        p.x += (dx / d) * 3.6; p.y += (dy / d) * 3.6; p.walkPhase += 0.25;
    } else {
        p.walkPhase = 0;
    }
    const { vw, vh } = getVisibleWorldSize();
    const maxX = Math.max(0, WORLD_W - vw);
    const maxY = Math.max(0, WORLD_H - vh);
    const tx = Math.max(0, Math.min(maxX, p.x - vw * 0.5));
    const ty = Math.max(0, Math.min(maxY, p.y - vh * 0.58));
    state.camera.x += (tx - state.camera.x) * 0.1;
    state.camera.y += (ty - state.camera.y) * 0.1;
}

function gameLoop(time) {
    try {
        resizeLogicalCanvas();
        updatePetsAndMovement();
        ctx.imageSmoothingEnabled = false;
        ctx.fillStyle = '#c4763b';
        ctx.fillRect(0, 0, gameCanvas.width, gameCanvas.height);

        ctx.save();
        ctx.translate(-Math.round(state.camera.x), -Math.round(state.camera.y));
        drawCabinBackground(time || 0);
        drawRoomItems(time || 0);
        drawPlayerAndEffects(time || 0);

        const tod = TIME_OF_DAY[state.timeIdx % TIME_OF_DAY.length];
        ctx.fillStyle = tod.tint;
        ctx.fillRect(state.camera.x, state.camera.y, gameCanvas.width, gameCanvas.height);
        ctx.restore();
    } catch (e) {}
    requestAnimationFrame(gameLoop);
}

initStaticHudIcons();
initGame(true);
requestAnimationFrame(gameLoop);
</script>
</body>
</html>