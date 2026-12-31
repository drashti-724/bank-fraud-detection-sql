use drashti;
select * from accounts;
select * from transactions;

ALTER TABLE accounts MODIFY customer_id VARCHAR(20) NOT NULL;
ALTER TABLE transactions MODIFY transaction_id VARCHAR(20) NOT NULL;
ALTER TABLE transactions MODIFY customer_id VARCHAR(20) NOT NULL;

## Design Accounts & Transactions tables with correct PRIMARY KEY / FOREIGN KEY constraints

ALTER TABLE accounts ADD CONSTRAINT pk_accounts PRIMARY KEY (customer_id);
      ALTER TABLE transactions ADD CONSTRAINT pk_transactions PRIMARY KEY (transaction_id);
ALTER TABLE transactions ADD CONSTRAINT fk_transactions_account
      FOREIGN KEY (customer_id) REFERENCES accounts (customer_id);

## Use CTEs to calculate rolling transaction totals per account

WITH ordered_txns AS (                      
    SELECT
        transaction_id,
        customer_id,
        transaction_date,
        transaction_time,
        transaction_amount
    FROM transactions
),

rolling AS (                                
    SELECT *,
    
-- running total since the account's first transaction
        SUM(transaction_amount) OVER (
            PARTITION BY customer_id
            ORDER BY transaction_date, transaction_time
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS running_total,
 -- rolling total of the last 3 transactions (including this one)
 SUM(transaction_amount) OVER (
            PARTITION BY customer_id
            ORDER BY transaction_date, transaction_time
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ) AS rolling_3_txn_total
    FROM ordered_txns
)
SELECT *
FROM rolling
ORDER BY customer_id, transaction_date, transaction_time;
 

##Use LAG() / LEAD() to detect sudden spikes between consecutive transactions
WITH neighbours AS (
    SELECT
        transaction_id,
        customer_id,
        transaction_date,
        transaction_time,
        transaction_amount,
        LAG(transaction_amount)  OVER w AS prev_amount,
        LEAD(transaction_amount) OVER w AS next_amount
    FROM transactions
    WINDOW w AS (PARTITION BY customer_id ORDER BY transaction_date, transaction_time)
),
spikes AS (
    SELECT *,
        ROUND(transaction_amount * 1.0 / prev_amount, 1) AS times_previous,
        CASE
            WHEN prev_amount IS NOT NULL
             AND transaction_amount >= 3 * prev_amount
             AND transaction_amount >= 500
            THEN 1 ELSE 0
        END AS is_spike
    FROM neighbours
)
SELECT *
FROM spikes
WHERE is_spike = 1
ORDER BY times_previous DESC;

### Flag accounts that cross a suspicious-activity threshold
WITH base AS (
    SELECT
        customer_id, transaction_date, transaction_time,
        transaction_amount, failed_attempts, is_international,
        LAG(transaction_amount) OVER w AS prev_amount,
        SUM(transaction_amount) OVER (
            PARTITION BY customer_id
            ORDER BY transaction_date, transaction_time
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ) AS rolling_3_total
    FROM transactions
    WINDOW w AS (PARTITION BY customer_id ORDER BY transaction_date, transaction_time)
),
per_account AS (                            -- collapse to ONE row per account
    SELECT
        customer_id,
        COUNT(*) AS txn_count,
        SUM(transaction_amount) AS total_spent,
        SUM(CASE WHEN prev_amount IS NOT NULL
                  AND transaction_amount >= 3 * prev_amount
                  AND transaction_amount >= 500 THEN 1 ELSE 0 END)  AS spike_count,
        MAX(failed_attempts) AS max_failed_attempts,
        SUM(is_international) AS intl_count,
        MAX(rolling_3_total) AS max_rolling_3_total
    FROM base
    GROUP BY customer_id
),
scored AS (
    SELECT
        *,
        ( CASE WHEN spike_count > 2 THEN 4 ELSE spike_count * 2 END )
        + ( CASE WHEN max_failed_attempts >= 3 THEN 1 ELSE 0 END )
        + ( CASE WHEN intl_count >= 3 THEN 1 ELSE 0 END )
        + ( CASE WHEN max_rolling_3_total > 3000  THEN 2 ELSE 0 END )
        AS suspicion_score
    FROM per_account
)
SELECT
    s.customer_id,
    s.suspicion_score,
    s.spike_count,
    s.max_failed_attempts,
    s.intl_count,
    s.max_rolling_3_total,
    a.account_balance,
    a.country
FROM scored s
JOIN accounts a ON a.customer_id = s.customer_id   -- the FK makes this join safe
WHERE s.suspicion_score >= 3                        -- <-- the threshold
ORDER BY s.suspicion_score DESC, s.total_spent DESC;
