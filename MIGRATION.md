# Migrating to a new server

Moving the home server from an Ubuntu laptop to a Lenovo ThinkCentre M920q with Debian 13 (trixie), recorded step by step to repeat or automate later.

| What        | Value                                  |
| ----------- | -------------------------------------- |
| Server IP   | `192.168.0.100`                        |
| Old laptop  | `192.168.0.101` (was `.100`)           |
| Router IP   | `192.168.0.1` (`ROUTER_IP` in `.env`)  |
| Server user | `ilya`                                 |
| SSH hosts   | `home`, `home-pub` (over the Internet) |

## Script fixes to make later

Manual steps below that the projects' own scripts should do:

- MyHomeHub `app:start`: run `docker compose pull` first. The compose file has `build:`, so `up` builds the image when it's missing instead of pulling it
- MyHomeHub `watcher:start` and `watcher:restart`: create `~/.docker/config.json` if it's missing. Otherwise Docker mounts a root-owned folder in its place
- This repo's `arp-scan:schedule` and `arp-scan`: default to the default route's interface (`ip route show default`) instead of `wlan0`. The server uses `eno1`
- MyHomeMediaManager: add a script that pulls and starts all services except Redis, without the `transmission:start` and `sabnzbd:start` overwrite of copied settings
- MyHomeMediaManager: mount the drive once as `${MEDIA_PATH}:/data` in Radarr, Sonarr, Transmission and SABnzbd (separate mounts block hardlinks, so imports copy and seeding takes double space). Keep Jellyfin's paths, drop the app's unused media mounts and `FileService`, replace the three `MEDIA_*_PATH` with one, then update the services' root and download folders. Also check the duplicate `PGID` in the services' env files

## Installing Debian (this migration only)

> [!NOTE]
> How Debian was installed this time, not exact steps for every migration. The monitor and the Ethernet cable were in different places, so it was installed offline with a manual network setup. With a cable at the monitor, let the installer configure the network and select "SSH server" instead.

### Hardware (M920q)

- RAM and M.2 slots are under the bottom cover, the 2.5" SATA bay is on top
- The M.2 slot is NVMe only: the laptop's M.2 SATA SSD isn't detected (`M.2 Drive 1: None`), so Debian went on the internal SATA SSD

### USB stick (Mac)

