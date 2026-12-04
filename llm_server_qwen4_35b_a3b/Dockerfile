# syntax=docker/dockerfile:1.7
# Strata para Qwen4-35B-A3B.
#
# Strata soporta Qwen4 desde v0.2.26 (04/12/2026), pero todavía no hay imagen
# Docker oficial de esa versión (la última en ghcr es 0.2.24, sin Qwen4).
# Esta imagen parte de la oficial 0.2.24-cuda13 y le instala los binarios
# del release v0.2.26 (checksums de SHA256SUMS.txt del release, verificados
# por Docker con ADD --checksum):
#   - control 0.1.74.1 (CLI/servidor Python con la familia qwen4-35b-a3b)
#   - motor shape q4_lite 0.1.74 (strata-q4-lite + strata para los GGUF de Qwen4)
# Reemplazar por ghcr.io/niko1221/strata:0.2.26-cuda13 cuando se publique.
ARG BASE_IMAGE=ghcr.io/niko1221/strata:0.2.24-cuda13

# ---- Etapa de descarga: los tarballs no quedan en la imagen final.
FROM ${BASE_IMAGE} AS fetch
ADD --checksum=sha256:62de4006570bc270df2aae22432e78506812d99f9cfd2062d8d7d6798b12f7bd \
    https://github.com/Niko1221/Strata/releases/download/v0.2.26/strata-control-0.1.74.1-linux-x86_64.tar.gz \
    /tmp/control.tgz
ADD --checksum=sha256:5247077894851509c3d8f2cb44f4d67a7bcdf780b5cd0050cf767868f6090ebd \
    https://github.com/Niko1221/Strata/releases/download/v0.2.26/strata-q4-lite-0.1.74-linux-x86_64-cuda-cuda13.tar.gz \
    /tmp/q4lite.tgz
RUN mkdir -p /out/terminal /out/q4_lite \
    && tar xzf /tmp/control.tgz -C /out/terminal \
    && tar xzf /tmp/q4lite.tgz -C /out/q4_lite

# ---- Imagen final.
FROM ${BASE_IMAGE}
RUN rm -rf /opt/strata/terminal
COPY --from=fetch /out/terminal /opt/strata/terminal
COPY --from=fetch /out/q4_lite /opt/strata/components/shapes/q4_lite/engine/0.1.74-linux-x86_64-cuda-cuda13
RUN /opt/strata/terminal/bin/strata --version

COPY entrypoint.sh /opt/strata/entrypoint-qwen4.sh
RUN chmod 0755 /opt/strata/entrypoint-qwen4.sh

EXPOSE 8080
STOPSIGNAL SIGTERM
ENTRYPOINT ["/usr/bin/tini", "--", "/opt/strata/entrypoint-qwen4.sh"]
CMD ["run"]
