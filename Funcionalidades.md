# Conheça as funcionalidades

### Perfis de usuário

<b style="font-weight:normal;" id="docs-internal-guid-1ddba6f6-7fff-aeed-37bc-f37a16369d52"><div dir="ltr" style="margin-left:0pt;" align="left">
Perfil | Função  
-- | --
Cliente | Recebe via email, um código e o link do mapa para rastreio do pedido
Empresa | Se cadastra na plataforma para gerenciar pedidos criados
Entregador | Se cadastra no aplicativo para gerenciar seus pedidos atribuídos e iniciar rota.

</div></b>

***

## Funcionalidades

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

## Requisitos não funcionais

<b style="font-weight:normal;" id="docs-internal-guid-d2f6df08-7fff-adaf-6b80-8c0a669133fb"><br /><div dir="ltr" style="margin-left:0pt;" align="left">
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

## Casos de uso
![TRACKPREE22](https://github.com/user-attachments/assets/a32d30ca-13ee-4226-8a3c-8ad5853566eb)

