エンティティ(Entity) は，画面内をピクセル単位で自由に移動可能で，なおかつ特別なプログラムを持つことができるオブジェクトです．

Entity は，プレイアブルキャラクターやNPCといったキャラクターから，仕掛け，イベントトリガーなど多目的に使用されるので，ゲームの中枢を担うオブジェクトともいえます．

次に示すEntityが実装されます．Entityクラスは基本的に接尾語としてEntityをつけますが，歴史的経緯のためにつかないものもあります．

|クラス名|説明|
|----|----|
|Entity|全てのEntityの基底クラス．|
|SpriteEntity|スプライトを描画するエンティティ．|
|LivableEntity|重力の影響を受ける SpriteEntity．|
|FlyableEntity|(未実装)飛行できる LivableEntity．|
|NpcBehaviour|NPC．|
|PlayerController|プレイアブルエンティティ．|
|EnemyEntity|(未実装)敵対エンティティ．|