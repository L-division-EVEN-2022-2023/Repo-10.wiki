 # A. Pugh chart


Objectives | Weights
-- | --
Safety | 9
size | 6
Notification efficiency | 7
sensor selectivity | 8
Cost | 6


Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4
-- | -- | -- | -- | -- | --
Safety | 9 | (+) | (+) | datum | (+)
size | 6 | 0 | (-) | datum | 0
Notification efficiency | 7 | 0 | (+) | datum | (+)
sensor selectivity | 8 | (+) | 0 | datum | (-)
Cost | 6 | (+) | (-) | datum | (-)
Score(+) |   | 23 | 16 | 0 | 16
Score (-) |   | 0 | 12 | 0 | 14
Total |   | 23 | 4 | 0 | 2


# B. Justifications
![image](https://user-images.githubusercontent.com/130434198/236388356-69cb0c5f-b843-4698-ba24-b021ced68e34.png)


# C. Selected design 
![f1](https://user-images.githubusercontent.com/130434198/236388503-a2edccd3-8772-4e65-ad74-f8098c47881e.jpeg)
![f2](https://user-images.githubusercontent.com/130434198/236388528-6ac3b7d0-91ba-482f-8e39-056200c089c3.jpg)


# D. Product architecture
## 1.Functional Clustering 
![image](https://user-images.githubusercontent.com/130434198/236389813-2139cac8-8735-4caa-89cd-de8d1ef09195.png)
## 2.subsystem

SL. No. | Subsystem
-- | --
1 | Sensing unit
2 | alerting unit
3 | safety unit

## 3.Interaction Details


Sensing unit | Alerting unit | Safety unit
-- | -- | --
Spatial | no | no
Data | yes | yes
Material | no | no
  |   |  
  |   |  
Alerting unit | Sensing unit | Safety unit
Spatial | no | no
Data | yes | no
Material | no | no
  |   |  
Safety unit | Alertng unit | sensing unit
Spatial | no | no
Data | no | yes
Material | no | no









