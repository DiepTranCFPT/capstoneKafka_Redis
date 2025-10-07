FROM redis:7.2-alpine
# Railway cấp biến PORT. Bind 0.0.0.0:$PORT, dùng REDIS_PASSWORD từ env.
CMD ["sh", "-c", "redis-server --requirepass ${REDIS_PASSWORD:-supersecretpassword} --bind 0.0.0.0 --port ${PORT:-6379}"]
