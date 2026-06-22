# Laboratório K8s

Laboratório de Pods e Services no Kubernetes (Docker Desktop / kubectl).

## Recursos do projeto

| Arquivo | Tipo | Nome | Imagem / Detalhe |
|---|---|---|---|
| `primeiro-pod.yaml` | Pod | `portal-noticias` | `aluracursos/portal-noticias:1` |
| `portal-noticias.yaml` | Pod | `nginx-pod-declarativo` | `nginx:stable` |
| `pod-1.yaml` | Pod | `pod-1` | `nginx:latest` (label `app: primeiro-pod`) |
| `pod-2.yaml` | Pod | `pod-2` | `nginx:latest` (label `app: segundo-pod`) |
| `svc-pod-1.yaml` | Service | `svc-pod-1` | NodePort `30000` → `primeiro-pod` |
| `svc-pod-2.yaml` | Service | `svc-pod-2` | ClusterIP `9000` → `segundo-pod` |

## Criar os recursos

```bash
# aplicar um arquivo específico
kubectl apply -f .\portal-noticias.yaml

# acompanhar a subida dos pods
kubectl get pods --watch

# inspecionar
kubectl get pods -o wide       
```

## Como o Service se comunica com o Pod

O Service encontra o Pod pelo par **`selector` (no Service) ↔ `labels` (no Pod)**. Eles precisam ser idênticos.

```
svc-pod-2 (Service)          pod-2 (Pod)
  selector:          ─────►    labels:
    app: segundo-pod             app: segundo-pod
```

Mesma lógica em `svc-pod-1` ↔ `pod-1` com `app: primeiro-pod`.

## Tipos de Service usados

- **NodePort** (`svc-pod-1`): expõe o pod fora do cluster numa porta fixa do node (`30000`). Acesso via `localhost:30000`. Faixa válida: `30000–32767`.
- **ClusterIP** (`svc-pod-2`): IP interno apenas. Só acessível de dentro do cluster, em `port: 9000` redirecionando para `targetPort: 80`.
  `port` é a porta do Service; `targetPort` é a porta do container. Se omitir `targetPort`, ele assume o valor de `port` (por isso o `#targetPort: 80` comentado em `svc-pod-1` funciona — o container expõe a 80, mas o port do service também é 80).

## Testar conectividade interna (ClusterIP)

```bash
kubectl exec -it pod-1 --bash  curl 10.106.130.115:9000
```
