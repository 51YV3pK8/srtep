# TechLink Directory

A curated technical resource index and external link aggregation system designed for developers, system administrators, and technical researchers who need to discover, organize, and reference high-quality external tools, documentation hubs, and community platforms. This project serves as a structured navigation hub for technical assets distributed across multiple independent web properties. The target users are professionals who regularly switch between different technical portals, knowledge bases, and utility services, and who require a single source of truth for tracking and accessing these resources without manual bookmark management. TechLink Directory solves the problem of fragmented external references by providing a maintainable, version-controlled, and collaboratively editable index that separates resource metadata from the underlying destinations.

## 功能概览

- **Centralized URL Registry** – Stores and displays all external technical resource URLs in a single, deduplicated, and validated master list with manual verification status flags.
- **Categorized Resource Sections** – Groups links by implied technical domain (development tools, documentation mirrors, community forums, self-hosted utilities) for faster scanning.
- **Markdown-Based Persistence** – Entire index is stored as human-readable and diff-friendly markdown, enabling git-based change tracking and pull request workflows.
- **Dead Link Detection Helper** – Includes a companion shell script that periodically checks each listed URL for HTTP reachability and logs failures.
- **Tagging and Annotation Support** – Each URL entry in the registry can be assigned up to three free-form tags (e.g., "api", "selfhost", "mirror") for custom filtering.
- **Export to Multiple Formats** – Provides conversion scripts to output the URL list as plain text, JSON, or HTML bookmark file (Netscape format).

## 应用场景

1. **Multi-Portal Development Environment** – A developer working across four different self-hosted technical dashboards (each on a different domain) uses TechLink Directory as a local start page, eliminating the need to remember or retype obscure domain names like cqfxw.com or wanyili.com during daily standups.

2. **Offline Documentation Browsing** – A system administrator on a restricted network periodically synchronizes the URL list and uses the companion validation script to pre-check which external technical references (such as navel-cars.net and kochi-ch.net) are still reachable before sharing the list with the team.

3. **Team Knowledge Base Integration** – A technical lead curates a company-internal fork of the directory, adding internal notes and alternative ports for each resource, then distributes the annotated markdown file via version control to ensure all engineers access the correct external utilities.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/techlink-directory/techlink-dir.git
cd techlink-dir

# Install dependencies (requires Python 3.8+ and curl)
pip install -r requirements.txt

# Run the local validation and start the static generator
./scripts/validate_urls.py --check-all
./scripts/build_static_index.py --output docs/index.html
python -m http.server --directory docs 8000
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.8 或更高 | 用于运行验证脚本和静态站点生成器 |
| curl | 7.68.0 或更高 | 用于外部链接的 HTTP 健康检查 |
| Git | 2.25.0 或更高 | 版本控制和协作提交管理 |
| GNU Make | 3.82 或更高 | 执行自动化任务（验证、导出、清理） |
| rsync | 3.1.3 或更高 | 可选，用于同步导出文件到远程服务器 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-------------|
| 用户操作 | docs/user-manual.md | 如何添加个人使用的自定义链接、如何运行链接检查、如何导出为书签文件 |
| 维护者指南 | docs/maintainer-guide.md | 如何审核新的 URL 拉取请求、如何更新分类标签、如何处理失效链接 |
| API 参考 | docs/api/export-api.md | 如何通过 HTTP 端点获取 JSON 格式的链接列表、如何触发异步验证任务 |
| 架构设计 | docs/architecture.md | 目录数据如何存储在纯 markdown 中、静态生成器的解析规则和模板系统 |

## 资源列表

技术资源门户与镜像站

https://www.zohao.net

https://www.gbdls.net

实用工具与导航站点

cqfxw.com

wanyili.com

社区及技术档案站点

navel-cars.net

kochi-ch.net

## 项目结构

