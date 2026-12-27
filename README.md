# REQUIREMENTS

  - VM : scaleway
  - S3 : cloudfare R2

# WORKAROUND

### Create VM / S3 / VAULT

### Hardening VM with ansible

### Create cluster K0s with podman

### Set-up secrets manager and reflector

### Set-up Storage Drivers

### Set-up Authentification + IAM 

### Set up Load-Balancer

### Set up Mail + Alert

### Set-up Applications

# HARDENING LINUX 

ansible-playbook -i hosts ./provisioning/play.yaml --ask-pass

```yaml
#! ROLES
  roles:
    - name: singleplatform-eng.users
    - name: linux-system-roles.sudo
    - name: devsec.hardening.ssh_hardening
    #! delete user like root
    # - name: devsec.hardening.os_hardening
    # - name: geerlingguy.firewall
```

# K0S PODMAN

Launch single node 

```bash
sudo -i

alias docker=podman

mkdir /var/lib/k0s && mkdir /var/lib/juicefs && mkdir /var/openebs

docker run -d --name k0s-controller --hostname k0s-controller \
  --privileged \
  -v /var/openebs/:/var/openebs \
  -v /var/lib/k0s:/var/lib/k0s \
  -v /var/lib/juicefs/:/var/lib/juicefs/:rshared \
  --tmpfs /run \
  --tmpfs /tmp \
  --network host \
  --pids-limit -1 \
  -p 6443:6443  \
  docker.io/k0sproject/k0s:v1.35.2-rc.0-k0s.0 \
  k0s controller --enable-worker --single=true --ignore-pre-flight-checks

# debug pod
kubectl run tmp-shell --rm -i --tty --image nicolaka/netshoot
```

# K0S STANDALONE


spec.hosts[*].role <string> (required)

  - controller - a controller host
  - controller+worker - a controller host that will also run workloads
  - single - a single-node cluster host, the configuration can only contain one host
  - worker - a worker hos

Apply config 

```
# upgrade 
k0sctl apply --config cluster.yaml

# check & backup
k0sctl kubeconfig --config cluster.yaml > kubeconfig
k0sctl backup --config cluster.yaml
```

# FLUX

When bootstrap done, you can add postBuild with secrets to use template values (infrastructure.yaml)

```bash

#! Add the public key on repo with rw access
#! BOOTSTRAP + UPGRADE 
export GITHUB_TOKEN=<gh-token>

flux bootstrap github \
  --token-auth \
  --owner=staff92 \
  --repository=clusters \
  --branch=main \
  --path=clusters/perso \
  --personal


## GITEA
flux bootstrap git \
  --url=https://gitea.${CLUSTER_DOMAIN}:443/user/k0s.git \
  --branch=main \
  --path=clusters/my-cluster \
  --password=TOKEN_GITEA

flux get kustomizations
flux get sources git     
flux get sources all 

flux debug kustomization infrastructure --show-status #--show-status --show-vars --show-history

flux reconcile source git flux-system

flux reconcile kustomization infrastructure

flux reconcile -n homepage helmrelease homepage

flux reconcile kustomization infrastructure --with-source

#### FORCE SYNC

flux reconcile -n media helmrelease servarr --force

#! resync mirroring secrets all over namespaces

kubectl annotate secret bw-auth-token reflector-reload=$(date +%s) --overwrite

kubectl annotate helmrelease my-app -n default \
  reconcile.fluxcd.io/requestedAt="$(date +%s)" --overwrite

# Reconcile the HelmRelease and refresh its chart source
flux reconcile hr my-app -n default --with-source

```

# SECRETS 

**reflector** : Share secrets between namespaces

**sm-operator-system** : Bitwarden Secrets Manager - sm-operator 

```bash
#! secret client oidc
docker run --rm authelia/authelia:latest authelia crypto hash generate pbkdf2 --password "XXXXX"

openssl rand -hex 64   

openssl genrsa 4096

pwgen -y


#! don't forget reflector annotations on secret to share it
kubectl create -n sm-operator-system secret generic bw-auth-token \
  --from-literal=token=XXXX 
```

