# 基于JavaWeb+Vue的宠物领养管理系统的设计与实现

**项目编号** `A-034`  
**技术栈** Vue / Java

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-034，基于JavaWeb+Vue的宠物领养管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

**信息传播渠道有限**　救助站通常通过社交媒体发布领养信息，受众范围窄，信息容易被海量内容淹没。

**数据统计缺失**　缺乏系统化的数据记录和统计分析，救助站难以掌握领养成功率、动物健康趋势等关键指标。

在此背景下，开发一套集宠物管理、领养申请、救助站协作、志愿者服务、领养后回访与数据统计于一体的宠物领养管理系统，具有重要的现实意义和社会价值。

#### 适用角色

- 打开弹窗时调用 GET /role/menus/:roleId 获取该角色已分配的菜单ID，通过 treeRef.setCheckedKeys() 回显。
- **管理员**　用户管理、救助站管理、菜单管理（隐藏入口）、角色管理、角色分配菜单、宠物分类管理、公告管理、所有业务模块的总览审核、数据统计。
- **救助站**　宠物管理、领养申请审核、家访安排、回访计划制定与指派、志愿任务发布、公告查看。

#### 核心功能

**系统特点**

- **四角色全覆盖**　支持管理员、救助站、领养人、志愿者四种角色，一个系统满足多方需求。
- **完整业务闭环**　覆盖从宠物发布到领养后回访的完整流程，确保领养质量。
- **动态权限管理**　基于RBAC模型的菜单权限控制，管理员可在运行时动态调整角色权限。
- **数据可视化**　首页提供7种ECharts图表，直观展示系统运营数据。

**数据统计模块（首页看板）**

- **宠物数量饼图（按状态**　待领养、审核中、已领养、已归档）。
- 月度领养成功率折线图（近月领养成功趋势）。
- 志愿者服务时长Top排行（柱状图，前8名）。
- 用户角色分布饼图（管理员、救助站、领养人、志愿者占比）。

**服务记录（volunteer/service.vue）**

- **管理员/救助站**　全部服务记录（/volunteer/service/page），可新增、编辑、删除（canManage=true）。
- **服务记录表单**　关联任务（下拉选择）、志愿者（下拉选择，仅管理员可见）、服务时长（数字）、评分（el-rate五星评分组件）、评价文字。

通过PetMapper.list查询，LEFT JOIN pet_category和station获取分类名称和救助站名称。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

宠物档案 CRUD（名称、分类、品种、性别、年龄、体重、健康状况、疫苗记录、绝育情况、性格描述、封面图片、相册、来源救助站、状态：待领养/审核中/已领养/已归档）。

#### 系统设计

- **后端**　Spring 5 + Spring MVC + MyBatis + MySQL + Maven，使用 JWT 鉴权与拦截器，通过 Tomcat 嵌入式（Spring Boot 仅作为启动包装可选。按 SSM 要求使用纯 SSM + 嵌入 Tomcat 或外置）。本项目采用 Spring Boot + MyBatis（即 SSM 整合方案），便于一键启动。

- **每张表含**　id、业务字段、create_time、update_time，并有 ≥10 条真实分散时间的测试数据。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-034/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
