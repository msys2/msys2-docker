FROM ghcr.io/msys2/msys2-docker-build-base AS build

# Install MSYS2
RUN apt update && apt install -y zstd curl
RUN mkdir -p /tmp/msys64
RUN curl --fail -L 'https://github.com/msys2/msys2-installer/releases/download/nightly-x86_64/msys2-base-x86_64-latest.tar.zst' | tar -x --zstd -C /tmp/ --no-same-owner

FROM debian:trixie

# Copy over wine and install the runtime deps
RUN apt update \
    && apt install -y --no-install-recommends wine64 ca-certificates \
    && apt remove -y wine64 libwine \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /wine /
RUN ldconfig

# Avoid "tzset" startup warning + and wineboot crashing
# Suppress Gecko/Mono install prompts (not needed in container)
ENV TZ=UTC
ENV WINEDLLOVERRIDES="mshtml=d;mscoree=d"

# Give Wine's Wayland probe a private runtime directory, even without a display,
# Otherwise it complains about the missing runtime directory.
ENV XDG_RUNTIME_DIR=/run/user/0
RUN install -d -m 0700 "$XDG_RUNTIME_DIR"

# XXX: otherwise things hang
RUN WINEDEBUG=-all wineboot --init && wineserver --wait

# Use Wayland/X11 when a compFositor is available, or the null driver when headless.
RUN WINEDEBUG=-all wine reg add 'HKCU\Software\Wine\Drivers' /v Graphics /t REG_SZ /d wayland,x11,null /f \
    && wineserver --wait

# Copy over MSYS2
COPY --from=build /tmp/msys64 /root/.wine/drive_c/msys64

# Not strictly necessary, let's skip it for now
RUN sed -i 's/--refresh-keys/--version/g' '/root/.wine/drive_c/msys64/etc/post-install/07-pacman-key.post'

# Disable space checks to speed up package installation
RUN sed -i /root/.wine/drive_c/msys64/etc/pacman.conf -e 's/^CheckSpace/#CheckSpace/g'

COPY ./msys2 /usr/bin/msys2
RUN chmod +x /usr/bin/msys2

# Run for the first time
RUN msys2 -c " "

WORKDIR /root/.wine/drive_c/msys64/home/root
CMD ["msys2"]
