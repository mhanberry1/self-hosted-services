from ubuntu

# Install dependencies
run \
	apt update && \
	apt install -y wget

# Install plex
run \
	wget https://downloads.plex.tv/plex-media-server-new/1.43.6.11212-fa660d0cd/debian/plexmediaserver_1.43.6.11212-fa660d0cd_amd64.deb && \
	dpkg -i *.deb

# Configure environment
run \
	useradd plex

# Clean up
run \
	rm *.deb && \
	apt remove -y wget && \
	apt clean

# Sometimes plex fails to start, so start it twice
cmd \
	/usr/lib/plexmediaserver/lib/plexmediaserver.init start && \
	/usr/lib/plexmediaserver/lib/plexmediaserver.init start && \
	tail -f /dev/null
