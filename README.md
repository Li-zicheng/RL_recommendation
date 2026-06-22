<<<<<<< HEAD
# RL Recommendation

本项目用于毕业设计实践阶段：以“离线强化学习思想驱动的序列推荐优化”为主线，先跑通传统序列推荐基线，再逐步加入分层状态表示、多目标奖励和离线稳定训练策略。

## 当前第一版目标

第一版先做一个可复现实验闭环：

1. 使用 MovieLens-1M 的 `ratings.dat` 构造用户行为序列。
2. 按时间顺序做 leave-one-out 划分。
3. 训练 GRU 序列推荐基线。
4. 可选开启长期兴趣 mean pooling，形成分层状态表示雏形。
5. 输出 `Recall@K`、`NDCG@K`、`HitRate@K`、`Coverage@K`、`Diversity@K`。

后续再扩展 SASRec、K-means 长期兴趣、多目标 reward、行为克隆正则和消融实验。

## 目录结构

```text
RL_recommendation/
  README.md
  PRACTICE_ROUTE.md
  requirements.txt
  src/
    rl_recommendation/
      __init__.py
      data.py
      metrics.py
      models.py
      train.py
```

## 数据准备

可以直接运行下载脚本：

```powershell
C:\Users\xiaolu\.conda\envs\torch_learn\python.exe -m src.rl_recommendation.data_download
```

脚本会下载 MovieLens-1M，并把 `ratings.dat`、`movies.dat`、`users.dat` 放到：

```text
data/raw/ml-1m/ratings.dat
```

如果目录已经存在，脚本默认不会重复下载；需要覆盖时加 `--force`：

```powershell
C:\Users\xiaolu\.conda\envs\torch_learn\python.exe -m src.rl_recommendation.data_download --force
```

也可以手动下载 MovieLens-1M 后，将解压出的文件放到 `data/raw/ml-1m/`。

## 运行方式

建议使用你的 `torch_learn` 环境。当前环境导入 PyTorch 时可能遇到 OpenMP 重复加载问题，因此运行前建议在 PowerShell 中设置：

```powershell
$env:KMP_DUPLICATE_LIB_OK="TRUE"
```

训练 GRU 基线：

```powershell
C:\Users\xiaolu\.conda\envs\torch_learn\python.exe -m src.rl_recommendation.train --data-path data/raw/ml-1m/ratings.dat --model gru --epochs 20
```

训练带长期兴趣表示的模型雏形：

```powershell
C:\Users\xiaolu\.conda\envs\torch_learn\python.exe -m src.rl_recommendation.train --data-path data/raw/ml-1m/ratings.dat --model hgru --epochs 20
```

## 当前实践策略

这个项目不会一开始强行实现复杂在线强化学习环境，而是先形成稳定实验基础。论文中可以表述为：

> 本文在离线序列推荐场景下，引入强化学习中的长期回报优化思想，围绕状态表示、长期目标代理奖励与离线策略稳定性展开研究。

这样更容易跑通实验，也更容易把结果写清楚。
=======

