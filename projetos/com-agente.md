# Com_Agente — atendimento digital com IA

Plataforma SaaS multiempresa de atendimento no WhatsApp com IA e transferência para atendente humano. Cada empresa conecta o próprio número, a IA responde sozinha e a equipe assume a conversa quando necessário, em um painel único.

Produção: https://comagente.vercel.app

## Sobre o projeto

Projeto desenvolvido por mim, sozinho e de forma incremental, do atendimento no WhatsApp ao painel de gestão, com o Claude Code como assistente de desenvolvimento. Defini o produto, a arquitetura e as prioridades, e revisei e validei o que foi gerado.

## Visão da arquitetura

O sistema tem quatro blocos que conversam entre si:

1. **WhatsApp e Evolution API.** O cliente escreve no WhatsApp da empresa. A Evolution API conecta esse número ao sistema, recebe as mensagens e envia as respostas, incluindo mídias e áudios.
2. **n8n com agente de IA (Gemini).** Recebe a conversa, consulta o banco para saber se o contato está pausado e se há conhecimento da empresa sobre o assunto, e responde ao cliente usando o histórico como contexto.
3. **Painel ComAgente (Next.js, na Vercel).** É onde atendentes, supervisores e o Master trabalham: conversas, CRM, dashboard, equipe e configurações. Também é por ele que o atendente assume ou devolve uma conversa.
4. **Banco de dados (Supabase PostgreSQL).** Guarda tudo, com um schema separado para cada empresa. O Realtime avisa o painel por WebSocket quando chega uma mensagem nova, sem precisar recarregar a tela.

Em resumo: o cliente fala com a IA pelo WhatsApp, a equipe acompanha e intervém pelo painel, e o banco é o ponto de encontro entre os dois.

## Como funciona o handoff

É o ponto central do produto: a IA e a equipe nunca respondem ao mesmo tempo.

1. O n8n consulta, antes de cada resposta, se aquele contato está pausado.
2. Se o atendente assume a conversa, a IA fica pausada só para aquele contato.
3. Ao devolver, a IA volta a responder e o histórico continua de onde parou.
4. Existe uma pausa geral de emergência, que desliga a IA de uma empresa inteira de uma vez.

O contrato entre o painel e o n8n é uma tabela simples por empresa, e qualquer mudança nele é combinada com o n8n antes, para não quebrar o atendimento.

## CRM com IA

O n8n identifica a intenção do cliente na conversa e o CRM move o contato pelas etapas do funil. Há uma proteção para o contato não voltar para uma etapa anterior por causa de uma mensagem posterior.

## O que foi construído

- Atendimento com IA e handoff: o atendente pausa, assume e devolve a conversa, com pausa geral de emergência.
- Chat em tempo real com conversas, mídias, áudios, respostas rápidas e busca de contatos.
- Dashboard, CRM de clientes, transcrições, pesquisa de satisfação e agendamentos.
- Base de conhecimento com perguntas, respostas e categorias consultadas pela IA, com envio de documentos (PDF, DOCX, TXT e imagem até 25 MB).
- Equipe com atendentes e supervisores, permissões por tela e distribuição de atendimentos.
- Painel Master para empresas, planos, proteções, diagnósticos, monitoramento e registro de erros.
- PWA responsivo e instalável no celular.

## Arquitetura e integrações

- Multiempresa: configuração global separada e um schema PostgreSQL por empresa.
- WhatsApp por empresa via Evolution API, com envio e recebimento de mensagens, mídias e áudios.
- Automação e IA com n8n: um agente com o modelo Gemini responde ao cliente, usando o histórico da conversa como contexto.
- Supabase PostgreSQL e Realtime para atualizar conversas sem recarregar a tela.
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

## Operação e observabilidade

- Painel Master com monitoramento da plataforma, diagnóstico por empresa e registro de erros.
- Cada empresa tem seu schema isolado, criado por uma rotina única, o que facilita auditar e corrigir um cliente sem afetar os outros.
- Mudanças no banco feitas por migrações versionadas no repositório.
- Deploy automático a cada publicação, com conferência da versão no ar.

## Como trabalhei com IA

Desenvolvi o sistema aos poucos, com o auxílio da inteligência artificial (Claude Code).

## O que aprendi e próximos passos

- Medir antes de otimizar: os problemas de lentidão e de tráfego só ficaram claros depois de mapear as consultas e as chamadas de rede.
- Isolar por empresa desde o início simplifica a segurança e a manutenção.
- Contratos entre sistemas (painel e n8n) precisam ser estáveis e documentados.
- Próximos passos: criar testes automatizados dos fluxos críticos e ampliar o monitoramento.

## Stack

Next.js 14 (App Router), React 18 e TypeScript; NextAuth.js v4/JWT com bcryptjs; PostgreSQL no Supabase com `pg` no servidor e `@supabase/supabase-js` com Realtime no cliente; Zod; Tailwind CSS e CSS Modules; Evolution API; n8n com Gemini; Cloudflare R2; Nodemailer/SMTP; PWA com service worker; ESLint e `tsc`; Docker; hospedagem na Vercel e automação em VPS com EasyPanel.

> Código de produção, prompts, fluxos de automação e dados de clientes privados por segurança e LGPD. Capturas somente com dados fictícios.
