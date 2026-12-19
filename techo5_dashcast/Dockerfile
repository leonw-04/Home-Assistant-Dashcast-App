# Keep Dashcast itself upstream and pinned to a tested release.
FROM ghcr.io/huskerminion/techo5-dashcast:v1.6.82

# The upstream Compose setup allocates 256 MB to /dev/shm. Home Assistant
# Supervisor app configuration does not expose Docker's shm_size setting.
# This launcher tells Chromium to use its writable temporary directory instead.
USER root
COPY headless-shell-wrapper /usr/local/bin/headless-shell-wrapper
RUN chmod 0755 /usr/local/bin/headless-shell-wrapper

ENV CHROME=/usr/local/bin/headless-shell-wrapper

# Match the unprivileged user used by the upstream Dashcast image.
USER 65534:65534
