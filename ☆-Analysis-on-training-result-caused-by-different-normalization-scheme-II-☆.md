## Comparison
使用ImageNet标准化与不使用标准化损失函数比较如下。
### Loss
#### rpn_cls
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpm4rousSz5CSD2sqlVrZATyFXV9kKfHW5JdCE8SZTehnsuVyBGSUhKuerfBrsaR.H.FSup0I6nFo5qZ9h08bRq*4!/b&bo=4gJrAuICawIDGTw!&rf=viewer_4)

#### rpn_box
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn.c6i0WSEymQ1ofPUt85zRVmfSI8QZvhIVixje5ARfSx*xBUoqRFAMxj5J3tC2z33w!!/b&bo=6AJpAugCaQIDCSw!&rf=viewer_4)

#### rcnn_cls
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn8tY32qia7y.y0Si5KeHwlbwyEQgwaLlVka7I9.dgV5.RyjkVrmTbxfdC1XKxVrn2w!!/b&bo=5gJrAuYCawIDCSw!&rf=viewer_4)

#### rcnn_box
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpm8tcMbZPBI5d6ksyZsNEYnajyFZ7xyQA8iQJ3JVT4arYo0Ro*f0yOw8AuU091Lx6fxdsMYPfSunQXS.uziCJG68!/b&bo=6wJqAusCagIDGTw!&rf=viewer_4)

### Evaluation
### ImageNet's Mean and Std & Without Normalization
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpmxIT4b**SQhrHn6NAn98RVNPQvml82nEWGkQemceMb78Y2pOnzhC.ocBsHnTfSQm0YjwcvdKn.Bc*g4RzGizWbc!/b&bo=TALgAUwC4AEDGTw!&rf=viewer_4)
### ImageNet's Mean and Std & ImageNet's Mean and Std of (1. 1. 1.)
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn79j8bmECsaLbrGqIkQR9e6VghAKSwSMIK6I5YF8fn.P92mzrg1uNmgkon7o1MDxaQ!!/b&bo=OALpATgC6QEDCSw!&rf=viewer_4)

### Conclusion
#### Loss
无论是rpn_cls还是rcnn_cls，其损失的波动情况均明显小于rpn_bbox和rcnn_bbox  
rpn_cls的损失均值明显低于rpn_bbox的损失均值
rcnn_cls的损失均值与rcnn_bbox的损失均值较为接近
通过损失比对图我们可以看到，不使用标准化比使用标准化的Loss可以下降的更低

#### Evaluation
通过测试效果比对图我们可以看到，不使用标准化的效果 > 使用ImageNet均值标准差的效果 > 使用ImageNet均值与全1标准差的效果

## 附录
### without avg mean and std
#### Config
- batchsize : 2
- flip_ratio : 0
- learning_rate : 1e-4
- img_mean : (0., 0., 0.)
- img_std : (1., 1., 1.)
- shuffle : False
- test_dataset_pad_mode : non-fixed

#### Loss
##### RPN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn8ZvU6A*JYsM4jWewawGd.x1k5Diwear0fKE05Qczl1pHjP4PowiqL1IFLn1YeWUdw!!/b&bo=5QJuAuUCbgIDCSw!&rf=viewer_4)
##### RCNN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn4ixAYzuJDiv5yxUkwVffHCJvIuA2zOfNbG1FdqokNzs3wT0SDPzVcHIy7dDKjcNIA!!/b&bo=7AJuAuwCbgIDCSw!&rf=viewer_4)

