# Desafio Modelagem e Transformação de Dados com DAX com Power BI

## 1. Objetivo
Construir um modelo dimensional em esquema estrela a partir da base `Financial Sample`, separando tabelas fato e dimensão para otimizar análises no Power BI.

## 2. Etapas de Construção

### 2.1 Preparação e Backup
- Importação da base `Financials` para o Power BI
- Duplicação da tabela original renomeada para `Financials_origem` e oculta da exibição de relatório, servindo como backup

### 2.2 Criação das Tabelas Dimensão
1. **D_Produtos**: Criada a partir de `Financials_origem` usando "Remover Duplicatas" na coluna `Product`. Adicionado `ID_produto` como índice.
2. **D_Paises**: Criada removendo duplicatas da coluna `Country`. Adicionado `ID_pais` como índice.
3. **D_Descontos**: Criada removendo duplicatas da coluna `Discount Band`. Adicionado `ID_desconto` como índice.

### 2.3 Criação da Tabela Fato
1. **F_Vendas**: Duplicada de `Financials_origem`
2. **Mesclagem**: Realizado `Mesclar Consultas` com as 3 dimensões para trazer os IDs
3. **Limpeza**: Removidas as colunas de texto `Product`, `Country`, `Discount Band`, mantendo apenas os IDs e métricas como `Sales`, `Profit`, `Units Sold`

### 2.4 Modelagem
- Relacionamentos criados na **Visão de Modelo** com cardinalidade 1:* 
- `D_Produtos[ID_produto]` → `F_Vendas[ID_produto]`
- `D_Paises[ID_pais]` → `F_Vendas[ID_pais]`
- `D_Descontos[ID_desconto]` → `F_Vendas[ID_desconto]`

## 3. Validação do Modelo
Criada página `Validação Modelo` com 3 matrizes para testar a integridade:
- **Matriz por País**: `D_Paises[Pais]` + `Soma de Sales`
- **Matriz por Produto**: `D_Produtos[Product]` + `Soma de Sales`
- **Matriz por Desconto**: `D_Descontos[Desconto]` + `Soma de Sales`

**Resultado:** Todas as matrizes totalizam **118.726.350,26**, confirmando que não houve perda de dados e os relacionamentos estão corretos.

## 4. Arquivos da Entrega
- `Desafio_Modelo_Estrela.pbix`: Arquivo Power BI com modelo completo
- `01_modelo_estrela.png`: Print do esquema estrela na Visão de Modelo
- `02_validacao_modelo.png`: Print da página de validação com as 3 matrizes
