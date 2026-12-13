# 15. String, Date and Mathematical Functions

**Module 02 — Intermediate SQL**

PostgreSQL provides built-in functions to transform, clean, calculate and analyze data.

| Category | AI Engineering Use Case |
|---|---|
| String functions | Text preprocessing and prompt cleaning |
| Date functions | Time-based analytics and monitoring |
| Mathematical functions | Cost calculation and performance metrics |

---

# PART 1 — String Functions

## 1. Common String Functions

| Function | Purpose | Example | Output |
|---|---|---|---|
| `UPPER()` | Uppercase | `UPPER('python')` | PYTHON |
| `LOWER()` | Lowercase | `LOWER('AI')` | ai |
| `INITCAP()` | Capitalize words | `INITCAP('machine learning')` | Machine Learning |
| `LENGTH()` | Character count | `LENGTH('Python')` | 6 |
| `TRIM()` | Remove surrounding spaces | `TRIM(' AI ')` | AI |
| `LTRIM()` | Remove leading spaces | `LTRIM(' AI')` | AI |
| `RTRIM()` | Remove trailing spaces | `RTRIM('AI ')` | AI |
| `LEFT()` | Extract left characters | `LEFT('Python',3)` | Pyt |
| `RIGHT()` | Extract right characters | `RIGHT('Python',3)` | hon |
| `REVERSE()` | Reverse string | `REVERSE('AI')` | IA |
| `REPEAT()` | Repeat string | `REPEAT('AI',3)` | AIAIAI |

## 2. String Concatenation

```sql
SELECT CONCAT('AI', ' ', 'Engineering');
```

```text
AI Engineering
```

### CONCAT_WS()

Combines strings using a specified separator.

```sql
SELECT CONCAT_WS('-', 'Python', 'SQL', 'AI');
```

```text
Python-SQL-AI
```

### Concatenation Operator

```sql
SELECT 'Applied' || ' ' || 'AI';
```

```text
Applied AI
```

---

## 3. SUBSTRING()

Extracts a portion of a string.

```sql
SELECT SUBSTRING('Machine Learning' FROM 1 FOR 7);
```

```text
Machine
```

```sql
SELECT SUBSTRING('Python' FROM 3);
```

```text
thon
```

**Important:** PostgreSQL string positions normally start from 1.

---

## 4. REPLACE()

Replaces matching text.

```sql
SELECT REPLACE(
    'I am learning Python',
    'Python',
    'PostgreSQL'
);
```

```text
I am learning PostgreSQL
```

---

## 5. SPLIT_PART()

Splits a string using a delimiter and returns a specified part.

```sql
SELECT SPLIT_PART(
    'akshit@example.com',
    '@',
    1
);
```

```text
akshit
```

```sql
SELECT SPLIT_PART(
    'akshit@example.com',
    '@',
    2
);
```

```text
example.com
```

**AI use cases:** Extracting filenames, email domains, document extensions and metadata.

---

## 6. POSITION()

Finds the starting position of a substring.

```sql
SELECT POSITION('Learning' IN 'Machine Learning');
```

```text
9
```

Returns `0` if the substring is missing.

---

## 7. REGEXP_REPLACE()

Uses regular expressions to replace matching patterns.

### Remove Extra Spaces

```sql
SELECT REGEXP_REPLACE(
    'AI    Engineering   Course',
    '\s+',
    ' ',
    'g'
);
```

```text
AI Engineering Course
```

### Remove Special Characters

```sql
SELECT REGEXP_REPLACE(
    'Hello@AI#2026!',
    '[^a-zA-Z0-9 ]',
    '',
    'g'
);
```

```text
HelloAI2026
```

### Common Regex Patterns

| Pattern | Meaning |
|---|---|
| `\s+` | One or more whitespace characters |
| `[0-9]` | Numeric digit |
| `[a-zA-Z]` | English alphabetic character |
| `[^0-9]` | Non-digit character |
| `^` | Start of string |
| `$` | End of string |
| `'g'` | Replace all matches |

