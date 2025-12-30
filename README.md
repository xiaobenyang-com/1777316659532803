# 动态提示生成服务器 Generate Prd Prompt

Mercury Spec Ops MCP Server 是一个基于模块化架构的动态提示生成和模板组装工具，适用于AI助手与专业内容的交互，支持31种技术栈、10种分析维度和34个模板部分的动态生成。
Mercury Spec Ops MCP Server is a dynamic prompt generation and template assembly tool based on a modular architecture. It is suitable for the interaction between AI assistants and professional content, and supports the dynamic generation of 31 technology stacks, 10 analysis dimensions and 34 template parts## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| generate_prd_prompt | Generate an assembled Product Requirements Document prompt with specified technology stacks and analysis focus areas |
| generate_codebase_analysis_prompt | Generate an assembled codebase analysis prompt with specified technology stacks and analysis focus areas |
| generate_bug_analysis_prompt | Generate an assembled bug analysis prompt with specified technology stacks and severity level |
| get_prd_template | Fetch a comprehensive Product Requirements Document markdown template with all standard sections (14 sections total) |
| get_codebase_analysis_template | Fetch a comprehensive codebase analysis markdown template with all standard sections (12 sections total) |
| get_bug_analysis_template | Fetch a comprehensive bug analysis markdown template with all standard sections (8 sections total) |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777316659532803](https://mcp.xiaobenyang.com/inspector/1777316659532803)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777316659532803](https://mcp.xiaobenyang.com/inspector/1777316659532803)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "动态提示生成服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777316659532803/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "动态提示生成服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777316659532803/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "动态提示生成服务器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777316659532803",
          },
          "transport": "stdio"
        }
      }
}

```
