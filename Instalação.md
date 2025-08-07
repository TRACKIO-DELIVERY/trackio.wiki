### Requisitos
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

# Instalação do ambiente containerizado com os serviços
Esse é um repo que reúne todos os serviços, com gerenciamento de rotas e throttling de requisições com Kong, monitoramento e logging.
Para entender mais sobre essas ferramentas veja <a href="https://github.com/TRACKIO-DELIVERY/infra/">infra</a>

## 1 - Clone o repositório
```
git clone --recurse-submodules https://github.com/TRACKIO-DELIVERY/trackio
```

> Utilize o arquivo `.env.template` e crie seu arquivo de gerenciamento de variáveis `.env`

Para atualizar seu repo para a referência mais atual de cada submodulo
```
git submodule update --remote --merge
```

## 2 - Inicialize o projeto

```
docker-compose up -d --build
```

# Instalação do order service


## 1. Clone o repositório 
```
git clone https://github.com/TRACKIO-DELIVERY/order-service.git
cd order-service
```

## 2. Certifique de que possui toda das variáveis corretas no `.envs/.local/`. Substituindo o que for necessário.

📂 .envs/.locals/.google
```
`GOOGLE_GEOCODE_API_KEY` = API Key Google
`GOOGLE_CLIENT_ID_WEB` = CLIENT ID WEB APP
`GOOGLE_CLIENT_ID_MOBILE`= CLIENT ID WEB APP  #especificamente utilizado pelo app para autenticação oAuth2
`GOOGLE_SECRET_KEY` = CLIENT WEB SECRET
`SOCIAL_PASSWORD_SECRET` = Senha utilizada para popular usuários com login social
```

## 3. Faça build e inicialize o serviço e suas dependências
```
docker compose -f docker-compose.local.yml up --build
```

# Instalação do tracking service

### Requisitos
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

## 1. Clone o repositório 
```
git clone https://TRACKIO-DELIVERY/tracking-service.git
cd tracking-service
```

## 2. Certifique de que possui toda das variáveis corretas no `.env`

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
## 3. Faça build e suba os serviços
```
docker compose up --build
```

# Instalação do app

## Requisitos

- Tenha uma conta na EAS

## 1. Clone o repositório e instale as dependências
```
git clone https://TRACKIO-DELIVERY/tracking-service.git
cd tracking-service
```

## 2. Instale a cli da EAS e faça login
```
npm install -g eas-cli
eas login
```
Importante! Confira se o projeto tem o arquivo eas.json


## 3. Escolha como vai buildar e rodar (Android studio ou usando o próprio dispositivo)

### Usando android studio

- Instale o android e studio e coloque `ANDROID_HOME` nas variáveis de ambiente do computador
- Instale o JAVA JDK 17 ou mais, e coloque `JAVA_HOME` nas variáveis de ambiente do computador

### Usando o dispositivo com depuração via USB  

- Acesse as configurações de desenvolvedor do celular e permita depuração via USB

## 4. Escolha se quer buildar localmente ou remotamente

### Build local
São essenciais para o desenvolvimento, mas certifique de ter o ambiente configurado, e siga os passos:
- Rode `npx expo prebuild` para gerar os arquivos nativas `android` e `ios`
- Rode `npx expo run:android ou ios` para buildar o app no emulador ou dispostivo conectado. Esse comando faz o build a em seguida abre no dispositivo especificado (Use esse comando sempre que adicionar uma nova lib ou configuração nativa, pois é preciso gerar uma nova build para não sofrer conflitos)
- Se já tem a build, e fez apenas mudanças no javascript/typescrit, use o comando: `npx expo start --dev-client`. Ele verifica se já tem uma build instalada e a executa.

### Build remota
Se não quiser configurar ambiente na sua máquina, use builds remotas na nuvem EAS (Expo Application Services). Certifique de ter a cli instalada globalmente e logado via terminal.

- Rode `eas build --platform android --profile development`
- Acesse o dashboard na EAS e instale a build gerada
