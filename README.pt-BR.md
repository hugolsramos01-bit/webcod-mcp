# WebCod MCP

> Documentação oficial e manifesto do MCP Registry para o servidor remoto **Model Context Protocol (MCP)** da **WebCod**.

[Read in English](./README.md) · [Plataforma WebCod](https://www.webcod.com.br) · [Catálogo de Ferramentas (46)](./docs/tools.md) · [Guia Rápido](./docs/quickstart.md) · [Governança e Segurança](./docs/governance-and-security.md)

---

## Visão Geral

A **WebCod** ([webcod.com.br](https://www.webcod.com.br)) é uma plataforma multi-tenant para restaurantes com site próprio, cardápio digital, pedidos sem comissão via WhatsApp, reservas de mesa, modo TV e gestão multiunidade.

O **WebCod MCP Server** conecta essa operação diretamente a assistentes de IA (ChatGPT, Claude e clientes MCP compatíveis com Streamable HTTP), permitindo gerenciar cardápios, fotos, preços, horários, pedidos e reservas por conversa — **com governança editorial real, OAuth 2.1 e verificação visual**.

| Atributo | Valor |
|---|---|
| **Endpoint Remoto** | `https://www.webcod.com.br/mcp` |
| **Transporte** | Streamable HTTP |
| **Autenticação** | OAuth 2.1 + PKCE + Dynamic Client Registration (DCR) |
| **Ferramentas** | 46 ferramentas cobrindo cardápio, mídia, prévia visual, operação, promoções, pedidos, reservas, métricas e auditoria |
| **Escopos OAuth** | 15 escopos granulares (`read`, `draft_write`, `live_write`) |
| **MCP Apps (Widgets)** | 3 recursos interativos (`webcod-menu-viewer`, `webcod-import-preview`, `webcod-media-viewer`) |
| **Nome no Registry** | `br.com.webcod/webcod` |

---

## Diferenciais de Arquitetura

Em vez de expor um CRUD direto que altera o cardápio público sem controle, o WebCod MCP separa **edição editorial** de **operação em tempo real**:

```mermaid
flowchart LR
    A["Solicitação em Linguagem Natural"] --> B["Validação de Contexto e Revisão\n(expectedSiteId + expectedRevision)"]
    B --> C["Simulação (Dry-Run)\n(Reajuste / Importação / Diff)"]
    C --> D["Alteração no Rascunho\n(Publicado Intacto)"]
    D --> E["Verificação Visual\n(MCP Apps + Captura Mobile Real)"]
    E --> F["Publicação Explícita\n(Versão Salva + Restauração)"]
```

- **Governança Rascunho × Publicado:** criação/edição de itens, reajustes em lote, importações e envio de fotos acontecem apenas no rascunho. Nada vai ao ar sem comparação (`diff`) e publicação explícita.
- **Verificação Visual Real (MCP Apps + Renderer Isolado):** consulte fotos reais dos pratos (`get_item_media`), abra prévias interativas comparado rascunho × publicado (`render_webcod_view`) e capture telas reais mobile/TV (`capture_page_screenshot`) com diagnóstico automático de imagens quebradas, erros de console e overflow horizontal.
- **Separação Editorial × Tempo Real:** pausar um item que acabou (`set_item_availability`), pausar um adicional (`set_option_availability`) ou pausar o recebimento de pedidos (`set_accepting_orders`) entra em vigor imediatamente, sem misturar com edições pendentes no rascunho.
- **Segurança Multi-Tenant:** toda escrita exige `expectedSiteId`, edições de rascunho usam controle otimista de revisão (`expectedRevision`) e ações de maior impacto oferecem simulação prévia e tokens de confirmação.

---

## Conexão Rápida

Conecte seu cliente MCP diretamente ao endpoint remoto:

```text
https://www.webcod.com.br/mcp
```

Endpoints OAuth 2.1 (descobertos automaticamente via metadados RFC 9728 / RFC 8414):
- **Autorização:** `https://www.webcod.com.br/oauth/authorize`
- **Token:** `https://www.webcod.com.br/oauth/token`
- **Registro Dinâmico (DCR):** `https://www.webcod.com.br/oauth/register`

Veja o passo a passo completo para **ChatGPT**, **Claude** e outros clientes em [docs/quickstart.md](./docs/quickstart.md).

---

## Documentação

- [Guia Rápido e Conexão](./docs/quickstart.md)
- [Catálogo Completo (46 Ferramentas e 15 Escopos)](./docs/tools.md)
- [Governança, Segurança e Multi-Tenancy](./docs/governance-and-security.md)
- [Manifesto do MCP Registry (`server.json`)](./server.json)

---

## Links e Suporte

- **Plataforma:** [https://www.webcod.com.br](https://www.webcod.com.br)
- **Suporte:** [https://www.webcod.com.br/suporte](https://www.webcod.com.br/suporte)
- **Política de Privacidade:** [https://www.webcod.com.br/privacidade](https://www.webcod.com.br/privacidade)
- **Termos de Uso:** [https://www.webcod.com.br/termos](https://www.webcod.com.br/termos)

---

## Manutenção

Desenvolvido e mantido pela **WebCod** — arquitetura e engenharia por [Hugo Ramos](https://hugoramos.dev).

> **Aviso:** Este repositório contém a documentação pública e os metadados de registro do servidor MCP remoto. A plataforma SaaS WebCod e o backend hospedado permanecem software proprietário.
