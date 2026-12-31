---
date: 2026-10-18
---
你可以先把 **socket（套接字）理解为：程序用来收发网络数据的一个通信端点**。
严格来说，Socket API 是操作系统提供给应用程序的编程接口，不是 TCP/IP 分层模型中的一个独立协议层。
#P74
注意：
2、链路层及以上的相关协议设计重点要掌握设计思想和要解决的问题

## 物理层
>传输bit

一、机械特性：传输介质，物理连接形式等
二、功能特性：物理接口的功能定义
三、电气特性：数据到信号的实现，包含信号编码与调制
四、过程特性：通信过程实现的规定，包含收发协定、时钟同步等
## 数据链路层
>传输帧
### 功能

链路管理、帧定界、流量控制、差错控制、分割数据和控制信息、寻址
### 1.点对点信道

 点对点信道基本功能
（1）封装成帧
（2）透明传输：不对数据进行拆分、压缩、加密等处理，可以传输各种bit流。
（3）差错校验
	帧检验序列（冗余码仅能做到无差错接受，而非可靠传输（有可能根本没传过来））	FCS(Frame Check Sequence)不等于CRC，后者

典型的点对点信道协议即PPP协议：

一、PPP协议内容
1. PPP封装：将IP数据报封装到串行链路的协议；
2. LCP：负责 PPP 链路的建立、配置、维护和终止；
3. NCP：负责在 PPP 链路已经建立之后，对网络层协议进行配置。
![[database/IMAGE/Pasted image 20261229203534.png|488]]
不同的“协议”字段表示信息部分为LCP/NCP/IP数据报
二、PPP协议的物理层实现
协议帧在物理层上串行传输传输有两种方式：

| 方式       | 特点                              | 典型场景               |
| -------- | ------------------------------- | ------------------ |
| **异步传输** | 以**字节/字符**为单位，靠起始位/停止位定界，没有统一时钟 | 拨号 modem、RS-232 串口 |
| **同步传输** | 以**比特流**连续传输，收发靠时钟同步，帧靠标志序列定界   | SONET/SDH、同步串行链路   |

### 2.共享信道

一、 媒体共享技术（p84）
-  静态划分信道(确定复用) 
	-  频分复用（波分复用）FDM 
	-  时分复用 TDM
	- 码分复用 CDMA：每个站分配的码片序列不仅必须各不相同， 并且还必须互相正交(orthogonal)
- 动态媒体接入控制（统计复用） 
	-  随机接入，[[CSMA|如CSMA/CD CSMA/CA]]
	-  受控接入 ，如多点线路探询(polling)， 或轮询。

二、以太网v2协议
![[database/IMAGE/Pasted image 20261230150239.png|609]]
- 类型:标注数据协议类型
现代以太网交换机不同于集线器，采用全双工通信，不再是共享信道。

![[database/IMAGE/Pasted image 20261230153932.png|439]]
## 网络层

>互联网指用路由器进行互联的网络。
### 简单的传输网络及硬件

ARP：IP地址到MAC地址的映射构建
DNS：域名到IP的解析映射
ICMP: ip层用于检测网络问题


![[network.drawio]]

| 位置          | 源 MAC   | 目的 MAC  | 源 IP         | 目的 IP        | TTL |
| ----------- | ------- | ------- | ------------ | ------------ | --- |
| A → S1 → R1 | MAC-A   | MAC-R1L | 192.168.1.10 | 192.168.2.20 | 64  |
| R1 → R2     | MAC-R1R | MAC-R2L | 192.168.1.10 | 192.168.2.20 | 63  |
| R2 → B      | MAC-R2R | MAC-B   | 192.168.1.10 | 192.168.2.20 | 62  |
交换机本身不会重新封装以太网帧，只是分岔口的重定向，另外有FCS校验等功能；

>[!quote]- 网卡
>#### 适配器（网卡Network Interface Card）
>功能：
>- 进行串行/并行转换。 
>-  对数据进行缓存。
>-  在计算机的操作系统安装设备驱动程序。
>-  实现以太网协议
>![[Pasted image 20261019102050.png|463]]

