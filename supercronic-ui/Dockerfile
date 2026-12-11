# syntax=docker/dockerfile:1-labs 

FROM alpine:latest

EXPOSE 80

ARG TARGETARCH

RUN apk add --no-cache \
	# cron
	supercronic \
	# curl & https
	curl ca-certificates \
	# timezone
	tzdata
	
# logdy
ADD --chmod=755 https://github.com/logdyhq/logdy-core/releases/latest/download/logdy_linux_${TARGETARCH} /usr/local/bin/logdy
  
COPY --parents docker/./* /
  
CMD ["/entrypoint.sh"]