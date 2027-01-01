# 过云楷体 · GuoYun Kaiti

过云楷体是一款以文鼎 PL 楷体为基础扩展、修补并优化的开源楷体。它以兼容 Windows「楷体」和「楷体_GB2312」的字宽与行距为设计目标，适合在已有中文文档中沿用原有的字号和排版设置。

## 简介

过云楷体保留楷书的笔画形态，补充和修订汉字，并支持拼音、标点及横竖排等常用排版需求。字体适用于正文、学习资料和书籍编排。

[查看图文介绍与字体样张](INTRODUCE.md)

## 与 Windows 楷体的兼容性

- **字宽**。普通汉字使用全宽，基本拉丁字母、数字和空格采用半宽。与本机 Windows「楷体」5.03 共有的 9,291 个码位、与「楷体_GB2312」2.00 共有的 7,540 个码位，横向 advance 按每 em 单位归一化后全部相同。
- **行距**。横排升部、降部和行间距按两版 `simkai.ttf` 换算到 1000 UPM，取 859、−141、141。本机 Word 测试中，过云楷体的 OTF 与 TTF 在常用行距设置下表现一致。

上述字宽比较以字体的默认字符映射为准。自动换行和分页还取决于应用、文档网格、字体回退和启用的 OpenType 特性。Windows 字体预览对 CFF 和 TrueType 的外部行距处理不同，OTF 在该预览窗口中会显得更紧凑。详见[使用说明](USAGE.md)。

## 字符覆盖

字体包含 8,687 个汉字，统计包括汉字区码位和 `〇`。以 Python 的 GB 2312 编解码映射核对，7,445 个字符均有对应字形。字体还提供西文、汉语拼音、注音和部分生僻字。部分汉字参考了[霞鹜开源字体外字初步整理一览表](https://github.com/lxgw/ext-characters)。

## 下载

| 格式 | 文件 |
| --- | --- |
| TTF，TrueType 二次曲线 | [GuoYunKaiti-Regular.ttf](ttf/GuoYunKaiti-Regular.ttf) |
| OTF，CID-keyed CFF 三次曲线 | [GuoYunKaiti-Regular.otf](otf/GuoYunKaiti-Regular.otf) |

当前版本为 **0.900**，提供常规字重。两份文件使用相同的字体名称，安装时选其中一种即可。[更新记录](CHANGELOG.md)

## 排版功能

- `ccmp` 支持部分拉丁字母与组合声调预组合，并将两个相邻的 U+2014 破折号合成两倍 em 字形。
- `vert` 提供竖排标点和小假名，`vrt2` 还提供部分西文预旋转字形。声调符号 `ˇˉˊˋ˙` 的竖排替换保留原轮廓。
- `hist` 提供注音符号 ㄧ 的历史形式。
- `chws` 和 `vchw` 调整横竖排上下文中的标点间距。

效果取决于应用、文字语言和排版方向。

## 授权与来源

字体按 **文鼎公众授权书（APL99，SPDX `Arphic-1999`）** 分发，可用于个人及商业用途。分发时请随附原样的许可证。分发修改版时，还须在每个修改文件中醒目说明修改方式和日期，并让第三方能够按同一授权取得完整修改版。

- [英文授权原文](ARPHICPL.TXT)
- [简体中文授权原文](ARPHICPL-zh-CN.TXT)

上游包括文鼎 PL 楷体和文鼎 PL 宋体，另有部分字形来自 Andrew West 的 BabelStone Han、Linux 发行版中的 AR PL UKai（CJK Unifonts，Arne Goetje 修订）及 extc 的 UKai-ExtC。简体中文授权文本沿用上游随附版本。[BabelStone Han](https://www.babelstone.co.uk/Fonts/Han.html) · [AR PL UKai](https://sources.debian.org/src/fonts-arphic-ukai/0.2.20080216.2-5/debian/copyright) · [UKai-ExtC](https://github.com/extc/UKai-ExtC) · [简体授权文本来源](https://github.com/skishore/makemeahanzi/blob/master/APL/zh_CN.UTF-8/ARPHICPL.TXT)
