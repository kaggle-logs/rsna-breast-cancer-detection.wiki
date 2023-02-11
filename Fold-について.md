# 種類

モデル性能を正しく評価するために行うテクニックで、汎化性能（過学習しているかどうか）の確認を実施する。

- k-Fold：データを k 分割して、train/test/valid を行うもの
- Group k-Fold：あるカテゴリに複数データがあるときに、同じカテゴリが train/valid に分散しないようにするため
  - 注意： sklearn の GroupKFold は shuffle, random seed の設定ができないので使いづらい
#