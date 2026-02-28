---
name: kpi-analytics
description: >
  This skill should be used when the user asks for "campaign performance",
  "KPI report", "weekly report", "how is my campaign doing", "ROAS",
  "conversion rate", "market penetration", "campaign analytics",
  "what are my metrics", or needs any performance analysis or reporting
  for active or completed campaigns. Also trigger on "reporte semanal",
  "cómo va la campaña", "métricas", "rendimiento", or "análisis de resultados".
version: 0.1.0
---

# KPI Analytics — Campaign Performance & Reporting

Track, analyze, and report on marketing campaign performance. Generate weekly monitoring reports and comprehensive post-campaign analyses.

## KPI Framework by Campaign Type

### Awareness Campaigns (Seed, Intrigue, Educational)
| KPI | Target Range | Formula |
|-----|-------------|---------|
| Reach | 5,000-50,000 | Unique users who saw content |
| Impressions | 10,000-100,000 | Total views |
| CPM | $3-10 | Cost per 1,000 impressions |
| Frequency | 1.5-3.0 | Average times each person saw ad |
| Brand Recall Lift | >5% | Estimated ad recall |

### Engagement Campaigns (Community, Testimonial, Retention)
| KPI | Target Range | Formula |
|-----|-------------|---------|
| Engagement Rate | 3-8% | (Likes+Comments+Shares) / Reach |
| Video View Rate | 15-30% | ThruPlays / Impressions |
| Post Saves | 50-500 | Users who saved the post |
| Profile Visits | 100-1,000 | Visits to profile from ad |
| Click-Through Rate | 1-3% | Clicks / Impressions |

### Lead Generation Campaigns
| KPI | Target Range | Formula |
|-----|-------------|---------|
| Leads Generated | 50-500 | Form submissions |
| Cost Per Lead (CPL) | $2-15 | Spend / Leads |
| Lead Quality Score | 60-80% | Qualified / Total leads |
| Conversion Rate | 5-15% | Leads / Clicks |
| Email List Growth | +5-20% | New subscribers / Previous total |

### Sales/Conversion Campaigns
| KPI | Target Range | Formula |
|-----|-------------|---------|
| Conversions | 10-100 | Completed purchases/bookings |
| Cost Per Acquisition (CPA) | $10-50 | Spend / Conversions |
| ROAS | 2x-8x | Revenue / Ad Spend |
| Conversion Rate | 2-8% | Conversions / Clicks |
| Average Order Value | $30-150 | Revenue / Conversions |
| Revenue | Variable | Total sales attributed |

### WhatsApp Campaigns
| KPI | Target Range | Formula |
|-----|-------------|---------|
| Messages Initiated | 50-500 | Click-to-WhatsApp conversations |
| Cost Per Conversation | $1-5 | Spend / Conversations started |
| Response Rate | 60-90% | Replied / Messages sent |
| Booking Rate | 10-30% | Bookings / Conversations |

## Weekly Report Template

Generate weekly reports in this structure (save as Markdown):

```markdown
# Campaign Weekly Report: {campaign_title}
**Week:** {week_number} | **Period:** {start_date} — {end_date}
**Status:** {status} | **Days Remaining:** {days_left}

## Executive Summary
{2-3 sentences on overall performance}

## Key Metrics This Week
| Metric | This Week | Last Week | Change | Target | Status |
|--------|-----------|-----------|--------|--------|--------|

## Budget Tracker
| Item | Planned | Spent | Remaining | Pace |
|------|---------|-------|-----------|------|

## Channel Performance
### Facebook
### Instagram
### WhatsApp

## Top Performing Content
{List top 3 assets by engagement/conversion}

## Insights & Recommendations
{3-5 actionable insights based on data}

## Next Week Plan
{Planned optimizations and actions}
```

## Post-Campaign Report Template

Generate final reports with this structure:

```markdown
# Campaign Final Report: {campaign_title}
**Type:** {campaign_type} | **Duration:** {start} — {end}
**Total Budget:** {budget} | **Total Spent:** {spent}

## Campaign Objective
{Original goal and target KPIs}

## Results Summary
{Overall performance vs targets}

## Detailed Performance
### By Channel
### By Audience Segment
### By Creative Asset
### By Week (trend analysis)

## ROI Analysis
{ROAS calculation, cost efficiency analysis}

## Audience Insights
{What we learned about our audience}

## Creative Insights
{Which visuals/copy performed best and why}

## Market Penetration Analysis
{Reach within target market, new audience discovered}

## Recommendations for Next Campaign
{5-7 specific, actionable recommendations}

## Appendix: Raw Data
{Link to Google Sheet with full data export}
```

## Google Sheets Integration

For live KPI dashboards, create a Google Sheet with these tabs:

1. **Dashboard** — Summary metrics with conditional formatting
2. **Daily Data** — Raw daily metrics import
3. **Weekly Trends** — Week-over-week comparisons
4. **Channel Breakdown** — Performance by platform
5. **Asset Performance** — Metrics per creative asset
6. **Budget Tracker** — Spend vs plan

## Market Penetration Formula

```
Market Penetration Rate = (Current Customers / Total Addressable Market) × 100

For local yoga studios:
- TAM = Local population within 10km × Yoga interest rate (~3-5%)
- Current Customers = Active students in last 90 days
- Penetration Target = Varies by maturity (new: 1-3%, established: 5-15%)
```

## Scheduled Reporting

Configure weekly reports as scheduled tasks:
- **Weekly KPI Report** — Every Monday morning, pull Meta data and generate report
- **Campaign End Report** — Triggered when campaign end date passes
- **Monthly Market Review** — First of month, comprehensive analysis

## References

See `references/kpi-formulas.md` for detailed calculation methods.
See `examples/sample-report.md` for a completed report example.
