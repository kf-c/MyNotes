以下量除非特别说明，否则默认为在坐标系I下的量在B坐标系下的分量

### Question

K的计算
频谱泄露？

## 9.29
- 确定测量量含义：角速度（mpu相对上一时刻位置的角度差值，以自身为坐标系）$\omega_h$（即mpu6050测得角速度值，假设其与机体坐标B一致） 
- 对机体角速度的坐标推导：
  $$\dot{n_h} = R^T\dot n_h^I = \omega_h×n_h + \Theta\dot\omega_h  {\tag1}$$
其中$n_h$为固定飞轮时，机体总的角动量，$\Theta$为飞轮固定时机体在B下相对支点O的张量矩。
### 10.09
- MPU6050 测量的是芯片相对于惯性系的转动，并用芯片自身的三个轴报告分量
## 10.11

由（1）得：
$$\omega_h×n_h + \Theta\dot \omega_h
+ \omega_w×n_w + \Theta_w\dot \omega_w
= Mg^B  \tag{A}
$$


其中$\Theta_w$为B下飞轮相对质心的转动惯量（$\Theta$中已经包含飞轮相对支点的转动惯量）

对飞轮有：
$$\tau = \Theta_w\dot \omega_w + \Theta_w\dot \omega_h \tag{B}$$ 联立AB得：
$$\omega_h×n_h + \omega_w×n_w + \hat\Theta\dot \omega_h
= Mg^B - \tau \tag{A}
$$
## 10.14
进行到（23）
（24）？

## 12.9 go on
### add
#### 欧拉角
 记欧拉角 $\phi = (\alpha, \beta, \gamma)^T$，则坐标系I绕z轴旋转 $\alpha$, 再绕I’的y轴旋转 $\beta$,再绕I''的x轴旋转 $\gamma$,最终得到I''',即坐标系B.用矩阵 ${}^B_I R$ 表示该坐标变换过程。
### process
#### R的获取
由加速度计测出重力投影，反解欧拉角：
$$
\begin{cases}
\hat{g}_x = g_0 \sin\beta \\
\hat{g}_y = -g_0 \sin\gamma \cos\beta \\
\hat{g}_z = -g_0 \cos\gamma \cos\beta
\end{cases}
$$
考虑到加速度计受高频噪声和震动干扰大，而陀螺仪积分容易漂移，所以单片机里跑一个**融合滤波器**（入门最常用**互补滤波**或 **Mahony / 卡尔曼滤波**），把两者扬长避短拼在一起。用最直观的一维互补滤波写出来，本质就是加权平均： 
$$
\theta[k] = \underbrace{0.98 \cdot \big(\theta[k-1] + \dot{\theta}_{\text{gyro}} \cdot \Delta t\big)}_{\text{短期动态主要信丝滑的陀螺仪}} + \underbrace{0.02 \cdot \theta_{\text{acc}}[k]}_{\text{长期靠重力慢慢把漂移拉回来}}
$$
