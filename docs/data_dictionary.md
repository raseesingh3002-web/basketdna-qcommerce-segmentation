# Data Dictionary

## Overview

The data comes from Instacart, a US online grocery delivery app. Instacart shared it on [Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis) after removing all customer details. It includes about 206,000 customers, 3.4 million orders and 50,000 products. Every customer has between 4 and 100 orders, so you can follow how each person shops over time.

The data is spread across 6 tables, and they connect to each other through ID columns:

```
orders ──order_id──> order_products__prior / order_products__train ──product_id──> products
                                                                                      ├──aisle_id──> aisles
                                                                                      └──department_id──> departments
```

- **orders** tells you who placed each order and when.
- **order_products__prior** and **order_products__train** tell you what was in each order.
- **products**, **aisles** and **departments** tell you what each product is and which category it belongs to.

A few things aren't in the data: there are no prices, no customer details like age or location, and no actual dates. Time only shows up as the day of the week, the hour of the day and the number of days between orders.

## orders

- Each row in this table is one order.
- It shows who placed the order and when they placed it.

**Size:** 3,421,083 rows, 7 columns

| Column | Description |
|---|---|
| **order_id** | A unique number given to every order |
| **user_id** | The customer who placed the order |
| **eval_set** | The group the order belongs to: **prior**, **train** or **test** (explained in [How the orders are split](#how-the-orders-are-split-eval_set)) |
| **order_number** | Where this order falls in the customer's history: 1 is their first order, 2 their second, and so on |
| **order_dow** | The day of the week, from 0 to 6. The data doesn't say which number stands for which day. |
| **order_hour_of_day** | The hour of the day the order was placed, from 0 to 23 |
| **days_since_prior_order** | How many days passed since the customer's previous order |

**Example:** the first three orders of customer 1

| order_id | user_id | eval_set | order_number | order_dow | order_hour_of_day | days_since_prior_order |
|---|---|---|---|---|---|---|
| 2539329 | 1 | prior | 1 | 2 | 8 | |
| 2398795 | 1 | prior | 2 | 3 | 7 | 15.0 |
| 473747 | 1 | prior | 3 | 3 | 12 | 21.0 |

**Notes:**
- **days_since_prior_order** is empty for every customer's first order (206,209 rows), because there's no earlier order to count from.
- The 75,000 **test** orders don't have any items listed, so they're left out of anything to do with what people bought.

**How this project uses it:** this table shows each customer's ordering habits: how often they shop, which days and hours they prefer, and how regular they are. These habits become features for grouping customers.

## order_products__prior

- Each row is a single product from a single order.
- Together, the rows show everything customers bought in their earlier (**prior**) orders.
- If someone bought 10 items in one order, that order shows up here 10 times.

**Size:** 32,434,489 rows, 4 columns

| Column | Description |
|---|---|
| **order_id** | The order the item was part of. You can look it up in the **orders** table. |
| **product_id** | The product that was bought. You can look it up in the **products** table. |
| **add_to_cart_order** | When the item went into the cart: 1 means it was added first, 2 second, and so on |
| **reordered** | 1 if the customer had bought this product before, 0 if they were buying it for the first time |

**Example:** the first four items in order 2

| order_id | product_id | add_to_cart_order | reordered |
|---|---|---|---|
| 2 | 33120 | 1 | 1 |
| 2 | 28985 | 2 | 1 |
| 2 | 9327 | 3 | 0 |
| 2 | 45918 | 4 | 1 |

**Notes:**
- Everything in a customer's first order has **reordered** set to 0, since they hadn't bought anything before.
- The biggest **add_to_cart_order** in an order tells you how many items that order had.

**How this project uses it:** this is where we learn what people buy. It tells us how big each customer's baskets are, how often they buy the same things again, and, after linking it to **products**, which departments they shop from most.

## order_products__train

- Each row is a single product from a single order, the same as in **order_products__prior**.
- The difference is that this table only has each customer's most recent order.
- Not every customer is here. If a customer's last order is marked **test**, its contents were never shared, so it's missing from this table.

**Size:** 1,384,617 rows, 4 columns (from 131,209 orders)

| Column | Description |
|---|---|
| **order_id** | The order the item was part of. You can look it up in the **orders** table. |
| **product_id** | The product that was bought. You can look it up in the **products** table. |
| **add_to_cart_order** | When the item went into the cart: 1 means it was added first, 2 second, and so on |
| **reordered** | 1 if the customer had bought this product before, 0 if they were buying it for the first time |

**Example:** the first three items in customer 1's most recent order

| order_id | product_id | add_to_cart_order | reordered |
|---|---|---|---|
| 1187899 | 196 | 1 | 1 |
| 1187899 | 25133 | 2 | 1 |
| 1187899 | 38928 | 3 | 1 |

**Notes:**
- The columns are exactly the same as in **order_products__prior**. Only the orders are different.
- Every order here happened after all of that customer's prior orders.

**How this project uses it:** we set this table aside and don't use it to describe customers. Later, we use it to test whether the customer groups we find can predict what people buy next. Since the groups never saw this data, the test is fair.

## products

- Each row is one product you can buy on Instacart.
- The order tables only record products by number. This table tells you what each number actually is.
- It also shows which aisle and department every product is in.

**Size:** 49,688 rows, 4 columns

| Column | Description |
|---|---|
| **product_id** | A unique number given to every product |
| **product_name** | The name of the product, the way it appears in the app |
| **aisle_id** | The aisle the product is in. You can look it up in the **aisles** table. |
| **department_id** | The department the product is in. You can look it up in the **departments** table. |

**Example:** the first three products

| product_id | product_name | aisle_id | department_id |
|---|---|---|---|
| 1 | Chocolate Sandwich Cookies | 61 | 19 |
| 2 | All-Seasons Salt | 104 | 13 |
| 3 | Robust Golden Unsweetened Oolong Tea | 94 | 7 |

**Notes:**
- Think of it as small groups inside bigger ones: every product is in one aisle, and every aisle is in one department.
- A few products are filed under an aisle or department called **missing**, which means Instacart never gave them a proper category.

**How this project uses it:** a purchase on its own is just a product number. This table lets us turn those numbers into categories people understand, like produce, snacks or dairy, so we can describe what each customer really buys.

## aisles

- An aisle is a small group of similar products, like "fresh fruits" or "yogurt". Think of the shelf sections you walk past in a supermarket.
- Each row in this table is one aisle.
- The **products** table only stores aisles as numbers. This table tells you the name behind each number.

**Size:** 134 rows, 2 columns

| Column | Description |
|---|---|
| **aisle_id** | A unique number given to every aisle |
| **aisle** | The name of the aisle |

**Example:** the first three aisles

| aisle_id | aisle |
|---|---|
| 1 | prepared soups salads |
| 2 | specialty cheeses |
| 3 | energy granola bars |

**Notes:**
- Every aisle belongs to one department. For example, "fresh fruits" is part of "produce".
- Two aisles, **missing** and **other**, aren't real categories. They're where Instacart put products it never sorted properly.

**How this project uses it:** aisles sit in a useful middle spot. There are far fewer of them than products, but they're more detailed than departments. Later, we group these 134 aisles into families of products people tend to buy together, which can help with ideas like combo offers or how to arrange a store.

## departments

- A department is a big group of related products, like "produce", "snacks" or "beverages". Each one is made up of several aisles.
- Each row in this table is one department.
- The **products** table only stores departments as numbers. This table tells you the name behind each number.

**Size:** 21 rows, 2 columns

| Column | Description |
|---|---|
| **department_id** | A unique number given to every department |
| **department** | The name of the department |

**Example:** the first three departments

| department_id | department |
|---|---|
| 1 | frozen |
| 2 | other |
| 3 | bakery |

**Notes:**
- This is the widest grouping there is: a product sits in an aisle, and an aisle sits in a department.
- Two departments, **missing** and **other**, aren't real categories. They're where Instacart put products it never sorted properly.

**How this project uses it:** departments give the clearest picture of what someone shops for. For each customer, we look at how their items are spread across departments, for example 40% produce and 15% snacks. That's one of the main ways we tell different kinds of shoppers apart.

## How the orders are split (eval_set)

The **orders** table has a column called **eval_set** that puts every order into one of three groups. This split comes from the original Kaggle competition, where the challenge was to predict what each customer would buy in their next order.

For every customer, all orders except the last one are marked **prior**. The last order is marked either **train** or **test**, never both.

| eval_set | Which orders | Are the items available? | Number of orders |
|---|---|---|---|
| **prior** | All of a customer's earlier orders | Yes, in **order_products__prior** | about 3.2 million |
| **train** | The latest order, for some customers | Yes, in **order_products__train** | 131,209 |
| **test** | The latest order, for the rest of the customers | No, Kaggle kept these hidden | 75,000 |

131,209 + 75,000 = 206,209, which is the total number of customers. So every customer has exactly one final order, in either **train** or **test**.

**How this project uses them:**
- **prior** orders are the main data. Everything we learn about customers comes from them.
- **train** orders are kept aside and never used to describe customers. Later, we use them to check whether our customer groups can predict what people buy next.
- **test** orders don't have any items, so they're left out of anything to do with what people bought. The customers behind them still stay in the project, because their earlier orders are available.

## Known data issues

These are things to keep in mind when reading or using the data. None of them are errors you can fix, but each one changes how some numbers should be read.

**Gaps between orders stop at 30 days**
- **days_since_prior_order** never goes above 30. Any gap longer than 30 days was recorded as 30.
- You can see it in the counts: 19,191 orders have a gap of 29 days, but 369,323 have a gap of 30. About 11.5% of all gaps sit at 30.
- So 30 means "30 days or more". A customer who comes back after one month looks the same as one who comes back after six.
- **How this project handles it:** we use the median gap as well as the average, since the average comes out lower than the truth.

**Orders per customer stop at 100**
- Every customer has between 4 and 100 orders. There are no customers with 1, 2 or 3 orders.
- The number of customers falls steadily as order counts rise, then jumps at exactly 100. This suggests that customers with more than 100 orders only have their latest 100 included.
- So 100 means "100 or more".

**Day numbers have no names**
- **order_dow** runs from **0** to **6**, but the data doesn't say which number is which day.
- Days **0** and **1** are clearly the busiest. They are probably the weekend, but they could be Saturday and Sunday or Sunday and Monday.
- **How this project handles it:** when we need a weekend, we use days **0** and **1**, and treat the day names as unknown.

**First orders have no gap**
- **days_since_prior_order** is empty for every customer's first order, because there's no earlier order to count from.
- **How this project handles it:** these blanks are left out of any average and never filled with 0, since 0 would mean "ordered again the same day".

**Some products have no real category**
- A few products sit in an aisle or department called **missing** or **other**.
- Together they are only 0.3% of all items bought, so they are kept in and don't affect the results.

**Test orders have no items**
- The 75,000 **test** orders have a day and time, but Kaggle kept their items hidden.
- **How this project handles it:** they are included when looking at order timing, and left out of anything about what people bought.