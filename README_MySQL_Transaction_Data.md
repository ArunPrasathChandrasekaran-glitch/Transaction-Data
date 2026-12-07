# MySQL Commands -- Transaction Data

This README provides MySQL commands for loading and analysing
`transaction_data.csv`.

## 1. Dataset overview

-   **File:** `transaction_data.csv`
-   **Rows:** 1,000
-   **Columns:** 14
-   **Missing values:** None detected
-   **Timestamp format:** `YYYY-MM-DD HH:MM:SS`
-   **Fraud Flag:** Boolean values (`TRUE` / `FALSE`)

### Columns

  -----------------------------------------------------------------------
  CSV column              Suggested MySQL type    Description
  ----------------------- ----------------------- -----------------------
  Transaction ID          VARCHAR(20)             Unique transaction
                                                  identifier

  Sender Account ID       VARCHAR(20)             Sender account

  Receiver Account ID     VARCHAR(20)             Receiver account

  Transaction Amount      DECIMAL(12,2)           Transaction amount

  Transaction Type        VARCHAR(20)             Deposit, Withdrawal, or
                                                  Transfer

  Timestamp               DATETIME                Transaction date and
                                                  time

  Transaction Status      VARCHAR(20)             Success or Failed

  Fraud Flag              BOOLEAN                 Fraud indicator

  Geolocation             VARCHAR(60)             Location text as
  (Latitude/Longitude)                            supplied

  Device Used             VARCHAR(20)             Device category

  Network Slice ID        VARCHAR(20)             Network slice
                                                  identifier

  Latency (ms)            INT                     Network latency in
                                                  milliseconds

  Slice Bandwidth (Mbps)  INT                     Network slice bandwidth

  PIN Code                VARCHAR(10)             PIN/postal code; stored
                                                  as text to preserve
                                                  leading zeros
  -----------------------------------------------------------------------

## 2. Create database

``` sql
CREATE DATABASE transaction_db;
USE transaction_db;
```

## 3. Create table

``` sql
CREATE TABLE transactions (
    `Transaction ID` VARCHAR(20) PRIMARY KEY,
    `Sender Account ID` VARCHAR(20) NOT NULL,
    `Receiver Account ID` VARCHAR(20) NOT NULL,
    `Transaction Amount` DECIMAL(12,2) NOT NULL,
    `Transaction Type` VARCHAR(20) NOT NULL,
    `Timestamp` DATETIME NOT NULL,
    `Transaction Status` VARCHAR(20) NOT NULL,
    `Fraud Flag` BOOLEAN NOT NULL,
    `Geolocation (Latitude/Longitude)` VARCHAR(60),
    `Device Used` VARCHAR(20),
    `Network Slice ID` VARCHAR(20),
    `Latency (ms)` INT,
    `Slice Bandwidth (Mbps)` INT,
    `PIN Code` VARCHAR(10)
);
```

## 4. Import CSV data

### Option A: MySQL command line

Enable local file loading if required:

``` bash
mysql --local-infile=1 -u root -p
```

Then run:

``` sql
USE transaction_db;

LOAD DATA LOCAL INFILE '/absolute/path/to/transaction_data.csv'
INTO TABLE transactions
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS
(
    `Transaction ID`,
    `Sender Account ID`,
    `Receiver Account ID`,
    `Transaction Amount`,
    `Transaction Type`,
    @transaction_timestamp,
    `Transaction Status`,
    @fraud_flag,
    `Geolocation (Latitude/Longitude)`,
    `Device Used`,
    `Network Slice ID`,
    `Latency (ms)`,
    `Slice Bandwidth (Mbps)`,
    `PIN Code`
)
SET
    `Timestamp` = STR_TO_DATE(@transaction_timestamp, '%Y-%m-%d %H:%i:%s'),
    `Fraud Flag` = CASE
        WHEN LOWER(@fraud_flag) IN ('true', '1') THEN 1
        ELSE 0
    END;
```

Replace `/absolute/path/to/transaction_data.csv` with the actual full
path to the CSV file. If the file uses Windows CRLF line endings, use
`LINES TERMINATED BY '\r\n'`.

### Option B: MySQL Workbench