Avoid English-only cleaning patterns for multilingual datasets because they can remove Gujarati, Hindi and other language content.

---

## 8. Practical AI Text Preprocessing

```sql
SELECT
    LOWER(
        TRIM(
            REGEXP_REPLACE(
                '  Machine    Learning IS   Powerful  ',
                '\s+',
                ' ',
                'g'
            )
        )
    ) AS cleaned_text;
```

**Output**

```text
machine learning is powerful
```

Preserve the original text when preprocessing documents for AI applications.

---

# PART 2 — Date and Time Functions

## 9. Common Date Functions

| Function | Purpose |
|---|---|
| `CURRENT_DATE` | Current date |
| `CURRENT_TIME` | Current time |
| `CURRENT_TIMESTAMP` | Transaction-start timestamp |
| `NOW()` | Equivalent to CURRENT_TIMESTAMP |
| `CLOCK_TIMESTAMP()` | Actual current timestamp |
| `EXTRACT()` | Extract date or time components |
| `DATE_TRUNC()` | Truncate timestamp to a specified precision |
| `AGE()` | Calculate symbolic time difference |
| `TO_CHAR()` | Format dates or numbers |
| `TO_DATE()` | Convert formatted text into a date |
| `INTERVAL` | Represent a duration |

## 10. Current Date and Time

```sql
SELECT
    CURRENT_DATE,
    CURRENT_TIME,
    CURRENT_TIMESTAMP,
    NOW();
```

### NOW vs CLOCK_TIMESTAMP

- `NOW()` remains constant within a transaction.
- `CLOCK_TIMESTAMP()` changes as actual time passes.

---

## 11. EXTRACT()

Extracts specific components from dates and timestamps.

```sql
SELECT
    EXTRACT(YEAR FROM DATE '2026-12-21') AS year,

    EXTRACT(MONTH FROM DATE '2026-12-21') AS month,

    EXTRACT(DAY FROM DATE '2026-12-21') AS day;
```

| year | month | day |
|---:|---:|---:|
| 2026 | 12 | 21 |

### Common EXTRACT Fields

| Field | Meaning |
|---|---|
| YEAR | Year |
| MONTH | Month |
| DAY | Day of month |
| HOUR | Hour |
| MINUTE | Minute |
| SECOND | Second |
| DOW | Day of week, Sunday = 0 |
| ISODOW | Day of week, Monday = 1 |
| EPOCH | Seconds from epoch or interval duration |

---

## 12. DATE_TRUNC()

Useful for grouping records into hourly, daily, weekly and monthly periods.

```sql
SELECT DATE_TRUNC(
    'month',
    TIMESTAMP '2026-12-21 14:35:20'
);
```

```text
2026-12-01 00:00:00
```

```sql
SELECT DATE_TRUNC(
    'hour',
    TIMESTAMP '2026-12-21 14:35:20'
);
```

```text
2026-12-21 14:00:00
```

### AI Example: Monthly API Cost

```sql
SELECT
    DATE_TRUNC('month', created_at) AS month,

    SUM(cost_usd) AS monthly_cost

FROM analytics.llm_requests

GROUP BY DATE_TRUNC('month', created_at)

ORDER BY month;
```

---

## 13. Date Arithmetic and INTERVAL

```sql
SELECT DATE '2026-12-21' + 7;
```

```text
2026-12-28
```

```sql
SELECT NOW() + INTERVAL '30 days';
```

```sql
SELECT NOW() - INTERVAL '24 hours';
```

### Retrieve Requests from the Last Seven Days

```sql
SELECT *
FROM analytics.llm_requests
WHERE created_at >= NOW() - INTERVAL '7 days'
  AND created_at <= NOW();
```

### Common Intervals

```sql
INTERVAL '5 minutes'
INTERVAL '2 hours'
INTERVAL '7 days'
INTERVAL '1 month'
INTERVAL '1 year'
```

---

