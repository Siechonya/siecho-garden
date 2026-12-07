---
{"dg-publish":true,"permalink":"/__AAA_Space Physics/流体力学/CH.2 流体运动的描述/","noteIcon":"default","created":"2026-06-15T17:06:01.382+08:00","updated":"2026-12-04T14:04:18.769+08:00","dg-note-properties":{}}
---



# 1 流体运动学的两种描述
>**Lagrange 描述**：随体坐标系，描述系统 ($system$). 物理量 $f=f(a,b,c,t)$。每个质点的 $(a, b, c)$ 是不变的。

在 $t_0$ (一般认为 $t_0=0$) 时刻经过点 ($x, y, z$) 的质点: $\vec x=(x, y, z)=\vec x(a,b,c,t_0)$，此时可以做标记 $\vec x|_{t_0}=(a,b,c)$。或者说：
$$
\begin{array}{l} a=a(x,y,z,t_0) \\ b=b(x,y,z,t_0) \\ c=c(x,y,z,t_0) \end{array}
$$

>**Euler 描述**：空间坐标系, 描述控制体 ($control\ volume$). $t$ 时刻流经空间固定位置 ($x, y, z$) 的质点: $F=F (x, y, z, t)$。

>两者的联系

当质点（$a, b, c$）恰好在 $t_0$ 时刻运动到空间点（$x, y, z$），且 $F$ 和 $f$ 表示同一物理量，则：
$$
F(\vec x(a,b,c,t_0))=f(a,b,c,t_0)
$$

即将 $\vec x$ 替换为（$a, b, c$）则 $F$ 和 $f$ 表达式一致。

>如何在两者相互转换，举两个同种流动的 $ex.$:

