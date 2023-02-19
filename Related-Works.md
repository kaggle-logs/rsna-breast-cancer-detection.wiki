- https://www.kaggle.com/code/hengck23/notebooke04a738685


- https://www.kaggle.com/datasets/hengck23/for-tpu-efficientb4-debug
を見ると（この人はLB〜0.5くらい）、
- batch_size = 32
- epoch = 13
  -  pfbeta : 

<img src="https://user-images.githubusercontent.com/19812756/219665892-3d387e22-e977-4e77-950e-7251a5796eae.png"> 

という感じだった。1 epoch 12分？？と思ったが
```
Quadro RTX 8000', major=7, minor=5, total_memory=48576MB, multi_processor_count=72
```
とあって、40GBのGPUをぶん回しているっぽい。

- Fold は0, 1 回
- 12epoch
- pfbeta は最大0.116