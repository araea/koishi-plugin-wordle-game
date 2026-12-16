# 猜单词

Koishi 插件：猜词游戏，支持单词、成语、数字与方程式等多种模式

[![GitHub](https://img.shields.io/badge/GitHub-araea%2Fkoishi--plugin--wordle--game-181717?logo=github&logoColor=white)](https://github.com/araea/koishi-plugin-wordle-game)
[![npm](https://img.shields.io/npm/v/koishi-plugin-wordle-game?logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/koishi-plugin-wordle-game)

## 安装

```sh
npm i koishi-plugin-wordle-game
```

启用插件，并安装 `database` 与 `puppeteer` 服务。

## 使用

发送 `wordle.开始` 选择模式开局，之后直接发送猜测词即可续猜（默认开启 `enableDirectInput`）。

| 指令 | 说明 |
| --- | --- |
| `wordle` | 查看指令列表 |
| `wordle.开始 [长度]` | 开始模式选择 |
| `wordle.开始.<模式> [长度]` | 指定模式开局 |
| `wordle.猜 <内容>` | 提交猜测 |
| `wordle.查询进度` | 查看当前进度 |
| `wordle.结束` | 结束游戏 |
| `wordle.排行榜 [人数]` | 查看排行榜 |
| `wordle.战绩 [@某人]` | 查询玩家记录 |
| `wordle.查单词 <词>` | 查询单词并开始引导 |
| `wordle.查成语 <成语>` | 查询拼音和释义（汉典） |
| `wordle.拼音速查表` | 查看拼音速查表 |
| `wordle.玩法介绍` | 查看玩法 |

模式包括经典、CET4、CET6、GMAT、GRE、IELTS、SAT、TOEFL、考研、专八、专四、ALL、Lewdle、汉兜、Numberle、Math 与词影。部分模式支持 `--hard`、`--uhard`、`--absurd`、`--challenge`、`--wordles`、`--free` 和 `--all` 选项。

## 配置

见[配置项](docs/config.md)。

## 限制 / 风险

`wordle.查成语` 依赖外部汉典数据，拼音查询依赖配置的拼音 API。

## 链接

- [MIT](LICENSE-MIT) / [Apache-2.0](LICENSE-APACHE)
