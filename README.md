# Análise de Domínio - Sistema de Gerenciamento de Estoque

## Entidades de Domínio

### 1. **Produto**

- **Atributos identificados:**
  - ID único (número de identificação)
  - Nome/Descrição
  - Tamanho
  - Cor
  - Quantidade em estoque
  - Quantidade mínima definida
  - Preço/Valor

### 2. **Estoque**

- **Atributos identificados:**
  - Quantidade atual
  - Quantidade mínima
  - Localização/Posição
  - Data da última movimentação

### 3. **Alerta**

- **Atributos identificados:**
  - Tipo (estoque baixo)
  - Produto relacionado
  - Data/Hora do alerta
  - Status (enviado, lido, resolvido)
  - Canal de envio (email, notificação sistema)

### 4. **Venda**

- **Atributos identificados:**
  - Data da venda
  - Produto vendido
  - Quantidade vendida
  - Valor da venda
  - Lucro gerado

### 5. **Histórico de Movimentação**

- **Atributos identificados:**
  - Data/Hora da movimentação
  - Tipo de movimentação (entrada, saída, venda)
  - Produto
  - Quantidade
  - Saldo anterior
  - Saldo atual

### 6. **Ordem de Compra**

- **Atributos identificados:**
  - Número da ordem
  - Data de criação
  - Produto
  - Quantidade solicitada
  - Fornecedor
  - Status (pendente, enviada, recebida)
  - Data prevista de entrega

### 7. **Fornecedor**

- **Atributos identificados:**
  - Nome/Razão social
  - Dados de contato
  - Produtos fornecidos
  - Prazo de entrega
  - Status de integração

## Casos de Uso (Ações da Aplicação)

### Gestão de Produtos

1. **Cadastrar Produto** - Adicionar novo produto com ID único e informações detalhadas
2. **Atualizar Informações do Produto** - Modificar dados como tamanho, cor, preço
3. **Consultar Produto** - Buscar produto por ID ou características
4. **Definir Quantidade Mínima** - Estabelecer limite mínimo de estoque por produto

### Controle de Estoque

5. **Registrar Entrada de Estoque** - Adicionar produtos ao estoque
6. **Registrar Saída de Estoque** - Remover produtos do estoque (vendas, perdas)
7. **Consultar Estoque Atual** - Verificar quantidade disponível de produtos
8. **Atualizar Estoque** - Ajustar quantidades manualmente

### Sistema de Alertas

9. **Gerar Alerta de Estoque Baixo** - Criar alerta quando produto atinge quantidade mínima
10. **Enviar Alerta por Email** - Disparar notificação via email
11. **Exibir Notificação no Sistema** - Mostrar alerta na interface do sistema
12. **Gerenciar Status de Alertas** - Marcar alertas como lidos/resolvidos

### Relatórios e Histórico

13. **Visualizar Histórico de Vendas** - Consultar vendas por período
14. **Calcular Lucro por Produto** - Determinar rentabilidade individual
15. **Identificar Produtos Mais Vendidos** - Rankear produtos por performance
16. **Analisar Tendências de Estoque** - Visualizar padrões de movimentação ao longo do tempo
17. **Gerar Relatório de Movimentações** - Listar todas as movimentações de estoque

### Gestão de Compras

18. **Criar Ordem de Compra Automaticamente** - Gerar pedidos baseados em estoque mínimo e tendências
19. **Criar Ordem de Compra Manualmente** - Permitir criação manual de pedidos
20. **Gerenciar Status de Ordens** - Acompanhar estado dos pedidos
21. **Receber Mercadorias** - Registrar chegada de produtos solicitados

### Integração com Fornecedores

22. **Cadastrar Fornecedor** - Adicionar novos fornecedores ao sistema
23. **Integrar com Fornecedor** - Estabelecer conexão automática para atualizações
24. **Receber Atualizações de Prazo** - Obter informações automáticas sobre entregas
25. **Consultar Status de Entrega** - Verificar andamento de pedidos junto aos fornecedores
