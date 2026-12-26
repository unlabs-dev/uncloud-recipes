FROM node:24.24.0-bookworm-slim AS generate
USER node
WORKDIR /home/node
RUN npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.34.0 \
    --init --forecast --separate-state

FROM node:24.24.0-bookworm-slim
WORKDIR /app
COPY --from=generate --chown=root:root /home/node/forecast-worker/ ./
# Docker copies these permissions to the empty local volume on its first mount.
RUN chmod -R a+rX . && chown node:node first-job/state && chmod 700 first-job/state
USER node
CMD ["node", "first-job/worker.mjs", "serve", "--timeout-ms", "120000"]
