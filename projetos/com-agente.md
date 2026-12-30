# Com_Agente — Atendimento Digital com IA

**Plataforma SaaS multiempresa de atendimento no WhatsApp com IA e transferência para atendente humano.**

![Plataforma Com_Agente — atendimento no WhatsApp com IA](imagens/com-agente.png)

**Ver a plataforma:** https://comagente.vercel.app

*Telas ilustrativas, com dados fictícios.*

## Em resumo

| Item | Descrição |
| --- | --- |
| O que é | SaaS de atendimento no WhatsApp: a IA responde e a equipe assume quando necessário |
| Situação | Em produção, com teste grátis de 7 dias e assinatura recorrente |
| Quem usa | Empresas clientes, com perfis Master, Supervisor e Atendente |
| Meu papel | Concepção do produto, arquitetura e desenvolvimento de ponta a ponta, com apoio de ferramentas de IA |

## O problema

Empresas que atendem pelo WhatsApp perdem conversas, demoram a responder e não têm histórico, funil nem controle de quem está atendendo cada cliente.

## O que foi construído

- Atendimento com IA e handoff: o atendente pausa, assume e devolve a conversa, com pausa geral de emergência por empresa.
- Chat em tempo real com conversas, mídias, áudios, respostas rápidas e busca de contatos.
- Dashboard, CRM de clientes, transcrições, pesquisa de satisfação e agendamentos.
- Base de conhecimento com perguntas, respostas e categorias consultadas pela IA.
- Equipe com supervisores e atendentes, permissões por tela e distribuição de atendimentos.
- Painel Master para empresas, planos, diagnósticos, monitoramento e registro de erros.
- Landing page, teste grátis de 7 dias e assinatura recorrente pelo Asaas.
- PWA responsivo e instalável no celular.

## Desafios técnicos

- **Handoff sem conflito:** a IA e a equipe nunca respondem ao mesmo tempo; a pausa é por contato e o histórico continua ao devolver.
- **Tempo real:** substituição de consultas periódicas por Supabase Realtime via WebSocket, eliminando chamadas repetidas.
- **Multiempresa:** dados de cada empresa isolados, com um schema PostgreSQL por empresa.
- **CRM com IA:** a intenção identificada na conversa move o contato no funil, sem voltar etapas por mensagens posteriores.
- **Migração de dados:** configuração e CRM migrados de planilhas para PostgreSQL.

## Stack

Next.js 14, React 18 e TypeScript; NextAuth.js/JWT; PostgreSQL no Supabase com Realtime; Evolution API; n8n com Gemini; Asaas; Redis; Cloudflare R2; Nodemailer/SMTP; Docker; Vercel e VPS com EasyPanel.

## Segurança (alto nível)

Senhas protegidas com bcrypt e troca obrigatória no primeiro acesso, revogação rápida de acesso, validação com Zod, proteção contra injeção SQL, limite de requisições e isolamento entre empresas conferido no servidor.

## Próximos passos

Criar testes automatizados dos fluxos críticos e ampliar o monitoramento da plataforma.

> Código de produção, prompts, fluxos de automação e dados de clientes privados por segurança e LGPD. Capturas somente com dados fictícios.