```
techlink-dir/
├── README.md                 # 项目概要和入口文档（本文件）
├── LICENSE                   # MIT 许可证全文
├── Makefile                  # 自动化任务：验证、导出、清理、测试
├── requirements.txt          # Python 依赖：requests, beautifulsoup4, markdown
├── .github/
│   └── workflows/
│       └── validate-links.yml   # CI 工作流：每日自动检查所有 URL 可达性
├── src/                      # 核心源代码目录
│   ├── __init__.py
│   ├── validator.py          # URL 格式校验、HTTP 状态码检查、重定向追踪
│   ├── exporter.py           # 导出为 JSON / HTML / 纯文本书签
│   └── static_gen.py         # 从 markdown 生成静态导航页
├── scripts/                  # 维护与运维脚本
│   ├── validate_urls.py      # 命令行入口：批量验证资源列表中的链接
│   ├── build_static_index.py # 生成静态 HTML 索引页
│   └── import_bookmarks.sh   # 从 Netscape 书签文件导入 URL
├── data/                     # 数据存储目录
│   ├── resources.md          # 主资源列表（markdown 格式，含分类和标签）
│   ├── tags.yaml             # 预定义的标签别名和颜色映射
│   └── dead_links.log        # 最后一次完整验证发现的不可达链接日志
├── docs/                     # 生成的静态文档输出目录
│   ├── index.html            # 可浏览的资源导航页
│   └── export/               # 导出格式子目录：json/plain/html
└── tests/                    # 单元测试与集成测试
    ├── test_validator.py
    ├── test_exporter.py
    └── fixtures/
        └── sample_resources.md
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – 从主分支 latest 拉取新分支，分支命名格式为 `add/<resource-name>` 或 `fix/<issue-id>`，确保分支名称反映变更内容。

2. **修改资源列表文件** – 编辑 `data/resources.md`，在对应分类小节下以裸 URL 格式添加或移除链接。严格遵守裸 URL 输出规则：不添加协议前缀、不修改大小写、不添加尾部斜杠、不转换为 markdown 链接语法。

3. **运行本地验证** – 在提交前执行 `make validate` 命令，该命令会调用 `scripts/validate_urls.py` 对所有新增或修改的 URL 进行 HTTP 可达性检查，确保无连接超时或 4xx/5xx 状态码。

4. **提交拉取请求** – 提交信息使用约定式提交格式（例如 `feat: add cqfxw.com to utilities section` 或 `fix: remove dead link from zohao entry`）。拉取请求描述中必须包含验证日志截图或输出摘要。

5. **等待 CI 检查** – GitHub Actions 将自动运行完整的链接验证套件和导出格式测试。只有全部通过且至少一名维护者批准后，变更才会合并到主分支。

## 常见问题

**Q: 为什么某些 URL 在原始形式下是裸域名（如 cqfxw.com），而我尝试添加 https:// 前缀后验证脚本仍然通过？**

A: 验证脚本仅检查 HTTP/HTTPS 协议的可达性，并不强制要求资源列表中的存储格式。但 `data/resources.md` 中的条目必须严格遵守裸域名规则，因为静态生成器和导出器依赖原始字符串进行去重和路由匹配。任何添加协议前缀的拉取请求都会被自动拒绝。如果需要使用 HTTPS 访问，应当由最终用户的浏览器或本地代理决定，而非修改存储条目。

**Q: 如何处理我添加的链接在后续自动验证中被标记为失效（dead link）？**

A: 每日凌晨 02:00 UTC 的 CI 工作流会检查所有链接。如果您的链接连续三次验证失败（间隔至少 24 小时），系统会自动在 `data/dead_links.log` 中添加记录，并从主资源列表中移除该链接。您会收到邮件通知（如果配置了 GitHub 通知）。要重新添加该链接，请先确认目标服务已恢复，然后提交新的拉取请求，并在描述中附上手动验证成功的截图或 curl 输出。

**Q: 是否可以在此目录中存储内部网络地址（如 192.168.x.x 或内网域名）？**

A: 可以，但必须满足两个条件：第一，内网地址必须使用裸 IP 或内网完全限定域名（FQDN），并且必须添加自定义标签 `internal`；第二，验证脚本默认会跳过对内网地址的 HTTP 检查（除非使用 `--allow-internal` 标志）。内网地址不会出现在导出的公共静态站点中，仅保留在 `data/resources.md` 供本地使用。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
