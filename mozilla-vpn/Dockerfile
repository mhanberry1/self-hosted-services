FROM alpine

arg VERSION V2.35.0

# Install dependencies
run
	apk add --no-cache dpkg && \
	wget "https://github.com/mozilla-mobile/mozilla-vpn-client/releases/download/${VERSION}/mozillavpn.deb" && \
	dpkg -i mozilavpn.deb

# Clean up
run
	apk remove dpkg && \
	rm mozillavpn.deb
