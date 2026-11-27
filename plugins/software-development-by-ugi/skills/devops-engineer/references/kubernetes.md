# Kubernetes — Pola & Template Manifest Dasar

Baca HANYA jika keputusan orkestrasi sudah dikonfirmasi (decision table di SKILL.md). Kubernetes yang tidak dibutuhkan adalah utang operasional, bukan investasi.

## Struktur manifest per service

```
k8s/
├── namespace.yaml
└── <service-name>/
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── secret.yaml        # template saja — nilai asli TIDAK di-commit
    ├── hpa.yaml           # hanya service yang benar-benar butuh autoscale
    └── ingress.yaml       # hanya service yang di-expose keluar
```

Untuk on-premise tanpa cloud LB: ingress controller = **ingress-nginx**, dan kalau sudah ada F5 di depan (umum di lingkungan PLN), F5 cukup mengarah ke NodePort/ingress — jangan tambah layer LB baru yang duplikatif.

## Deployment — pola wajib

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
  namespace: app-prod
spec:
  replicas: 2                      # minimal 2 untuk zero-downtime rolling update
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }
  selector:
    matchLabels: { app: auth-service }
  template:
    metadata:
      labels: { app: auth-service }
    spec:
      containers:
        - name: auth-service
          image: registry.internal/app/auth-service:IMAGE_TAG   # diganti pipeline
          ports: [{ containerPort: 8080 }]
          envFrom:
            - configMapRef: { name: auth-service-config }
            - secretRef: { name: auth-service-secret }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 512Mi }
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
```

Yang tidak boleh dilewatkan (dan alasannya):
- **readinessProbe** — tanpa ini rolling update mengirim trafik ke pod yang belum siap = error 5xx saat setiap deploy. Ini penyebab #1 "deploy-nya bikin down padahal katanya zero-downtime".
- **resources requests/limits** — tanpa requests, scheduler menebak; tanpa limits, satu service bocor memori bisa menjatuhkan node. HPA juga butuh requests untuk menghitung persentase.
- **replicas ≥ 2 + maxUnavailable: 0** untuk service kritis — definisi minimal zero-downtime.

## HPA (untuk service yang layak autoscale)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: auth-service, namespace: app-prod }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: auth-service }
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

HPA butuh **metrics-server** terpasang di cluster — catat di kontrak output. Jangan pasang HPA di semua service secara refleks; scheduler/worker berbasis queue sering lebih tepat di-scale berdasarkan panjang queue (butuh KEDA) atau tidak di-scale sama sekali.

## Deploy & rollback

Deploy dari pipeline:

```bash
kubectl set image deployment/auth-service auth-service=registry.internal/app/auth-service:${IMAGE_TAG} -n app-prod
kubectl rollout status deployment/auth-service -n app-prod --timeout=120s
```

`rollout status` di pipeline itu penting — membuat job deploy **gagal secara eksplisit** kalau pod baru tidak sehat, bukan sukses palsu.

Rollback (masuk runbook):

```bash
kubectl rollout undo deployment/auth-service -n app-prod          # ke revisi sebelumnya
kubectl rollout history deployment/auth-service -n app-prod      # lihat daftar revisi
kubectl rollout undo deployment/auth-service --to-revision=N -n app-prod
```

## Secret & config

- ConfigMap untuk konfigurasi non-rahasia; Secret untuk kredensial. Nilai Secret asli **tidak pernah di-commit** — sediakan `secret.yaml` sebagai template dengan placeholder, isi via `kubectl create secret` manual atau sealed-secrets/vault bila tim siap.
- Perubahan ConfigMap tidak otomatis me-restart pod — sertakan catatan `kubectl rollout restart` di runbook.

## On-premise: k8s penuh vs k3s

Untuk skala menengah on-premise dengan tim DevOps terbatas, **k3s** (Kubernetes ringan, single-binary) sering pilihan lebih jujur daripada cluster kubeadm penuh — API sama, manifest sama, beban operasional jauh lebih kecil. Sebutkan opsi ini saat kebutuhan orkestrasi nyata tapi kematangan tim terbatas.

## Kontrak yang wajib dilistkan di output

- Prasyarat cluster: ingress controller, metrics-server (jika HPA), storage class (jika ada PVC)
- Cara pipeline autentikasi ke cluster (kubeconfig sebagai secret CI, atau service account token)
- Registry credential di cluster (`imagePullSecrets`) untuk registry internal
- Namespace & konvensi penamaan yang dipakai
