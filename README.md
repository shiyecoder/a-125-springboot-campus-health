# 基于SpringBoot+Vue的希望小学校园运动健康系统设计

**项目编号** `A-125`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-125，基于SpringBoot+Vue的希望小学校园运动健康系统设计」。具体材料以回复为准。

## 项目简介

本系统面向希望小学，为学生、体育教师、班主任与校级管理员四类角色提供体质数据管理、健康档案报告、运动激励与教师管理后台等核心功能，采用前后端分离架构（Vue3 + Spring Boot + MySQL）。

为管理员提供Fitness、任务、用户、仪表盘、学生、报表等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统最高权限，负责用户管理、权限分配、系统配置、数据备份等。
- **体育教师**　体测数据录入/查询/修改、健康报告生成、运动任务配置、学生追踪。
- **班主任**　班级体质数据汇总查看、班级健康报告生成/导出、家校沟通。
- **学生**　查看个人体质数据、健康档案、参与运动任务、积分徽章、排行榜。

#### 核心功能

**个人信息管理**

修改个人信息（姓名、联系方式等）。上传/修改头像（头像实时同步显示在右上角）。

菜单根据角色权限动态获取。

**学生信息管理**

- **学生列表（分页、搜索**　按姓名/学号/班级/年级）。
- 编辑学生信息（姓名、性别、出生日期、班级、年级等）。

**体测数据录入**

- **单条录入**　选择学生后依次填写各项指标（身高、体重、肺活量、50米跑、坐位体前屈、1分钟跳绳）。
- 数据合理性校验（超出正常范围提示）。
- 自动评级计算（优秀、良好、及格、不及格）。

多维度查询（班级、年级、时间段、项目评级）。

**个人健康档案**

每名学生自动维护纵向健康档案。以学期为单位记录各项指标实测值与评级。数据表格呈现关键指标学期间变化。

**班级健康报告**

各项指标均值、最高值、最低值、达标率。与年级均值/历史同期数据横向对比。

**积分体系**

体测达标积分（及格+10、良好+20、优秀+35）。日常运动任务积分（+5分/次，每日最多3次）。周挑战任务积分（+30分/次，每周1次）。

日常任务、周任务、学期挑战三层级。

保护隐私（可选仅展示进步榜）。

备注栏（教师个性化观察记录）。

按学期/班级/年级生成统计报表。

新增班级（年级、班级名称、班主任）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户ID / 用户名 / 密码 / 真实姓名 / 头像 / 手机号 / 邮箱 / 1-正常 0-禁用。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/01.jpg)
[![演示视频 00:45](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/07.jpg)
[![演示视频 01:05](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-125/08.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-125」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
