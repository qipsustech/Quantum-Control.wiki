Welcome to the Quantum-Control wiki!



Quantum Optimal Control Algorithms Lib
(QOCAL) 

Developer：Xiuhao DENG Group

Date：7/19/2019


Project Background


Physical Model
Mathematical Description
Most of the quantum control problems boil down to a single general form, namely steering a dynamic system following an internal drift under additional external controls, such as to maximise a given figure of merit. Because the underlying equation of motion is taken to be linear both in the drift as well as in the control terms, dynamic systems of this form are known as bilinear control systems(Σ).
X ̇(t)=-(A+∑_(j=1)^m▒〖μ_j (t) 〗 B_j)X(t)  
Defining the A_u (t)≔A+∑_(j=1)^m▒〖μ_j (t) B_j 〗 as generators, the formal solution reads
X(t)=Texp{-∫_0^t▒〖dτA_u (τ)X(0)〗}
In this algorithm lib, the patter of a bilinear control system will turn out to serve as a convenient unifying frame for application in both closed and open quantum systems, which thus can be looked upon as a variation of a theme.
Closed Quantum System
 Closed quantum systems are defined by the system Hamiltonian H_d as the only drift term, while the ‘switchable’ control Hamiltonians H_j express external manipulations in terms of the quantum system itself, where each control Hamiltonian can be steered in time by its (here piece-wise constant) control amplitudes μ_j (t)Thus one obtains a bilinear control system in terms of the controlled Schrödinger equations
|ψ ̇(t)⟩=-i(H_d+∑_(j=1)^m▒〖μ_j (t) H_j 〗)|ψ ̇(t)
|U ̇(t)⟩=-i(H_d+∑_(j=1)^m▒〖μ_j (t) H_j 〗)| |U(t)⟩ 
For brevity we henceforth concatenate all Hamiltonian components and write
H_u (t)≔H_d+∑_(j=1)^m▒〖μ_j (t) H_j 〗
GRAPE计算方案：
Fidelity：
F=1/n(n+1)  {tr(MM^† )+|tr(M)|^2 }

其中：
M=U_0^† U_real
Propagator:
X_k≔e^(-iH_u (t_k )Δt)
Propagation:
U_real=X_(T:0)=X_M X_(M-1)∙∙∙X_k X_(k-1)∙∙∙X_0
Approximate Gradient: 
The derivation of the propagator with respect to control amplitude μ_j (t_k) reads:
(∂X_k)/(∂μ_j (t_k))≈-iΔtH_c e^(-iΔtH_u (t_k))
Then we got the derivation of fidelity with respect to control amplitude μ_j (t_k) reads:
∂F/(∂μ_j (t_k ) )=1/n(n+1) {tr(U_0^†∙X_M X_(M+1)∙∙∙(∂X_k)/(∂μ_j (t_k ) ) X_(k-1)∙∙∙X_0∙M^† )+tr(M∙X_0^†∙∙∙X_(k-1)^†  (〖∂X〗_k^†)/(∂μ_j (t_k ) )∙∙∙X_M^† X_(M+1)^† )+2Re{tr(tr(U_0^† U_real )^*∙U_0^†∙X_M X_(M-1)∙∙∙〖∂X〗_k/(∂μ_j (t_k ) ) X¬_(k-1)  ∙∙∙X_0)}}     
在超导体系下，考虑一个腔和两个qubit，并且分别考虑三能级，脉冲施加在第一个qubit上，可写出哈密顿量如下，
H=I⨂w_q1 a_1^† a_1⨂I+I⨂〖I⨂w〗_q2 a_2^† a_2+I⨂μ_q1/2 a_1^† a_1^† a_1 a_1⨂I+I⨂I⨂μ_q2/2 a_2^† a_2^† a_2 a_2+g_1 (b_ ^†+b_  )⨂(a_1^†+a_1 )⨂I+g_2 (b_ ^†+b_ )⨂I⨂(a_2^†+a_2)+Ω(t)(a_1^† e^i(w_d t+ϕ_0 ) +a_1 e^(-i(w_d t+ϕ_0 ) )) ⨂I⨂I
考虑在本征基下计算，
H=H_sys+Ω(t) H_drive
H^rot=R^† HR+i(R^† ) ̇R
=(w_q1-w_d ) a_1^† a_1+ω_q2 a_2^† a_2+μ_q1/2 a_1^† a_1^† a_1 a_1+μ_q2/2 a_2^† a_2^† a_2 a_2+

