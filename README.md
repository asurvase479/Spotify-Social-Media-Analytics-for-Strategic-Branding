# 🎧 Spotify Social Media Analytics

## Project Overview
This project analyzes Spotify's social media performance across **Instagram, Twitter and YouTube** to derive data-driven insights for strategic branding and campaign optimization.

The analysis covers engagement trends, follower growth, content effectiveness, campaign ROI, hashtag performance and the relationship between ad spend and follower growth.

## Dataset
The workbook `Spotify_Analysis_project.xlsx` contains four data sheets and six analysis sheets.

| Sheet | Description |
|---|---|
| **Posts** | 300 posts (Jan 2024 – Jul 2025) with likes, shares, comments, impressions, reach, clicks, hashtags, campaign, total engagement and engagement rate |
| **Engagement Summary** | 200 weekly platform records (Jun 2024 – Sep 2025) with new followers, unfollows, total followers, ad spend, net followers, weekly growth rate and correlation |
| **Campaign Metadata** | 4 campaigns (SummerBeats, Wrapped2024, ChillVibes, IndieWave) with objective, budget, target platforms, ROI and engagement before vs. during the campaign |
| **Hashtags** | Average engagement and average clicks for each hashtag |
| **TASK 1 – TASK 6** | Pivot tables, charts and calculations for each analysis objective |

## Project Objectives
- Identify the highest performing platforms
- Evaluate content type effectiveness (Reel, Story, Text)
- Rank hashtags by engagement and clicks
- Measure campaign impact before vs. during launch
- Analyze campaign ROI (net engagement relative to budget)
- Examine follower growth and retention trends (net followers, 3-week moving average)
- Assess the correlation between Ad Spend and Follower Growth

## Key Insights

### Platform Performance
- **Twitter** has the highest average engagement rate (~9.6%) and the highest total engagement (527K) and impressions (6.1M).
- **YouTube** has the highest average engagement per post (~3,630) and the highest weekly growth rate (0.49%), with Twitter close behind (0.48%).
- **Instagram** has the lowest engagement rate (~9.1%) and the lowest weekly growth rate (0.36%).
- Net follower gains are similar across platforms: Twitter 55.5K, YouTube 55.0K and Instagram 51.0K.

### Content Performance
- **Stories** deliver the highest engagement rate (~9.6%), especially on Twitter (9.6%) and Instagram (9.6%).
- **Reels** (YouTube only) have the highest engagement per post (~3,648).
- **Text posts** have the lowest engagement per post (~3,474).

### Campaign Effectiveness
- **IndieWave** shows the largest engagement uplift (~967%), followed by **Wrapped2024** (~294%).
- **SummerBeats** (-49%) and **ChillVibes** (-26%) had lower engagement during the campaign than in the 30 days before.
- **IndieWave** has the highest ROI (2.0%), followed by ChillVibes (1.8%), Wrapped2024 (1.5%) and SummerBeats (1.4%).
- **ChillVibes** generated the most post volume (154 posts) and total engagement (552K).
- **Ad spend has no meaningful correlation with follower growth** (r ≈ -0.017).

### Hashtag Strategy
Average engagement per post by hashtag:

| Hashtag | Avg. Engagement | Avg. Clicks |
|---|---|---|
| #MusicForEveryone | 3,637 | 183 |
| #SpotifyWrapped | 3,615 | 208 (highest) |
| #DiscoverWeekly | 3,580 | 197 |
| #NowPlaying | 3,536 | 187 |
| #SoundtrackOfLife | 3,458 | 192 |

Differences between hashtags are small, so hashtag choice is a minor lever compared with campaign and content format.

## Business Recommendations
1. **Prioritize Twitter and YouTube** for engagement and follower growth; review Instagram's content mix.
2. **Use Stories and Reels** as the core formats rather than plain text posts.
3. **Allocate budget by ROI**, not by engagement volume; replicate the IndieWave approach.
4. **Do not rely on higher ad spend** to grow followers, since the correlation is effectively zero. Focus on content consistency and quality.
5. **Use #SpotifyWrapped for click-driven posts** and #MusicForEveryone for engagement-driven posts.
6. **Review underperforming campaigns** (SummerBeats, ChillVibes) for targeting, timing and creative issues.

## Tools & Technologies
- Microsoft Excel (data cleaning, formulas, pivot tables, charts)
- Statistical metrics: engagement rate, ROI, weekly growth rate, 3-week moving average, correlation (CORREL)

## Metric Definitions
| Metric | Definition |
|---|---|
| Total Engagement | Likes + Shares + Comments |
| Engagement Rate | Total Engagement ÷ Impressions |
| Net Followers | New Followers − Unfollows |
| Weekly Growth Rate | Net Followers ÷ Total Followers |
| Campaign ROI | Net Engagement ÷ Total Budget |
| Engagement Uplift | (Engagement During − Engagement Before) ÷ Engagement Before |

## Limitations
- The data appears synthetic or sample data, so the insights are illustrative.
- Some campaign figures look unusual (e.g., IndieWave's pre-campaign engagement is very low), which inflates its uplift percentage.
- Facebook is listed as a target platform for IndieWave but has no post data.
- Posts and weekly summaries cover different date ranges.

## Conclusion
This project shows how structured social media analytics can support strategic branding decisions, budget optimization and content planning. Platform, content format and campaign-level analysis point to where Spotify can get more value from its social spend.
