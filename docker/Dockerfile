# A runnable, non-root image for providers that speak HTTPS.
#
# `scratch` would be smaller, but the binary is built with
# `rustls-tls-native-roots`, so it reads the system CA bundle. A scratch image
# has none, and every HTTPS provider (Infisical, Vault, cloud secret managers)
# fails the TLS handshake. Distroless static carries the CA bundle and a
# non-root user, and the binary is static, so nothing else from a base image is
# needed.
#
# The release workflow stages `linux/<arch>/secretspec` for amd64 and arm64.
FROM gcr.io/distroless/static-debian12:nonroot
ARG TARGETARCH
COPY --chmod=755 linux/${TARGETARCH}/secretspec /secretspec
ENTRYPOINT ["/secretspec"]