Download the amd64 netinst image from [debian.org](https://www.debian.org/distrib/netinst) (here `debian-13.8.0-amd64-netinst.iso`) and write it to the stick (`diskN` from `diskutil list`, check the size):

```bash
diskutil list external physical
diskutil unmountDisk /dev/diskN
sudo dd if=$HOME/Downloads/debian-13.8.0-amd64-netinst.iso of=/dev/rdiskN bs=4m # Ctrl+T shows progress
```

The "disk not readable" dialog afterwards is expected: click Eject.

### BIOS (server)

- `F1` -> `Power` -> `After Power Loss` -> `Power On` (starts whenever it gets power), `F10` to save
- `F12` at power-on -> the USB entry (the `EFI` one if listed twice). The stick shows as `USB CDROM`, not `USB HDD`

### Installer

- `Graphical install`
- Network: `Configure network manually`: `192.168.0.250`, netmask `255.255.255.0`, gateway and DNS `192.168.0.1`
- Domain name and root password: empty (the user gets `sudo`)
- Partitioning: `Guided - use entire disk` -> the internal SSD -> `All files in one partition`
- Mirror: `Go Back` -> `Continue without a network mirror`
- Software selection: untick everything (the tasks aren't on the stick)
- Remove the stick at "Installation complete"

### First boot (server, at the monitor)

Install the SSH server from the stick (`sdb` in `lsblk`), then move the server to the cable:

```bash
sudo mount /dev/sdb /media/cdrom
sudo apt-cdrom add -m -d /media/cdrom
sudo apt install -y openssh-server
ip a # Shows 192.168.0.250
sudo poweroff
```

## 1. Reserve the IP (router, server)

Reserve `192.168.0.100` for the server's MAC (TP-Link: `Advanced` -> `Network` -> `DHCP Server` -> `Address Reservation`) and set the same static address in Debian:

```bash
sudo sed -i 's/192\.168\.0\.250/192.168.0.100/' /etc/network/interfaces /etc/hosts
sudo reboot
```

## 2. Connect over SSH (Mac)

Forget the old laptop's key for the same IP:

```bash
ssh-keygen -R 192.168.0.100
ssh ilya@192.168.0.100
```

## 3. Switch apt to the internet and update (server)

```bash
sudo tee /etc/apt/sources.list > /dev/null <<'EOF'
deb http://deb.debian.org/debian trixie main non-free-firmware
deb http://deb.debian.org/debian trixie-updates main non-free-firmware
deb http://security.debian.org/debian-security trixie-security main non-free-firmware
EOF
sudo apt update && sudo apt full-upgrade -y
```

## 4. Install tools and automatic security updates (server)

```bash
sudo apt install -y git curl jq openssl cron logrotate arp-scan unattended-upgrades systemd-timesyncd intel-microcode
sudo dpkg-reconfigure -plow unattended-upgrades # Yes
```

Node from nvm instead of Debian's (this run installed Debian's `nodejs npm` first, then removed them with `sudo apt remove -y nodejs npm && sudo apt autoremove -y`). Then make npm skip packages published in the last 10 days and git dependencies (needs npm 11.10+, older versions ignore these settings):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
source ~/.bashrc
nvm install --lts
npm --version # 11.10 or newer
printf '%s\n' 'min-release-age=10' 'allow-git=none' > ~/.npmrc
```

## 5. Install Docker (server)

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER # Docker without sudo
sudo reboot
docker compose version # After the reboot
```

## 6. Set up SSH keys and harden the SSH server (Mac, server)

The Mac already has the `home` and `home-pub` hosts and the `id_home` key from the old server, so the client script only copies the key (asks for the server password once):

```bash
npm run ssh:setup:client home 192.168.0.100 ilya
```

On the server, clone the repo, then disable password and root login and install fail2ban. Keep this session open:

```bash
git clone https://github.com/IlyaMatsuev/MyHomeReverseProxy.git ~/projects/my-home-reverse-proxy
cd ~/projects/my-home-reverse-proxy
npm run ssh:setup:server
```

Check from the Mac in a new terminal:

```bash
npm run ssh:verify home
npm run ssh:verify home-pub
```

## 7. Set up git, GitHub and Claude Code (server)

GitHub access uses an SSH key on the account. Add `id_gh.pub` in GitHub -> `Settings` -> `SSH and GPG keys` -> `New SSH key`:

```bash
git config --global user.name "<name>"
git config --global user.email "<email>"
ssh-keygen -t ed25519 -C "home-ilya" -f ~/.ssh/id_gh
cat ~/.ssh/id_gh.pub # Add to GitHub
cat >> ~/.ssh/config <<'EOF'
Host github.com
  IdentityFile ~/.ssh/id_gh
  IdentitiesOnly yes
EOF
ssh -T git@github.com # "Hi IlyaMatsuev! You've successfully authenticated"
git -C ~/projects/my-home-reverse-proxy remote set-url origin git@github.com:IlyaMatsuev/MyHomeReverseProxy.git
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc # Installer doesn't add it
claude # Press "c" to copy the login URL, paste the code back
```

## 8. Copy the gitignored files from the laptop (Mac, server)

The laptop accepts the Mac's `id_home` key, so connect with agent forwarding (Mac):

```bash
ssh-add ~/.ssh/id_home
ssh -A home
```

Copy from the server:

```bash
OLD=ilya@192.168.0.101:/home/ilya/Desktop/projects/my-home-reverse-proxy
cd ~/projects/my-home-reverse-proxy
scp $OLD/.env .
scp $OLD/pihole/.env pihole/
scp $OLD/traefik/config/routes.yaml traefik/config/
scp $OLD/traefik/acme/acme.json traefik/acme/ && chmod 600 traefik/acme/acme.json
```

## 9. Move PiHole and Traefik (laptop, server)

Export PiHole's lists and settings if needed (`http://192.168.0.101:8080/admin` -> `Settings` -> `Teleporter`), then stop the old containers and start the new ones:

```bash
ssh ilya@192.168.0.101 'cd ~/Desktop/projects/my-home-reverse-proxy && docker compose stop pihole traefik'
cd ~/projects/my-home-reverse-proxy
npm run pihole:start
npm run traefik:start # Asks for the sudo password (log rotation)
```

The laptop's `pihole/.env` lacked two settings its PiHole had saved in its data folder (answering the LAN, web ports `8080`/`8443`). Add them (they're in `pihole/.env.example` now) and restart:

