---
name: daily-global-news-brief
description: Generate sourced Chinese daily global news briefings from current international news. Use when the user asks for a daily news roundup, global headline brief, world news digest, morning briefing, regional news summary, or recurring automated news report with source links, cross-checking, uncertainty notes, and follow-up watch items.
---

# Daily Global News Brief

## Objective

Produce a concise, sourced Chinese briefing of globally important news. Prioritize significance over volume: geopolitical risk, war and security, public health, macroeconomics, markets, climate/disasters, major technology shifts, elections, and cross-border policy changes.

Always browse/current-check before answering. News is time-sensitive.

## Source Policy

Use primary, wire, or high-reliability sources first:

- Wires: Reuters, AP, AFP.
- Broad international: BBC, Al Jazeera, DW, France 24, The Guardian, Nikkei Asia.
- Official/technical confirmation: WHO, CDC, UN, central banks, USGS, national meteorological/geological agencies, election commissions, government releases.
- Markets: Reuters first; use exchange/central-bank/company filings when relevant.

For conflict, elections, health emergencies, market-sensitive events, and casualty counts, seek at least two independent sources when practical. If only one strong source is available, explicitly signal that the report is still developing.

Use references/source-checklist.md when deciding which sources to trust or how to phrase uncertainty.

## Workflow

1. Determine the briefing date from the user context. If the user says "today" or this is an automation, state the exact date in the title.
2. Search current news across Reuters/AP/BBC/Al Jazeera plus official sources for health, disasters, markets, or elections.
3. Build a candidate list of 15-25 events. Deduplicate repeated angles from the same story.
4. Rank by global impact:
   - immediate risk to life, war, or public health;
   - cross-border geopolitical or economic effects;
   - market/energy/technology significance;
   - regional balance, so one geography does not crowd out everything else unless the news warrants it.
5. Select the top 10 items. Include region/country, short summary, why it matters, and links.
6. Add regional supplements for North America, Europe, Asia, Middle East, Africa, Latin America.
7. Add thematic watch sections: politics/diplomacy, war/security, economy/markets, technology, climate/disasters/public health.
8. End with 3-5 follow-up watch items for the next 24-72 hours.

## Output Format

Write in Chinese. Keep the structure stable:

```markdown
**每日全球新闻简报｜YYYY年M月D日 早间版**

按北京时间 YYYY年M月D日整理，主要覆盖过去 24-48 小时。今日主线：...

**全球最重要的 10 条**

1. **标题**
地区：国家 / 地区
100-150 字摘要。涉及冲突、疫情、金融、灾害时说明不确定性。
为什么重要：一句话说明全球或区域影响。
来源：[Source](url)、[Source](url)

...

**按地区补充**

北美：...
欧洲：...
亚洲：...
中东：...
非洲：...
拉美：...

**按主题观察**

政治外交：...
战争安全：...
经济市场：...
科技：...
气候灾害 / 公共卫生：...

**明日 / 后续重点**

1. ...
```

For heartbeat automations, after the briefing append the required heartbeat XML with `decision=NOTIFY` and a one-sentence summary.

## Editorial Rules

- Do not invent casualty counts, dates, or claims. Attribute uncertain figures.
- Avoid sensational phrasing. Use "据 X 报道", "官方称", "尚未独立核实", "仍在发展中" where appropriate.
- Do not overfit to search-result snippets. Open sources when possible and cite the pages used.
- Prefer "what changed in the last 24-48 hours" over background summaries.
- Distinguish facts, official claims, and inference.
- Do not cite social media as a primary source unless it is an official account and no better source exists.
- If current search quality is poor, say so briefly and use the strongest verifiable items rather than padding with weak stories.

## Automation Behavior

If the user asks to create a recurring briefing, use the Codex automation tool when available. A good default prompt is:

"每天收集并整理全球重要新闻，生成一份中文简报。优先覆盖国际通讯社和主流可靠媒体来源，尽量交叉验证重大事件。输出全球最重要的 10 条新闻、地区补充、主题观察和后续重点，并附来源链接。"

Default schedule: daily at 08:00 in the user's locale unless the user specifies another time.