>[!quote]- 以太网交换机
>| 比较        | 集线器 Hub      | 网桥 Bridge       |
| --------- | ------------ | --------------- |
| OSI 层次    | 物理层          | 数据链路层           |
| 处理对象      | 电信号或物理层信号    | 以太网帧            |
| 识别 MAC 地址 | 否            | 是               |
| 转发方式      | 通常复制到其他端口    | 根据 MAC 地址表选择性转发 |
| 碰撞域       | 所有端口属于同一个碰撞域 | 不同网段的碰撞域可以分开    |
| 隔离广播      | 否            | 通常不隔离同一二层网络的广播  |
交换式集线器（常称为**以太网交换机**，本质为多接口网桥）
>- 全双工、无碰撞
>- USB Hub不同于集线器，主机掌握通信主动权，采用定期轮询等方式通信。

>[!quote]-  家用路由器
>家用路由器一般集成了多种功能：
>- WIFI AP
>- IP路由 & NAT
>- DHCP
>- 二层以太网交换机

>[!quote]- 主机如何加入网络
>主机A连接到路由器R的WIFI后，R获得MAC_A并通过DHCP(Dynamic Host Configuation Protocol)协议为A动态分配IP_A，并提供自身的IP_R。然后A通过ARP广播获MAC_A.

### IP协议
>IP协议是基于虚拟互联网络（即逻辑互联网络），虚化了网络异构细节，便于管理。

#### IPv4
- MTU（Maximum Trassmition Unit）,规定为**576**字节（512+60+4（裕量）），否则分片。
  1500： 一个以太网帧的最大载荷（也就是里面装的 IP 数据报）；

##### IP划分
一、两级IP
规定第一字节范围和固定的网络号/主机号位数。

| 类别  | 开头二进制位 | 第一字节范围  | 网络号 / 主机号       |
| --- | ------ | ------- | --------------- |
| A 类 | `0`    | 0～127   | 8 bit / 24 bit  |
| B 类 | `10`   | 128～191 | 16 bit / 16 bit |
| C 类 | `110`  | 192～223 | 24 bit / 8 bit  |
| D 类 | `1110` | 224～239 | 组播地址            |
| E 类 | `1111` | 240～255 | 保留用途            |
其中又有划分处本地地址和全球地址，如192.168.0.0~192.168.255.255，10.0.0.0~10.255.255.255等。

二、三级IP（划分子网，subnetting）
考虑到两级IP地址利用率低，路由表庞大，于是从主机号中划分几位作为子网号，使用子网掩码确定子网，网络地址  = IP地址 & 子网掩码，默认子网掩码即网络号。

三、CIDR(Classless Inter-DomainRouting)
使用网络前缀代替网络号和子网号，如A类地址可用  $IP/8$ 表示；
- CIDR 把网络前缀都相同的连续的 IP 地址组成 “CIDR 地址块”，将前缀作为统一入口，由此可以形成多级的“路由聚合”（超网）。

#### IP层协议

一、ICMP控制协议
ICMP就是一个“错误侦测与回报机制”，其 目的就是让主机或路由器能够检测网路的连线 状况（网络通不通、主机是否可达、路由是否 可用），应用如 $PING$ 命令等。

二、路由选择协议
考虑到资源消耗和信息安全，因特网采用分层的IP路由协议，比如一个路由聚合的超网，称之为自治系统（Autonomous System)。
![[database/IMAGE/Pasted image 20261230192146.png|471]]


1.内部网关协议（IGP）
- RIP(Routing Information Protocol)
	- 基于UDP的应用层协议；
	- 基于距离定义的路由选择（即跳数多少）
	- 路由器仅与相邻路由器交换路由表，依次更新，形成全部路由信息；好消息收敛快，坏消息收敛慢。
