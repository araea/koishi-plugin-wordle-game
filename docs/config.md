# 配置项

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `isDarkThemeEnabled` | boolean | `false` | 使用黑暗主题 |
| `isHighContrastThemeEnabled` | boolean | `false` | 使用高对比度主题，为色觉障碍准备 |
| `compositeImagePageWidth` | number | `800` | 多词合成图的页面宽度（像素） |
| `compositeImagePageHeight` | number | `100` | 多词合成图的页面高度（像素） |
| `maxSimultaneousGuesses` | number | `4` | 同时猜测的单词数量上限 |
| `defaultMaxLeaderboardEntries` | number | `10` | 排行榜默认显示的人数 |
| `defaultWordLengthForGuessing` | number | `5` | 非经典模式下默认的猜测长度 |
| `enableDirectInput` | boolean | `true` | 对局中直接发送猜测词即可续猜 |
| `isPreventUserDuplicateGuessInput` | boolean | `true` | 拦截重复提交的猜测词 |
| `shouldPromptWordLengthInput` | boolean | `true` | 引导式开局时追问一次单词长度 |
| `shouldPromptForWordLengthOnNonClassicStart` | boolean | `true` | 非经典模式开局时追问一次单词长度 |
| `enableWordGuessTimeLimit` | boolean | `false` | 给每次作答加上时间限制 |
| `wordGuessTimeLimitInSeconds` | number | `120` | 每次作答的时间限制（秒） |
| `retractDelay` | number | `0` | 自动撤回延迟（秒），0 表示不撤回 |
| `imageType` | `png` / `jpeg` / `webp` | `png` | 发送的图片格式 |
