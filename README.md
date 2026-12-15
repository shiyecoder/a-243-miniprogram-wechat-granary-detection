# 基于SpringBoot+微信小程序的粮仓综合检测系统设计

**项目编号** `A-243`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-243，基于SpringBoot+微信小程序的粮仓综合检测系统设计」。具体材料以回复为准。

## 项目简介

本系统是一套粮仓综合检测系统，包含后台管理系统（Web端）、微信小程序端，以及数据模拟脚本。系统用于实现粮仓环境的多参数实时监测、预警管理、设备控制和数据可视化分析。

**功能范围覆盖**　传感器数据采集、OneNET 平台对接、实时粮情大屏、阈值告警推送、历史曲线查询、仓库与设备管理。

后端由 DeviceControlLogController、DeviceController 承载，对应前端页面 1 个。

#### 适用角色

- **超级管理员**　拥有所有权限，可管理菜单、角色、用户等。
- **管理员**　可管理粮仓、设备、预警阈值等。
- **操作员**　可查看数据、接收预警、执行设备控制。
- 支持通过Tree组件为角色分配菜单权限。
- 以Tree组件展示所有菜单。
- 勾选/取消勾选即可分配/取消权限。
- 提交后后端先清空旧权限，再写入新权限。
- 后端先删除该角色原有的菜单关联，再批量插入新的关联记录。

#### 核心功能

用户注册（用户名、密码、确认密码、手机号）。

**首页数据看板（Dashboard）**

- **图表1**　各粮仓温度实时对比（柱状图）。
- **图表2**　各粮仓湿度实时对比（柱状图）。
- **图表3**　近7天预警趋势（折线图）。
- **图表4**　设备在线率统计（饼图）。
- **图表5**　各粮仓粮食水分含量对比（柱状图）。
- **图表7**　近7天各粮仓温度变化趋势（折线图）。

新增粮仓（名称、编号、位置、容量、存储粮食类型、图片上传、状态、备注）。

新增设备（设备名称、设备编号、设备类型[温度传感器/湿度传感器/水分传感器/气体传感器/害虫检测器/通风设备/除湿设备]、所属粮仓、安装位置、状态、图片上传）。

- **数据包含**　温度、湿度、水分含量、CO2浓度、O2浓度。

预警阈值设置（温度上限、湿度上限、水分上限、CO2上限、O2下限）。

- **记录包含**　设备名称、操作类型、操作人、操作时间、操作结果。

**个人信息**

修改个人信息（昵称、手机号、邮箱）。上传头像（上传后右上角同步显示）。

粮仓概览（总数、在线设备数、预警数）。

**数据模拟脚本**

定时模拟传感器数据（温度、湿度、水分、CO2、O2）。偶尔生成异常数据触发预警。

- **智能预警机制**　支持全局阈值和粮仓级阈值配置，数据入库时自动判断并生成分级预警（一般/严重/紧急）。

- **展示列**　设备名称 / 设备编号 / 设备类型 / 所属粮仓ID / 安装位置 / 设备图片 / 状态：0-离线 1-在线 2-故障 / 运行状态：0-停止 1-运行。
- **展示列**　粮仓名称 / 粮仓编号 / 位置 / 容量(吨) / 当前存储量(吨) / 存储粮食类型 / 图片路径 / 状态：0-停用 1-正常 2-维护中。

- **展示列**　菜单名称 / 父菜单ID / 排序号 / 路由路径 / 组件路径 / 图标 / 菜单类型：1-目录 2-菜单 3-按钮 / 是否可见：0-隐藏 1-显示。

当监测数据通过API上报到后端时，系统会自动检查数据是否超过阈值，如果超过则自动生成预警记录。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

文件上传保存至D盘项目同名目录。

- **微信原生语法**　使用WXML/WXSS/JS进行页面开发。

## 界面截图

[![用户登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/01.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/02.jpg)

[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/03.jpg)
[![演示视频 00:58](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/04.jpg)

[![演示视频 01:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/05.jpg)
[![演示视频 01:47](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-243/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-243」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
