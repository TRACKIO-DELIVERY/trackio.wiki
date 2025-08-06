
## Modelo lógico
https://drive.google.com/file/d/1YGare2Xm7YBCXXfFWwICk29Ey_lofeTD/view

# Auditoria de Dados com Triggers no PostgreSQL

Este documento descreve o processo de implementação de uma auditoria automática no banco de dados PostgreSQL por meio de funções (`FUNCTION`) e gatilhos (`TRIGGER`). A auditoria é aplicada às tabelas `core_order` e `core_user` para registrar operações de **INSERT**, **UPDATE** e **DELETE**, garantindo rastreabilidade e segurança sobre alterações de dados sensíveis.

---

## Objetivo

Monitorar e registrar todas as alterações realizadas nas tabelas mencionadas, armazenando:

- Tipo da operação executada (inserção, atualização ou exclusão);
- Usuário responsável pela modificação;
- Dados antigos e/ou novos;
- Carimbo de data/hora da operação;
- Tabela afetada.

Esse mecanismo é especialmente útil para:

- Conformidade com normas de auditoria (LGPD, GDPR, etc.);
- Detecção de alterações indevidas;
- Rastreabilidade de ações em sistemas críticos.

---

## Estrutura da Auditoria

### Tabelas de Log (Auditoria)

Você deve garantir que existam duas tabelas para armazenar os logs:

- `core_orderlog`
- `core_userlog`

#### Estrutura sugerida:

```sql
CREATE TABLE core_orderlog (
    id SERIAL PRIMARY KEY,
    id_do_pedido INTEGER,
    acao TEXT,
    mensagem JSONB,
    timestamp TIMESTAMP DEFAULT now()
);

CREATE TABLE core_userlog (
    id SERIAL PRIMARY KEY,
    id_do_usuario INTEGER,
    acao TEXT,
    mensagem JSONB,
    timestamp TIMESTAMP DEFAULT now()
);
