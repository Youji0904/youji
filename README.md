# 傳說對決 - 網頁版

一個基於 HTML5 Canvas 的多人線上戰鬥競技場 (MOBA) 網頁遊戲。

## 遊戲特色

- **1024x1024 大型地圖**: 擴展的戰場空間
- **鏡頭跟隨系統**: 視角自動追蹤英雄移動
- **三路地圖**: 上路、中路、下路
- **防禦塔系統**: 藍隊與紅隊各 3 座防禦塔 (血量 10000)
- **基地系統**: 雙方各有一座基地 (血量 100000)
- **小兵系統**: 每 30 秒生成 3 個小兵 (攻擊力削弱)
- **野怪系統**: 定期重生的野怪
- **野區系統**: 藍區和紅區各一個野怪生成區
- **技能系統**: 4 個技能 (Q/W/E/R)
- **裝備系統**: 可購買道具提升屬性

## 操作說明

| 按鍵 | 功能 |
|------|------|
| WASD / 方向鍵 | 移動英雄 |
| 滑鼠點擊敵方 | 攻擊目標 |
| Q | 技能1: 火焰衝擊 |
| W | 技能2: 聖光庇護 |
| E | 技能3: 閃電衝刺 |
| R | 大招: 毀滅流星 |
| 1 | 購買攻擊寶劍 (+5 攻擊力) |
| 2 | 購買生命護甲 (+20 生命) |
| 3 | 購買神速靴 (+1 移速) |

## 遊戲介面

- **生命值 (HP)**: 紅色生命條
- **魔法值 (MP)**: 藍色魔法條
- **小地圖**: 右上角顯示戰場全貌（含視野範圍標示）
- **聊天視窗**: 右下角顯示遊戲訊息
- **金幣**: 擊殺敵人獲得金幣
- **戰績**: 顯示 K/D/A 數據

## 技能說明

### Q - 火焰衝擊
- 消耗: 30 MP
- 冷卻: 5 秒
- 效果: 對目標造成 40 點傷害

### W - 聖光庇護
- 消耗: 25 MP
- 冷卻: 8 秒
- 效果: 回復 30 點生命

### E - 閃電衝刺
- 消耗: 35 MP
- 冷卻: 6 秒
- 效果: 瞬移到目標附近

### R - 毀滅流星
- 消耗: 50 MP
- 冷卻: 60 秒
- 效果: 對目標造成 100 點傷害，發射多發彈道

## 敵方類型

| 類型 | 生命 | 攻擊 | 移速 |
|------|------|------|------|
| 刺客 | 80 | 25 | 5 |
| 戰士 | 120 | 20 | 3 |
| 法師 | 60 | 35 | 2.5 |

## 野區系統

| 野區 | 位置 | 野怪數量 | 金幣獎勵 |
|------|------|----------|----------|
| 藍區 | (250, 450) | 2 | 80 |
| 紅區 | (774, 450) | 2 | 80 |

## 技術規格

- **地圖大小**: 1024 x 1024 像素
- **畫布大小**: 1024 x 768 像素
- **小地圖大小**: 150 x 150 像素
- **瓦片大小**: 50 像素
- **防禦塔血量**: 10000
- **主堡壘血量**: 100000
- **小兵生成**: 每 30 秒生成 3 個
- **小兵攻擊力**: 5 (削弱後)
- **框架**: 純 HTML5 + CSS3 + JavaScript

## 核心代碼說明

### 1. 地圖擴展系統

```javascript
const MAP_WIDTH = 1024;
const MAP_HEIGHT = 1024;
const TILE_SIZE = 50;
const VIEW_WIDTH = 1024;
const VIEW_HEIGHT = 768;
```

### 2. 防禦塔與基地系統

```javascript
const towers = [
    { x: 512, y: 100, hp: 10000, maxHp: 10000, team: 'blue', type: 'tower' },
    { x: 150, y: 250, hp: 10000, maxHp: 10000, team: 'blue', type: 'tower' },
    { x: 874, y: 250, hp: 10000, maxHp: 10000, team: 'blue', type: 'tower' },
    { x: 512, y: 924, hp: 10000, maxHp: 10000, team: 'red', type: 'tower' },
    { x: 150, y: 774, hp: 10000, maxHp: 10000, team: 'red', type: 'tower' },
    { x: 874, y: 774, hp: 10000, maxHp: 10000, team: 'red', type: 'tower' }
];

const bases = [
    { x: 512, y: 50, hp: 100000, maxHp: 100000, team: 'blue', type: 'base' },
    { x: 512, y: 974, hp: 100000, maxHp: 100000, team: 'red', type: 'base' }
];
```

