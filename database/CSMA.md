## CSMA/CD
[[Computer Network B]]
Carrier Sense Multiple Access with Collision Detection(载波监听多点接入/碰撞检测)

![[Pasted image 20261019100939.png|422]]
![[database/IMAGE/Pasted image 20261230140513.png|425]]
#### CSMA/CD特性
- 使用 CSMA/CD 协议的以太网不能进行全 双工通信而只能进行双向交替通信（半双 工通信）
- 每个站在发送数据之后的一小段时间内， 存在着遭遇碰撞的可能性（即争用期）。
-  这种发送的不确定性使整个以太网的单位 时间平均通信量(吞吐率)远小于以太网的最 高数据率。
争用期= $2\tau$ ($\tau$为AB两点信号单程时间)，经过争用期这段时间还没有检测到碰撞， 才能肯定这次发送不会发生碰撞