#### Evaluation results for bbox
##### Average Precision
| Batch |  AP  | AP50 | AP75 | APs |  APm  |  APl  |
|:-----:|:----:|:----:|:----:|:---:|:-----:|:-----:|
|   500 |  0.8 |  3.8 |  0.1 | nan |   0.0 |   0.8 |
|  1000 |  3.7 | 12.8 |  1.2 | nan |   0.5 |   4.3 |
|  1500 |  8.3 | 25.0 |  3.0 | nan |   3.7 |  11.1 |
|  2000 | 12.7 | 36.8 |  4.8 | nan |   5.8 |  15.1 |
|  2500 | 17.0 | 43.5 |  8.2 | nan |  14.3 |  17.7 |
|  3000 | 21.6 | 50.7 | 13.4 | nan |  16.7 |  23.4 |
|  3500 | 19.7 | 45.7 | 13.7 | nan |  15.6 |  20.9 |
|  4000 | 26.2 | 57.6 | 21.2 | nan |  22.5 |  26.5 |
|  4500 | 26.3 | 55.1 | 23.0 | nan |  23.7 |  27.2 |
|  5000 | 29.3 | 60.6 | 24.8 | nan |  29.1 |  29.3 |
|  5500 | 34.7 | 65.5 | 35.6 | nan |  35.9 |  33.2 |
|  6000 | 35.0 | 69.5 | 31.6 | nan |  25.8 |  35.5 |
|  6500 | 34.6 | 66.2 | 32.7 | nan |  27.6 |  34.0 |
|  7000 | 40.6 | 73.6 | 41.9 | nan |  35.0 |  39.9 |
|  7500 | 42.3 | 76.1 | 45.1 | nan |  37.9 |  41.9 |
|  8000 | 42.6 | 75.5 | 48.8 | nan |  36.1 |  42.6 |
|  8500 | 45.9 | 79.9 | 50.4 | nan |  41.2 |  45.1 |
|  9000 | 47.9 | 82.3 | 53.0 | nan |  42.1 |  47.3 |
|  9500 | 49.9 | 84.3 | 57.0 | nan |  41.4 |  49.1 |
| 10000 | 49.5 | 84.0 | 56.0 | nan |  41.7 |  48.5 |
| 10500 | 50.8 | 85.0 | 57.1 | nan |  45.9 |  49.7 |
| 11000 | 51.1 | 86.3 | 55.0 | nan |  42.7 |  50.3 |
| 11500 | 51.3 | 85.3 | 60.9 | nan |  42.5 |  50.4 |
| 12000 | 53.3 | 87.0 | 62.9 | nan |  46.7 |  52.5 |
| 12500 | 53.7 | 87.4 | 65.1 | nan |  46.0 |  52.7 |
| 13000 | 55.7 | 86.7 | 68.2 | nan |  47.0 |  55.0 |
| 13500 | 54.6 | 85.2 | 66.8 | nan |  46.2 |  54.2 |
| 14000 | 40.4 | 81.0 | 31.9 | nan |  38.0 |  39.6 |

##### Average Recall
| Batch |  AR1 | AR10 | AR100 | ARs |  ARm |  ARl |
|:-----:|:----:|:----:|:-----:|:---:|:----:|:----:|
|   500 |  0.5 |  3.3 |   5.3 | nan |  0.0 |  5.3 |
|  1000 |  5.0 | 15.9 |  17.9 | nan |  2.0 | 20.1 |
|  1500 | 13.1 | 22.7 |  25.0 | nan | 11.3 | 27.0 |
|  2000 | 16.3 | 27.5 |  29.8 | nan | 17.7 | 30.5 |
|  2500 | 20.1 | 33.3 |  35.7 | nan | 28.0 | 35.1 |
|  3000 | 24.6 | 39.2 |  41.2 | nan | 35.1 | 40.7 |
|  3500 | 22.3 | 36.8 |  39.1 | nan | 28.1 | 39.1 |
|  4000 | 27.3 | 42.1 |  44.0 | nan | 41.9 | 42.9 |
|  4500 | 25.6 | 40.5 |  42.5 | nan | 36.6 | 42.5 |
|  5000 | 28.8 | 45.1 |  46.4 | nan | 42.0 | 46.4 |
|  5500 | 31.1 | 47.2 |  48.7 | nan | 44.6 | 47.2 |
|  6000 | 31.6 | 48.6 |  49.9 | nan | 37.4 | 49.9 |
|  6500 | 30.6 | 49.8 |  51.3 | nan | 47.3 | 50.0 |
|  7000 | 34.1 | 52.9 |  54.2 | nan | 49.8 | 53.6 |
|  7500 | 34.2 | 54.1 |  55.0 | nan | 58.0 | 54.6 |
|  8000 | 33.8 | 53.0 |  53.6 | nan | 50.2 | 53.5 |
|  8500 | 35.6 | 56.4 |  57.2 | nan | 57.1 | 56.9 |
|  9000 | 36.3 | 57.8 |  58.4 | nan | 61.6 | 57.3 |
|  9500 | 37.7 | 60.9 |  61.6 | nan | 58.3 | 61.1 |
| 10000 | 37.0 | 59.7 |  60.5 | nan | 56.6 | 60.1 |
| 10500 | 37.8 | 61.3 |  61.9 | nan | 61.8 | 60.8 |
| 11000 | 38.4 | 61.7 |  62.4 | nan | 60.9 | 61.4 |
| 11500 | 38.5 | 61.8 |  62.7 | nan | 60.8 | 61.4 |
| 12000 | 39.2 | 62.7 |  63.2 | nan | 62.0 | 62.5 |
| 12500 | 39.1 | 63.4 |  64.0 | nan | 64.3 | 63.4 |
| 13000 | 40.4 | 65.0 |  65.4 | nan | 63.8 | 64.6 |
| 13500 | 39.3 | 63.1 |  63.6 | nan | 59.1 | 63.8 |
| 14000 | 33.7 | 49.4 |  49.5 | nan | 44.0 | 49.7 |

