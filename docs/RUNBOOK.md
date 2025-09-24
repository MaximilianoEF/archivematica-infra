- Servicios: archivematica-dashboard, -mcp-server, -mcp-client, -storage-service.
- Nginx: revisar vhosts traídos a ./nginx.
- Comandos útiles:
  systemctl status archivematica-dashboard
  systemctl restart archivematica-dashboard archivematica-mcp-server archivematica-mcp-client archivematica-storage-service
  nginx -t && systemctl reload nginx
