# Caddy with the Cloudflare DNS-01 provider. Stock `caddy:alpine` ships no DNS
# modules, so `acme_dns cloudflare` fails to parse. Built on the host for the
# tailnet stack only; never part of the production deploy path.
FROM caddy:2-builder-alpine AS builder
RUN xcaddy build --with github.com/caddy-dns/cloudflare

FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
