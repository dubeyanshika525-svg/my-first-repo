-- 0. Cleaning & IST Normalization (Night: 00:00-04:00 IST, Launch: >= 2026-09-28 00:00 IST)
WITH dedup AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY ingested_at DESC) AS rn
  FROM raw_orders
  WHERE COALESCE(is_test, FALSE) = FALSE
),
cleaned AS (
  SELECT
    order_id,
    customer_id,
    store_id,
    LOWER(TRIM(city)) AS city_clean,
    CASE
      WHEN ts_is_utc = TRUE THEN (order_ts AT TIME ZONE 'UTC') AT TIME ZONE 'Asia/Kolkata'
      ELSE order_ts
    END AS order_ts_ist,
    status,
    GREATEST(gmv, 0) AS gmv,
    COALESCE(discount, 0) AS discount,
    ABS(COALESCE(refund_amount, 0)) AS refund_amount,
    promised_mins,
    actual_mins,
    experiment_group
  FROM dedup
  WHERE rn = 1
),
delivered AS (
  SELECT *,
    CASE
      WHEN EXTRACT(HOUR FROM order_ts_ist) BETWEEN 0 AND 3 THEN 'night'
      ELSE 'day'
    END AS time_band,
    (order_ts_ist >= TIMESTAMP '2026-09-28 00:00:00') AS since_launch
  FROM cleaned
  WHERE LOWER(status) = 'delivered'
)
-- Q1: Delivered orders (all 16 weeks)
SELECT COUNT(*) AS q1_delivered_orders FROM delivered;

-- Q2: Net GMV by city since launch, ranked
SELECT city_clean,
       SUM(gmv - refund_amount) AS net_gmv,
       RANK() OVER (ORDER BY SUM(gmv - refund_amount) DESC) AS rnk
FROM delivered
WHERE since_launch
GROUP BY city_clean;

-- Q3: Share of night orders (%) since launch
SELECT 100.0 * AVG(CASE WHEN time_band = 'night' THEN 1.0 ELSE 0.0 END) AS night_share_pct
FROM delivered
WHERE since_launch;

-- Q4: AOV (GMV) night vs day since launch
SELECT time_band, AVG(gmv) AS aov
FROM delivered
WHERE since_launch
GROUP BY time_band;

-- Q5: On-time % night vs day since launch
SELECT time_band,
       100.0 * AVG(CASE WHEN actual_mins <= promised_mins THEN 1.0 ELSE 0.0 END) AS on_time_pct
FROM delivered
WHERE since_launch
GROUP BY time_band;

-- Q8: Night repeat rate (>= 2 night orders since launch)
WITH night_cust AS (
  SELECT customer_id, COUNT(*) AS night_orders
  FROM delivered
  WHERE since_launch AND time_band = 'night'
  GROUP BY customer_id
)
SELECT 100.0 * AVG(CASE WHEN night_orders >= 2 THEN 1.0 ELSE 0.0 END) AS night_repeat_pct
FROM night_cust;

-- Q9: Refund rate (refunded GMV % of GMV) night vs day since launch
SELECT time_band,
       100.0 * SUM(refund_amount) / NULLIF(SUM(gmv), 0) AS refund_rate_pct
FROM delivered
WHERE since_launch
GROUP BY time_band;

-- Q10: Duplicate order rows removed
SELECT COUNT(*) - COUNT(DISTINCT order_id) AS duplicate_rows_removed FROM raw_orders;

-- Q11: Raw rows with UTC timestamps
SELECT COUNT(*) AS utc_raw_rows FROM raw_orders WHERE ts_is_utc = TRUE;

# my-first-repo