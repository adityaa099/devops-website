# Website image: Nginx serving the static site and proxying /api/ to the API container.
FROM nginx:1.27-alpine

# Replace the default site with ours.
RUN rm -f /etc/nginx/conf.d/default.conf
# Copy every file in this folder, so any static site placed here is served
# (Dockerfile and .dockerignore are excluded by .dockerignore).
COPY . /usr/share/nginx/html/
RUN mv /usr/share/nginx/html/nginx.conf /etc/nginx/conf.d/site.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["wget", "-q", "-O", "/dev/null", "http://127.0.0.1/healthz"]