# 流れ
`Kit` を継承(extends)してクラスを作成し、 `KitManager#init()` 内に<br>
`registerKit(kit)`<br>
と書く。

# Kit.class 変数一覧

|変数名|説明|型|
|------|---|--|
|name|キット選択メニューで表示される名前|String|
|id|内部で処理するためのID<br>他の Kit と重複してはいけない|String|
|items|インベントリ内のアイテム<br>keyがスロットで、valueがアイテム|HashMap<Integer, ItemStack>|
|helmet|ヘルメットの装備|ItemStack|
|chestplate|チェストプレートの装備|ItemStack|
|leggings|レギンスの装備|ItemStack|
|boots|ブーツの装備|ItemStack|
|potionEffects|キットを選択した際に付与されるポーションエフェクト|List<PotionEffect>|
|guiSlot|キット選択メニューで表示されるスロット位置|Integer|
|description|キット選択メニューで表示される説明|List<String>|
|icon|キット選択メニューで表示されるアイコン|ItemStack|
|cost|アンロックするのに必要なコイン数|Integer|