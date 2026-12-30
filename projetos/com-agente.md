# Com_Agente — atendimento digital com IA

Plataforma SaaS multiempresa de atendimento no WhatsApp com IA e transferência para atendente humano. Cada empresa conecta o próprio número, a IA responde sozinha e a equipe assume a conversa quando necessário, em um painel único.

Produção: https://comagente.vercel.app

## O que foi construído

- Atendimento com IA e handoff: o atendente pausa, assume e devolve a conversa, com pausa geral de emergência.
- Chat em tempo real com conversas, mídias, áudios, respostas rápidas e busca de contatos.
- Dashboard, CRM de clientes, transcrições, pesquisa de satisfação e agendamentos.
- Base de conhecimento com perguntas, respostas e categorias consultadas pela IA.
- Equipe com atendentes e supervisores, permissões por tela e distribuição de atendimentos.
- Painel Master para empresas, planos, proteções, diagnósticos, monitoramento e registro de erros.
- Landing page, teste grátis de 7 dias e assinatura recorrente com pagamento pelo Asaas.
- PWA responsivo para uso no celular.

## Arquitetura e integrações

- Multiempresa: configuração global separada e um schema PostgreSQL por empresa.
- WhatsApp por empresa via Evolution API, com envio e recebimento de mensagens, mídias e áudios.
- Automação e IA com n8n e modelo Gemini, usando o histórico da conversa como contexto.
- Supabase PostgreSQL e Realtime para atualizar conversas sem recarregar a tela.
- Asaas para checkout, assinatura recorrente e confirmação de pagamento por webhook.
- Redis para limite de requisições em rotas públicas e Cloudflare R2 para mídia das conversas.
- E-mail transacional com Nodemailer/SMTP.

## Segurança

- Senhas com bcrypt, senha temporária gerada de forma segura e troca obrigatória no primeiro acesso.
- Revogação rápida de acesso de usuário desativado ou empresa suspensa, sem esperar o token expirar.
- Validação com Zod, escape de HTML em e-mails e proteção contra injeção SQL.
- Limite de requisições e comparação em tempo constante nos tokens de webhook.
- Isolamento entre empresas conferido no servidor, inclusive nas instâncias do WhatsApp.
- Perfis Master, Supervisor e Atendente, com rotas protegidas e revalidadas no servidor.

## Stack

Next.js 14 (App Router), React 18 e TypeScript; NextAuth.js v4/JWT com bcryptjs; PostgreSQL no Supabase com `pg` no servidor e Supabase Realtime no cliente; Zod; Tailwind CSS e CSS Modules; Evolution API; n8n com Gemini; Asaas; Redis; Cloudflare R2; Nodemailer/SMTP; PWA; Docker; hospedagem na Vercel e automação em VPS com EasyPanel.

> Código de produção, prompts, fluxos de automação e dados de clientes privados por segurança e LGPD. Capturas somente com dados fictícios.