*（1）$Lagrange\to Euler:$ 反解 (a, b, c)*
已知拉格朗日描述
$$\left\{\begin{array}{l}
x=a \mathrm{e}^{t}, \\
y=b \mathrm{e}^{-t},
\end{array}\right.$$
求速度与加速度的欧拉描述。

*解*：求偏导数得速度与加速度的拉格朗日描述为
$$\begin{array}l
u=\frac{\partial x}{\partial t}=a \mathrm{e}^{t},\ & v=\frac{\partial y}{\partial t}=-b \mathrm{e}^{-t}, \\
a_{x}=\frac{\partial u}{\partial t}=a \mathrm{e}^{t},\ & a_{y}=\frac{\partial v}{\partial t}=b \mathrm{e}^{-t} .
\end{array}$$
再由已知条件反解得到 $a=a(x,y,t_0),~ b=b(x,y,t_0)$ :
$$
a=x \mathrm{e}^{-t}, \quad b=y \mathrm{e}^{t} .
$$
将此代人上式便得速度与加速度的欧拉描述：
$$\begin{array}{l}
u=a \mathrm{e}^{t}=x,\quad v=-b \mathrm{e}^{-t}=-y \\
a_{x}=a \mathrm{e}^{t}=x,\ \quad a_{y}=b \mathrm{e}^{-t}=y .
\end{array}$$
也可由速度的随体导数(全导数)得加速度的欧拉描述：
$$
a_{x}=\frac{\mathrm{D} u}{\mathrm{D} t}= \frac{dx}{dt}=u=x, \quad a_{y}=\frac{\mathrm{D} v}{\mathrm{D} t}= \frac{d(-y)}{dt}=-v=y .
$$
*（2）$Euler\to Lagrange:$*
设已知欧拉描述 : 
$$
u=x,\quad v=-y

$$
和初始条件 $t=0$ 时 $x=a, y=b$, 求速度和加速度的拉格朗日描述.

*解*：这时先由
$$
\frac{\mathrm{d} x}{\mathrm{~d} t}=u=x, \quad \frac{\mathrm{~d} y}{\mathrm{~d} t}=v=-y\\
$$
积分得到
$$
x=c_{1} \mathrm{e}^{t}, \quad y=c_{2} \mathrm{e}^{-t}
{\quad\overset{t=0:\ x=a, y=b}{\Longrightarrow } \quad}
c_{1}=a, \quad c_{2}
\quad\Longrightarrow\quad
x=a \mathrm{e}^{t}, \quad y=b \mathrm{e}^{-t}
$$
代回题目条件再求偏导数就得速度和加速度的拉格朗日描述 :
$$
\begin{array}{c} 
u=x=a \mathrm{e}^{t}, \quad v=-y=-b \mathrm{e}^{-t}\\
a_x=a \mathrm{e}^{t},\quad a_y=b \mathrm{e}^{-t},\\
\end{array}
$$
*(3)* 补充例子
已知拉格朗日变量的速度分布 $v_{r}=0, v_{\theta}=\frac{\pi}{a}$ , 设 $t=0, r=a, \theta=b$, 求拉格朗日与欧拉变换关系式，并用欧拉变量 $(r,\theta)$ 来表示速度分布。

*解*：柱坐标系中 $h_{1}=1, h_{2}=r, q_{1}=r, q_{2}=\theta$. 有:
$$
\begin{array}{l}
v_r = \frac{\partial r}{\partial t}=0 \ \Rightarrow\  r=c_{1}(a, b) \overset{t=a, r=a}{\Longrightarrow}  r=a \\
v_\theta = r\frac{ \partial \theta }{ \partial t } = \frac{\pi}{a} \overset{r\equiv a}{\Rightarrow} \frac{ \partial \theta }{ \partial t } = \frac{\pi}{a^2} \Rightarrow
\theta = \frac{\pi}{a^2} t + c_2(a,b)  \overset{t=a, \theta=b}{\Longrightarrow}  \theta = \frac{\pi}{a^2} t + b
\end{array}
$$
上式即为拉格朗日与欧拉变换关系式, 反解得到 :
$$
\left\{
\begin{array}{l}
a=r \\
b = \theta-\frac{\pi}{r^2} t
\end{array}
\right.
$$
得到速度的欧拉描述 :
$$
v_{r}=0, \quad v_{\theta}=\frac{\pi}{r} 
$$

>**定常流**动：
>Euler 描述中，$\frac{ \partial \vec v }{ \partial t }=0$，当然一般 $\frac{ \partial \vec v }{ \partial \vec x }\neq0$
# 2 随体导数
>在 $t$ 时刻，$Lagrange$ 描述流体质点的速度和加速度：
$$
\begin{array}{l} \vec v =\frac{ \partial \vec x }{ \partial t }|_{(a,b,c,t)} \\ 
\vec a =\frac{ \partial^2 \vec x }{ \partial^2 t }|_{(a,b,c,t)}
\end{array}
$$
>在 $t$ 时刻，$Euler$ 描述流体质点的速度：
$$
\vec v 
= \frac{ d\vec x }{ dt }
=\vec e_i\frac{ \partial x_i }{ \partial t }
=\vec e_i v_i
$$
>加速度：

$$
\vec a 
= \frac{ d \vec v }{ d t} 
= \frac{ \partial \vec v }{ \partial t}+\frac{ \partial  \vec v }{ \partial x_j }\frac{ \partial x_j }{ \partial t }
=\frac{ \partial \vec v }{ \partial t}+v_j\frac{ \partial  \vec v }{\partial x_j}
=\left( \underset{当地项}{\underbrace{\frac{ \partial  }{ \partial t }} } +\underset{对流项}{\underbrace{\vec v \cdot \nabla}} \right)\vec v
$$
>于是**随体导数**(在**微分关系**中联系 $Lagrange$ 与 $Euler$ 描述)：
$$\frac{ d  }{ d t}F
=\left( \frac{ \partial  }{ \partial t }+\vec v \cdot \nabla \right)F
$$

沿速度方向是均匀流: $\vec v \cdot \nabla F\equiv0$
全局均匀流: $\nabla F\equiv0$
(空间)定常流场: $\frac{ \partial F }{ \partial t }\equiv0$
不可压缩流体 (流体质元流动中不发生收缩&膨胀): $\frac{ d \rho }{ d t}\equiv0\overset{连续性方程}{\to}\nabla\cdot \vec v\equiv0$
# 3 迹线、流线、脉线
><font color="#ff0000">迹线</font>: 质点的运动轨迹 (某一时刻过某一点的质点之后和之前的轨迹)
$$
\vec v(x,y,z,t)=\frac{ d \vec x }{ d t} \quad or \quad dt = {\frac{dx}{u(x,y,z,t)}}={\frac{dy}{v(x,y,z,t)}}={\frac{dz}{w(x,y,z,t)}} 
$$

往往取的质点满足 $\vec r|_{t=0} = (a,b,c)$ 来用 $(a,b,c)$ 代替积分中的常数(求得的是该质点的轨迹), 除非另有说明.

注意积分中大概率含 $t$, 位置 $\vec r$ 也是 $t$ 的函数, 即 $x,y,z$ 都是 $t$ 的函数. 特别的, 位置的 $Lagrange$ 描述就是迹线. 一个例子如下 :

*ex.*
已知欧拉描述 :
$$
u=x-2 y, \quad v=x-y, \quad w=0
$$
求其迹线方程。

*解* : 因 $\mathrm{d} x / \mathrm{d} t=x-2 y$ 式中 $x, y$ 都是 $t$ 的函数，不能直接积分，但是注意到 :
$$
\frac{\mathrm{d}^{2} x}{\mathrm{~d} t^{2}}=\frac{\mathrm{d} u}{\mathrm{~d} t}=\frac{\mathrm{d} x}{\mathrm{~d} t}-2 \frac{\mathrm{~d} y}{\mathrm{~d} t}=(x-2 y)-2(x-y)=-x
\quad\Longrightarrow\quad
x=c_{1} \cos t+c_{2} \sin t .
$$

再由 $u=x-2 y$ , 有
$$
\begin{aligned}
y & =\frac{1}{2}\left(x-\frac{\mathrm{d} x}{\mathrm{~d} t}\right)
=\frac{1}{2}\left(c_{1}-c_{2}\right) \cos t+\frac{1}{2}\left(c_{1}+c_{2}\right) \sin t, \\\\
z & =c_{3}
\end{aligned}
$$
当 $t=0:(x, y, z)=(a, b, c)$, 所以
$$
\begin{array}{l}
c_{1}=a, \\
c_{2}=a-2 b, \\
c_{3}=c .
\end{array}
$$
即
$$
\left\{\begin{array}{l}
x=a \cos t+(a-2 b) \sin t, \\
y=b \cos t+(a-b) \sin t, \\
z=c .
\end{array}\right.
$$
上式即为所求迹线方程。

><font color="#ff0000">流线</font>: 速度矢量切线的连线 (某一时刻的全流场/过某一点/某一时刻过某一点的流线)
$$
0=d\vec r\times \vec v=\begin{vmatrix} e_x & e_y & e_z \\ dx & dy &  dz \\ u & v & w \end{vmatrix}_{t}
\to {\frac{dx}{u(x,y,z,t)}}={\frac{dy}{v(x,y,z,t)}}={\frac{dz}{w(x,y,z,t)}}
$$

因为是对于某一时刻的流场而言, 所以积分时 $t$ 当作常数.

><font color="#ff0000">脉线</font>: 一段时间内相继经过空间中某一固定点的质点, 在某一时刻连成的曲线.

人眼习惯于"看见"一段时间内从物体表面同一点出发的不同质点, 即脉线, 比如 :  
![zz_figure/qq_pic_merged_1730989818405.jpg\|300](/img/user/zz_figure/qq_pic_merged_1730989818405.jpg)

# 4 雷诺输运定理
在**积分关系**中联系 $Lagrange$ 与 $Euler$ 描述:
$$
\frac{ d  }{ d t}\int_{sys(t)} fd\tau
=\frac{ \partial  }{ \partial t }\int_\tau fd\tau+\iint_{\partial\tau}f\vec v\cdot \vec ndS
$$

其中 $\tau$ 为控制体(不变), $sys(t)$ 为 $t$ 时刻和 $\tau$ 重合的<font color="#ff0000">系统</font> (因为是随体导数), $f=f(\vec r,t)$ 为任意物理量.

考虑到系统的形变率速率为 $\nabla\cdot \vec v$, 可以得到雷诺输运定律等价于微分形式的随体导数 :
$$
\begin{array}{l}
\frac{d}{dt}\int_{\tau(t)} f(\vec r,t)\delta\tau
&= \int_{\tau(t)} \left[\frac{df}{dt}\delta\tau + f \frac{d}{dt}\delta \tau \right] \\
&= \int_{\tau(t)} \left[\left( \frac{ \partial f }{ \partial t } + \vec v \cdot \nabla f \right) + f \nabla \cdot \vec v  \right]\delta\tau \\
&= \int_{\tau(t)} \left[ \frac{ \partial f }{ \partial t } + \nabla \cdot f\vec v  \right]\delta\tau \\
&= \int_{\tau} \frac{ \partial}{ \partial t }f(\vec r, t)\delta\tau + \iint_{\partial\tau}f\vec v \cdot d\vec S
\end{array}
$$
取 $f=1$, 根据高斯公式, 可以得到流体质元团的体积变化:
$$
\frac{ d V }{ d t} = \iiint_V\nabla \cdot \vec v ~dV
$$
# 5 流体微元的变形和亥姆霍兹速度分解
<div class="excalidraw-svg"><svg version="1.1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 312.86149546762124 190.25200534700673" width="312.86149546762124" height="190.25200534700673" class="excalidraw-svg" style="max-width: 100%; height: auto;"><!-- svg-source:excalidraw --><metadata/><defs><symbol id="image-6441d90709c85e084715d7b6fb1c0c4b57fe895d"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IDA7IiB3aWR0aD0iMjMuNzgiIGhlaWdodD0iMTUuNDUiIHJvbGU9ImltZyIgZm9jdXNhYmxlPSJmYWxzZSIgdmlld0JveD0iMCAtNjgzIDEwNTEgNjgzIj48ZGVmcz48cGF0aCBpZD0iTUpYLTI1LVRFWC1JLTFENDQwIiBkPSJNMjg5IDYyOVEyODkgNjM1IDIzMiA2MzdRMjA4IDYzNyAyMDEgNjM4VDE5NCA2NDhRMTk0IDY0OSAxOTYgNjU5UTE5NyA2NjIgMTk4IDY2NlQxOTkgNjcxVDIwMSA2NzZUMjAzIDY3OVQyMDcgNjgxVDIxMiA2ODNUMjIwIDY4M1QyMzIgNjg0UTIzOCA2ODQgMjYyIDY4NFQzMDcgNjgzUTM4NiA2ODMgMzk4IDY4M1Q0MTQgNjc4UTQxNSA2NzQgNDUxIDM5Nkw0ODcgMTE3TDUxMCAxNTRRNTM0IDE5MCA1NzQgMjU0VDY2MiAzOTRRODM3IDY3MyA4MzkgNjc1UTg0MCA2NzYgODQyIDY3OFQ4NDYgNjgxTDg1MiA2ODNIOTQ4UTk2NSA2ODMgOTg4IDY4M1QxMDE3IDY4NFExMDUxIDY4NCAxMDUxIDY3M1ExMDUxIDY2OCAxMDQ4IDY1NlQxMDQ1IDY0M1ExMDQxIDYzNyAxMDA4IDYzN1E5NjggNjM2IDk1NyA2MzRUOTM5IDYyM1E5MzYgNjE4IDg2NyAzNDBUNzk3IDU5UTc5NyA1NSA3OTggNTRUODA1IDUwVDgyMiA0OFQ4NTUgNDZIODg2UTg5MiAzNyA4OTIgMzVRODkyIDE5IDg4NSA1UTg4MCAwIDg2OSAwUTg2NCAwIDgyOCAxVDczNiAyUTY3NSAyIDY0NCAyVDYwOSAxUTU5MiAxIDU5MiAxMVE1OTIgMTMgNTk0IDI1UTU5OCA0MSA2MDIgNDNUNjI1IDQ2UTY1MiA0NiA2ODUgNDlRNjk5IDUyIDcwNCA2MVE3MDYgNjUgNzQyIDIwN1Q4MTMgNDkwVDg0OCA2MzFMNjU0IDMyMlE0NTggMTAgNDUzIDVRNDUxIDQgNDQ5IDNRNDQ0IDAgNDMzIDBRNDE4IDAgNDE1IDdRNDEzIDExIDM3NCAzMTdMMzM1IDYyNEwyNjcgMzU0UTIwMCA4OCAyMDAgNzlRMjA2IDQ2IDI3MiA0NkgyODJRMjg4IDQxIDI4OSAzN1QyODYgMTlRMjgyIDMgMjc4IDFRMjc0IDAgMjY3IDBRMjY1IDAgMjU1IDBUMjIxIDFUMTU3IDJRMTI3IDIgOTUgMVQ1OCAwUTQzIDAgMzkgMlQzNSAxMVEzNSAxMyAzOCAyNVQ0MyA0MFE0NSA0NiA2NSA0NlExMzUgNDYgMTU0IDg2UTE1OCA5MiAyMjMgMzU0VDI4OSA2MjlaIi8+PC9kZWZzPjxnIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJjdXJyZW50Q29sb3IiIHN0cm9rZS13aWR0aD0iMCIgdHJhbnNmb3JtPSJzY2FsZSgxLC0xKSI+PGcgZGF0YS1tbWwtbm9kZT0ibWF0aCI+PGcgZGF0YS1tbWwtbm9kZT0ibXN0eWxlIiBmaWxsPSJibGFjayIgc3Ryb2tlPSJibGFjayI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibWkiPjx1c2UgZGF0YS1jPSIxRDQ0MCIgeGxpbms6aHJlZj0iI01KWC0yNS1URVgtSS0xRDQ0MCIvPjwvZz48L2c+PC9nPjwvZz48L2c+PHN0eWxlPi5tangtc29saWQgeyBzdHJva2Utd2lkdGg6IDgwcHg7IH08L3N0eWxlPjwvc3ZnPg==" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-5ab3d5326886a14045643b5f5da27c4a1e0c75ad"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjM3NWV4OyIgd2lkdGg9IjMxLjgyIiBoZWlnaHQ9IjE5LjIiIHJvbGU9ImltZyIgZm9jdXNhYmxlPSJmYWxzZSIgdmlld0JveD0iMCAtNjgzIDE0MDYuNiA4NDguNiI+PGRlZnM+PHBhdGggaWQ9Ik1KWC0yNC1URVgtSS0xRDQ0MCIgZD0iTTI4OSA2MjlRMjg5IDYzNSAyMzIgNjM3UTIwOCA2MzcgMjAxIDYzOFQxOTQgNjQ4UTE5NCA2NDkgMTk2IDY1OVExOTcgNjYyIDE5OCA2NjZUMTk5IDY3MVQyMDEgNjc2VDIwMyA2NzlUMjA3IDY4MVQyMTIgNjgzVDIyMCA2ODNUMjMyIDY4NFEyMzggNjg0IDI2MiA2ODRUMzA3IDY4M1EzODYgNjgzIDM5OCA2ODNUNDE0IDY3OFE0MTUgNjc0IDQ1MSAzOTZMNDg3IDExN0w1MTAgMTU0UTUzNCAxOTAgNTc0IDI1NFQ2NjIgMzk0UTgzNyA2NzMgODM5IDY3NVE4NDAgNjc2IDg0MiA2NzhUODQ2IDY4MUw4NTIgNjgzSDk0OFE5NjUgNjgzIDk4OCA2ODNUMTAxNyA2ODRRMTA1MSA2ODQgMTA1MSA2NzNRMTA1MSA2NjggMTA0OCA2NTZUMTA0NSA2NDNRMTA0MSA2MzcgMTAwOCA2MzdROTY4IDYzNiA5NTcgNjM0VDkzOSA2MjNROTM2IDYxOCA4NjcgMzQwVDc5NyA1OVE3OTcgNTUgNzk4IDU0VDgwNSA1MFQ4MjIgNDhUODU1IDQ2SDg4NlE4OTIgMzcgODkyIDM1UTg5MiAxOSA4ODUgNVE4ODAgMCA4NjkgMFE4NjQgMCA4MjggMVQ3MzYgMlE2NzUgMiA2NDQgMlQ2MDkgMVE1OTIgMSA1OTIgMTFRNTkyIDEzIDU5NCAyNVE1OTggNDEgNjAyIDQzVDYyNSA0NlE2NTIgNDYgNjg1IDQ5UTY5OSA1MiA3MDQgNjFRNzA2IDY1IDc0MiAyMDdUODEzIDQ5MFQ4NDggNjMxTDY1NCAzMjJRNDU4IDEwIDQ1MyA1UTQ1MSA0IDQ0OSAzUTQ0NCAwIDQzMyAwUTQxOCAwIDQxNSA3UTQxMyAxMSAzNzQgMzE3TDMzNSA2MjRMMjY3IDM1NFEyMDAgODggMjAwIDc5UTIwNiA0NiAyNzIgNDZIMjgyUTI4OCA0MSAyODkgMzdUMjg2IDE5UTI4MiAzIDI3OCAxUTI3NCAwIDI2NyAwUTI2NSAwIDI1NSAwVDIyMSAxVDE1NyAyUTEyNyAyIDk1IDFUNTggMFE0MyAwIDM5IDJUMzUgMTFRMzUgMTMgMzggMjVUNDMgNDBRNDUgNDYgNjUgNDZRMTM1IDQ2IDE1NCA4NlExNTggOTIgMjIzIDM1NFQyODkgNjI5WiIvPjxwYXRoIGlkPSJNSlgtMjQtVEVYLU4tMzAiIGQ9Ik05NiA1ODVRMTUyIDY2NiAyNDkgNjY2UTI5NyA2NjYgMzQ1IDY0MFQ0MjMgNTQ4UTQ2MCA0NjUgNDYwIDMyMFE0NjAgMTY1IDQxNyA4M1EzOTcgNDEgMzYyIDE2VDMwMSAtMTVUMjUwIC0yMlEyMjQgLTIyIDE5OCAtMTZUMTM3IDE2VDgyIDgzUTM5IDE2NSAzOSAzMjBRMzkgNDk0IDk2IDU4NVpNMzIxIDU5N1EyOTEgNjI5IDI1MCA2MjlRMjA4IDYyOSAxNzggNTk3UTE1MyA1NzEgMTQ1IDUyNVQxMzcgMzMzUTEzNyAxNzUgMTQ1IDEyNVQxODEgNDZRMjA5IDE2IDI1MCAxNlEyOTAgMTYgMzE4IDQ2UTM0NyA3NiAzNTQgMTMwVDM2MiAzMzNRMzYyIDQ3OCAzNTQgNTI0VDMyMSA1OTdaIi8+PC9kZWZzPjxnIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJjdXJyZW50Q29sb3IiIHN0cm9rZS13aWR0aD0iMCIgdHJhbnNmb3JtPSJzY2FsZSgxLC0xKSI+PGcgZGF0YS1tbWwtbm9kZT0ibWF0aCI+PGcgZGF0YS1tbWwtbm9kZT0ibXN0eWxlIiBmaWxsPSJibGFjayIgc3Ryb2tlPSJibGFjayI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibXN1YiI+PGcgZGF0YS1tbWwtbm9kZT0ibWkiPjx1c2UgZGF0YS1jPSIxRDQ0MCIgeGxpbms6aHJlZj0iI01KWC0yNC1URVgtSS0xRDQ0MCIvPjwvZz48ZyBkYXRhLW1tbC1ub2RlPSJtbiIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTAwMywtMTUwKSBzY2FsZSgwLjcwNykiPjx1c2UgZGF0YS1jPSIzMCIgeGxpbms6aHJlZj0iI01KWC0yNC1URVgtTi0zMCIvPjwvZz48L2c+PC9nPjwvZz48L2c+PC9nPjxzdHlsZT4ubWp4LXNvbGlkIHsgc3Ryb2tlLXdpZHRoOiA4MHB4OyB9PC9zdHlsZT48L3N2Zz4=" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-7bb016784532ef9a0a714b93f040a1beceba7489"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjAyNWV4OyIgd2lkdGg9IjIwLjk3IiBoZWlnaHQ9IjE5LjM5IiByb2xlPSJpbWciIGZvY3VzYWJsZT0iZmFsc2UiIHZpZXdCb3g9IjAgLTg0NiA0ODUgODU3Ij48ZGVmcz48cGF0aCBpZD0iTUpYLTIzLVRFWC1JLTFENDYzIiBkPSJNMTczIDM4MFExNzMgNDA1IDE1NCA0MDVRMTMwIDQwNSAxMDQgMzc2VDYxIDI4N1E2MCAyODYgNTkgMjg0VDU4IDI4MVQ1NiAyNzlUNTMgMjc4VDQ5IDI3OFQ0MSAyNzhIMjdRMjEgMjg0IDIxIDI4N1EyMSAyOTQgMjkgMzE2VDUzIDM2OFQ5NyA0MTlUMTYwIDQ0MVEyMDIgNDQxIDIyNSA0MTdUMjQ5IDM2MVEyNDkgMzQ0IDI0NiAzMzVRMjQ2IDMyOSAyMzEgMjkxVDIwMCAyMDJUMTgyIDExM1ExODIgODYgMTg3IDY5UTIwMCAyNiAyNTAgMjZRMjg3IDI2IDMxOSA2MFQzNjkgMTM5VDM5OCAyMjJUNDA5IDI3N1E0MDkgMzAwIDQwMSAzMTdUMzgzIDM0M1QzNjUgMzYxVDM1NyAzODNRMzU3IDQwNSAzNzYgNDI0VDQxNyA0NDNRNDM2IDQ0MyA0NTEgNDI1VDQ2NyAzNjdRNDY3IDM0MCA0NTUgMjg0VDQxOCAxNTlUMzQ3IDQwVDI0MSAtMTFRMTc3IC0xMSAxMzkgMjJRMTAyIDU0IDEwMiAxMTdRMTAyIDE0OCAxMTAgMTgxVDE1MSAyOThRMTczIDM2MiAxNzMgMzgwWiIvPjxwYXRoIGlkPSJNSlgtMjMtVEVYLU4tMjBENyIgZD0iTTM3NyA2OTRRMzc3IDcwMiAzODIgNzA4VDM5NyA3MTRRNDA0IDcxNCA0MDkgNzA5UTQxNCA3MDUgNDE5IDY5MFE0MjkgNjUzIDQ2MCA2MzNRNDcxIDYyNiA0NzEgNjE1UTQ3MSA2MDYgNDY4IDYwM1Q0NTQgNTk0UTQxMSA1NzIgMzc5IDUzMVEzNzcgNTI5IDM3NCA1MjVUMzY5IDUxOVQzNjQgNTE3VDM1NyA1MTZRMzUwIDUxNiAzNDQgNTIxVDMzNyA1MzZRMzM3IDU1NSAzODQgNTk1SDIxM0w0MiA1OTZRMjkgNjA1IDI5IDYxNVEyOSA2MjIgNDIgNjM1SDQwMVEzNzcgNjczIDM3NyA2OTRaIi8+PC9kZWZzPjxnIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJjdXJyZW50Q29sb3IiIHN0cm9rZS13aWR0aD0iMCIgdHJhbnNmb3JtPSJzY2FsZSgxLC0xKSI+PGcgZGF0YS1tbWwtbm9kZT0ibWF0aCI+PGcgZGF0YS1tbWwtbm9kZT0ibXN0eWxlIiBmaWxsPSJibHVlIiBzdHJva2U9ImJsdWUiPjxnIGRhdGEtbW1sLW5vZGU9IlRlWEF0b20iIGRhdGEtbWp4LXRleGNsYXNzPSJPUkQiPjxnIGRhdGEtbW1sLW5vZGU9IlRlWEF0b20iIGRhdGEtbWp4LXRleGNsYXNzPSJPUkQiPjxnIGRhdGEtbW1sLW5vZGU9Im1vdmVyIj48ZyBkYXRhLW1tbC1ub2RlPSJtaSI+PHVzZSBkYXRhLWM9IjFENDYzIiB4bGluazpocmVmPSIjTUpYLTIzLVRFWC1JLTFENDYzIi8+PC9nPjxnIGRhdGEtbW1sLW5vZGU9Im1vIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyNzAuMywzMikgdHJhbnNsYXRlKC0yNTAgMCkiPjx1c2UgZGF0YS1jPSIyMEQ3IiB4bGluazpocmVmPSIjTUpYLTIzLVRFWC1OLTIwRDciLz48L2c+PC9nPjwvZz48L2c+PC9nPjwvZz48L2c+PHN0eWxlPi5tangtc29saWQgeyBzdHJva2Utd2lkdGg6IDgwcHg7IH08L3N0eWxlPjwvc3ZnPg==" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-e03a980da5a08f15d7fb01b0f05ac824e527c2c0"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjAyNWV4OyIgd2lkdGg9IjIwLjI1IiBoZWlnaHQ9IjE5LjM3IiByb2xlPSJpbWciIGZvY3VzYWJsZT0iZmFsc2UiIHZpZXdCb3g9IjAgLTg0NSA4OTUgODU2Ij48ZGVmcz48cGF0aCBpZD0iTUpYLTIyLVRFWC1JLTFENkZGIiBkPSJNMTk1IDYwOVExOTUgNjU2IDIyNyA2ODZUMzAyIDcxN1EzMTkgNzE2IDM1MSA3MDlUNDA3IDY5N1Q0MzMgNjkwUTQ1MSA2ODIgNDUxIDY2MlE0NTEgNjQ0IDQzOCA2MjhUNDAzIDYxMlEzODIgNjEyIDM0OCA2NDFUMjg4IDY3MVQyNDkgNjU3VDIzNSA2MjhRMjM1IDU4NCAzMzQgNDYzUTQwMSAzNzkgNDAxIDI5MlE0MDEgMTY5IDM0MCA4MFQyMDUgLTEwSDE5OFExMjcgLTEwIDgzIDM2VDM2IDE1M1EzNiAyODYgMTUxIDM4MlExOTEgNDEzIDI1MiA0MzRRMjUyIDQzNSAyNDUgNDQ5VDIzMCA0ODFUMjE0IDUyMVQyMDEgNTY2VDE5NSA2MDlaTTExMiAxMzBRMTEyIDgzIDEzNiA1NVQyMDQgMjdRMjMzIDI3IDI1NiA1MVQyOTEgMTExVDMwOSAxNzhUMzE2IDIzMlEzMTYgMjY3IDMwOSAyOThUMjk1IDM0NFQyNjkgNDAwTDI1OSAzOTZRMjE1IDM4MSAxODMgMzQyVDEzNyAyNTZUMTE4IDE3OVQxMTIgMTMwWiIvPjxwYXRoIGlkPSJNSlgtMjItVEVYLUktMUQ0NUYiIGQ9Ik0yMSAyODdRMjIgMjkwIDIzIDI5NVQyOCAzMTdUMzggMzQ4VDUzIDM4MVQ3MyA0MTFUOTkgNDMzVDEzMiA0NDJRMTYxIDQ0MiAxODMgNDMwVDIxNCA0MDhUMjI1IDM4OFEyMjcgMzgyIDIyOCAzODJUMjM2IDM4OVEyODQgNDQxIDM0NyA0NDFIMzUwUTM5OCA0NDEgNDIyIDQwMFE0MzAgMzgxIDQzMCAzNjNRNDMwIDMzMyA0MTcgMzE1VDM5MSAyOTJUMzY2IDI4OFEzNDYgMjg4IDMzNCAyOTlUMzIyIDMyOFEzMjIgMzc2IDM3OCAzOTJRMzU2IDQwNSAzNDIgNDA1UTI4NiA0MDUgMjM5IDMzMVEyMjkgMzE1IDIyNCAyOThUMTkwIDE2NVExNTYgMjUgMTUxIDE2UTEzOCAtMTEgMTA4IC0xMVE5NSAtMTEgODcgLTVUNzYgN1Q3NCAxN1E3NCAzMCAxMTQgMTg5VDE1NCAzNjZRMTU0IDQwNSAxMjggNDA1UTEwNyA0MDUgOTIgMzc3VDY4IDMxNlQ1NyAyODBRNTUgMjc4IDQxIDI3OEgyN1EyMSAyODQgMjEgMjg3WiIvPjxwYXRoIGlkPSJNSlgtMjItVEVYLU4tMjBENyIgZD0iTTM3NyA2OTRRMzc3IDcwMiAzODIgNzA4VDM5NyA3MTRRNDA0IDcxNCA0MDkgNzA5UTQxNCA3MDUgNDE5IDY5MFE0MjkgNjUzIDQ2MCA2MzNRNDcxIDYyNiA0NzEgNjE1UTQ3MSA2MDYgNDY4IDYwM1Q0NTQgNTk0UTQxMSA1NzIgMzc5IDUzMVEzNzcgNTI5IDM3NCA1MjVUMzY5IDUxOVQzNjQgNTE3VDM1NyA1MTZRMzUwIDUxNiAzNDQgNTIxVDMzNyA1MzZRMzM3IDU1NSAzODQgNTk1SDIxM0w0MiA1OTZRMjkgNjA1IDI5IDYxNVEyOSA2MjIgNDIgNjM1SDQwMVEzNzcgNjczIDM3NyA2OTRaIi8+PC9kZWZzPjxnIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJjdXJyZW50Q29sb3IiIHN0cm9rZS13aWR0aD0iMCIgdHJhbnNmb3JtPSJzY2FsZSgxLC0xKSI+PGcgZGF0YS1tbWwtbm9kZT0ibWF0aCI+PGcgZGF0YS1tbWwtbm9kZT0ibXN0eWxlIiBmaWxsPSJyZWQiIHN0cm9rZT0icmVkIj48ZyBkYXRhLW1tbC1ub2RlPSJUZVhBdG9tIiBkYXRhLW1qeC10ZXhjbGFzcz0iT1JEIj48ZyBkYXRhLW1tbC1ub2RlPSJtaSI+PHVzZSBkYXRhLWM9IjFENkZGIiB4bGluazpocmVmPSIjTUpYLTIyLVRFWC1JLTFENkZGIi8+PC9nPjxnIGRhdGEtbW1sLW5vZGU9IlRlWEF0b20iIGRhdGEtbWp4LXRleGNsYXNzPSJPUkQiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDQ0NCwwKSI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibW92ZXIiPjxnIGRhdGEtbW1sLW5vZGU9Im1pIj48dXNlIGRhdGEtYz0iMUQ0NUYiIHhsaW5rOmhyZWY9IiNNSlgtMjItVEVYLUktMUQ0NUYiLz48L2c+PGcgZGF0YS1tbWwtbm9kZT0ibW8iIHRyYW5zZm9ybT0idHJhbnNsYXRlKDI4MS4xLDMxKSB0cmFuc2xhdGUoLTI1MCAwKSI+PHVzZSBkYXRhLWM9IjIwRDciIHhsaW5rOmhyZWY9IiNNSlgtMjItVEVYLU4tMjBENyIvPjwvZz48L2c+PC9nPjwvZz48L2c+PC9nPjwvZz48L2c+PHN0eWxlPi5tangtc29saWQgeyBzdHJva2Utd2lkdGg6IDgwcHg7IH08L3N0eWxlPjwvc3ZnPg==" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-7c92d78f4e7090351acd2fd530d4ac9c8b1135ee"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjU2NmV4OyIgd2lkdGg9IjYwLjQiIGhlaWdodD0iMjQuOCIgcm9sZT0iaW1nIiBmb2N1c2FibGU9ImZhbHNlIiB2aWV3Qm94PSIwIC04NDYgMjY2OS42IDEwOTYiPjxkZWZzPjxwYXRoIGlkPSJNSlgtMjEtVEVYLUktMUQ0NjMiIGQ9Ik0xNzMgMzgwUTE3MyA0MDUgMTU0IDQwNVExMzAgNDA1IDEwNCAzNzZUNjEgMjg3UTYwIDI4NiA1OSAyODRUNTggMjgxVDU2IDI3OVQ1MyAyNzhUNDkgMjc4VDQxIDI3OEgyN1EyMSAyODQgMjEgMjg3UTIxIDI5NCAyOSAzMTZUNTMgMzY4VDk3IDQxOVQxNjAgNDQxUTIwMiA0NDEgMjI1IDQxN1QyNDkgMzYxUTI0OSAzNDQgMjQ2IDMzNVEyNDYgMzI5IDIzMSAyOTFUMjAwIDIwMlQxODIgMTEzUTE4MiA4NiAxODcgNjlRMjAwIDI2IDI1MCAyNlEyODcgMjYgMzE5IDYwVDM2OSAxMzlUMzk4IDIyMlQ0MDkgMjc3UTQwOSAzMDAgNDAxIDMxN1QzODMgMzQzVDM2NSAzNjFUMzU3IDM4M1EzNTcgNDA1IDM3NiA0MjRUNDE3IDQ0M1E0MzYgNDQzIDQ1MSA0MjVUNDY3IDM2N1E0NjcgMzQwIDQ1NSAyODRUNDE4IDE1OVQzNDcgNDBUMjQxIC0xMVExNzcgLTExIDEzOSAyMlExMDIgNTQgMTAyIDExN1ExMDIgMTQ4IDExMCAxODFUMTUxIDI5OFExNzMgMzYyIDE3MyAzODBaIi8+PHBhdGggaWQ9Ik1KWC0yMS1URVgtTi0yMEQ3IiBkPSJNMzc3IDY5NFEzNzcgNzAyIDM4MiA3MDhUMzk3IDcxNFE0MDQgNzE0IDQwOSA3MDlRNDE0IDcwNSA0MTkgNjkwUTQyOSA2NTMgNDYwIDYzM1E0NzEgNjI2IDQ3MSA2MTVRNDcxIDYwNiA0NjggNjAzVDQ1NCA1OTRRNDExIDU3MiAzNzkgNTMxUTM3NyA1MjkgMzc0IDUyNVQzNjkgNTE5VDM2NCA1MTdUMzU3IDUxNlEzNTAgNTE2IDM0NCA1MjFUMzM3IDUzNlEzMzcgNTU1IDM4NCA1OTVIMjEzTDQyIDU5NlEyOSA2MDUgMjkgNjE1UTI5IDYyMiA0MiA2MzVINDAxUTM3NyA2NzMgMzc3IDY5NFoiLz48cGF0aCBpZD0iTUpYLTIxLVRFWC1OLTI4IiBkPSJNOTQgMjUwUTk0IDMxOSAxMDQgMzgxVDEyNyA0ODhUMTY0IDU3NlQyMDIgNjQzVDI0NCA2OTVUMjc3IDcyOVQzMDIgNzUwSDMxNUgzMTlRMzMzIDc1MCAzMzMgNzQxUTMzMyA3MzggMzE2IDcyMFQyNzUgNjY3VDIyNiA1ODFUMTg0IDQ0M1QxNjcgMjUwVDE4NCA1OFQyMjUgLTgxVDI3NCAtMTY3VDMxNiAtMjIwVDMzMyAtMjQxUTMzMyAtMjUwIDMxOCAtMjUwSDMxNUgzMDJMMjc0IC0yMjZRMTgwIC0xNDEgMTM3IC0xNFQ5NCAyNTBaIi8+PHBhdGggaWQ9Ik1KWC0yMS1URVgtSS0xRDQ0MCIgZD0iTTI4OSA2MjlRMjg5IDYzNSAyMzIgNjM3UTIwOCA2MzcgMjAxIDYzOFQxOTQgNjQ4UTE5NCA2NDkgMTk2IDY1OVExOTcgNjYyIDE5OCA2NjZUMTk5IDY3MVQyMDEgNjc2VDIwMyA2NzlUMjA3IDY4MVQyMTIgNjgzVDIyMCA2ODNUMjMyIDY4NFEyMzggNjg0IDI2MiA2ODRUMzA3IDY4M1EzODYgNjgzIDM5OCA2ODNUNDE0IDY3OFE0MTUgNjc0IDQ1MSAzOTZMNDg3IDExN0w1MTAgMTU0UTUzNCAxOTAgNTc0IDI1NFQ2NjIgMzk0UTgzNyA2NzMgODM5IDY3NVE4NDAgNjc2IDg0MiA2NzhUODQ2IDY4MUw4NTIgNjgzSDk0OFE5NjUgNjgzIDk4OCA2ODNUMTAxNyA2ODRRMTA1MSA2ODQgMTA1MSA2NzNRMTA1MSA2NjggMTA0OCA2NTZUMTA0NSA2NDNRMTA0MSA2MzcgMTAwOCA2MzdROTY4IDYzNiA5NTcgNjM0VDkzOSA2MjNROTM2IDYxOCA4NjcgMzQwVDc5NyA1OVE3OTcgNTUgNzk4IDU0VDgwNSA1MFQ4MjIgNDhUODU1IDQ2SDg4NlE4OTIgMzcgODkyIDM1UTg5MiAxOSA4ODUgNVE4ODAgMCA4NjkgMFE4NjQgMCA4MjggMVQ3MzYgMlE2NzUgMiA2NDQgMlQ2MDkgMVE1OTIgMSA1OTIgMTFRNTkyIDEzIDU5NCAyNVE1OTggNDEgNjAyIDQzVDYyNSA0NlE2NTIgNDYgNjg1IDQ5UTY5OSA1MiA3MDQgNjFRNzA2IDY1IDc0MiAyMDdUODEzIDQ5MFQ4NDggNjMxTDY1NCAzMjJRNDU4IDEwIDQ1MyA1UTQ1MSA0IDQ0OSAzUTQ0NCAwIDQzMyAwUTQxOCAwIDQxNSA3UTQxMyAxMSAzNzQgMzE3TDMzNSA2MjRMMjY3IDM1NFEyMDAgODggMjAwIDc5UTIwNiA0NiAyNzIgNDZIMjgyUTI4OCA0MSAyODkgMzdUMjg2IDE5UTI4MiAzIDI3OCAxUTI3NCAwIDI2NyAwUTI2NSAwIDI1NSAwVDIyMSAxVDE1NyAyUTEyNyAyIDk1IDFUNTggMFE0MyAwIDM5IDJUMzUgMTFRMzUgMTMgMzggMjVUNDMgNDBRNDUgNDYgNjUgNDZRMTM1IDQ2IDE1NCA4NlExNTggOTIgMjIzIDM1NFQyODkgNjI5WiIvPjxwYXRoIGlkPSJNSlgtMjEtVEVYLU4tMzAiIGQ9Ik05NiA1ODVRMTUyIDY2NiAyNDkgNjY2UTI5NyA2NjYgMzQ1IDY0MFQ0MjMgNTQ4UTQ2MCA0NjUgNDYwIDMyMFE0NjAgMTY1IDQxNyA4M1EzOTcgNDEgMzYyIDE2VDMwMSAtMTVUMjUwIC0yMlEyMjQgLTIyIDE5OCAtMTZUMTM3IDE2VDgyIDgzUTM5IDE2NSAzOSAzMjBRMzkgNDk0IDk2IDU4NVpNMzIxIDU5N1EyOTEgNjI5IDI1MCA2MjlRMjA4IDYyOSAxNzggNTk3UTE1MyA1NzEgMTQ1IDUyNVQxMzcgMzMzUTEzNyAxNzUgMTQ1IDEyNVQxODEgNDZRMjA5IDE2IDI1MCAxNlEyOTAgMTYgMzE4IDQ2UTM0NyA3NiAzNTQgMTMwVDM2MiAzMzNRMzYyIDQ3OCAzNTQgNTI0VDMyMSA1OTdaIi8+PHBhdGggaWQ9Ik1KWC0yMS1URVgtTi0yOSIgZD0iTTYwIDc0OUw2NCA3NTBRNjkgNzUwIDc0IDc1MEg4NkwxMTQgNzI2UTIwOCA2NDEgMjUxIDUxNFQyOTQgMjUwUTI5NCAxODIgMjg0IDExOVQyNjEgMTJUMjI0IC03NlQxODYgLTE0M1QxNDUgLTE5NFQxMTMgLTIyN1Q5MCAtMjQ2UTg3IC0yNDkgODYgLTI1MEg3NFE2NiAtMjUwIDYzIC0yNTBUNTggLTI0N1Q1NSAtMjM4UTU2IC0yMzcgNjYgLTIyNVEyMjEgLTY0IDIyMSAyNTBUNjYgNzI1UTU2IDczNyA1NSA3MzhRNTUgNzQ2IDYwIDc0OVoiLz48L2RlZnM+PGcgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIwIiB0cmFuc2Zvcm09InNjYWxlKDEsLTEpIj48ZyBkYXRhLW1tbC1ub2RlPSJtYXRoIj48ZyBkYXRhLW1tbC1ub2RlPSJtc3R5bGUiIGZpbGw9ImJsdWUiIHN0cm9rZT0iYmx1ZSI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibW92ZXIiPjxnIGRhdGEtbW1sLW5vZGU9Im1pIj48dXNlIGRhdGEtYz0iMUQ0NjMiIHhsaW5rOmhyZWY9IiNNSlgtMjEtVEVYLUktMUQ0NjMiLz48L2c+PGcgZGF0YS1tbWwtbm9kZT0ibW8iIHRyYW5zZm9ybT0idHJhbnNsYXRlKDI3MC4zLDMyKSB0cmFuc2xhdGUoLTI1MCAwKSI+PHVzZSBkYXRhLWM9IjIwRDciIHhsaW5rOmhyZWY9IiNNSlgtMjEtVEVYLU4tMjBENyIvPjwvZz48L2c+PC9nPjxnIGRhdGEtbW1sLW5vZGU9Im1vIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg0ODUsMCkiPjx1c2UgZGF0YS1jPSIyOCIgeGxpbms6aHJlZj0iI01KWC0yMS1URVgtTi0yOCIvPjwvZz48ZyBkYXRhLW1tbC1ub2RlPSJtc3ViIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg4NzQsMCkiPjxnIGRhdGEtbW1sLW5vZGU9Im1pIj48dXNlIGRhdGEtYz0iMUQ0NDAiIHhsaW5rOmhyZWY9IiNNSlgtMjEtVEVYLUktMUQ0NDAiLz48L2c+PGcgZGF0YS1tbWwtbm9kZT0ibW4iIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwMDMsLTE1MCkgc2NhbGUoMC43MDcpIj48dXNlIGRhdGEtYz0iMzAiIHhsaW5rOmhyZWY9IiNNSlgtMjEtVEVYLU4tMzAiLz48L2c+PC9nPjxnIGRhdGEtbW1sLW5vZGU9Im1vIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMjgwLjYsMCkiPjx1c2UgZGF0YS1jPSIyOSIgeGxpbms6aHJlZj0iI01KWC0yMS1URVgtTi0yOSIvPjwvZz48L2c+PC9nPjwvZz48L2c+PHN0eWxlPi5tangtc29saWQgeyBzdHJva2Utd2lkdGg6IDgwcHg7IH08L3N0eWxlPjwvc3ZnPg==" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-5c06495fc3cad0ea114b74fedd0b117a31ac63fa"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjAyNWV4OyIgd2lkdGg9IjIxLjAyIiBoZWlnaHQ9IjE5LjM5IiByb2xlPSJpbWciIGZvY3VzYWJsZT0iZmFsc2UiIHZpZXdCb3g9IjAgLTg0NiA5MjkgODU3Ij48ZGVmcz48cGF0aCBpZD0iTUpYLTIwLVRFWC1JLTFENkZGIiBkPSJNMTk1IDYwOVExOTUgNjU2IDIyNyA2ODZUMzAyIDcxN1EzMTkgNzE2IDM1MSA3MDlUNDA3IDY5N1Q0MzMgNjkwUTQ1MSA2ODIgNDUxIDY2MlE0NTEgNjQ0IDQzOCA2MjhUNDAzIDYxMlEzODIgNjEyIDM0OCA2NDFUMjg4IDY3MVQyNDkgNjU3VDIzNSA2MjhRMjM1IDU4NCAzMzQgNDYzUTQwMSAzNzkgNDAxIDI5MlE0MDEgMTY5IDM0MCA4MFQyMDUgLTEwSDE5OFExMjcgLTEwIDgzIDM2VDM2IDE1M1EzNiAyODYgMTUxIDM4MlExOTEgNDEzIDI1MiA0MzRRMjUyIDQzNSAyNDUgNDQ5VDIzMCA0ODFUMjE0IDUyMVQyMDEgNTY2VDE5NSA2MDlaTTExMiAxMzBRMTEyIDgzIDEzNiA1NVQyMDQgMjdRMjMzIDI3IDI1NiA1MVQyOTEgMTExVDMwOSAxNzhUMzE2IDIzMlEzMTYgMjY3IDMwOSAyOThUMjk1IDM0NFQyNjkgNDAwTDI1OSAzOTZRMjE1IDM4MSAxODMgMzQyVDEzNyAyNTZUMTE4IDE3OVQxMTIgMTMwWiIvPjxwYXRoIGlkPSJNSlgtMjAtVEVYLUktMUQ0NjMiIGQ9Ik0xNzMgMzgwUTE3MyA0MDUgMTU0IDQwNVExMzAgNDA1IDEwNCAzNzZUNjEgMjg3UTYwIDI4NiA1OSAyODRUNTggMjgxVDU2IDI3OVQ1MyAyNzhUNDkgMjc4VDQxIDI3OEgyN1EyMSAyODQgMjEgMjg3UTIxIDI5NCAyOSAzMTZUNTMgMzY4VDk3IDQxOVQxNjAgNDQxUTIwMiA0NDEgMjI1IDQxN1QyNDkgMzYxUTI0OSAzNDQgMjQ2IDMzNVEyNDYgMzI5IDIzMSAyOTFUMjAwIDIwMlQxODIgMTEzUTE4MiA4NiAxODcgNjlRMjAwIDI2IDI1MCAyNlEyODcgMjYgMzE5IDYwVDM2OSAxMzlUMzk4IDIyMlQ0MDkgMjc3UTQwOSAzMDAgNDAxIDMxN1QzODMgMzQzVDM2NSAzNjFUMzU3IDM4M1EzNTcgNDA1IDM3NiA0MjRUNDE3IDQ0M1E0MzYgNDQzIDQ1MSA0MjVUNDY3IDM2N1E0NjcgMzQwIDQ1NSAyODRUNDE4IDE1OVQzNDcgNDBUMjQxIC0xMVExNzcgLTExIDEzOSAyMlExMDIgNTQgMTAyIDExN1ExMDIgMTQ4IDExMCAxODFUMTUxIDI5OFExNzMgMzYyIDE3MyAzODBaIi8+PHBhdGggaWQ9Ik1KWC0yMC1URVgtTi0yMEQ3IiBkPSJNMzc3IDY5NFEzNzcgNzAyIDM4MiA3MDhUMzk3IDcxNFE0MDQgNzE0IDQwOSA3MDlRNDE0IDcwNSA0MTkgNjkwUTQyOSA2NTMgNDYwIDYzM1E0NzEgNjI2IDQ3MSA2MTVRNDcxIDYwNiA0NjggNjAzVDQ1NCA1OTRRNDExIDU3MiAzNzkgNTMxUTM3NyA1MjkgMzc0IDUyNVQzNjkgNTE5VDM2NCA1MTdUMzU3IDUxNlEzNTAgNTE2IDM0NCA1MjFUMzM3IDUzNlEzMzcgNTU1IDM4NCA1OTVIMjEzTDQyIDU5NlEyOSA2MDUgMjkgNjE1UTI5IDYyMiA0MiA2MzVINDAxUTM3NyA2NzMgMzc3IDY5NFoiLz48L2RlZnM+PGcgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIwIiB0cmFuc2Zvcm09InNjYWxlKDEsLTEpIj48ZyBkYXRhLW1tbC1ub2RlPSJtYXRoIj48ZyBkYXRhLW1tbC1ub2RlPSJtc3R5bGUiIGZpbGw9ImJsdWUiIHN0cm9rZT0iYmx1ZSI+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibWkiPjx1c2UgZGF0YS1jPSIxRDZGRiIgeGxpbms6aHJlZj0iI01KWC0yMC1URVgtSS0xRDZGRiIvPjwvZz48ZyBkYXRhLW1tbC1ub2RlPSJUZVhBdG9tIiBkYXRhLW1qeC10ZXhjbGFzcz0iT1JEIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg0NDQsMCkiPjxnIGRhdGEtbW1sLW5vZGU9IlRlWEF0b20iIGRhdGEtbWp4LXRleGNsYXNzPSJPUkQiPjxnIGRhdGEtbW1sLW5vZGU9Im1vdmVyIj48ZyBkYXRhLW1tbC1ub2RlPSJtaSI+PHVzZSBkYXRhLWM9IjFENDYzIiB4bGluazpocmVmPSIjTUpYLTIwLVRFWC1JLTFENDYzIi8+PC9nPjxnIGRhdGEtbW1sLW5vZGU9Im1vIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyNzAuMywzMikgdHJhbnNsYXRlKC0yNTAgMCkiPjx1c2UgZGF0YS1jPSIyMEQ3IiB4bGluazpocmVmPSIjTUpYLTIwLVRFWC1OLTIwRDciLz48L2c+PC9nPjwvZz48L2c+PC9nPjwvZz48L2c+PC9nPjxzdHlsZT4ubWp4LXNvbGlkIHsgc3Ryb2tlLXdpZHRoOiA4MHB4OyB9PC9zdHlsZT48L3N2Zz4=" preserveAspectRatio="none" width="100%" height="100%"/></symbol><style class="style-fonts">/**/</style></defs><rect x="0" y="0" width="312.86149546762124" height="190.25200534700673" fill="#ffffff"/><g stroke-linecap="round"><g transform="translate(51.70305337823078 131.90540808274272) rotate(0 64.21319279498152 -12.90789768141859)"><path d="M-0.62 -0.48 C20.78 -4.71, 107.72 -21.47, 129.05 -25.33 M1.26 -1.78 C22.49 -5.86, 106.98 -20.19, 128.37 -24.14" stroke="#e03131" stroke-width="1" fill="none"/></g><g transform="translate(51.70305337823078 131.90540808274272) rotate(0 64.21319279498152 -12.90789768141859)"><path d="M106.72 -11.64 C113.57 -15.07, 120.94 -22.33, 128.37 -24.14 M106.72 -11.64 C114.07 -17.01, 123.24 -21.37, 128.37 -24.14" stroke="#e03131" stroke-width="1" fill="none"/></g><g transform="translate(51.70305337823078 131.90540808274272) rotate(0 64.21319279498152 -12.90789768141859)"><path d="M103.75 -28.48 C111.65 -25.94, 120.07 -27.25, 128.37 -24.14 M103.75 -28.48 C112.41 -27.37, 122.73 -25.23, 128.37 -24.14" stroke="#e03131" stroke-width="1" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(53.16214771272854 133.29339505952413) rotate(0 57.15694279077627 6.964226145230029)"><path d="M-0.57 -0.27 C18.01 2.2, 93.61 11.39, 112.55 13.85 M1.33 -1.46 C20.21 1.3, 96.4 13.07, 114.88 15.39" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(53.16214771272854 133.29339505952413) rotate(0 57.15694279077627 6.964226145230029)"><path d="M90.42 20.55 C99.49 17.45, 109.42 16.37, 114.88 15.39 M90.42 20.55 C99.42 19.23, 107.68 17.94, 114.88 15.39" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(53.16214771272854 133.29339505952413) rotate(0 57.15694279077627 6.964226145230029)"><path d="M92.83 3.62 C100.83 7.07, 109.82 12.54, 114.88 15.39 M92.83 3.62 C101.02 8.24, 108.43 12.91, 114.88 15.39" stroke="#1971c2" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(182.19859238870225 102.20587630793452) rotate(0 34.592321195895785 -46.239208834618324)"><path d="M-0.2 -0.27 C11.59 -15.81, 59.16 -77.04, 70.96 -92.21 M-1.77 -1.46 C9.94 -16.29, 58.54 -75.48, 70.51 -90.78" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(182.19859238870225 102.20587630793452) rotate(0 34.592321195895785 -46.239208834618324)"><path d="M62.45 -67.11 C64.33 -72.92, 66.96 -81.02, 70.51 -90.78 M62.45 -67.11 C64.55 -76.01, 68.07 -83.77, 70.51 -90.78" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(182.19859238870225 102.20587630793452) rotate(0 34.592321195895785 -46.239208834618324)"><path d="M49.13 -77.82 C55.27 -80.25, 62.08 -85, 70.51 -90.78 M49.13 -77.82 C56.14 -82.88, 64.47 -86.77, 70.51 -90.78" stroke="#1971c2" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(275.8282371240045 126.60075324766802) rotate(0 -53.49936035055501 10.731950994221222)"><path d="M0.48 -0.03 C-17.42 3.55, -89.66 17.61, -107.48 21.49" stroke="#1e1e1e" stroke-width="1.5" fill="none" stroke-dasharray="8 9"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(181.5319053769835 105.53921981379389) rotate(0 44.848490825796034 8.945960916217828)"><path d="M0.71 0.48 C15.39 3.3, 74.34 14.55, 88.99 17.42" stroke="#1e1e1e" stroke-width="1.5" fill="none" stroke-dasharray="8 9"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(280.0504791129146 120.97110235926979) rotate(0 -9.15028830799081 -53.865785605850085)"><path d="M-0.73 0.61 C-3.82 -17.29, -15.71 -90.24, -18.83 -108.34 M1.08 -0.11 C-2.07 -17.81, -15.85 -89.47, -19.38 -107.29" stroke="#1971c2" stroke-width="1" fill="none"/></g><g transform="translate(280.0504791129146 120.97110235926979) rotate(0 -9.15028830799081 -53.865785605850085)"><path d="M-6.5 -85.87 C-8.84 -90.55, -14.92 -97.42, -19.38 -107.29 M-6.5 -85.87 C-10.49 -91.28, -13.24 -96.87, -19.38 -107.29" stroke="#1971c2" stroke-width="1" fill="none"/></g><g transform="translate(280.0504791129146 120.97110235926979) rotate(0 -9.15028830799081 -53.865785605850085)"><path d="M-23.29 -82.6 C-21.01 -88.07, -22.51 -95.84, -19.38 -107.29 M-23.29 -82.6 C-23.13 -88.88, -21.7 -95.29, -19.38 -107.29" stroke="#1971c2" stroke-width="1" fill="none"/></g></g><mask/><g transform="translate(278.67168242585694 52.298832142990875) rotate(0 12.094906520882136 11.422967269722022)"><use href="#image-5c06495fc3cad0ea114b74fedd0b117a31ac63fa" width="24" height="23" opacity="1"/></g><g transform="translate(116.74105195445378 158.80503511861534) rotate(0 25.346419360826218 10.723485114195704)"><use href="#image-7c92d78f4e7090351acd2fd530d4ac9c8b1135ee" width="51" height="21" opacity="1"/></g><g transform="translate(100.26794222884777 92.20572124665597) rotate(0 11.318906619405581 10.690078473883048)"><use href="#image-e03a980da5a08f15d7fb01b0f05ac824e527c2c0" width="23" height="21" opacity="1"/></g><g transform="translate(189.23842786866072 29.824877714631413) rotate(0 13.136302976523837 12.406508366716963)"><use href="#image-7bb016784532ef9a0a714b93f040a1beceba7489" width="26" height="25" opacity="1"/></g><g transform="translate(10 112.92162552155625) rotate(0 15.90123080268188 9.654318701628291)"><use href="#image-5ab3d5326886a14045643b5f5da27c4a1e0c75ad" width="32" height="19" opacity="1"/></g><g transform="translate(147.92467646714115 76.56408109624866) rotate(0 15.010311141326824 9.292097373202324)"><use href="#image-6441d90709c85e084715d7b6fb1c0c4b57fe895d" width="30" height="19" opacity="1"/></g><g stroke-linecap="round" transform="translate(179.1986534238585 104.10558173917232) rotate(0 1.666656494140625 1.8333358764648438)"><path d="M1.25 -0.13 C1.58 -0.16, 1.96 0.06, 2.31 0.33 C2.66 0.6, 3.14 1.07, 3.34 1.46 C3.53 1.85, 3.6 2.32, 3.47 2.69 C3.35 3.05, 2.95 3.53, 2.6 3.66 C2.25 3.78, 1.73 3.55, 1.38 3.44 C1.03 3.33, 0.76 3.32, 0.5 3 C0.23 2.68, -0.25 1.93, -0.2 1.5 C-0.16 1.07, 0.52 0.63, 0.79 0.41 C1.05 0.19, 1.27 0.25, 1.38 0.18 C1.49 0.11, 1.41 0, 1.46 0 M1.03 -0.01 C1.29 -0.02, 1.9 0.11, 2.29 0.32 C2.69 0.53, 3.3 0.92, 3.4 1.25 C3.51 1.58, 3.07 1.87, 2.93 2.28 C2.78 2.69, 2.79 3.42, 2.55 3.71 C2.32 3.99, 1.8 4.09, 1.49 3.98 C1.17 3.86, 0.93 3.46, 0.67 3.01 C0.4 2.56, 0 1.65, -0.09 1.28 C-0.17 0.91, -0.15 1.03, 0.16 0.79 C0.47 0.56, 1.47 0.05, 1.76 -0.13 C2.06 -0.3, 2.05 -0.23, 1.94 -0.24" stroke="#1e1e1e" stroke-width="4" fill="none"/></g><g stroke-linecap="round" transform="translate(50.104641610661815 128.88077794492455) rotate(0 1.666656494140625 1.8333358764648438)"><path d="M1.85 0.34 C2.27 0.34, 2.93 0.45, 3.14 0.66 C3.36 0.87, 3.16 1.27, 3.11 1.6 C3.06 1.94, 3 2.32, 2.86 2.68 C2.72 3.04, 2.6 3.64, 2.28 3.76 C1.95 3.87, 1.28 3.62, 0.88 3.38 C0.49 3.14, 0.01 2.62, -0.1 2.32 C-0.2 2.02, 0.13 1.92, 0.27 1.58 C0.41 1.25, 0.43 0.54, 0.75 0.31 C1.07 0.07, 1.95 0.22, 2.2 0.19 C2.46 0.16, 2.28 0.15, 2.27 0.12 M1.5 0.04 C1.96 0, 2.95 0.34, 3.17 0.69 C3.39 1.03, 2.87 1.68, 2.83 2.11 C2.79 2.55, 3.06 3.07, 2.93 3.3 C2.8 3.53, 2.37 3.4, 2.03 3.49 C1.7 3.59, 1.18 4.11, 0.9 3.89 C0.62 3.67, 0.48 2.67, 0.34 2.18 C0.2 1.68, 0.02 1.15, 0.07 0.92 C0.12 0.69, 0.4 0.99, 0.64 0.78 C0.87 0.58, 1.23 -0.27, 1.48 -0.33 C1.73 -0.4, 2.01 0.33, 2.12 0.38" stroke="#1e1e1e" stroke-width="4" fill="none"/></g></svg></div>

如上图可知，
$$
\begin{bmatrix} \delta u \\ \delta v \\ \delta w  \end{bmatrix}
= \begin{bmatrix} \frac{ \partial u }{ \partial x } & \frac{ \partial u }{ \partial y } & \frac{ \partial u }{ \partial z } \\ 
\frac{ \partial v }{ \partial x } & \frac{ \partial v }{ \partial y } & \frac{ \partial v }{ \partial z } \\
\frac{ \partial w }{ \partial x } & \frac{ \partial w }{ \partial y } & \frac{ \partial w }{ \partial z } \end{bmatrix}
\begin{bmatrix} \delta x \\ \delta y \\ \delta z  \end{bmatrix}
=\left(\boldsymbol{S}+\boldsymbol{A}\right)\cdot\delta \vec r
$$
其中：
$$
\begin{array}{c}
(反对称)旋转张量:\boldsymbol{A}={\left[\begin{array}{ccc}
0 & \frac{1}{2}\left(\frac{\partial u}{\partial y}-\frac{\partial v}{\partial x}\right) & \frac{1}{2}\left(\frac{\partial u}{\partial z}-\frac{\partial w}{\partial x}\right) \\
-\frac{1}{2}\left(\frac{\partial u}{\partial y}-\frac{\partial v}{\partial x}\right) & 0 & \frac{1}{2}\left(\frac{\partial v}{\partial z}-\frac{\partial w}{\partial y}\right) \\
-\frac{1}{2}\left(\frac{\partial u}{\partial z}-\frac{\partial w}{\partial x}\right) & -\frac{1}{2}\left(\frac{\partial v}{\partial z}-\frac{\partial w}{\partial y}\right) & 0
\end{array}\right]}
=\left[\begin{array}{ccc}
0 & -\frac{1}{2} \omega_{z} & \frac{1}{2} \omega_{y} \\
\frac{1}{2} \omega_{z} & 0 & -\frac{1}{2} \omega_{x} \\
-\frac{1}{2} \omega_{y} & \frac{1}{2} \omega_{x} & 0
\end{array}\right]
\quad\Longrightarrow\quad
A_{ij} = \frac{1}{2} \left( { \partial_j v_i } - { \partial_i v_j } \right)
\\
\\
(对称)应变率张量:\boldsymbol{S}
=\left[\begin{array}{ccc}
\frac{ \partial u }{ \partial x } & \frac{1}{2}\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right) & \frac{1}{2}\left(\frac{\partial u}{\partial z}+\frac{\partial w}{\partial x}\right) \\
\frac{1}{2}\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right) & \frac{ \partial v }{ \partial y } & \frac{1}{2}\left(\frac{\partial v}{\partial z}+\frac{\partial w}{\partial y}\right) \\
\frac{1}{2}\left(\frac{\partial u}{\partial z}+\frac{\partial w}{\partial x}\right) & \frac{1}{2}\left(\frac{\partial v}{\partial z}+\frac{\partial w}{\partial y}\right) & \frac{ \partial w }{ \partial z }
\end{array}\right]
\quad\Longrightarrow\quad
S_{ij} = \frac{1}{2} \left( { \partial_j v_i } + { \partial_i v_j } \right)
\\
\\
亥姆霍兹速度分解:\quad \vec v(M) = \vec v(M_0) + \left(\boldsymbol{S}+\boldsymbol{A}\right)\cdot\delta \vec r
= \underset{平动}{\underbrace{\vec v(M_0)} } 
+ \underset{旋转}{\underbrace{\frac{1}{2}(\nabla \times \vec v)\times \delta \vec r} }
+ \underset{变形}{\underbrace{\boldsymbol{S}\cdot \delta \vec r} } 
\end{array}
$$

> 相对长度伸展率/体积膨胀速率：$\boldsymbol{S}$ 的*对角元*：
$$
\nabla \cdot \vec v = \lim_{ \delta V,\ \Delta t \to 0 }  \frac{{\Delta(\delta V)}}{\delta V \Delta t}
$$
>角变形速率：$\vec{\vec S}$ 的*非对角元*：
$$
\frac{1}{2} \frac{{d\alpha+d\beta}}{dt} = 
\frac{1}{2}\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right)
= - \frac{1}{2}\frac{d\gamma_{xy}}{dt}
$$