Add the namespace you want to share the secret (on the root secret in namespace sm-operator-system)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bw-auth-token
  annotations:
    reflector.v1.k8s.emberstack.com/reflection-allowed: "true"
    reflector.v1.k8s.emberstack.com/reflection-auto-enabled: "true"
    reflector.v1.k8s.emberstack.com/reflection-auto-namespaces: "kube-system,authelia,vault,lldap,maildev,gitea,media,wg-portal,gatus,flux-system"
```

Don't forget to apply bitwarden secrets (clusters/perso/secrets.yaml) use in infra as code config (domain name, username, IP)

Reset sync between bitwarden and k0s cluster 

```bash
kubectl annotate bitwardensecrets.k8s.bitwarden.com bitwardensecret-sample force-sync=$(date +%s) --overwrite
```

# STORAGE

## openebs-hostpath

Default local path in /var/openebs

## juicefs 

label on namespace to use juice fs

```bash
# in namespace 
metadata:
  labels:
    juicefs.com/enable-injection: "true"
```

Connect to a S3 manually 


```bash

#! NEVER FORMAT IF YOU WANT TO RESTORE => format = reset 

juicefs format \
  --storage s3 \
  --bucket https://s3.eu-west-2.wasabisys.com/contabo-media \
  --access-key ACCESS_KEY \
  --secret-key SECRET_KEY \
  redis://redis.kube-system.svc.cluster.local:6379/1 \
  test2


juicefs format --storage s3 --bucket https://s3.eu-west-2.wasabisys.com/contabo-media --access-key XXXX --secret-key XXXXX --force redis://redis.kube-system.svc.cluster.local:6379/1 test2

