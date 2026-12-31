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
- Base de conhecimento inteligente: a empresa importa documentos (PDF, TXT, imagem ou DOCX) e a IA no n8n lê o conteúdo, extrai automaticamente as perguntas e respostas e alimenta a base que o agente consulta para atender — sem precisar cadastrar tudo manualmente, item por item. Os itens ficam organizados por categoria, com busca e ativação/desativação individual.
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

## Arquitetura do atendimento 24 horas

O agente de IA não roda em um computador local: a infraestrutura foi montada em uma **VPS na nuvem**, gerenciada pelo painel **EasyPanel**, para atender 24 horas por dia, inclusive fora do horário comercial.

- **Evolution API na VPS:** mantém a conexão com o WhatsApp de cada empresa ativa continuamente e recebe/envia as mensagens.
- **n8n na VPS:** roda os fluxos do agente de IA em tempo integral, consultando a base de conhecimento e o histórico da conversa e gerando a resposta com o modelo Gemini.
- **Serviços em containers na VPS:** n8n e Evolution API são aplicações Node.js executadas em containers Docker isolados, gerenciados pelo EasyPanel — o que permite iniciar, reiniciar, atualizar e acompanhar cada serviço pelo painel, sem depender de um computador local ligado.
- **Ingestão de documentos:** o mesmo ambiente na VPS processa os arquivos enviados pelas empresas e transforma o conteúdo em conhecimento estruturado para o agente, mantendo cada empresa com sua própria base isolada.
- **Aplicação web na Vercel:** painel da equipe em Next.js, com chat em tempo real, CRM e controle de pausa/handoff.
- **PostgreSQL no Supabase:** dados isolados por empresa, com Realtime para atualizar as telas da equipe.
- **Redis e Cloudflare R2:** apoio para limite de requisições e armazenamento de mídias.

Essa arquitetura separa responsabilidades: a VPS sustenta os serviços que precisam estar sempre ligados (WhatsApp e automação), enquanto a aplicação e o banco ficam em serviços gerenciados. O resultado é atendimento imediato a qualquer hora, com a equipe assumindo a conversa quando necessário.

## Stack

HTML5, CSS3, Tailwind CSS e CSS Modules; Next.js 14, React 18 e TypeScript; NextAuth.js/JWT; PostgreSQL no Supabase com Realtime; Evolution API; n8n com Gemini; Asaas; Redis; Cloudflare R2; Nodemailer/SMTP; Docker; Vercel e VPS com EasyPanel.

## Segurança (alto nível)

Senhas protegidas com bcrypt e troca obrigatória no primeiro acesso, revogação rápida de acesso, validação com Zod, proteção contra injeção SQL, limite de requisições e isolamento entre empresas conferido no servidor.

## Próximos passos

Criar testes automatizados dos fluxos críticos e ampliar o monitoramento da plataforma.

> Código de produção, prompts, fluxos de automação e dados de clientes privados por segurança e LGPD. Capturas somente com dados fictícios.