- OSPF（Open Shortest Path First）
	- 路由器在链路状态发生变化时，通过泛洪在系统范围内广播周围自身到周围路由器的链路状态信息，由此建立统一的路由表。
	- 为进一步缩小路由开销，OSPF将AS进一步划分为多个区域。
	- OSPF特点：基于IP数据报传输，更新收敛较快；
	- ![281](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20344%20282%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2282%22%20y%3D%226%22%20width%3D%22180%22%20height%3D%22100%22%20rx%3D%2212%22%20fill%3D%22%230D9488%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%230D9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22172%22%20y%3D%2223%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22%230D9488%22%3EArea%200%EF%BC%88%E9%AA%A8%E5%B9%B2%E5%8C%BA%E5%9F%9F%EF%BC%89%3C%2Ftext%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20stroke-width%3D%221.6%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M130%2059%20H214%22%2F%3E%3Cpath%20d%3D%22M130%2059%20L105%20119%20M214%2059%20L239%20119%22%2F%3E%3Cpath%20d%3D%22M105%20149%20V185%20M239%20149%20V185%22%2F%3E%3C%2Fg%3E%3Crect%20x%3D%22111%22%20y%3D%2242%22%20width%3D%2238%22%20height%3D%2234%22%20rx%3D%227%22%20fill%3D%22%230D9488%22%20stroke%3D%22%230D9488%22%2F%3E%3Cpath%20d%3D%22M119%2059%20h22%20m-7%20-5%207%205%20-7%205%20m-7%20-10%20-7%205%207%205%22%20stroke%3D%22white%22%20stroke-width%3D%221.3%22%20fill%3D%22none%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%2F%3E%3Crect%20x%3D%22195%22%20y%3D%2242%22%20width%3D%2238%22%20height%3D%2234%22%20rx%3D%227%22%20fill%3D%22%230D9488%22%20stroke%3D%22%230D9488%22%2F%3E%3Cpath%20d%3D%22M203%2059%20h22%20m-7%20-5%207%205%20-7%205%20m-7%20-10%20-7%205%207%205%22%20stroke%3D%22white%22%20stroke-width%3D%221.3%22%20fill%3D%22none%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%2F%3E%3Crect%20x%3D%226%22%20y%3D%22108%22%20width%3D%22161%22%20height%3D%22166%22%20rx%3D%2212%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2394A3B8%22%20stroke-dasharray%3D%225%204%22%2F%3E%3Crect%20x%3D%22177%22%20y%3D%22108%22%20width%3D%22161%22%20height%3D%22166%22%20rx%3D%2212%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2394A3B8%22%20stroke-dasharray%3D%225%204%22%2F%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20font-weight%3D%22600%22%3E%3Ctext%20x%3D%2286%22%20y%3D%22252%22%3EArea%201%3C%2Ftext%3E%3Ctext%20x%3D%22258%22%20y%3D%22252%22%3EArea%202%3C%2Ftext%3E%3C%2Fg%3E%3Crect%20x%3D%2280%22%20y%3D%22115%22%20width%3D%2250%22%20height%3D%2230%22%20rx%3D%227%22%20fill%3D%22%23D97706%22%20fill-opacity%3D%22.15%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22105%22%20y%3D%22134%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22%23D97706%22%3EABR%3C%2Ftext%3E%3Ccircle%20cx%3D%22105%22%20cy%3D%22201%22%20r%3D%2216%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.18%22%20stroke%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%2268%22%20cy%3D%22224%22%20r%3D%2213%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.18%22%20stroke%3D%22%2364748b%22%2F%3E%3Cpath%20d%3D%22M105%20217%20L68%20224%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22105%22%20y%3D%22205%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ER%3C%2Ftext%3E%3Ctext%20x%3D%2268%22%20y%3D%22228%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ER%3C%2Ftext%3E%3Crect%20x%3D%22214%22%20y%3D%22115%22%20width%3D%2250%22%20height%3D%2230%22%20rx%3D%227%22%20fill%3D%22%23D97706%22%20fill-opacity%3D%22.15%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22239%22%20y%3D%22134%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22%23D97706%22%3EABR%3C%2Ftext%3E%3Ccircle%20cx%3D%22239%22%20cy%3D%22201%22%20r%3D%2216%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.18%22%20stroke%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%22276%22%20cy%3D%22224%22%20r%3D%2213%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.18%22%20stroke%3D%22%2364748b%22%2F%3E%3Cpath%20d%3D%22M239%20217%20L276%20224%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22239%22%20y%3D%22205%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ER%3C%2Ftext%3E%3Ctext%20x%3D%22276%22%20y%3D%22228%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ER%3C%2Ftext%3E%3Ctext%20x%3D%22172%22%20y%3D%2293%22%20text-anchor%3D%22middle%22%20fill%3D%22%230D9488%22%20font-size%3D%2210%22%3E%E8%BF%9E%E6%8E%A5%E5%90%84%E9%9D%9E%E9%AA%A8%E5%B9%B2%E5%8C%BA%E5%9F%9F%3C%2Ftext%3E%3C%2Fsvg%3E)
	- ABR（区域边界路由器）：负责连接不同区域、传递跨区域路由信息。
	- DR/BDR（指定路由器/备份指定路由器）：专门负责Area内链路状态信息广播
	
