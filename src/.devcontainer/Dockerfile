FROM mcr.microsoft.com/devcontainers/base:alpine

RUN apk add --no-cache nodejs npm \
 && npm install -g pnpm yarn \
 && npm cache clean --force
