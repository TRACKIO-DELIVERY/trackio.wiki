# Order service

Esse serviço foi projeto para autenticar empresas e receber seus pedidos para gerenciá-los e fornecer o monitoramento de seus status e trajetos. Ele recebe via mensageria, os status e link para o rastreamento de cada pedido que esteja aceito, em rota ou entregado.

## Tecnologias
- Django e Django rest framework
- Celery
- Postgres
- Google geocode
- Docker
- RabbitMQ

- [Acesse a documentação do swagger aqui](https://trackio.amisahdev.com.br/api/docs)

# Tracking service

Esse serviço foi projetado para fornecer a visualização do trajeto do rastreamento de cada pedido. Ele recebe quais pedidos foram aceitos, estão em rota ou entregues, e se comunica com o Order service através de filas de mensageria para enviar os dados necessários.

## Tecnologias
- Node js e Express
- Websockets com Socket.IO
- Postgres
- Google Maps e Google directions
- Docker
- RabbitMQ

- [Acesse a documentação do swagger aqui](https://trackio.amisahdev.com.br/api/docs)

## Endpoints

### /track/map/:orderId
Rota que serve um mapa estático para um pedido

### /track/route-preview
- Request body
```
{ "orderId:" "string"
```
- Reponse
```
{
  "coords": {
    "origin": {
      "lat": 0,
      "lng": 0
    },
    "destination": {
      "lat": 0,
      "lng": 0
    }
  }
}
```

### /track/accept-route
Informa ao servidor a rota que será rastreada no mapa

- Request body
```
{ "orderId:" "string"
```
- Reponse
```
{
  "message":"string"
}
```

### /track/start-route
Verifica se o pedido está realmente pronto, e retorna um boolean indicando pro aplicativo que ele pode emitir as localizações no socket
- Request body
```
{ "orderId:" "string"
```
- Response
```
{
  "message": "string",
  "orderId": "string",
  "canStartSendingLocation": boolean
}
```

### /track/queue/accepted
Envia para fila `accepted.orders.queue` do rabbitMQ
- Request body
```
{ 
   "order_id:" "string",
   "delivery_person": "string",
   "order_status": number,
   "url":"string"

}
```
- Response
```
{
  "message": "string",
}
```
### /track/queue/in-route
Envia para fila `in_route.orders.queue` do rabbitMQ
- Request body
```
{ 
   "order_id:" "string",
   "order_status": number,
}
```
- Response
```
{
  "message": "string",
}
```

### /track/queue/finished
Envia para fila `delivered.orders.queue` do rabbitMQ
- Request body
```
{ 
   "order_id:" "string",
   "order_status": number,
}
```
- Response
```
{
  "message": "string",
}
```