# 文化办文件建设情况评比系统

## 项目简介

一套完整的科室评比打分系统，评委扫码即可参与，管理员可实时查看排名并导出数据。

---

## 技术栈

| 层次 | 技术 |
|------|------|
| 后端 | Python 3.8+ · FastAPI · SQLAlchemy |
| 数据库 | SQLite（免安装，单文件） |
| 前端 | 原生 HTML / CSS / JavaScript（无框架依赖） |
| 二维码 | qrcode[pil] |

---

## 文件结构

```
cultural-eval/
├── main.py             # 后端主程序（所有 API）
├── requirements.txt    # Python 依赖
├── eval.db             # SQLite 数据库（首次运行自动创建）
├── start.bat           # Windows 一键启动
├── start.sh            # Linux/macOS 一键启动
├── README.md           # 本文件
└── static/
    ├── index.html      # 评委端（扫码入口）
    └── admin.html      # 管理后台
```

---

## 快速开始

### Windows

双击运行 `start.bat`

### Ubuntu / Linux

```bash
chmod +x start.sh
./start.sh
```

### 手动启动

```bash
pip install -r requirements.txt
python main.py          # Windows
python3 main.py         # Linux
```

---

## 访问地址

启动后控制台会打印本机 IP，将对应地址替换成实际 IP 即可：

| 用途 | 地址 |
|------|------|
| 评委扫码入口 | `http://服务器IP:8000/` |
| 管理后台 | `http://服务器IP:8000/admin.html` |
| API 文档（Swagger） | `http://服务器IP:8000/docs` |

---

## 默认数据

首次运行自动初始化：

**科室（10个）**：办公室、人事科、财务科、业务一科、业务二科、业务三科、技术科、档案室、综合科、党建科

**维度（4个）**：制度建设（25分）、档案管理（25分）、台账规范（25分）、文件质量（25分）

总分满分：100 分

---

## 管理员密码

默认密码：`admin123`

修改方式（推荐）：

```bash
# Linux
ADMIN_PASSWORD=你的新密码 python3 main.py

# Windows PowerShell
$env:ADMIN_PASSWORD="你的新密码"; python main.py

# Windows CMD
set ADMIN_PASSWORD=你的新密码 && python main.py
```

---

## 核心功能

### 评委端 (index.html)
- 扫码或访问链接后自动生成终端唯一 ID（存储于浏览器 localStorage）
- **一个终端只能完成一次完整评测**，完成后显示感谢页
- 按科室顺序逐个评测，**当前科室未提交不能进入下一个**
- 每个维度使用滑块打分，实时显示当前分值
- 提交后自动跳转下一个科室，所有科室完成后显示完成页

### 管理后台 (admin.html)
- 密码登录保护
- **概览**：参与人数、完成人数、科室/维度统计
- **排名**：实时排名表（含各维度均分和综合得分进度条）
- **科室管理**：增删改、调整显示顺序
- **维度管理**：增删改、设置满分分值、调整顺序
- **二维码**：输入服务器地址一键生成、下载、复制链接
- **数据导出**：导出 UTF-8 BOM CSV（Excel 直接打开不乱码）

---

## 数据库结构

```
departments     科室表（id, name, display_order, is_active, created_at）
dimensions      维度表（id, name, max_score, display_order, is_active）
eval_sessions   会话表（id, terminal_id, started_at, completed_at）
scores          评分表（id, session_id, department_id, dimension_id, score, submitted_at）
```

---

## 注意事项

1. **网络要求**：评委手机和服务器需在同一局域网（或开放对应端口）
2. **防火墙**：Windows 首次运行可能提示防火墙，选择"允许访问"
3. **端口**：默认 8000 端口，如有冲突可修改 `main.py` 末尾的 `port=8000`
4. **数据备份**：定期备份 `eval.db` 文件，该文件包含所有评分数据
5. **重置数据**：如需重新评比，删除 `eval.db` 重启服务即可
