# GA4, Google Ads & Meta Performance Dashboard for a Mobility Startup

A 7-page Looker Studio dashboard for a European long-distance bus and
sleeper-travel startup. It brings GA4 website data, Google Ads, Meta Ads,
email/CRM, customers, ancillary sales and operating costs into one place,
covering March to October 2026 across 8 routes.

![Executive Overview](images/01-executive.png)

## The problem

Marketing, commercial and operations data sat in separate tools: GA4, two ad
platforms, an email tool and cost spreadsheets. The founders needed one view
to see which channels pay back, where the booking funnel leaks, who the
customers are, and whether each route stays on budget.

## Report pages

| Page | What it answers |
| --- | --- |
| **Executive Overview** | GA4 revenue, ancillary revenue, total ad spend, Google and Meta ROAS, sessions and conversion rates, with monthly trends |
| **Marketing and Channels** | Spend by channel, Meta ROAS by campaign, Google ROAS and CPA by route, and a traffic-source table with conversion rate, checkout rate and revenue per session |
| **Website Funnel** | Sessions → route searches → checkout starts → purchases, by stage, device and route |
| **Customers** | Customers, spend per customer, repeat rate, segments (new, frequent, repeat), home country and acquisition source |
| **Email & CRM Performance** | Emails delivered, open rate, click-to-open rate, unsubscribe rate and attributed revenue by route and campaign type |
| **Ancillary & Waitlist** | Ancillary revenue by route and item (berth and cabin upgrades, meals, luggage, insurance) and waitlist conversion |
| **Operations & Cost** | Actual vs budget cost by route, cost breakdown and cost variance by bus |

| Marketing and Channels | Website Funnel |
| --- | --- |
| ![Marketing and Channels](images/02-marketing.png) | ![Website Funnel](images/03-website-funnel.png) |
| **Customers** | **Email & CRM** |
| ![Customers](images/04-customers.png) | ![Email and CRM](images/05-email-crm.png) |
| **Ancillary & Waitlist** | **Operations & Cost** |
| ![Ancillary and Waitlist](images/06-ancillary.png) | ![Operations and Cost](images/07-operations.png) |

## Key insights

- **Paid media pays back:** €167,400 total spend against €1.84M GA4 revenue;
  Google Ads ROAS is 4.8 and Meta Ads ROAS 3.0.
- **Google beats Meta on every route:** Google ROAS ranges from 3.69 to 5.2,
  Meta from 2.33 to 3.49.
- **The funnel leaks between search and checkout:** 395,324 route searches
  turn into only 16,924 checkout starts, but 77% of checkouts end in a
  purchase (13,034). Fixing the search-to-checkout step is the biggest lever.
- **Mobile drives most traffic:** 262,701 of 443,573 sessions (59%).
- **Repeat customers spend the most** (€172.6 on average vs €139.8 for new
  customers), and 26% of customers come back.
- **Premium berth upgrades are the top add-on**, at 39.5% of €204,994
  ancillary revenue.
- **Costs are on budget:** actual cost is only 0.19% (€2,440) above budget.

## Tools and skills

Looker Studio · Google Analytics 4 · Google Ads · Meta Ads · email/CRM data ·
multi-source reporting · marketing KPIs (ROAS, CPA, CTOR, conversion funnel)

## About me

I'm Md Rashadul Islam, a data analyst who builds Looker Studio and Power BI
dashboards with SQL and Python. Open to freelance marketing analytics and
dashboard projects on Upwork.
