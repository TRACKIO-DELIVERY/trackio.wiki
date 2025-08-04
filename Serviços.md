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
tendo feito a doc aq precisa colocar na wiki ? pegutnar  a thiago jaja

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