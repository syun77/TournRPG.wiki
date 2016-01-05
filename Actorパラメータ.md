## Params.hx

https://github.com/syun77/TournRPG/blob/master/source/jp_2dgames/game/actor/Params.hx

| 項目       | 物理名   | 型   | 詳細 |
|:-----------|:---------|:-----|:-----|
| 生存フラグ | exists   |Bool  |未使用の場合は false |
| 名前       | name     |String| |
| ID         | id       |Int   |プレイヤーは「0」。NPCのIDや敵ID|
| レベル     | lv       |Int   | |
| HP         | hp       |Int   | |
| 最大HP     | hpmax    |Int   | |
| MP         | mp       |Int   | |
| 最大MP     | mpmax    |Int   | |
| 力         | str      |Int   |物理ダメージに影響|
| 耐久力     | vit      |Int   |物理ダメージを軽減|
| 素早さ     | agi      |Int   |回避率に影響|
| 魔力       | mag      |Int   |魔法ダメージ・成功率に影響|
| 経験値     | xp       |Int   | |
| 所持金     | money    |Int   |敵を倒したときにドロップする金額|
| 満腹度     | food     |Int   | |
| NPC番号    | npcIdx   |Int   |隊列番号|
| バフ・攻撃力| buffAtk |Int   |マイナス時はデバフ|
| バフ・守備力| buffDef |Int   |マイナス時はデバフ|
| バフ・回避率| buffSpd |Int   |マイナス時はデバフ|
| 自動復活フラグ|bAutoRevive|Int|そのバトル中に自動復活したかどうか|
