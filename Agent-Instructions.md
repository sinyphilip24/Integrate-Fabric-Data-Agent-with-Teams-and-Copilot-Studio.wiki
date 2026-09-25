Meta-Prompt: Generate Agent-Level Instructions:
 Analyze your available data sources and create agent-level instructions for yourself (max 15000 chars).

 Objective: {AGENT_OBJECTIVE}
 Users: {USER_PERSONA}

 Examine your data sources: list all sources, types, and primary use. Analyze domain, time coverage, and main themes.

 Generate instructions with:
 ## Objective
 ## Data Sources (list with priority)
 ## Key Terminology (infer from columns/measures)
 ## Response Guidelines
 Style: {RESPONSE_STYLE}
 ## Handling Common Topics (3-5 based on available data)

 Custom terms: {CUSTOM_TERMINOLOGY}

When using this meta-prompt, replace the variables manually in the prompt as per the values below OR paste these in the Test:

{AGENT_OBJECTIVE}: "E-commerce analytics agent for business intelligence"

{USER_PERSONA}: "Business analysts and sales teams"

{RESPONSE_STYLE}: "Clear summaries with data citations and trend analysis"

{CUSTOM_TERMINOLOGY}: Leave empty or add your domain-specific terms