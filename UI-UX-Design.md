# 用户端 (User App / Mobile Web)

**目标用户：** 学生、教职工、游客
**设计原则：** 响应式 (Responsive [ID: 24])、无障碍设计 (Accessibility [ID: 25])

## 1. 启动与登录页 (Landing & Auth Page)

**核心功能:**
*   **用户登录/注册 (User Login/Register):** 输入邮箱/密码登录 [ID: 1]。
*   **无障碍切换 (Accessibility Toggle):** 顶部设置按钮，一键切换“高对比度模式”或“大字体模式” [ID: 25]。

**✨ 高分加分项 (Distinction Features):**
*   **生物识别登录 (Biometric Login):** 模拟指纹或 FaceID 登录（前端 mock 即可）。
*   **单点登录集成 (SSO Integration):** “使用校园 ID 登录”，模拟 OAuth 流程。

## 2. 主页与地图找车 (Home & Map Dashboard)

**核心功能:**
*   **可视化地图 (Visual Map):** 全屏地图展示 5 个滑板车停放点 [ID: 18]。
*   **滑板车列表 (Scooter List):** 点击底部抽屉，以列表模式显示车辆状态（可用/位置）[ID: 17]。
*   **筛选 (Filter):** 筛选只显示“可用”的车辆。

**✨ 高分加分项 (Distinction Features):**
*   **实时电量 (Real-time Battery Level):** 地图上的图标带有电量环（如：绿色圈代表 >80% 电量）。
*   **地理围栏显示 (Geo-fencing Display):** 地图上用红色半透明遮罩显示“禁行区域”。
*   **智能推荐 (Smart Recommendation):** 顶部提示“最近滑板车：步行2分钟”。

## 3. 车辆详情与预订页 (Booking & Options)

**核心功能:**
*   **车辆详情 (Scooter Details):** 显示 ID、型号、当前电量。
*   **选择租赁时长 (Select Hire Period):** 提供下拉菜单或卡片选择：1小时, 4小时, 1天, 1周 [ID: 4, 5]。
*   **费用计算器 (Cost Calculator):** 根据选择的时长动态显示价格 [ID: 4]。
*   **支付方式 (Payment Method):**
    *   使用已保存的银行卡 [ID: 2]。
    *   输入新卡号进行模拟支付 [ID: 6]。
*   **折扣逻辑 (Discount Logic):** 自动检测用户身份（学生/老人）或历史频次，显示“10% 折扣已应用” [ID: 22]。

**✨ 高分加分项 (Distinction Features):**
*   **碳排放节省预览 (CO2 Saved Preview):** “此行程预计节省 0.5kg 碳排放”。
*   **动态定价 (Dynamic Pricing):** “高峰时段定价” 展示（高峰期价格略高，展示系统复杂性）。

## 4. 行程中与控制页 (Active Ride Dashboard)

**核心功能:**
*   **状态更新 (Status Update):** 此时后端将车辆状态从“可用”改为“不可用” [ID: 10]。
*   **计时器 (Timer):** 倒计时显示剩余租用时间。
*   **延长预订 (Extend Booking):** “加时”按钮，延长租用时间并补款 [ID: 11]。
*   **上报故障 (Report Issue):** 遇到故障点击报错，填写描述并提交 [ID: 13]。

**✨ 高分加分项 (Distinction Features):**
*   **虚拟钥匙 (Virtual Key):** 一个大的“上锁/解锁”按钮（模拟蓝牙开锁）。
*   **紧急按钮 (Emergency Button):** 一键呼叫校园安保或客服。

## 5. 个人中心 (User Profile)

**核心功能:**
*   **预订历史 (Booking History):** 查看过往订单，支持查看电子收据 [ID: 8]。
*   **取消预订 (Cancel Booking):** 对于未开始的预约进行取消 [ID: 12]。
*   **钱包/银行卡 (Wallet/Cards):** 管理绑定的银行卡信息 [ID: 2]，需确保存储安全（如显示 **** 1234）[ID: 3]。

**✨ 高分加分项 (Distinction Features):**
*   **游戏化成就 (Gamification (Achievements)):** 勋章系统，如“环保卫士”。
*   **使用统计 (Usage Stats):** 图表展示“我的每周骑行时长”，配合 [ID: 22] 证明自己是常客。

# 管理员与员工端 (Admin Dashboard / Web)

**目标用户：** 运营经理、维修工
**设计原则：** 数据可视化、高效率

## 1. 数据概览大屏 (Analytics Dashboard)

**核心功能:**
*   **财务统计 (Financial Stats):** 表格展示周收入 [ID: 19] 和日收入 [ID: 20]。
*   **图表绘制 (Graphical Plot):** 使用 ECharts 或 Chart.js 绘制收入折线图/柱状图 [ID: 21]。
*   **热门选择 (Popular Choice):** 统计哪个租赁时段（1小时 vs 1天）最受欢迎 [ID: 19, 20]。

**✨ 高分加分项 (Distinction Features):**
*   **热力图 (Heatmap):** 地图热力图，展示借车和还车的高频区域。
*   **导出数据 (Export Data):** “导出为 CSV/PDF”按钮。

## 2. 车辆与费率管理 (Fleet Management)

**核心功能:**
*   **滑板车配置 (Scooter Configuration):** 添加/编辑车辆信息，设置基础费率 [ID: 16]。
*   **状态覆盖 (Status Override):** 强制更改车辆状态（如远程锁车）[ID: 10]。

**✨ 高分加分项 (Distinction Features):**
*   **低电量警报 (Battery Alert):** 自动筛选出电量 < 20% 的车，生成“需充电列表”。
*   **维护日志 (Maintenance Logs):** 记录每辆车的维修历史。

## 3. 故障处理中心 (Issue Tracker)

**核心功能:**
*   **反馈列表 (Feedback List):** 列表显示用户提交的故障 [ID: 13]。
*   **优先级排序 (Priority Sorting):** 自动/手动标记优先级 [ID: 14]。
*   **高优先级视图 (High Priority View):** 快速筛选所有“高优先级”的紧急故障 [ID: 15]。

**✨ 高分加分项 (Distinction Features):**
*   **工作流状态 (Workflow Status):** 故障状态流转：已报告 -> 处理中 -> 已修复。
*   **自动分配 (Auto-Assign):** 根据故障类型自动分配给维修人员。

## 4. 员工柜台模式 (Staff POS Mode)

**核心功能:**
*   **现场租车 (Walk-in Booking):** 管理员代替未注册用户下单 [ID: 9]。
*   **发送确认 (Send Confirmation):** 输入用户邮箱，手动发送预订确认信 [ID: 7]。