#### Comparison with before
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn*TPtgNjbfxgHWdZaRIaPl33r2RhK49Y5sauDBvqhcdozGdSm3n*nqss1oVevoxyng!!/b&bo=OgLVAToC1QEDCSw!&rf=viewer_4)

### avg mean and std of ImageNet
#### Config
- batchsize : 2
- flip_ratio : 0
- learning_rate : 1e-4
- img_mean : (123.675, 116.28, 103.53)
- img_std : (58.395, 57.12, 57.375)
- shuffle : False
- test_dataset_pad_mode : non-fixed

#### Loss
##### RPN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpm7swlrlmee2tcLf*z5ypdYhBKU8yx55hWeEDavrv0CPD5KxipJi9z7lz4xS*NO.NyOnGZatYf4NQuLLwef*aUjA!/b&bo=OwLJATsCyQEDGTw!&rf=viewer_4)
##### RCNN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPn3732zSqU3KzBAOljguEzsU.rplK1D66VbUIwJXsxVIBlskLO0KgT*wXwCdPWf4zxw!!/b&bo=NwLVATcC1QEDCSw!&rf=viewer_4)

#### Evaluation results for bbox
##### Average Precision
| Batch |  AP  | AP50 | AP75 | APs |  APm  |  APl  |
|:-----:|:----:|:----:|:----:|:---:|:-----:|:-----:|
|   500 |  1.5 |  6.2 |  0.2 | nan |   0.0 |   1.6 |
|  1000 |  3.9 | 15.3 |  1.0 | nan |   0.7 |   4.5 |
|  1500 |  6.5 | 19.5 |  2.7 | nan |   1.0 |   7.8 |
|  2000 | 12.7 | 34.8 |  5.0 | nan |   6.4 |  14.3 |
|  2500 | 14.0 | 37.4 |  6.6 | nan |   7.2 |  15.2 |
|  3000 | 14.8 | 39.8 |  7.1 | nan |   9.7 |  14.9 |
|  3500 | 16.0 | 39.5 |  9.2 | nan |  10.5 |  16.5 |
|  4000 | 19.7 | 46.7 | 12.7 | nan |  16.7 |  19.9 |
|  4500 | 17.1 | 44.6 |  8.1 | nan |  13.7 |  17.4 |
|  5000 | 26.6 | 56.0 | 20.6 | nan |  20.6 |  27.9 |
|  5500 | 27.3 | 59.9 | 20.6 | nan |  24.9 |  27.2 |
|  6000 | 26.6 | 58.3 | 19.1 | nan |  17.6 |  27.4 |
|  6500 | 27.8 | 58.2 | 23.0 | nan |  21.6 |  27.9 |
|  7000 | 32.2 | 64.2 | 29.6 | nan |  24.3 |  32.8 |
|  7500 | 34.7 | 68.1 | 30.4 | nan |  30.8 |  34.5 |
|  8000 | 35.7 | 66.3 | 34.8 | nan |  30.1 |  35.5 |
|  8500 | 37.6 | 71.7 | 36.2 | nan |  30.0 |  37.2 |
|  9000 | 35.5 | 70.7 | 28.5 | nan |  30.7 |  35.6 |
|  9500 | 40.8 | 75.2 | 41.5 | nan |  30.4 |  40.8 |
| 10000 | 38.3 | 73.5 | 37.0 | nan |  32.1 |  37.6 |

