# 🏍 TackIO - Gerenciamento de pedidos e rastreamento de entregas para delivery regional e local!

## Motivações
Ter acesso a opções de previsibilidade e transparência em serviços de delivery traz uma melhor experiencia para os usuários, fornecer um monitoramento das suas encomendas mais detalhado pode dizer se o pedido vai demorar muito, se ainda esta longe, se houve um imprevisto ou se já esta na porta de casa! 

Apesar de serviços como o IFOOD oferecer estratégias de monitoramento de encomendas, ele não é tão difundido em pequenas regiões, em especial as cidades pequenas que contam com serviços de delivery locais.

Pensando nisso, o TrackIO é uma solução para serviços de delivery local que fornece integração e rastreamento de pedidos em tempo real.

##  Sobre o sistema
O TrackIO fornece a integração de um sistema de pedidos para o seu negócio de delivery, seja de comida, suprimentos, mercado, etc. Ele oferece uma aplicação mobile para os entregadores, que os permite se cadastras, escolher pedidos e iniciar a rota deles. Além disso, oferecemos para seus clientes, um mapa com todo o rastreamento da encomenda em tempo real, via email! Super fácil de ver!


## Modelo lógico
https://drive.google.com/file/d/1YGare2Xm7YBCXXfFWwICk29Ey_lofeTD/view

## Documento de requisitos
<b style="font-weight:normal;" id="docs-internal-guid-340e07bf-7fff-d451-b9ba-6dd688f658ba"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Histórico de alterações</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Versão | Data | Descrição | Autor
-- | -- | -- | --
1.0 | 30/05/2025 | Criar documento de requisitos e adicionar informações | Karen
1.1 | 02/06/2025 | Adicionar Informações sobre auditoria e logging | Mirla e Karen
1.2 | 03/06/2025 | Adicionar informações de processo de software e nova representação da arquitetura | Mirla e Karen

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-3ea54eb6-7fff-08d1-03c3-66c0e1b1f938"><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -21.82677165354331pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Informações gerais</span></p></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Item | Descrição
-- | --
Projeto | Serviço de pedidos e rastreamento de entregas
Versão | 1.0
Autores | Karen da Silva Dantas Nobre, Mirla Isabel Lopes Gomes, Lucas Gabriel de Queiroz Souza
Orientador | Thiago Henrique Freire de Oliveira
Curso | Análise e desenvolvimento de sistemas
Instituição | Instituto Federal de Ciência e Tecnologia do Rio Grande do Norte - IFRN

</div></b>


<b style="font-weight:normal;" id="docs-internal-guid-62754c9b-7fff-39dc-e823-d5cb6d51e54d"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -21.82677165354331pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Objetivo do documento</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Este documento visa o levantamento dos requisitos funcionais e não funcionais do projeto, no formato de histórias de usuário, para o melhor esclarecimento das funcionalidades de cada atuante.</span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -21.82677165354331pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Visão geral do sistema</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Sistema de integração para empresas, oferecendo gerenciamento de pedidos e rastreamento, por meio de uma aplicação mobile, permitindo aos entregadores se cadastrarem e iniciarem a rota de seus pedidos atribuídos. Clientes dos pedidos terão acesso por meio de um email, ao mapa de rastreamento do pedido.</span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -21.82677165354331pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;text-align: justify;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Perfis de usuário</span></p></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Cliente | Recebe via email, um código e o link do mapa para rastreio do pedido
-- | --
Empresa | Se cadastra na plataforma para gerenciar pedidos criados
Entregador | Se cadastra no aplicativo para gerenciar seus pedidos atribuídos e iniciar rota.

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-1ddba6f6-7fff-aeed-37bc-f37a16369d52"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-01 | Visualizar rastreio do pedido
-- | --
História | Como Cliente,gostaria de acessar o link de rastreio do meu pedido através de um link e um código de acessopara ver o andamento do meu pedido
Critérios de avaliação | - Cliente recebe link por e-mail- Só pode acessar com código- Página HTML mostra mapa com trajeto do entregador
Prioridade | Alta

</div></b>

<b style="font-weight:normal;" id="docs-internal-guid-c371eb8a-7fff-1c45-566b-793dfe772b59"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-02 | Cadastro na plataforma
-- | --
História | Como Empresa,gostaria de me cadastrar por credenciais ou por aplicativos de terceiros (Google)para gerenciar o andamento dos meus pedidos por meio do serviço integrado
Critérios de avaliação | - Solicita CNPJ, nome e endereço- Permite login via Google
Prioridade | Alta

</div></b>

