# 发布清单 · GitHub 建仓时要填的字段

> 本文只用于你手动建仓/发布时照抄，发布成功后可以删掉这个文件再提交一次。

## 1. 在 GitHub 新建仓库

打开 https://github.com/new ，填写：

- **Repository name**：`english-sentence-learning-resources`
- **Description**（照抄）：
  ```
  Free structured English learning resources: 48 IPA phonetics, 120 irregular verbs, and 20 Chinese-learner word-order traps. Curated by Juhuile (句会了 · https://www.juhuile.com).
  ```
- **Visibility**：Public
- **不要**勾选 "Add a README file"、".gitignore"、"license"（本地已有，避免首次 push 冲突）
- 点 Create repository

## 2. Topics（建仓后点仓库右上角 ⚙️ 或 Topics 齿轮填写）

逐个添加这 8 个（来自 SEO 手册原文）：

```
english-learning  ipa  irregular-verbs  grammar  sentence-practice  chinese-learners  education  open-data
```

## 3. 仓库设置

- **Website**：`https://www.juhuile.com`（仓库 About 右侧齿轮 → Website）
- **License**：应显示 `CC BY 4.0`。若 GitHub 未识别根目录 `LICENSE`，手动在 Settings → License 选 "Creative Commons Attribution 4.0 International"。
- **Features**：建议打开 Issues（方便别人反馈数据错误），Wiki 可关。
- **Default branch**：`main`（本地已是 main）。

## 4. 本地推送

```bash
cd /Users/Apple/Desktop/web/english-sentence-learning-resources
git remote add origin https://github.com/lzw10168/english-sentence-learning-resources.git
git push -u origin main
```

若提示 remote 已存在，用 `git remote set-url origin <上面的地址>`。

## 5. 发布后（可选）

- 把 `README.md` 里的 jsDelivr 示例链接验证一下：`https://cdn.jsdelivr.net/gh/lzw10168/english-sentence-learning-resources@main/data/phonetics.json` 应返回 JSON。
- 确认 `README.zh-CN.md` 与 `data/README.md` 在 GitHub 页面能正常渲染（相对链接应可点击）。
- 如果决定不要这份清单：`rm PUBLISH.md && git add -A && git commit -m "Remove publish checklist" && git push`。
