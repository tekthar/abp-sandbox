# AbpSandbox's runner (docs/adr/0002): the init and courier containers of a cloud task. Pin the base by digest, and
# publish this image to the cloud's registry by digest; the provider's settings name it.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache curl busybox-static \
 && addgroup -g 65520 courier \
 && adduser -D -H -u 65520 -G courier courier
COPY init.sh courier.sh work.sh /abp/
RUN chmod 0555 /abp/init.sh /abp/courier.sh /abp/work.sh