H_sys=T*H_(sys_eig)*T^(-1)
H_(drive_eig)=T^(-1)*H_drive*T
H_eig^rot=H_(sys_rot)+Ω(t) H_(drive_rot)
考虑在旋转坐标系下，
H_eig^rot=R^† H_eig R+i(R^† ) ̇R,
R=e^(〖iw〗_d ta_1^† a_1 ),R^†=e^(〖-iw〗_d t〖〖(a〗_1 a〗_1^†+)



算法库集成GRAPE、KROTOVO、DE算法。
考虑的系统为closed quantum system 和open quantum system。在Version1中仅考虑closed quantum system。




GRAPE算法方案:
考虑将脉冲进行离散化，



哈密顿量计算：对角化，找出实际物理体系下的计算子空间。










H=∑▒〖w_i a^† a〗⨂I⨂I+μ_i/2 a^† a^† aa⨂I⨂I+g_1 (b_ ^†+b_  )⨂(a_1^†+a_1 )⨂I+g_2 (b_ ^†+b_ )⨂I⨂(a_2^†+a_2)+Ω(t)(a^† e^i(w_d t+ϕ_0 ) +ae^(-i(w_d t+ϕ_0 ) ))

旋转坐标变换：
H^rot=R^† HR+i (∂R^†)/∂t R
Where:
R=e^(iw_d ta_1^† a_1 ),R^†=e^(〖-iw〗_d t〖a_1 a〗_1^† )
After rotation, the Hamiltonian becomes:
H^rot=

pulse离散化:
Ω(t_k )=[x_1,x_2,…,x_k,…,x_M]
K时刻的演化算符：
X_k≔e^(-iΔtH(t_k))
总的演化算符：
U_real=X_M X_(M-1)  …X_k X_(k-1)…X_1 X_0
Fidelity error:
F_err=1-1/n(n+1) (tr{U_0 U_real U_real^† U_0^dag}+|tr{U_0 U_real }|^2)
Fidelity error gradient:
(∂F_err)/(∂x_k )=1-1/n(n+1) (tr{U_0 〖（X〗_M X_(M-1)  …X_k X_(k-1)…X_1 X_0）U_real^† U_0 }+|tr{U_0 U_real }|^2)
	如何把控制哈密顿量旋转成不含时项。
	这里的a是几维的。需要做张量积运算张成高维空间吗？需要
	.mat数据分析。
	当前我们确定做几个qubit门
	考虑Markovian Noise 和Non-Markovian-noise
	使用ODE45
	OmegaR 波形 wc 腔 wp 驱动 wt1 

代码计算方案
	首先计算系统哈密顿量H_sys=∑▒〖w_i a_i^† a_i 〗+∑μ_i/2 a_i^† a_i^† a_i a_i+g_1 (b_ ^†+b_  )⨂(a_1^†+a_1 )⨂I+g_2 (b_ ^†+b_ )⨂I⨂(a_2^†+a_2)，对H_sys做对角化，求出H_diag，求出计算子空间。
	旋转坐标系。对H_diag、H_c作用旋转算符，计算出H_diag^rot、H_c^rot（数组，每个时刻的Hc都有），再计算H_(t_k)^rot=H_diag^rot 〖+ Ω(t_k )H〗_c^rot  
	计算演化算符。

U_real=X_(T:1)=X_M X_(M-1)∙∙∙X_k X_(k-1)∙∙∙X_0
	对U_real提取计算子空间。计算Fidelity error.
 
Reference
Appendix