1.  Open MySQL Workbench and connect to your server.
2.  Select **Server → Data Import** or use the table data import wizard.
3.  Choose `transaction_data.csv`.
4.  Select `transaction_db` as the destination schema.
5.  Map the CSV columns to the table columns in the order shown above.
6.  Confirm the timestamp and Boolean conversions, then run the import.

## 5. Verify imported data

``` sql
-- Total number of records
SELECT COUNT(*) AS total_transactions
FROM transactions;

-- View sample records
SELECT *
FROM transactions
LIMIT 10;

-- Check transaction date range
SELECT
    MIN(`Timestamp`) AS first_transaction,
    MAX(`Timestamp`) AS last_transaction
FROM transactions;

-- Check for duplicate transaction IDs
SELECT `Transaction ID`, COUNT(*) AS duplicate_count
FROM transactions
GROUP BY `Transaction ID`
HAVING COUNT(*) > 1;
```

## 6. Basic SQL queries

``` sql
-- Display all transactions
SELECT * FROM transactions;

-- Successful transactions
SELECT *
FROM transactions
WHERE `Transaction Status` = 'Success';

-- Failed transactions
SELECT *
FROM transactions
WHERE `Transaction Status` = 'Failed';

-- Transactions flagged as fraud
SELECT *
FROM transactions
WHERE `Fraud Flag` = TRUE;

-- Transactions above 500
SELECT *
FROM transactions
WHERE `Transaction Amount` > 500;

-- Sort by highest transaction amount
SELECT *
FROM transactions
ORDER BY `Transaction Amount` DESC
LIMIT 10;

-- Filter by transaction type
SELECT *
FROM transactions
WHERE `Transaction Type` = 'Transfer';
```

## 7. Transaction analysis

``` sql
-- Total transaction amount
SELECT SUM(`Transaction Amount`) AS total_amount
FROM transactions;

-- Average transaction amount
SELECT AVG(`Transaction Amount`) AS average_amount
FROM transactions;

-- Minimum and maximum transaction amount
SELECT
    MIN(`Transaction Amount`) AS minimum_amount,
    MAX(`Transaction Amount`) AS maximum_amount
FROM transactions;

-- Number of transactions by type
SELECT
    `Transaction Type`,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY `Transaction Type`
ORDER BY transaction_count DESC;

-- Transaction status distribution
SELECT
    `Transaction Status`,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY `Transaction Status`;

-- Total amount by transaction type
SELECT
    `Transaction Type`,
    SUM(`Transaction Amount`) AS total_amount,
    AVG(`Transaction Amount`) AS average_amount
FROM transactions
GROUP BY `Transaction Type`;
```

## 8. Fraud analysis

``` sql
-- Total fraud-flagged transactions
SELECT COUNT(*) AS fraud_transactions
FROM transactions
WHERE `Fraud Flag` = TRUE;

-- Fraud count and percentage
SELECT
    COUNT(*) AS total_transactions,
    SUM(`Fraud Flag`) AS fraud_transactions,
    ROUND(100.0 * SUM(`Fraud Flag`) / COUNT(*), 2) AS fraud_percentage
FROM transactions;

-- Fraud by transaction type
SELECT
    `Transaction Type`,
    COUNT(*) AS fraud_count,
    SUM(`Transaction Amount`) AS fraud_amount
FROM transactions
WHERE `Fraud Flag` = TRUE
GROUP BY `Transaction Type`;

-- Fraud by device
SELECT
    `Device Used`,
    COUNT(*) AS fraud_count
FROM transactions
WHERE `Fraud Flag` = TRUE
GROUP BY `Device Used`;

-- Fraud by network slice
SELECT
    `Network Slice ID`,
    COUNT(*) AS fraud_count
FROM transactions
WHERE `Fraud Flag` = TRUE
GROUP BY `Network Slice ID`;

-- Fraud-flagged transactions that were successful
SELECT *
FROM transactions
WHERE `Fraud Flag` = TRUE
  AND `Transaction Status` = 'Success';
```

## 9. Network performance analysis

