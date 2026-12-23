# syntax=docker/dockerfile:1
FROM node:26-bookworm-slim@sha256:4a5807762790d6e489c993634938788d597859e636be4c5219f4f3690119ba2f AS frontend
WORKDIR /frontend
COPY frontend/package.json frontend/package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --no-audit --no-fund
COPY frontend/ ./
# The out dir is given here, so this stage does not depend on the repository layout that vite.config.ts assumes.
RUN npm run build -- --outDir /out --emptyOutDir

FROM mcr.microsoft.com/dotnet/sdk:11.0.101-resolute@sha256:d50f6bd1a60bcc7a16eb0ea542e5663a7ddba5308a35f106c53e5c4465873831 AS build
WORKDIR /src
COPY global.json Directory.Build.props Directory.Packages.props ./
COPY BobFx.Core/BobFx.Core.csproj BobFx.Core/
COPY BobFx.Core/packages.lock.json BobFx.Core/
# The package folder is a cache mount, not part of this layer: it can be empty while the layer is still cached.
RUN --mount=type=cache,target=/root/.nuget/packages dotnet restore BobFx.Core/BobFx.Core.csproj --locked-mode
COPY BobFx.Core/ BobFx.Core/
COPY --from=frontend /out/ BobFx.Core/wwwroot/ui/
# Declared after the restore, so a release version does not invalidate the restore layer.
ARG BUILD_CONFIGURATION=Release
ARG VERSION=0.0.0-local
# Publish restores again, still locked: the package cache mount may have been emptied since the restore layer was built.
RUN --mount=type=cache,target=/root/.nuget/packages dotnet publish BobFx.Core/BobFx.Core.csproj -c $BUILD_CONFIGURATION -o /app/publish /p:RestoreLockedMode=true /p:UseAppHost=false /p:Version=$VERSION /p:SkipFrontendBuild=true

FROM mcr.microsoft.com/dotnet/aspnet:10.0.16-noble@sha256:48d998547a4ababd526e52f9d11420393ca8671648025978813ec7f46feae8b4 AS base
USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends --only-upgrade apt libapt-pkg6.0t64 libc6 libc-bin \
    && for package in libc6 libc-bin; do \
         dpkg --compare-versions "$(dpkg-query -W -f='${Version}' "$package")" ge '2.39-0ubuntu8.13' || exit 1; \
       done \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
RUN mkdir -p /app/data && chown $APP_UID:$APP_UID /app/data
ENV ASPNETCORE_HTTP_PORTS=8080 BOBFX_HEALTH_URL=http://127.0.0.1:8080/health/ready
EXPOSE 8080
USER $APP_UID
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD curl --fail --silent --show-error --max-time 3 -H "Host: ${AllowedHosts%%;*}" "$BOBFX_HEALTH_URL" || exit 1

FROM base AS final
ARG VERSION=0.0.0-local
ARG REVISION=local
LABEL org.opencontainers.image.title="BobFX" org.opencontainers.image.version=$VERSION org.opencontainers.image.revision=$REVISION org.opencontainers.image.source="https://github.com/SCarlsen7757/BobFX"
COPY --from=build --chown=$APP_UID:$APP_UID /app/publish .
ENTRYPOINT ["dotnet", "BobFx.Core.dll"]