```bash
printf '%s\n' 'FTLCONF_dns_listeningMode=all' 'FTLCONF_webserver_port=8080o,8443os' >> pihole/.env
npm run pihole:restart
```

Import the Teleporter export at `http://192.168.0.100:8080/admin`, if there is one, then rebuild the block lists:

```bash
docker exec pihole pihole -g
```

## 10. Move the scheduled jobs (server, laptop)

```bash
npm run duckdns:update-ip:schedule
npm run arp-scan:schedule eno1 # The interface with the server IP (`ip -brief addr`), wlan0 by default
```

Then remove the same `duckdns` and `arp-scan` jobs on the laptop (`crontab -e` and `sudo crontab -e`).

## 11. Point `home-pub` at the current domain (Mac)

`home-pub` used an old DuckDNS domain that the update job no longer refreshes. Set it to `DOMAIN` from `.env`:

```bash
sed -i '.bak' 's/^\([[:space:]]*HostName[[:space:]]\{1,\}\)imhouse\.duckdns\.org$/\1ilyahouse.duckdns.org/' ~/.ssh/config
npm run ssh:verify home-pub
```

## 12. Move yaroslayw (server, laptop)

```bash
git clone git@github.com:IlyaMatsuev/yaroslayw.git ~/projects/yaroslayw
```

Stop it on the laptop (if running), copy its gitignored state (the container runs as UID 1000, same as `ilya`) and start it. `mkdir` first: Docker creates missing mount folders as root, which the container can't write to:

```bash
OLD=ilya@192.168.0.101:/home/ilya/Desktop/projects/yaroslayw
cd ~/projects/yaroslayw
ssh ilya@192.168.0.101 docker stop yaroslayw
mkdir -p data private-keys workspaces runner-logs .claude-docker
scp $OLD/configs/config.yaml configs/
scp -r $OLD/private-keys $OLD/data .
scp $OLD/.claude-docker/.credentials.json .claude-docker/ # Only the Claude login, the rest is history and cache
docker compose -f docker-compose.linux.yaml pull # The file also has "build:", so "up" alone builds the image
docker compose -f docker-compose.linux.yaml up -d
docker compose -f docker-compose.linux.yaml logs --tail 30
docker exec -u yaroslayw yaroslayw claude -p "Say OK" # Prints OK if the copied Claude login works
```

If it doesn't, use a long-lived token: the interactive login's URL can't be copied out of the container over SSH. On the Mac (opens the browser, prints a token valid for a year):

```bash
claude setup-token
```

On the server, save it in `.env`, which `docker-compose.linux.yaml` passes into the container. That repo doesn't ignore `.env`, so exclude it locally:

```bash
nano .env # CLAUDE_CODE_OAUTH_TOKEN=<token>
chmod 600 .env && echo .env >> .git/info/exclude
docker compose -f docker-compose.linux.yaml up -d --force-recreate
docker exec -u yaroslayw yaroslayw claude -p "Say OK" # Prints OK when logged in
```

## 13. Move MyHomeMinecraft (server, laptop)

Stop it on the laptop (waits up to a minute for the world save), copy `.env` and the world (`data/`, the image runs as UID 1000) and start it. The npm scripts only use Node's built-in modules, so there's no `npm install`:

```bash
git clone git@github.com:IlyaMatsuev/MyHomeMinecraft.git ~/projects/my-home-minecraft
OLD=ilya@192.168.0.101:/home/ilya/Desktop/projects/my-home-minecraft
cd ~/projects/my-home-minecraft
ssh ilya@192.168.0.101 docker stop minecraft
scp $OLD/.env .
scp -r $OLD/data .
npm start
```

## 14. Move MyHomeHub (server, laptop)

```bash
git clone git@github.com:IlyaMatsuev/MyHomeHub.git ~/projects/my-home-hub
```

