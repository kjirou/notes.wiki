特に記述がない場合のバージョンは `0.17.1557`

## XML スキーマ
### Defs/Races_Animal_Pet.xml
#### Defs/PawnKindDef/lifeStages/li/bodyGraphicData/shadowData
- `<volume>(a, b, c)</volume>`
  - 引数 `a`, `b`, `c` それぞれおそらく `0.0-1.0` を設定する
  - `a` が影の始点となる矩形の横の長さ、`b` が影の長さ、`c` が影の始点となる矩形の縦の長さ
  - `drawSize` の比率は考慮されないので、`lifeStages` 別に絶対値で定義する必要がある

#### Defs/ThingDef/race/leatherInsulation
- 耐熱性と耐寒性に影響する。1.0が100%に相当。
- `insulation` は「絶縁」という意味

## Tips
### 開発者モードで Tool の解除をする方法には？
`Tool:spawn pawn` などを選択するとカーソルにその機能が付与されたままになる。
これを解除するには、どこか空いている場所を右クリする。