``` sql
-- Average latency by network slice
SELECT
    `Network Slice ID`,
    ROUND(AVG(`Latency (ms)`), 2) AS average_latency
FROM transactions
GROUP BY `Network Slice ID`
ORDER BY average_latency;

-- Average bandwidth by network slice
SELECT
    `Network Slice ID`,
    ROUND(AVG(`Slice Bandwidth (Mbps)`), 2) AS average_bandwidth
FROM transactions
GROUP BY `Network Slice ID`;

-- Transactions with latency above 100 ms
SELECT *
FROM transactions
WHERE `Latency (ms)` > 100
ORDER BY `Latency (ms)` DESC;

-- Network performance summary
SELECT
    `Network Slice ID`,
    COUNT(*) AS transaction_count,
    ROUND(AVG(`Latency (ms)`), 2) AS avg_latency_ms,
    ROUND(AVG(`Slice Bandwidth (Mbps)`), 2) AS avg_bandwidth_mbps
FROM transactions
GROUP BY `Network Slice ID`;
```

## 10. Time-based analysis

``` sql
-- Transactions per day
SELECT
    DATE(`Timestamp`) AS transaction_date,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY DATE(`Timestamp`)
ORDER BY transaction_date;

-- Transactions per hour
SELECT
    HOUR(`Timestamp`) AS transaction_hour,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY HOUR(`Timestamp`)
ORDER BY transaction_hour;

-- Daily transaction amount
SELECT
    DATE(`Timestamp`) AS transaction_date,
    SUM(`Transaction Amount`) AS daily_amount
FROM transactions
GROUP BY DATE(`Timestamp`)
ORDER BY transaction_date;
```

## 11. Account analysis

``` sql
-- Top 10 sender accounts by transaction count
SELECT
    `Sender Account ID`,
    COUNT(*) AS transaction_count,
    SUM(`Transaction Amount`) AS total_amount
FROM transactions
GROUP BY `Sender Account ID`
ORDER BY transaction_count DESC
LIMIT 10;

-- Top 10 receiver accounts by transaction count
SELECT
    `Receiver Account ID`,
    COUNT(*) AS transaction_count,
    SUM(`Transaction Amount`) AS total_amount
FROM transactions
GROUP BY `Receiver Account ID`
ORDER BY transaction_count DESC
LIMIT 10;
```

## 12. Useful indexes

Create indexes if you frequently filter or group by these fields:

``` sql
CREATE INDEX idx_transaction_timestamp
ON transactions (`Timestamp`);

CREATE INDEX idx_transaction_status
ON transactions (`Transaction Status`);

CREATE INDEX idx_fraud_flag
ON transactions (`Fraud Flag`);

CREATE INDEX idx_network_slice
ON transactions (`Network Slice ID`);

CREATE INDEX idx_transaction_type
ON transactions (`Transaction Type`);
```

## 13. Data quality checks

``` sql
-- Check for NULL values in important fields
SELECT
    SUM(`Transaction ID` IS NULL) AS null_transaction_ids,
    SUM(`Transaction Amount` IS NULL) AS null_amounts,
    SUM(`Timestamp` IS NULL) AS null_timestamps,
    SUM(`Transaction Status` IS NULL) AS null_statuses
FROM transactions;

-- Check for invalid transaction amounts
SELECT *
FROM transactions
WHERE `Transaction Amount` < 0;

-- Check unexpected transaction statuses
SELECT DISTINCT `Transaction Status`
FROM transactions;

-- Check unexpected transaction types
SELECT DISTINCT `Transaction Type`
FROM transactions;

-- Check fraud flag distribution
SELECT `Fraud Flag`, COUNT(*) AS record_count
FROM transactions
GROUP BY `Fraud Flag`;
```

## 14. Useful table commands

``` sql
-- View table structure
DESCRIBE transactions;

-- View table creation statement
SHOW CREATE TABLE transactions;

-- View all tables in the database
SHOW TABLES;

-- Delete all records (use carefully)
-- TRUNCATE TABLE transactions;

-- Drop the table (use carefully)
-- DROP TABLE transactions;
```

## Notes

-   Use backticks around column names because the CSV contains spaces
    and special characters.
-   The import command assumes the CSV columns are in the same order as
    the supplied file.
-   Use the correct absolute path for `LOAD DATA LOCAL INFILE`.
-   `LOCAL` reads the CSV from the client machine. The MySQL client and
    server may both need local infile support enabled.
-   The `PIN Code` is defined as `VARCHAR` so leading zeros are not
    lost.
-   The fraud queries identify records where the supplied `Fraud Flag`
    is true; they do not independently establish whether a transaction
    is fraudulent.
-   Run destructive commands only after taking a backup.
