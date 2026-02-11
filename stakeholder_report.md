# Stakeholder Report: BestBuy.ca Product Review Mining & Sentiment Analysis

## 1) Objective
Scrape publicly visible product reviews from BestBuy Canada for one product with 50+ reviews, then run sentiment analysis to identify drivers of satisfaction and dissatisfaction.

## 2) Approach Summary
- Source: `https://www.bestbuy.ca/en-ca`
- Scraping method: Selenium + BeautifulSoup
- Coverage strategy:
  - Iterate filters: Most Relevant, Most Helpful, Newest, Highest Rating, Lowest Rating
  - Click `Show More` / `Load More` until exhaustion
  - Deduplicate using a hash-based primary key from review metadata
- Data fields captured:
  - `primary_key`, `title`, `review_text`, `date (YYYY-MM-DD)`, `rating_out_of_5`, `source`, `reviewer_name`
- Sentiment analysis:
  - VADER model (NLTK) for Positive / Neutral / Negative
  - Optional keyword-based aspect tags (Price, Build Quality, Ease of Use, etc.)

## 3) Solutions for Scraping Challenges
1. **Rate limiting / IP blocking**
   - Add randomized delays, conservative throughput, and retries with exponential backoff.
   - For production use, rotate compliant proxy endpoints only where legally approved.
2. **Dynamic UI and changing selectors**
   - Keep fallback selectors and robust waiting strategies (`WebDriverWait`).
   - Maintain selector health checks in regular monitoring.
3. **CAPTCHA / anti-bot pages**
   - Detect challenge pages and stop automated flow.
   - Trigger manual intervention rather than trying to bypass unlawfully.
4. **Fault tolerance**
   - Save intermediate checkpoints every N records.
   - Resume from checkpoint to avoid full reruns.

## 4) Potential Insights to Generate
Once the notebook is executed and output CSV is produced, calculate:
- Sentiment split (% Positive / Neutral / Negative)
- Average star rating and distribution
- Top positive themes (e.g., quality, ease of use)
- Top negative themes (e.g., battery, delivery, support)
- Trend by time (newer reviews improving/declining)

## 5) Recommendation Framework
- **Product Team:** Prioritize frequently recurring negative themes with high rating impact.
- **CX/Support Team:** Build FAQ or proactive guidance for common setup/usage complaints.
- **Pricing/Marketing Team:** Address perceived value issues by bundling, offers, or clearer value messaging.
- **Ops/Logistics Team:** If delivery-related negatives are high, optimize packaging and carrier performance.

## 6) Deliverables Checklist
- [x] Python notebook: `bestbuy_reviews_sentiment_analysis.ipynb`
- [x] CSV/Excel output path in notebook: `output/reviews_with_sentiment.csv` and `.xlsx`
- [x] Stakeholder summary report: `stakeholder_report.md`

