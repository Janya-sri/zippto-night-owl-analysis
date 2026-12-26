# zippto-night-owl-analysis
Zippto Night Owl (00:00–04:00 IST) analysis: data cleaning in Colab, Q1–Q12 unit economics &amp; experiment metrics, and interactive Looker Studio dashboard.
# Zippto Night Owl — Unit Economics & Experiment Analysis

India AI Open Round 2 (Data Analyst · Gen AI) submission analyzing whether Zippto's midnight-to-4 AM delivery window is profitable or habit-forming across Bengaluru, Mumbai, Gurugram, and Hyderabad.

## Deliverables
- **Notebook:** `zippto_analysis.ipynb` (Colab cleaning, UTC-to-IST conversion, deduplication, Q1–Q12)
- **Live Dashboard:** [Add your public Looker Studio link]
- **Report & 1-Page CFO Memo:** [Add your public Google Doc link]

## Key Findings (Since Launch: 28 Sep 2026 IST)
- **Cleaned delivered orders (16 weeks):** 316,981 (326,986 incl. refunded)
- **Night order share:** 17.18% | **AOV:** ₹435.42 (Night) vs. ₹549.67 (Day)
- **On-time %:** 76.44% (Night) vs. 64.69% (Day)
- **Contribution margin / order:** -₹28.50 (Night) vs. ₹91.15 (Day)
- **Worst night CM city:** Hyderabad (-₹58.27), followed by Gurugram (-₹56.55)
- **Night repeat rate (2+ orders):** 76.85%
- **Refund rate:** 3.85% (Night) vs. 1.69% (Day)
- **Data cleaning:** 1,133 exact duplicates removed; 102,224 raw UTC (`Z`) rows converted to IST
- **Experiment lift:** +13.99% night orders per assigned user (`free_delivery` 0.7817 vs. `control` 0.6858)

## Recommendation
**Fix, Don't Kill** — consolidate low-volume night dark stores in Hyderabad and Gurugram, add basket minimums for free delivery, and audit night refunds while protecting the 76.85% repeat habit.