Stop the whole stack on the laptop, then move its gitignored state with `sudo tar`, keeping file owners (MongoDB's files belong to the container's user, so `scp` can't read them). Watchtower mounts `~/.docker/config.json`, so create it first (Docker would make a folder instead):

```bash
HUB=/home/ilya/Desktop/projects/smarthome-hub
cd ~/projects/my-home-hub
ssh ilya@192.168.0.101 "cd $HUB && docker compose stop"
ssh -t ilya@192.168.0.101 "cd $HUB && sudo tar --numeric-owner -czf /tmp/hub-state.tgz .env data configs/mqtt/pwfile configs/zigbee2mqtt/configuration.yaml && sudo chown ilya: /tmp/hub-state.tgz"
scp ilya@192.168.0.101:/tmp/hub-state.tgz /tmp/
sudo tar --numeric-owner -xzpf /tmp/hub-state.tgz -C ~/projects/my-home-hub
mkdir -p ~/.docker && [ -f ~/.docker/config.json ] || echo '{}' > ~/.docker/config.json
npm ci --omit=dev --ignore-scripts # zigbee:config:sync needs js-yaml
docker compose pull # The file also has "build:", so "up" alone builds the image
npm run app:start # Starts the services in order, with the MQTT password file and zigbee2mqtt config sync
docker compose ps
```

## 15. Move MyHomeMediaManager (server, laptop)

```bash
git clone git@github.com:IlyaMatsuev/MyHomeMediaManager.git ~/projects/my-home-media-manager
```

The media is on an external drive, which moves to the server. Redis already runs from MyHomeHub. On the laptop, look up the drive's fstab line, the `media` group and the services' hosts:

```bash
OLD=$(ssh ilya@192.168.0.101 'ls -d ~/Desktop/projects/*media*') && echo $OLD
ssh ilya@192.168.0.101 "grep -v '^#' /etc/fstab; getent group media; grep -h -E '_HOST|PGID' $OLD/.env $OLD/configs/*/.env.*"
```

The drive was mounted at `/media/ilya/hdd` (UUID `86ac27d9-1b30-4f4e-8549-da5b6a290c72`, `nofail`), `media` is GID `1001`, and the hosts are `127.0.0.1`, so they work unchanged.

Stop the stack before unplugging the drive: without it, Docker mounts empty folders and a Jellyfin library scan can drop the whole library. Then move `.env` and the services' configs, and unmount the drive and comment out its fstab line:

```bash
ssh ilya@192.168.0.101 "cd $OLD && docker compose stop"
ssh -t ilya@192.168.0.101 "cd $OLD && sudo tar --numeric-owner -cf /tmp/media-state.tar .env configs && sudo chown ilya: /tmp/media-state.tar"
scp ilya@192.168.0.101:/tmp/media-state.tar /tmp/
sudo tar --numeric-owner -xpf /tmp/media-state.tar -C ~/projects/my-home-media-manager
ssh -t ilya@192.168.0.101 "sudo sed -i '/86ac27d9/s/^/#/' /etc/fstab && sudo umount /media/ilya/hdd"
```

Plug the drive into the server and mount it at `/mnt/ssd` (`nofail` so the server still boots without it), then point the media paths in `.env` there:

```bash
sudo groupadd -g 1001 media && sudo usermod -aG media ilya # Same GID as on the laptop, the files keep it
sudo mkdir -p /mnt/ssd
echo 'UUID=86ac27d9-1b30-4f4e-8549-da5b6a290c72 /mnt/ssd auto nosuid,nodev,nofail 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
ls /mnt/ssd
cd ~/projects/my-home-media-manager
grep MEDIA_ .env # Paths on the laptop, under /media/ilya/hdd
sed -i 's#/media/ilya/hdd#/mnt/ssd#' .env
```

Start everything except Redis. Don't use `transmission:start` or `sabnzbd:start`: they overwrite the copied settings with the examples:

```bash
S="transmission sabnzbd prowlarr radarr sonarr jellyfin jellyseerr my-home-media-manager"
docker compose pull $S # The app also has "build:"
docker compose up -d $S
docker compose ps
```

Check that Jellyfin at `http://192.168.0.100:8096` still lists the library and plays something.
