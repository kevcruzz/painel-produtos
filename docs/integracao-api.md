# Integração com APIs

O painel suporta dois modos de uso:

1. **Upload manual** — importação de arquivos exportados de cada sistema
2. **API direta** — conexão automática via API de cada sistema (requer desenvolvimento adicional)

---

## Status atual das integrações

| Sistema | Upload manual | API direta |
|---|---|---|
| Paddock | ✅ Disponível | 🔧 Em desenvolvimento |
| Bling | ✅ Disponível | 🔧 Em desenvolvimento |
| Mercado Livre | ✅ Disponível | 🔧 Em desenvolvimento |
| Vtex | ✅ Disponível | 🔧 Em desenvolvimento |

---

## Como implementar a integração via API

As funções de teste de API estão no arquivo `index.html`, na função `testarApi(sis)`. Para implementar a integração real, substitua o `setTimeout` simulado pelo `fetch` real de cada sistema.

### Padrão de implementação

```javascript
async function buscarProdutosDeSistema(sistema) {
  // Recupera credenciais salvas
  const creds = JSON.parse(localStorage.getItem('painel_creds') || '{}');
  
  // Faz a requisição para a API
  const response = await fetch(URL_DA_API, {
    headers: {
      'Authorization': `Bearer ${creds[sistema].key}`,
      'Content-Type': 'application/json'
    }
  });
  
  const data = await response.json();
  
  // Normaliza para o formato esperado pelo painel
  return data.produtos.map(p => ({
    fab: p.codigoFabricante,
    nome: p.nome,
    estoque: p.estoque
  }));
}
```

---

## Documentação de cada API

### Bling
- **Documentação:** https://developer.bling.com.br
- **Autenticação:** OAuth 2.0 (Client Credentials)
- **Endpoint de produtos:** `GET /Api/v3/produtos`
- **Campo do código do fabricante:** `codigoPai` ou `referencia`

### Mercado Livre
- **Documentação:** https://developers.mercadolivre.com.br
- **Autenticação:** OAuth 2.0
- **Endpoint de itens:** `GET /users/{user_id}/items/search`
- **Campo do código do fabricante:** `seller_sku`

### Vtex
- **Documentação:** https://developers.vtex.com
- **Autenticação:** AppKey + AppToken no header
- **Endpoint de produtos:** `GET /api/catalog_system/pvt/products/GetProductAndSkuIds`
- **Campo do código do fabricante:** `RefId` (Código de Referência)

### Paddock
- Consulte a documentação interna da empresa para os endpoints disponíveis.

---

## Segurança das credenciais

> ⚠️ **Importante:** As credenciais são salvas no `localStorage` do navegador, que é local à máquina e ao perfil do usuário. Elas **nunca são enviadas** para nenhum servidor externo pelo painel.

Para ambientes corporativos com maior segurança:

- Considere usar variáveis de ambiente se hospedar o painel em um servidor interno
- Não compartilhe o arquivo `localStorage` entre máquinas
- Utilize tokens de acesso com o mínimo de permissões necessário (somente leitura de produtos)
- Revogue e renove os tokens periodicamente
