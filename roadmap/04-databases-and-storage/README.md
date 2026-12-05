# Lab 4: Databases and Storage

Previous: [Lab 3](../03-networking/) · [Roadmap](../../README.md#layer-4-databases-and-storage) · Next: [Lab 5](../05-iac-cloud-gitops/)

**Goal.** Run a real database, feel what an index does, and see how storage speed changes model load time.

---

## Lab 4.1: Run Postgres in a container

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=lab -p 5432:5432 postgres:16
docker exec -it pg psql -U postgres
```

Inside `psql`:

```sql
CREATE TABLE users (id SERIAL PRIMARY KEY, email TEXT UNIQUE, created_at TIMESTAMP DEFAULT now());
CREATE TABLE orders (id SERIAL PRIMARY KEY, user_id INT REFERENCES users(id), total NUMERIC);

INSERT INTO users (email) SELECT 'user' || g || '@example.com' FROM generate_series(1, 100000) g;
INSERT INTO orders (user_id, total) SELECT (random()*99999 + 1)::int, random()*500 FROM generate_series(1, 300000);

SELECT u.email, SUM(o.total) FROM users u JOIN orders o ON o.user_id = u.id
WHERE u.email = 'user500@example.com' GROUP BY u.email;
```

## Lab 4.2: Measure an index

```sql
\timing on
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 500;   -- note the time and "Seq Scan"
CREATE INDEX idx_orders_user ON orders(user_id);
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 500;   -- now "Index Scan"
```

Answer: how much faster was it? What does the index cost you on every `INSERT`?

## Lab 4.3: Back up and restore

```bash
docker exec pg pg_dump -U postgres postgres > backup.sql
docker exec -it pg psql -U postgres -c "DROP TABLE orders;"
docker exec -i pg psql -U postgres < backup.sql
docker exec -it pg psql -U postgres -c "SELECT count(*) FROM orders;"
docker rm -f pg
```

## Lab 4.4: Vector search from the infrastructure side

Swap the image for one with [pgvector](https://github.com/pgvector/pgvector) (`pgvector/pgvector:pg16`), then:

```sql
CREATE EXTENSION vector;
CREATE TABLE docs (id SERIAL PRIMARY KEY, body TEXT, embedding vector(3));
INSERT INTO docs (body, embedding) VALUES
  ('reset your password', '[0.9,0.1,0.0]'),
  ('track your order',    '[0.1,0.9,0.1]'),
  ('refund policy',       '[0.2,0.7,0.6]');
SELECT body FROM docs ORDER BY embedding <-> '[0.15,0.85,0.2]' LIMIT 2;
```

Real embeddings have hundreds or thousands of dimensions rather than 3, but the mechanics are the same. The infrastructure questions are how large the table grows, who can read it and how it is backed up.

## Lab 4.5: Text-to-SQL access design

An agent turns "what were our top 5 customers last month?" into SQL and runs it. Write down:
- Which database user should it connect as?
- Should that user be able to `DELETE` or `DROP`?
- How would you stop one bad query from scanning a 2 TB table?

## Lab 4.6: Storage speed and model loading

Do this after you install [Ollama](https://docs.ollama.com/quickstart) in Layer 8, or now if you're curious.

```bash
ollama pull llama3.2:1b
ollama stop llama3.2:1b 2>/dev/null
time ollama run llama3.2:1b "say hi"    # cold: weights read from disk
time ollama run llama3.2:1b "say hi"    # warm: weights already in memory
```

Explain why the first run is slower, then estimate what the same effect looks like for a 140 GB model loaded from network storage onto 100 GPUs.

---

## Self-check

1. Relational vs NoSQL: name one workload that fits each.
2. What's a primary key? A foreign key?
3. What does an index speed up, and what does it slow down?
4. What is RAG, in two sentences?
5. As an infra engineer, what are your four jobs for a RAG system's database?
6. Object vs block vs file storage: which one would you use for model weights, a database disk, and a shared team folder?
7. What are training checkpoints, and why does write speed matter for them?