其中 ${{d\alpha+d\beta}}$ 是 $x,y$ 轴的夹角 $\gamma_{xy}$ 减少值。

>对于不可压缩流体:
$$
\nabla \cdot \boldsymbol{S} 
= \partial_iS_{ij}e_j
= \frac{1}{2} \left\{
\nabla (\nabla \cdot \vec v) + \nabla \cdot \nabla \vec v
\right\}
= \frac{1}{2} \nabla^2 \vec v
$$
# 6 应力和应力张量
>应力张量
$$
\boldsymbol{P} = (P)_{ij} = P_{\underset{作用于哪个面(其法方向)}{\underbrace{i} }\quad \underset{压强的分量方向}{\underbrace{j} }  }
$$
>应力 (面力), 作用于法方向为 $\vec n$ 的面的应力:
$$
\vec P_n = \vec n \cdot \boldsymbol{P}
$$

比如对于 $x$ 面, $\vec n = (1,0,0)$, 结果是 $\vec P_x = (\vec{\vec P}_{xj})$, $j = 1,2,3$ 是其三个分量.

作用于面 $\vec n$ 的指向 $\vec n$ 的力 (垂直于该面的力) 可以写作:
$$
P_{nn} = \vec n \cdot \boldsymbol{P} \cdot \vec n 
$$

