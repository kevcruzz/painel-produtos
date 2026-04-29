# Formato das Planilhas

## Planilha Mãe

A planilha mãe é a **fonte da verdade**. O sistema verifica se cada produto dela está presente nos 4 sistemas.

### Coluna obrigatória

| Campo | Descrição |
|---|---|
| **Código do Fabricante** | Identificador único do produto (campo-chave da comparação) |

O sistema aceita os seguintes nomes de cabeçalho (insensível a maiúsculas/minúsculas):

```
Código do Fabricante
Cod Fabricante
Cód Fabricante
Codigo Fabricante
Ref Fabricante
Ref.Fab
Cod.Fab
SKU Fabricante
Referencia Fabricante
Cod_Fab
Ref_Fab
```

### Colunas opcionais

| Campo | Nomes aceitos | Uso |
|---|---|---|
| Nome/Descrição | `Nome`, `Descrição`, `Descricao`, `Produto`, `Title`, `Name`, `Descr` | Comparar se o nome do produto bate entre os sistemas |
| Estoque | `Estoque`, `Qty`, `Quantidade`, `Stock`, `Saldo`, `Qtd` | Comparar se o estoque está igual entre os sistemas |

### Exemplo de planilha mãe

```
| Código do Fabricante | Nome              | Estoque |
|----------------------|-------------------|---------|
| FAB-001              | Parafuso M8x30    | 150     |
| FAB-002              | Porca M8          | 200     |
| FAB-003              | Arruela 8mm       | 80      |
| FAB-004              | Rolamento 6203    | 45      |
```

---

## Exportações dos Sistemas

Cada sistema (Paddock, Bling, Mercado Livre, Vtex) deve exportar um arquivo com **pelo menos a coluna do Código do Fabricante**.

### Como exportar de cada sistema

#### Paddock
- Acesse o módulo de Produtos
- Use a opção de exportação para Excel ou CSV
- Garanta que a coluna de código do fabricante esteja presente

#### Bling
- Acesse Produtos → Exportar
- Selecione o formato Excel ou CSV
- Inclua o campo de referência/código do fabricante

#### Mercado Livre
- Acesse sua conta de vendedor
- Exporte o catálogo via Painel do Vendedor → Publicações → Exportar
- O campo SKU do fabricante deve estar mapeado

#### Vtex
- Acesse o painel admin da Vtex
- Vá em Catálogo → Exportar Produtos
- O campo "Código de referência do fabricante" deve ser incluído

---

## Dicas importantes

- **Consistência dos códigos:** O Código do Fabricante deve ser idêntico na planilha mãe e nos sistemas para que a comparação funcione corretamente. Diferenças de maiúsculas/minúsculas são ignoradas, mas espaços extras e caracteres especiais podem causar falsos negativos.

- **Limpeza dos dados:** Antes de importar, verifique se não há linhas em branco no meio da planilha, cabeçalhos duplicados ou colunas mescladas.

- **Formatos aceitos:** `.xlsx`, `.xls` e `.csv` (separado por vírgula ou ponto-e-vírgula).
