# Portail web (fichiers statiques), servi derrière l'API Gateway. Fichiers copiés dans
# l'image : pas de montage depuis le poste (un dossier synchronisé, iCloud par exemple,
# provoque des erreurs d'E/S).
FROM nginx:1.27-alpine
COPY portal-web/nginx.conf /etc/nginx/conf.d/default.conf
COPY portal /usr/share/nginx/html
RUN chmod -R a+rX /usr/share/nginx/html /etc/nginx/conf.d && nginx -t
