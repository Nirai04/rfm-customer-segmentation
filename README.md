
# RFM Customer Segmentation

A business can't treat every customer the same way. In this project I grouped
customers by how recently they bought, how often and how much they spent, to
decide whom to reward, win back or nurture.

## Data
Online Retail II from the UCI Machine Learning Repository, covering two years
of transactions from a UK-based online retailer.

## What I did
I removed duplicate rows, then used SQL to drop cancellations, missing customer
IDs and invalid quantities or prices. I scored each customer from 1 to 5 on
recency, frequency and spend, and grouped them into six segments.

## What I found
| Segment | Customers | Revenue share | Action to test |
|---|---|---|---|
| Champions | 25.1% | 69.0% | Early access and loyalty rewards |
| Loyal | 20.9% | 14.6% | Suggest related products |
| At risk (valuable) | 8.9% | 8.9% | Personal win-back offer |
| Hibernating | 31.1% | 4.1% | Low-cost email only |
| New or promising | 7.5% | 2.3% | Offer for a second purchase |
| Needs attention | 6.5% | 1.2% | Reminder with popular items |

- Champions and Loyal customers together bring in about 84% of revenue
- 525 at-risk customers spent about £1.5 million, but their median last
  purchase was around a year ago

## Limitations
Segment rules are my own choice. Original purchases that were later cancelled
are still counted, so revenue may be overstated. The actions are untested.

## Run it yourself
Save `online_retail_II.xlsx` next to the notebook and run all cells.
