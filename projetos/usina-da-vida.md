# Usina da Vida — plataforma de gestão de voluntários

Plataforma institucional bilíngue e portal operacional de gestão do voluntariado para a Associação Comunitária Usina da Vida, no Arenoso, Salvador/BA. Projeto de extensão comunitária PWGV/UCSal.

Site publicado: https://usinadavida.org.br

## O que foi construído

- Site institucional em português e inglês, com história, missão, programas e eixos de atuação.
- Galeria de ações com lightbox acessível e mural dinâmico de próximas ações sincronizado com o banco.
- Avaliações reais do Google integradas, com atalho para avaliar a associação.
- Cadastro de voluntários em quatro etapas, com formação, competências, disponibilidade, localização, inclusão/acessibilidade e consentimento LGPD.
- Portal de gestão com indicadores em tempo real, gráficos por área, funil de status, pendências e auditoria.
- Banco de voluntários com busca, filtros, ordenação, paginação e exportação em CSV.
- Mapa interativo com voluntários por bairro/cidade e filtro por raio de distância.
- Ficha completa do voluntário, termo de adesão ao voluntariado e download em PDF.
- Gestão de ações comunitárias com vagas, confirmação de presença e alocação de voluntários.
- Automação de aniversariantes com e-mail, alerta para a coordenação e card Story em alta resolução.

## Acessibilidade, privacidade e segurança

- Acessibilidade WCAG 2.1/2.2 nível AAA, verificada automaticamente com Pa11y CI no GitHub Actions.
- LGPD e proteção de imagem de crianças e adolescentes conforme o ECA.
- Perfis Presidência, Coordenação e Colaborador Autorizado, com matriz de permissões.
- Senhas com scrypt, sessão assinada com HMAC e cookies HttpOnly/Secure.
- Limite de tentativas de login contra força bruta e Cloudflare Turnstile com honeypot no cadastro.
- Trilha de auditoria cronológica das operações críticas.

## Stack e integrações

Next.js 16, React 19 e Node.js; HTML5 semântico, CSS responsivo e internacionalização própria PT-BR/EN-US; Neon PostgreSQL serverless com migrações SQL; Leaflet/OpenStreetMap, ViaCEP, API de Localidades do IBGE e Google Maps/Places; Nodemailer e Resend para e-mails; Vercel Cron; geração de imagens com `next/og`; GitHub Actions e Vercel para CI/CD.

> Dados pessoais de voluntários e código de produção privados por segurança e LGPD. Capturas somente com dados fictícios.
