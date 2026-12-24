# kubu-catalog

Community application catalog for [Kubu](https://github.com/wysentanu/kubu) — pure Docker Compose v2 manifests with real offline app logos, converted from Runtipi's `migrated` appstore (**267 apps**).

## Add to Kubu

```bash
kubu catalog add community --url https://github.com/wysentanu/kubu-catalog.git --priority 1
kubu catalog sync
```

Or use a local checkout:

```bash
kubu catalog add community --path /home/<user>/projects/kubu-catalog --priority 1
kubu catalog sync
```

## Validate Locally

```bash
# Schema, manifest, icon, and Compose YAML checks (plus `kubu validate` if kubu is installed)
./scripts/validate.sh

# Full validation including `docker compose config -q` on every app
./scripts/validate.sh --docker
```

## Structure

Each app lives under `apps/<app-id>/`:

```text
apps/<app-id>/
├── app.yaml       # Display metadata, expose spec, env form schema, local icon filename
├── compose.yaml   # Pure Docker Compose v2 (no Runtipi dialect)
├── logo.jpg       # Offline app logo image served directly by Kubu
└── README.md      # Optional app notes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
