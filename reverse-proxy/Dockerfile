from nginx

arg DOMAIN_NAME

env DOMAIN_NAME=${DOMAIN_NAME}
env SUB_DOMAINS plex,mattermost,nextcloud

add default.conf /etc/nginx/conf.d/default.conf

run sed -i "s/<DOMAIN_NAME>/${DOMAIN_NAME}/g" /etc/nginx/conf.d/default.conf
run nginx
run apt update && \
	apt install -y python3-certbot-nginx

entrypoint \
	nginx & \
	export DOMAINS=$(echo "$SUB_DOMAINS" | sed "s/\(,\|$\)/.${DOMAIN_NAME}\1/g") && \
	certbot \
		--nginx \
		--non-interactive \
		--agree-tos \
		-m ${EMAIL} \
		-d "${DOMAINS}"; \
	while true; do \
		certbot renew; \
		sleep 24h; \
	done
