# syntax=docker/dockerfile:1

# https://github.com/etcd-io/etcd
FROM gcr.io/etcd-development/etcd:v3.7.4 AS etcd

# https://hub.docker.com/_/ubuntu
FROM ubuntu:resolute-20261123
LABEL maintainer="https://github.com/lwmacct"
ARG DEBIAN_FRONTEND=noninteractive
ARG TARGETARCH
SHELL ["/bin/bash", "-lc"]

RUN <<'RUN_EOF'
set -eux
echo "配置构建期 apt 源"
cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/ubuntu.sources.origin
sed -i \
  -e 's@//.*archive.ubuntu.com@//azure.archive.ubuntu.com@g' \
  -e 's@//ports.ubuntu.com@//azure.ports.ubuntu.com@g' \
  -e 's@//security.ubuntu.com@//azure.archive.ubuntu.com@g' \
  /etc/apt/sources.list.d/ubuntu.sources
cat /etc/apt/sources.list.d/ubuntu.sources
apt-get update
apt-get install -y --no-install-recommends ca-certificates curl wget sudo pcp gnupg
apt-get clean
rm -rf /var/lib/apt/lists/*
echo "设置 PS1"
cat >> /root/.bashrc <<"EOF"
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;33m\]\u\[\033[00m\]@\[\033[01;35m\]\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
EOF
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "语言/时间"
apt-get update
apt-get install -y --no-install-recommends locales fonts-wqy-zenhei fonts-wqy-microhei tzdata
locale-gen zh_CN.UTF-8 en_US.UTF-8
update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 LANGUAGE=en_US.UTF-8
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
echo "Asia/Shanghai" > /etc/timezone
apt-get clean
rm -rf /var/lib/apt/lists/*
echo
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "基础软件包"
apt-get update
apt-get dist-upgrade -y
apt-get install -y --no-install-recommends \
  tini supervisor cron vim git jq bc tree zstd zip unzip xz-utils tzdata lsof expect tmux perl sshpass \
  util-linux bash-completion dosfstools e2fsprogs parted dos2unix kmod pciutils moreutils psmisc \
  openssl openssh-server nftables iptables iproute2 iputils-ping net-tools ethtool socat telnet mtr rsync nfs-common \
  sysstat iftop htop iotop dstat
rm -rf /*-is-merged
apt-get clean
rm -rf /var/lib/apt/lists/*
echo
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "常用包安装: 语言与编译工具链"
apt-get update
apt-get install -y --no-install-recommends \
  openjdk-17-jdk \
  build-essential g++ gcc clang make cmake automake ninja-build pkg-config shc upx \
  protobuf-compiler
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "常用包安装: GUI/媒体/诊断/客户端工具"
apt-get update
apt-get install -y --no-install-recommends \
  bpfcc-tools linux-tools-common \
  libgtk-3-dev libgtk-4-dev libssl-dev librsvg2-dev libayatana-appindicator3-dev libwebkit2gtk-4.1-dev \
  file strace ltrace valgrind netcat-openbsd uuid-runtime \
  git-lfs cron direnv shellcheck fzf zfsutils-linux xxd shfmt bats \
  zsh redis-tools pgloader openssh-client kcat librdkafka1 sqlite3 \
  xarclock xvfb x11vnc dbus-x11 \
  dnsutils \
  asciinema ffmpeg \
  ripgrep fd-find \
  umoci skopeo cpio rpm2cpio
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 PostgreSQL 19 客户端 https://www.postgresql.org/download/linux/ubuntu/"
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc -o /etc/apt/keyrings/pgdg.asc
chmod a+r /etc/apt/keyrings/pgdg.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/pgdg.asc] https://apt.postgresql.org/pub/repos/apt $(. /etc/os-release && echo "$VERSION_CODENAME")-pgdg main" | tee /etc/apt/sources.list.d/pgdg.list >/dev/null
apt-get update
apt-get install -y --no-install-recommends postgresql-client-19
rm -rf /etc/apt/sources.list.d/pgdg.list /etc/apt/keyrings/pgdg.asc
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
psql --version
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 yq https://github.com/mikefarah/yq"
case "$TARGETARCH" in
  amd64|arm64) _arch="$TARGETARCH" ;;
  *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;;
esac
curl -fsSL "https://github.com/mikefarah/yq/releases/latest/download/yq_linux_${_arch}" -o /usr/local/bin/yq
chmod 0755 /usr/local/bin/yq
yq --version
test "$(printf 'service:\n  port: 8080\n' | yq '.service.port')" = "8080"
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo 'install oh-my-zsh'
git clone https://github.com/ohmyzsh/ohmyzsh.git /opt/ohmyzsh
git clone https://github.com/zsh-users/zsh-autosuggestions.git /opt/ohmyzsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git /opt/ohmyzsh/custom/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-completions.git /opt/ohmyzsh/custom/plugins/zsh-completions
git clone https://github.com/jimhester/per-directory-history.git /opt/ohmyzsh/custom/plugins/per-directory-history
git clone https://github.com/changyuheng/zsh-interactive-cd.git /opt/ohmyzsh/custom/plugins/zsh-interactive-cd
git clone https://github.com/romkatv/powerlevel10k.git /opt/ohmyzsh/custom/themes/powerlevel10k
find /opt/ohmyzsh/ -type d -name '.git'
find /opt/ohmyzsh/ -type d -name '.git' | xargs -r rm -rf
RUN_EOF

# https://github.com/etcd-io/etcd
COPY --from=etcd /usr/local/bin/etcdctl /usr/local/bin/etcdctl

RUN <<'RUN_EOF'
set -eux
echo 'https://github.com/cli/cli#installation'
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y))
sudo mkdir -p -m 755 /etc/apt/keyrings
wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y
rm -rf /usr/share/keyrings/githubcli-archive-keyring.gpg /etc/apt/sources.list.d/github-cli.list
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 1Password CLI https://www.1password.dev/cli/get-started"
curl -fsSL https://downloads.1password.com/linux/keys/1password.asc | gpg --dearmor --output /usr/share/keyrings/1password-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/$(dpkg --print-architecture) stable main" | tee /etc/apt/sources.list.d/1password.list >/dev/null
install -d -m 0755 /etc/debsig/policies/AC2D62742012EA22
curl -fsSL https://downloads.1password.com/linux/debian/debsig/1password.pol | tee /etc/debsig/policies/AC2D62742012EA22/1password.pol >/dev/null
install -d -m 0755 /usr/share/debsig/keyrings/AC2D62742012EA22
curl -fsSL https://downloads.1password.com/linux/keys/1password.asc | gpg --dearmor --output /usr/share/debsig/keyrings/AC2D62742012EA22/debsig.gpg
apt-get update
apt-get install -y --no-install-recommends 1password-cli
rm -rf /etc/apt/sources.list.d/1password.list
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
op --version
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 docker-cli https://docs.docker.com/engine/install/ubuntu/"
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | tee /etc/apt/sources.list.d/docker.list >/dev/null
apt-get update
apt-get install -y --no-install-recommends docker-ce-cli docker-compose-plugin docker-buildx-plugin
rm -rf /etc/apt/sources.list.d/docker.list
rm -rf /etc/apt/keyrings/docker.asc
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 fluent-bit https://docs.fluentbit.io/manual/installation/downloads/linux"
curl https://raw.githubusercontent.com/fluent/fluent-bit/master/install.sh | sh
apt-get autoremove -y
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

ARG GOPROXY=https://goproxy.cn,direct
ARG GO111MODULE=on
RUN <<'RUN_EOF'
set -eux
echo "UPDATE 2026-12-13 12:37:23"
echo "安装 Golang https://go.dev/dl/"
case "$TARGETARCH" in
  amd64|arm64) _arch="$TARGETARCH" ;;
  *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;;
esac
_go_version=$(curl -sSL 'https://go.dev/dl/?mode=json' | jq -r '.[0].version')
echo "获取到 Golang 最新版本: $_go_version"
curl -Lo - "https://go.dev/dl/$_go_version.linux-${_arch}.tar.gz" | tar zxf - -C /usr/local/
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 TinyGo https://tinygo.org/getting-started/install/linux/"
case "$TARGETARCH" in
  amd64|arm64) _arch="$TARGETARCH" ;;
  *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;;
esac
_tinygo_version=$(curl -sSL https://api.github.com/repos/tinygo-org/tinygo/releases/latest | jq -r '.tag_name' | sed 's/^v//')
echo "获取到 TinyGo 最新版本: $_tinygo_version"
curl -fsSL "https://github.com/tinygo-org/tinygo/releases/download/v${_tinygo_version}/tinygo${_tinygo_version}.linux-${_arch}.tar.gz" \
  | tar -xz -C /usr/local/
ln -sf /usr/local/tinygo/bin/tinygo /usr/local/bin/tinygo
PATH="/usr/local/go/bin:$PATH" tinygo version
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 ruby-full"
apt-get update
apt-get install -y --no-install-recommends ruby-full
ruby --version
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "python"
apt-get update
apt-get install -y --no-install-recommends \
  python3 python3-pip python3-venv python3-dotenv \
  python3-yaml \
  python3-requests python3-requests-unixsocket \
  python3-openssl python3-bcrypt
apt-get autoremove -y
apt-get clean
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "安装 uv"
case "$TARGETARCH" in
  amd64) _arch="x86_64" ;;
  arm64) _arch="aarch64" ;;
  *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;;
esac
_tag_name=$(curl -s https://api.github.com/repos/astral-sh/uv/releases/latest | jq -r '.tag_name')
echo "获取到 uv 最新版本: $_tag_name"
wget -qO- "https://github.com/astral-sh/uv/releases/download/$_tag_name/uv-${_arch}-unknown-linux-gnu.tar.gz" | tar -xzf - -C /tmp
mv /tmp/uv-${_arch}-unknown-linux-gnu/uv /usr/local/bin/uv
mv /tmp/uv-${_arch}-unknown-linux-gnu/uvx /usr/local/bin/uvx
chmod +x /usr/local/bin/uv /usr/local/bin/uvx
rm -rf /tmp/uv-${_arch}-unknown-linux-gnu
uv venv /opt/venv --system-site-packages
uv pip install --python /opt/venv/bin/python --upgrade pip pre_commit black isort ruff rich textual mcp-proxy md-toc litecli sqlite-utils sqlite-web esptool
/opt/venv/bin/pip config set global.index-url https://mirrors.ustc.edu.cn/pypi/simple
uv -V
echo
RUN_EOF

RUN <<'RUN_EOF'
set -eux
echo "运行期收尾配置"

echo "配置 cron.d"
rm -rf /etc/cron.d/
ln -sf /app/data/cron.d/ /etc/cron.d

echo "配置 shell/tool 兼容链接"
ln -sf /bin/bash /bin/sh
ln -sf /usr/bin/fdfind /usr/bin/fd

echo "配置 SSH 默认行为"
install -d -m 700 /root/.ssh
echo "StrictHostKeyChecking no" >> /root/.ssh/config

echo "AI Agent skills"
mkdir -p /etc/codex/
ln -sfn /app/data/skills /etc/codex/skills || true

echo "配置运行期 apt 源"
cp /etc/apt/ubuntu.sources.origin /etc/apt/sources.list.d/ubuntu.sources
sed -i \
  -e 's@//.*archive.ubuntu.com@//mirrors.ustc.edu.cn@g' \
  -e 's@//ports.ubuntu.com@//mirrors.ustc.edu.cn@g' \
  -e 's@//security.ubuntu.com@//mirrors.ustc.edu.cn@g' \
  -e 's@http:@https:@g' \
  /etc/apt/sources.list.d/ubuntu.sources
rm -f /etc/apt/ubuntu.sources.origin
cat /etc/apt/sources.list.d/ubuntu.sources
RUN_EOF

ENV PATH=/root/.local/bin:/usr/local/go/bin:/usr/local/tinygo/bin:/opt/venv/bin:/opt/fluent-bit/bin:/root/go/bin:$PATH
ENV TZ=Asia/Shanghai
ENV IS_SANDBOX=1
ENV UV_LINK_MODE=copy
ENV PYTHONDONTWRITEBYTECODE=1
ENV TASK_REMOTE_DIR=/root/.cache/taskfile
ENV PRE_COMMIT_ALLOW_NO_CONFIG=1


WORKDIR /app/data
COPY asset/ /app/
ENTRYPOINT ["tini", "--"]
CMD ["bash", "/app/.entry.sh"]

LABEL org.opencontainers.image.source=https://github.com/lwmacct/250812-cr-vscode
LABEL org.opencontainers.image.description="专为 VSCode 容器开发环境构建"
LABEL org.opencontainers.image.licenses=MIT
