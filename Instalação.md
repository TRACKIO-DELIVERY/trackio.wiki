# Instalação do order service
### Requisitos
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

1. Clone o repositório 
```
git clone [https://github.com/TRACKIO-DELIVERY/order-service.git](https://github.com/TRACKIO-DELIVERY/order-service.git)
cd tracking-service
```

2. Certifique de que possui toda das variáveis corretas no `.env`

```
```
3. Faça build e suba os serviços
```
docker compose -f docker-compose.local.yml up --build
```

# Instalação do tracking service

### Requisitos
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

1. Clone o repositório 
```
git clone [https://TRACKIO-DELIVERY/tracking-service.git](https://github.com/TRACKIO-DELIVERY/tracking-service.git)
cd tracking-service
```

2. Certifique de que possui toda das variáveis corretas no `.env`

```
PORT = 3000
RABBITMQ_URL = ''

JWT_SECRET=

POSTGRES_HOST=
POSTGRES_PORT=
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
```
3. Faça build e suba os serviços
```
docker compose up --build
```

# Instalação do app

## Usando android studio

## Usando depuração via USB

-- colocar a chave privada no android settings