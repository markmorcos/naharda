# Umami (self-hosted analytics for naharda.com). Pinned by version + digest so a
# rebuild can never silently pull a different upstream image; Dependabot
# (docker) proposes bumps.
#
# 3.5.1 bundles next 16.4.6 / react ^19.3.1, which fixes the Next.js RCEs
# (GHSA-673q-mjm6-r5xr `use cache` typed arrays, GHSA-vcvr-r3jv-pc5j next/og,
# GHSA-2464-fhr4-w9xw image optimizer) and the Nov 2026 batch. The previously
# deployed image (`postgresql-latest` at the time) ran next 16.2.x.
FROM ghcr.io/umami-software/umami:3.5.1@sha256:3a7d6bc4a873db874c0674fd38cddb2507d416dc7beccacd19e2d196d02222a0
