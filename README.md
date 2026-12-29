# Postgres-Payment-Concurrency
Measures how PostgreSQL isolation levels and locking affect the speed and correctness of concurrent payments.

When many payments hit the same account at once, which strategy keeps the balance correct, and what is the cost in speed?
