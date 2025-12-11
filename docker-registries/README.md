# Docker Registry Local

Registry local com interface web para gerenciar imagens Docker.

- **Registry**: `localhost:5000`
- **Interface Web**: `http://localhost:9090`

---

## Iniciar

```bash
docker-compose up -d
```

## Parar

```bash
docker-compose down
```

## Parar e remover volumes (apaga todas as imagens)

```bash
docker-compose down -v
rm -rf ./data
```

---

## Comandos do dia a dia

### Taguear imagem para o registry local

```bash
docker tag minha-imagem localhost:5000/minha-imagem:v1.0
```

### Enviar imagem (push)

```bash
docker push localhost:5000/minha-imagem:v1.0
```

### Baixar imagem (pull)

```bash
docker pull localhost:5000/minha-imagem:v1.0
```

### Rodar imagem do registry local

```bash
docker run -d localhost:5000/minha-imagem:v1.0
```

---

## Consultas via API

### Listar todos os repositórios

```bash
curl http://localhost:5000/v2/_catalog
```

### Listar tags de uma imagem

```bash
curl http://localhost:5000/v2/minha-imagem/tags/list
```

### Ver manifesto de uma tag

```bash
curl http://localhost:5000/v2/minha-imagem/manifests/v1.0
```

---

## Deletar imagens

### Pela interface web

Acesse `http://localhost:9090`, clique na imagem e delete.

### Via linha de comando

1. Obter o digest da imagem:

```bash
curl -I -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
  http://localhost:5000/v2/minha-imagem/manifests/v1.0
```

Copie o valor do header `Docker-Content-Digest`.

2. Deletar pelo digest:

```bash
curl -X DELETE http://localhost:5000/v2/minha-imagem/manifests/sha256:xxxxx
```

3. Rodar garbage collector para liberar espaço:

```bash
docker exec registry bin/registry garbage-collect /etc/docker/registry/config.yml
```

---

## Limpeza completa

### Remover imagens não utilizadas do Docker local

```bash
docker image prune -a
```

### Limpar tudo do registry (recomeçar do zero)

```bash
docker-compose down
rm -rf ./data
docker-compose up -d
```

---

## Usar em rede local (outras máquinas)

Se quiser acessar o registry de outras máquinas na rede, configure nos clientes:

Edite `/etc/docker/daemon.json`:

```json
{
  "insecure-registries": ["192.168.x.x:5000"]
}
```

Reinicie o Docker:

```bash
sudo systemctl restart docker
```

Depois use o IP no lugar de localhost:

```bash
docker pull 192.168.x.x:5000/minha-imagem:v1.0
```

---

## Estrutura

```
.
├── docker-compose.yml
├── data/                  # Imagens persistidas (criado automaticamente)
└── README.md
```

---

## Portas

| Serviço        | Porta |
| -------------- | ----- |
| Registry (API) | 5000  |
| Interface Web  | 9090  |
