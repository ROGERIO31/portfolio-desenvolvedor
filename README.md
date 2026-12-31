# Desenvolvedor Web Full Stack Júnior

**Next.js, React e TypeScript | PostgreSQL, n8n e IA conversacional**

Formado em Análise e Desenvolvimento de Sistemas, com experiência prática no desenvolvimento de sistemas web para gestão de voluntários, controle financeiro e atendimento digital com inteligência artificial.

> Os sistemas em produção permanecem em repositórios privados por segurança e LGPD. Este portfólio apresenta estudos de caso, arquitetura, tecnologias e demonstrações com dados fictícios.

## Stack principal

HTML5, CSS3, Next.js, React, TypeScript, Node.js, PWA, Tailwind CSS, CSS Modules, Radix UI, PostgreSQL, Supabase, Supabase Realtime, Neon, Drizzle ORM, NextAuth.js/JWT, Zod, APIs REST, Evolution API, n8n, Asaas, Nodemailer/SMTP, Vercel, VPS e EasyPanel.

## Projetos

### Usina da Vida — gestão de voluntários

Plataforma institucional bilíngue e portal operacional de gestão do voluntariado para associação comunitária em Salvador/BA, publicada em https://usinadavida.org.br.

- Cadastro de voluntários em quatro etapas, com inclusão/acessibilidade e consentimento LGPD
- Portal com indicadores, gráficos, banco de voluntários, mapa interativo, ações comunitárias e auditoria
- Mural dinâmico de ações e avaliações reais do Google integradas
- Automação de aniversariantes com e-mail e card Story em alta resolução
- Acessibilidade WCAG 2.1/2.2 AAA verificada com Pa11y CI; LGPD e proteção de imagem conforme o ECA
- Perfis e matriz de permissões, senhas com scrypt, sessão HMAC e Cloudflare Turnstile
- Next.js 16, React 19, Neon PostgreSQL, Leaflet/OpenStreetMap, ViaCEP, IBGE e Google Places

### Com_Agente — atendimento digital com IA

Plataforma SaaS multiempresa de atendimento no WhatsApp com IA e transferência para atendente humano, publicada em https://comagente.vercel.app.

- Chat em tempo real com mídias, áudios, respostas rápidas, CRM, transcrições, satisfação e agendamentos
- Base de conhecimento inteligente com importação de documentos (PDF, TXT, imagem ou DOCX) e extração automática de perguntas e respostas pela IA no n8n; arquitetura de atendimento 24 horas em VPS na nuvem com EasyPanel, containers Docker, Evolution API e n8n rodando continuamente, além de pausa geral de emergência
- Perfis Master, Supervisor e Atendente, com permissões por tela e distribuição de atendimentos
- Teste grátis de 7 dias e assinatura recorrente pelo Asaas
- Next.js 14, React 18 e TypeScript; NextAuth.js v4/JWT com bcryptjs
- PostgreSQL no Supabase, com um schema por empresa, Realtime no cliente e `pg` no servidor
- Evolution API, n8n com Gemini, Redis, Cloudflare R2 e Nodemailer/SMTP
- Revogação rápida de acesso, limite de requisições, validação com Zod e isolamento entre empresas no servidor
- PWA, Docker, hospedagem na Vercel e automação em VPS com EasyPanel

### Com-Tesouraria — sistema financeiro

Sistema semanal de tesouraria para congregações, publicado em https://com-tesouraria.vercel.app, com papéis de Tesoureiro, Pastor e Admin.

- Fechamento semanal do caixa, saldo anterior e reabertura com recálculo das semanas seguintes
- Notas com categoria e comprovante, despesas recorrentes e compras parceladas
- Ofertas com destino e fundos com saldo próprio, importação de extrato em CSV e lançamento automático de Pix por e-mail
- Relatórios financeiros e de fundos em PDF e Excel, com auditoria e prestação de contas
- PWA instalável, com notificações web-push para vencimentos e pagamentos
- Segurança com limite de tentativas de login, bloqueio de conta, sessão assinada e separação de dados por papel e congregação
- Next.js 16, React 19 e Server Actions; Neon PostgreSQL com Drizzle ORM
- Vercel e Vercel Blob; interface com Tailwind CSS e Radix UI; relatórios com ExcelJS

## Preferências

Trabalho remoto no Brasil. CLT ou PJ. Inglês básico.
