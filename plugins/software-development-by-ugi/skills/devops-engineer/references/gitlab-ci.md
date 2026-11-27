# GitLab CI — Pola & Template

Konvensi skill ini untuk pipeline berbasis GitLab CI. GitLab self-hosted sangat umum di lingkungan BUMN/internal — pola di sini mengasumsikan itu sebagai kemungkinan besar.

## Struktur & stages standar

Satu file `.gitlab-ci.yml` di root repo. Stages baku skill ini:

```yaml
stages:
  - build
  - test
  - scan
  - deploy-staging
  - deploy-prod
```

Untuk monorepo microservice (mis. 5 service seperti PLN Daily), gunakan `rules: changes:` agar hanya service yang berubah yang di-build, atau pecah per service dengan `include:` — jangan build semua service di setiap push.

## Template dasar

Contoh Golang (pola sama untuk stack lain — ganti image & perintah):

```yaml
variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

build:
  stage: build
  image: golang:1.22
  script:
    - go build ./...

test:
  stage: test
  image: golang:1.22
  script:
    - go test ./... -race -coverprofile=coverage.out
  # Integrasi automation script qa-tester di sini bila ada
  coverage: '/coverage: \d+\.\d+% of statements/'

scan:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy fs --severity HIGH,CRITICAL --exit-code 1 .

build-image:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE -t $CI_REGISTRY_IMAGE:latest .
    - docker push $IMAGE
    - docker push $CI_REGISTRY_IMAGE:latest
  rules:
    - if: $CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_TAG
```

GitLab punya **Container Registry bawaan** (`$CI_REGISTRY_IMAGE`) — untuk self-hosted, ini sering jadi registry internal paling praktis, tidak perlu Harbor terpisah kecuali sudah ada.

## Environments & deployment

```yaml
deploy-staging:
  stage: deploy-staging
  environment:
    name: staging
    url: https://staging.internal.example
  script:
    - # SSH / kubectl sesuai target (lihat bawah)
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-prod:
  stage: deploy-prod
  environment:
    name: production
  script:
    - # deploy prod
  rules:
    - if: $CI_COMMIT_TAG =~ /^v/
      when: manual        # gate manual approval — default aman untuk prod
```

`when: manual` membuat job prod menunggu klik manusia — padanan "required reviewers" di GitHub. Tambahkan `allow_failure: false` agar pipeline tidak dianggap sukses sebelum deploy dijalankan.

## Deploy ke VM via SSH

```yaml
deploy-staging:
  stage: deploy-staging
  image: alpine:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$DEPLOY_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && ssh-keyscan $DEPLOY_HOST >> ~/.ssh/known_hosts
  script:
    - ssh $DEPLOY_USER@$DEPLOY_HOST "cd /opt/app-name && IMAGE_TAG=$CI_COMMIT_SHORT_SHA docker compose pull && IMAGE_TAG=$CI_COMMIT_SHORT_SHA docker compose up -d"
```

Rollback = job manual `rollback` yang menerima variable `ROLLBACK_TAG` dan menjalankan script sama dengan tag lama.

## Runner untuk lingkungan internal

GitLab self-hosted butuh **GitLab Runner** terinstal (biasanya di VM internal, executor `docker`). Catat di kontrak output:
- Runner harus bisa menjangkau registry & server target
- Untuk job `docker build`, executor perlu docker-in-docker (dind) atau socket binding — dind lebih aman untuk shared runner
- Registrasi runner: butuh registration token dari Admin Area / project Settings → CI/CD → Runners

## Kontrak yang wajib dilistkan di output

- CI/CD Variables yang harus diisi (Settings → CI/CD → Variables): `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` (type: file/masked), dst.
- Kebutuhan runner (di mana dipasang, executor apa)
- Protected branches & protected tags (variable ber-flag *protected* hanya tersedia di sana — pakai untuk kredensial prod)
