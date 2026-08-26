# Intelligent-Design-Platform-for-Energy--Pile-DUT
大连理工大学暖通地源热泵能量桩智慧平台展示

## 主要目标

开发一个基于人工智能的能量桩热-力耦合设计分析平台
- **研究能量桩热–力耦合机理** 建立能量桩热 – 力耦合理论模型，验证误差 ≤10%
- **构建换热效率与结构安全并行评估模型**能同时输出温度场、应力场分布，满足建筑安全要求
- **实现复杂地质条件下群桩高效计算**对不同地质条件和不同工况条件下能量桩系统进行计算，并输出关键性指标
- **开发基于AI的只能设计平台**融合人工智能算法，实现优化设计的提升

#  核心技术
总体技术路线：
<p align="center">
 <img width="600"  alt="技术路线" src="https://github.com/user-attachments/assets/60b6e5ff-d10c-45db-8eb4-51226fab6a84" />
</p>

## **能量桩换热解析模型**
1. 基于半无限大介质传热理论，推导得到地温多谐波解析模型，本项目采用基于本地已有研究得到的地温二谐波模型。
2. 能量桩传热解析模型，进行热源简化，采用新型实心圆柱热源模型，格林函数，虚拟热源以及叠加原理进行简化，分别进行了螺旋形，U性和W型能量桩传热模型建立。
## **能量桩地源热泵系统的仿真模拟**

1. 能量桩换热动态模型，建立能量桩模型，地温模型与进出口水温间的传热动态方程。
2. 桩体受力形变计算，因研究能量桩热力耦合，采用荷载传递计算桩顶位移和应力应变。
3. 地源热泵系统模拟流程，扩展整体研究对象到建筑地源热泵系统，对符合实际使用对象开展计算模拟。
本研究引入XGBoost方法，对热泵机组的运行性能进行建模与预测。通过收集系统在不同运行工况下的输入输出数据，训练机器学习模型以拟合热泵的关键性能指标COP。

## 能量桩设计参数优化
作为地基构件，能量桩首先必须确保结构安全性和稳定性；同时，作为能源部件，其热性能和经济性亦对系统运行效果产生重要影响。

1. 优化目标函数设计：系统生命周期内的平准化能源成本LCOE最小化，𝒙 = [𝑟𝑝, 𝑁𝑝, 𝑣, 𝐿𝑝]

1. 物理约束条件设计：桩顶位移约束+换热流体流态约束+进出口水温约束

1. 基于人工智能方法的优化流程设计：对本多变量联合优化问题，提出基于GBR和GA的优化搜索器。整体框架如图：
<p align="center">
   <img width="300" alt="Frame" src="https://github.com/user-attachments/assets/fe362408-0bf6-4805-902f-52ea14cdc043" />
</p>


#  平台开发
计算程序主要使用python语言进行开发，按照模拟流程模块化编写，
## 核心物理计算模块
通过能量桩动态仿真主程序循环设计，实现了对动态热响应的逐步演化模拟，能够适应任意给定时间序列热负荷输入。
<p align="center">
<img height="400" alt="image" src="https://github.com/user-attachments/assets/a11faf98-8160-48c0-b54a-c7edfa371e63" />
</p>

## 加速计算算法
快速评估+智能优化
1. **核函数模块加速实现**：向量化结构重构+Numba JIT 编译优化+多任务并行调度（Joblib）
2. **主程序循环优化**：核函数预计算+np.dot()卷积向量化
## streamlit 客户端搭建
实时计算+可视化展示
基于 Streamlit 框架的能量桩智能设计平台采用分层架构设计包含用户界面层、计算引擎层和数据管理层。
<p align="center">
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/a8f1dcac-9558-4834-bf3f-b6073efd2810" />
</p>

#  效果展示
1. **用户导航**：三项功能选择
<p align="center">
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/65535159-c930-428a-bdfb-bea3c29465da" />
</p>

2. **参数输入组件**：侧边栏和主界面相结合直观隔离，并集成预设数据。
<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/052eb810-80c1-4dd7-a086-9f56a7fa2962" />
</p>

3. **结果可视化**：支持时间轴缩放与关键点标记。
<p align="center">
  <img width="500"  alt="image" src="https://github.com/user-attachments/assets/05a5b92f-77fb-4d02-85e4-75ae39734268" />
</p>

------------
 # License
[1] Tong C., Li X.l., Duanmu L., et al. Prediction of the temperature profiles for shallow ground in cold region and cold winter hot summer region of China[J]. Energy and Buildings, 2021:110946.

[2] Li X.l., Tong C., Duanmu L., et al. Study of a U-tube heat exchanger using a shape-stabilized phase change backfill material[J]. Science and Technology for the Built Environment, 2017, 23(3):430-440. 

[3] Tong C., Li X.l., Ge X.J., et al. A fast numerical approach for the horizontal ground heat exchanger[J]. Numerical Heat Transfer, Part A: Applications,2022, 82(1-2):8-30. 

[4] Tong C, Li X, Ju H, et al. A hybrid numerical model for horizontal ground heat exchanger[J]. Renewable Energy, 2024, 230: 120825.

[6] Ju H, Li X, Chang C, et al. Heating performance of PCM radiant floor coupled with horizontal ground source heat pump for single-family house in cold zones[J]. Renewable Energy, 2024, 235: 121306.

[7] Ju H, Li X. Multi-objective optimization of phase change material radiant floor coupled ground source heat pump under future climate scenarios[J]. Energy, 2025: 137338.

