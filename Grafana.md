```
docker run \
  -d \
  -p 3000:3000 \
  --name=grafana \
  -e "GF_SERVER_ROOT_URL=http://grafana-dev.zinnion.com" \
  -e "GF_SECURITY_ADMIN_PASSWORD=Br@sa154" \
  -v grafana-storage:/var/lib/grafana \
  grafana/grafana
```