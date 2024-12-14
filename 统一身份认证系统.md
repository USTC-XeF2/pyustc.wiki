
`passport` 模块用于与中国科学技术大学统一身份认证系统交互，支持登录、会话管理以及获取用户信息等功能。

## 快速开始

以下示例展示了如何使用 `passport` 模块完成登录并获取用户信息：

```python
from pyustc import Passport

# 初始化 Passport 对象
passport = Passport()

# 登录统一身份认证系统
passport.login('username', 'password')

# 获取用户信息
info = passport.get_info()
print(info)
```

## 会话管理

为避免每次操作都需要重新登录，您可以将会话保存到本地文件，并在需要时加载：

### 保存和加载会话

```python
# 保存会话到本地文件
passport.save_token('token.json')

# 从文件加载会话
passport = Passport('token.json')
```

### 检查会话有效性

```python
# 判断会话是否有效
if not passport.is_login:
    passport.login('username', 'password')
```

> **注意：**
> - 会话的有效时长约为 1 小时。会话过期后，您需要重新登录
> - 如果加载的会话无效，请及时更新登录凭据

## 多账号管理

如果需要切换登录账号，请先登出当前账号：

```python
# 登出当前账号
passport.logout()
```

> **提示：**
> - 登出后，所有曾使用该 `Passport` 实例登录的模块需要重新绑定

## 验证码处理

在校外登录时，您可能需要处理验证码。有关验证码处理器的更多信息，请参阅[验证码处理器文档](./passport/code-processor)。

## 问题反馈

如果在使用过程中遇到问题，请访问 [GitHub Issues](../issues) 页面进行反馈。
