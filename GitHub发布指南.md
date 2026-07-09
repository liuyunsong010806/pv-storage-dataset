# GitHub 代码仓库发布 + Zenodo DOI 申请指南

## 一、准备工作

### 1. 在你的项目文件夹中准备以下文件

将以下文件放到 `C:\Users\Lenovo\Desktop\单智能体\microgrid_integrated\` 根目录下：

- `README.md`（用上面生成的英文版，改名为 README.md）
- `LICENSE`（MIT License，已生成）
- `.gitignore`（已生成）

### 2. 整理目录结构

建议整理为：

```
microgrid_integrated/
├── README.md
├── LICENSE
├── .gitignore
├── code/
│   ├── microgrid_core.py
│   ├── microgrid_config.py
│   ├── microgrid_price.py
│   ├── microgrid_settlement.py
│   ├── microgrid_controllers.py
│   ├── microgrid_experiments.py
│   ├── microgrid_run.py
│   ├── mpc_controllers.py
│   ├── generate_reproducible_dataset.py
│   ├── generate_final_figures.py
│   ├── common_utils.py
│   └── requirements.txt
├── data/
│   ├── train_pv_load_price.csv
│   ├── test_pv_load_price.csv
│   ├── parameter_documentation.json
│   └── REPRODUCIBILITY_GUIDE.md
└── results/          (空文件夹，不上传大文件)
```

**注意**：results/ 文件夹里的 .png、.pt 等大文件不用上传（已在 .gitignore 中排除）。

---

## 二、创建 GitHub 仓库并上传

### 步骤 1：在 GitHub 上创建新仓库

1. 打开 https://github.com/new
2. Repository name: `microgrid_integrated`（或你喜欢的名字）
3. Description: `Settlement-state-aware SAC energy management for user-side PV-storage systems`
4. 选择 **Public**（如果要申请 DOI，必须是 Public）
5. **不要勾选** "Initialize this repository with a README"（因为你已经有 README.md）
6. 点击 **Create repository**

### 步骤 2：本地初始化并上传

在你的项目文件夹中打开 PowerShell 或 CMD，执行：

```bash
# 进入项目目录
cd "C:\Users\Lenovo\Desktop\单智能体\microgrid_integrated"

# 初始化 Git
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial release: settlement-state-aware SAC for PV-storage dispatch"

# 关联远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/microgrid_integrated.git

# 上传
git push -u origin main
```

如果 `git push` 报错说 `main` 分支不存在，先执行：

```bash
git branch -M main
git push -u origin main
```

### 步骤 3：验证上传成功

打开 `https://github.com/YOUR_USERNAME/microgrid_integrated`，确认文件都已上传。

---

## 三、申请 Zenodo DOI

Zenodo 是 CERN 运营的开源学术数据仓库，与 GitHub 集成，可以为代码仓库生成永久 DOI。

### 步骤 1：登录 Zenodo

1. 打开 https://zenodo.org
2. 点击 **Log in**，选择 **Log in with GitHub**
3. 授权 Zenodo 访问你的 GitHub 账号

### 步骤 2：启用仓库同步

1. 登录后，点击右上角头像 → **GitHub**
2. 在列表中找到 `microgrid_integrated` 仓库
3. 点击右侧的 **ON** 开关，启用同步

### 步骤 3：发布 Release（在 GitHub 上）

1. 打开你的 GitHub 仓库页面
2. 点击右侧 **Releases** → **Create a new release**
3. Tag version: `v1.0.0`
4. Release title: `Initial release - paper version`
5. Description: 简要描述，例如：
   ```
   This release contains the source code, synthetic datasets, and evaluation scripts for the paper "Settlement-State-Aware Soft Actor-Critic Energy Management for User-Side PV-Storage Systems under Demand Charges and Multi-Layer Market Settlement".
   ```
6. 点击 **Publish release**

### 步骤 4：获取 DOI

1. 发布 Release 后，Zenodo 会自动检测到这个 Release 并开始处理
2. 等待几分钟，刷新 Zenodo 页面
3. 在 Zenodo 上找到你的仓库记录，会看到自动生成的 DOI，格式如：
   ```
   10.5281/zenodo.XXXXXXX
   ```
4. 把这个 DOI 记好，论文中需要引用

### 步骤 5：更新 README 中的 DOI

拿到 DOI 后，在 GitHub 上编辑 README.md，把 `YOUR_DOI_HERE` 替换为真实 DOI，并添加 DOI badge：

```markdown
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
```

---

## 四、论文中的引用写法

### 1. Data Availability Statement（放在论文末尾，References 之前）

```
Data availability

The synthetic PV, load, price, and settlement sequences used in this study, together with the parameter settings and evaluation scripts, have been deposited in GitHub (https://github.com/YOUR_USERNAME/microgrid_integrated) and Zenodo (https://doi.org/10.5281/zenodo.XXXXXXX).
```

### 2. 参考文献中的引用格式

```bibtex
@dataset{your_name_2025_microgrid,
  author    = {Your Name and Co-author Name},
  title     = {Settlement-State-Aware SAC Energy Management for User-Side PV-Storage Systems: Code and Dataset},
  month     = {July},
  year      = {2025},
  publisher = {Zenodo},
  version   = {v1.0.0},
  doi       = {10.5281/zenodo.XXXXXXX},
  url       = {https://doi.org/10.5281/zenodo.XXXXXXX}
}
```

### 3. 正文中的引用

```
The dataset and code are available at [DOI/link] [X].
```

其中 [X] 是参考文献编号。

---

## 五、检查清单

发布前确认以下事项：

- [ ] README.md 是英文的，包含项目描述、安装步骤、复现步骤
- [ ] LICENSE 文件已添加（推荐 MIT）
- [ ] .gitignore 已配置，不上传大文件
- [ ] 没有上传密码、API key、个人隐私信息
- [ ] parameter_documentation.json 完整且准确
- [ ] requirements.txt 包含所有依赖
- [ ] GitHub 仓库是 Public
- [ ] Zenodo 已同步 GitHub 仓库
- [ ] Release 已发布
- [ ] DOI 已获取并填入 README

---

## 六、常见问题

**Q: 我的代码里有中文注释，可以上传吗？**
A: 可以。但 README.md 建议用英文，因为 SCI 审稿人和国际读者需要阅读。

**Q: 数据集是合成的，不是真实数据，有影响吗？**
A: 没有影响。你的论文已经在正文中说明是 "generated from representative industrial/commercial operating profiles with stochastic perturbations"，这是完全合理的。关键是参数透明、可复现。

**Q: Zenodo DOI 是永久的吗？**
A: 是的。Zenodo DOI 是持久标识符，即使 GitHub 仓库被删除，DOI 仍然指向 Zenodo 上的归档版本。

**Q: 论文投出去之后还能更新代码吗？**
A: 可以。你可以在 GitHub 上继续更新代码，发布新的 Release（v1.0.1, v1.1.0 等），Zenodo 会为每个 Release 生成新的 DOI。但论文中引用的 DOI 保持不变，指向你投稿时的版本。
