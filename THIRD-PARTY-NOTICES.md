# 第三方数据与许可声明

本项目代码以 MIT 许可发布（见 [LICENSE](LICENSE)）。
内置的词汇数据来自下列第三方项目，其许可独立于本项目代码。

---

## cet-words-cli

- 来源：https://www.npmjs.com/package/cet-words-cli
- 上游仓库：https://github.com/wanwanzhu/word （`cli` 目录）
- 作者：wanwanzhu
- 许可：MIT
- 使用方式：提取 `data/words.json` 中的 5759 条词条（词形、音标、词性、中文释义、等级），
  清洗后内联进 `index.html`：
  - 移除 `[医]` `[计]` `[化]` 等领域标签
  - 合并同词性下的重复义项
  - 单条释义截断至约 72 字符

原始许可全文如下：

```
MIT License

Copyright (c) wanwanzhu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 关于词汇表的说明

该词表为**社区整理**的 CET-4 / CET-6 词汇集合，并非全国大学英语四、六级考试委员会发布的官方大纲。
本项目仅将其作为练习用的参考词表，不代表任何官方口径，也不保证覆盖全部考纲词汇。

如你是词表作者并希望调整署名方式，或认为使用方式不妥，请开 Issue 联系。
