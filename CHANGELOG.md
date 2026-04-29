# Changelog

Todas as mudanças notáveis neste projeto serão documentadas aqui.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

---

## [1.0.0] - 2025-04-29

### Adicionado
- Importação de planilha mãe via upload (.xlsx, .xls, .csv)
- Importação de exportações dos 4 sistemas: Paddock, Bling, Mercado Livre e Vtex
- Detecção automática da coluna "Código do Fabricante" com múltiplos sinônimos
- Comparação de presença/ausência por produto em cada sistema
- Detecção de produtos duplicados dentro de cada sistema
- Detecção de diferenças de nome/descrição entre a planilha mãe e os sistemas
- Detecção de diferenças de estoque entre a planilha mãe e os sistemas
- Dashboard de cards de resumo (total, ok, ausentes, duplicados, diferenças)
- Tabela de resultados com filtros por status, sistema e busca por texto
- Aba de cobertura por sistema com percentual e detalhamento de ausências
- Exportação dos resultados em CSV (com BOM UTF-8)
- Exportação dos resultados em Excel (.xlsx)
- Aba de configuração de credenciais para APIs dos 4 sistemas
- Persistência de credenciais no localStorage do navegador
- Suporte a drag & drop para importação da planilha mãe
- Modo escuro automático (respeita preferência do sistema)
- Dados de demonstração para teste sem arquivos reais
- Funciona 100% offline (sem servidor, sem backend)
