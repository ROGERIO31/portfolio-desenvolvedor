# Usina da Vida — Plataforma de Gestão de Voluntários

**Plataforma institucional bilíngue e portal de gestão do voluntariado para associação comunitária em Salvador/BA.**

![Site institucional da Usina da Vida](imagens/usina-da-vida.png)

**Ver o site:** https://usinadavida.org.br

*Telas ilustrativas, sem dados pessoais de voluntários.*

## Em resumo

| Item | Descrição |
| --- | --- |
| O que é | Site institucional bilíngue e portal operacional de gestão do voluntariado |
| Situação | Em produção, projeto de extensão comunitária PWGV/UCSal |
| Quem usa | Presidência, coordenação e colaboradores autorizados da associação |
| Meu papel | Desenvolvimento da plataforma, implantação e treinamento presencial da equipe |
| Resultado | Nota máxima (100,00) na avaliação do Projeto de Extensão na UCSal |

## O problema

A associação controlava voluntários, ações e presença com planilhas, fichas físicas e mensagens dispersas, sem uma visão única de quem são os voluntários, onde estão e em quais ações participam.

## O que foi construído

- Site institucional em português e inglês, com história, missão, programas, galeria de ações, mural de próximas ações e avaliações do Google integradas.
- Cadastro de voluntários em quatro etapas, com formação, competências, disponibilidade, localização, inclusão/acessibilidade e consentimento LGPD.
- Portal de gestão com indicadores, gráficos por área, funil de status, pendências e auditoria.
- Banco de voluntários com busca, filtros, ordenação, paginação e exportação em CSV.
- Mapa interativo com voluntários por bairro/cidade e filtro por raio de distância.
- Ficha completa do voluntário e termo de adesão ao voluntariado em PDF.
- Gestão de ações comunitárias com vagas, confirmação de presença e alocação de voluntários.
- Automação de aniversariantes com e-mail, alerta para a coordenação e card Story em alta resolução.

## Desafios técnicos

- **Acessibilidade real:** WCAG 2.1/2.2 nível AAA, verificada automaticamente com Pa11y CI.
- **Privacidade:** LGPD e proteção de imagem de crianças e adolescentes conforme o ECA, com perfis e matriz de permissões.
- **Território:** localização de voluntários por bairro/cidade com mapa interativo e filtro por distância.
- **Operação simples:** substituir planilhas e fichas físicas por um portal que a equipe da ONG usa no dia a dia.

## Stack

HTML5 semântico e CSS3 (acessibilidade WCAG AAA), Next.js 16, React 19 e Node.js; Neon PostgreSQL; Leaflet/OpenStreetMap; ViaCEP e IBGE; Google Maps/Places; Nodemailer e Resend; Vercel e GitHub Actions.

## Segurança (alto nível)

Senhas protegidas com scrypt, sessão assinada, cookies seguros, limite de tentativas de login, proteção contra robôs no cadastro, consultas parametrizadas e trilha de auditoria das operações críticas.

> Dados pessoais de voluntários e código de produção privados por segurança e LGPD. Capturas somente com dados fictícios.
