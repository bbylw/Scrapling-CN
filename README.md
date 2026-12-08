<!-- mcp-name: io.github.D4Vinci/Scrapling -->

<h1 align="center">
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/D4Vinci/Scrapling/main/docs/assets/cover_dark.svg?sanitize=true">
          <img alt="Scrapling 海报" src="https://raw.githubusercontent.com/D4Vinci/Scrapling/main/docs/assets/cover_light.svg?sanitize=true">
        </picture>
    </a>
    <br>
    <small>为现代网络打造的轻松网页抓取</small>
</h1>

<p align="center">
    <a href="https://trendshift.io/repositories/14244" target="_blank"><img src="https://trendshift.io/api/badge/repositories/14244" alt="D4Vinci%2FScrapling | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
    <br/>
    <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_AR.md">العربيه</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_ES.md">Español</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_FR.md">Français</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_DE.md">Deutsch</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_CN.md">简体中文</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_JP.md">日本語</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_KR.md">한국어</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_PT_BR.md">Português</a> | <a href="https://github.com/D4Vinci/Scrapling/blob/main/docs/README_RU.md">Русский</a>
    <br/>
    <a href="https://github.com/D4Vinci/Scrapling/actions/workflows/tests.yml" alt="测试">
        <img alt="测试" src="https://github.com/D4Vinci/Scrapling/actions/workflows/tests.yml/badge.svg"></a>
    <a href="https://badge.fury.io/py/Scrapling" alt="PyPI 版本">
        <img alt="PyPI 版本" src="https://badge.fury.io/py/Scrapling.svg"></a>
    <a href="https://hub.docker.com/r/pyd4vinci/scrapling" target="_blank">
        <img alt="Docker 下载次数" src="https://img.shields.io/docker/pulls/pyd4vinci/scrapling?labelColor=%20%23FDB062&logo=Docker&labelColor=%20%23528bff"></a>
    <a href="https://pepy.tech/project/scrapling" alt="PyPI 下载量">
        <img alt="PyPI 下载量" src="https://static.pepy.tech/personalized-badge/scrapling?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=GREEN&left_text=Downloads"></a>
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/ai/agent-skill.html" alt="AI 智能体技能">
        <img alt="Agent Skill 徽章" src="https://img.shields.io/badge/Skill-black?style=flat&label=Agent&link=https%3A%2F%2Fscrapling.readthedocs.io%2Fzh-cn%2Flatest%2Fai%2Fagent-skill.html"></a>
    <a href="https://clawhub.ai/D4Vinci/scrapling-official" alt="OpenClaw 技能">
        <img alt="OpenClaw 技能" src="https://img.shields.io/badge/Clawhub-darkred?style=flat&label=OpenClaw&link=https%3A%2F%2Fclawhub.ai%2FD4Vinci%2Fscrapling-official"></a>
    <br/>
    <a href="https://discord.gg/EMgGbDceNQ" alt="Discord" target="_blank">
      <img alt="Discord" src="https://img.shields.io/discord/1360786381042880532?style=social&logo=discord&link=https%3A%2F%2Fdiscord.gg%2FEMgGbDceNQ">
    </a>
    <a href="https://x.com/Scrapling_dev" alt="X (原 Twitter)">
      <img alt="X (原 Twitter) 关注" src="https://img.shields.io/twitter/follow/Scrapling_dev?style=social&logo=x&link=https%3A%2F%2Fx.com%2FScrapling_dev">
    </a>
    <br/>
    <a href="https://pypi.org/project/scrapling/" alt="支持的 Python 版本">
        <img alt="支持的 Python 版本" src="https://img.shields.io/pypi/pyversions/scrapling.svg"></a>
</p>

<p align="center">
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/parsing/selection.html"><strong>选择方法</strong></a>
    &middot;
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/fetching/choosing.html"><strong>选择抓取器</strong></a>
    &middot;
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/spiders/architecture.html"><strong>爬虫</strong></a>
    &middot;
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/spiders/proxy-blocking.html"><strong>代理轮换</strong></a>
    &middot;
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/cli/overview.html"><strong>命令行工具</strong></a>
    &middot;
    <a href="https://scrapling.readthedocs.io/zh-cn/latest/ai/mcp-server.html"><strong>MCP</strong></a>
</p>

Scrapling 是一个 Python 网页抓取框架。它将快速 HTTP 请求、隐身浏览器、页面解析和并发爬取整合在一个库中。