```

Use this to transfer redis metadata inside a container to load it  

```bash
cat << EOF > toto.json
{
  "Setting": {
    "Name": "test",
    "UUID": "df357eae-cbc8-41b0-81c1-bab489844b89",
    "Storage": "s3",
EOF
```


Restore with metada for redis => Juicefs always (every 1h) backup automatically redis metadata

```bash
# WORKAROUND 
#! https://juicefs.com/docs/community/metadata_dump_load/

#! FLUSH be carefull

kubectl exec -it -n kube-system redis-0 -- redis-cli -n 1 FLUSHDB

#! LOAD 

juicefs load redis://redis.kube-system.svc.cluster.local:6379/1 meta-dump.json 
juicefs config redis://redis.kube-system.svc.cluster.local:6379/1 --secret-key XXXX

# TEST with juicefs-plugin pod

juicefs status redis://redis.kube-system.svc.cluster.local:6379/1
juicefs mount redis://redis.kube-system.svc.cluster.local:6379/1 /tmp/test => check pvc/pv 

# Check

juicefs summary ./pvc-6a6c8859-7c66-4b86-8c30-0e3722102a14
juicefs quota list redis://redis.kube-system.svc.cluster.local:6379/1
```

To bind old data (old helm chart delete) to new helm chart (more simple to just copy / paste inside the new pvc)

```bash
#! delete new empty pvc / pv 
kubectl delete pvc servarr-jellyfin-media -n media
kubectl delete pv pvc-807edeed-7558-45c8-8076-5dc04c4ad463

#! Remove claim for old pv 
kubectl patch pv pvc-3d3bc17f-5004-47b9-8d4a-7257abd4c20a -p '{"spec":{"claimRef":null}}'

#! Should be available now

#! Apply new pvc with the old patched pv 
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: servarr-jellyfin-media
  namespace: media
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: juicefs-sc
  volumeName: pvc-3d3bc17f-5004-47b9-8d4a-7257abd4c20a
  resources:
    requests:
      storage: 1Ti

# Restart all pod link with old pv
kubectl rollout restart deployment servarr-jellyfin servarr-qbittorrent servarr-radarr servarr-bazarr servarr-cleanuparr
```


We only need one pvc with R/W pods access

**servarr-jellyfin-media**:
  - servarr-radarr
  - servarr-sonarr
  - servarr-bazarr
  - servarr-lidarr
  - servarr-cleanuparr
  - servarr-qbittorrent
  - servarr-jellyfin
  - sftp-sftpgo

Clean up metadata (⚠️ Need to fsk / compact / gc often)

```
# Mount (optionnal)
juicefs mount redis://redis.kube-system.svc.cluster.local:6379/1 /tmp/test

# Check metadata
juicefs fsck redis://redis.kube-system.svc.cluster.local:6379/1 

# Simulation => if OK clean
juicefs gc redis://redis.kube-system.svc.cluster.local:6379/1 

# Clean
juicefs gc --delete --compact redis://redis.kube-system.svc.cluster.local:6379/1 

# Live check
juicefs stats /tmp/test

# Check
juicefs summary /tmp/test
```

Increase the size (don't forget to change juicefs-sc and servarr-jellyfin-media)

```
juicefs config redis://redis.kube-system.svc.cluster.local:6379/1 --capacity 2048

# need to be in git
kubectl patch sc juicefs-sc -p '{"allowVolumeExpansion": true}'
kubectl patch pvc servarr-jellyfin-media -p '{"spec":{"resources":{"requests":{"storage":"2Ti"}}}}'

kubectl patch pv pvc-5dbab55f-fe3d-41c1-9d92-a17140076197 -p '{"spec":{"capacity":{"storage":"2Ti"}}}'

juicefs quota list redis://redis.kube-system.svc.cluster.local:6379/1 
juicefs quota set redis://redis.kube-system.svc.cluster.local:6379/1 --path /pvc-5dbab55f-fe3d-41c1-9d92-a17140076197 --capacity 2048

kubectl rollout restart deployment servarr-sonarr servarr-radarr servarr-qbittorrent servarr-jellyfin sftp-sftpgo

# Maintenance => Scale down all applications using juicefs
kubectl scale deployment XXXXXX --replicas 0
juicefs umount --flush /mnt/jfs
juicefs status redis://redis.kube-system.svc.cluster.local:6379/1 => Sessions empty
```

# LOAD BALANCER 

List of plugins :

- UMAMI

```
    umami:
      moduleName: github.com/astappiev/traefik-umami-feeder
      version: v1.4.1
```

- CROWDSEC

```
    crowdsec-bouncer:
      moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
      version: v1.7.1
```

- SABLIER

```
    sablier:
      moduleName: "github.com/sablierapp/sablier-traefik-plugin"
      version: "v1.3.0"
```

- MAINTENANCE

```
    traefik-maintenance:
      moduleName: github.com/TRIMM/traefik-maintenance
      version: v1.0.1

# Enable maintenance page 
kubectl scale deployment sftp-sftpgo --replicas 0
kubectl -n traefik patch cm maintenance-trigger --type merge -p '{"data":{"maintenance.trigger":"on"}}'

# Disable maintenance page
kubectl scale deployment sftp-sftpgo --replicas 1
kubectl -n traefik patch cm maintenance-trigger --type merge -p '{"data":{"maintenance.trigger":null}}'
```

You need to keep the default login [admin/umami] to use the plugin !

# MONITORING

## Cluster

## Probe (https,dns...)

Gatus

# AUTHENTIFICATION

## LDAP

  - LDAP for user registration  

## AUTHELIA SSO

  - AUTHELIA for proxy auth & apps with SSO

To use forward auth, just add annotation on ingress / ingressroute / httproute

```yaml
    annotations:
      traefik.ingress.kubernetes.io/router.middlewares: authelia-forwardauth-authelia@kubernetescrd
```

## AUTHELIA ADMIN UI 


Authelia Admin implements concept of protected users. Protected users are users which belong to the following groups: lldap_admin, lldap_password_manager, lldap_strict_readonly, authelia_user_manager. Only users with membership in lldap_admin can do anything with other protected users. Protected users are implemented to prevent access rights escalation.

Add your users of Authelia Admin in the following groups:

lldap_password_manager - can list users, groups and change password of not protected users
authelia_user_manager - lldap_password_manager access rights + can create, edit and delete users, can change memeberhip and password of non protected users
lldap_admin - full access rights



# SERVARR [MANUAL]

```markdown
⚠️ only jellyfin and seerr are directly exposed on internet (with SSO)
⚠️ Don't forget user groups
⚠️ S3 bucket for media categories (movies / tv / music)
```


```file
  - Bazarr: Subtitle manager
  - Flaresolverr: Cloudflare bypass tool
  - Jellyfin: Media streaming
  - Prowlarr: Indexers manager
  - qBittorrent: Download client
  - Radarr: Movies manager
  - Seer: Media requester / Jellyseerr
  - Sonarr: TV shows manager
```


## JELLYFIN

Need first Connection to create admin user and create movies / tv / music libraries  => check juicefs

```
⚠️ Need Authelia setup 
SSO Authlia plugin 
repo url : https://raw.githubusercontent.com/nikarh/jellyfin-plugin-authelia/main/manifest.json
authelia :  https://auth.${CLUSTER_DOMAIN}
groups : jelly_admin
redirect : https://jelly.${CLUSTER_DOMAIN}

⚠️ Need bazarr setup 
Bazarr Subtitles plugin 
repo url: https://raw.githubusercontent.com/enoch85/bazarr-jellyfin/main/manifest.json

⚠️ Need mail relay setup 
repo url : https://raw.githubusercontent.com/Sanidhya30/Jellyfin-Newsletter/master/manifest.json
maildev-smtp.maildev 
1025
test
test
noreply@jellyfin.org
${LDAP_USER2_EMAIL},${LDAP_USER1_EMAIL}
add radarr/sonarr for upcoming

⚠️ Need tracearr 
https://raw.githubusercontent.com/Tracearr/Media-Server-SSE/main/manifest.json

inventory
https://raw.githubusercontent.com/ivenos/jellyfin_inventory/main/manifest.json

Filetransformation
https://www.iamparadox.dev/jellyfin/plugins/manifest.json

Jellyfin-Enhanced
https://raw.githubusercontent.com/n00bcodr/jellyfin-plugins/main/manifest.json
```

Custom Login UI (Dashboad > Slogan)

***CSS***

```
.btnForgotPassword {
    display: none !important;
}

.custom-reset-link {
    display: block;
    text-align: center;
    margin-top: 15px;
    color: #00a4dc;
    font-size: 0.9em;
    text-decoration: none;
    padding: 10px;
}

.custom-reset-link:hover {
    color: #0088cc;
    text-decoration: underline;
}
```

***HTML*** 

```
<a href="https://auth.${CLUSTER_DOMAIN}/" target="_blank" rel="noopener noreferrer" class="custom-reset-link">Mot de passe oublié ?</a>
```

## QBITTORRENT

```markdown
⚠️ check in pod logs to have the tempory admin password for qbit

⚠️ Disable auth => Tools > Options > WebUI > Bypass authentication for clients in whitelisted IP subnets checked : add 0.0.0.0/0 (all) > SAVE

⚠️ Change default download path => Tools > Options > Downloads > Change default download path => /media/downloads

⚠️ Change default listening port => Tools > Options > Connection > Listening Port => 30000 (same pod service)
```

***CUSTOM UI***

```
add env vars
DOCKER_MODS=ghcr.io/vuetorrent/vuetorrent-lsio-mod:latest

Edit your qBittorrent configuration to use alternative WebUI

 Tools > Options > WebUI > Use alternative WebUI: checked
 Tools > Options > WebUI > Files location: /vuetorrent
```

## PROWLARR

```markdown
⚠️ Settings > Downloads Client > Qbittorrent : 
      - servarr-qbittorrent-web 
      - port 8080

#! Check port service 
⚠️ Settings > Apps > Radarr :
      - servarr-radarr
      - servarr-prowlarr
      - radarr API KEY 
⚠️ Settings > Apps > Sonarr :
      - servarr-sonarr (port 80)
      - servarr-prowlarr
      - sonarr API KEY 
⚠️ Settings > Apps > Lidarr :
      - servarr-lidarr (port 8686)
      - servarr-prowlarr (port 9696)
      - lidarr API KEY 

⚠️ Settings > Indexers > FLareSolverr : 
      - servarr-flaresolverr
      - tag flare
```

***Indexers***

```bash
The Pirate Bay:

Torrent9

TorrentDownload

NorTorrent

ZkTOrrent

World-torrent

cpasbien clone

Uindex

C411

Internet Archive

yggreborn.org 

Indexers → Add Indexer → Generic Torznab

Name : YggReborn
URL : https://www.yggreborn.org
API Path : /api
API Key : XXXXXX
```

Example of Movies / TV for testing : 
  - The Swedish Connection (2026) 1080p H264 iTA EnG Sve MIRCrew - 2G
  - Live Free or Die Hard (2007) - 2,7G
  - Shrek 2 - 6G
  - Mulan (1998) 1080p - 1,3G
  - Tarzan (1999) 1080p - 1,2G
  - The Dinner Game - 3,46G
  - aristocats - 4,4G
  - Empereur kuzco - 1,3G
  - Lady and the tramp - 1,2
  - Peter pan - 1,3
  - The Simpsons - 5,5
  - Bernard et bianca - 4,69

## RADARR

  - ⚠️ Settings > Downloads Client > Qbittorrent : servarr-qbittorrent-web port 8080 

  - ⚠️ Settings > Media Management > Root Folders > Add root folders : /media/movies => Check juicefs

  - (Optionnal) Connect > Email > add all email when movies is grabbed

  - (Max size grabbed) Settings > Indexers > Options > Maximum Size (15G)

  - (Languages) Settings > Custom Formats > Add multi-language EN/FR > Custom needed OK > Then go on Profiles and add scores for each languages

  - Change Language Original to Any in profile **Any** + Add custom score for prefered language 

## SONARR

  - ⚠️ Settings > Downloads Client > Qbittorrent : servarr-qbittorrent-web port 8080

  - ⚠️ Settings > Media Management > Root Folders > Add root folders : /media/tv => Check juicefs

## SEERR NG

```markdown
# JELLY
⚠️ https://jelly.${CLUSTER_DOMAIN}
⚠️ admin@${CLUSTER_DOMAIN}
⚠️ admin
⚠️ pass
```

## SEERR

```markdown
# JELLY
⚠️ servarr-jellyfin
⚠️ admin@${CLUSTER_DOMAIN}
⚠️ admin
⚠️ pass

Click on test then save 

# RADARR
⚠️ default server checked
⚠️ server name radarr
⚠️ servarr-radarr
⚠️ api key

Click on test

⚠️ Quality Profile any
⚠️ Root Folder /media/downloads
⚠️ check scan 

Click on save

# SONARR
⚠️ default server checked
⚠️ server name sonarr
⚠️ servarr-sonarr
⚠️ port 80
⚠️ api key

Click on test

⚠️ Quality Profile any
⚠️ Root Folder /media/tv
⚠️ check scan 

Click on save


Settings > Notifications > Email

maildev-smtp.maildev 
1025
test
test
```

Need to add manually all users mail adress because jellyfin doesn't support mail (need first connection to jellyfin to create the user then import it in seerr)

```
Settings > Notification > Email
Enable Agent => enable notification for all users
Embed Poster
maildev-smtp.maildev 
1025
test
test

To change notif Users > {{ name.user }} > Edit Settings > Notifications
```

## CLEANUPARR


```markdown
⚠️ Root account 

⚠️ skip > complete setup 

Connection with root user

⚠️ Settings > General > Authentication > Disable check > SAVE

# RADARR
# SONARR
# QBITTORRENT
```

## BAZARR

```markdown
⚠️ Settings > General > Authentication > Disable check > SAVE

providers

BetaSeries
OpenSubtitles.com => username/password

# RADARR
# SONARR
# QBITTORRENT
```


## MUSICSEERR

```
Jellyfin
Lidarr
Brainzmusic (discovery)
```

# VPN WG-PORTAL (depreciated)

wg-portal Settings to create the Tunnel

```

# Mode serveur | backend: Local WireGuard Backend

172.20.0.1/24

Port 51820

MTU 1420

#pairs

Point de teminaison vpn.${CLUSTER_DOMAIN}:51820

Reseau IP 10.11.12.0/24

Adress IP 10.11.12.1/24 fdfd:d3ad:c0de:1234::1/64

DNS 8.8.8.8 1.1.1.1

IP autorisées 0.0.0.0/0 (important)

# allow traffic wgX => eth0 (VM) for internet access 
iptables -t nat -A POSTROUTING -o eno1 -j MASQUERADE
iptables -A FORWARD -i wg0 -j ACCEPT
iptables -A FORWARD -o wg0 -j ACCEPT
iptables -A FORWARD -i wg0 -o eno1 -j ACCEPT
iptables -A FORWARD -i eno1 -o wg0 -j ACCEPT

## Persistence
sudo apt install iptables-persistent
## COMMANDES
sudo netfilter-persistent save
```

# SFTP

SSO enable OK, go on Event Manager on Admin panel because need to setup groupes 

```
1/ Create Action :

Name authelia
Type: Identity Provider account check
Mode: Create if doesn't exist
User Template: 
{
  "username": "{{.Name}}",
  "status": 1,
  "home_dir": "/srv/sftpgo/data/{{.Name}}",
  "permissions": {"/": ["*"]}
}
Admin Template:
{
  "username": "{{.Name}}",
  "status": 1,
  "permissions": ["*"]
}

2/ Create Rule : 

Name: authelia
Status Active
Trigger Identity Providers logins
Type any 
Actions: authelia => Synchronous execution  
```

# SEMAPHORE

First connection, need to be admin (set in db) to create project 
Or you can restore old one 

Repo => Local => /tmp/semaphore => None
Key => ansible => ssh => no passphrase => user bot 
Inventory => perso => static-yaml


# PORTABASE


dashboard + agent

SSO available

Link database with agent on dashboard 

Create backup / retention / policy 

# TIPS 

To create new authelia OIDC secrets 

```
docker run --rm authelia/authelia:latest authelia crypto hash generate pbkdf2 --password "XXXXXX"

docker run --rm authelia/authelia:latest authelia crypto hash generate pbkdf2 --variant sha512 --random --random.length 72
```

for semaphore
  --from-literal=cookieHash=$(openssl rand -base64 32) \
  --from-literal=cookieEncryption=$(openssl rand -base64 32) \
  --from-literal=accesskeyEncryption=$(openssl rand -base64 32) \

Check then delete old replicats sets 

```bash
kubectl get rs -A --no-headers | awk '$3==0 && $4==0 && $5==0 {print $1, $2}'

kubectl get rs -A -o json | jq -r '.items[] | select(.spec.replicas==0 and .status.replicas==0) | "\(.metadata.namespace) \(.metadata.name)"' | while read ns name; do kubectl delete rs -n "$ns" "$name"; done
```

force synch (pvc, ingress ...)

```bash
flux reconcile -n media helmrelease servarr --with-source --force
```

Pull all images on node (be carefull, resource-heavy)

```bash
sudo k0s ctr images ls -q | while read img; do sudo k0s ctr images pull "$img"; done
```

Clean unused

```bash
sudo k0s ctr images prune --all
```

Image distroless terminal

```bash
kubectl debug -it jellysweep-5d748dd864-cbr6t --image=busybox --target=jellysweep -n media
cd /proc/1/root
```

Copy from local to pods

```
tar cf - musics | kubectl exec -i servarr-jellyfin-6667f7bd8-qql5h -- tar xf - -C /media/music 

kubectl cp ./musics servarr-jellyfin-6667f7bd8-qql5h:/media/music 
```

Copy with scp 

```
scp -r -P 30022 -i ./key user@X.X.X.X:/test .
```

Mount with sshfs

```
sshfs -p 2222 admin@X.X.X.X:/docker-compose ~/cluster-nas  -o sshfs_debug
```

Unblock volume creation on seaweed 

```
lock

volume.growth.resume

unlock
exit
```

Clean garbage on volumes seaweed 

```
lock
volume.vacuum -collection=media -garbageThreshold=0.001
unlock
exit
```

Migration S3

```
rclone config create r2 s3 provider=Cloudflare access_key_id=CLE_R2 secret_access_key=SECRET_R2 endpoint=https://ID.r2.cloudflarestorage.com
rclone config create seaweed s3 provider=SeaweedFS access_key_id=CLE secret_access_key=SECRET endpoint=http://NAS:8333

rclone listremotes
rclone lsd r2:media
rclone check r2:media seaweed:media

rclone copy r2:media seaweed:media --progress --transfers 16
rclone size seaweed:media --fast-list

rclone check r2:media seaweed:media --one-way --size-only --fast-list
```

Remove all not running pods

```
kubectl delete pods -A --field-selector=status.phase!=Running

kubectl get rs --all-namespaces | awk '$4==0 && $3==0 {print $1, $2}' | while read ns rs; do kubectl delete rs $rs -n $ns; done
```

Clean unused image on k0s podman 

```
podman exec -it XX sh

k0s ctr images ls
k0s ctr images prune --all
```

Clean juicefs cache

```
podman exec -it XX sh

du -hs /var/jfsCache
rm -rf /var/jfsCache/df357eae-cbc8-41b0-81c1-bab489844b89/raw/chunks/*
```

```
# replace mac os cli
LC_ALL=C find clusters -type f -exec sed -i '' 's|test|toto|g' {} + 
```

```
# show images name + tag
k0s ctr images ls -q | grep -v sha256
```

```
kubectl apply -f debug_vault.yml 
kubectl exec -it sqlite-debug -- sh  
sqlite3 /data/db.sqlite3
sqlite> delete from sso_auth;
sqlite> delete from sso_user;
```

## CROWDSEC

```
cscli bouncers add traefik-bouncer

cscli bouncers list
cscli decisions list
cscli alert list
cscli collections list
cscli scenario list
cscli machine list
cscli notifications list
cscli allowlists list

cscli metrics show appsec
cscli metrics show parsers
cscli metrics show acquisition


cscli allowlists create maintenance -d "Test"
cscli allowlists add maintenance 192.168.1.0/24 -d "Test"
cscli allowlists inspect maintenance

cscli decisions add --ip <IP> --duration 5m --reason "test"
cscli parsers inspect crowdsecurity/public-dns-allowlist

#! test 
echo '{"ClientHost":"9.9.9.9","RequestPath":"/wp-login.php","RequestMethod":"GET","DownstreamStatus":404,"RequestHost":"test.domain","time":"2026-07-20T02:35:00Z"}' | cscli explain --type traefik -f -

# Add bouncer then machine blocklist-import

cscli bouncers add blocklist-import

cscli machines add blocklist-import --password 'XXXXX' -f - 

cscli machines add <login> --password '<password>' -f /dev/null 

cscli lapi status

cscli decisions add --ip X.X.X.X --type captcha --duration 10m --bypass-allowlist
```

# UPGRADE NODE

apt update

apt install unattended-upgrades 

apt list --upgradable

unattended-upgrade --dry-run --debug

systemctl enable --now apt-daily.timer
systemctl enable --now apt-daily-upgrade.timer

6.12.88+deb13-amd64

```
/etc/apt/apt.conf.d/50unattended-upgrades

// List of packages to not update
Unattended-Upgrade::Package-Blacklist {
        "grub*";
//      "vim";
//      "libc6";
//      "libc6-dev";
//      "libc6-i686";
};
// Automatically reboot *WITHOUT CONFIRMATION* if a
// the file /var/run/reboot-required is found after the upgrade
Unattended-Upgrade::Automatic-Reboot "false";



/etc/apt/apt.conf.d/02periodic

// Enable the update/upgrade script (0=disable)
APT::Periodic::Enable "1";
// Do "apt-get update" automatically every n-days (0=disable)
APT::Periodic::Update-Package-Lists "1";
// Do "apt-get upgrade --download-only" every n-days (0=disable)
APT::Periodic::Download-Upgradeable-Packages "1";
// Run the "unattended-upgrade" security upgrade script
// every n-days (0=disabled)
// Requires the package "unattended-upgrades" and will write
// a log in /var/log/unattended-upgrades
APT::Periodic::Unattended-Upgrade "1";
// Do "apt-get autoclean" every n-days (0=disable)
APT::Periodic::AutocleanInterval "7";
// sleep for a random interval of time (default 30min)
APT::Periodic::RandomSleep "1800";
```


# MATTERMOST


```
mmctl --local plugin list 
mmctl --local plugin enable antivirus    

clamav-clamav.clamav:3310
```

cli: mmctl 

```
RTC Server Address (UDP)    0.0.0.0
RTC Server Address (TCP)    0.0.0.0
RTC Server Port (UDP)       8445
RTC Server Port (TCP)       8445
ICE Host Override           PUBLIC_IP 
```

Integration > Slash command 

```
P2P Command
Call with Mirotalk
p2p
https://p2p.${CLUSTER_DOMAIN}/mattermost
POST 
AutoComplete
Call with Mirotalk
```

Add token to mirotalk App then /p2p in mattermost 


# SABLIER 

```
  postRenderers:
    - kustomize:
        patches:
          - target:
              kind: Deployment
              name: servarr-bazarr     
            patch: |
              apiVersion: apps/v1
              kind: Deployment
              metadata:
                name: servarr-bazarr     
                labels:
                  sablier.enable: "true"
                  sablier.group: bazarr     
```



```
    sablier.enable: "true"
    sablier.group: "my-app-group"
    sablier.idle.replicas: "1"

    sablier.idle.replicas: 1
    sablier.idle.memory: 64m
    sablier.idle.cpu: 0.1
    sablier.active.memory: 512m
    sablier.active.cpu: 2.0
```


# HEADSCALE 


docker run --rm ghcr.io/juanfont/headscale:latest generate private-key 

```
headscale apikeys list
headscale preauthkeys list
headscale users list 
headscale nodes list 
headscale nodes list-routes

headscale preauthkeys create --expiration 90d --tags tag:public
headscale preauthkeys create --expiration 90d --tags tag:private
```

Add user in headscale then headplane

First connection user on headplane make him owner (admin) but you can connect to with the headscale api key 

```
tailscale up --login-server https://scale.${CLUSTER_DOMAIN}
Auto create user with SSO + Enroll or not the device 
then go on headplane to link headscale user to an headplane user with default role member (no access to machines or users)
```

Exit node

```
tailscale set --advertise-exit-node
Go on UI then machine settings => Allow exit node
```

Test 

```
tailscale serve --bg --http=80 localhost:8080 => probe for the middleware plugin
tailscale serve --http=80 off
tailscale dns status
```

# DAVICAL / RUSTICAL

```bash 
# NO PATH IN ENV => BIN 
/davical-admin db init
/davical-admin db upgrade 
/davical-admin user create toto
/davical-admin user modify toto -email test@toto.com
/davical-admin user modify toto -admin 
/davical-admin user show toto
/davical-admin user --help
/davical-admin user list
/davical-admin user passwd 
```
