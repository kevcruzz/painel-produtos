# Painel de Controle de Produtos

Sistema de verificação de consistência entre a **planilha mãe** e os 4 sistemas de gestão da empresa: **Paddock**, **Bling**, **Mercado Livre** e **Vtex**.

---

## 📋 Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| ✅ Presença / ❌ Ausência | Verifica se cada produto da planilha mãe está presente em cada sistema |
| 🔵 Duplicatas | Detecta produtos com o mesmo Código do Fabricante duplicados dentro de um sistema |
| 🟡 Diferenças de nome | Compara a descrição/nome entre a planilha mãe e os sistemas |
| 🟠 Diferenças de estoque | Compara a quantidade em estoque entre a planilha mãe e os sistemas |
| 📊 Dashboard de cobertura | Percentual de cobertura por sistema com detalhamento de ausências |
| ⬇️ Exportação | Exporta os resultados em CSV e Excel (.xlsx) |
| ⚙️ Configuração de API | Interface para configurar credenciais de cada sistema |

---

## 🚀 Como usar

### Opção 1 — Abrir direto no navegador (sem instalação)

1. Faça o download ou clone este repositório
2. Abra o arquivo `index.html` no seu navegador (Chrome, Edge ou Firefox)
3. **Pronto!** O sistema roda 100% local, sem servidor, sem internet

```bash
git clone https://github.com/SEU_USUARIO/painel-produtos.git
cd painel-produtos
# Abra o index.html no navegador
```

### Opção 2 — Servidor local simples (opcional)

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .

# Acesse: http://localhost:8080
```

---

## 🗂️ Estrutura do Projeto

```
painel-produtos/
│
├── index.html          ← Aplicação completa (arquivo único)
├── README.md           ← Esta documentação
├── CHANGELOG.md        ← Histórico de versões
│
└── docs/
    ├── formato-planilha.md     ← Formato esperado das planilhas
    └── integracao-api.md       ← Guia de integração com APIs
```

---

## 📄 Formato das Planilhas

### Planilha Mãe (obrigatório)

O sistema detecta automaticamente as colunas. A única coluna **obrigatória** é a do Código do Fabricante.

| Coluna | Obrigatório | Nomes aceitos no cabeçalho |
|---|---|---|
| Código do Fabricante | ✅ Sim | `Código do Fabricante`, `Cod Fabricante`, `Ref Fabricante`, `Ref.Fab`, `Cod.Fab`, `SKU Fabricante` |
| Nome / Descrição | ⚪ Opcional | `Nome`, `Descrição`, `Descricao`, `Produto`, `Name` |
| Estoque | ⚪ Opcional | `Estoque`, `Qty`, `Quantidade`, `Stock`, `Saldo`, `Qtd` |

**Exemplo de planilha mãe:**

| Código do Fabricante | Nome | Estoque |
|---|---|---|
| FAB-001 | Parafuso M8x30 | 150 |
| FAB-002 | Porca M8 | 200 |
| FAB-003 | Arruela 8mm | 80 |

### Exportações dos Sistemas

Os arquivos exportados de cada sistema devem seguir o mesmo padrão de colunas. O sistema aceita:

- Arquivos `.xlsx` (Excel)
- Arquivos `.xls` (Excel legado)
- Arquivos `.csv` (separado por vírgula)

---

## 🔄 Fluxo de uso

```
1. Abrir index.html no navegador
       │
2. Importar a planilha mãe (xlsx/csv)
       │
3. Importar as exportações dos sistemas
   ├── Paddock (.xlsx / .csv)
   ├── Bling (.xlsx / .csv)
   ├── Mercado Livre (.xlsx / .csv)
   └── Vtex (.xlsx / .csv)
       │
4. Clicar em "Analisar dados"
       │
5. Ver resultados no painel
   ├── Cards de resumo (total, ok, ausentes, duplicados, diferenças)
   ├── Tabela filtrada por status / sistema
   ├── Gráfico de cobertura por sistema
   └── Exportar CSV ou Excel
```

---

## 🔌 Integração com APIs

O painel possui uma aba de configuração para inserir credenciais e conectar diretamente com as APIs de cada sistema, eliminando a necessidade de exportações manuais.

Consulte a documentação completa em [`docs/integracao-api.md`](docs/integracao-api.md).

### Credenciais necessárias por sistema

| Sistema | Credenciais |
|---|---|
| **Paddock** | URL base da API + Chave de API |
| **Bling** | Client ID + Client Secret (OAuth2) |
| **Mercado Livre** | App ID + Access Token |
| **Vtex** | Account Name + App Key + App Token |

> ⚠️ As credenciais são salvas **apenas no navegador** (localStorage da máquina local). Nunca são enviadas para nenhum servidor externo.

---

## 🖥️ Compatibilidade

| Navegador | Suporte |
|---|---|
| Google Chrome 90+ | ✅ |
| Microsoft Edge 90+ | ✅ |
| Mozilla Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Internet Explorer | ❌ |

**Sistema operacional:** Windows, macOS, Linux — qualquer sistema que rode um navegador moderno.

**Requisitos:** Nenhum. Não precisa de Node.js, Python, banco de dados ou internet (exceto para carregar a biblioteca XLSX na primeira vez — depois fica em cache).

---

## 📦 Dependências

O sistema usa apenas uma dependência externa, carregada via CDN:

| Biblioteca | Versão | Uso |
|---|---|---|
| [SheetJS (xlsx)](https://sheetjs.com/) | 0.18.5 | Leitura e escrita de arquivos Excel/CSV |

Para uso **totalmente offline**, baixe o arquivo `xlsx.full.min.js` e substitua o link CDN no `index.html`:

```html
<!-- Substituir esta linha: -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>

<!-- Por esta (após baixar o arquivo para a pasta assets/): -->
<script src="assets/xlsx.full.min.js"></script>
```

Baixe em: https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js

---

## 🛠️ Desenvolvimento e personalização

O sistema é um **único arquivo HTML** autocontido. Para modificar:

- **Estilo visual:** editar as variáveis CSS no bloco `:root { ... }` no topo do `<style>`
- **Lógica de comparação:** função `rodarAnalise()` no bloco `<script>`
- **Detecção de colunas:** arrays `FAB_CANDIDATES` nas funções `processMaeFile()` e `loadSistema()`
- **Novos sistemas:** adicionar entradas em `state.sistemas`, `state.loaded` e nas seções de HTML correspondentes

---

## 📝 CHANGELOG

Veja o arquivo [`CHANGELOG.md`](CHANGELOG.md) para o histórico de versões.

---

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature: `git checkout -b feature/nova-funcionalidade`
3. Commit suas mudanças: `git commit -m 'feat: adiciona nova funcionalidade'`
4. Push para a branch: `git push origin feature/nova-funcionalidade`
5. Abra um Pull Request

---

## 📄 Licença

Este projeto é de uso interno. Todos os direitos reservados.
