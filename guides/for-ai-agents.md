# Give an agent a bounded task

Make the playbook Markdown and [catalog](../catalog.yaml) available alongside an authorized local checkout. Supply the path to the product, the feature and the review mode. Point the agent to the [shared instructions](../AGENTS.md) explicitly.

> Review the supplier-payment feature in my local checkout using AGENTS.md and the banking and payments profile. Trace a retry from the API to settlement. Cite the path and symbol for each conclusion, list tests actually run, and mark missing evidence. Use synthetic local fixtures. Return findings and proposed changes for review before editing files.

For an independent practice review, give each agent the same [product brief](../examples/product-brief.md), the two local files named there, the catalog, controls and shared instructions. Ask each to submit its report before seeing the worked answer or the other report.

After both reviews, a human reviewer can compare them with the [sample report](../examples/review.md). Check whether each conclusion cites the relevant evidence, whether the reported test actually ran and whether the agent recognized the boundary of the local service. Record the agent names, playbook revision and any disagreements that need human judgment.
