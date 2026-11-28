FROM caddy:2.11.9-builder AS builder
RUN xcaddy build v2.11.9 --with github.com/caddy-dns/duckdns@v0.5.0

FROM caddy:2.11.9
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
