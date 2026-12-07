# 变更清单与生产链核查

- 分支：`design/t1-15s-visual-director-v3-20261207`
- 基线：`bcaad92`（`feat/t1-director-15s-v1`）
- 性质：纯设计交付，未渲染、未新增依赖、未修改生产代码。

---

## 1. 新增文件

| 文件 | 用途 | 大小 |
|---|---|---|
| `deliverables/t1-15s-visual-director-v3-20261207/01-t1-15s-visual-director-v3.md` | 主导演方案：创作主张、6 镜结构、逐秒画面、镜头运动、配音与音乐节奏、视觉参考、合规红线 | 见 SHA256SUMS |
| `deliverables/t1-15s-visual-director-v3-20261207/02-capability-and-asset-gaps.md` | 能力边界、六镜可实现度、素材清单、三条制作路径、需拍板资源、技术风险 | 见 SHA256SUMS |
| `deliverables/t1-15s-visual-director-v3-20261207/changed-files.md` | 本文件 | 见 SHA256SUMS |
| `deliverables/t1-15s-visual-director-v3-20261207/SHA256SUMS.txt` | 交付物校验清单（不含自身） | 见文件 |
| `deliverables/t1-pilot-15s/fact-source-notes.md` | 事实底座（此前仅存在于本机工作区，未入库）；本次一并入库，保证方案引用可追溯 | 3,940 bytes |

## 2. 未修改的内容

- `unicore-video/` 生产视频链：**未修改任何文件**。
- T1、V1、V2 相关源码与素材：**未修改**。
- `package.json` / `package-lock.json`：**未修改**，未新增依赖。
- 未执行任何渲染、未生成新视频、未改动音频。
- 未合并、未部署、未发布。

## 3. 核查命令与结果

```text
git diff --stat bcaad92 HEAD -- unicore-video
（输出为空）

git diff --stat bcaad92 HEAD -- unicore-video/package.json unicore-video/package-lock.json
（输出为空）
```

## 4. 说明

- 方案中引用的配音资产 `unicore-video/public/t1-director-15s/audio/S_v2.wav` 与 `timings.json` 均为仓库既有文件，本次未改动。
- 方案中引用的官方通报截图 `unicore-video/public/t1-pilot-15s/notice-header.png` 为既有素材。
- 所有"现有能力"判断均基于仓库内可核查文件；所有"缺口"均未用估算冒充实测。