<b style="font-weight:normal;" id="docs-internal-guid-d3f2966a-7fff-9118-bb75-e2fa81de4cf3"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-03 | Cadastrar pedido
-- | --
História | Como Empresa,gostaria de criar um pedido com dados do cliente e da entrega
Critérios de avaliação | - Preencher nome, CPF, endereço, descrição- Pedido salvo com status “Aguardando retirada”
Prioridade | Alta

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-3060946a-7fff-c700-bb84-de9b0596aa5e"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-04 | Listar pedidos
-- | --
História | Como Empresa,gostaria de ver todos meus pedidos criados
Critérios de avaliação | - Mostrar código, cliente, status, entregador- Permite filtrar por status
Prioridade | Média

</div><br /></b>


<b style="font-weight:normal;" id="docs-internal-guid-568fd4ef-7fff-f00a-2bd3-b8101a79fe54"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-05 | Ver status do pedido
-- | --
História | Como Empresa,gostaria de ver o status dos meus pedidos
Critérios de avaliação | - Exibe status: Aguardando, Em rota, Entregue
Prioridade | Alta

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-8b0e8fde-7fff-28ad-2331-2ad277fe2a22"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-06 | Cadastro de entregador
-- | --
História | Como Entregador,gostaria de me cadastrar no aplicativopara escolher e enviar pedidos
Critérios de avaliação | - Preencher nome, CPF, CNH, endereço- Aguardando aprovação
Prioridade | Alta

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-6eef1ecd-7fff-6810-adaf-44dc317df1d7"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-07 | Ver entregas atribuídas
-- | --
História | Como Entregador,gostaria de ver os pedidos que fui designadopara escolher qual começar a rota
Critérios de avaliação | - Lista pedidos por ordem- Mostra status e endereço
Prioridade | Alta

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-d12b3813-7fff-7d08-513e-5aceb22380ac"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-08 | Iniciar rota da entrega
-- | --
História | Como Entregador,gostaria de iniciar a rota de um pedido
Critérios de avaliação | - Muda status para “Em rota”- Começa captura de localização
Prioridade | Alta

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-e79184b7-7fff-901c-66fa-31dfcf719af6"><div dir="ltr" style="margin-left:0pt;" align="left">
HU-09 | Ver trajeto no mapa
-- | --
História | Como Entregador,gostaria de ver o caminho até o destino
Critérios de avaliação | - Integra com Google Maps- Mostra rota com base no endereço
Prioridade | Média

</div><br /></b>

<b style="font-weight:normal;" id="docs-internal-guid-d2f6df08-7fff-adaf-6b80-8c0a669133fb"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -21.82677165354331pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Requisitos não funcionais</span></p></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
RNF-01 | Entregadores autorizados
-- | --
Categoria | Segurança
Descrição | Apenas entregadores autorizados podem iniciar a rota de um pedido
Critérios de avaliação | - Entregadores devem ser cadastrados e autenticados
Prioridade | Alta

</div></b>


<b style="font-weight:normal;" id="docs-internal-guid-f0c07c17-7fff-edd2-c536-60a86d411d18"><div dir="ltr" style="margin-left:0pt;" align="left">
RNF-02 | Carregamento do mapa
-- | --
Categoria | Desempenho
Descrição | O mapa deve ser atualizado visualmente a cada 30 segundos
Critérios de avaliação | - Mapa sofre atualizações a cada 30 segundos de intervalo
Prioridade | Alta

</div><br /></b>


<b style="font-weight:normal;" id="docs-internal-guid-ad034bfc-7fff-1e65-27d7-cde0ed1e65aa"><div dir="ltr" style="margin-left:0pt;" align="left">
RNF-03 | Portabilidade do aplicativo
-- | --
Categoria | Compatibilidade
Descrição | O aplicativo deve rodar em Android e IOS
Critérios de avaliação | - Sistema do app construído em React Native
Prioridade | Alta

</div><br /></b>


<b style="font-weight:normal;" id="docs-internal-guid-92ae82a3-7fff-327e-680a-f2cc923d5147"><div dir="ltr" style="margin-left:0pt;" align="left">
RNF-04 | Código documentado
-- | --
Categoria | Manutenabilidade
Descrição | O código deve estar documentado
Critérios de avaliação | - Uso de docstrings
Prioridade | Média

</div><br /></b>


<b style="font-weight:normal;" id="docs-internal-guid-4fee2775-7fff-4d42-dbca-8049c81d6535"><div dir="ltr" style="margin-left:0pt;" align="left">
RNF-04 | Testabilidade de endpoints
-- | --
Categoria | Testabilidade
Descrição | O sistema deve fornecer uma API documentada para testes
Critérios de avaliação | - Uso do swagger
Prioridade | Média

</div><br /></b>

## Representação da arquitetura de software

![Projeto Integrador 2025-Page-3 (1)](https://github.com/user-attachments/assets/75a094bc-0a18-4455-8dbd-fb6b988d4738)

## Auditoria e Logging