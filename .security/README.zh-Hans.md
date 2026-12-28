# 防止提交密钥和运行数据库

每次克隆后运行 `python .security/guard.py install-hook`，需要 Python 3.10+ 和 Git。安装程序保留已有钩子；如有自定义钩子，请在其中添加 `python .security/guard.py staged`。

钩子检查暂存区内容。CI 检查当前文件、推送/PR 范围中的中间提交以及历史中的密钥。即使改名，SQLite 和 PostgreSQL 转储也会被拒绝。实际 `.env`、秘密配置、数据库、备份和私钥应保存在 Git 之外。示例只能包含占位符。

Gitleaks 8.30.1 使用固定的 SHA-256 校验，输出会脱敏。`legacy.gitleaksignore` 只记录旧警报的精确位置，不会忽略新的警报；请勿自动更新它。发生泄露时，先撤销或轮换凭据，并重置受影响的密码。清理历史后不要合并旧历史。

详细说明和手动检查命令见[英文指南](README.md)。自动检查无法识别所有任意密码或伪装文件。
