# 基于SpringBoot+Vue的智能健康饮食管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向日常膳食规划与个人营养健康管理场景的智能健康饮食平台，针对居民营养摄入搭配缺乏科学依据、食材热量检索不便以及个性化每日食谱制定耗时等痛点，将个人健康档案管理、食材分类与营养库维护、结构化食谱编排、大模型智能三餐推荐以及每日饮食计划清单整合于统一前后端分离工程中，构建“档案评估—食材匹配—AI推荐—饮食执行”的健康管理闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 Spring Security 与 JWT 实现用户端与管理端双界面权限隔离；内置通义千问大模型接口对接与推荐规则配置，支持依据身高体重及运动量生成推荐方案、推荐历史回溯及 ECharts 数据可视化看板，适合作为毕业设计、课程设计与智慧健康信息化实践参考。

## 主要功能模块

- **双端鉴权与账号权限管理**：基于 Spring Security + JWT 实现普通用户注册登录与管理员后台鉴权，按角色自动跳转对应工作台并支持资料维护
- **个人健康档案维护与评估**：用户可记录身高、体重、性别及日常运动量等身体指标构建个人健康档案，管理端可统筹查看用户健康档案概况
- **食材分类与营养库维护**：支持管理员管理食材分类目录与各类食材的热量、蛋白质等营养成分信息，为用户提供透明准确的膳食营养查询依据
- **结构化食谱库编排管理**：管理员可在后台创建并维护食谱名称、适用人群与关联食材明细条目，构建标准化食谱库支撑前台浏览与系统推荐
- **AI 智能推荐与规则配置**：对接通义千问大模型并支持管理员配置推荐规则，结合用户健康档案与饮食偏好智能生成一日三餐个性化推荐方案
- **每日推荐历史与记录追溯**：系统自动留存每次智能生成的推荐结果与推荐依据，用户可在推荐历史页随时回溯对比不同时期的膳食建议方案
- **个人每日饮食计划清单**：支持用户将心仪食谱或推荐菜品加入我的饮食计划并细化至每餐条目，实现每日三餐饮食执行清单的便捷管理
- **系统公告发布与后台看板**：管理员可在后台发布健康饮食科普与系统通知公告，并通过 ECharts 仪表盘直观掌握食材、食谱及每日推荐统计态势

## 技术架构

- **后端**：Spring Boot 2.6.13 + Spring Security + MyBatis-Plus + JWT + Knife4j + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + ECharts + Axios + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/06-%E7%94%A8%E6%88%B7%E7%AB%AF-%E7%B3%BB%E7%BB%9F%E9%A6%96%E9%A1%B5.png" alt="06-用户端-系统首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/07-%E7%94%A8%E6%88%B7%E7%AB%AF-%E5%81%A5%E5%BA%B7%E6%A1%A3%E6%A1%88.png" alt="07-用户端-健康档案" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/08-%E7%94%A8%E6%88%B7%E7%AB%AF-%E6%99%BA%E8%83%BD%E6%8E%A8%E8%8D%90.png" alt="08-用户端-智能推荐" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/02-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E4%B8%BB%E9%A1%B5.png" alt="02-管理后台-主页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/03-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E9%A3%9F%E6%9D%90%E4%BF%A1%E6%81%AF.png" alt="03-管理后台-食材信息" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/04-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E9%A3%9F%E8%B0%B1%E7%AE%A1%E7%90%86.png" alt="04-管理后台-食谱管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/05-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E7%B3%BB%E7%BB%9F%E5%85%AC%E5%91%8A.png" alt="05-管理后台-系统公告" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/comingwindy-healthy-diet/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
