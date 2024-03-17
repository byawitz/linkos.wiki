Linkos (pronounced `/leenkos/`) deployment will be separated into three phases. 

_This page will get updated regularly so make sure to check it._

<details>
<summary> 
✅ Alpha
</summary>

The alpha stage will be focused on creating an MVP version of Linkos.
- [x] Linkos main `Dockerfile`
- [x] Development `docker-compose.yml` file
  - [x] Traefik
  - [x] PostgreSQL
  - [x] ClickHouse
  - [x] Redis
  - [x] Single cluster Kafka + KRaft
  - [x] Linkos endpoint
  - [x] Linkos webhook consumer
  - [x] Linkos analytics consumer
  - [x] Linkos scheduler
- [x] Linkos API
  - [x] Token Middleware
  - [x] Create a user
  - [x] Token Login
  - [x] Create a short link
  - [x] Delete link
  - [x] Update link
  - [x] Link page details
  - [x] Appwrite Middleware
- [x] Linkos Dashboard
  - [x] Token Login
  - [x] Appwrite Login 
  - [x] Add a short link
  - [x] List of links
  - [x] Delete link
  - [x] Edit link destination and slug
  - [x] Link page with analytics (clicks, QR scans, country, device, top 10 referrers)
  - [x] Move network requests into network helper.
- [x] Linkos link serving
  - [x] Redirect short link
  - [x] Link to Redis
  - [x] Send analytics to Kafka
- [x] Linkos worker consumer
  - [x] Save analytics data to ClickHouse
- [x] Database seeder for generating a huge amount of demo data.
- [x] Production `docker-compose.yml` file

## ⍶ release
- [x] e2e tests
- [x] released at 03/11/2024
</details>



# Beta
The product would be ready to use in the beta stage but not for production environments.
- [x] Redirect for home empty URL.
- [x] 404 page
- [x] Deciding on delete
- [x] Refactoring
- [x] Localize
- [ ] Linkos Dashboard
  - [ ] General analytics in the dashboard
  - [ ] Password reset
  - [ ] Campaigns
  - [ ] Custom Domains
  - [ ] QR Customizer 
  - [ ] Link options
    - [x] Private
    - [x] Expiration
    - [x] L redirect
    - [x] Plus page
    - [ ] Webhooks
    - [ ] Targeting device & Geo
    - [ ] Tags
    - [x] Monitor
    - [ ] UTM Builder
    - [ ] Parameter passing
  - [ ] CVS Importer 
  - [ ] Tokens
  - [ ] Backups
  - [ ] Realtime dashboard in the main dashboard page.
- [ ] Linkos API
  - [ ] Dashboard analytics 
  - [ ] Campaigns
    - [ ] 🧪 Test
  - [ ] Custom Domains
  - [ ] QR Customizer 
  - [ ] Link options
    - [x] Private
    - [x] Expiration
    - [x] I redirect
    - [x] Plus page
    - [ ] Webhooks
    - [ ] Targeting device & Geo
    - [ ] Tags
    - [ ] Monitor
    - [x] Parameter passing
    - [ ] 🧪 Test
  - [ ] CVS Importer (to Kafka)
    - [ ] 🧪 Test
  - [ ] Tokens
    - [ ] 🧪 Test
  - [ ] Backups
    - [ ] 🧪 Test
- [ ] Going over `// TODO:`
- [ ] Level-based access by role
  - [ ] 🧪 Test
- [ ] Scheduler
  - [ ] Execute goal-oriented webhooks.
- [ ] Analytics Consumer
  - [ ] Publish to a [`soketi`](https://docs.soketi.app/) channel so it will be available in the dashboard main screen realtime area.
- [ ] Adding documentation. 
- [ ] `CORS` protection for API
- [ ] Quick link add (also through the extension]
- [ ] Chrome extension
  - [ ] Default API, short link quick action, go to the dashboard
  - [ ] All servers add a link by one and "go to dashboard" for each one
  - [ ] Settings, adding server and set as default
- [ ] Optimizing Linkos main `Dockerfile`

## β release
- [ ] e2e tests
- [ ] released at ______

# Stable
- [ ] Rate limiter (also for password)
- [ ] Redesign static pages (password, I, Plus, 404)
- [ ] Tests
  - [ ] Stress
  - [ ] Load
  - [ ] Unit
- [ ] k8s Imperative & Declarative files
- [ ] Helm chart
- [ ] Project overview and checking for missing parts.

# Notes
Linkos RFC is open and can be found [here](<https://github.com/byawitz/linkos/issues/1>)