Case Study 02: Automated Discovery & Relevance Ranking

Note: Company name, data sources, and internal roadmap details are anonymized as the platform is currently in active 0-to-1 build.

1. The User Problem

In a search-and-matching platform, users lose trust quickly when listings feel stale, incomplete, or poorly matched to their intent. Relying solely on manual uploads left coverage gaps and slowed down early discovery.

2. Goal & Constraints

• Goal: Expand listing coverage automatically while ensuring surfaced recommendations feel relevant rather than noisy.
• Constraints: External sources vary wildly in formatting, freshness, and completeness—so raw ingestion without filtering would degrade the user experience.

3. My Role & Execution

• Ingestion & Normalization Rules: Defined required minimum fields, deduplication logic, and expiration checks so stale or broken entries never reach users.
• Recommendation & Ranking Criteria: Partnered with engineering to scope weighting rules based on user profile signals, freshness, and completeness.
• Quality Guardrails: Built a lightweight review checklist to catch misclassified entries and refine filtering thresholds as new sources were added.

4. Key Takeaways

• Automated discovery only helps retention when paired with strict quality filters—fewer, cleaner matches outperform a noisy feed.
• Scoping deduplication and expiry rules up front prevents technical debt as ingestion scales.
