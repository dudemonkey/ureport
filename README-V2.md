# 简介

UReport2是一款高性能的架构在Spring之上纯Java报表引擎，通过迭代单元格可以实现任意复杂的中国式报表。  
在UReport2中，提供了全新的基于网页的报表设计器，可以在Chrome、Firefox、Edge等各种主流浏览器运行（IE浏览器除外）,打开浏览器即可完成各种复杂报表的设计制作。

UReport2是第一款基于Apache-2.0协议开源的中式报表引擎。

## 文档视频教程地址：
1.  BSDN WIKI： [http://wiki.bsdn.org/display/UR/ureport2+Home](http://wiki.bsdn.org/display/UR/ureport2+Home)
2.  w3cschool： [https://www.w3cschool.cn/ureport](https://www.w3cschool.cn/ureport)

## 简要说明

文件结构：

```shell
├── CHANGELOG.md        # 更新日志
├── README-V2.md        # 我自己备注的说明
├── README-zh_CN.md     # 系统说明-中文
├── README.md           # 系统说明-英文
├── docs                # 系统使用教程
├── ureport2-console    # 最终的部署工程
├── ureport2-core       # core模块
├── ureport2-font       # 字体模块
├── ureport2-js         # 前端UI工程
└── ureport2-parent     # 构建配置模块
```

## 升级计划

后端:
1. 使用SpringBoot 3.2 
2. jdk版本使用21
3. 待定：项目用到的依赖兼容性需调研，例如itextpdf等

前端：
1. 前端UI框架使用：React 18.3
2. 开发语言使用：TypeScript
3. 构建工具使用：rsbuild
4. 待定：项目中用到的表格技术栈及对应版本兼容性需调研。前端样式文件bootstrap是否继续兼容使用等问题。

## 升级过程【Roadmap】

先升级后端，做完兼容性测试后，再升级前端。
