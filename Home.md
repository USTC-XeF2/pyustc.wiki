# PyUSTC

PyUSTC 是一个 Python 库，旨在通过 API 实现对中国科学技术大学（USTC）网络系统的访问与操作。

## 模块概览

### [统一身份认证系统](./passport)
- 通过统一身份认证登录并分发到各个系统
- 提供包含验证码处理的自动登录接口

### [教务系统](./edu-system)
- 查询课表、成绩等信息
- 提供查询开课、自动分配选课支持

### [青春科大平台](./young)
- 查询用户信息
- 自定义筛选器查询、自动管理第二课堂

## 常见问题解答

### [如何使用 Tesseract](./passport/code-processor#default)
- 若需处理验证码，可安装并配置 Tesseract OCR 工具
- 在模块 `passport` 中自定义验证码处理逻辑
