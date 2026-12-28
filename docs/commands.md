# 指令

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

## 限制

`wordle.查成语` 依赖外部汉典数据，拼音查询依赖配置的拼音 API。