2.外部网关协议(OGP)
- eBGP
- 
3.IP多播
基于IGMP协议，让路由器知道本局域网参与多播组的主机状态。

#### IPv6
- 不同于IPv4，IPv6分片在源端进行，它本身不分片，如果发送包>1500,路由器会直接丢弃，并返回错误。
- IPv6寻址：
	- 单播
	- 组播
	- 任播（根据路由协议，最优化多选一）
![[database/IMAGE/Pasted image 20261116111512.png]]

### Others

一、网络层安全协议
IP层本身并没有提供数据加密、完整性等保护，由此引入IPsec协议簇，要求实现：
- 数据机密性
- 数据完整性
- 数据来源认证
IPsec（IPv6强制）实现：
- Transport Mode
  在整个运输层报文段的前后分别添加若干控 制信息（ESP加密），再加上 IP 首部，构成 IP 安全数据报。
- Tunnel Mode
  在原始的 IP 数据报的前后分别添加若干控 制信息，再加上新的 IP 首部，构成一个 IP 安全数据报。（该方法常用来实现VPN）


二、VPN
基于专用IP地址（本地地址）的网络传输成为专用网，专用网利用公共互联网实现互联互通，这样的专用网又称为虚拟专用网（Virtual Private Network）。

链路层VPN隧道协议：
        --- MPLS（Multiple Protocol Label Switching）
- 位于链路层和网络层之间（更偏向链路层含义）
- 由标签决定的控制转发过程（Label Switching Path），类似于ip的别名，（长路由表---短标签表）可以因地制宜控制转发路径、流量走向等。
```
普通 IP 包
   ↓
入口 A：压入标签 100
   ↓
中间 B：将标签 100 换成标签 200
   ↓
出口 C：移除标签，继续按 IP 转发
```

三、SDN（Software Defined Network）---远程集中的大脑
![[database/IMAGE/Pasted image 20261109195231.png|335]]

![[database/IMAGE/Pasted image 20261109195347.png|260]]



## 运输层

>- 可diy；
>- IP层解决主机之间通信；运输层解决应用进程之间的通信。
>- 运输层向高层用户屏蔽了下面的网络核心细节（如网络拓扑、路由协议等）;

### TCP
>- Transmission Control Protocol
>- 面向连接，仅提供单播
>- 在操作系统内核实现

#### 发送重传机制
> [!quote]-
> - ARQ（Automatic Repeat reQuest，自动重传请求协议）
> ![[database/IMAGE/Pasted image 20261116112836.png]]
> 
> 简单，但信道利用率低
> ![[database/IMAGE/Pasted image 20261116113205.png]]
> 
> $$
> 信道利用率U = \dfrac{T_D}{T_D+RTT+T_A}
> $$
> 
> $$
> TCP吞吐量 = \dfrac{W\times8bit}{T_D+RTT+T_A}
> $$
> 
> 
> 考虑到单独发送应答的数据利用率低下，有累计确认/延时确认（TCP强制要求功能）
> 
> ![[database/IMAGE/Pasted image 20261116122728.png]]
#### TCP首部
- 不同于IP，TCP首部校验和包含数据部分；
- 数据偏移：4bit，单位4Byte，最大偏移60Byte，即最大IPv4首部；
- MSS:Maximum Segment Size ，最大报文段长度。
>[!quote]-
![[database/IMAGE/Pasted image 20261123105029.png]]
#### 滑动收发窗口
>[!quote]- 
![[database/IMAGE/Pasted image 20261123111831.png|681]]

#### 小包发送
发送方糊涂窗口综合症：
应用端把数据逐字节发送到TCP缓存，TCP逐字节发送，有效载荷比例很低；
解决：Nagle算法：
>![[database/IMAGE/Pasted image 20261123192502.png|375]]

接收方糊涂窗口综合症：
![[database/IMAGE/Pasted image 20261123192555.png|388]]
#### 拥塞控制
--- Congection Control
![[database/IMAGE/Pasted image 20261123192331.png|455]]
1. 慢开始和拥塞避免算法
TCP发送窗（即单次报文段数量） = min{cwnd，rwnd}
![[database/IMAGE/Pasted image 20261123193936.png|661]]

##### 网络层成因的拥塞