## 14. AGE()

Calculates the difference between dates in years, months and days.

```sql
SELECT AGE(
    DATE '2026-12-21',
    DATE '2004-12-21'
);
```

```text
22 years
```

### Calculate Exact Days

```sql
SELECT
    DATE '2026-12-21' - DATE '2026-12-01'
    AS total_days;
```

```text
20
```

---

## 15. TO_CHAR() and TO_DATE()

### Format Date

```sql
SELECT TO_CHAR(
    DATE '2026-12-21',
    'DD-MM-YYYY'
);
```

```text
21-12-2026
```

### Convert String into Date

```sql
SELECT TO_DATE('21-12-2026', 'DD-MM-YYYY');
```

```text
2026-12-21
```

### Common Formatting Patterns

| Pattern | Meaning |
|---|---|
| YYYY | Four-digit year |
| MM | Month |
| DD | Day |
| MON | Short month name |
| HH24 | 24-hour format |
| MI | Minutes |
| SS | Seconds |

---

## 16. Timezone Handling

For global AI applications, use `TIMESTAMPTZ` for event timestamps and convert them into the required reporting timezone.

### UTC to Indian Standard Time

```sql
SELECT
    TIMESTAMPTZ '2026-12-21 10:00:00+00'
    AT TIME ZONE 'Asia/Kolkata';
```

```text
2026-12-21 15:30:00
```

### Daily API Requests According to Indian Time

```sql
SELECT
    (created_at AT TIME ZONE 'Asia/Kolkata')::DATE
        AS request_date,

    COUNT(*) AS total_requests

FROM analytics.llm_requests

GROUP BY request_date

ORDER BY request_date;
```