##### Average Recall
| Batch |  AR1 | AR10 | AR100 | ARs |  ARm |  ARl |
|:-----:|:----:|:----:|:-----:|:---:|:----:|:----:|
|   500 |  1.6 |  7.0 |   9.2 | nan |  0.2 |  9.9 |
|  1000 |  8.7 | 15.6 |  18.2 | nan |  4.6 | 20.0 |
|  1500 |  9.2 | 16.5 |  19.0 | nan |  4.1 | 21.0 |
|  2000 | 18.7 | 29.9 |  32.3 | nan | 17.0 | 33.9 |
|  2500 | 18.5 | 28.7 |  31.0 | nan | 15.2 | 32.9 |
|  3000 | 18.5 | 29.9 |  32.0 | nan | 22.2 | 31.6 |
|  3500 | 19.3 | 30.2 |  32.5 | nan | 18.8 | 33.3 |
|  4000 | 23.1 | 36.5 |  38.5 | nan | 27.9 | 38.4 |
|  4500 | 18.3 | 30.0 |  32.4 | nan | 16.2 | 33.8 |
|  5000 | 27.8 | 42.9 |  45.1 | nan | 39.0 | 45.4 |
|  5500 | 28.0 | 43.6 |  45.2 | nan | 40.1 | 44.6 |
|  6000 | 25.2 | 40.2 |  41.5 | nan | 25.7 | 42.3 |
|  6500 | 27.8 | 43.8 |  45.3 | nan | 43.1 | 44.5 |
|  7000 | 30.2 | 47.0 |  48.7 | nan | 40.4 | 48.7 |
|  7500 | 31.3 | 48.6 |  49.9 | nan | 44.0 | 50.1 |
|  8000 | 31.4 | 48.3 |  49.7 | nan | 46.6 | 49.2 |
|  8500 | 32.1 | 49.6 |  50.5 | nan | 41.5 | 50.4 |
|  9000 | 30.2 | 47.6 |  48.7 | nan | 42.9 | 48.0 |
|  9500 | 33.5 | 51.8 |  52.5 | nan | 40.2 | 52.2 |
| 10000 | 31.3 | 49.3 |  50.3 | nan | 42.6 | 50.2 |

#### Comparison with before
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/90yfO.8bOadXEE4MiHsPnyu8dulCyJ5laj8Dcm9GdsNOoS*2inbyy.bxrWNjgoTxeH4mTU7hc4kjek.EW.8F8g!!/b&bo=RQLhAUUC4QEDCSw!&rf=viewer_4)

### avg mean of ImageNet and avg std of (1. 1. 1.)
#### Config
- batchsize : 2
- flip_ratio : 0
- learning_rate : 1e-4
- img_mean : (123.675, 116.28, 103.53)
- img_std : (1., 1., 1.)
- shuffle : False
- test_dataset_pad_mode : non-fixed

