# FactoryEdge Nexus Planner

Find out which job needs a late purchase line and whether a customer promise is at risk. Nexus supplies the published material plan. The planner skill helps Claude trace its allocations, check quantities and separate an uncovered requirement from a projected shipment delay.

## Connect

You need an existing Nexus account, organization approval for external AI and permission to read the relevant records. Follow the [setup guide](https://www.factoryedge.com/integrations/claude/setup/) to connect in Claude. Sign in on nexus.factoryedge.com and check the account and organization before allowing read access. Never paste passwords or access tokens into chat. If you already connected the same service, check that connection before adding another.

## Ask the planner

In a standard Claude chat, type `/`, select `nexus-planner` and ask your question. If Claude says the command is unavailable, open a new standard chat and check that the plugin is enabled. A reply from the connector alone can still answer questions without running the planner skill.

> Our PO 428, line 2, moved from Tuesday to Friday this week. Which jobs and customer orders are at risk? Show the evidence.

Replace the example with your own PO, line and date range. If the order has several matching lines, identify the one you mean. The brief should show the plan date, material deadline, shortage, linked customer demand and one next check.

The skill cannot reschedule work, contact suppliers or change orders. A material estimate cannot guarantee a ship date. Restricted records and stale plans can leave parts of the answer unknown.

## Privacy and help

Claude receives the tool inputs and authorized results used in your conversation. Review the [connector privacy notice](https://www.factoryedge.com/integrations/claude/privacy/) and follow your company's data-sharing rules. In Nexus, go to **AI Assistants → My connections** to disconnect. This stops future reads under that authorization. Prior conversations may retain results. Contact [FactoryEdge support](mailto:support@factoryedge.com) with the time and a brief description of any problem. Leave out credentials and sensitive records.

## License

The [MIT license](LICENSE) covers the planner instructions, reference material, README and configuration files. The FactoryEdge gear in `.claude-plugin/icon.png` is a brand asset excluded from the MIT license. No rights to company data or trademarks are included. Access to the hosted Nexus service requires a separate account.
