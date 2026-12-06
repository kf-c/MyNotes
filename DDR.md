DDR，即Double Data Rate，在上升沿传一次数据，在下降沿再传一次数据。
民用内存条结构如下：
![[database/drawio/DDR.drawio|DDR]]

民用CPU每次读写内存的最小单元（缓存行Cache Line）固定为64Byte(即512bit)，数据位宽为128bit。对DDR5，需要两根内存条（32bit * 2 * 2）才能占满128bit带宽，对单通道，需要16拍（32bit*16）才能到64Byte缓存行，即BL=16（突发长度Burst Length，对三连发m4a1，称之为3-round burst）。
>若内存条超过两根，由于128bit带宽限制，实际收发采用时分复用。


DDR5 Die内部实现如下：
由
$$
6400MT/s = 400M/Hz \times16
$$
提高BL，即提高频率；相应地，为恰好满足128bit带宽，**降低单通道位宽**（x bit）。
![[database/IMAGE/Pasted image 20261206180309.png]]
**`CL`**（CAS Latency，列寻址延迟）的意思是：内存收到读列指令后，必须准备 `CL` 个真实时钟周期，才能吐出第 1 个数据;对于随机读取场景，时序延迟更为重要。
$$
真实首次响应延迟 (ns)=CL 时序值×2000​\div等效频率 (MT/s)
$$