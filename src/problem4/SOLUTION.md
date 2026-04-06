## 1. Error: Incorrect port
- nginx/conf.d/default.conf: proxy_pass http://api:3001 → NGINX forwards to port 3001. But api/src/index.js: app.listen(3000, ...) → API listens on port 3000
- Solution: Correct again port 3000 in nginx

## 2. Error: DB connection leak
- The `release()` statement comes before `redis.set()` in the code, but after `redis.set()` throws an error, the flow jumps straight to the `catch` loop, skipping the `release`. => It make pool is exhaustive.
- Solution: Can use 

## 3. Redis without retry strategy
- When Redis restarts or the network is unstable, the client stops reconnecting => all subsequent requests fail even after Redis is back online.
- solution: add retry stategy and add more logs for redis.on to know redis connect or error

# 4. Max connections low (improvement)
- Postgres is set up with 20 connections.
- Solution: Increase to 100 

# 5. No restart policy
- No restart: unless-stopped. Any service that crashes will not recover automatically.
- Solution: Add restart: unless-stopped to all services.
