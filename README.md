# claude-skill-companies-using-paylocity

A Claude / agent skill that discovers companies hiring on Paylocity via the [Apify Paylocity Jobs API](https://apify.com/johnvc/paylocity-jobs-api?fpr=9n7kx3&fp_sid=skillrepo) Actor in discovery mode. One row per company: name, board GUID, board URL, live open-jobs count, locations, departments. For sales prospecting, market maps, and sourcing. No API key, billed per company row, MCP-ready.

## Install

```
npx skills add johnisanerd/claude-skill-companies-using-paylocity
```

The skill lives in [`apify-companies-using-paylocity/`](./apify-companies-using-paylocity). See its `SKILL.md` for the workflow, inputs, and cost guardrails. To pull the actual job postings from a discovered board, see the companion [claude-skill-paylocity-jobs-api](https://github.com/johnisanerd/claude-skill-paylocity-jobs-api).
