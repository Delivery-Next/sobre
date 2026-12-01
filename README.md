# Entrega Já

**Entrega Já** é uma plataforma completa de delivery que conecta clientes a lojas parceiras, com experiência para os três públicos: clientes, lojistas e administradores.

## Visão geral

O projeto consiste em três componentes principais:

- **Backend principal (FastAPI)**: API completa que gerencia catálogo de lojas, pedidos, pagamentos, entregas, cupons, fidelidade, notificações e LGPD. Construído com Python, FastAPI, SQLAlchemy e PostgreSQL.

- **Frontend cliente**: Interface web responsiva para clientes navegarem por lojas, montarem carrinhos, finalizarem checkout e acompanharem pedidos em tempo real. Desenvolvido com React 19, TypeScript, Vite e Tailwind CSS v4.

- **Painel administrativo**: Painel seguro para administradores gerenciarem o sistema, com autenticação de 2FA TOTP, gestão de solicitações de lojas e visualização de dados operacionais. Frontend React + Backend FastAPI separado, usando banco de dados compartilhado.

## Stack tecnológica

| Camada | Tecnologia |
|---|---|
| **Backend** | Python 3.12+, FastAPI, SQLAlchemy 2, PostgreSQL 16, Alembic |
| **Frontend cliente** | React 19 + TypeScript, Vite, Tailwind CSS v4, React Router, TanStack Query, Axios |
| **Admin panel** | Python FastAPI, SQLAlchemy, bcrypt, pyotp (2FA TOTP) + React 19 + TypeScript + Vite + Tailwind CSS v4 |
| **Integrações opcionais** | Mercado Pago, Asaas, S3/R2, Twilio/Meta/Z-API, SMTP, Redis, OpenTelemetry |

## O que o projeto cobre

### Backend principal
- Autenticação e autorização (JWT, refresh tokens, papéis: cliente, loja, admin)
- Catálogo de lojas, cardápio público, categorias e produtos
- Endereços, zonas de entrega e cotação de frete/ETA
- Ciclo completo de pedidos: criação, histórico de status, cancelamento, expiração
- Pagamentos: Pix, cartão (via Mercado Pago / Asaad), webhooks idempotentes
- Cupons, avaliações pós-entrega e fidelidade/pontos
- Notificações: e-mail (SMTP/console), WhatsApp (Twilio/Meta/Z-API), push Web VAPID, SSE, WebSocket
- LGPD: exportação e anonimização de dados do usuário
- Segurança: headers, CORS, rate limit, validação Pydantic
- Observabilidade: health checks, métricas Prometheus, OpenTelemetry opcional

### Frontend cliente
- Navegação por lojas com busca e filtros
- Cardápio interativo com grupos e opções de produtos
- Carrinho persistente no navegador
- Checkout com cotação de entrega e aplicação de cupons
- Criação e acompanhamento de pedidos
- Autenticação por e-mail/senha e login com Google (opcional)
- Painel básico para lojistas visualizarem e gerenciarem pedidos

### Painel administrativo
- Autenticação com 2FA TOTP obrigatório
- Cadastro e aprovação de novas lojas
- Dashboards operacionais (planejado)
- Gestão de usuários, lojas, pedidos, catálogo, entregadores (planejado)
- Relatórios e exportações (planejado)
- Auditoria de ações administrativas (planejado)

## O que falta para o projeto estar totalmente funcional

Embora o projeto já tenha uma base significativa implementada, ainda há áreas em desenvolvimento ou que exigem configuração externa para produção:

### Integrações e credenciais (necessárias para produção)
- **Credenciais de pagamento**: Chaves sandbox/real do Mercado Pigo e/or Asaas, configuração de webhooks e homologação de eventos
- **Provedores de entrega**: Integração com Twilio, Meta (WhatsApp) ou Z-API para mensagens de entrega
- **E-mail SMTP**: Configuração de provedor real para transações (reset de senha, receipts, etc.)
- **Storage de arquivos**: Bucket S3/R2 para uploads de logos, banners e produtos
- **Chaves VAPID**: Para push notifications web funcional

### Infraestrutura de produção
- **PostgreSQL gerenciado** com backups e monitoramento
- **Redis** para rate limit distribuído, replay SSE multi-instância e pubsub WebSocket
- **Workers/fila** (Celery/RQ/Arq) para reconciliação de pagamentos, retries de webhook e jobs agendados
- **WAF/gateway** com TLS, rate limit de borda e proteção DDoS
- **Observabilidade gerenciada**: coletor OTel, traces/métricas/logs centralizados, dashboards e alertas

### Hardening e compliance antes de produção
- **LGPD formal**: validação jurídica, base legal, DPA, política de retenção por tipo de dado
- **Segurança**: rotação de segredos, secret manager, revisão de IDOR/permissões
- **Pagamentos/split real**: onboarding de sellers/wallets, regras contratuais de repasse
- **CI/CD**: pipeline com testes, lint, typecheck e deploy controlado

### Limitações conhecidas (base atual)
- Algumas integrações têm fallback em modo "fake/console" para desenvolvimento local
- SSE/replay e pubsub WebSocket têm fallback em memória; para multi-instância requer Redis
- Rate limit atual é em memória (baseline); produção exigirá gateway/WAF/Redis
- Frontend e admin não cobrem ainda todas as funcionalidades do domínio delivery

### Funcionalidades planejadas/futuras
- Favoritos e produtos salvos
- Avaliações completas (criar, listar, resposta da loja)
- Fidelidade/pontos com histórico
- Pedidos repetidos
- Chat do pedido (REST/WebSocket)
- Rastreamento em tempo real via SSE
- Notificações push completas (inscrição VAPID + permissões)
- Uploads no painel da loja (logo/banner/produto)
- CRUD completo de categorias e produtos no frontend lojista
- Gestão de horários e zonas de entrega
- Dashboard/relatórios visuais (vendas, produtos, períodos)
- Testes automatizados (unitários, componentes, E2E)
- Acessibilidade WCAG AA em todos os componentes
- Internacionalização i18n
- Performance e code-splitting
- PWA completo (instalação, offline básico, cache de assets)
- CI/CD para ambos frontend e admin