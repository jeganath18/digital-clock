FROM nginxinc/nginx-unprivileged:stable-alpine

COPY ["index.html", "script.js", "style.css", "clock-history (1).svg", "LICENSE", "/usr/share/nginx/html/"]

USER 10001:10001
EXPOSE 8080
