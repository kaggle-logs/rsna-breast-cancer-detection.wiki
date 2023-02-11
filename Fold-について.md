# 種類

モデル性能を正しく評価するために行うテクニックで、汎化性能（過学習しているかどうか）の確認を実施する。

- k-Fold：データを k 分割して、train/test/valid を行うもの
- Group k-Fold：あるカテゴリに複数データがあるときに、同じカテゴリが train/valid に分散しないようにするため
  - 注意： sklearn の GroupKFold は shuffle, random seed の設定ができないので使いづらい

## KFold

`from sklearn.model_selection import kFold` でインポートできる。データを k 分割してその **インデックス** を返す。

![image](https://user-images.githubusercontent.com/19812756/218231913-391bcac8-214e-45a4-8668-52985b2587ff.png)

## Group KFold

sklearn の kFold を使って group k-fold を再現する。
- https://github.com/ghmagazine/kagglebook/blob/master/ch05/ch05-01-validation.py