#### Loss
##### RPN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpm.bkS2YN.5XqOa8lHCcI0TaXGGn2FJ0jID1AgvAXvzY5Pi*AJbqOcKnJM6xGqlDrFQlEh*qw8eFUDOUpBj7AzhI!/b&bo=PALTATwC0wEDGTw!&rf=viewer_4)
##### RCNN
![](http://m.qpic.cn/psc?/fef49446-40e0-48c4-adcc-654c5015022c/U9VSE8DftkGCrX.UXUSpm86fIPmTPmy8LgsYKO8TfBb5i3CZ5ISh5M1Z2Z29*esN2zjXP7ENyxtsudas.pcwQeEEJJkU7XWXlTa6394YYfM!/b&bo=XwLwAV8C8AEDGTw!&rf=viewer_4)

#### Evaluation results for bbox
##### Average Precision
| Batch |  AP  | AP50 | AP75 | APs |  APm  |  APl  |
|:-----:|:----:|:----:|:----:|:---:|:-----:|:-----:|
|   500 |  1.0 |  4.3 |  0.1 | nan |   0.0 |   1.0 |
|  1000 |  3.1 | 12.9 |  0.7 | nan |   0.5 |   3.9 |
|  1500 |  4.1 | 14.2 |  1.4 | nan |   0.6 |   5.1 |
|  2000 |  9.8 | 27.3 |  4.0 | nan |   4.6 |  11.2 |
|  2500 | 10.3 | 30.5 |  3.5 | nan |   6.3 |  11.4 |
|  3000 | 13.7 | 37.9 |  5.6 | nan |   9.3 |  14.3 |
|  3500 | 13.1 | 32.9 |  8.3 | nan |  10.5 |  14.1 |
|  4000 | 20.1 | 46.8 | 13.1 | nan |  15.9 |  20.6 |
|  4500 | 18.2 | 47.1 |  9.1 | nan |  12.9 |  18.8 |
|  5000 | 22.6 | 50.4 | 17.2 | nan |  17.3 |  23.3 |
|  5500 | 26.5 | 54.4 | 23.4 | nan |  23.9 |  26.2 |
|  6000 | 23.7 | 52.8 | 18.6 | nan |  15.0 |  25.5 |
|  6500 | 24.6 | 51.3 | 21.1 | nan |  17.4 |  25.8 |
|  7000 | 27.3 | 57.7 | 22.7 | nan |  23.7 |  27.6 |
|  7500 | 27.6 | 56.7 | 24.6 | nan |  20.7 |  28.6 |
|  8000 | 28.3 | 58.3 | 26.0 | nan |  21.9 |  28.8 |
|  8500 | 27.8 | 59.2 | 22.0 | nan |  21.4 |  28.2 |
|  9000 | 31.5 | 63.4 | 26.1 | nan |  27.9 |  31.2 |
|  9500 | 31.8 | 62.4 | 29.7 | nan |  27.4 |  31.8 |
| 10000 | 30.5 | 61.8 | 28.1 | nan |  30.4 |  29.9 |

##### Average Recall
| Batch |  AR1 | AR10 | AR100 | ARs |  ARm |  ARl |
|:-----:|:----:|:----:|:-----:|:---:|:----:|:----:|
|   500 |  0.6 |  3.9 |   5.7 | nan |  0.0 |  5.8 |
|  1000 |  5.9 | 12.4 |  14.6 | nan |  2.6 | 15.8 |
|  1500 |  7.2 | 14.2 |  16.6 | nan |  6.7 | 17.1 |
|  2000 | 13.7 | 23.3 |  26.0 | nan | 14.9 | 26.8 |
|  2500 | 14.6 | 24.8 |  27.0 | nan | 13.7 | 27.9 |
|  3000 | 19.1 | 31.4 |  33.7 | nan | 24.0 | 33.4 |
|  3500 | 16.6 | 28.5 |  30.8 | nan | 24.1 | 30.2 |
|  4000 | 23.4 | 36.5 |  38.8 | nan | 33.4 | 38.0 |
|  4500 | 18.8 | 30.8 |  32.9 | nan | 19.2 | 33.4 |
|  5000 | 24.7 | 38.7 |  41.4 | nan | 35.4 | 41.4 |
|  5500 | 27.7 | 41.2 |  43.7 | nan | 34.4 | 43.2 |
|  6000 | 24.4 | 38.6 |  40.3 | nan | 27.5 | 40.6 |
|  6500 | 25.0 | 38.9 |  41.2 | nan | 33.8 | 41.3 |
|  7000 | 27.7 | 42.8 |  45.4 | nan | 39.0 | 45.5 |
|  7500 | 28.0 | 43.3 |  45.9 | nan | 42.0 | 45.4 |
|  8000 | 28.5 | 44.7 |  46.9 | nan | 41.6 | 46.3 |
|  8500 | 28.1 | 43.6 |  45.0 | nan | 35.7 | 44.3 |
|  9000 | 30.0 | 46.3 |  48.1 | nan | 42.8 | 48.0 |
|  9500 | 30.0 | 46.3 |  48.0 | nan | 41.4 | 47.8 |
| 10000 | 29.4 | 45.1 |  47.1 | nan | 44.2 | 46.5 |

