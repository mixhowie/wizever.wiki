WizNote API Document | https://www.wiz.cn/wapp/pages/book/bb8f0f10-48ca-11ea-b27a-ef51fb9d4bb4
-- | --
Evernote Developer | https://dev.evernote.com/



# Wiznote 调研
## 主要架构
为知笔记服务主要分为两部分：
1. 账号服务
2. 数据服务

其中账号服务（as: Account Server）只有一个服务地址，主要提供账号相关的服务，例如登录，注销，获取用户信息，获取用户数据信息等。

一个账号可以有一个或者多个知识库（kb: Knowledge Base），每一个kb都是独立的。每一个kb，数据都保存在某一个数据服务上面。

数据服务（ks: Knowledge Server）可能有多个，每一个数据服务都包含若干kb，提供数据的读写服务。

## API 列表

接口名 | 接口URL | 接口定义
-- | -- | --
登录 | /as/user/login | 可以使用用户名密码直接登录，如果登录正常，服务器将返回用户个人kb，token等信息
获取个人笔记文件夹列表 | /ks/category/all/${kbGuid} | 用户登录返回的信息里面，包含kb服务器地址：（kbServer）, kbGuid，我们可以利用这两个参数，向ks发送请求获取相应的数据
获取文件夹下面的笔记 | /ks/note/list/category/${kbGuid}?start=${start}&count=${count}&category=${folder}&orderBy=created | 获取文件夹下面的笔记
获取笔记html | /ks/note/view/:kbGuid/:docGuid/ | 获取笔记html，用户在浏览器内直接显示笔记
获取笔记信息 | get /ks/note/info/:kbGuid/:docGuid | 获取笔记信息

# Evernote 调研

# 转换规则

