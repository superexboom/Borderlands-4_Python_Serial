[English](README.md)

# 无主之地4 Python 序列化/反序列化工具

本项目是 Nicnl 的 Go语言项目 [borderlands4-serials](https://github.com/Nicnl/borderlands4-serials/tree/master) 的 Python 转译版本。它提供了将《无主之地4》存档序列号从 Base85 格式转换为人类可读格式，或反向转换的工具。

## 使用方法

`main.py` 脚本是该库功能的一个演示入口。您可以将其中的函数作为 API 来进行转换：

-   **Base85 到人类可读序列**: 将 Base85 字符串解码为其结构化的人类可读形式。
-   **人类可读序列到 Base85**: 将结构化数据重新序列化为 Base85 字符串。

## 许可证

本项目遵循 AGPL-3.0 许可证。

## 致谢

特别感谢 **@Nicnl** 和 **@InflamedSebi** 的开创性工作和努力，没有他们就没有这个项目。