路由器尾部丢弃策略：
1. 直接丢弃
   往往导致连串分组丢失，使多组TCP同时进入拥塞控制的慢开始状态，之后又同时达到高峰，产生拥塞（这在TCP术语中成为全局同步）。
2. 解决方案：AQM---Active Queue Management
   eg：RED---Random Early Detection
   ![[database/IMAGE/Pasted image 20261123230340.png|348]]
#### TCP连接管理
- TCP连接阶段：建连、传输、放连
>[!quote]- 三次握手
![[database/IMAGE/Pasted image 20261123200519.png|499]]

>[!quote]- 四次挥手
>A finish后，B仍可发送数据，否则可直接发送挥手，即三次挥手。
>![[database/IMAGE/Pasted image 20261123201126.png]]

### Others

一、 Multipath TCP
---同时建立两个TCP子流，实现跨网络的无间断连接。
二、输层安全协议

$$
\underbrace{应用层(http)--SSL/TLS}_{\text{https}}-----网络层
$$

SSL（Secure Sockets Layer）提供的安全服务：
服务器、客户端鉴别，数据加密。
>Socket 是通信端点（endpoint）的编程抽象。一个 socket 绑定了一个 IP 地址和端口号，从而唯一标识网络中的一个通信端点。应用进程通过 socket 调用操作系统提供的网络功能，不需要直接操作 TCP/IP 协议栈。

![[database/IMAGE/Pasted image 20261123203117.png|449]]


### UDP
---User Datagram Protocol
- 面向无连接，提供单播，广播（定向/受限广播？），组播
- 鉴 于 IPv4标准MTU值为576字节,所以在进行Internet的UDP编程时.最好将UDP的数据长度控制在548字节 (576-8-20)以内.
- 伪首部并不存在，只是为了计算校验和虚构出来的；
- 区别于TCP：面向报文、无确认重传、无拥塞控制、加上首部就直接发。
>[!quote]- UDP head
![[database/drawio/UDP head.drawio|UDP head]]
## 应用层

区域名服务器：保存本区ip和域名映射；
每个域名服务器都维护一个高速缓存服务器；
![[database/IMAGE/Pasted image 20261130104637.png|515]]

```mermaid
flowchart LR
    Init[加载配置] --> Check{参数合法?}
    Check -->|是| Run[执行任务] --> Retry{成功?} -->|是| Out[/输出结果/]
    Retry -->|重试| Run
    Check & Retry -->|失败| Err[记录错误]
```
![[database/IMAGE/Pasted image 20261130105940.png|422]]

客户端---本地DNS：递归查询（直接从下一级获得IP结果）
本地DNS---域名服务器：迭代查询（DNS返回要查询的下一级DNS）

### FTP
---File Transfer Protocol

主动模式：sever主动
被动模式：sever被动等client起TCP的数据连接

![[database/IMAGE/Pasted image 20261130115008.png]]
### NFS
![[database/IMAGE/Pasted image 20261130114440.png|407]]


### TFTP
Triviral FTP /琐碎的/
基于UDP，传输应用层协议类似简化的TCP。

### 万维网
万维网是一个大规模的、联机式的、分 布式的信息储藏所，不是网络，它通过链接的方式获取特定站点的特定信息，链接协议（即客户端和服务器的交互协议）为**http**（hypertxt transfer protocol，基于TCP）。
一、HTTP
 HTTP 是面向正文的 (text-oriented)， 因此在报文中的每一个字段都是一些 ASCII 码串，因而每个字段的长度都是 不确定的。

二、正向代理服务器（万维网高速缓存）代理客户端发送请求。（直接返回已缓存数据）
三、session/cookie
服务端/客户端存储的用户数据，再次访问时客户端http报文会加上cookie和sessionID。
四、etc
XML：对html的补充，适用于表格等结构化数据；
JSON：比xtml更简单，应用最广；
五、CDN（Content Delivery Network）
服务器租用来存放静态网页，均衡负载和时间，优化客户端体验。
六、email
发送协议：
smtp，基于tcp，面向连接，客户-服务器方式；
接收协议：
pap3，imap
电子邮件安全：pgp协议（preety good protocol）

七、SNMP
--简单网络管理协议
![[database/IMAGE/Pasted image 20261207215336.png|609]]


## 网络安全

一、对称密钥系统
加密密钥和解密密钥使用相同的密码体制，
二、公钥密码体制
使用不同的加密密钥和解密密钥，