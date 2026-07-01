# AI Feynman公式通

物理约束符号回归增强框架 — 基于 PhySO v1.1.11 扩展

## 增强模块

- **ParitySymmetryPrior** — 奇偶对称性先验（生成时掩码约束）
- **ConservationRewardFilter** — 守恒定律奖励过滤器（torch.autograd 后验检验）
- **AsymptoticRewardFilter** — 渐近行为奖励过滤器（极限点求值验证）

## 安装

```bash
pip install physo torch numpy
# 克隆增强版
git clone https://github.com/YOUR_USERNAME/ai-feynman-formula-master.git
cd ai-feynman-formula-master/physo-enhanced
# 替换 PhySO 包
cp -r physo/ $(python -c "import physo; print(physo.__file__.rstrip('__init__.py'))")
```

## 使用

```python
from physo.config.config_enhanced import priors_config_even
# 在 priors_config 中加入 ParitySymmetryPrior
# 在 reward_filter_config 中加入 ConservationRewardFilter / AsymptoticRewardFilter
```

## 改动清单

- 新增: `parity_prior.py` (499行), `reward_filter.py` (612行), `config_enhanced.py` (277行)
- 修改: `prior.py` (+6行), `reward.py` (+11行)
- 原始 PhySO 源码完整备份在 `physo_original/` 目录

## License

PhySO 原版遵循原作者 Wassim Tenachi 的许可证。增强模块为新增代码。
