# Use case: Marco and the gym management application

Marco wants an application to manage several gyms: members, courses, bookings and confirmation emails. He writes no code. He describes the idea to Claude, who uses the Necsora catalog to avoid rebuilding what already exists, and the deployer to start the result locally.

## Goal

A working gym application made of ready-made modules plus one new component, `gym-manager`, which holds the logic specific to gyms.

## The actors

| Actor | What it does |
| --- | --- |
| Marco | Decides what to build, provides the secrets and approves |
| Claude | Queries the catalog, writes the missing component, composes and verifies the application |
| Catalog ([`necsora-catalog`](https://github.com/Necsora-community/necsora-catalog)) | Lists the available modules, their contracts and the compatible versions |
| Deployer ([`necsora-deployer`](https://github.com/Necsora-community/necsora-deployer)) | Turns the `application.yaml` into a `docker-compose.yaml` for local startup |

## The flow

1. **Marco describes the idea.** "I want to manage several gyms, with members, courses and bookings, and a confirmation email when someone books."
2. **Claude searches the catalog** (through MCP: `searchComponents`, `getComponent`, `findEventProducers`). It finds `necsora-identity`, which manages users, roles and login and emits the `user.created` event. The real catalog has no notifications module: Claude tells Marco, and the email will be handled inside `gym-manager` or in a new component.
3. **Claude writes `gym-manager`**, the missing piece, following the [`necsora-conventions`](https://github.com/Necsora-community/necsora-conventions): a `component.yaml` that declares what it offers (a courses and bookings API, the `booking.created` event), what it listens to (`user.created`) and what it needs (Postgres, a broker, `necsora-identity`), plus the OpenAPI file, event schemas, `Dockerfile` and `docker-compose.yaml`. Each gym is an application tenant (`security.tenancy: multi`), for example `/v1/tenants/fit-point/members`. Claude checks it with `necsora-validate component.yaml --check-files` until there are no errors.
4. **Claude composes the application.** `draftApplication` produces an `application.yaml` with compatible versions, bound resources and a list of `CHANGE_ME` values to fill in. `gym-manager` enters as a local component (`source: ./gym-manager`). `validateApplication` confirms the result is valid.
5. **Marco provides what only he can give.** Secrets, such as the signing key of `necsora-identity`, go in a `.env` file, never in the code or in the `application.yaml`.
6. **The deployer generates the local environment.** It reads the manifests from the catalog, validates again and writes one service per component, plus Postgres, NATS and Mailpit to see the test emails. `gym-manager` is built from its own folder.
7. **Marco tries it.** A user signs up: `necsora-identity` emits `user.created` and `gym-manager` creates the member record. A booking emits `booking.created` and the confirmation email goes out.

```bash
necsora-deploy application.yaml --catalog http://localhost:8080 -o deploy
docker compose -f deploy/docker-compose.yaml up
```

## What exists and what is missing

| Part | Status |
| --- | --- |
| Search, version resolution, drafting and validation of the `application.yaml` in the catalog | Works |
| Component rules and validator in `necsora-conventions` | Works |
| Local compose generation and startup, tried with `necsora-identity` | Works |
| Manifests read from the catalog over HTTP | Works |
| Local components built from their own `docker-compose.yaml` or `Dockerfile` | Works |
| Gateway (`gateway.yaml`, token validation), `replicas`, `provider` | Missing |
| Notifications module in the catalog | Missing |
| Production: the deployer generates local environments only, with `AUTH_MODE=none` | Missing |

## Before you start

- The module images must be public on ghcr, or Marco must run `docker login ghcr.io`. The `necsora-identity` and `necsora-catalog` images are public.
- A module declared with `source:` needs no published image: the deployer builds it from its folder.
- Names in the real catalog are the real ones: the identity module is called `necsora-identity`, and the `requires.components` of `gym-manager` must point to that name.
- Secrets are never written in the `application.yaml`: `secretRef` only says which variables the module expects.