抓取静态页面、运行 JavaScript、操作网站，并从网站的 API 中提取数据。构建爬虫时，可以复用会话、轮换代理、自动重试、暂停和恢复任务，还能直接导出数据。

可以在 Python 和终端中使用 Scrapling，也可以通过 MCP 服务器和 Agent Skill 让 AI 智能体使用它。从提取几个字段到将整个网站保存为整洁的 Markdown 文件，Scrapling 都能完成。

## 用 Scrapling 能做什么

- **[获取和操作页面](https://scrapling.readthedocs.io/zh-cn/latest/fetching/choosing.html)**：快速 HTTP 请求、隐身浏览器、JavaScript 渲染、处理 Cloudflare Turnstile 和 Interstitial、持久会话，以及记录后台 API 响应。
- **[解析页面和提取数据](https://scrapling.readthedocs.io/zh-cn/latest/parsing/selection.html)**：使用 CSS、XPath、文本和正则表达式搜索，跟踪页面变化后的元素，查找相似元素，并输出整洁的 Markdown。
- **[爬取和导出](https://scrapling.readthedocs.io/zh-cn/latest/spiders/getting-started.html)**：并发爬虫、代理轮换、重试、AutoThrottle、暂停和恢复、流式输出、现成的模板，以及 JSON、JSONL、CSV 和 XML 导出。
- **[使用 AI 或终端抓取](https://scrapling.readthedocs.io/zh-cn/latest/ai/mcp-server.html)**：供 AI 智能体浏览网页和提取数据的 MCP 服务器、Agent Skill、CLI 命令和交互式 Shell。

从单个页面开始：

```python
from scrapling.fetchers import Fetcher

page = Fetcher.get('https://quotes.toscrape.com/')
quotes = page.css('.quote .text::text').getall()
print(quotes)
```

也可以用 Spider 抓取更多页面：

```python
from scrapling.spiders import Spider, Response

class QuotesSpider(Spider):
    name = "quotes"
    start_urls = ["https://quotes.toscrape.com/"]

    async def parse(self, response: Response):
        for quote in response.css('.quote'):
            yield {
                "text": quote.css('.text::text').get(),
                "author": quote.css('.author::text').get(),
            }

result = QuotesSpider().start()
print(len(result.items))
result.items.to_json("quotes.json")
```

输出 `10`，并将名言和作者保存到 `quotes.json`。

## 核心特性

### 爬虫 — 完整的爬取框架

- 🕷️ **类 Scrapy 的 Spider API**：使用 `start_urls`、异步 `parse` 回调和 `Request` / `Response` 对象定义爬虫。
- ⚡ **并发爬取**：可配置并发请求数、每个域名的并发上限和下载间隔。
- 🔄 **多会话支持**：在单个爬虫中统一使用 HTTP 请求和隐身无头浏览器，通过会话 ID 路由请求。
- 💾 **暂停与恢复**：使用 `crawldir` 保存待处理请求和已访问 URL。按 Ctrl+C 安全暂停，再用同一目录启动即可继续。
- 📡 **流式输出**：通过 `async for item in spider.stream()` 实时接收数据项和统计信息，适合 UI、数据管道和长时间任务。
- 🛡️ **被拦截请求检测**：自动检测并重试被拦截的请求，也支持自定义处理逻辑。
- 🚦 **AutoThrottle**：根据网站响应速度自动调整每个域名的请求间隔；被限流时加倍等待或遵守 `Retry-After`，之后逐步恢复。
- 🤖 **遵守 robots.txt**：启用 `robots_txt_obey` 即可遵守 `Disallow`、`Crawl-delay` 和 `Request-rate`，规则按域名缓存。
- 🧪 **开发模式**：首次运行将响应缓存到磁盘，之后直接复用，修改 `parse()` 时无需重复请求服务器。
- 🧩 **现成的爬虫模板**：`CrawlSpider` 按规则跟踪链接，`SitemapSpider` 从 sitemap / robots.txt 开始，`XMLFeedSpider` / `CSVFeedSpider` 读取订阅源，`ShopifySpider` 采集公开 Shopify 商品（每个变体一条数据）。
- 🔗 **链接提取**：`LinkExtractor` 支持允许/排除模式、域名过滤、扩展名过滤、CSS/XPath 范围限定和 URL 规范化。
- 📦 **内置导出**：使用钩子和自定义处理流程，或内置的 `to_json()`、`to_jsonl()`、`to_csv()`、`to_xml()` 导出。

### 使用会话获取页面

- **HTTP 请求**：使用 `Fetcher` 发送快速、隐蔽的 HTTP 请求，支持模拟浏览器 TLS 指纹、请求头和 HTTP/3。
- **动态加载**：使用 `StealthyFetcher` 的完整浏览器自动化功能抓取动态网站，支持 Playwright 的 Chromium 和 Google Chrome。
- **反机器人绕过**：`StealthyFetcher` 隐藏自动化特征并模拟浏览器指纹，可自动处理多种 Cloudflare Turnstile 和 Interstitial 验证。
- **会话管理**：`FetcherSession` 和 `StealthySession` 可在多次请求之间保留 Cookie 和状态。
- **代理轮换**：`ProxyRotator` 支持在所有会话类型中按顺序或自定义规则切换代理，也可为单次请求指定代理。
- **拦截域名和广告**：拦截指定域名及其子域名，或启用浏览器抓取器的广告拦截（内置约 3,500 个已知广告/跟踪域名）。
- **防止 DNS 泄漏**：可选 DNS-over-HTTPS，通过 Cloudflare DoH 发送查询，避免使用代理时泄漏 DNS。
- **远程浏览器**：通过 CDP 和 `cdp_url` 连接已运行的浏览器；也可用环境变量 `SCRAPLING_EXECUTABLE_PATH` 指定自定义 Chromium。
- **记录后台 API 响应**：在浏览器会话中启用 `record_requests=True`，再用 `session.network.search(limit=None)` 搜索已保存的响应。
- **异步支持**：所有抓取器都支持异步，并提供专用异步会话类。

### 解析页面和提取数据

- 🔄 **重新定位元素**：网站结构改变后，使用相似度算法重新找到元素。
- 🎯 **灵活选择**：支持 CSS、XPath、过滤器、文本和正则表达式搜索。
- 🔍 **相似元素**：自动查找与已选元素相似的元素。

### AI 功能

- 🤖 **MCP 服务器**：让 Claude、Cursor 等 AI 助手和智能体通过 Scrapling 提取数据。支持 HTTP 请求、浏览器操作、截图、保存的登录状态和后台 API 响应，内置广告拦截、提示词注入防护和 IP 检查，并支持 CDP 远程浏览器与带认证的 HTTP 传输。
- 🧠 **Agent Skill**：可安装的 [Agent Skill](https://scrapling.readthedocs.io/zh-cn/latest/ai/agent-skill.html)，帮助编程智能体了解当前 API 并写出正确代码。
- 📚 **用于 RAG 的 Markdown**：用一行代码 `page.markdown()` 将页面转成干净的 Markdown，或用 `ContentSpider` 模板把整个网站保存为 Markdown 语料。

### 高性能且经受过实战检验

- 🚀 **速度快**：经过优化，性能超过大多数 Python 网页抓取库。
- 🔋 **内存占用低**：使用优化的数据结构和按需加载。
- ⚡ **快速 JSON 序列化**：速度是标准库的 10 倍。
- 🏗️ **经过实战检验**：92% 测试覆盖率、完整类型注解，过去一年中数百人每天用它提取数据。

### 开发者 / 网页抓取者友好的体验

- 🎯 **交互式 Shell**：可选的 IPython Shell，内置 Scrapling、快捷命令和工具。
- 🚀 **命令行使用**：无需写代码即可提取 URL 内容。
- 🛠️ **DOM 导航**：访问父元素、兄弟元素和子元素。
- 🧬 **文本处理**：支持正则表达式、文本清理和优化的字符串操作。
- 📝 **生成选择器**：为任意元素生成可靠的 CSS 和 XPath 选择器。
- 🔌 **熟悉的 API**：与 Scrapy 和 BeautifulSoup 相似，并支持 Scrapy / Parsel 的伪元素。
- 🤝 **直接集成 Scrapy**：给回调加上 `scrapling_response` 装饰器，即可用 Scrapling 解析器处理已有的 Scrapy 响应。
- 📘 **完整类型注解**：帮助编辑器检查和补全代码，每次修改都会用 PyRight 和 MyPy 检查。
- 🔋 **现成的 Docker 镜像**：每次发版自动构建并发布包含所有浏览器的镜像。

## 安装

Scrapling 需要 Python 3.10 或更高版本：

```bash
pip install scrapling
```

> [!IMPORTANT]
> 这个命令只安装解析器及其依赖，不包含抓取器或命令行工具。仅安装这些依赖后，从 `scrapling.fetchers` 或 `scrapling.spiders` 导入会出现 `ModuleNotFoundError`。要使用抓取器或爬虫，请先安装抓取器的依赖。

### 使用 AI 智能体配置 Scrapling

将以下提示词粘贴到 Claude Code、Codex、Hermes、Openclaw 或任何可以使用 Shell 的智能体中：

```text
请从 https://pypi.org/project/scrapling/ 将 scrapling[ai] 安装到当前项目的虚拟环境中。
运行 `scrapling install` 以启用浏览器支持。

下载官方技能 ZIP 文件，并将其解压到当前智能体的技能目录中。
https://github.com/D4Vinci/Scrapling/raw/refs/heads/main/agent-skill/Scrapling-Skill.zip

在当前智能体的 MCP 设置中填入此虚拟环境中 scrapling-mcp 的完整路径。
调用 Scrapling 的 list_sessions 工具检查连接。请告诉我检查结果。
如果需要重启应用，请提醒我。
```

智能体会安装 Scrapling 及其 Agent Skill 和 MCP 服务器。

### 可选依赖

1. 要使用抓取器、相关类或扩展功能，请先安装抓取器和浏览器依赖：

    ```bash
    pip install "scrapling[fetchers]"

    scrapling install           # 正常安装
    scrapling install --force   # 强制重新安装
    ```

    这会下载所有浏览器、所需系统依赖以及修改浏览器指纹的工具。

    也可以在 Python 代码中安装：

    ```python
    from scrapling.cli import install

    install([], standalone_mode=False)            # 正常安装
    install(["--force"], standalone_mode=False)    # 强制重新安装
    ```

2. 扩展功能：
   - 安装 MCP 服务器：

     ```bash
     pip install "scrapling[ai]"
     ```

   - 安装构建 RAG 系统所需的依赖：

     ```bash
     pip install "scrapling[rag]"
     ```

   - 安装交互式 Shell 和 `extract` 命令：

     ```bash
     pip install "scrapling[shell]"
     ```

   - 安装所有功能：

     ```bash
     pip install "scrapling[all]"
     ```

   要使用浏览器抓取器，请运行 `scrapling install`。HTTP 请求不需要安装浏览器。

### Docker

也可以从 DockerHub 下载包含所有扩展功能和浏览器的镜像：

```bash
docker pull pyd4vinci/scrapling
```

或从 GitHub 容器仓库下载：

```bash
docker pull ghcr.io/d4vinci/scrapling:latest
```

镜像基于仓库主分支构建，由 GitHub Actions 自动发布。

## 快速入门

### 基本用法

使用会话发送 HTTP 请求：

```python
from scrapling.fetchers import Fetcher, FetcherSession

with FetcherSession(impersonate='chrome') as session:  # 模拟最新版 Chrome 的 TLS 指纹
    page = session.get('https://quotes.toscrape.com/', stealthy_headers=True)
    quotes = page.css('.quote .text::text').getall()

# 或使用一次性请求
page = Fetcher.get('https://quotes.toscrape.com/')
quotes = page.css('.quote .text::text').getall()
```

隐身模式：

```python
from scrapling.fetchers import StealthyFetcher, StealthySession

with StealthySession(headless=True, solve_cloudflare=True) as session:  # 保持浏览器打开直到完成
    page = session.fetch('https://nopecha.com/demo/cloudflare', google_search=False)
    data = page.css('#padded_content a').getall()

# 或使用一次性请求，为此请求打开浏览器，完成后关闭
page = StealthyFetcher.fetch('https://nopecha.com/demo/cloudflare', solve_cloudflare=True)
data = page.css('#padded_content a').getall()
```

完整的浏览器自动化：

```python
from scrapling.fetchers import StealthyFetcher, StealthySession

with StealthySession(headless=True, disable_resources=False, network_idle=True) as session:
    page = session.fetch('https://quotes.toscrape.com/', load_dom=False)
    data = page.xpath('//span[@class="text"]/text()').getall()  # 支持 XPath

# 或使用一次性请求
page = StealthyFetcher.fetch('https://quotes.toscrape.com/')
data = page.css('.quote .text::text').getall()
```

> [!NOTE]
> v0.5 已移除 `DynamicFetcher` / `DynamicSession`，浏览器抓取统一使用 `StealthyFetcher` / `StealthySession`。远程 CDP 连接请使用 `RemoteSession` / `AsyncRemoteSession`。

### Spider

构建支持并发请求、多种会话、暂停和恢复的完整爬虫：

```python
from scrapling.spiders import Spider, Response

class QuotesSpider(Spider):
    name = "quotes"
    start_urls = ["https://quotes.toscrape.com/"]
    concurrent_requests = 10

    async def parse(self, response: Response):
        for quote in response.css('.quote'):
            yield {
                "text": quote.css('.text::text').get(),
                "author": quote.css('.author::text').get(),
            }

        next_page = response.css('.next a')
        if next_page:
            yield response.follow(next_page[0].attrib['href'])

result = QuotesSpider().start()
print(f"抓取了 {len(result.items)} 条引言")
result.items.to_json("quotes.json")
```

在同一个 Spider 中使用多种会话：

```python
from scrapling.spiders import Spider, Request, Response
from scrapling.fetchers import FetcherSession, AsyncStealthySession

class MultiSessionSpider(Spider):
    name = "multi"
    start_urls = ["https://example.com/"]

    def configure_sessions(self, manager):
        manager.add("fast", FetcherSession(impersonate="chrome"))
        manager.add("stealth", AsyncStealthySession(headless=True), lazy=True)

    async def parse(self, response: Response):
        for link in response.css('a::attr(href)').getall():
            # 将受保护的页面路由到隐身会话
            if "protected" in link:
                yield Request(link, sid="stealth")
            else:
                yield Request(link, sid="fast", callback=self.parse)
```

保存进度，暂停和恢复长时间运行的任务：

```python
QuotesSpider(crawldir="./crawl_data").start()
```

设置 `crawldir` 后，按 Ctrl+C 保存待处理请求和已访问 URL；使用同一个 `crawldir` 重启即可继续。提取的数据请单独保存。

也可以使用现成的模板，例如获取整个 Shopify 商店的商品目录：

```python
from scrapling.spiders import ShopifySpider

class MyStore(ShopifySpider):
    target_website = "example.com"

result = MyStore().start()  # 店铺中的所有商品，每个变体一条记录
```

### 高级解析与导航

```python
from scrapling.fetchers import Fetcher

# 丰富的元素选择和导航
page = Fetcher.get('https://quotes.toscrape.com/')

# 使用多种选择方法获取元素
quotes = page.css('.quote')                                        # CSS 选择器
quotes = page.xpath('//div[@class="quote"]')                       # XPath
quotes = page.find_all('div', {'class': 'quote'})                  # BeautifulSoup 风格
quotes = page.find_all('div', class_='quote')                      # 等同写法
quotes = page.find_by_text('Albert Einstein', first_match=False)   # 按文本查找
quotes = page.find_by_regex(r'^The world', first_match=False)      # 正则查找

# 高级导航
quote_text = page.css('.quote')[0].css('.text::text').get()
quote_texts = page.css('.quote').css('.text::text').getall()       # 链式选择器
first_quote = page.css('.quote')[0]
author = first_quote.css('.author::text').get()
next_quote = first_quote.next                                      # 下一个兄弟元素
parent_container = first_quote.parent                              # 父元素

# 元素关系和相似性
similar_elements = first_quote.find_similar()
below_elements = first_quote.below_elements                        # 属性
```

也可以直接使用解析器，无需先获取网页：

```python
from scrapling.parser import Selector

page = Selector("<html>...</html>")
```

用法完全相同。

### 异步会话示例

```python
import asyncio
from scrapling.fetchers import FetcherSession, AsyncStealthySession

async def main():
    async with FetcherSession(http3=True) as http_session:
        page1 = await http_session.get('https://quotes.toscrape.com/')
        page2 = await http_session.get('https://quotes.toscrape.com/page/2/', impersonate='chrome')
        print(len(page1.css('.quote')), len(page2.css('.quote')))

    async with AsyncStealthySession(max_pages=2) as browser_session:
        urls = ['https://quotes.toscrape.com/js/', 'https://quotes.toscrape.com/js/page/2/']
        pages = await asyncio.gather(*(browser_session.fetch(url, wait_selector='.quote') for url in urls))
        print([len(page.css('.quote')) for page in pages])

asyncio.run(main())
```

### 远程浏览器会话

通过 CDP 连接已运行的 Chromium：

```python
from scrapling.fetchers import RemoteSession

with RemoteSession(cdp_url="http://localhost:9222") as session:
    page = session.fetch("https://example.com")
    print(page.css("h1::text").get())

# 复用已有上下文和登录状态
with RemoteSession(cdp_url="http://localhost:9222", new_context=False) as session:
    page = session.fetch("https://example.com/account")
```

本地自定义 Chromium 路径通过环境变量指定：

```bash
export SCRAPLING_EXECUTABLE_PATH="/path/to/chromium"
```

## 命令行工具与交互式 Shell

```bash
pip install "scrapling[shell]"
scrapling shell
```

无需写代码即可将页面提取到文件。使用 `--css-selector` 选择内容，或用 `--ai-targeted` 选择并清理 `body` 内容。`.txt` 输出文本、`.md` 输出 Markdown、`.html` 输出 HTML：

```bash
scrapling extract get 'https://quotes.toscrape.com/' quotes.md
scrapling extract get 'https://quotes.toscrape.com/' quotes.txt --css-selector '.quote' --impersonate 'chrome'
scrapling extract fetch 'https://quotes.toscrape.com/js/' quotes.md --css-selector '.quote' --wait-selector '.quote' --no-headless
scrapling extract fetch 'https://nopecha.com/demo/cloudflare' captchas.html --css-selector '#padded_content a' --solve-cloudflare
```

> [!NOTE]
> MCP 服务器、Agent Skill 和更多功能请查看[完整文档](https://scrapling.readthedocs.io/zh-cn/latest/)。

## MCP 服务器

```bash
pip install "scrapling[ai]"

# 启动 MCP 服务器（stdio）
scrapling-mcp

# 或等效命令
scrapling mcp

# 以 HTTP 方式运行
scrapling-mcp --http --host 0.0.0.0 --port 8000
```

MCP 配置示例：

```json
{
  "mcpServers": {
    "scrapling": {
      "command": "/path/to/.venv/bin/scrapling-mcp"
    }
  }
}
```

也可以安装 Agent Skill：

```bash
npx skills add D4Vinci/Scrapling --skill scrapling-official
```

## 性能基准

Scrapling 的速度也很出色。下面对比它的解析器和其他常用库的最新版本。

### 文本提取速度（5,000 个嵌套元素）

| # | 库 | 时间（毫秒） | 相对 Scrapling |
|---|:---:|:---:|:---:|
| 1 | Scrapling | 1.99 | 1.0x |
| 2 | Parsel/Scrapy | 2.06 | 1.035 |
| 3 | 原生 Lxml | 2.56 | 1.286 |
| 4 | PyQuery | 23.98 | ~12x |
| 5 | Selectolax | 197.02 | ~99x |
| 6 | MechanicalSoup | 1545.15 | ~776.5x |
| 7 | BS4 + Lxml | 1562.1 | ~785.0x |
| 8 | BS4 + html5lib | 3412.73 | ~1714.9x |

### 相似元素和文本搜索

| 库 | 时间（毫秒） | 相对 Scrapling |
|---|:---:|:---:|
| Scrapling | 2.3 | 1.0x |
| AutoScraper | 12.58 | 5.47x |

> 每项结果都是至少 100 次运行的平均值。测试方法见 [benchmarks.py](https://github.com/D4Vinci/Scrapling/blob/main/benchmarks.py)。

## 贡献

欢迎参与项目！开始前请阅读[贡献指南](https://github.com/D4Vinci/Scrapling/blob/main/CONTRIBUTING.md)。

## 免责声明

> [!CAUTION]
> 本库仅用于学习和研究。使用本库即表示同意遵守当地和国际上的数据抓取及隐私法律。作者和贡献者不对软件被滥用承担责任。请遵守网站的服务条款和 robots.txt 文件。

## 🎓 引用

如果在研究中使用本库，请按以下格式引用：

```text
  @misc{scrapling,
    author = {Karim Shoair},
    title = {Scrapling},
    year = {2024},
    url = {https://github.com/D4Vinci/Scrapling},
    note = {A Python Web Scraping framework for everything from a single request to a full-scale crawl!}
  }
```

## 许可证

本项目使用 BSD-3-Clause 许可证。

## 致谢

本项目包含改编自以下项目的代码：

- Parsel（BSD 许可证）— 用于 [translator](https://github.com/D4Vinci/Scrapling/blob/main/scrapling/core/translator.py) 子模块

---
<div align="center"><small>由 Karim Shoair 用 ❤️ 设计和制作。</small></div><br>
