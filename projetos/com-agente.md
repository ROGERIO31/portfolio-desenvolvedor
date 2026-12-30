# Com_Agente — atendimento digital com IA

Plataforma SaaS multiempresa de atendimento no WhatsApp com IA e transferência para atendente humano. Cada empresa conecta o próprio número, a IA responde sozinha e a equipe assume a conversa quando necessário, em um painel único.

Produção: https://comagente.vercel.app

## Sobre o projeto

Projeto desenvolvido por mim, sozinho e de forma incremental, do atendimento no WhatsApp à cobrança, com o Claude Code como assistente de desenvolvimento. Defini o produto, a arquitetura e as prioridades, e revisei e validei o que foi gerado.

## O que foi construído

- Atendimento com IA e handoff: o atendente pausa, assume e devolve a conversa, com pausa geral de emergência.
- Chat em tempo real com conversas, mídias, áudios, respostas rápidas e busca de contatos.
- Dashboard, CRM de clientes, transcrições, pesquisa de satisfação e agendamentos.
- Base de conhecimento com perguntas, respostas e categorias consultadas pela IA, com envio de documentos (PDF, DOCX, TXT e imagem até 25 MB).
- Equipe com atendentes e supervisores, permissões por tela e distribuição de atendimentos.
- Painel Master para empresas, planos, proteções, diagnósticos, monitoramento e registro de erros.
- Landing page, teste grátis de 7 dias e assinatura recorrente com pagamento pelo Asaas.
- PWA responsivo e instalável no celular.

## Arquitetura e integrações

- Multiempresa: configuração global separada e um schema PostgreSQL por empresa.
- WhatsApp por empresa via Evolution API, com envio e recebimento de mensagens, mídias e áudios.
- Automação e IA com n8n: um agente com o modelo Gemini responde ao cliente, usando o histórico da conversa como contexto.
- Supabase PostgreSQL e Realtime para atualizar conversas sem recarregar a tela.
- Asaas para checkout, assinatura recorrente e confirmação de pagamento por webhook.
- Cloudflare R2 para mídia das conversas.
- E-mail transacional com Nodemailer/SMTP.
- Acesso ao banco em duas camadas: `pg` no servidor e `@supabase/supabase-js` no navegador, só para o Realtime.

## Desafios técnicos resolvidos

- **Atualização em tempo real.** As conversas eram atualizadas por consultas periódicas ao banco. Substituí o polling por Supabase Realtime via WebSocket, o que eliminou as chamadas repetidas e reduziu o tráfego de dados.
- **Migração do Google Sheets para o Supabase.** A configuração e o CRM começaram em planilhas e foram migrados para PostgreSQL, com um schema por empresa e repositórios por domínio.
- **Lentidão no painel.** Mapeei as telas com atualização automática e as consultas repetidas e acrescentei cache de 60 segundos nos dados da empresa, invalidado quando ela é editada.
- **Base de conhecimento segura entre empresas.** O n8n recebe um token de uso único (válido por 10 minutos) em vez do schema do banco.
- **Bugs de interface** encontrados medindo o estilo no navegador, como um card que o flexbox reduzia a 0 px.

## Segurança

- Senhas com bcrypt, senha temporária gerada de forma segura e troca obrigatória no primeiro acesso.
- Revogação rápida de acesso de usuário desativado ou empresa suspensa, sem esperar o token expirar (até 60 s).
- Validação com Zod, escape de HTML em e-mails e proteção contra injeção SQL.
- Limite de requisições e comparação em tempo constante nos tokens de webhook.
- Isolamento entre empresas conferido no servidor, inclusive nas instâncias do WhatsApp.
- Perfis Master, Supervisor e Atendente, com rotas protegidas e revalidadas no servidor.
- Auditoria de segurança feita em lotes, com correções registradas em relatório.

## Como validei

Não há suíte de testes automatizados. A validação é por build, verificação de tipos e testes manuais no ambiente real:

- `tsc --noEmit` e `next build` antes de cada publicação (59 rotas compiladas sem erros de TypeScript).
- Realtime: inserção de um registro de teste e confirmação de que o navegador recebeu a notificação por WebSocket.
- Rede: inspeção da aba Network confirmando que o polling foi eliminado.
- Login e perfis testados em produção, com conferência de acesso por perfil.
- Interface: medição de tamanhos e estilos no navegador (`getBoundingClientRect` e `getComputedStyle`) e teste em tela de celular.
- Conferência do deploy no ar após cada publicação.

## Stack

Next.js 14 (App Router), React 18 e TypeScript; NextAuth.js v4/JWT com bcryptjs; PostgreSQL no Supabase com `pg` no servidor e `@supabase/supabase-js` com Realtime no cliente; Zod; Tailwind CSS e CSS Modules; Evolution API; n8n com Gemini; Asaas; Cloudflare R2; Nodemailer/SMTP; PWA com service worker; ESLint e `tsc`; Docker; hospedagem na Vercel e automação em VPS com EasyPanel.

> Código de produção, prompts, fluxos de automação e dados de clientes privados por segurança e LGPD. Capturas somente com dados fictícios.
