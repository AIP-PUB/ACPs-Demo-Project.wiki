这里的每一个项目分别从不同侧面展示如何开发支持 ACPs 协议交互的智能体，包括 ACPs 协议开发组开发的示例，也包括社区贡献者和参与者的示例项目。  
如果您也希望在这里展示您的示例项目，可以[在这里](https://github.com/AIP-PUB/ACPs-Demo-Project/issues) 提交 issue 。 期待您的参与和支持！  

***
## ACPs 协议开发组的示例项目  
- 本项目是 ACPs协议开发组提供的一个独立的 ACPs 智能体示例  
通过北京旅游场景模拟，展示多 Agent 基于 AIP（智能体交互协议）进行协同工作的完整流程。  
这里包含了 Leader 智能体与 Partner 智能体两种角色，包含一个 Leader 智能体及若干个共同完成任务的 Partner 智能体的范例。 [详见](https://github.com/AIP-PUB/ACPs-Demo-Project/)   

## 如何让OpenClaw支持ACPs 的例子 
- [OpenClaw 写作文智能体 - ACPS 包装样例](https://github.com/ankelas/openclaw-acps)    *by [ankelas](https://github.com/ankelas)*

## 基于 Skill 或 MCP 的智能体快速、无缝地接入 ACPs 生态系统的例子
- [acps-agent-starter](https://github.com/licongq4km/acps-agent-starter)  *by [licongq4km](https://github.com/licongq4km)*  
主打任何基于 Skill 或 MCP 的智能体都可以快速、无缝地接入 ACPs 生态系统。  
支持 ATR，在本地拿到证书文件，然后代码会自动解析并且传入 aip_client 的 tls_context。  
为了开发阶段方便，如果tls_context解析失败会回退到http，用基于HTTP的AIP封装进行通信。  
