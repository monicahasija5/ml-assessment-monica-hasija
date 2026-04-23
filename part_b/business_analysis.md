# Business Analysis

---

## B1. Problem Formulation

### (a)

This problem can be seen as a supervised learning problem where we want to predict the number of items sold.

* Target variable: items_sold
* Input features: store details like store_size, location_type, promotion_type, competition_density, and also time related features like month, weekend, festival

Since items_sold is a numeric value, this becomes a regression problem.

---

### (b)

Using revenue is not always correct because revenue depends on price and discounts. For example, if we give heavy discount, revenue per item reduces but items sold can increase.

So items_sold is better because it directly shows how effective the promotion is.

This shows that in ML, choosing the right target variable is very important and it should match the business goal.

---

### (c)

Instead of using one model for all stores, we can make different models based on store type or location.

Because urban stores and rural stores behave differently, one model may not capture all patterns properly. So grouping stores or using separate models can give better results.

---

## B2. Data and EDA Strategy

### (a)

We can join the data like this:

* transactions with store data using store_id
* promotion data using promotion_type
* calendar using transaction_date

The final dataset can be at store and date level.

Before modelling, we can aggregate data monthly like:

* total items sold
* number of visits
* promotion used

This helps in reducing noise and makes data easier to use.

---

### (b)

Some EDA steps:

1. Check distribution of items_sold
   To see if data is skewed or has outliers

2. Sales vs promotion type
   To see which promotion is working better

3. Correlation heatmap
   To check relation between features

4. Sales over time
   To see trends or seasonal patterns

These help in understanding data and deciding features.

---

### (c)

If most data has no promotion, model may ignore promotion effect.

To handle this:

* make sure promotion feature is properly used
* check results separately for promotion and no promotion
* try balancing data if needed

---

## B3. Model Evaluation and Deployment

### (a)

We should split data based on time, using old data for training and recent data for testing.

Random split is not good here because it mixes past and future data.

Metrics:

* RMSE: gives overall error
* MAE: gives average error

These help to understand how far predictions are from actual values.

---

### (b)

Using feature importance, we can explain model decisions.

For example:

* In December, festival and high demand may make loyalty offers better
* In March, discounts may work better

So model is considering time and situation, not just store.

---

### (c)

For deployment:

* Save model using joblib or pickle
* Every month prepare new data in same format
* Give input to model and get predictions

For monitoring:

* check prediction error regularly
* compare predicted and actual values
* retrain model if performance drops

---