### 3. 基地保護機制

防禦塔未全部摧毀前無法攻擊主堡壘：

```javascript
function attack(attacker, target) {
    if (target.type === 'base') {
        const enemyTeam = attacker.team;
        const enemyTowers = towers.filter(t => t.team !== enemyTeam && t.hp > 0);
        if (enemyTowers.length > 0) {
            addChat('⚠️ 必須先摧毀所有防禦塔才能攻擊主堡壘!');
            return;
        }
    }
    target.hp -= attacker.damage;
}
```

### 3. 野區生成系統

```javascript
const jungleCamps = [
    { x: 250, y: 450, team: 'neutral', type: 'jungle', hp: 200, maxHp: 200, damage: 30, name: '藍區野怪' },
    { x: 774, y: 450, team: 'neutral', type: 'jungle', hp: 200, maxHp: 200, damage: 30, name: '紅區野怪' },
    { x: 250, y: 574, team: 'neutral', type: 'jungle', hp: 200, maxHp: 200, damage: 30, name: '藍區野怪' },
    { x: 774, y: 574, team: 'neutral', type: 'jungle', hp: 200, maxHp: 200, damage: 30, name: '紅區野怪' }
];

function spawnJungle() {
    jungleCamps.forEach((camp, idx) => {
        if (camp.hp <= 0) {
            setTimeout(() => {
                camp.hp = camp.maxHp;
                addChat(`🟢 ${camp.name} 已重生!`);
            }, 10000);
        }
    });
}
```

### 4. 鏡頭跟隨系統

```javascript
let camera = { x: 0, y: 0 };

function updateCamera() {
    camera.x = hero.x - VIEW_WIDTH / 2;
    camera.y = hero.y - VIEW_HEIGHT / 2;
    
    camera.x = Math.max(0, Math.min(MAP_WIDTH - VIEW_WIDTH, camera.x));
    camera.y = Math.max(0, Math.min(MAP_HEIGHT - VIEW_HEIGHT, camera.y));
}
```

### 5. 小兵生成系統

```javascript
function spawnMinions() {
    for (let i = 0; i < 3; i++) {
        minions.push({
            x: 487 + Math.random() * 50,
            y: 900,
            width: 20,
            height: 20,
            speed: 1.5,
            hp: 60,
            maxHp: 60,
            damage: 5,
            team: 'red',
            type: 'minion'
        });
        minions.push({
            x: 487 + Math.random() * 50,
            y: 124,
            width: 20,
            height: 20,
            speed: 1.5,
            hp: 60,
            maxHp: 60,
            damage: 5,
            team: 'blue',
            type: 'minion'
        });
    }
}
```

每 30 秒生成一次 (gameState.time % 1800 === 0)

### 6. 視角繪製系統

```javascript
function drawMap() {
    ctx.fillStyle = '#2d5a27';
    ctx.fillRect(0, 0, VIEW_WIDTH, VIEW_HEIGHT);
    
    const startX = Math.floor(camera.x / TILE_SIZE) * TILE_SIZE;
    const startY = Math.floor(camera.y / TILE_SIZE) * TILE_SIZE;
    
    for (let i = startX; i < startX + VIEW_WIDTH + TILE_SIZE; i += TILE_SIZE) {
        for (let j = startY; j < startY + VIEW_HEIGHT + TILE_SIZE; j += TILE_SIZE) {
            if ((i + j) % (TILE_SIZE * 2) === 0) {
                ctx.fillStyle = 'rgba(0,0,0,0.1)';
                ctx.fillRect(i - camera.x, j - camera.y, TILE_SIZE, TILE_SIZE);
            }
        }
    }
    
    // 繪製野區
    ctx.fillStyle = '#228B22';
    ctx.fillRect(200 - camera.x, 400 - camera.y, 100, 100);
    ctx.fillRect(724 - camera.x, 400 - camera.y, 100, 100);
}
```

## 如何遊玩

1. 開啟 `index.html` 檔案
2. 使用 WASD 控制英雄移動
3. 點擊敵方單位進行攻擊
4. 使用 QWER 施放技能
5. 按數字鍵購買裝備
6. 擊敗敵方英雄、小兵、防禦塔獲取金幣
7. 前往野區擊殺野怪獲得額外金幣
8. 摧毀所有敵方防禦塔後才能攻擊主堡壘
9. 摧毀敵方主堡壘取得勝利

## 檔案結構

```
Ank/
├── index.html    # 遊戲主檔案
└── README.md     # 說明文件
```
