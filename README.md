# drug-check
基于深度学习的【中草药识别】系统~2026原创+计算机毕设

## 项目介绍

本系统是一款基于深度学习的中草药智能识别平台，旨在利用计算机视觉技术实现对常见中草药的自动化图像识别与分类。系统当前支持识别十种常见中草药，包括：丹参、五味子、山茱萸、柴胡、桔梗、牡丹皮、连翘、金银花、黄姜和黄芩。

系统采用前后端分离架构。前端基于 Vue3 框架结合 Element Plus 组件库构建，提供直观友好的用户交互界面，支持图片上传、识别结果展示及历史记录查询。后端采用 Python Flask 框架，以 RESTful API 的形式对外提供服务，并通过 Flask-JWT-Extended 实现基于 JSON Web Token 的用户鉴权机制，保障接口安全。算法核心基于 TensorFlow 框架，使用经过微调的 ResNet50 卷积神经网络模型完成图像特征提取与分类推理。

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/6702710a97084fec8e59e21df795b179.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/cb5e888865134691b5d9dd9e8a0c9c7a.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/d19793fce16d4631a075caa0a1a83773.png)


## 演示视频 and 完整代码 and 安装
地址：https://www.yuque.com/ziwu/qkqzd2/prl6ohgsb7x87krf
