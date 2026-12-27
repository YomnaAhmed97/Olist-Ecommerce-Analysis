# Olist E-Commerce Sales Analysis

Sales analysis of the Brazilian e-commerce dataset published by Olist, using Python (Pandas) and SQL.

**Status: in progress.** The category, monthly, slow-mover, price and growth analysis in Python is done. Charts and the SQL version are next.

## Questions this project answers

- Which product categories sell the most by units, and which earn the most revenue?
- Which categories sell poorly (slow movers)?
- Are there categories that sell many units but bring in little revenue?
- Which months are the peaks, and do sales grow over time?

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle: about 100,000 orders placed between September 2016 and October 2018.

| Table | Rows | Columns | Used for |
|---|---|---|---|
| `orders` | 99,441 | 8 | order status and purchase date |
| `order_items` | 112,650 | 7 | one row per item sold, with price |
| `products` | 32,951 | 9 | product category |
| `order_payments` | 103,886 | 5 | loaded, not used (payments are recorded per order, not per item) |

## Tools

Python, Pandas, Google Colab. SQL queries (SQLite) will be added in a later step.

## What has been done

1. **Loaded the data** with `kagglehub` and checked the shape of each table.
2. **Explored columns and missing values.** Some delivery-date columns have missing values, which matches orders that were never delivered.
3. **Checked order statuses.** 96,478 of the 99,441 orders are `delivered`.
4. **Decided what counts as a sale:** only `delivered` orders. Canceled, unavailable and in-progress orders are excluded, so the numbers reflect confirmed sales.
5. **Converted `order_purchase_timestamp` to a real date.** The data covers 2016-09-04 to 2018-10-17.
6. **Built the sales table:** one row per item sold, with its purchase date, category and price. `order_items` was joined to the delivered orders (inner join, which removed 2,453 items from undelivered orders) and then to `products` (left join). Checked that `order_id` in the delivered orders and `product_id` in `products` are unique, so the joins do not duplicate rows, and that every sold product exists in `products`. Result: 110,197 rows.
7. **Translated category names to English** using the translation file. Items with no category are labelled `unknown` (1,537 items), so total revenue stays complete. Some categories kept their Portuguese name because they have no match in the translation file.
8. **Aggregated by category:** units, revenue, number of distinct products and orders, and average price.
9. **Aggregated by month:** units, revenue and orders, and compared the top months on each measure.
10. **Looked at slow movers at product level:** counted units sold per product, grouped products into sales buckets, and calculated for each category (with at least 30 products) the median units per product and the share of products that sold only one unit.
11. **Compared category ranks:** ranked categories by units and by revenue, and took the difference (`rank_gap = revenue_rank - units_rank`) for the 20 categories with the most units. A positive gap means the category ranks lower in revenue than in units, so its price per unit is lower.
12. **Compared mean and median price** per category, and the overall average price per unit as a weighted average (total revenue divided by total units) versus a simple average of category averages.
13. **Measured growth:** compared January-August revenue and units in 2017 and 2018. September and October are left out because the data ends in mid-October 2018.
14. **Checked why the average price stayed flat:** compared the average price inside each category and each category's share of units in the two years, for the five categories with the most units.

Revenue is the sum of item `price` (freight excluded).

## Findings so far

- **Units and revenue tell different stories.** Among the top 10 categories by revenue, `bed_bath_table` sells the most units (10,953) but ranks third in revenue (about 1.02M), with an average price of about 93. `watches_gifts` ranks second in revenue (about 1.17M) with roughly half the units (5,859), because its average price is about 199. The top category by revenue is `health_beauty` (about 1.23M).
- **The rank gaps are small.** Among the 20 categories with the most units, the largest gap is 7 places: `electronics` is 15th in units and 22nd in revenue. `telephony` (8th and 14th) and `fashion_bags_accessories` (17th and 23rd) have a gap of 6. The reason is a lower price per unit.
- **The typical item can be much cheaper than the average.** In `electronics` the mean price is about 56.8 but the median is 21.9, and in `telephony` the mean is about 69.9 and the median 30.0, so a few expensive items pull the mean up. In `computers` the mean (1,098.9) and the median (1,100.0) are almost the same.
- **Overall average price per unit sold is 120.0** (total revenue divided by total units, which equals the mean of all item prices). A simple average of the category averages gives 146.1, because small, expensive categories count as much as large ones.
- **November 2017 is the top month on all three measures:** revenue (987,765), units (8,475) and orders (7,289). April and May 2018 come very close in revenue (about 974K and 978K) with fewer units, so their revenue per unit is higher.
- **This is a peak, not yet a seasonal pattern.** There are no delivered orders in November 2016, so the data holds only one full November. A link to Black Friday is a hypothesis that has not been tested.
- **Sales grew strongly from 2017 to 2018.** January-August revenue went from 2,993,456 to 7,218,125 (+141.1%) and units from 24,943 to 60,324 (+141.8%), while the average price per unit stayed almost the same (120.0 versus 119.7). The growth came from selling more units, not from higher prices. Part of the large percentage comes from a small starting point in early 2017.
- **The flat average price hides movement inside categories.** Among the five categories with the most units, the average price fell in `bed_bath_table` (99.5 to 91.6), `computers_accessories` (129.5 to 107.4) and `health_beauty` (133.7 to 129.4), and rose in `furniture_decor` (78.3 to 94.2) and `sports_leisure` (109.3 to 116.6). Their share of units also moved both ways (for example `health_beauty` from 7.3% to 9.7%, `furniture_decor` from 8.7% to 6.7%). These changes may offset each other, but this was not tested, and the five categories cover only about 41% of units.
- **Most products sell very little.** 32,216 products sold at least once. The typical product sold one unit (median 1, mean 3.4). 55.0% of products sold one unit, 33.3% sold 2-5, 9.6% sold 6-20 and only 2.0% sold more than 20. The best-selling product sold 520 units.
- **Slowest categories** (among categories with at least 30 products, by share of products that sold one unit): `fashion_male_clothing` (85.4% of 89 products), `dvds_blu_ray` (82.6% of 46) and `fashion_shoes` (75.9% of 170). Three of the ten slowest categories are fashion. Why is not tested yet; one possible explanation is that each size or color is listed as a separate product.
- **Slow at product level does not mean low revenue.** `auto` has 1,853 products and 66.6% of them sold one unit, yet it is among the top 10 categories by revenue (about 579K): its revenue comes from the number of products, not from a few best sellers. In contrast, `fashion_male_clothing` (about 10K) and `dvds_blu_ray` (about 4.5K) are slow and small.
- **`computers`** has the lowest share of one-unit products (33.3%) and a median of 4.5 units per product, but only 199 units in total and about 219K in revenue, around 1,099 per unit: a low-volume, high-price category.

## Data notes

- 1,537 of the 110,197 sold items have no product category (the product exists in `products`, but its category field is empty).
- The first months of the dataset are almost empty (3 items in September 2016, 1 item in December 2016, none in November 2016), and the data ends on 2018-10-17, so October 2018 is partial. These months should not be read as real drops in sales.
- The data has no product listing dates, so a product that sold once may simply have been listed late. The slow-mover results describe products that sell little, not necessarily stagnant ones.
- The growth comparison uses January-August only, so it says nothing about the last months of 2018.

## Next steps

- Check whether the slow-mover pattern holds for products that had enough time on sale.
- Add charts, starting with monthly revenue.
- Write the main queries in SQL.
- Summarize the findings.
- Build a Power BI dashboard.

## How to load the data

```python
import kagglehub

path = kagglehub.dataset_download("olistbr/brazilian-ecommerce")
```
