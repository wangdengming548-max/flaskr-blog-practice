# Flaskr · 博客文章标题检索

基于 [Pallets Flask 官方教程的完整应用](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e/examples/tutorial)。保留原教程的注册、登录、文章增删改及作者权限校验，以及 BSD-3-Clause 许可。此版本在 AI 辅助下增加首页标题搜索、无结果提示及三条 pytest 用例。

## Windows PowerShell

本机使用 Python 3.13。在仓库根目录运行以下命令。虚拟环境命令可直接在 PowerShell 执行，无须激活环境。

~~~
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[test]"
if (!(Test-Path .\instance\flaskr.sqlite)) {
    .\.venv\Scripts\python.exe -m flask --app flaskr init-db
}
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m flask --app flaskr run --port 5001
~~~

打开 <http://127.0.0.1:5001/>。依次选择 Register、Log In、New，创建标题为 Deployment checklist 和 Reading notes 的两篇文章。搜索 Deployment，应仅显示前者。搜索 absent-731，应显示“No posts match”。清空搜索可返回全部文章。按 Ctrl+C 停止，文章保存在本地 instance/flaskr.sqlite。重复执行 init-db 会清空当前数据库。

本机 pytest **27 项通过**，含新增的匹配、无结果、带引号输入用例。真实 HTTP 请求亦验证了命中及空结果。flaskr/blog.py 读取 q 并把查询值作为 SQLite 参数，模板在 flaskr/templates/blog/index.html。LIKE 的 % 和 _ 保留 SQLite 通配符语义。教程原文见 README.rst。
