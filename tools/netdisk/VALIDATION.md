# 2026-12-16 公开分享验收

只读列目录，没有下载、运行、转存或删除样例文件，没有发送 QQ 消息。

| 能力 | 夸克 | UC | 阿里 | 迅雷 |
|---|---|---|---|---|
| 公开样例根目录 | 1 个文件夹 | 修复后 1 个文件夹 | 1 个文件夹 | 未成功；需继续辨别 HTTP 错误 |
| 子目录 | 7 个文件 | 修复后 1 个文件 | 2 个文件 | 未验证 |
| 无账号取链 | 实际请求返回需登录/验证 | 未验证 | 未验证 | 未验证 |
| 真实账号取链 | 待扫码授权 | 未验证 | 未验证 | 未验证 |
| 登录支持 | 新增独立 Linux 扫码入口；尚未完成真实扫码 | 本适配无扫码入口 | 本适配无扫码入口 | 本适配无扫码入口 |

| 编号 | 现象 | 位置 | 根因 | 影响 | 严重度 | 修复 |
|---|---|---|---|---|---|---|
| 1 | UC 有效分享报清单缺失 | `core.py:list_directory` | v2 真实响应位于 `data.detail_info.list`、`metadata.detail_meta._total`，不是夸克的平铺结构 | UC 分享无法读取 | 高 | 独立解包 UC 层级，修改契约测试并实际核对根目录及子目录 |

公开来源：
- 夸克：[Python 潮流周刊作者文章](https://github.com/chinesehuazhou/python-weekly/blob/main/docs/2025-04-20-iweekly.md)，分享 `https://pan.quark.cn/s/8d2c3101def8`
- UC：[MatAnyone 打包作者仓库](https://github.com/aidayang/MatAnyone-OneClick)，分享 `https://drive.uc.cn/s/cbfb3132091d4?public=1`
- 阿里：[煮豆黑体介绍及下载](https://www.landian.news/download/92712.html)，分享 `https://www.aliyundrive.com/s/mfxP39cvm8U`
- 迅雷：[FxSound 发布介绍](https://www.mefcl.com/fxsound.html)，分享 `https://pan.xunlei.com/s/VO4-8H5bSgZrdGdKnnfUyu9eA1?pwd=kwje`

生产上线条件：夸克用户授权后，实际读取同一分享、选定小文件、取链并验证内容，再核对 bot 工具调用链。
当前未上线；其余三家不随夸克验证成功自动标记可用。