>性质：对称
$$
P_{ij} = P_{ji}
$$

这个关系等同于角动量守恒, 或者说角动量连续性方程.

>对于理想流体, 静止流体:
$$
P_{ij} = -p\delta_{ij} = -pI
$$

负号表示应力总是与 ${\mathbf{n}}$ 相反, 即流体质元总是受压.
# 7 本构方程
<div class="excalidraw-svg"><svg version="1.1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 586.7302551269531 475.93394775390624" width="586.7302551269531" height="475.93394775390624" class="excalidraw-svg" style="max-width: 100%; height: auto;"><!-- svg-source:excalidraw --><metadata/><defs><symbol id="image-dc5f5102e5efe5350feac65efca9ff2450388bcc"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjY2N2V4OyIgd2lkdGg9IjMzLjM5IiBoZWlnaHQ9IjIyLjEzIiByb2xlPSJpbWciIGZvY3VzYWJsZT0iZmFsc2UiIHZpZXdCb3g9IjAgLTY4MyAxNDc1LjkgOTc4Ij48ZGVmcz48cGF0aCBpZD0iTUpYLTI3LVRFWC1JLTFENDQzIiBkPSJNMjg3IDYyOFEyODcgNjM1IDIzMCA2MzdRMjA2IDYzNyAxOTkgNjM4VDE5MiA2NDhRMTkyIDY0OSAxOTQgNjU5UTIwMCA2NzkgMjAzIDY4MVQzOTcgNjgzUTU4NyA2ODIgNjAwIDY4MFE2NjQgNjY5IDcwNyA2MzFUNzUxIDUzMFE3NTEgNDUzIDY4NSAzODlRNjE2IDMyMSA1MDcgMzAzUTUwMCAzMDIgNDAyIDMwMUgzMDdMMjc3IDE4MlEyNDcgNjYgMjQ3IDU5UTI0NyA1NSAyNDggNTRUMjU1IDUwVDI3MiA0OFQzMDUgNDZIMzM2UTM0MiAzNyAzNDIgMzVRMzQyIDE5IDMzNSA1UTMzMCAwIDMxOSAwUTMxNiAwIDI4MiAxVDE4MiAyUTEyMCAyIDg3IDJUNTEgMVEzMyAxIDMzIDExUTMzIDEzIDM2IDI1UTQwIDQxIDQ0IDQzVDY3IDQ2UTk0IDQ2IDEyNyA0OVExNDEgNTIgMTQ2IDYxUTE0OSA2NSAyMTggMzM5VDI4NyA2MjhaTTY0NSA1NTRRNjQ1IDU2NyA2NDMgNTc1VDYzNCA1OTdUNjA5IDYxOVQ1NjAgNjM1UTU1MyA2MzYgNDgwIDYzN1E0NjMgNjM3IDQ0NSA2MzdUNDE2IDYzNlQ0MDQgNjM2UTM5MSA2MzUgMzg2IDYyN1EzODQgNjIxIDM2NyA1NTBUMzMyIDQxMlQzMTQgMzQ0UTMxNCAzNDIgMzk1IDM0Mkg0MDdINDMwUTU0MiAzNDIgNTkwIDM5MlE2MTcgNDE5IDYzMSA0NzFUNjQ1IDU1NFoiLz48cGF0aCBpZD0iTUpYLTI3LVRFWC1JLTFENDY2IiBkPSJNMjEgMjg3UTIxIDMwMSAzNiAzMzVUODQgNDA2VDE1OCA0NDJRMTk5IDQ0MiAyMjQgNDE5VDI1MCAzNTVRMjQ4IDMzNiAyNDcgMzM0UTI0NyAzMzEgMjMxIDI4OFQxOTggMTkxVDE4MiAxMDVRMTgyIDYyIDE5NiA0NVQyMzggMjdRMjYxIDI3IDI4MSAzOFQzMTIgNjFUMzM5IDk0UTMzOSA5NSAzNDQgMTE0VDM1OCAxNzNUMzc3IDI0N1E0MTUgMzk3IDQxOSA0MDRRNDMyIDQzMSA0NjIgNDMxUTQ3NSA0MzEgNDgzIDQyNFQ0OTQgNDEyVDQ5NiA0MDNRNDk2IDM5MCA0NDcgMTkzVDM5MSAtMjNRMzYzIC0xMDYgMjk0IC0xNTVUMTU2IC0yMDVRMTExIC0yMDUgNzcgLTE4M1Q0MyAtMTE3UTQzIC05NSA1MCAtODBUNjkgLTU4VDg5IC00OFQxMDYgLTQ1UTE1MCAtNDUgMTUwIC04N1ExNTAgLTEwNyAxMzggLTEyMlQxMTUgLTE0MlQxMDIgLTE0N0w5OSAtMTQ4UTEwMSAtMTUzIDExOCAtMTYwVDE1MiAtMTY3SDE2MFExNzcgLTE2NyAxODYgLTE2NVEyMTkgLTE1NiAyNDcgLTEyN1QyOTAgLTY1VDMxMyAtOVQzMjEgMjFMMzE1IDE3UTMwOSAxMyAyOTYgNlQyNzAgLTZRMjUwIC0xMSAyMzEgLTExUTE4NSAtMTEgMTUwIDExVDEwNCA4MlExMDMgODkgMTAzIDExM1ExMDMgMTcwIDEzOCAyNjJUMTczIDM3OVExNzMgMzgwIDE3MyAzODFRMTczIDM5MCAxNzMgMzkzVDE2OSA0MDBUMTU4IDQwNEgxNTRRMTMxIDQwNCAxMTIgMzg1VDgyIDM0NFQ2NSAzMDJUNTcgMjgwUTU1IDI3OCA0MSAyNzhIMjdRMjEgMjg0IDIxIDI4N1oiLz48cGF0aCBpZD0iTUpYLTI3LVRFWC1JLTFENDY1IiBkPSJNNTIgMjg5UTU5IDMzMSAxMDYgMzg2VDIyMiA0NDJRMjU3IDQ0MiAyODYgNDI0VDMyOSAzNzlRMzcxIDQ0MiA0MzAgNDQyUTQ2NyA0NDIgNDk0IDQyMFQ1MjIgMzYxUTUyMiAzMzIgNTA4IDMxNFQ0ODEgMjkyVDQ1OCAyODhRNDM5IDI4OCA0MjcgMjk5VDQxNSAzMjhRNDE1IDM3NCA0NjUgMzkxUTQ1NCA0MDQgNDI1IDQwNFE0MTIgNDA0IDQwNiA0MDJRMzY4IDM4NiAzNTAgMzM2UTI5MCAxMTUgMjkwIDc4UTI5MCA1MCAzMDYgMzhUMzQxIDI2UTM3OCAyNiA0MTQgNTlUNDYzIDE0MFE0NjYgMTUwIDQ2OSAxNTFUNDg1IDE1M0g0ODlRNTA0IDE1MyA1MDQgMTQ1UTUwNCAxNDQgNTAyIDEzNFE0ODYgNzcgNDQwIDMzVDMzMyAtMTFRMjYzIC0xMSAyMjcgNTJRMTg2IC0xMCAxMzMgLTEwSDEyN1E3OCAtMTAgNTcgMTZUMzUgNzFRMzUgMTAzIDU0IDEyM1Q5OSAxNDNRMTQyIDE0MyAxNDIgMTAxUTE0MiA4MSAxMzAgNjZUMTA3IDQ2VDk0IDQxTDkxIDQwUTkxIDM5IDk3IDM2VDExMyAyOVQxMzIgMjZRMTY4IDI2IDE5NCA3MVEyMDMgODcgMjE3IDEzOVQyNDUgMjQ3VDI2MSAzMTNRMjY2IDM0MCAyNjYgMzUyUTI2NiAzODAgMjUxIDM5MlQyMTcgNDA0UTE3NyA0MDQgMTQyIDM3MlQ5MyAyOTBROTEgMjgxIDg4IDI4MFQ3MiAyNzhINThRNTIgMjg0IDUyIDI4OVoiLz48L2RlZnM+PGcgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIwIiB0cmFuc2Zvcm09InNjYWxlKDEsLTEpIj48ZyBkYXRhLW1tbC1ub2RlPSJtYXRoIj48ZyBkYXRhLW1tbC1ub2RlPSJtc3R5bGUiIGZpbGw9InJlZCIgc3Ryb2tlPSJyZWQiPjxnIGRhdGEtbW1sLW5vZGU9Im1zdWIiPjxnIGRhdGEtbW1sLW5vZGU9Im1pIj48dXNlIGRhdGEtYz0iMUQ0NDMiIHhsaW5rOmhyZWY9IiNNSlgtMjctVEVYLUktMUQ0NDMiLz48L2c+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNjc1LC0xNTApIHNjYWxlKDAuNzA3KSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibWkiPjx1c2UgZGF0YS1jPSIxRDQ2NiIgeGxpbms6aHJlZj0iI01KWC0yNy1URVgtSS0xRDQ2NiIvPjwvZz48ZyBkYXRhLW1tbC1ub2RlPSJtaSIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNDkwLDApIj48dXNlIGRhdGEtYz0iMUQ0NjUiIHhsaW5rOmhyZWY9IiNNSlgtMjctVEVYLUktMUQ0NjUiLz48L2c+PC9nPjwvZz48L2c+PC9nPjwvZz48c3R5bGU+Lm1qeC1zb2xpZCB7IHN0cm9rZS13aWR0aDogODBweDsgfTwvc3R5bGU+PC9zdmc+" preserveAspectRatio="none" width="100%" height="100%"/></symbol><symbol id="image-0eccdc4d334697ecf03a498923b59124c829c905"><image href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiBzdHlsZT0idmVydGljYWwtYWxpZ246IC0wLjY2N2V4OyIgd2lkdGg9IjMzLjM5IiBoZWlnaHQ9IjIyLjEzIiByb2xlPSJpbWciIGZvY3VzYWJsZT0iZmFsc2UiIHZpZXdCb3g9IjAgLTY4MyAxNDc1LjkgOTc4Ij48ZGVmcz48cGF0aCBpZD0iTUpYLTI2LVRFWC1JLTFENDQzIiBkPSJNMjg3IDYyOFEyODcgNjM1IDIzMCA2MzdRMjA2IDYzNyAxOTkgNjM4VDE5MiA2NDhRMTkyIDY0OSAxOTQgNjU5UTIwMCA2NzkgMjAzIDY4MVQzOTcgNjgzUTU4NyA2ODIgNjAwIDY4MFE2NjQgNjY5IDcwNyA2MzFUNzUxIDUzMFE3NTEgNDUzIDY4NSAzODlRNjE2IDMyMSA1MDcgMzAzUTUwMCAzMDIgNDAyIDMwMUgzMDdMMjc3IDE4MlEyNDcgNjYgMjQ3IDU5UTI0NyA1NSAyNDggNTRUMjU1IDUwVDI3MiA0OFQzMDUgNDZIMzM2UTM0MiAzNyAzNDIgMzVRMzQyIDE5IDMzNSA1UTMzMCAwIDMxOSAwUTMxNiAwIDI4MiAxVDE4MiAyUTEyMCAyIDg3IDJUNTEgMVEzMyAxIDMzIDExUTMzIDEzIDM2IDI1UTQwIDQxIDQ0IDQzVDY3IDQ2UTk0IDQ2IDEyNyA0OVExNDEgNTIgMTQ2IDYxUTE0OSA2NSAyMTggMzM5VDI4NyA2MjhaTTY0NSA1NTRRNjQ1IDU2NyA2NDMgNTc1VDYzNCA1OTdUNjA5IDYxOVQ1NjAgNjM1UTU1MyA2MzYgNDgwIDYzN1E0NjMgNjM3IDQ0NSA2MzdUNDE2IDYzNlQ0MDQgNjM2UTM5MSA2MzUgMzg2IDYyN1EzODQgNjIxIDM2NyA1NTBUMzMyIDQxMlQzMTQgMzQ0UTMxNCAzNDIgMzk1IDM0Mkg0MDdINDMwUTU0MiAzNDIgNTkwIDM5MlE2MTcgNDE5IDYzMSA0NzFUNjQ1IDU1NFoiLz48cGF0aCBpZD0iTUpYLTI2LVRFWC1JLTFENDY1IiBkPSJNNTIgMjg5UTU5IDMzMSAxMDYgMzg2VDIyMiA0NDJRMjU3IDQ0MiAyODYgNDI0VDMyOSAzNzlRMzcxIDQ0MiA0MzAgNDQyUTQ2NyA0NDIgNDk0IDQyMFQ1MjIgMzYxUTUyMiAzMzIgNTA4IDMxNFQ0ODEgMjkyVDQ1OCAyODhRNDM5IDI4OCA0MjcgMjk5VDQxNSAzMjhRNDE1IDM3NCA0NjUgMzkxUTQ1NCA0MDQgNDI1IDQwNFE0MTIgNDA0IDQwNiA0MDJRMzY4IDM4NiAzNTAgMzM2UTI5MCAxMTUgMjkwIDc4UTI5MCA1MCAzMDYgMzhUMzQxIDI2UTM3OCAyNiA0MTQgNTlUNDYzIDE0MFE0NjYgMTUwIDQ2OSAxNTFUNDg1IDE1M0g0ODlRNTA0IDE1MyA1MDQgMTQ1UTUwNCAxNDQgNTAyIDEzNFE0ODYgNzcgNDQwIDMzVDMzMyAtMTFRMjYzIC0xMSAyMjcgNTJRMTg2IC0xMCAxMzMgLTEwSDEyN1E3OCAtMTAgNTcgMTZUMzUgNzFRMzUgMTAzIDU0IDEyM1Q5OSAxNDNRMTQyIDE0MyAxNDIgMTAxUTE0MiA4MSAxMzAgNjZUMTA3IDQ2VDk0IDQxTDkxIDQwUTkxIDM5IDk3IDM2VDExMyAyOVQxMzIgMjZRMTY4IDI2IDE5NCA3MVEyMDMgODcgMjE3IDEzOVQyNDUgMjQ3VDI2MSAzMTNRMjY2IDM0MCAyNjYgMzUyUTI2NiAzODAgMjUxIDM5MlQyMTcgNDA0UTE3NyA0MDQgMTQyIDM3MlQ5MyAyOTBROTEgMjgxIDg4IDI4MFQ3MiAyNzhINThRNTIgMjg0IDUyIDI4OVoiLz48cGF0aCBpZD0iTUpYLTI2LVRFWC1JLTFENDY2IiBkPSJNMjEgMjg3UTIxIDMwMSAzNiAzMzVUODQgNDA2VDE1OCA0NDJRMTk5IDQ0MiAyMjQgNDE5VDI1MCAzNTVRMjQ4IDMzNiAyNDcgMzM0UTI0NyAzMzEgMjMxIDI4OFQxOTggMTkxVDE4MiAxMDVRMTgyIDYyIDE5NiA0NVQyMzggMjdRMjYxIDI3IDI4MSAzOFQzMTIgNjFUMzM5IDk0UTMzOSA5NSAzNDQgMTE0VDM1OCAxNzNUMzc3IDI0N1E0MTUgMzk3IDQxOSA0MDRRNDMyIDQzMSA0NjIgNDMxUTQ3NSA0MzEgNDgzIDQyNFQ0OTQgNDEyVDQ5NiA0MDNRNDk2IDM5MCA0NDcgMTkzVDM5MSAtMjNRMzYzIC0xMDYgMjk0IC0xNTVUMTU2IC0yMDVRMTExIC0yMDUgNzcgLTE4M1Q0MyAtMTE3UTQzIC05NSA1MCAtODBUNjkgLTU4VDg5IC00OFQxMDYgLTQ1UTE1MCAtNDUgMTUwIC04N1ExNTAgLTEwNyAxMzggLTEyMlQxMTUgLTE0MlQxMDIgLTE0N0w5OSAtMTQ4UTEwMSAtMTUzIDExOCAtMTYwVDE1MiAtMTY3SDE2MFExNzcgLTE2NyAxODYgLTE2NVEyMTkgLTE1NiAyNDcgLTEyN1QyOTAgLTY1VDMxMyAtOVQzMjEgMjFMMzE1IDE3UTMwOSAxMyAyOTYgNlQyNzAgLTZRMjUwIC0xMSAyMzEgLTExUTE4NSAtMTEgMTUwIDExVDEwNCA4MlExMDMgODkgMTAzIDExM1ExMDMgMTcwIDEzOCAyNjJUMTczIDM3OVExNzMgMzgwIDE3MyAzODFRMTczIDM5MCAxNzMgMzkzVDE2OSA0MDBUMTU4IDQwNEgxNTRRMTMxIDQwNCAxMTIgMzg1VDgyIDM0NFQ2NSAzMDJUNTcgMjgwUTU1IDI3OCA0MSAyNzhIMjdRMjEgMjg0IDIxIDI4N1oiLz48L2RlZnM+PGcgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIwIiB0cmFuc2Zvcm09InNjYWxlKDEsLTEpIj48ZyBkYXRhLW1tbC1ub2RlPSJtYXRoIj48ZyBkYXRhLW1tbC1ub2RlPSJtc3R5bGUiIGZpbGw9InJlZCIgc3Ryb2tlPSJyZWQiPjxnIGRhdGEtbW1sLW5vZGU9Im1zdWIiPjxnIGRhdGEtbW1sLW5vZGU9Im1pIj48dXNlIGRhdGEtYz0iMUQ0NDMiIHhsaW5rOmhyZWY9IiNNSlgtMjYtVEVYLUktMUQ0NDMiLz48L2c+PGcgZGF0YS1tbWwtbm9kZT0iVGVYQXRvbSIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNjc1LC0xNTApIHNjYWxlKDAuNzA3KSIgZGF0YS1tangtdGV4Y2xhc3M9Ik9SRCI+PGcgZGF0YS1tbWwtbm9kZT0ibWkiPjx1c2UgZGF0YS1jPSIxRDQ2NSIgeGxpbms6aHJlZj0iI01KWC0yNi1URVgtSS0xRDQ2NSIvPjwvZz48ZyBkYXRhLW1tbC1ub2RlPSJtaSIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNTcyLDApIj48dXNlIGRhdGEtYz0iMUQ0NjYiIHhsaW5rOmhyZWY9IiNNSlgtMjYtVEVYLUktMUQ0NjYiLz48L2c+PC9nPjwvZz48L2c+PC9nPjwvZz48c3R5bGU+Lm1qeC1zb2xpZCB7IHN0cm9rZS13aWR0aDogODBweDsgfTwvc3R5bGU+PC9zdmc+" preserveAspectRatio="none" width="100%" height="100%"/></symbol><style class="style-fonts">      @font-face { font-family: Comic Shanns; src: url(data:font/woff2;base64,d09GMgABAAAAAAcQAAsAAAAAECQAAAbCAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAABmAAPBEICoZwhXILDgABNgIkAxAEIAWVGAcgG9cOIxE2g3JCkv1FgnnI/EVE45KlbyMKpSWPrqhlCnMZXiBs9t/g+X8639/nhljzqALwtE5eDU1KfAD+p9PavevUVG9cbcydAGGT0oaS8DFykgeBUwP8CwQMgASMyLS3vc2y0OUX7mo8wiIURhPfJnt/ubxs9pDkXbPH0utVWnyV1fb41hwaR7fguxEC2wrzSmt7JcaIMYOILPt55Q6YVA6ZhwVUSLUC6q52lg4gXja1EfDvi9+ASoYb8++yXjPPVcWAhQBy4SEgFQEUYAI0TEjXMZNLWC8UFCOM6X8w3Ki6S7MLW4TlIx+Y9wBwAxaQfCDdAYB8gIW2z1RzkbdWkSpdZVutY85Q9JYTZ/bErzFET1kpuug7XeHtSFwGPE5avd0VjuRdqSfrRvx7EeP5cdxjWrdpIdnFSzov2rRlS7RhtFgheszKmKXMo6I2Jz1+3DwSabk2ZzFscdxixC57tDmi6w6jwrZzp05p236x8WeN46NET1h69uzFvBeMPONPLQ3nXrz79Om4s5G8OycXabseVdK084/zb1+uLcoMdZJDHz1pdilaJH++rpiDkaLWoW63pvrKijsjm255H4VKbNnxLYyaXXTjvipck6L+XIu2a9xWLhIuvrmMaIvmScOoETqGi43+d+JXzEiM/7LWwYKOefoJS35LDqmdVSCnO8Zpj93kD36IjcnlSvN4sqRm9Wo/x+drkfuyt5otS1omRE37IfBrdDrVXKpx1alJm39QEvjzz4rW0i0n9apVeXSzU8mNOntdNed/Gup0bGi5KaFN1TWJlfO1qL42pu78kgsdji5XBpdyeRuvSayap03ZMawyv67bvGHOixMsva1+gZtXVGbvpbUtb/+Up3Od6v1/9WtfX8/VYscvcXnuVyzXtHmGKmR2L93WyGzxnN5fpfERWtqgzsZc3lm7CivRIDtH2/XVJvw1MWdnq/vY9Y5RNle//8vtDpfq2+ZyQu0uXlcO/dNUl2Ny802xjepuS62ap0XttUn1zudYGBx6ZUNJt4cf7N8Uo0bV+nVr185RS2UfaaqRCvrGjdOUqZ2jEX5/haCIb/VdzbP+4LibXFQrX6N8RkfL2MWHZq3weceuTvHUlvZSyOnMnSYSXLCRcYAafSmfF1Hs/8/ytzxRoHxfv8hT+f4z7pBXKvWHfJhBAGDFuI56R1+5X+0u0xeAF45a/QHel9jh+v/Lf299k3keYEcBINCGEdWKqPx/8goIm4+g5BeeVA5qKEYB8lGJAFYWYWENZhQgCFAJKASw0YYJMTvAMYJr96CQi3VBhZcFQRNdFJptpoMWnOR4Wys5gM801VrWWVduNvo2pfm4KvvHu+e7B1tthnO4X1jC08ft+ILWXIxrgmSmHt9vj+JBPK3w9MLJj9bYwMnh84hoS4yJq2+PvZynBlx0+RJ2yx4/dOHtjyKQ+1LqPD33dUmPUDSV159TuaJTR6oaunHhwLhukHoo0VDfUT2sclYVL31tuZGIojw8Q6/2UvaOPoBzHFHdrY7R2pj6fDq0ltGR7FL3eSxVR8yRUTljqblBS0DTr1rosqZA2UGBDyltlbRWZ1VFIl3xZs6CXLrRTE8MEoT0Cw97fU2qouFSjzpqWaIxmhc7rgkYH11v3MowoEkX+nUjTLLE5NKFTM+WKwZrIEk7sthLgtWYBz7IzBKyRuAbqAysV2MTQQYhr2Q6Cn+mscod1RSCjI06fjdK3MUaBqYtZ1NSdjtWNqy7F/BcYKowJKtUz2xTc5MF3Vc3GA6tNLPXMmqVaebYlIYMXNWM9J6mgoymvftOZZ0HehNZO/Ybh7PJgpqj0NP8OQsyQ89VFi18JdQ+MTgEspH5sP5qL50LJpaV2hEzbdPyRslm1ZU9s/oX2LZpegEcUYnFqF5mVFeMmu5aUCZjeucxPTQ7SSbMhVLecktS33nnmSAeNrLzH54KOBniNPp2LGFhwrMxTbLgH0djYFTkkB+X8jD/gy6hxKiv54SWjMWvvhVZxrotZU4Q+44Ygd3X9Avr3jGFYcVhdCZfAgwJ2ZFHcJcWCKomg5oYiNScEZYbjhbQnRuGuwkRyR57wQFV6Fmz8At8EMXAOMqEc22BUogfs1MfJMxhqu98Sk4HxPdHRoaW8H1HHYwXsZs0Oi/MiP60eToTgiY/QcmKGSIuLzd85UilRKYTdoJlX4sHHNXt4igxOGVKaWNj/FAhhvKm+ZHM0BCHmwSZRSxPCX2To0gzGPKPEy7djCkt3OpAnyJwwypT6psIwrVaFoqlquhFoj1kT1FUIGSAIwQe4z6SzkxVgulV13/3fwMAAAA=); }</style></defs><rect x="0" y="0" width="586.7302551269531" height="475.93394775390624" fill="#ffffff"/><g stroke-linecap="round"><g transform="translate(248.4219970703125 243.09170532226562) rotate(0 -1.0096236129524243 -99.5581726771919)"><path d="M-1.01 -0.13 C-1.63 -32.97, -2.4 -164.27, -2.69 -197.41 M0.67 -1.25 C0.32 -34.37, -0.29 -166.21, -0.46 -198.98" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(248.4219970703125 243.09170532226562) rotate(0 -1.0096236129524243 -99.5581726771919)"><path d="M8.21 -175.53 C4.69 -186.25, 3.3 -195.41, -0.46 -198.98 M8.21 -175.53 C6.46 -180.86, 3.76 -187.65, -0.46 -198.98" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(248.4219970703125 243.09170532226562) rotate(0 -1.0096236129524243 -99.5581726771919)"><path d="M-8.89 -175.45 C-5.77 -186.06, -0.52 -195.25, -0.46 -198.98 M-8.89 -175.45 C-6.21 -180.78, -4.48 -187.6, -0.46 -198.98" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(143.9083251953125 342.321044921875) rotate(0 -62.39366412107832 44.14944267496467)"><path d="M-0.6 -0.75 C-21.57 13.9, -104.32 74.34, -124.9 89.05 M1.29 1.47 C-19.97 16.31, -105.08 72.93, -126.08 87.43" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(143.9083251953125 342.321044921875) rotate(0 -62.39366412107832 44.14944267496467)"><path d="M-111.41 67.19 C-118.02 74.08, -120.71 83.08, -126.08 87.43 M-111.41 67.19 C-114.52 72.36, -118.91 76.93, -126.08 87.43" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(143.9083251953125 342.321044921875) rotate(0 -62.39366412107832 44.14944267496467)"><path d="M-101.83 81.35 C-112.21 82.83, -118.53 86.46, -126.08 87.43 M-101.83 81.35 C-107.22 83.06, -114 84.09, -126.08 87.43" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(377.59637451171875 270.1009521484375) rotate(0 87.00839255420026 -0.3409695906471466)"><path d="M1.01 -0.1 C29.95 -0.09, 144.98 -0.78, 173.93 -0.87 M0.09 -1.2 C28.86 -0.93, 144 0.2, 173.05 0.52" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(377.59637451171875 270.1009521484375) rotate(0 87.00839255420026 -0.3409695906471466)"><path d="M149.47 8.83 C157.01 6.15, 164.36 4.71, 173.05 0.52 M149.47 8.83 C156.07 6.66, 163.67 3.29, 173.05 0.52" stroke="#1e1e1e" stroke-width="2" fill="none"/></g><g transform="translate(377.59637451171875 270.1009521484375) rotate(0 87.00839255420026 -0.3409695906471466)"><path d="M149.65 -8.27 C157 -5.4, 164.28 -1.3, 173.05 0.52 M149.65 -8.27 C156.26 -5.35, 163.81 -3.63, 173.05 0.52" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(20.60540771484375 240.74301147460938) rotate(0 0.31744336572015186 51.27990519727115)"><path d="M-0.5 -0.01 C-0.38 17.21, 0.29 86.4, 0.3 103.62 M1.44 -1.06 C1.41 15.81, -0.88 84.9, -0.8 101.96" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(21.779937744140625 343.495361328125) rotate(0 130.3064097596472 0.04012287820223648)"><path d="M-0.61 -0.65 C42.68 -0.98, 215.4 -1.5, 258.86 -1.54 M1.27 1.62 C45.03 1.37, 218.15 -0.28, 261.23 -0.51" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(20.060548858516768 238.06082927023525) rotate(0 130.6733066458581 2.4632924025598903)"><path d="M0.99 1.11 C44.48 1.77, 218.09 2.42, 261.3 2.81 M0.05 0.65 C43.4 1.6, 217.47 4.16, 260.67 4.28" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(283.6264941937197 241.1327992705023) rotate(0 -0.3692864118077317 49.374397756904365)"><path d="M0.4 -0.89 C0.26 15.91, 0.11 83.02, 0.18 99.64 M-0.85 1.26 C-1.27 17.78, -1.15 81.29, -0.98 97.73" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(247.8348388671875 269.51373291015625) rotate(0 -54.5516022823751 38.81369207128883)"><path d="M0.43 -0.26 C-17.77 12.83, -91.22 65.05, -109.53 77.88" stroke="#1e1e1e" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(247.2476806640625 268.92657470703125) rotate(0 1.1327672247774885 -15.179388957191259)"><path d="M0.54 -0.16 C0.86 -5.11, 1.53 -25.24, 1.72 -30.2" stroke="#1e1e1e" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(282.597077327615 242.10937935507388) rotate(0 82.87577742335853 -62.29886359944939)"><path d="M0.4 -0.39 C28.22 -21.19, 138.73 -103.56, 166.6 -124.21 M-0.85 -1.64 C26.82 -22.31, 137.55 -102.58, 165.57 -122.84" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(281.80299454929775 342.9685108162463) rotate(0 85.01129751948174 -62.75427120333072)"><path d="M0.13 -0.85 C28.77 -21.97, 142.9 -105.99, 171.28 -126.82 M-1.26 1.31 C27.3 -19.7, 142.1 -104.91, 170.55 -125.9" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(451.94722830633896 119.73570966497064) rotate(0 -0.17682738999047132 49.31582775339484)"><path d="M0.66 -0.93 C0.72 15.75, 0.14 82.91, 0.16 99.57 M-0.45 1.19 C-0.58 17.54, -1.1 81.12, -1.01 97.62" stroke="#1e1e1e" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(247.2476806640625 269.51373291015625) rotate(0 66.53511196151375 0.042587898484208964)"><path d="M-0.64 -0.45 C21.66 -0.35, 111.46 0.7, 133.71 0.51" stroke="#1e1e1e" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(150.36697387695312 298.284423828125) rotate(0 -51.203426032112915 33.915211800881664)"><path d="M-1.15 0.7 C-17.98 12, -85.23 56.95, -102 67.81 M0.45 0.02 C-16.43 10.99, -85.74 55.05, -102.86 66.14" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(150.36697387695312 298.284423828125) rotate(0 -51.203426032112915 33.915211800881664)"><path d="M-87.69 46.27 C-89.77 50.67, -92.74 55.38, -102.86 66.14 M-87.69 46.27 C-90.57 51.2, -93.36 54.96, -102.86 66.14" stroke="#1971c2" stroke-width="2" fill="none"/></g><g transform="translate(150.36697387695312 298.284423828125) rotate(0 -51.203426032112915 33.915211800881664)"><path d="M-78.46 60.66 C-82.53 61.89, -87.47 63.51, -102.86 66.14 M-78.46 60.66 C-83.15 62.54, -87.86 63.32, -102.86 66.14" stroke="#1971c2" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(374.07330322265625 221.36697387695312) rotate(0 63.28923435296397 2.6168512646528015)"><path d="M-0.89 1.13 C19.84 1.81, 104.03 4.13, 125.27 4.56 M0.85 0.68 C21.86 1, 106.62 2.23, 127.47 2.98" stroke="#2f9e44" stroke-width="2" fill="none"/></g><g transform="translate(374.07330322265625 221.36697387695312) rotate(0 63.28923435296397 2.6168512646528015)"><path d="M103.78 10.98 C114.54 6.52, 123.29 5.64, 127.47 2.98 M103.78 10.98 C111 9.35, 118.24 6.19, 127.47 2.98" stroke="#2f9e44" stroke-width="2" fill="none"/></g><g transform="translate(374.07330322265625 221.36697387695312) rotate(0 63.28923435296397 2.6168512646528015)"><path d="M104.18 -6.12 C114.86 -4.15, 123.46 1.41, 127.47 2.98 M104.18 -6.12 C111.3 -2.33, 118.42 -0.07, 127.47 2.98" stroke="#2f9e44" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(153.302734375 294.1742858886719) rotate(0 126.91442951140459 0.8052083290601149)"><path d="M-0.13 -0.87 C42.56 -0.47, 212.73 0.78, 255.49 1.23 M-1.66 1.28 C40.93 1.94, 211.61 2.18, 254.58 2.48" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(153.302734375 294.1742858886719) rotate(0 126.91442951140459 0.8052083290601149)"><path d="M231.05 10.94 C235.47 9.01, 241.84 8.46, 254.58 2.48 M231.05 10.94 C239.08 8.78, 244.63 5.63, 254.58 2.48" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(153.302734375 294.1742858886719) rotate(0 126.91442951140459 0.8052083290601149)"><path d="M231.12 -6.16 C235.36 -3.88, 241.7 -0.22, 254.58 2.48 M231.12 -6.16 C239 -3.14, 244.53 -1.11, 254.58 2.48" stroke="#e03131" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(371.7247314453125 224.88992309570312) rotate(0 -99.01319750879426 75.17913262706716)"><path d="M0.45 0.72 C-32.38 25.68, -164.71 125.38, -197.65 150.3 M-0.77 0.05 C-33.68 24.62, -165.67 123.8, -198.48 148.49" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(371.7247314453125 224.88992309570312) rotate(0 -99.01319750879426 75.17913262706716)"><path d="M-184.84 127.53 C-186.89 133.09, -190.46 138.97, -198.48 148.49 M-184.84 127.53 C-188.82 134.44, -194.48 141.88, -198.48 148.49" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(371.7247314453125 224.88992309570312) rotate(0 -99.01319750879426 75.17913262706716)"><path d="M-174.57 141.2 C-179.19 143.45, -185.28 145.98, -198.48 148.49 M-174.57 141.2 C-182.02 143.33, -191.2 146.08, -198.48 148.49" stroke="#e03131" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(10 430.93394775390624) rotate(0 7.6999969482421875 17.5)"><text x="0" y="24.5" font-family="Comic Shanns, monospace, Segoe UI Emoji" font-size="28px" fill="#1e1e1e" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">x</text></g><g transform="translate(561.3302612304688 280.633056640625) rotate(0 7.6999969482421875 17.5)"><text x="0" y="24.5" font-family="Comic Shanns, monospace, Segoe UI Emoji" font-size="28px" fill="#1e1e1e" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">y</text></g><g transform="translate(237.69732666015625 10) rotate(0 7.6999969482421875 17.5)"><text x="0" y="24.5" font-family="Comic Shanns, monospace, Segoe UI Emoji" font-size="28px" fill="#1e1e1e" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">z</text></g><g transform="translate(507.6512451171875 201.889892578125) rotate(0 7.6999969482421875 17.5)"><text x="0" y="24.5" font-family="Comic Shanns, monospace, Segoe UI Emoji" font-size="28px" fill="#2f9e44" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">v</text></g><g transform="translate(25.073272705078125 356.2386474609375) rotate(0 7.6999969482421875 17.5)"><text x="0" y="24.5" font-family="Comic Shanns, monospace, Segoe UI Emoji" font-size="28px" fill="#1971c2" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">u</text></g><g transform="translate(412.40635086109074 289.2174396333978) rotate(0 18.768026580315528 12.296293276758448)"><use href="#image-0eccdc4d334697ecf03a498923b59124c829c905" width="38" height="25" opacity="1"/></g><g transform="translate(144.08762789298603 376.6959590781902) rotate(0 17.435382360920215 11.4231815468098)"><use href="#image-dc5f5102e5efe5350feac65efca9ff2450388bcc" width="35" height="23" opacity="1"/></g></svg></div>

本构方程用于描述应变和应变率的关系（可以看作是广义胡克定律）。对于牛顿流体:
$$
\boxed{
\boldsymbol{P}=2 \mu \boldsymbol{S}+\{-p+\lambda \nabla \cdot \vec{v}\} \boldsymbol{I}
}
$$
第一项表示应力正相关于应变率速率, 而括号内第一项来自静止压强, 第二项 (通常 $\lambda\leq 0$) 表示流体团扩张时压力朝内, 即粘性膨胀阻力.


本构方程也可以展开成分量形式：
$$
i \neq j:\ 
\left\{
\begin{array}{l}
P_{ii} = -p + 2\mu { \partial_i v_i } + \lambda \nabla \cdot \vec v  
\\
P_{ij} = P_{ji} = 2\mu S_{ij} = \mu \left( { \partial_j v_i } + { \partial_i v_j } \right)
\end{array}
\right.
$$
$P_{ii}$ 为作用于 $i$ 面的正压力, 同时受到静压强,垂直速度梯度,粘性膨胀影响; $P_{ij}$ 为作用于 $i$ 面的 $j$ 方向剪切力, 仅受到剪切形变率的影响.

可见:
$$
\frac{1}{3}\left (P_{11}+P_{22}+P_{33}\right)
=
-p+\left (\lambda+\frac{2 \mu}{3}\right)\nabla \cdot \vec  v 
$$
于是对于 $\nabla \cdot \vec v$ 不特别大, 有 $stokes$ 假设如下以使得上式等于 $-p$ :
$$
\lambda \approx -\frac{2 \mu}{3} \leq 0
$$
$\lambda$ 和 $\mu$ 都是和粘性相关的项, $\nabla \cdot \vec v$ 是和压缩性相关的项, 在无粘性流体 $or$ 不可压缩流体中可以相应地忽略.

特别地, 对于理想流体 $(\mu=\lambda=0)$ 或者静止流体 $(\vec v=0)$ :
$$
\boldsymbol{P}=-p \boldsymbol{I}
$$
这意味着 :
$$
\nabla \cdot \boldsymbol{P} = -\nabla p
$$

# 8 流场中微元的变化速率
### 8.1.1 线微元
对于线微元 $\vec l = \vec r_A - \vec r_B = \Delta r_{AB} \to 0$:
$$
\frac{ d \vec l }{ d t} = \vec l \cdot \nabla \vec v
$$
$proof:$
$$
\begin{array}{l}
\frac{ d \vec l }{ d t} 
&=\frac{ d \vec r_A }{ d t } - \frac{ d \vec r_B }{ d t} \\
&= \vec v_A - \vec v_B \\
&= {\begin{bmatrix} \frac{ \partial u }{ \partial x } & \frac{ \partial u }{ \partial y } & \frac{ \partial u }{ \partial z } \\ 
\frac{ \partial v }{ \partial x } & \frac{ \partial v }{ \partial y } & \frac{ \partial v }{ \partial z } \\
\frac{ \partial w }{ \partial x } & \frac{ \partial w }{ \partial y } & \frac{ \partial w }{ \partial z } \end{bmatrix}
\begin{bmatrix} \delta x \\ \delta y \\ \delta z  \end{bmatrix}} \\
&=\left(\nabla \vec v \right)^T\cdot\delta \vec r \\
&= \vec l \cdot \nabla \vec v
\end{array}
$$
### 8.1.2 面微元
对于面微元 $\vec S = \vec l_1 \times \vec l_2$:
$$
\frac{ d \vec S }{ d t} = (\nabla \cdot \vec v)\vec S  -  \nabla \vec v \cdot \vec S
$$
$proof:$
$$
\begin{array}{l} 
\frac{ d \vec S }{ d t}
&= \frac{ d \vec l_1}{ d t} \times \vec l_2+\vec l_1\times \frac{ d \vec l_2}{ d t} \\
&= (\vec l_1 \cdot \nabla \vec v) \times \vec l_2+\vec l_1\times (\vec l_2 \cdot \nabla \vec v) \\
&= \vec l_1 \cdot \nabla \vec v \times \vec l_2 \ -\  \vec l_2 \cdot \nabla \vec v  \times \vec l_1 \\
&= \vec e_k \epsilon_{ijk} \left[ l_{1n}l_{2j}\partial_n v_i + l_{1i}l_{2n}\partial_nv_j \right]
\end{array}
$$
$while:$
$$
(\nabla \cdot \vec v)\vec S  -  \nabla \vec v \cdot \vec S
= \vec e_k l_{1i}l_{2j}\left[ \epsilon_{ijk}\partial_nv_n-\epsilon_{ijn}\partial_kv_n \right]
$$
可以证明两者一致, 只是展开写比较费时间.  
#### 曲面输运定理（Alfen's Theorem）
这个和前面提到的雷诺输运定理有所不同：雷诺输运定理讨论的是随体体积内物理量的变化，而这里讨论的是**穿过随体曲面的矢量场通量**如何变化。设 $S(t)$ 是由同一批流体质点组成的随体曲面，边界为 $C(t)=\partial S(t)$，$d\vec S=\vec n dS$ 是有向面微元，$\vec A=\vec A(\vec r,t)$ 是一个光滑矢量场。曲面和边界都以流体速度 $\vec v$ 运动，$C(t)$ 的正向与 $\vec n$ 满足右手定则。我们要求的是：
$$
\frac{d}{dt}\iint_{S(t)}\vec A\cdot d\vec S
$$
这时通量的变化既来自 $\vec A$ 沿面微元的变化，也来自面微元的形变。根据前面的面微元公式，有：
$$
\begin{aligned}
\frac{d}{dt}\iint_{S(t)}\vec A\cdot d\vec S
&=\iint_{S(t)}\left[\frac{d\vec A}{dt}\cdot d\vec S+\vec A\cdot\frac{d(d\vec S)}{dt}\right] \\
&=\iint_{S(t)}\left[\frac{\partial\vec A}{\partial t}
+(\vec v\cdot\nabla)\vec A
+(\nabla\cdot\vec v)\vec A
-(\vec A\cdot\nabla)\vec v\right]\cdot d\vec S
\end{aligned}
$$
其中用到了 $\frac{d\vec A}{dt}=\frac{\partial\vec A}{\partial t}+(\vec v\cdot\nabla)\vec A$，以及前面的 $\frac{d(d\vec S)}{dt}=(\nabla\cdot\vec v)d\vec S-\nabla\vec v\cdot d\vec S$。利用矢量恒等式：
$$
\nabla\times(\vec v\times\vec A)
=\vec v(\nabla\cdot\vec A)-\vec A(\nabla\cdot\vec v)
+(\vec A\cdot\nabla)\vec v-(\vec v\cdot\nabla)\vec A
$$
便得到一般的曲面通量输运公式：
$$
\boxed{
\frac{d}{dt}\iint_{S(t)}\vec A\cdot d\vec S
=\iint_{S(t)}\left[
\frac{\partial\vec A}{\partial t}
-\nabla\times(\vec v\times\vec A)
+\vec v(\nabla\cdot\vec A)
\right]\cdot d\vec S
}
$$
右边的 $\partial\vec A/\partial t$ 是场在固定空间位置的变化，后两项共同描述曲面运动带来的通量变化。当 $\nabla\cdot\vec A=0$ 时，最后一项消失，再用 Stokes 定理，可以写成：
$$
\begin{aligned}
\frac{d}{dt}\iint_{S(t)}\vec A\cdot d\vec S
&=\iint_{S(t)}\left[\frac{\partial\vec A}{\partial t}-\nabla\times(\vec v\times\vec A)\right]\cdot d\vec S \\
&=\iint_{S(t)}\frac{\partial\vec A}{\partial t}\cdot d\vec S
-\oint_{C(t)}(\vec v\times\vec A)\cdot d\vec l
\end{aligned}
$$
*ex.* 设一块面积为 $S_0$ 的平面以 $\vec v=u\vec e_z$ 匀速沿 $z$ 方向平移，初始时位于 $z=0$，法向为 $\vec e_z$。若 $\vec A=kz\vec e_z$（$k,u$ 为常数），则：
$$
\Phi=\iint_{S(t)}\vec A\cdot d\vec S=kutS_0,
\quad \frac{d\Phi}{dt}=kuS_0
$$
虽然场不随时间显式变化，面也没有变形，但面平移到了场强不同的位置，通量仍会改变。此时 $\nabla\times(\vec v\times\vec A)=0$，而 $\nabla\cdot\vec A=k$，所以通量变化正是由 $\vec v(\nabla\cdot\vec A)$ 给出的。

>**Alfvén 定理（磁通冻结）**：将上面的公式应用于磁场 $\vec B$。

由于 $\nabla\cdot\vec B=0$，而理想 MHD 的欧姆定律（SI 制）和法拉第定律给出：
$$
\vec E+\vec v\times\vec B=0,
\qquad
\frac{\partial\vec B}{\partial t}=-\nabla\times\vec E
=\nabla\times(\vec v\times\vec B)
$$
代入曲面输运公式，得到任意随体曲面上的磁通守恒：
$$
\boxed{
\frac{d}{dt}\iint_{S(t)}\vec B\cdot d\vec S=0
}
$$
这意味着理想 MHD 中磁场线随流体一起运动，即磁场线“冻结”在流体中。假设磁场始终均匀且垂直于曲面，曲面缩小就会使 $B$ 增大。上式忽略了电阻、Hall 项等非理想效应，若实际考虑这些效应， $\vec E+\vec v\times\vec B$ 将不再必然为零，随体磁通不一定守恒。

参考：[Galtier, Introduction to Modern Magnetohydrodynamics](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.6%20ModernMHD%20(Galtier)_withBookmarks.pdf) §3.6.2–3.6.3（书页 40–41，PDF 第 56–57 页）。
### 8.1.3 体微元
对于体微元 $V = \vec l_1 \cdot (\vec l_2 \times \vec l_3)$:
$$
\frac{ d V }{ d t} = V \ \nabla \cdot \vec v
$$
$proof:$
$$
\begin{array}{l}
\frac{ d V }{ d t} 
&=\frac{ d \vec l_1 }{ d t} \cdot (\vec l_2 \times \vec l_3) 
+ \frac{ d \vec l_2 }{ d t} \cdot (\vec l_3 \times \vec l_1) 
+ \frac{ d \vec l_3 }{ d t} \cdot (\vec l_1 \times \vec l_2) \\
&= \vec l_2 \cdot (\vec l_3 \times \frac{ d \vec l_1 }{ d t} ) 
+ \frac{ d \vec l_2 }{ d t} \cdot (\vec l_3 \times \vec l_1) 
+ \vec l_2 \cdot (\frac{ d \vec l_3 }{ d t} \times \vec l_1) \\
&= \frac{ d \vec l_2 }{ d t} \cdot (\vec l_3 \times \vec l_1) + \vec l_2 \cdot  \left[(\nabla \cdot \vec v)(\vec l_3 \times \vec l_1) - \nabla \vec v \cdot (\vec l_3 \times \vec l_1) \right] \\
&= \vec l_2 \cdot(\vec l_3 \times \vec l_1) (\nabla \cdot \vec v) \\
&= V \nabla \cdot \vec v
\end{array}
$$
另外, 这个结论也可以直接从雷诺输运定理得到.




