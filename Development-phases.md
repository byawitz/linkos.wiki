Linkos (pronounced `/leenkos/`) deployment will be separated into three phases. 

_This page will get updated regularly so make sure to check it._

# Alpha
The alpha stage will be focused on creating an MVP version of Linkos.
- [x] Linkos main `Dockerfile`
- [x] Development `docker-compose.yml` file
  - [x] Traefik
  - [x] PostgreSQL
  - [x] ClickHouse
  - [x] Redis
  - [x] Single cluster Kafka + KRaft
  - [ ] Linkos endpoint
  - [ ] Linkos consumer
  - [ ] Linkos scheduler
- [ ] Linkos Dashboard
  - [ ] Login
  - [ ] Add a short link
  - [ ] List of links
  - [ ] Delete link
  - [ ] Edit link
  - [ ] Link page with analytics (clicks, QR scans, country, device, top 10 referrers)
- [ ] Linkos API
  - [ ] Create user
  - [ ] Login
  - [ ] Create a short link
- [ ] Linkos link serving
  - [ ] Redirect short link
  - [ ] Send analytics to Kafka
- [ ] Linkos worker consumer
  - [ ] Save analytics data to ClickHouse

# Beta
In the beta stage, the product would be ready to use but not for production environments.
- [ ] Production `docker-compose.yml` file
- [ ] k8s Imperative & Declarative files
- [ ] Scheduler
  - [ ] Execute goal-oriented webhooks.
- [ ] QR Customizer 
- [ ] Tests
  - [ ] Stress
  - [ ] Load
  - [ ] Unit

# Stable
- [ ] Helm chart


# Notes
Linkos RFC is open and can be found [here](<https://github.com/byawitz/linkos/issues/1>)