`AT TIME ZONE` converts a `TIMESTAMPTZ` into the local date and time for the specified timezone. [postgresql.org](https://www.postgresql.org/docs/current/functions-datetime.html?utm_source=chatgpt.com)

---

## 17. Calculate API Latency

```sql
SELECT
    EXTRACT(
        EPOCH FROM (
            TIMESTAMP '2026-12-21 10:00:01.500'
            -
            TIMESTAMP '2026-12-21 10:00:00.000'
        )
    ) * 1000 AS latency_ms;
```

```text
1500
```

Useful for monitoring API response duration and model inference performance.

---

# PART 3 — Mathematical Functions

## 18. Common Mathematical Functions

| Function | Purpose | Example | Output |
|---|---|---|---:|
| `ABS()` | Absolute value | `ABS(-10)` | 10 |
| `ROUND()` | Round number | `ROUND(3.456,2)` | 3.46 |
| `CEIL()` | Round upward | `CEIL(4.2)` | 5 |
| `FLOOR()` | Round downward | `FLOOR(4.8)` | 4 |
| `TRUNC()` | Remove fractional digits | `TRUNC(4.89,1)` | 4.8 |
| `POWER()` | Exponentiation | `POWER(2,3)` | 8 |
| `SQRT()` | Square root | `SQRT(25)` | 5 |
| `MOD()` | Remainder | `MOD(10,3)` | 1 |
| `SIGN()` | Number sign | `SIGN(-10)` | -1 |
| `LN()` | Natural logarithm | `LN(1)` | 0 |
| `LOG()` | Base-10 logarithm | `LOG(100)` | 2 |
| `EXP()` | Exponential | `EXP(0)` | 1 |
| `RANDOM()` | Random number | `RANDOM()` | 0 ≤ x < 1 |

## 19. ROUND vs CEIL vs FLOOR vs TRUNC

```sql
SELECT
    ROUND(4.789, 2) AS rounded,
    CEIL(4.789) AS ceiling,
    FLOOR(4.789) AS floor_value,
    TRUNC(4.789, 2) AS truncated;
```

| rounded | ceiling | floor_value | truncated |
|---:|---:|---:|---:|
| 4.79 | 5 | 4 | 4.78 |

### Negative Numbers

```sql
SELECT
    CEIL(-4.7),
    FLOOR(-4.7),
    TRUNC(-4.7);
```

| CEIL | FLOOR | TRUNC |
|---:|---:|---:|
| -4 | -5 | -4 |

---

# 20. Practical AI Mathematical Examples

## 20.1 Calculate Batch Count

Suppose:

- Total documents = 1,050
- Batch size = 32

```sql
SELECT CEIL(1050.0 / 32) AS total_batches;
```

```text
33
```

### Remaining Documents

```sql
SELECT MOD(1050, 32) AS remaining_documents;
```

```text
26
```

## 20.2 Prediction Error

```sql
SELECT ABS(95.50 - 91.25) AS absolute_error;
```

```text
4.25
```

## 20.3 Percentage Calculation

```sql
SELECT ROUND(
    875 * 100.0 / NULLIF(1000, 0),
    2
) AS accuracy_percentage;
```

```text
87.50
```

## 20.4 Euclidean Distance

Used to measure distance between numerical vectors.

\[
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
\]

```sql
SELECT SQRT(
    POWER(4 - 1, 2) +
    POWER(6 - 2, 2)
) AS distance;
```

```text
5
```

## 20.5 Random Sampling

```sql
SELECT *
FROM practice.models
ORDER BY RANDOM()
LIMIT 3;
```

Useful for small practice datasets. Sorting large tables randomly can be expensive.

---

# 21. Combined Practical: AI API Monitoring

## Step 1. Create Dataset

```sql
CREATE TEMP TABLE request_logs (
    request_id INT PRIMARY KEY,
    prompt TEXT,
    input_tokens INT,
    output_tokens INT,
    start_time TIMESTAMPTZ,
    end_time TIMESTAMPTZ,
    cost_usd NUMERIC(12,6)
);
```

```sql
INSERT INTO request_logs
VALUES
(
    1,
    '  EXPLAIN   AI  ',
    100,
    50,
    '2026-12-21 10:00:00+00',
    '2026-12-21 10:00:01.500+00',
    0.003
),
(
    2,
    '  What   is ML? ',
    200,
    100,
    '2026-12-21 11:00:00+00',
    '2026-12-21 11:00:02+00',
    0.006
);
```

## Step 2. Generate Analytics Report

```sql
SELECT
    request_id,

    LOWER(
        TRIM(
            REGEXP_REPLACE(prompt, '\s+', ' ', 'g')
        )
    ) AS cleaned_prompt,

    LENGTH(prompt) AS original_characters,

    input_tokens + output_tokens AS total_tokens,

    (start_time AT TIME ZONE 'Asia/Kolkata')::DATE
        AS request_date,

    ROUND(
        EXTRACT(EPOCH FROM (end_time - start_time))
        * 1000,
        2
    ) AS latency_ms,

    ROUND(
        cost_usd * 1000
        / NULLIF(input_tokens + output_tokens, 0),
        6
    ) AS cost_per_1000_tokens

FROM request_logs

ORDER BY request_id;
```

### Expected Output

| ID | Cleaned Prompt | Tokens | Latency | Cost/1K |
|---:|---|---:|---:|---:|
| 1 | explain ai | 150 | 1500 | 0.020000 |
| 2 | what is ml? | 300 | 2000 | 0.020000 |

---

# 22. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Using Python-style zero-based string positions | Start from position 1 |
| Confusing character count with token count | Use the model's tokenizer for tokens |
| Removing multilingual characters during cleaning | Use language-appropriate patterns |
| Using `MM` for minutes | Use `MI` |
| Grouping by month number across multiple years | Use `DATE_TRUNC('month', ...)` |
| Ignoring timezone boundaries | Specify reporting timezone |
| Using integer division | Include decimal operands |
| Confusing ROUND and TRUNC | Understand rounding behaviour |
| Dividing by zero | Use NULLIF |
| Rounding financial values too early | Preserve sufficient calculation precision |

---

# 23. Practice Problems

## 🟢 Beginner

1. Convert all model names to uppercase.
2. Convert provider names to lowercase.
3. Calculate the character length of every model name.
4. Extract the first five characters of a string.
5. Remove leading and trailing spaces from a prompt.
6. Extract the domain from an email address.
7. Display the current date and timestamp.
8. Extract the current year, month and day.
9. Calculate the date 90 days from today.
10. Round model accuracy to one decimal place.

## 🟡 Intermediate

11. Remove extra whitespace from multilingual prompts.
12. Extract file extensions from document filenames.
13. Calculate model latency in seconds.
14. Calculate the number of batches required for 15,750 documents with batch size 64.
15. Calculate the absolute difference between model accuracy and average accuracy.
16. Retrieve API requests received within the last 24 hours.
17. Calculate monthly token consumption.
18. Calculate the subscription expiration date after 30 days.
19. Convert UTC timestamps into Indian Standard Time.
20. Calculate cost per 1,000 tokens while preventing division by zero.

---

## 🔴 Advanced

### Problem 21. AI Text Preprocessing Pipeline

Create a table containing raw prompts.

```sql
CREATE TEMP TABLE raw_prompts (
    prompt_id INT,
    content TEXT
);
```

```sql
INSERT INTO raw_prompts
VALUES
    (1, '  HELLO    AI   '),
    (2, 'Machine   Learning!!!'),
    (3, '   Python   Programming  '),
    (4, ''),
    (5, NULL),
    (6, 'ગુજરાતી ભાષા');
```

Generate:

- Original text
- Cleaned text
- Original character count
- Cleaned character count
- Missing or blank text indicator
- Approximate whitespace-separated word count

Preserve multilingual content.

### Problem 22. API Performance Dashboard

Using `request_logs`, calculate:

- Daily API requests
- Average latency in milliseconds
- Maximum latency
- Total token usage
- Total API cost
- Average cost per request
- Cost per 1,000 tokens
- Average output tokens per second

### Problem 23. AI Subscription Management

Create a subscription table containing:

```text
user_id
subscription_date
plan_duration_days
monthly_cost
```

Calculate:

- Expiration date
- Remaining days
- Expired subscriptions
- Subscriptions expiring within seven days
- Formatted expiration dates
- Subscription status using CASE

### Problem 24. Model Performance Metrics

Create a table containing actual and predicted numerical values.

Calculate:

**Mean Absolute Error (MAE)**

\[
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y_i}|
\]

