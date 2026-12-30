# Usina da Vida — Plataforma de Gestão de Voluntários

Plataforma institucional bilíngue (**Português / English**) e portal operacional de gestão do voluntariado para a **Associação Comunitária Usina da Vida**, no Arenoso, Salvador/BA. Projeto de extensão comunitária **PWGV — Universidade Católica do Salvador (UCSal)**.

🌐 **Site publicado:** https://usinadavida.org.br

## Resultados e impacto

- **Nota máxima (100,00 / 100,00)** na avaliação do Projeto de Extensão na **UCSal**.
- **Sistema em produção real**, substituindo planilhas, fichas físicas e controles dispersos no WhatsApp.
- **Implantação e treinamento presencial** realizados com a diretoria e coordenação da ONG em Salvador/BA.

## O que foi construído

- Site institucional em português e inglês (seletor com bandeiras em SVG, persistência no navegador e suporte a `?lang=en`), com história, missão, programas e eixos de atuação.
- Galeria de ações com lightbox acessível (`<dialog>`) e mural dinâmico de próximas ações sincronizado com o banco, link da Sede no Google Maps e transição automática de ações passadas para *Concluída*.
- Avaliações reais do Google integradas, com atalho para avaliar a associação.
- Cadastro de voluntários em quatro etapas, com formação, competências, disponibilidade, localização (ViaCEP + IBGE), inclusão/acessibilidade (PcD), consentimento LGPD, **salvamento automático de rascunho no navegador (`localStorage`)** e **aviso automático por e-mail para triagem na ONG**.
- Portal de gestão com indicadores em tempo real, gráficos por área, funil de status, pendências e auditoria.
- Banco de voluntários com busca, filtros territoriais sincronizados, ordenação, paginação e exportação em CSV.
- Mapa interativo (Leaflet) com voluntários por bairro/cidade, filtro por raio de distância e geocodificação sob demanda com cache local.
- Ficha completa do voluntário, **Termo de Adesão ao Voluntariado (Lei nº 9.608/1998)** para impressão em folha A4 institucional e download em PDF.
- Gestão de ações comunitárias com múltiplos dias, seletor de horário (relógio 24h), endereços reutilizáveis via CEP, controle de vagas, **confirmação de presença por e-mail** e alocação de voluntários.
- Automação de aniversariantes com disparo automático de e-mail no dia, alerta de véspera para a coordenação com o `@` do Instagram e **Card Story (`1080×1920`)** anexado pronto para compartilhar.

## Acessibilidade, privacidade e segurança

- Acessibilidade **WCAG 2.1 / 2.2 nível AAA**, verificada automaticamente com Pa11y CI no GitHub Actions.
- LGPD e proteção de imagem de crianças e adolescentes conforme o ECA.
- Perfis **Presidência**, **Coordenação** e **Colaborador Autorizado**, com detecção automática de perfil no login e matriz de permissões.
- Senhas com `scrypt`, comparação em tempo constante (`timingSafeEqual`), sessão assinada com HMAC SHA-256 e cookies `HttpOnly; SameSite=Lax; Secure`.
- Consultas parametrizadas contra SQL Injection e travas de idempotência no banco para evitar disparos duplicados de e-mail.
- Limite de tentativas de login contra força bruta e Cloudflare Turnstile com honeypot no cadastro.
- Trilha de auditoria cronológica das operações críticas.

## Stack e integrações

Next.js 16, React 19 e Node.js; HTML5 semântico, CSS responsivo e internacionalização própria PT-BR/EN-US; Neon PostgreSQL serverless com migrações SQL; Leaflet, OpenStreetMap e Nominatim (geocodificação com cache local), ViaCEP, API de Localidades do IBGE e Google Maps/Places; Nodemailer (Gmail SMTP) e Resend para e-mails; Vercel Cron Jobs; geração vetorial de imagens com `next/og` (Satori) usando fontes `Lora` e `Lexend`; Pa11y CI, GitHub Actions e Vercel para qualidade e CI/CD.

## Capturas (dados fictícios)

| Site Institucional | Portal de Gestão |
|---|---|
| ![Site Institucional](../capturas/usina-da-vida/01-site-institucional.png) | ![Portal de Gestão](../capturas/usina-da-vida/02-portal-gestao-login.png) |

> Dados pessoais de voluntários e código de produção privados por segurança e LGPD. Capturas somente com dados fictícios.
