
# Arquitetura de Venda de Ingressos

## Visão geral

Arquitetura projetada para suportar alta concorrência na venda de ingressos, garantindo justiça na fila, controle de estoque e segurança nas transações.

## Diagrama de arquitetura

```mermaid
flowchart TB
    A["Clientes<br/>Navegador / Aplicativo"]
    B["CDN + WAF<br/>Cache e proteção contra bots"]
    C["API de Entrada<br/>Registro de chegada"]
    D["Waiting Room<br/>Pré-fila virtual"]
    E["Ordenador Justo<br/>Sorteio inicial e FIFO"]

    F[("Fila Durável<br/>Redis / Broker")]
    G["Controlador de Admissão<br/>Liberação gradual"]
    H["API de Ingressos<br/>Validação do token"]
    I["Serviço de Estoque<br/>Reserva atômica"]
    J[("Banco de Dados<br/>Estoque consistente")]
    K["Serviço de Pagamento<br/>Gateway externo"]
    L["Emissão de Ingresso<br/>QR Code único"]
    M["Expiração da Reserva<br/>Liberação do estoque"]

    A --> B --> C --> D --> E
    E --> F --> G
    G -->|"Token temporário"| H
    H --> I --> J
    J -->|"Reserva confirmada"| K
    K -->|"Pagamento aprovado"| L
    K -->|"Falha ou timeout"| M
    M -->|"Devolve ingresso"| J

    classDef entrada fill:#e3f0ff,stroke:#2878bd,color:#123
    classDef fila fill:#fff1d6,stroke:#c58b24,color:#432
    classDef processamento fill:#e5f5eb,stroke:#328456,color:#123
    classDef financeiro fill:#eee8ff,stroke:#8063bd,color:#123
    classDef erro fill:#ffe5e5,stroke:#c44,color:#511

    class A,B,C entrada
    class D,E,F,G fila
    class H,I,J processamento
    class K,L financeiro
    class M erro
```

## Decisões arquiteturais

- **Waiting Room:** organiza os usuários antes da venda.
- **Fila justa:** sorteio inicial e atendimento FIFO.
- **Admissão controlada:** libera usuários conforme a capacidade.
- **Reserva atômica:** impede vendas acima do estoque.
- **Idempotência:** evita operações duplicadas.
- **Escalabilidade horizontal:** permite aumentar a capacidade dos serviços.

## Garantias

O sistema somente emite o ingresso após a confirmação do pagamento. Reservas expiradas devolvem a unidade ao estoque.