**Mean Squared Error (MSE)**

\[
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y_i})^2
\]

**Root Mean Squared Error (RMSE)**

\[
RMSE=\sqrt{MSE}
\]

Use `ABS()`, `POWER()`, `AVG()` and `SQRT()`.

---

# 24. Interview Questions

1. What is the difference between CHAR_LENGTH and OCTET_LENGTH?
2. What is the difference between REPLACE and REGEXP_REPLACE?
3. How do you extract a domain from an email address?
4. What is the difference between CONCAT and `||`?
5. What is the difference between NOW and CLOCK_TIMESTAMP?
6. What is the difference between EXTRACT and DATE_TRUNC?
7. How do you calculate monthly API usage?
8. How do you calculate the difference between two timestamps in milliseconds?
9. What is the difference between ROUND, FLOOR, CEIL and TRUNC?
10. How do you calculate the number of required inference batches?
11. How would you calculate MAE and RMSE using SQL?
12. Why is timezone handling important for global applications?

**Notes:** `15-string-date-mathematical-functions.md`

**Practice:** `15-string-date-math-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| LOWER, TRIM, LENGTH | Very High |
| REGEXP_REPLACE | Very High |
| SPLIT_PART | High |
| DATE_TRUNC | Very High |
| EXTRACT | Very High |
| INTERVAL | Very High |
| Timezone handling | Very High |
| ROUND, CEIL, FLOOR | High |
| ABS, POWER, SQRT | High |
| Mathematical evaluation metrics | High |
| Date formatting | Medium |
