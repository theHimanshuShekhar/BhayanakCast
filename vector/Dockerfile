# syntax=docker/dockerfile:1

# Log shipper (ADR 9 addendum): reads the app container's stdout through the Docker socket and
# sends it to VictoriaLogs. See docs/deploy.md ("Logs").
# Reproducible build: the base is pinned by digest (the tag stays for readers; Docker resolves the
# digest), and Dependabot opens PRs for it (docs/deploy.md, "Pinned images").
FROM timberio/vector:0.63.0-alpine@sha256:de96ff111a4a060b655d75d0d2a3ced2e6d8c83399803b726e4800fc2a1dd343
COPY vector.yaml /etc/vector/vector.yaml
CMD ["--config", "/etc/vector/vector.yaml"]
