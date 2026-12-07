---
{"dg-publish":true,"permalink":"/_Documents/3 MHD Turbulence/","noteIcon":"default","created":"2026-06-15T09:49:36.656+08:00","updated":"2026-12-05T14:16:48.000+08:00","dg-note-properties":{}}
---

[[_Documents/文献索引\|返回文献索引]]


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/_Documents/1 Plasma Waves/#" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">

<div class="markdown-embed-title">

# 1 Plasma Waves

</div>


# 总览%
```table-of-contents
title: 
style: nestedList # TOC style (nestedList|nestedOrderedList|inlineFirstLevel)
minLevel: 0 # Include headings from the specified level
maxLevel: 2 # Include headings up to the specified level
include: 
exclude: 
includeLinks: true # Make headings clickable
hideWhenEmpty: false # Hide TOC if no headings are found
debugInConsole: false # Print debug info in Obsidian console
```


</div></div>


---
# 1 Turbulence: The legacy of A.N. Kolmogorov
Frisch, U. (1995). _Turbulence: The legacy of A.N. Kolmogorov_. Cambridge University Press. [https://doi.org/10.1017/CBO9780511623343](https://doi.org/10.1017/CBO9780511623343) ^paper-frisch-1995-b612b7  

[3.1 Turbulence, the legacy of A.N. Kolmogorov (Uriel Frisch)](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.1%20Turbulence,%20the%20legacy%20of%20A.N.%20Kolmogorov%20(Uriel%20Frisch).pdf)
## 1.1 补充：术语
| 术语                | 含义                                                                             |
| ----------------- | ------------------------------------------------------------------------------ |
| 1.1 统计平稳、齐次与各向同性  | [[_Documents/appendix/3 MHD Turbulence#1.1 统计平稳、齐次与各向同性\|分别限制时间、空间位置与方向的统计依赖]] |
| 1.2 惯性区与尺度间能量通量   | [[_Documents/appendix/3 MHD Turbulence#1.2 惯性区与尺度间能量通量\|区分尺度上存储的能量与跨尺度传递的能量]]  |
| 1.3 K41 自相似与标度指数  | [[_Documents/appendix/3 MHD Turbulence#1.3 K41 自相似与标度指数\|简单自相似给出可被高阶统计检验的预测]]  |
| 1.4 四分之五定律与有符号三阶矩 | [[_Documents/appendix/3 MHD Turbulence#1.4 四分之五定律与有符号三阶矩\|带符号的三阶速度增量联系能量通量]]   |
| 1.5 间歇性与高阶矩收敛     | [[_Documents/appendix/3 MHD Turbulence#1.5 间歇性与高阶矩收敛\|强事件越受重视越需要检查稀有样本是否充分]]   |
# 2 A Practical Guide to Wavelet Analysis (read partially)  
Torrence, C., & Compo, G. P. (1998). A practical guide to wavelet analysis. _Bulletin of the American Meteorological Society_, 79(1), 61-78. [A Practical Guide to Wavelet Analysis in: Bulletin of the American Meteorological Society Volume 79 Issue 1 (1998)](https://journals.ametsoc.org/view/journals/bams/79/1/1520-0477_1998_079_0061_apgtwa_2_0_co_2.xml)
{ #paper-torrence-1998-1df55f}

## 2.1 简介
通过大气科学中的 El Niño–Southern Oscillation (ENSO) 现象的例子，给出了一个实用的小波变换(Wavelet Analysis)过程的指南，并包含统计显著性检验。  
![_Documents/docs/mineru_output/3.2 A Practical Guide to Wavelet Analysis/images/fig1-full.png\|center\|700](/img/user/_Documents/docs/mineru_output/3.2%20A%20Practical%20Guide%20to%20Wavelet%20Analysis/images/fig1-full.png)
*原文 Figure 1：上部为 Niño3 海温序列，中、下分别为 Morlet 和 Mexican hat 小波功率谱。Morlet 图的粗线圈出相对所设红噪声背景超过 95% 置信水平的区域，两端交叉阴影标出影响锥；左轴的等效 Fourier 周期与右轴的小波尺度需分别读取。*

### 2.1.1 Wavelet analysis
WFT(Windowed Fourier transform) 是一种从信号中提取局部频率信息的分析工具，Window 指的是 sliding segment  

对 $f(x)$ 做小波变换:
$$
\mathcal{W}(\tau, t)=\sum_{i=0}^{N-1} f\left(x_{i}\right) \psi^{*}\left[\left(x_{i}-t\right) / \tau\right] = \int_{-\infty}^\infty f(x) \psi^* \left( \frac{{x-t}}{\tau} \right)\,\mathrm{d}x
$$
$$
\psi(u)=2^{1 / 2} \pi^{-1 / 4} e^{\mathrm{i}\omega_{0}u} e^{-u^{2} / 2}
$$
可见尺度 $\tau$ 影响母函数, 进而调制 $\psi$, 动态调整窗口大小, $\tau$ 小 $\psi$ 被压缩为高频小波: 高频窄窗高时间分辨率，低频宽窗高频率分辨率. 而 $WFT$ 固定窗口大小 $T$，时频分辨率固定不可调:  
$$
\mathcal{F}(\omega, t) = \int_{-\infty}^{\infty} \underset{Window\ Function}{\underbrace{w(x-t)}}f(x)e^{-\mathrm{i} \omega x} \,\mathrm{d}x
$$
note: 
- 在时间序列两端进行零填充，可以一定程度上减小影响锥(Cone of influence (COI))范围(section 3g);
- 一般选取指数尺度集 $s_j = s_{min} 2^{j\delta j}$，对于莫雷小波 $\delta j \leq 0.5$，$s_0$ 应选择使等效傅立叶周期近似为 $2\delta t$ (section 3f & 3h);
- 重构(section 3i)  
$$
x_{n}=\frac{\delta j \delta t^{1 / 2}}{C_{\delta} \psi_{0}(0)} \sum_{j=0}^{J} \frac{\Re\left\{\mathcal{W}\left(\tau_{j}, t_n\right)\right\}}{\tau_{j}^{1 / 2}}
,\quad \tau_j: \text{j-th}\ scale
\tag{1}
$$
$$
x_{n}=\frac{\delta j \delta t^{1 / 2}}{C_{\delta} \psi_{0}(0)} \sum_{j=0}^{J} \frac{\Re\left\{W_{n}\left(s_{j}\right)\right\}}{s_{j}^{1 / 2}} \tag{1}
$$

> [!info] 为什么要加这个 $1/\sqrt{\tau}$？
> 我们希望无论尺度 $\tau$ 如何变化，小波包所包含的**总能量**保持不变。数学上即要求子小波的 $L^2$ 范数恒等于母小波：
> $$\int_{-\infty}^{\infty} |\psi_{\tau, b}(t)|^2 dt = \int_{-\infty}^{\infty} \left| \frac{1}{\sqrt{\tau}} \psi\left(\frac{t - b}{\tau}\right) \right|^2 dt$$
> 所以，我们通过对母小波 $\psi(t)$ 进行伸缩和平移来得到子小波 $\psi_{\tau, b}(t)$：
> $$\psi_{\tau, b}(t) = \frac{1}{\sqrt{\tau}} \psi\left(\frac{t - b}{\tau}\right)$$

$x_n$ 的方差是(类似于 Fourier 变换的 Parseval 等式)：  
$$
\sigma^{2}=\frac{\delta j \delta t}{C_{\delta} N} \sum_{n=0}^{N-1} \sum_{j=0}^{J} \frac{\left|W_{n}\left(s_{j}\right)\right|^{2}}{s_{j}}
\tag{2}
$$
### 2.1.2 理论功率谱和显著性检验水平  
> [!tips] 红噪声和白噪声
> To determine significance levels for either Fourier or wavelet spectra, one first needs to choose an appropriate background spectrum. It is then assumed that different realizations of the geophysical process will be randomly distributed about this mean or expected background, and the actual spectrum can be compared against this random distribution. For many geophysical phenomena, an appropriate background spectrum is either white noise (with a flat Fourier spectrum) or red noise (increasing power with decreasing frequency).

一个红噪声的简单模型是单变量滞后自回归(univariate lag-1 autoregressive)：  
$$
x_n = \alpha x_{n-1} + z_n,\quad x_0 = 0, \quad z_n \in \{\text {Guassian \ white \ noise}\} \tag{3}
$$
$\alpha$ 決定序列中相邻数据点之间的关联程度(“红”度)。除以 $\frac{N}{2\sigma^2}$ 归一化得到噪声谱：  
$$
P_{k}=\frac{1-\alpha^{2}}{1+\alpha^{2}-2 \alpha \cos (2 \pi k / N)} \tag{4}
$$
lag-2 红噪同理。若上述噪声回归方程是全局的，则是傅里叶红噪声。可以使局域/很小的垂直切片满足(3)式，得到小波红噪声谱。  

> [!tips] 零假设和显著性水平
> The null hypothesis is defined for the wavelet power spectrum as follows: It is assumed that the time series has a mean power spectrum, possibly given by (4); if a peak in the wavelet power spectrum is significantly above this background spectrum, then it can be assumed to be a true feature with a certain percent confidence. For definitions, “significant at the 5% level” is equivalent to “the 95% confidence level,” and implies a test against a certain background level, while the “95% confidence interval” refers to the range of confidence about a given value.





## 2.2 链接
本地 [2.2 A Practical Guide to Wavelet Analysis](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.2%20A%20Practical%20Guide%20to%20Wavelet%20Analysis.pdf)
## 2.3 补充
| 术语 | 含义 |
| --- | --- |
| 2.1 母小波与时频分辨率 | [[_Documents/appendix/3 MHD Turbulence#2.1 母小波与时频分辨率\|缩放分析窗口需要在时间与频率定位间取舍]] |
| 2.2 小波尺度与等效 Fourier 周期 | [[_Documents/appendix/3 MHD Turbulence#2.2 小波尺度与等效 Fourier 周期\|尺度到周期的换算取决于母小波]] |
| 2.3 影响锥与零填充 | [[_Documents/appendix/3 MHD Turbulence#2.3 影响锥与零填充\|零填充不能恢复记录之外的信息]] |
| 2.4 归一化、重构与能量检查 | [[_Documents/appendix/3 MHD Turbulence#2.4 归一化、重构与能量检查\|用重构和方差核对功率定义是否自洽]] |
| 2.5 红噪声背景与显著性 | [[_Documents/appendix/3 MHD Turbulence#2.5 红噪声背景与显著性\|显著性依赖背景假设而非图上颜色]] |

词汇 [[_Documents/words/Part.3 words#2 A practical guide to wavelet analysis\|_Documents/words/Part.3 words#2 A practical guide to wavelet analysis]]

# 3 Characterization of turbulence in the Mars plasma environment with MAVEN observations  (have read, ai edit again)
Ruhunusiri, S., et al. (2017), *Journal of Geophysical Research: Space Physics*, **122**, 656–674. [DOI / 出版社全文](https://doi.org/10.1002/2016JA023456)。Zotero itemID：7（条目键 R66KURZC）。以下为对旧阅读笔记的二次核订；观测结果、作者解释与补充推导分开记录。
{ #paper-ruhunusiri-2017-3bd6b1}

## 3.1 阅读主线：用磁场谱形描绘火星湍流的区域变化
作者用 MAVEN 磁场观测构建火星等离子体环境的全球谱指数图，比较上游、磁鞘、磁场堆积边界（MPB）附近、磁场堆积区（MPR）内部与尾迹（wake），再研究季节和上游几何分组。记 $P(f)\propto f^\alpha$，$\alpha$ 是双对数坐标中的谱斜率；数值较大表示更平，例如 $-0.5>-5/3$，数值更负表示更陡。

核心图景是：太阳风到达弓激波后，磁鞘谱受到压缩、局地产生波动和边界环境影响，低频约 $-0.5$、高频约 $-2.7$，没有清晰的中间 Kolmogorov 型谱段；靠近 MPB，低频重新接近 $-5/3$，作者解释为级联较充分发展；再进入 MPR 与 wake，质子回旋频率两侧都近 $-2$，不再有同样清晰的谱折点。**“MPB 附近”与“MPB 下游的 MPR 内部”不是同一个结论区域。**

另一条主线是波源：在 $L_s\sim270^\circ$ 的样本中，上游近质子回旋频率的谱增强更明显，低频谱变平甚至出现小正斜率；季节变化以及准平行、电场正向半球的不对称，支持外逸层拾取离子对 PCW 的重要贡献。本文没有独立测出各机制的贡献比例，也没有仅由谱斜率确证加热率或能量通量。
## 3.2 方法：从磁场时间序列到空间中位数谱
### 3.2.1 数据、时间窗与空间网格
| 项目 | 本文做法 | 原文依据 |
| --- | --- | --- |
| 数据 | MAVEN/MAG 矢量磁场，32 samples/s；校正太阳能电池板相关动态航天器场 | §3，PDF p.5 |
| 总统计时段 | 2014 年 11 月至 2016 年 4 月 | §3，PDF p.7 |
| 调查频率范围 | 0.005–16 Hz | §1、§6 |
| 时频分析 | Morlet 小波；512 s 滑动窗口，每 1 min 移动一次 | §3，PDF p.7 |
| 空间分箱 | $0.2R_M\times0.2R_M$ 网格；$R_M$ 为火星半径 | §3，PDF p.7 |
| 汇总 | 对网格内 PSD 取中位数，再表征该中位数谱的低、高频斜率 | §3、Fig.3、Fig.5 |
| 噪声过滤 | 某频率的 PSD 必须大于该频率经验噪声底的 2 倍，才用于中位数谱 | §3，PDF p.7 |

MSO 图使用 $X_{\mathrm{MSO}}$ 与 $R_{\mathrm{MSO}}=\sqrt{Y_{\mathrm{MSO}}^2+Z_{\mathrm{MSO}}^2}$。这里 $R_{\mathrm{MSO}}$ 是**到太阳—火星轴的柱半径**，不是到火星中心的球半径。它把不同方位合并，适合展示总体区域分布；检验半球不对称则需转入随上游条件变化的 MSE 坐标。

512 s 窗口相隔仅 60 s，相邻估计高度重叠，不能把它们当成完全独立样本。“中位数谱的斜率”也不等于“所有单窗斜率的中位数”；原文没有给出足够完整的拟合实现、误差和小波边缘处理细节，本笔记不补写一个假定的算法。
### 3.2.2 PSD 与谱指数
原文式 (1) 是三个矢量分量的小波功率之和。为明确求和范围，写为：
$$
\operatorname{PSD}(f)=\frac{2\Delta t}{N}\sum_{j=1}^{N}\left[\lvert W_x(t_j,f)\rvert^2+\lvert W_y(t_j,f)\rvert^2+\lvert W_z(t_j,f)\rvert^2\right].
$$
$W_x,W_y,W_z$ 为 MSO 三分量的 Morlet 小波系数，$\Delta t$ 为采样间隔，$N$ 为求和采样点数。PSD 单位为 nT²/Hz；本式是**磁波动的迹功率谱**，不是对标量磁场强度直接求出的压缩谱，也不保证谱本身在整个调查频段都满足单一幂律。拟合形式为 $\log P=\log C+\alpha\log f$，不同谱段得到不同 $\alpha$。

噪声底由整个统计时段中弓激波上游观测在**各频率的最小 PSD**经验估计（Fig.3 黑线），不是独立实验室标定，也不是先把这条黑线从每个 PSD 中相减。原文明确采用 $P(f)>2P_{\mathrm{noise}}(f)$ 的选点条件；旧笔记只记“高于噪声”，漏掉了这个两倍阈值。
### 3.2.3 质子回旋频率归一化与适用边界
本文将低于局地 $f_{H^+}$ 的范围称为 MHD range，高于它的范围称为 kinetic range；谱图横轴为 $f/f_{H^+}$。§5 进一步把所分析 MHD 谱段的低频界限指认为约 $0.1f_{H^+}$，不应把整个低于 $f_{H^+}$ 的频率无限外推为已分析的惯性区。

**MHD range 不等于惯性区，kinetic range 也不等于已确证耗散区。** 它们是本篇的频段分类。作者采用局地质子回旋频率，是因为多数区域的谱折点视觉上靠近该频率；同时明确提醒，航天器频谱含本征时间变化及空间结构被对流扫过的贡献，Taylor 映射后的离子回旋半径或惯性长度有时可能更合适（§3，PDF p.7）。在流速低、重离子占优的 MPR，更不能把这套命名视为普适波模分界。
## 3.3 区域结果：总体分布与单网格例子分开读
### 3.3.1 空间覆盖、代表网格与原图标注疑点
| ![zz_figure/Pasted image 20251207135956.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207135956.png) | ![zz_figure/Pasted image 20251207140133.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207140133.png) |
| --- | --- |

*Figure 3（左：a–b，数据覆盖与局地质子回旋频率中位数；右：c–f，四个网格的中位数谱，PDF p.5）。红色为 PSD、蓝绿线为低／高频斜率、黑线为经验噪声底。*

| Fig.3 谱面板与区域 | $X_{\mathrm{MSO}}$ 区间 | $R_{\mathrm{MSO}}$ 区间 | 低频斜率 | 高频斜率 |
| --- | --- | --- | --- | --- |
| c：上游 | 2.2–2.4 | 1.8–2.0 | −0.82 | −2.73 |
| d：磁鞘 | −0.1–0.1 | 2.0–2.2 | −0.47 | −2.72 |
| e：MPB 附近 | −0.1–0.1 | 1.3–1.5 | −1.43 | −2.50 |
| f：wake | −1.8–−1.6 | 0.4–0.6 | −2.24 | −1.93 |

位置以 $R_M$ 为单位。这些是**选定网格的拟合例子**，不是各区域唯一或全局平均斜率。例如 MPB 附近该网格是 −1.43，而讨论将附近总体特征概括为约 −1.6；两者不应被人为统一。
> [!warning] 原图标注与旧笔记纠正
> 已核对 PDF p.5：Fig.3a 四个方框确实标为 b、c、d、e，而其对应 PSD 面板标为 c、d、e、f。旧笔记指出的编号错位属实，保留这一原图疑点；对应关系以区域名和网格坐标为准。
> 但旧笔记随后把 Fig.3 的上游谱当作 Fig.6 的 $L_s\sim270^\circ$ 特例，这一判断不成立：Fig.3 汇总总时段，上游网格为 $(X,R)=(2.2\text{–}2.4,1.8\text{–}2.0)$；Fig.6a 改用 $(1.4\text{–}1.6,2.2\text{–}2.4)$ 并按三个季节分组。二者不能直接视为同一条谱。
### 3.3.2 四类区域的整体图景
| 区域 | MHD range | Kinetic range | 作者的物理解读 |
| --- | --- | --- | --- |
| 上游 | 总体典型约 −1.2；季节混合及波源使其偏离 −5/3 | 总体典型约 −2.3 | 不是完全未扰动太阳风，含反射与拾取离子相关波动 |
| 弓激波附近／磁鞘 | 典型约 −0.5，讨论范围 −1.0 至 −0.4 | 典型约 −2.7，讨论范围 −2.9 至 −2.4 | 新产生波动与能量注入占重要地位，无清晰中间 Kolmogorov 谱段 |
| MPB 附近 | 总体约 −1.6，接近 −5/3 | 更陡；结论概括为接近 −2.8 | 与较充分发展的级联相容，可能由剪切边界提供大尺度能量 |
| MPR 内部与 wake | 约 −2 或更负 | 约 −2.1，与低频接近 | 质子回旋频率附近缺少明显折点；重离子尺度可能更适合 |

表中总体数值来自原文 §4–6，而不是重新拟合图片所得。由磁鞘向 MPR 内部移动，低频斜率总体变得更负，高频则总体变得较不负，因此两段逐渐接近（Fig.5）。

| ![_Documents/docs/mineru_output/3.3 Ruhunusiri et al_2017_Characterization of turbulence in the Mars plasma environment with MAVEN/images/ad4303482ec00e862890b0be3a850e2ee8b58f8041e3a3550e6d049ef0f23301.jpg\|center\|400](/img/user/_Documents/docs/mineru_output/3.3%20Ruhunusiri%20et%20al_2017_Characterization%20of%20turbulence%20in%20the%20Mars%20plasma%20environment%20with%20MAVEN/images/ad4303482ec00e862890b0be3a850e2ee8b58f8041e3a3550e6d049ef0f23301.jpg) | ![_Documents/docs/mineru_output/3.3 Ruhunusiri et al_2017_Characterization of turbulence in the Mars plasma environment with MAVEN/images/a413ebd64aeaa9f60a670135bf66d23741b746a4ad59d1d9b4c29d118b6b8e90.jpg\|center\|400](/img/user/_Documents/docs/mineru_output/3.3%20Ruhunusiri%20et%20al_2017_Characterization%20of%20turbulence%20in%20the%20Mars%20plasma%20environment%20with%20MAVEN/images/a413ebd64aeaa9f60a670135bf66d23741b746a4ad59d1d9b4c29d118b6b8e90.jpg) |
| --- | --- |

*Figure 5（左：MHD range；右：kinetic range，PDF p.7）。两个色标不同，颜色本身不能跨面板直接比较；上游带状结构还受季节与轨道覆盖混合影响。*

Fig.4 是上述四个位置的**谱指数分布直方图**，左列低频、右列高频，说明同一位置的谱指数也有较宽分布。旧笔记将它标为“谱斜率的时间分布”，已改正；它不是一条随日期变化的时间曲线。
![zz_figure/Pasted image 20251207211416.png\|center\|520](/img/user/zz_figure/Pasted%20image%2020251207211416.png)
*Figure 4（PDF p.6）：四个代表网格的谱指数分布；同一网格的分布不能简化成单一固定斜率。*
## 3.4 季节与半球不对称：必须同时区分频段
### 3.4.1 实际只有三个季节观测组
$L_s$ 是太阳黄经：北半球春分、夏至、秋分、冬至分别为 $0^\circ,90^\circ,180^\circ,270^\circ$。本文解释这四个标记，但**实际分析只选了 $270^\circ,0^\circ,90^\circ$ 附近三组**，不是四季齐全的均匀覆盖（§3，PDF p.8）。

| 季节组 | 实际观测窗口 | 中心季节的近似日心距离 |
| --- | --- | --- |
| $L_s\sim270^\circ$ | 2014-11-27 至 2015-03-17 | 1.38 AU |
| $L_s\sim0^\circ$ | 2015-06-01 至 2015-10-25 | 1.56 AU |
| $L_s\sim90^\circ$ | 2015-12-03 至 2016-04-12 | 1.65 AU |

作者选择这些窗口，也考虑到 MAVEN 可探测弓激波上游。原文另给 $180^\circ$ 中心约 1.45 AU，但没有为它提供相应的第四组结果。$270^\circ$ 是这三组中较近太阳的季节标记，不等同于一段宽窗口内所有时刻都“距太阳最近”。

| ![zz_figure/Pasted image 20251207150801.png\|center\|420](/img/user/zz_figure/Pasted%20image%2020251207150801.png) | ![zz_figure/Pasted image 20251207152752.png\|center\|450](/img/user/zz_figure/Pasted%20image%2020251207152752.png) |
| --- | --- |

*Figure 8（左：三个季节的空间谱指数图，PDF p.10）；Figure 6（右：三个季节的代表谱，PDF p.8）。上游在 $L_s\sim270^\circ$ 的回旋频率附近增强更显著，低频更平、高频更陡。*

MHD range 的季节变化主要在上游与磁鞘；kinetic range 的变化主要在上游与夜侧 MPR。相对 $0^\circ,90^\circ$，$270^\circ$ 上游低频斜率更大，部分接近零或为小正值；上游高频斜率更负。后两组的上游低频更接近 −5/3，作者解释为外逸层相关 PCW 贡献减弱后，太阳风本来的谱形更容易显现。
### 3.4.2 MSE 分组：电场半球和激波几何不是同一变量
MSE 的 $X$ 轴近似向日、反向于主太阳风流，$Y$ 轴沿上游磁场垂直于 $X$ 的分量，$Z$ 轴沿上游对流电场：
$$
\mathbf E_{\mathrm{conv}}=-\mathbf V_{\mathrm{SW}}\times\mathbf B_{\mathrm{up}}.
$$
因此 $E>0/E<0$ 在本篇是**位置所在半球的简称**：分别指 $Z_{\mathrm{MSE}}>0$ 与 $Z_{\mathrm{MSE}}<0$，不是电场矢量大小为正／负。

| 上游 $B_{X\mathrm{MSE}}$ | 含准平行激波的半球 | 含准垂直激波的半球 |
| --- | --- | --- |
| 正 | $Y_{\mathrm{MSE}}>0$ | $Y_{\mathrm{MSE}}<0$ |
| 负 | $Y_{\mathrm{MSE}}<0$ | $Y_{\mathrm{MSE}}>0$ |

这是 Fig.7、§3 使用的**半球代理分类**，不是为每一个网格追踪到瞬时激波面并精确计算 $\theta_{Bn}$。旧笔记中 IMF 与 $X$ 的夹角 $\theta$ 也不应与磁场—激波法向夹角 $\theta_{Bn}$ 混用。
### 3.4.3 结果矩阵：不能概括为“两者很相似”
| 分组比较 | MHD range | Kinetic range | 季节条件 |
| --- | --- | --- | --- |
| 准平行 vs 准垂直半球 | 上游准平行侧斜率更大、更平；Fig.9 亦显示磁鞘相关差别 | 上游准平行侧更负、更陡 | 主要在 $L_s\sim270^\circ$；其他两组无清楚不对称 |
| $E>0$ vs $E<0$ 半球 | 上游正电场侧的谱增强／变平更明显 | 没有可辨的半球不对称 | 低频差别主要在 $L_s\sim270^\circ$；高频三组均无可辨差别 |

| ![zz_figure/Pasted image 20251207161337.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207161337.png) | ![zz_figure/Pasted image 20251207161358.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207161358.png) |
| --- | --- |

*Figure 9（左：低频）与 Figure 10（右：高频）的准平行／准垂直分组，PDF pp.11–12。$270^\circ$ 时两段斜率的不对称方向相反。*

对电场半球要另看 Fig.11–12，不能把准平行分组的高频差别一起搬过来；这是旧笔记最重要的遗漏之一。

| ![zz_figure/Pasted image 20251207170826.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207170826.png) | ![zz_figure/Pasted image 20251207170813.png\|center\|430](/img/user/zz_figure/Pasted%20image%2020251207170813.png) |
| --- | --- |

*Figure 11（左：低频）与 Figure 12（右：高频）的电场半球分组，PDF pp.13–14。前者在 $270^\circ$ 上游有不对称，后者没有可辨不对称；“没有可辨”不等于已证明完全相同。*
## 3.5 物理解读：注入、级联、离子组成与波源
### 3.5.1 磁鞘没有典型中间惯性谱段，MPB 附近可能重新发展级联
作者认为，弓激波处理了上游波动，局地不稳定性产生新波动，使磁鞘由低频平谱直接过渡到高频陡谱；这些新波动可能还没有足够时间建立充分的非线性交互。靠近 MPB，低频接近 −5/3，可与更充分发展的级联相容（§5）。**这是基于谱形的解释，不是本文测得非线性作用时间或三阶能量级联率后的独立证明。**

MPB 剪切边界的 Kelvin–Helmholtz（KH）不稳定性是作者提出的能量源。文中引用约 3 min 的边界振荡；代入 $f_{H^+}\approx0.2\,\mathrm{Hz}$，得到约 $0.03f_{H^+}$，低于文中 MHD 谱段下限 $0.1f_{H^+}$，因此在频率上可以形成“较大尺度注入 → 分析频段内级联”的衔接。被引 [Ruhunusiri et al. (2016b)](https://doi.org/10.1002/2016GL068926) 将观测解释为部分发展的 KH 涡，不能说本篇直接确证全球 MPB 都由 KH 驱动。

对于高频陡谱，作者讨论了多种可能过程：波动能量可以通过粒子加热或 Landau 阻尼转移给粒子，也可能继续通过无耗散级联传向更小尺度；未充分发展的级联和弱湍流也可能影响谱形。这些过程能产生相近的陡谱，因此需要结合粒子响应等额外证据，才能判断哪一种在具体区域占主导，而不能只凭约 −2.7 或 −2.8 的斜率选定机制。
### 3.5.2 MPR 与 wake：没有质子尺度折点，不等于没有任何折点
MPR 和 wake 的主离子包含 $\mathrm O^+$、$\mathrm O_2^+$，主导离子质量大于质子。作者估计谱折点可能更接近主导离子的回旋频率：
$$
f_{\mathrm{break}}\sim f_{H^+}\frac{m_{H^+}}{m_{\mathrm{heavy}}},\qquad
m_{\mathrm{heavy}}=26m_{H^+}\ \Longrightarrow\ f_{\mathrm{break}}\sim0.04f_{H^+}.
$$
这是 §5 采用被引边界事件平均质量的**条件性尺度估计**，不是本篇测得所有 MPR／wake 网格都具有相同平均离子质量。折点可能落到本篇质子归一化分段以下，因此 $f_{H^+}$ 两侧斜率近似相同，并不能排除更低频的重离子折点。

原文还明确指出，MPB 下游在约 $f<0.1f_{H^+}$ 的低频，穿越边界和空间结构会混入时间序列，单航天器无法完全区分。wake 是几何尾迹区域，**包含火星感生磁尾**（§2，PDF p.4），不是与 magnetic tail 完全无关；旧笔记“wake，不是磁尾”的提醒已改成这个更准确的范围关系。
### 3.5.3 PCW 的三个来源及两种不对称线索
| 作者列出的来源 | 预期更相关的线索 | 这篇如何使用 |
| --- | --- | --- |
| 1：弓激波反射太阳风质子 | 准平行／前激波几何 | 可以影响上游谱；准平行偏好本身不唯一指认拾取离子 |
| 2：外逸层新生拾取质子 | 正电场方向半球、季节性外逸层变化 | $270^\circ$ 时低频电场半球不对称支持其贡献 |
| 3：被弓激波反射的外逸层拾取质子 | 准平行几何与外逸层季节变化共同出现 | 作者以准平行偏好和季节变化推测其贡献 |

作者引用的 PCW 发生率研究与外逸层研究显示，近太阳季节的氢外逸层与 PCW 更丰富，因此将 $270^\circ$ 的低频谱增强与外逸层离子源联系起来。独立的 [Romanelli et al. (2016)](https://doi.org/10.1002/2016JA023270) 结合 MAG、EUVM 和氢外逸层模拟研究了该季节关联；其观测不是本篇重新测得的发生率或中性密度。

原文 §5 用 “equally contribute” 推测机制 2、3 都有贡献，但没有定量分解功率、增长率或粒子来源比例。因此本笔记记为**两种外逸层路径均受支持，比例未确定**，不写成各贡献 50%。来源 1、3 都可偏向准平行区域，仅靠这个代理分组不能完全区分它们。新生离子的电离—加速—再中性化—再电离链条详见附录，不再把长英文引文塞在方法段。
## 3.6 证据边界与值得复用的做法
| 需要保留的限制 | 实际影响 |
| --- | --- |
| 测的是磁场频谱与谱斜率 | 不直接给出能量通量、耗散率、粒子加热率或唯一波模 |
| 使用质子回旋频率作分界 | 含多普勒效应、重离子和区域流速差异时，要谨慎映射为空间尺度 |
| 512 s 重叠窗口及区域穿越 | 独立样本数、非平稳性与边界混合需要另评估 |
| 仅三个季节窗口，覆盖不同 | 全时段图会混合季节与轨道效应；Fig.5 上游条带有覆盖成因 |
| 半球代理而非逐事件激波法向 | 分组支持几何关联，但不足以重建精确磁连接历史 |
| 谱点采用两倍经验噪声门槛 | 不同频率实际保留样本可能不同，拟合与不确定性需复现时检查 |

最值得复用的是**先看覆盖，再看代表谱和谱指数分布，最后分区域／季节／几何对照**，而不是只摘录一张全球斜率图。若用于自己的 MAVEN 分析，应明确拟合频段、拟合质量、独立样本和边界排除规则，再联合粒子与波极化诊断；这是复现建议，本次未下载观测数据或重算本文结果。
## 3.7 补充：术语
| 术语 | 含义与附录入口 |
| --- | --- |
| 3.1 PSD、谱指数与中位数谱 | [[_Documents/appendix/3 MHD Turbulence#3.1 PSD、谱指数与中位数谱\|谱形、绝对功率和斜率统计是不同的量]] |
| 3.2 MHD、惯性与 kinetic range | [[_Documents/appendix/3 MHD Turbulence#3.2 MHD、惯性与 kinetic range\|按回旋频率分段不等于已经识别注入、级联或耗散]] |
| 3.3 MSO、MSE 与半球代理 | [[_Documents/appendix/3 MHD Turbulence#3.3 MSO、MSE 与半球代理\|固定太阳轨道坐标与上游电场坐标回答不同空间问题]] |
| 3.4 MPB、MPR 与 wake | [[_Documents/appendix/3 MHD Turbulence#3.4 MPB、MPR 与 wake\|边界附近、内部重离子区和包含感生磁尾的尾迹要分开]] |
| 3.5 Taylor 假设与重离子折点 | [[_Documents/appendix/3 MHD Turbulence#3.5 Taylor 假设与重离子折点\|航天器频率、对流空间尺度和离子本征尺度并非一回事]] |
| 3.6 KH 注入与级联解释 | [[_Documents/appendix/3 MHD Turbulence#3.6 KH 注入与级联解释\|大尺度剪切可提供能量，谱斜率却不直接测量能量流]] |
| 3.7 拾取离子与 PCW 波源 | [[_Documents/appendix/3 MHD Turbulence#3.7 拾取离子与 PCW 波源\|新生、反射拾取离子与反射太阳风离子需分开识别]] |
| 3.8 季节、EUV 与几何估算 | [[_Documents/appendix/3 MHD Turbulence#3.8 季节、EUV 与几何估算\|逆平方距离关系只说明辐照度的几何因素]] |
## 3.8 链接与校核范围
- 正文 PDF：[本地 19 页正文](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.3%20Ruhunusiri%20et%20al_2017_Characterization%20of%20turbulence%20in%20the%20Mars%20plasma%20environment%20with%20MAVEN.pdf)。
- 转录正文：[[_Documents/docs/mineru_output/3.3 Ruhunusiri et al_2017_Characterization of turbulence in the Mars plasma environment with MAVEN/3.3 Ruhunusiri et al_2017_Characterization of turbulence in the Mars plasma environment with MAVEN\|已有 MinerU markdown]]。
- 旧词汇入口：[[_Documents/words/Part.3 words#3 Characterization of turbulence in the Mars plasma environment with MAVEN observations\|Part.3 words]]；个人旧几何草图：[[zz_Excalidraw/Drawing 2025-12-07 14.52.32.excalidraw\|Drawing 2025-12-07 14.52.32]]，判断分组时以原文 Fig.7 为准。

本次以现有 MinerU 正文阅读，对照 PDF 原页核查主要公式、方法数值、Fig.3–12 图号与结论、重离子估算及季节日期。基础可读性检查为 pass，但转录有坐标／图标残片，不能将其视为全文校对通过。Zotero itemID 7 的链接附件现可解析到当前本地 PDF；题名、DOI、图表与正文均对应本文。
## 3.9 二次整理：修改对照
| 类型 | 旧笔记问题／原有内容 | 本次处理 |
| --- | --- | --- |
| 纠错 | Fig.4 被称为时间分布 | 改为四个位置的谱指数直方图 |
| 纠错 | Fig.3 上游谱被认为是 Fig.6 的 $270^\circ$ 特例 | 核对不同时段口径及网格坐标，删除等同判断 |
| 纠错 | wake 被写成“不是 magnetic tail” | 改为几何尾迹包含感生磁尾，区分范围而非互斥 |
| 纠错 | 半球对照被概括为“很相似” | 补结果矩阵，区分低／高频与电场／激波几何 |
| 纠错 | 暗示可从四个季节标记绘制四季结果 | 明列实际三个窗口；$180^\circ$ 仅是季节定义 |
| 纠错 | EUV 逆平方推算漏写减 1、混用约 45% | 在附录用本文距离重算约 43%，注明非实测 EUV 变化 |
| 澄清 | PSD 求和范围与“幂律谱”混用 | 三分量功率放入同一求和括号，区分 PSD 与拟合幂律 |
| 补充 | 时间窗、网格、噪声过滤细节缺失 | 补 512 s／60 s、网格大小、频率范围与两倍噪声判据 |
| 补充 | 讨论主要停留在上游太阳风 | 补磁鞘、MPB、MPR 与 wake 的谱形和区域差别 |
| 补充 | 重离子尺度、Taylor／空间结构混淆遗漏 | 补 $0.04f_{H^+}$ 条件估算与单航天器限制 |
| 补充 | 三类 PCW 来源和 KH 注入论证不完整 | 补波源证据链、KH 尺度衔接，并区分推测与直接结果 |
| 保留 | Fig.3a 方框编号错位的提醒 | 原 PDF 核实后保留，改以坐标建立对应 |
| 排版 | 图片缺图号、竖排、长英文引文混在方法 | 补图注、相邻图片并排、完整解释移到八项附录 |
# 4 The solar wind interaction with Mars  Locations and shapes of the bow shock and the Magnetic Pile-up Boundary from the observations of the MAG/ER experiment onboard Mars Global Surveyor (have read)
Vigne. D., et al. (2017), The solar wind interaction with Mars  Locations and shapes of the bow shock, _GEOPHYSICAL RESEARCH LETTERS_, 27(1), 49-52. ^paper-vignes-2000-9ff944  

md: [[_Documents/docs/mineru_output/3.4 Geophysical Research Letters - 2000 - Vignes - The solar wind interaction with Mars  Locations and shapes of the bow shock/3.4 Geophysical Research Letters - 2000 - Vignes - The solar wind interaction with Mars  Locations and shapes of the bow shock\|3.4 Geophysical Research Letters - 2000 - Vignes - The solar wind interaction with Mars  Locations and shapes of the bow shock]]  
## 4.1 简介
> [!note] MPB(Magnetic Pile-up Boundary)  
> The solar wind plasma with its frozen-in interplanetary magnetic field perceives the dayside ionosphere as an obstacle. Then, the IMF piles up on the front of the obstacle forming a magnetic barrier. The MPB appears as a sharp and thin plasma boundary marking entry into the magnetic barrier region.

- coordinate: MSO (Mars-centered Solar Orbital coordinate system)
- satellite: Mars global surveyor; equipment: MAG (two redundant triaxial fluxgate magnetometers), ER (electron reflectometer)
### 4.1.1 The identification of BS and MPB  
<div class="excalidraw-svg"><svg version="1.1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 585.9796380090497 771.2402402402402" width="585.9796380090497" height="771.2402402402402" class="excalidraw-svg" style="max-width: 100%; height: auto;"><!-- svg-source:excalidraw --><metadata/><defs><symbol id="image-8aedb935bcb54e55113db318702602b98e2c0203"><image href="data:image/png;base64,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" preserveAspectRatio="none" width="100%" height="100%"/></symbol><style class="style-fonts">      @font-face { font-family: Cascadia; src: url(data:font/woff2;base64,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); }</style></defs><rect x="0" y="0" width="585.9796380090497" height="771.2402402402402" fill="#ffffff"/><g transform="translate(10 10) rotate(0 282.98981900452486 375.6201201201201)"><use href="#image-8aedb935bcb54e55113db318702602b98e2c0203" width="566" height="751" opacity="1"/></g><g transform="translate(109.15158371040718 433.7) rotate(0 16.40625 16.800000000000004)"><text x="0" y="26.50703125" font-family="Cascadia, monospace, Segoe UI Emoji" font-size="28px" fill="#e03131" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">BS</text></g><g transform="translate(138.74533371040718 726) rotate(0 76.171875 12)"><text x="0" y="18.93359375" font-family="Cascadia, monospace, Segoe UI Emoji" font-size="20px" fill="#e03131" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Magnetosheath</text></g><g stroke-linecap="round"><g transform="translate(195.15158371040718 631) rotate(0 9.265770970394726 44.5)"><path d="M0 0 C5.32 25.55, 10.64 51.1, 18.53 89 M0 0 C3.92 18.8, 7.83 37.61, 18.53 89" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(195.15158371040718 631) rotate(0 9.265770970394726 44.5)"><path d="M5.37 67.74 C9.15 73.85, 12.93 79.95, 18.53 89 M5.37 67.74 C8.15 72.23, 10.93 76.73, 18.53 89" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(195.15158371040718 631) rotate(0 9.265770970394726 44.5)"><path d="M22.11 64.26 C21.09 71.36, 20.06 78.46, 18.53 89 M22.11 64.26 C21.36 69.49, 20.6 74.71, 18.53 89" stroke="#e03131" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(246.74533371040718 436.2) rotate(0 24.609375 16.8)"><text x="0" y="26.50703125" font-family="Cascadia, monospace, Segoe UI Emoji" font-size="28px" fill="#e03131" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">MPB</text></g><g transform="translate(337.9797087104072 725) rotate(0 52.734375 12)"><text x="0" y="18.93359375" font-family="Cascadia, monospace, Segoe UI Emoji" font-size="20px" fill="#e03131" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">ionopause</text></g><g stroke-linecap="round"><g transform="translate(311.1515837104072 666) rotate(0 21.85087719298228 26.5)"><path d="M0 0 C13.52 16.4, 27.05 32.8, 43.7 53 M0 0 C12.73 15.43, 25.45 30.87, 43.7 53" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(311.1515837104072 666) rotate(0 21.85087719298228 26.5)"><path d="M22.16 40.31 C28.83 44.24, 35.49 48.16, 43.7 53 M22.16 40.31 C28.43 44.01, 34.71 47.7, 43.7 53" stroke="#e03131" stroke-width="2" fill="none"/></g><g transform="translate(311.1515837104072 666) rotate(0 21.85087719298228 26.5)"><path d="M35.35 29.44 C37.94 36.73, 40.52 44.02, 43.7 53 M35.35 29.44 C37.78 36.3, 40.22 43.16, 43.7 53" stroke="#e03131" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(354.1515837104072 649) rotate(0 -12.5 20)"><path d="M0 0 C-4.17 6.67, -20.83 33.33, -25 40 M0 0 C-4.17 6.67, -20.83 33.33, -25 40" stroke="#e03131" stroke-width="2" fill="none"/></g></g><mask/></svg></div>  

The three simultaneous signatures of the MPB crossings: 1, A more or less sharp increase of the magnetic field magnitude; 2, A reducttion of the electron fluxes greater than 10 eV; 3, a decrease in the fluctuation of the magnetic field. 
### 4.1.2 Fitting   
 ![zz_figure/Pasted image 20260915180443.png\|829](/img/user/zz_figure/Pasted%20image%2020260915180443.png)
Assume the shock surface is symmetric around the $X'$ axis. Using polar coordinates centered at the focus $(X_O, 0, 0)$, the shock shape is a conic section $r = \frac{L}{1 + \epsilon \cos\theta}$. Here, $L$ is the semi-latus rectum, and $\epsilon$ is the eccentricity. 

$R_{SD}$ is the stand-off distance along the $X'$ axis (the nose), while $R_{TD}$ is the stand-off distance along the $Y'$ axis (the flank):
$$
R_{SD} = X_O + \frac{L}{1+\epsilon}, \quad R_{TD} = \frac{L \sin\varphi}{1+\epsilon\cos\varphi}
$$
where $\varphi$ is the polar angle (measured from the focus) to the terminator stand-off point (where the conic crosses the $Y'$ axis with $x'=X_0+r\cos\varphi=0$) relative to the $X'$ axis.

![zz_figure/Pasted image 20260917165013.png\|844](/img/user/zz_figure/Pasted%20image%2020260917165013.png)


### 4.1.3 Aberrated solar ecliptic system（太阳风行差坐标系）
> the shock locations are expressed in an aberrated solar ecliptic system $(X', Y', Z')$, so that the $X'$ axis is opposite to the mean solar wind flow direction in the Mars frame of reference assuming a 4 degree aberration.

- 命名：应为太阳风行差 (solar wind aberration)，由行星相对太阳风的运动引起（伽利略速度合成），非天文光行差。图注写的 aberrated MSO coordinate 即此。
- 做法：MSO 绕 $Z$ 轴旋转
$$
\delta \approx \arctan\frac{V_{orb}}{V_{sw}} \approx \arctan\frac{24.1}{400} \approx 3.4^\circ \;\Rightarrow\; \text{取 } 4^\circ
$$
使 $X'$ 对齐平均来流，边界才近似柱对称于 $X'$，才能用 $r = L/(1+\varepsilon\cos\theta)$ 拟合。

- 忽略的代价：横向错位 $\sim 0.07R$，轴向变化 $\sim 0.002R$。

| 边界 | $R_{SD}$ | 横向错位 | 轴向变化 |
| --- | --- | --- | --- |
| Bow Shock | $1.64\ R_M$ | ~390 km | ~13 km |
| MPB | $1.29\ R_M$ | ~300 km | ~11 km |

- 结论：仅看柱对称剖面可忽略；涉及方位不对称（quasi-parallel/perpendicular、晨昏）则必须旋转。横向偏差 ~300–400 km 与文献/仪器间差异同量级。逐事件比对宜用瞬时 $\delta$，而非固定 $4^\circ$。
## 4.2 补充：术语
| 术语 | 含义 |
| --- | --- |
| 4.1 弓激波、磁鞘与磁场堆积边界 | [[_Documents/appendix/3 MHD Turbulence#4.1 弓激波、磁鞘与磁场堆积边界\|用联合观测区分不同物理区域的边界]] |
| 4.2 太阳风行差坐标系 | [[_Documents/appendix/3 MHD Turbulence#4.2 太阳风行差坐标系\|平均入流方向不必与严格日向轴重合]] |
| 4.3 圆锥曲线焦点与边界距离 | [[_Documents/appendix/3 MHD Turbulence#4.3 圆锥曲线焦点与边界距离\|从焦点和从行星中心量出的距离不同]] |
| 4.4 穿越区间、参数误差与物理变动 | [[_Documents/appendix/3 MHD Turbulence#4.4 穿越区间、参数误差与物理变动\|平均拟合精度不等于瞬时边界稳定程度]] |
| 4.5 采样覆盖与外推限制 | [[_Documents/appendix/3 MHD Turbulence#4.5 采样覆盖与外推限制\|缺少穿越的区域更依赖模型假设]] |
# 5 A New Tool for Understanding the Solar Wind–Venus Interaction: Three-dimensional Multifluid MHD Model (ai generated)
Dang, T., Zhang, B., Yan, M., Lyon, J., Yao, Z., Xiao, S., Zhang, T., & Lei, J. (2023). A new tool for understanding the solar wind–Venus interaction: Three-dimensional multifluid MHD model. _The Astrophysical Journal_, 945(2), 91. https://doi.org/10.3847/1538-4357/acba88
{ #paper-dang-2023-b4b7f5}

## 5.1 简述
本文在 GAMERA 中构建金星全球多流体 MHD 模型，把**不同离子的输运、光化学转化、碰撞换热与电磁响应**放到同一次全球计算中。四种离子分别演化密度、动量和能量，使太阳风质子与行星重离子的不同来源和热历史能够显现；低数值扩散进一步保留边界剪切和夜侧尾迹细结构。作者以电离层剖面及 VEX 磁场穿越比较检验模型的宏观响应。Zotero 条目 95。
### 5.1.1 研究动机：为何从多物种走向多流体（原文 §1）
金星缺少显著的内禀磁场，太阳风直接与电离层和高层大气相互作用；行星际磁场在障碍物前堆积并绕流，形成感应磁层。单航天器观测能够识别局部边界，却难以同时给出全球空间结构和时间演化，因此需要全球模拟连接局地穿越与整体几何。

作者指出，传统多物种单流体模型虽然分别追踪不同离子的密度，却令它们共享速度和温度。这对来自太阳风的 $\mathrm H^+$ 与来自电离层的 $\mathrm O^+$ 尤其受限：两者的来源、受力和热历史不同。本文为各离子增加独立动量、能量方程，并借助高分辨率、低数值扩散算法保留边界剪切层和夜侧尾迹。其定位仍是经过回旋平均的宏观模型，而非解析完整离子轨道的混合模拟。
### 5.1.2 控制方程与多流体约束（原文 §2.1）
模型求解 $\mathrm H^+$、$\mathrm O^+$、$\mathrm O_2^+$、$\mathrm{CO}_2^+$ 四种离子的质量、动量、能量，以及共同的磁场。连续性和磁感应方程分别为原文式 (1)、(4)：
$$
\frac{\partial\rho_i}{\partial t}+\nabla\cdot(\rho_i\boldsymbol u_i)=S_i-L_i,
\qquad
\frac{\partial\boldsymbol B}{\partial t}
=\nabla\times(\boldsymbol u\times\boldsymbol B-\eta\boldsymbol J).
$$
这里 $\rho_i=m_i n_i$，$S_i,L_i$ 是质量产生、损失率，不是直接以粒子数计的反应率；$\boldsymbol u$ 为整体速度，$\eta$ 为电阻率。动量方程还含重力、离子—中性碰撞阻力及粒子损失带走的动量；能量方程相应包含碰撞换热、运动能损失和新生粒子带入的能量。

作者对比离子回旋周期更长的运动取平均，通过式 (5) 的电磁耦合，使各离子共享垂直磁场的整体漂移；沿场方向则由各自的力平衡演化。**物种分离主要体现在平行速度和温度**。磁场推进保留碰撞电阻，Hall 项和电子压力取为次要，形成本文具体的多流体近似。

GAMERA 以七阶迎风空间重构计算界面通量，用约束输运将磁场散度保持在舍入误差量级。高阶重构减轻数值扩散，时间推进与刚性源项则按下文分别求解。
### 5.1.3 光化学、碰撞与固定中性大气（原文 §2.2）
离子源汇由光电离、化学转化与复合共同给出，原文式 (7)、(8) 为
$$
\begin{aligned}
S_i&=m_i\left(P_{\mathrm{ph},i}+\sum_{s,t}k_{si}^{t}n_s n_t\right),\\
L_i&=m_i\left(\alpha_{R,i}n_i n_e+\sum_{s,t}k_{is}^{t}n_i n_t\right).
\end{aligned}
$$
$P_{\mathrm{ph},i}$ 是光电离产生率，$\alpha_{R,i}$ 为复合系数，$k_{si}^{t}$ 表示由反应离子 $s$、中性粒子 $t$ 产生离子 $i$ 的反应系数。式中先计算粒子数源汇，再乘离子质量接入守恒方程。电荷交换改变离子身份，复合移除离子；新增的行星物质进入带电流体后也会改变动量和能量收支，因此不能只更新密度。

中性背景包含 $\mathrm O$、$\mathrm{CO}_2$、$\mathrm O_2$ 和 $\mathrm H$，采用给定高度剖面，不随太阳天顶角改变，也不反向求解动态中性大气。太阳 EUV 输入由 EUVAC 给出并按金星日距调整；模型未包含电子碰撞引起的次级电离。离子—中性碰撞控制低空阻力和换热，电子碰撞则决定电阻率：
$$
\eta=\frac{m_e\left(\sum_n\nu_{en}+\sum_i\nu_{ei}\right)}{n_e e^2}.
$$
这使低空的化学、碰撞主导区与高空的输运主导区能够放在同一套全球计算中，但结果仍依赖输入的大气剖面。

> [!warning] 原文方程与系数表的复现疑点
> 已对照 PDF 第 2–4 页图像：式 (3) 的碰撞换热系数中确实多印有一个 $\boldsymbol u_i$，与第 5 页式 (14) 对应项不一致；式 (6) 保留 $\nabla P_e$，但 §2.1 明确说本次模型忽略电子压力，不能据此认定已演化电子压力。Table 1 将双体反应系数列标成 $\mathrm{cm^{-3}\,s^{-1}}$，与式 (7)、(8) 中乘两个数密度的用法不相容；Table 2 注释确实写成 $\nu_{in}=C_{in}n_i n_n$，也需核对其系数定义。这些不是 MinerU 独有的转写错误。此处保留机制和无歧义的方程，不把可疑表项直接当作可执行参数。
### 5.1.4 求解流程：流体推进后处理刚性源项（原文 §2.3）
每一步先由流体与 Maxwell 求解器更新输运、电磁作用，得到中间态 $U_i^*$；随后用光化学求解器更新质量、动量和能量，得到下一步 $U_i'$。低空反应时间很短，简单显式更新会受到严苛步长限制，因此第二步采用隐式算子分裂。
![_Documents/docs/mineru_output/3.5 Dang-2023-A New Tool for Understanding the Sol/images/e52403c471e6a3b45921ecb6c66f0a191d9193b13700f4d045ff7694ae4dd576.jpg\|center\|650](/img/user/_Documents/docs/mineru_output/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol/images/e52403c471e6a3b45921ecb6c66f0a191d9193b13700f4d045ff7694ae4dd576.jpg)
*Figure 2：每一步先更新流体和磁场，产生中间态，再由光化学源项更新质量、动量和能量；新状态用于下一步输运。*
以质量和能量为例，原文式 (16)、(18) 写成
$$
\rho_i'=\frac{\rho_i^*+S_i\Delta t}
{1+L_i\Delta t/(m_i n_i^*)},
\qquad
\epsilon_i'=\frac{\epsilon_i^*+D\Delta t}{1+C\Delta t}.
$$
$C$ 汇集碰撞与化学损失系数，$D$ 汇集相应输入。损失进入分母，使较大步长下的状态仍保持衰减；输入进入分子，补充新生离子的质量和能量。本文把二阶 MHD 时间推进与一阶隐式源项更新组合，利用低空近光化学平衡、输运较慢的特点处理快反应。

> [!warning] 原文式 (17) 缺少与式 (13) 一致的常数项
> PDF 第 5 页式 (17) 的动量更新分母确实没有 $1+$。由第 4 页式 (13) 直接移项，若记 $\boldsymbol M_i=\rho_i\boldsymbol u_i$、$a_i=\sum_n\nu_{in}+L_i/(m_i n_i^*)$，应得到 $\boldsymbol M_i'=\boldsymbol M_i^*/(1+a_i\Delta t)$。此式是对式 (13) 的代数推导，不是对作者代码的核验；照抄印刷式 (17) 会在 $\Delta t\to0$ 时失去一致性，实际复现需核对实现。
### 5.1.5 网格、边界与三组运行条件（原文 §2.4）
采用 VSO 坐标，$+X$ 指向太阳，$Z$ 垂直金星轨道平面。实际网格为 $256^3$；原文 Figure 3 为显示清楚而降采样成 $64^3$，不是另一组计算分辨率。

| 设置 | 本文取值或处理 |
| --- | --- |
| 内边界与低空网格 | 地表以上 $100\,\mathrm{km}$；$100$–$500\,\mathrm{km}$ 为球形网格，径向分辨率 $10\,\mathrm{km}$ |
| 高空网格 | 外层近椭球形、径向渐粗；磁层边界层约 $10$–$30\,\mathrm{km}$ |
| 外边界范围 | $X/R_V\in[-10,4]$，$Y/R_V,Z/R_V\in[-6,6]$ |
| 内边界条件 | 速度采用不允许等离子体穿过的硬壁；磁场零梯度 |
| 重离子外边界 | 除 $\mathrm H^+$ 外，各离子密度和温度采用零梯度条件 |

三组运行均使用太阳风密度 $12\,\mathrm{cm^{-3}}$、速度 $(-400,0,0)\,\mathrm{km\,s^{-1}}$ 和质子温度 $1.5\times10^5\,\mathrm K$：

| Run | IMF，单位 $\mathrm{nT}$ | F10.7 | 用途 |
| --- | --- | --- | --- |
| 1 | $(0,10,0)$ | 200 | 太阳活动高年基准 |
| 2 | $(0,10,0)$ | 80 | 太阳活动低年基准 |
| 3 | $(0.35,-5.65,6.32)$ | 80 | 与 2010-11-18 VEX 磁场穿越比较 |

Run 1、2 固定所列太阳风密度、速度、温度和 IMF，比较太阳活动及大气输入变化。Run 3 用 VEX 平均 IMF 描述特定穿越，速度和密度仍采用相同的理想化输入。
### 5.1.6 电离层：从光化学平衡过渡到输运控制（原文 §3.1）
Figure 4 给出模拟 $25\,\mathrm{min}$ 时的日下点高度剖面。高年约 $200\,\mathrm{km}$ 以下由 $\mathrm O_2^+$ 主导，峰值约 $8\times10^5\,\mathrm{cm^{-3}}$；$\mathrm{CO}_2^+$ 峰值约 $2\times10^4\,\mathrm{cm^{-3}}$。这些分子离子主要处于低空、近光化学平衡区。更高处反应时间增长，输运相对重要，$\mathrm O^+$ 成为主导离子，在约 $220\,\mathrm{km}$ 处达到约 $10^5\,\mathrm{cm^{-3}}$。

低年电离层更受压缩，$\mathrm O^+$ 峰值降至约 $10^4\,\mathrm{cm^{-3}}$，太阳风 $\mathrm H^+$ 可深入至约 $300\,\mathrm{km}$。约 $160\,\mathrm{km}$ 以下，频繁离子—中性碰撞使离子温度接近中性温度；向上碰撞减弱后，各物种温度分离。图中高空稀少重离子的高温与其很低的密度同时出现，不能只取温度便称其具有最大的热压力。作者将这些剖面与既有观测、模拟作一致性比较。

> [!warning] 原文将密度与复合损失率的平方关系混写
> PDF 第 6 页 §3.1 确实写“$\mathrm O_2^+$ density proportional to $n_e^2$”。按本文式 (8)，复合损失是 $\alpha_R n_{\mathrm O_2^+}n_e$；只有在该离子主导、$n_{\mathrm O_2^+}\simeq n_e$ 时，**损失率**才近似正比于 $n_e^2$。若产生率固定并达到平衡，则有 $n_e\sim\sqrt{P/\alpha_R}$。后者是对源汇方程的解释性推导，不能把原文那句话直接用作密度标度律。
### 5.1.7 感应磁层、磁场堆积与夜侧尾迹（原文 §3.2）
高年结果的日下线在距行星中心约 $1.4R_V$ 处出现弓激波。激波将流动动能转入热能与磁能，磁场随后在电离层前堆积。Figure 5 的 5 min 剖面以热压较强，持续恒定输入后磁压还会累积，展示堆积随时间发展的过程。

Figure 6 中，$\mathrm H^+$ 描绘太阳风、弓激波和磁鞘；$\mathrm O^+$ 则从电离层进入边界层与夜侧尾迹，呈现由日侧延伸来的双叶和细丝结构。作者将边界起伏与太阳风—电离层速度剪切驱动的 Kelvin–Helmholtz 不稳定性（KHI）联系起来。分子离子主要留在低空，故这幅全球图没有展示它们。
![_Documents/docs/mineru_output/3.5 Dang-2023-A New Tool for Understanding the Sol/images/4a27c683dd28eae52128887eb91215eb59eb080544cb84aaa2ab5f74efeb680a.jpg\|center\|720](/img/user/_Documents/docs/mineru_output/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol/images/4a27c683dd28eae52128887eb91215eb59eb080544cb84aaa2ab5f74efeb680a.jpg)
*Figure 6：模拟 $25\,\mathrm{min}$ 时的数密度；左列 $\mathrm H^+$、右列 $\mathrm O^+$，上排为 $X$–$Z$ 面，下排为 $X$–$Y$ 面。不同来源的离子使太阳风压缩区与行星物质输运路径得以区分。*
Figure 7、8 进一步给出磁场分量与三维场线：在输入 IMF 沿 $+Y$ 的条件下，$B_Y$ 主导并在日侧堆积；$X$–$Y$ 面两侧 $B_X$ 反号，与绕过电离层的披覆磁场几何一致。夜侧场线扭曲、结构复杂。作者把尾迹湍流和电离层空洞列为后续可研究对象，本文并未仅凭这些图就完成湍流谱、能量级联或空洞机制的检验。
### 5.1.8 与 VEX 的比较验证了什么（原文 §3.3）
选取 2010-11-18 的穿越轨道，以航天器进入太阳风后约 04:30 UT 的平均磁场作为 Run 3 输入。VEX 在约 03:53 UT 进入磁鞘、04:06 UT 穿过弓激波；Figure 9 显示模型重现了感应磁层—磁鞘—太阳风的整体磁场变化，但局部波动与幅值并非逐点重合，$B_X$ 的偏差尤其明显。作者将偏差与固定 IMF、理想化太阳风速度和密度联系起来。由于缺少该次 VEX 等离子体数据，此轨道的直接比较只包括磁场。
![_Documents/docs/mineru_output/3.5 Dang-2023-A New Tool for Understanding the Sol/images/figure-09-original.png\|center\|700](/img/user/_Documents/docs/mineru_output/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol/images/figure-09-original.png)
*原文 Figure 9：上方为 VEX 轨道及对应时间，下方为沿轨道的磁场分量与总场强；蓝线为观测，红线为模型，横轴为世界时。模型再现了磁鞘处的总体增强及随后穿越弓激波后的下降，也能看到观测中的波动及局部偏差。* [原文 PDF 第 10 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol.pdf)

这次轨道比较重点检验磁场堆积、磁鞘和弓激波之间的整体转换。选择近乎垂直日—金星连线的 IMF 使边界特征较清楚；四物种密度剖面则在前面的电离层结果中与既有观测比较。两类验证分别检查全局磁几何与组分结构。
### 5.1.9 细结构、逃逸及适用边界（原文 §4–5）
Figure 10 将压力扰动、流速扰动与实际网格叠在一起，展示剪切边界如何卷曲成 KHI 型涡旋。低数值扩散保留了这种空间组织，使全球模型可以进一步研究重离子怎样经边界混合进入尾迹。若以其计算增长率或输运量，网格加密比较是随后的定量检验步骤。
![_Documents/docs/mineru_output/3.5 Dang-2023-A New Tool for Understanding the Sol/images/d255cd859c47ee29ef2a49859208e46e4b5aa348d006749db3f44284a5cbdb29.jpg\|center\|650](/img/user/_Documents/docs/mineru_output/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol/images/d255cd859c47ee29ef2a49859208e46e4b5aa348d006749db3f44284a5cbdb29.jpg)
*Figure 10：高年运行 $9.8\,\mathrm{min}$ 时的 $\mathrm O^+$ 热压力扰动与整体流速扰动；下部放大图叠加网格，用于展示边界卷曲的实际分辨情况。*
作者估得氧离子逃逸率约 $4\times10^{24}\,\mathrm{s^{-1}}$，量级与所引观测接近。边界混合与夜侧尾迹共同提供行星物质外流路径；KHI 的更详细三维分析可沿原文引用的 Dang et al.（2022）继续阅读。

全文的主线是：**物种独立响应 + 化学源汇与碰撞 + 低扩散全球求解 → 从低空化学平衡连续连接到感应磁层和尾迹输运。** 模型采用外给中性大气、忽略 Hall 和电子压力，适合研究这一宏观层次。向火星迁移时，可沿相同框架重设化学、中性剖面与壳磁场，并按目标尺度判断是否加入非理想电场。
## 5.2 链接
| 内容 | 链接 |
| --- | --- |
| 本地 PDF | [Dang et al. (2023) 原文](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.5%20Dang-2023-A%20New%20Tool%20for%20Understanding%20the%20Sol.pdf) |
| MinerU 正文 | [[_Documents/docs/mineru_output/3.5 Dang-2023-A New Tool for Understanding the Sol/3.5 Dang-2023-A New Tool for Understanding the Sol\|按原文章节阅读]] |
## 5.3 补充：术语
| 术语 | 含义 |
| --- | --- |
| 5.1 多物种与多流体 | [[_Documents/appendix/3 MHD Turbulence#5.1 多物种与多流体\|独立物种方程仍须结合模型中的速度约束理解]] |
| 5.2 光化学源项与质量加载 | [[_Documents/appendix/3 MHD Turbulence#5.2 光化学源项与质量加载\|粒子产生和损失同时影响密度、动量与能量]] |
| 5.3 刚性源项与算子分裂 | [[_Documents/appendix/3 MHD Turbulence#5.3 刚性源项与算子分裂\|分开处理快反应与慢输运以稳定推进]] |
| 5.4 网格分辨率与数值扩散 | [[_Documents/appendix/3 MHD Turbulence#5.4 网格分辨率与数值扩散\|低扩散算法怎样保留边界剪切和细丝]] |
| 5.5 模型验证与遗漏物理 | [[_Documents/appendix/3 MHD Turbulence#5.5 模型验证与遗漏物理\|用轨道磁场与组分剖面分别检查模型响应]] |
# 6 Introduction to Modern Magnetohydrodynamics  
[3.6 ModernMHD (Galtier)_withBookmarks](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.6%20ModernMHD%20(Galtier)_withBookmarks.pdf) ^paper-galtier-2016-301d11  
## 6.1 补充：术语
| 术语 | 含义 |
| --- | --- |
| 6.1 理想 MHD 与模型闭合 | [[_Documents/appendix/3 MHD Turbulence#6.1 理想 MHD 与模型闭合\|宏观方程需要尺度近似及压力能量闭合]] |
| 6.2 磁通冻结与场强变化 | [[_Documents/appendix/3 MHD Turbulence#6.2 磁通冻结与场强变化\|随流体的磁通守恒不等于场强固定]] |
| 6.3 间断面参考系与法向分量 | [[_Documents/appendix/3 MHD Turbulence#6.3 间断面参考系与法向分量\|跨界面输运由相对界面的法向运动决定]] |
| 6.4 Rankine–Hugoniot 跳跃条件 | [[_Documents/appendix/3 MHD Turbulence#6.4 Rankine–Hugoniot 跳跃条件\|积分守恒约束连接上下游而非解析薄层内部]] |
| 6.5 接触、切向与旋转间断 | [[_Documents/appendix/3 MHD Turbulence#6.5 接触、切向与旋转间断\|按质量通量及磁场几何区分不同间断]] |
| 6.6 激波、熵增与可逆压缩 | [[_Documents/appendix/3 MHD Turbulence#6.6 激波、熵增与可逆压缩\|升温不等同于不可逆加热]] |
| 6.7 激波几何与无碰撞机制 | [[_Documents/appendix/3 MHD Turbulence#6.7 激波几何与无碰撞机制\|区分法向夹角和实现耗散的粒子机制]] |
# 7 Detection of Zwan-Wolf effect in the ionosphere of Mars (ai generated)
Fowler, C. M., Hanley, K. G., McFadden, J., Mitchell, D., Halekas, J., Andersson, L., Bark, D., Ma, Y., Chaston, C., Sanchez-Cano, B., Lester, M., Brain, D., Mazelle, C., Espley, J., Benna, M., Jolitz, R., Ramstad, R., & Curry, S. (2026). Detection of Zwan-Wolf effect in the ionosphere of Mars. *Nature Communications*, **17**, 4224. https://doi.org/10.1038/s41467-026-72251-9
{ #paper-fowler-2026-06f8f2}

## 7.1 简述
**本文把火星电离层的磁压缩连接到重离子输运。** 五个磁增强前沿同时出现离子密度下降、温度升高和尾向偏转，支持不均匀受压的披覆磁通管向尾侧排出等离子体的 Zwan–Wolf 图景。论文还把 LPW 和 STATIC 的实际扫描时刻与前沿对齐，解释两类产品为何给出不同的快速响应。本条侧重多物种流体、仪器响应与能量预算，与相干结构卷的事件导读互补。
### 7.1.1 从磁鞘耗空到电离层输运（原文引言）
Zwan–Wolf 效应的直观图景是：太阳风推动磁通管抵达行星障碍物，非均匀压缩使管内等离子体沿磁通管向侧面／尾侧重新分配，在被压缩区域形成密度耗空。火星没有全球偶极磁场，但感应磁层中的日侧披覆磁场仍提供弯曲磁通管几何。作者把过去火星磁鞘耗空研究的视角进一步推进到**电离层内部的本地重离子**。

本研究以当地重离子组成、密度变化和流向作为过程诊断。宏观上，磁通管受压改变压力和流动分布；微观上，电磁场、各物种压力与碰撞共同传递动量。术语 7.1 展开这一受力关系，帮助把整体排流图景与分物种方程接起来。
### 7.1.2 ICME 后的轨道与环境（原文 Results：Overview）
个例日期为 **2023-12-10**，距离前一日约 19:25 UTC 的 ICME 激波冲击约 12–13 h。MAVEN 依次采样太阳风、强扰动磁鞘、日侧至夜侧电离层和夜侧侧翼磁鞘；近火点约 185 km，接近晨昏线。上游 IMF 接近径向，但本次仍可辨认弓激波、磁鞘及磁堆积区域。

电离层背景场约 100 nT，显著高于当地通常几十 nT 的量级，且位置远离最强壳磁场。其方向主要水平、由日侧披覆至夜侧。粒子组成由 $\mathrm O_2^+$ 主导，密度为数 $10^4\,\mathrm{cm^{-3}}$，与磁鞘中的质子群体不同。

同期天问一号位于下游，Mars Express 的仪器配置也难以跟踪秒级压力变化；本文因而以 ICME 后的磁鞘环境和边界响应推断外部驱动。若增加同步上游监测，就能进一步把各前沿与压力脉冲及传播时延对应。
### 7.1.3 五个磁结构及粒子响应（原文 Results：Magnetic structures）
Figure 2 标出五个快速增强、缓慢回落的磁压缩，主要变化来自 $B_X$。这个非对称轮廓使前沿、后沿可以分开对齐，分别比较密度、温度与流向的响应。

| 观测 | 论文报告的特征 | 对解释的作用 |
| --- | --- | --- |
| 磁场 | 前沿增量约 50 nT，前沿约 2 s，后沿约 30–60 s | 时间不对称的强压缩结构 |
| 离子密度 | 前沿比背景低约 30–40%，后沿恢复／增强 | 并非随场强简单同向增加 |
| 离子温度 | 前沿升高数百 K，个别接近增加 1000 K | 伴随密度下降的温度响应 |
| 压力 | 磁压超过离子、电子热压之和一个数量级以上 | 不支持简单静态总压平衡结构 |
| 离子方向分布 | 前沿发生向下及尾侧偏转 | 密度下降同时伴随输运方向变化 |

STATIC 在这次姿态下覆盖离子分布，密度不确定度小于约 20%；作者据此认为约 30–40% 的变化可信。NGIMS 的视场较窄，流向偏转会让部分离子移出其视场，所以它给出的更大耗空不能全部当成真实密度下降。电子密度在缓慢后沿的恢复较一致，却没有在所有前沿同步下降，下一节解释这种差别。
### 7.1.4 为什么电子仪器会漏掉前沿（原文 Results：Correlations；Discussion：Instrumental considerations）
LPW 在 4 s 内取得 128 个电流点，再以整条 I–V 曲线拟合密度、温度和电位。约 2 s 的前沿会让曲线前后部分对应不同环境，破坏稳态拟合前提。因此有效响应由整次扫描及其相对于前沿的时刻决定；图中实际扫描对照使这个影响可具体检查。

STATIC 也用约 4 s 扫完整离子分布，但每个能量档停留约 0.12 s；本例的主要低能离子集中在少数能量档，扫描在五个前沿都采到其中一部分，故能捕捉变化。其图中约 2–10 eV 是仪器参考系能量，尚含航天器速度与电位效应，不能直接称为电离层离子的本征热能。

| ![_Documents/docs/mineru_output/3.7 Fowler et al. 2026 - Zwan-Wolf effect at Mars/images/a46673d25c1efd90333373b0931c19647c96e86ffde6409cced573a1372e1378.jpg\|center\|480](/img/user/_Documents/docs/mineru_output/3.7%20Fowler%20et%20al.%202026%20-%20Zwan-Wolf%20effect%20at%20Mars/images/a46673d25c1efd90333373b0931c19647c96e86ffde6409cced573a1372e1378.jpg) | ![_Documents/docs/mineru_output/3.7 Fowler et al. 2026 - Zwan-Wolf effect at Mars/images/7c9df533b744d087980875cefbaec2f7b031ed2e73e070cf8caef8a4f0679b01.jpg\|center\|480](/img/user/_Documents/docs/mineru_output/3.7%20Fowler%20et%20al.%202026%20-%20Zwan-Wolf%20effect%20at%20Mars/images/7c9df533b744d087980875cefbaec2f7b031ed2e73e070cf8caef8a4f0679b01.jpg) |
| --- | --- |

*Figure 2（左）：五个磁结构及密度、温度、压力与方向分布；Figure 3（右）：前沿相对 LPW、STATIC 扫描时序的位置，说明相同名义扫描周期的仪器仍可给出不同响应。*

LPW 与 STATIC 所测电位绝对值还相差约 1 V，作者联系到传感器安装距离与不同电位等势面；优先比较相对变化。物理上准中性并未因此失效，测量、拟合和视场效应必须先于“离子电子分离”的解释。
### 7.1.5 结构从哪里来、怎样传播（原文 Discussion：Generation and propagation）
作者提出的链条是：**扰动磁鞘中的动压脉冲 → 磁堆积边界向下运动并增加磁压 → 强磁压缩结构进入电离层 → 在披覆几何下伴随尾向粒子输运。** Figure 1 的一次电离层进入—退出—再进入，为边界受脉冲推动提供线索；但整段磁鞘动力学未被完整重建。原文还特别指出约 07:35 的 SWIA 密度跳变是衰减器状态改变，不应拿它作为物理脉冲证据。

传播性质按低温、强磁压缩的快磁声近似解释。原文 Methods 式 (2)–(8) 使用
$$
V_A=\frac{B}{\sqrt{\mu_0\rho}},\qquad \rho=\sum_i N_i m_i,\qquad V_g\approx V_A.
$$
以 $\mathrm O_2^+$ 为主要质量组分，模型给出 $V_A$ 约 2–4 km/s，讨论取约 2 km/s，声速约 0.5 km/s。按低热压快磁声近似，这个阿尔芬速度用作群速度及尺度换算的量级。

向下传播的主要观测线索是：近火点前后总是先看到陡前沿、后看到缓慢后沿，而简单静止分层结构在轨道转折后应反转穿越顺序；航天器近乎水平飞行，作者据此认为其垂直多普勒影响较小。单点观测仍不能完全排除更复杂的三维空间结构。

> [!note] 磁扩散估算的单位校核（PDF 第 10–11 页）
> 原文以 $\tau=\mu_0\sigma L_B^2$、$\sigma=N_eq^2/(m_e\nu_{\mathrm{tot}})$ 报告全结构小于 2 s、8 km 前沿约 0.006 s。既有笔记按印刷参数统一到 SI 后得到约 $3.5\times10^5$ s 和 $2.2\times10^3$ s；完整输入与算术见术语 7.4。复现需核查有效电导、密度单位与长度定义，传播方向仍由前后沿顺序另行约束。
### 7.1.6 Zwan–Wolf 解释与磁化状态（原文 Discussion：Impact on the ionosphere）
作者比较前沿尺度与粒子回旋运动：约 2 s、4–8 km 的前沿中，电子回旋频率约 2800 Hz、半径约 6 m；$\mathrm O_2^+$ 的频率约 0.05 Hz、半径约 1.5 km。电子可在前沿变化期间完成许多回旋，离子虽回旋半径不大，却需要约 20 s 才完成一圈，因此不能在约 2 s 的变化期间作同样的绝热响应。

**磁增强、密度下降与尾向偏转共同连接了压缩和排流。** 结构前沿向下移动，将压力变化带入电离层；粒子在受压区向尾侧重新分配。电子可快速作回旋响应，重离子在约 2 s 前沿上来不及完成一周，因而需要按快速集体响应而非绝热镜反射处理。

> [!note] 原文频率与周期的文字混用（PDF 第 7、11 页）
> 原文把“回旋频率小于时间尺度”或频率“更长”等说法用于磁化判断，量纲上不成立。式 (18) 明确定义的是 Hz 频率，数值支持的正确比较是回旋周期 $1/f_g$ 与约 2 s 的前沿时间，或回旋频率与约 0.5 Hz 的变化频率。这里注明概念修正，不改动原始转写文件。

本例为多物种模型提出明确的目标：同时重现磁峰处的密度耗减、升温与尾向流，并在约 2 s 的前沿上处理电子和重离子的不同响应。这样可将本文的观测组合转化为分物种动量和能量方程的检验条件。
### 7.1.7 安静时期为何不易探测（原文 Discussion：Impact）
本文对可探测性的估算很有启发性。利用
$$
P_{\mathrm{mag}}=\frac{B^2}{2\mu_0},
$$
本例背景约 100 nT、峰值约 150 nT，对应磁压增量约 $5\times10^{-9}\,\mathrm{Pa}$；假设安静时期从 30 nT 增至 35 nT，增量约 $1.2\times10^{-10}\,\mathrm{Pa}$，小约 40 倍。事件中 STATIC 的偏转约跨八个角度档，每档约 $2.86^\circ$，合计约 $23^\circ$。

若取偏转角与磁压增量成正比，安静时估计为约 $0.6^\circ$，低于 STATIC 角分辨率。这个可探测性算例说明强扰动怎样让微弱排流变得可见；在更多背景下的幅度关系可进一步用事件样本检验。
### 7.1.8 升温、向下能流与粒子分配（原文 Discussion：Enhanced ion temperatures；Estimates）
前沿密度下降而离子温度、甚至热压升高，不支持简单可逆响应。作者提出 Landau 阻尼可能与高能尾有关，但也指出传播与主要流动方向不同，机制未定。观测到的离子热速度仍明显低于逃逸速度，所以本例**没有显示近火点处显著直接逃逸**。

原文式 (1)、(20) 估计磁扰动携带的向下能流：
$$
E_f=V_g\frac{(\delta B)^2}{2\mu_0}\approx2\times10^{-6}\,\mathrm{W\,m^{-2}},
$$
取 $V_g\approx2\,\mathrm{km\,s^{-1}}$、$\delta B\approx50\,\mathrm{nT}$，用群速度乘扰动能密度估算能流。上一节磁压差描述受压幅度，这里扰动幅度平方用于波能预算。

作者把沉积区设在航天器下方 100–150 km，比较能量全给中性 $\mathrm{CO}_2$ 或全给较少的 $\mathrm O_2^+$ 两种极限。它将相同面积能流换算成不同物种的每粒子份额，显示能量分配对离子增能的重要性。MAVEN 没有进入作者假定的 100–150 km 沉积层；作者说明这一高度范围的选取带有一定任意性，实际能流在中性粒子和离子间如何分配尚不清楚，可能需要进一步模拟。

> [!warning] 低空能量预算存在原文计数与单位疑点（PDF 第 11 页）
> 原文写单位面积为 $1\,\mathrm{m^{-2}}$、体积为“50 $\mathrm{km^{-3}}$”，显然不能作为面积、体积单位。若按其意图使用 $1\,\mathrm{m^2}$ 乘 50 km，再用给定离子密度 $5\times10^4\,\mathrm{cm^{-3}}$，离子总数应为 $2.5\times10^{15}$，而不是印刷的 $5\times10^{14}$。相同能流均分后约为每离子 $0.005\,\mathrm{eV\,s^{-1}}$，低于作者约 $0.02\,\mathrm{eV\,s^{-1}}$ 的估计。本文的“约 100 次结构”或“少量离子约 5–6 次即可达到逃逸能”不能当作已核验定量结论；原文记录与复算见术语 7.5。
### 7.1.9 总结与本库中的位置（原文结论、Methods）
![_Documents/docs/mineru_output/3.7 Fowler et al. 2026 - Zwan-Wolf effect at Mars/images/7e49e2dff8d6923d69edaa42d508d265ea3ca14d76bd92c6e60600402eee6a2b.jpg\|center\|800](/img/user/_Documents/docs/mineru_output/3.7%20Fowler%20et%20al.%202026%20-%20Zwan-Wolf%20effect%20at%20Mars/images/7e49e2dff8d6923d69edaa42d508d265ea3ca14d76bd92c6e60600402eee6a2b.jpg)
*Figure 4：全球—局部机制示意。动压增强将磁压缩带入电离层，伴随尾向输运；灰色区标出航天器采样以下的候选沉积层。*
Methods 以 80 s 滑动背景计算相对磁场和密度，70、90 s 给出相近结果。五个结构在同一次轨道中提供重复前沿比较；基础观测和图源数据公开，详细处理与绘图代码按作者说明可索取。

| 与已有笔记的联系 | 本文新增的价值 | 联合阅读的重点 |
| --- | --- | --- |
| [[_Documents/2 Coherent structures#17.1 简述\|Halekas 2011 锯齿结构]] | 提供低能重离子、密度与流向的联合证据 | 比较较高高度部分电子响应与低高度重离子输运。 |
| [[_Documents/3 MHD Turbulence#4 The solar wind interaction with Mars  Locations and shapes of the bow shock and the Magnetic Pile-up Boundary from the observations of the MAG/ER experiment onboard Mars Global Surveyor (have read)\|火星边界位置研究]] | 显示强扰动下边界与内部等离子体的动态响应 | 将平均几何与逐次粒子环境识别结合。 |
| [[_Documents/3 MHD Turbulence#5.1 简述\|金星多流体模型]] | 为多物种、低空输运与能量分配提出观测约束 | 在全球模型中加入相应组分、碰撞和电磁响应。 |

后续研究可以围绕两条链推进：一条将前沿、低能离子耗减和尾向流在更多事件中对齐；另一条用统一单位和多物种模型计算传播、碰撞及能量分配。本文给出观测约束，下面保留的扩散和沉积算术校注则明确了模型复现需要核查的参数。
## 7.2 链接
| 内容 | 链接 |
| --- | --- |
| 本地 PDF | [Fowler et al. (2026)，13 页原文](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.7%20Fowler%20et%20al.%202026%20-%20Zwan-Wolf%20effect%20at%20Mars.pdf) |
| MinerU 正文 | [[_Documents/docs/mineru_output/3.7 Fowler et al. 2026 - Zwan-Wolf effect at Mars/3.7 Fowler et al. 2026 - Zwan-Wolf effect at Mars\|转换正文及论文原图]] |
| 发表页面 | [Nature Communications DOI](https://doi.org/10.1038/s41467-026-72251-9) |
| 原文图源数据 | [Figshare 数据 DOI](https://doi.org/10.6084/m9.figshare.31378981) |
| 原文任务数据入口 | [MAVEN Science Data Center](https://lasp.colorado.edu/maven/sdc/public/) |

原文定位：五个前沿和扫描对照见 Results，压缩排流解释见 Discussion，传播、扩散与沉积估算见 Methods。频率／周期、单位换算及离子计数的既有页面校注保留在对应位置。
## 7.3 补充：术语
| 术语 | 含义 |
| --- | --- |
| 7.1 Zwan–Wolf 图景与沿场动力学 | [[_Documents/appendix/3 MHD Turbulence#7.1 Zwan–Wolf 图景与沿场动力学\|非均匀压缩与尾向重新分配需要完整的力学解释]] |
| 7.2 磁化状态与快磁声尺度 | [[_Documents/appendix/3 MHD Turbulence#7.2 磁化状态与快磁声尺度\|粒子能否跟随变化取决于时间和空间两类尺度]] |
| 7.3 扫描仪器与有效时间分辨率 | [[_Documents/appendix/3 MHD Turbulence#7.3 扫描仪器与有效时间分辨率\|扫描跨度与事件宽度共同决定反演的有效响应]] |
| 7.4 磁扩散估算的单位与尺度 | [[_Documents/appendix/3 MHD Turbulence#7.4 磁扩散估算的单位与尺度\|电导、单位和厚度怎样共同影响扩散估算]] |
| 7.5 扰动能流与粒子能量预算 | [[_Documents/appendix/3 MHD Turbulence#7.5 扰动能流与粒子能量预算\|能流、粒子总数及沉积假设共同决定每粒子增能]] |



# 8 Martian Bow Shock and Magnetic Pileup Boundary Models Based on an Automated Region Identification
Němec, F., Linzmayer, V., Němeček, Z., & Šafránková, J. (2020). *Journal of Geophysical Research: Space Physics*, 125(11), e2020JA028509. [DOI](https://doi.org/10.1029/2020JA028509)
{ #paper-nemec-2020-028509}


## 8.1 用区域识别拟合两条边界
**研究对象与区域。** 作者利用 MAVEN 从任务开始至 2020 年 2 月的磁场和等离子体观测，建立随环境条件变化的弓激波（BS）及磁堆积边界（MPB）经验模型。在本文的划分中，从太阳向火星依次是：太阳风、BS、磁鞘、MPB、感应磁层。BS 分隔上游太阳风和受激波减速压缩的磁鞘；MPB 是感应磁层的外边界。感应磁层位于 MPB 内，也位于 BS 内。

**先用观测给每个点分类。** 一个点指航天器某时刻的测量和位置。作者把每条轨道分成约 2.3 h 的半轨，在其中选取距火星中心超过 $2.5R_M$、MSO 坐标 $x>1R_M$ 且流速大于 300 km/s 的上游观测，分别求出太阳风流速 $v_{\rm sw}$、离子密度 $n_{\rm sw}$ 和场强 $B_{\rm sw}$ 的平均值。没有合适上游观测的半轨不使用；将这组参照应用于整段半轨，意味着上游条件在该时段不能剧烈变化。随后用各时刻的 SWIA 流速 $v$、测得的离子密度 $n$ 和 MAG 场强 $B$ 与上游值之比分区；三个条件须同时满足。[上游参照的选取](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf) · [原文图 2 与分类条件](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)

| 观测识别区域 | $v/v_{\rm sw}$ | $n/n_{\rm sw}$ | $B/B_{\rm sw}$ |
| --- | --- | --- | --- |
| 太阳风 | 0.85–1.15 | 0.7–1.3 | 0.7–1.3 |
| 磁鞘 | 0.35–0.85 | 不小于 1.5 | 不小于 2 |
| 感应磁层 | 不大于 0.35 | 小于 0.4 | 不小于 0.5 |

这些是作者选取的识别阈值，不满足任一区域全部条件的点不参与后续拟合。特别是，SWIA 在感应磁层内可能漏测低能离子，因此表中的低密度是**仪器测得的低密度**，不能直接理解为该处真实离子总密度必然很低。
![_Documents/docs/mineru_output/3.8 Němec et al. 2020 - Martian Bow Shock and Magnetic Pileup Boundary Models/images/e47c8608cd02b27349f6c9314c37123d057ff30be85b76feea900d9ce0ac8b22.jpg\|center\|500](/img/user/_Documents/docs/mineru_output/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models/images/e47c8608cd02b27349f6c9314c37123d057ff30be85b76feea900d9ce0ac8b22.jpg)
*原文 Figure 2(a)：横轴为密度比，纵轴为场强比，颜色表示对应比值格内的观测点数。白线标出三类区域在这两个量上的识别范围；实际分类还须同时满足上表的流速条件。*

**再用区域标签拟合边界。** 标签由上述观测参数确定，不是先画一条边界再按照内外位置赋予的。对一组候选模型，作者分别计算下表中的两项点数之和，调整模型参数，使两项之和最大。拟合时，同一组系数结合各观测对应的动压、辐照度和地壳场，计算该观测所对应的候选边界；不是将所有时刻强行放在一条固定边界上比较。

| 拟合边界 | 应落在模型外侧  | 应落在模型内侧   | 不计入这条边界的得分 |
| ---- | -------- | --------- | ---------- |
| BS   | 识别为太阳风的点 | 识别为磁鞘的点   | 感应磁层点      |
| MPB  | 识别为磁鞘的点  | 识别为感应磁层的点 | 太阳风点       |

例如，比较两条候选 MPB 时，若一条让 8 个磁鞘点在外、10 个感应磁层点在内，得分为 18；另一条对应 9 个和 8 个，得分为 17，前一条更符合这组标签。这里的点数是两侧正确分配的**总数**，不是区域大小。远离边界的点往往对不同候选模型都处在同一侧，不能区分候选模型；会改变相对得分的是候选边界之间的点。该方法不需要逐次挑选穿越时刻，但得到的仍是经验边界，不保证每次观测都位于模型预期的一侧。[原文拟合方法](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)

**边界形状与输入。** 两条边界都写成太阳风行差修正后、绕迎风轴对称的抛物线。$x$ 是沿修正后迎风轴的坐标，$\rho$ 是到该轴的垂直距离。$x_0$ 是**火星中心到边界迎风鼻部的距离**，不是火星表面太阳下点到中心的距离：令 $\rho=0$，就得到边界鼻部 $x=x_0$。原文式 (1)–(2) 为
$$
\rho^2=\alpha(x_0-x),\qquad x_0=C P_{\rm sw}^{\beta} F^{\gamma} B_{\rm crust}^{\delta}.
$$
$x$、$\rho$ 与 $x_0$ 以火星半径 $R_M$ 表示；$\alpha$ 控制曲线向侧翼张开的程度。$P_{\rm sw}$ 是上游太阳风动压（nPa），按全质子组成由密度与速度估算；$F$ 是火星处逐日 5–90 nm 电离辐照度（$\mathrm{mW\,m^{-2}}$）；$B_{\rm crust}$ 是所处经纬度上方 400 km 的 Cain 等（2003）地壳场强度（nT）。下表系数对应这些输入单位。对每条边界，$\alpha$ 不随环境输入变化；单独改变 $x_0$ 时，抛物线沿 $x$ 方向平移，而不是重新拟合张开度。地壳场输入会随所取位置变化。[原文式 (1)–(2)、表 1](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)

| 边界 | $\alpha$ | $C$ | $\beta$ | $\gamma$ | $\delta$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| BS | 4.219 | 1.464 | −0.063 | 0.205 | 0.018 |
| MPB | 1.567 | 1.187 | −0.065 | 0.094 | 0.038 |

在其余输入固定时，动压升高使两条边界向火星移动，辐照度或地壳场升高使边界向外移。指数比较的是**相同输入相对变化引起的鼻部距离相对变化**：例如辐照度提高 10%，BS 和 MPB 的 $x_0$ 分别增加约 2.0% 和 0.9%。作者提出，辐照增强可能提高电离层密度和电导，使感应磁层更有效地阻挡太阳风，进而推动边界外移；这是对经验关系的物理解释，指数本身不是机制推导。太阳下点附近观测稀少，鼻部距离主要靠外推；作者认为 BS 在修正坐标 $x<0$、MPB 在 $x<-0.5R_M$ 时不可靠。极端输入也可能超出拟合样本覆盖。

图 7 把动压、辐照度与地壳场的高低组合放在一起。“低”和“高”分别指样本中对应参数的最低三分之一和最高三分之一；每个面板先筛出满足该组合的观测，再用这组观测的三个输入中位数画模型边界。比较 (a) 的低动压、高辐照度、强地壳场与 (h) 的相反组合，BS 鼻部由 $1.818R_M$ 变为 $1.416R_M$，MPB 由 $1.473R_M$ 变为 $1.182R_M$。三项条件同时改变，因此这是联合变化，不能把整个位移归给单一因素。
![_Documents/docs/mineru_output/3.8 Němec et al. 2020 - Martian Bow Shock and Magnetic Pileup Boundary Models/images/pdf-p10-fig07.png\|center\|760](/img/user/_Documents/docs/mineru_output/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models/images/pdf-p10-fig07.png)
*原文 Figure 7（[PDF 第 10 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)）。横纵轴是行差修正后的 $x,\rho$，单位为 $R_M$；颜色表示各位置格中成功分类的观测属于磁鞘的比例。黑粗线由外向内分别为模型 BS 和 MPB，右上角数值是各边界鼻部到火星中心的距离。*

### 8.1.1 与 Vignes 平均边界的区别
Vignes 等（2000）把 MGS MAG/ER 的 450 次 BS 穿越和 488 次 MPB 穿越拟合成两条固定圆锥曲线。其极坐标表达式为 $r_f=L/(1+\epsilon\cos\theta_f)$：$r_f$ 是边界点到焦点 $(X_f,0,0)$ 的距离，$\theta_f$ 是从该焦点量出的角度，$L$ 为半通径，$\epsilon$ 为偏心率。Němec 则用 MAVEN 的逐点区域归属约束两条抛物线，再以太阳风、电离辐照和地壳场条件确定 $x_0$。Němec 的 $x_0$ 是从火星中心量到鼻部的距离，不能与 Vignes 的焦点坐标 $X_f$ 混同。 [Vignes 原文](https://doi.org/10.1029/1999GL010703) · [[_Documents/3 MHD Turbulence#^paper-vignes-2000-9ff944\|Vignes 文献笔记]]

### 8.1.2 独立穿越检验
作者从独立的 Mars Express 穿越目录中，选出与 MAVEN 上游资料有重叠、且在模型可靠范围 $x>0$ 内的 460 次 BS 穿越。对每次穿越，在同一方向比较观测的火星中心距与模型给出的边界距离；若预测完全一致，点应落在图 8(a) 的一比一直线上。观测点总体沿该线分布，但存在散布，且较大半径处的差值趋于增大。图 8(b) 在同一批穿越上比较本文与 Hall 等（2019）模型的残差分布；本文分布较窄。该检验针对单次 **BS** 穿越，不是对 MPB 或下文项目谱差的直接检验。
![_Documents/docs/mineru_output/3.8 Němec et al. 2020 - Martian Bow Shock and Magnetic Pileup Boundary Models/images/pdf-p11-fig08.png\|center\|760](/img/user/_Documents/docs/mineru_output/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models/images/pdf-p11-fig08.png)
*原文 Figure 8（[PDF 第 11 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)）。(a) 横轴为实测 BS 径向距离，纵轴为模型距离，黑虚线是一比一线。(b) 横轴为模型减观测的径向距离，纵轴为穿越次数，蓝色为本文，红色为 Hall 等（2019）。距离均以 $R_M$ 为单位。*

> [!warning] 原文图与正文的残差标准差不一致
> Figure 8(b) 标注本文与 Hall 模型的标准差分别为 $0.224R_M$ 和 $0.264R_M$；[PDF 第 12 页正文](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf)却写为 $0.229R_M$ 和 $0.271R_M$。两组均显示本文模型的分布较窄，但原文未解释差异，引用具体数值时应说明来自图还是正文。

## 8.2 在 DL for Win Reborn 中检验高低 EUV 的谱差
**这是项目对论文模型的应用，不是论文作者的结果。** 项目比较同批 MAVEN 512 s 窗在绝对半径与相对鞘深两种坐标下的高低 EUV 磁场谱斜率差。谱斜率描述功率谱随频率变化的快慢，例如 $P(f)\propto f^{p_{\rm spec}}$ 中的 $p_{\rm spec}$；它不同于上文表示边界张开度的 $\alpha$。相对鞘深为
$$
s=\frac{r-r_{\rm MPB}}{r_{\rm BS}-r_{\rm MPB}}.
$$
这里 $r$ 是窗位置到火星中心的距离，$r_{\rm MPB}$、$r_{\rm BS}$ 是**沿同一径向方向**从火星中心量到两条模型边界的距离。因而 $s=0$ 对应 MPB，$s=1$ 对应 BS；例如两边界分别位于 $1.3R_M$ 和 $2.0R_M$，$r=1.65R_M$ 的位置就在中间，$s=0.5$。这样可比较相对于模型磁鞘内外边界处于相似位置的窗口。

这个项目批次取同源日的 FISM-M 5–90 nm 辐照度、窗中心前后 45 min 内最近的 MAVEN 上游动压与流向，并将窗首、中心和末尾的位置按各自 UTC 转到 IAU Mars，以对应经纬度的 400 km Cain 场值计算边界；计算轴沿上游流速反方向。三种经验几何都认定这三个位置位于磁鞘内的窗才进入共同样本，静态参照按原生 MSO 太阳天顶角共同限制在 $21^\circ\leq\mathrm{SZA}<89^\circ$。这检查的是三个时刻相对**模型**边界的位置，并不等于逐时刻实测证实整窗未跨界。项目按 0–91 nm 总辐照度划分高低档，Němec 边界输入则是原文的 5–90 nm。 [项目实现及共同样本选择](/home/siecho/projects%20for%20Linux/DL%20for%20Win%20Reborn/output/spectral_index_seasonal_20261123_v1/full_run_v1/boundary_sensitivity.py)

该批次比较覆盖 427 个 UTC 日。MHD 频带（$0.316$–$1\,f_{\rm cp}$）低／高 EUV 合计 27,078 窗，动理学频带（$1$–$3.16\,f_{\rm cp}$）合计 27,090 窗；$f_{\rm cp}$ 是按局地磁场计算的质子回旋频率。每种坐标下只比较高、低两档都有足够样本的格：每格两档各至少有 2 h 有效曝光和 10 个 UTC 日。每格先计算高、低 EUV 的谱斜率差，再以两档中较少的有效曝光作为该格权重，计算跨格差值的加权均方根（RMS）：
$$
D_{\rm RMS}=\sqrt{\frac{\sum_k w_k(\Delta p_k)^2}{\sum_k w_k}},\qquad
\Delta p_k=p_{{\rm high},k}-p_{{\rm low},k}.
$$
这里 $k$ 表示一个满足共同支持条件的格，$p_{{\rm high},k}$、$p_{{\rm low},k}$ 分别是两档谱斜率，$w_k$ 是两档有效曝光中较小者。RMS 越小，表示在**该分箱及支持筛选下**两档谱斜率的总体差异越小，不表示每一个格的差值都变小。

MHD 的 RMS 从绝对半径下的 0.1569 降到 0.1062，减幅 32.3%；动理学从 0.4023 降到 0.2683，减幅 33.3%。按 UTC 日重抽样 1,000 次，两带相对于绝对半径的 RMS 变化及 95% 区间为 MHD −0.051 [−0.076, −0.021]、动理学 −0.134 [−0.177, −0.096]。同批窗口在不同坐标中会重新分箱，满足共同支持条件的格也可能改变，因此比较反映的是整套配准和分箱的联合效果。 [实测汇总](/home/siecho/projects%20for%20Linux/DL%20for%20Win%20Reborn/output/spectral_index_seasonal_20261123_v1/full_run_v1/dayside_boundary_convergence.csv) · [项目报告的日侧边界坐标检验](/home/siecho/projects%20for%20Linux/DL%20for%20Win%20Reborn/output/spectral_index_seasonal_20261123_v1/full_run_v1/README.md)

[Huang–Ye 的静态对照](https://doi.org/10.1051/0004-6361/202558137)只将固定 BS 替换为另一条很接近的固定曲线，MPB 仍取 Vignes。动态双边界同时改变鞘深的起点和分母，同一绝对半径在不同上游条件下可落到不同的相对深度。这种配准有助于比较相近的磁鞘位置，与实测中更大的谱差收敛一致。正式对照同时改变了辐照度、动压、地壳场和计算轴。代码保存了把 5–90 nm 辐照度固定到配准样本中位数时的坐标，但该坐标未进入正式 RMS 比较。EUV 单独贡献仍待分离。天问的共同支持不足，以上减幅适用于 MAVEN 的配准样本。 [[__AAA_Project_notes/1.Turbulence/6 相干结构的谱影响\|项目谱研究笔记]]

## 8.3 原文与文库
[本地正式 PDF，16 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.8%20N%C4%9Bmec%20et%20al.%202020%20-%20Martian%20Bow%20Shock%20and%20Magnetic%20Pileup%20Boundary%20Models.pdf) · [[_Documents/docs/mineru_output/3.8 Němec et al. 2020 - Martian Bow Shock and Magnetic Pileup Boundary Models/3.8 Němec et al. 2020 - Martian Bow Shock and Magnetic Pileup Boundary Models\|MinerU 正文及原图]] · [Zotero 条目 4MAH9WWM](zotero://select/library/items/4MAH9WWM) · [Wiley 原文](https://doi.org/10.1029/2020JA028509)

已对照正式 PDF 第 4–5、9–12 页核对区域判据、式 (1)–(2)、表 1 及图 7–8；图 8 与正文的数值差异见上方校注。图 2(a) 使用 MinerU 面板；图 7、8 使用从 PDF 补取的完整原图。本机 Zotero 桥接按题名及作者检索未命中该文；上方保留原有条目标识，条目与附件状态尚未核实。本地 PDF 可用。
## 8.4 补充：术语
| 术语 | 含义 |
| --- | --- |
| 8.1 区域标签与经验边界 | [[_Documents/appendix/3 MHD Turbulence#8.1 区域标签与经验边界\|按正确分侧数拟合边界，近界观测才会改变最优参数]] |
| 8.2 行差修正与抛物线径向交点 | [[_Documents/appendix/3 MHD Turbulence#8.2 行差修正与抛物线径向交点\|在给定方向上求火星中心至模型边界的距离]] |
| 8.3 双边界鞘深与谱差收敛 | [[_Documents/appendix/3 MHD Turbulence#8.3 双边界鞘深与谱差收敛\|动态配准同时调整相对坐标的原点与尺度]] |

# 9 Ion-Scale Spectral Break in the Normal Plasma Beta Range in the Solar Wind Turbulence
Wang, X., Tu, C.-Y., He, J.-S., & Wang, L.-H. (2018). *Journal of Geophysical Research: Space Physics*, **123**, 68–75. [DOI](https://doi.org/10.1002/2017JA024813) · [正式 PDF](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf) · [Zotero 条目](zotero://select/library/items/8GSGXHN2)
{ #paper-wang-2018-024813}


## 9.1 研究问题与样本
**本文比较太阳风实测谱拐点与两种离子尺度的关系，试图约束谱变陡的原因。** 质子惯性长度 $d_i$ 与回旋半径 $\rho_i$ 都可能对应离子尺度过渡；当离子 $\beta$ 接近 1 时两者接近，单凭同一频谱很难分辨。作者选取一组 $\beta$ 不完全相同的谱，比较实测拐点 $f_b$ 分别相对于这两个尺度参考频率的变化。

| 项目 | 作者的做法 |
| --- | --- |
| 环境与仪器 | Wind 在 1 AU 太阳风中的观测；MFI 矢量磁场采样率 11 Hz，等离子体参数来自 SWE |
| 样本 | 141 个已有清晰离子尺度谱拐点的时段，主要来自 21 个高速流及其尾部；速度约 250–750 km/s，$0.1<\beta<1.3$ |
| 时段与复用 | 每段约 13.24 h；作者用同一流程确定其中 138 段的拐点，另外 3 段直接采用 Bruno 与 Trenchi（2014）的拐点和等离子体参数；统计共用 141 段 |
| 对象边界 | 这是经清晰拐点筛选的太阳风样本，不是全部太阳风时段，更不是火星磁鞘或尾迹的直接观测 |

## 9.2 怎样从频谱得到 $f_b$？
作者分别对三个磁场分量做 FFT，再取频谱矩阵的迹得到总磁功率谱。在双对数坐标中，选拐点两侧能较好表示为幂律的频段分别作最小二乘拟合，两条拟合直线的交点就是操作性定义的 $f_b$。所选频段上下限根据幂律拟合的卡方最小化确定；高于 1.5 Hz 的频谱受 MFI 噪声影响，本文不纳入分析。[原文 §2，PDF 第 2 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf)

把这一步写成公式：令 $x=\log_{10}(f/\mathrm{Hz})$，两侧拟合分别为 $y=a_L+\alpha_Lx$ 与 $y=a_H+\alpha_Hx$，其中 $y$ 是用同一功率单位表示的对数功率，则交点满足
$$
x_b=\frac{a_H-a_L}{\alpha_L-\alpha_H},\qquad f_b=10^{x_b}\,\mathrm{Hz}.
$$
这里下标 $L$、$H$ 分别指低、高频拟合段。若两侧斜率接近或频段选择不稳定，交点也会不稳定；能否得到有意义的 $f_b$ 应先由谱形判断。作者报告了示例中两侧斜率的拟合误差，但这里未给出 $f_b$ 本身的不确定度或完整的全样本自动选频流程。

![_Documents/docs/mineru_output/3.9 Wang et al. 2018 - Ion-Scale Spectral Break/images/pdf-p04-fig02.png\|center\|500](/img/user/_Documents/docs/mineru_output/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break/images/pdf-p04-fig02.png)
*原文 Figure 2（[PDF 第 4 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf)）：黑线是磁功率谱，横轴为航天器参考系频率（Hz），纵轴为磁场功率谱密度（$\mathrm{nT^2/Hz}$）；橙色直线分别拟合拐点两侧，橙点标出拟合区间端点，橙色竖虚线为交点 $f_b$。红、蓝箭头分别为 $f_{d_i}$ 和 $f_{\rho_i}$；谱作了 33 点中心平滑。*

图中 2011-05-02 的例子取 $V_{\rm SW}=680\,\mathrm{km\,s^{-1}}$、$\beta=0.534$。低频 $0.005$–$0.2\,\mathrm{Hz}$ 和高频 $0.5$–$1.4\,\mathrm{Hz}$ 的拟合斜率分别为 $-1.612\pm0.001$ 和 $-3.704\pm0.002$，交点为 $f_b=0.362\,\mathrm{Hz}$；两个尺度参照分别为 $f_{d_i}=0.644\,\mathrm{Hz}$ 和 $f_{\rho_i}=0.880\,\mathrm{Hz}$。这个例子中，**观测拐点低于两个参考频率**，因此参考线不能直接当作拟合得到的拐点。

## 9.3 两种离子尺度如何进入比较？
本文把离子温度记作 $T_i$，定义热速度 $v_{ti}=\sqrt{2k_BT_i/m_i}$、回旋角频率 $\Omega_i=eB/m_i$、回旋半径 $\rho_i=v_{ti}/\Omega_i$ 和惯性长度 $d_i=c/\omega_{pi}$。离子热压与磁压之比及两个对流参考频率为
$$
\beta=\frac{n_i k_BT_i}{B^2/(2\mu_0)},\qquad
f_{d_i}=\frac{V_{\rm SW}}{2\pi d_i},\qquad
f_{\rho_i}=\frac{V_{\rm SW}}{2\pi\rho_i}.
$$
在这些质子尺度定义下，$d_i=V_A/\Omega_i$，故 $\rho_i/d_i=\sqrt{\beta}$。当 $\beta\simeq1$ 时，两种尺度及其参考频率接近；离开 1 后它们逐渐分开，才有更好的条件比较尺度依赖。这里的频率是用流速换算出的**尺度参照**；从航天器频率理解空间尺度时，还要考虑结构本征频率与采样方向。本文写的是 $T_i$ 和 $\beta$；与使用垂直温度 $T_\perp$ 的分析比较时，需要先对齐温度定义。

## 9.4 结果：相关性、归一化与 $\beta$
### 9.4.1 比较频率和一维换算波数
![_Documents/docs/mineru_output/3.9 Wang et al. 2018 - Ion-Scale Spectral Break/images/pdf-p05-fig04.png\|center\|760](/img/user/_Documents/docs/mineru_output/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break/images/pdf-p05-fig04.png)
*原文 Figure 4（[PDF 第 5 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf)）：每个点对应一个样本。上排纵轴为 $f_b$，横轴依次为 $f_{d_i}$、$f_{\rho_i}$，单位均为 Hz；下排将各频率乘 $2\pi/V_{\rm SW}$，单位为 $\mathrm{km^{-1}}$。图中 cc 为 Spearman 相关系数；黑实线为原图所画直线，图注未说明拟合方式。*

在频率比较中，作者得到 $f_b$ 与 $f_{d_i}$ 的相关系数为 0.812，与 $f_{\rho_i}$ 的相关系数为 0.053；除以流速并乘 $2\pi$ 后，相应相关系数为 0.853 和 0.633。第二种比较相当于把拐点换算为 $2\pi f_b/V_{\rm SW}$，并与 $1/d_i$、$1/\rho_i$ 比较，**不是直接测出了完整三维波矢**。作者指出，单凭这些相关性仍难确定哪种物理机制造成谱拐点。

### 9.4.2 归一化后与 $\beta$ 的关系
![_Documents/docs/mineru_output/3.9 Wang et al. 2018 - Ion-Scale Spectral Break/images/pdf-p06-fig05.png\|center\|500](/img/user/_Documents/docs/mineru_output/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break/images/pdf-p06-fig05.png)
*原文 Figure 5（[PDF 第 6 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf)）：横轴为离子 $\beta$；红点、蓝点分别为各样本的 $f_b/f_{d_i}$、$f_b/f_{\rho_i}$。同色阶梯线是六个 $\beta$ 分箱内的平均值，误差棒为各箱标准差，虚线为线性拟合。*

作者报告，141 个样本的 $f_b/f_{d_i}$ 总体平均值与标准差为 $0.48\pm0.06$；它与 $\beta$ 的 Spearman 相关系数为 $-0.058$，在这组样本中没有明显的单调变化。$f_b/f_{\rho_i}$ 则随 $\beta$ 升高而增大，相关系数为 0.885。作者在 $0.1<\beta<0.8$ 的样本中，据此认为与 $d_i$ 有关的过程值得优先考虑。$0.8<\beta<1.1$ 时两种尺度接近，难以据此区分；$1.1<\beta<1.3$ 中只有 4 个样本，高 $\beta$ 端的趋势需要更多数据。

**两个比值不是互相独立的两项机制检验。** 由上面的定义，$f_{\rho_i}=f_{d_i}/\sqrt{\beta}$，因此
$$
\frac{f_b}{f_{\rho_i}}=\sqrt{\beta}\,\frac{f_b}{f_{d_i}}.
$$
例如 $\beta=0.25$ 时，前一个比值恰是后一个的一半；若 $f_b/f_{d_i}$ 在样本中变化不大，$f_b/f_{\rho_i}$ 就会随 $\beta$ 增加。实测结果表明用 $f_{d_i}$ 归一化后的比值在这组样本中较稳定；仅凭两条比值曲线的分离和增长，不能证明某一个过程就是唯一原因。

## 9.5 作者的物理解释及适用边界
作者讨论了与 $d_i$ 有关的电流片、Hall MHD 效应，也列出离子回旋阻尼等可能解释。谱拐点说明功率律形态发生变化，并可为不同机制提供尺度约束，但本文没有直接量出各机制的耗散或加热贡献，不能仅从拐点位置唯一选定机制。

作者还考虑特定的平行传播回旋共振条件 $k_{\parallel}=\Omega_i/(V_A+v_{ti})$。若进一步把冻结对流换算得到的采样方向拐点波数 $2\pi f_b/V_{\rm SW}$ 近似视为这个 $k_{\parallel}$，就得到作者给出的比值关系：
$$
\frac{f_b}{f_{d_i}}\sim\frac{1}{1+\sqrt{\beta}},\qquad
\frac{f_b}{f_{\rho_i}}\sim\frac{1}{1+\sqrt{1/\beta}}.
$$
因为 $d_i=V_A/\Omega_i$、$\rho_i=v_{ti}/\Omega_i$，该条件对应 $1/k_{\parallel}=d_i+\rho_i$。这是**平行共振模型中的长度**；它与下面概念笔记中为演示采样投影而取的 $d_i+\rho_i$ 在形式上相关，但不能由此证明两者的波矢方向和物理机制相同。作者在讨论另一种 sweeping 模型时指出，其平行传播假设在多数观测中并不满足；使用平行共振条件也需要检查本征频率和波矢方向。[原文 §4，PDF 第 6 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf) · [平行共振条件与比值关系，PDF 第 7 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf)

> [!note] 原文对两式变化幅度的表述
> 原文接着说，按上述两式计算，$f_b/f_{d_i}$ 的变化幅度较小；但两式右侧相加恒为 1，因此在**相同的 $\beta$ 区间**上，两者的绝对变化量大小相同、方向相反。若比较的是相对变化，结果可以不同，但原文没有说明采用哪种幅度定义，不能将该表述直接作为绝对变化的结论。

## 9.6 原文与相关笔记
[正式 PDF，8 页](/img/user/_Documents/docs/3%20MHD%20Turbulence/3.9%20Wang%20et%20al.%202018%20-%20Ion-Scale%20Spectral%20Break.pdf) · [[_Documents/docs/mineru_output/3.9 Wang et al. 2018 - Ion-Scale Spectral Break/3.9 Wang et al. 2018 - Ion-Scale Spectral Break\|MinerU 正文及原图]] · [Zotero 条目 8GSGXHN2](zotero://select/library/items/8GSGXHN2) · [出版社原文](https://doi.org/10.1002/2017JA024813)

有关固定 $f_{cp}$ 归一化窗口、尺度参考频率与实测拐点怎样对应，见 [[__AAA_Space Physics/Appendix/Why is the range 1~10f_cp not necessarily the kinetic regime\|为什么 1–10 $f_{cp}$ 不一定是动理学区]]。本文的 1 AU 太阳风统计结果可作方法和尺度对照，不能直接替代火星各区域的同期频谱与粒子参数。

方法、主要结果、原图和公式已对照 PDF 第 2、4–7 页核对。Figure 2、4、5 为从 PDF 对应页面补取的完整图；MinerU 正文及图片与正式 PDF 的来源记录按 SHA-256 对应。
