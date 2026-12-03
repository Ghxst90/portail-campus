# Image de base Nginx avec un tag PRÉCIS (jamais "latest").
# La variante alpine est légère : bien pour le petit disque. 
FROM nginx:1.28.0-alpine

LABEL description="Portail du campus - Groupe 07"

# Remplace la configuration par défaut de Nginx par la nôtre
COPY default.conf /etc/nginx/conf.d/default.conf

# Copie la page dans le dossier servi par Nginx 
COPY index.html /usr/share/nginx/html/index.html 

# Documente le port utilisé (il n'est pas publié pour autant) 
EXPOSE 80
