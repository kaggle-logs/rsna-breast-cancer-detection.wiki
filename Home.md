
# 得られた雑多な知見
- EfficientNet はどんな入力サイズにも適応（畳み込んでいるから？）
- automatic mixed precision（AMP）： https://aru47.hatenablog.com/entry/2020/11/06/225942
  - FP32（32-bit浮動小数点）ではなく、FP16で計算させることでメモリ効率を向上させ学習速度を早めるもの
  - 計算制度が必要な場合は使ってはならない（単純に精度が半分になる）
```
from torch.cuda.amp import GradScaler, autocast
```