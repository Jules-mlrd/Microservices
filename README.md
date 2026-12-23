<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.webp"><img src=".github/assets/banner-light.webp" alt="MicroShop, a shop split into Flask microservices" width="100%"></picture>
</p>

Coursework for the microservices module of the ESME engineering course (2025). **MicroShop** is a small online shop
whose back end is split into independent Flask services behind an API gateway, with token-based authentication.

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/screens-dark.webp"><img src=".github/assets/screens-light.webp" alt="Login, products, user management and payment pages"></picture>

## Architecture

```mermaid
flowchart LR
  B["Browser<br/>HTML + JavaScript"] --> G["API gateway · :5000<br/>serves the front end<br/>checks the JWT"]
  G --> A["auth-service · :8001<br/>login, refresh, logout"]
  G --> U["user-service · :8002<br/>user management"]
  G --> O["orders-service · :8003<br/>products and orders"]
  A --- DA[("SQLite")]
  U --- DU[("SQLite")]
  O --- DO[("SQLite")]
```

- Each service owns its **own database** and is reached only through the gateway.
- **Authentication**: logging in returns a short-lived JWT access token (1 hour) and a refresh token (30 days). The
  gateway verifies the signature on every protected route (Authlib). The API exchanges a valid refresh token for a new
  access token, and logging out revokes the refresh token; when a token is rejected, the front end sends the user back
  to the login page.
- **Infrastructure as code**: `tp1-terraform-ecommerce/` deploys the containers of an e-commerce app with Terraform and
  the Docker provider.

The detailed design (request flows, token structure, service APIs) is documented in French in
[ARCHITECTURE.md](ARCHITECTURE.md).

## Run it locally

```bash
docker compose up --build        # or ./start-services.sh (start-services.ps1 on Windows)
# then open http://localhost:5000 and sign in with the default account admin / admin
```

The signing key and the default account are development values for the lab; a real deployment would read the key from
the environment and remove the default account.

<details>
<summary>🇫🇷 En bref</summary>

TP microservices de l'ESME (2025) : une petite boutique dont le back-end est découpé en services Flask indépendants
(authentification par JWT avec jetons de rafraîchissement, utilisateurs, commandes), chacun avec sa base SQLite,
derrière une passerelle API. Lancement par Docker Compose, et un TP Terraform qui déploie des conteneurs. Détails :
[ARCHITECTURE.md](ARCHITECTURE.md).

</details>
