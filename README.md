# FactoryEdge Nexus Planner

**One late delivery. Multiple production jobs. Know exactly where the risk lies.**

FactoryEdge Nexus Planner brings AI-powered material requirements planning (MRP) into Claude, turning complex supply and demand relationships into clear, actionable manufacturing intelligence.

**[Discover FactoryEdge Nexus — Request a Demo](https://www.factoryedge.com/integrations/claude/?utm_source=github&utm_medium=referral&utm_campaign=claude_marketplace&utm_content=nexus_planner_readme)**

A supplier moves delivery from Tuesday to Friday. Two production jobs need the same component on Wednesday. One has enough inventory. The other is six parts short, putting a customer commitment at risk.

Nexus Planner brings that distinction into focus.

- Pinpoint material shortages and the dates they matter.
- Trace purchase orders through production to customer commitments.
- Identify which jobs have sufficient material and which need attention.
- Understand how supplier delays affect projected availability.
- Get a focused planning brief with supporting data and a practical next step.

**Know what matters. Act sooner. Protect your delivery commitments.**

Connect FactoryEdge Nexus and put your material plan to work in Claude.

*Requires an authorized Nexus connection. Analysis is read-only and based on your published material plan. Planner cannot modify orders, reallocate inventory or reschedule production.*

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

The [MIT license](LICENSE) covers the planner instructions, reference material, README and configuration files. The FactoryEdge gear logo is excluded from the MIT license. No rights to company data or trademarks are included. Access to the hosted Nexus service requires a separate account.
