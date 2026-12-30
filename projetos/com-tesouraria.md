# Com-Tesouraria — estudo de caso

![Tesouraria da Igreja no computador e no celular](imagens/com-tesouraria.png)

**Ver a plataforma:** https://com-tesouraria.vercel.app/conheca

*Telas ilustrativas, com dados fictícios.*

SaaS de tesouraria semanal para igrejas. Atende várias congregações, cada uma com seus dados isolados das outras. Em uso real, em produção.

Cada congregação tem três papéis:
- **Tesoureiro:** lança e fecha a semana.
- **Pastor:** acompanha tudo, sem poder alterar.
- **Admin:** aprova os acessos e administra o sistema.

**Meu papel:** concepção, regras de negócio, design das telas e desenvolvimento de ponta a ponta.
Desenvolvido com apoio de IA (Claude Code), com revisão e decisões de produto minhas.

## Problema
Controlar o caixa semanal com prestação de contas, sem depender de planilhas soltas e sem misturar os dados de cada congregação.

## O que foi construído

### Ciclo semanal do caixa
- Semana de segunda a domingo, com uma única semana aberta por vez. Ao fechar, a seguinte abre levando o caixa final como saldo anterior.
- Uma semana fechada pode ser reaberta para correção. Ao fechá-la de novo, o saldo de todas as semanas seguintes é recalculado em cascata.
- Uma nota com data da semana nova não é aceita enquanto a semana anterior não for fechada.
- **Auditoria de Abertura:** na primeira semana, registra o dinheiro em espécie e as notas que já existiam, para começar com o saldo certo.

### Lançamentos
- Entradas separadas por culto: manhã e noite de cada dia.
- Notas com categoria, situação de pagamento e comprovante (foto ou PDF).
- Ciclo de vida da nota: não paga → paga → entregue, com o histórico de em que semana ela foi paga e em que semana foi entregue.
- Uma nota paga pode ser dividida em duas, para caber na cota da semana.
- **Despesas recorrentes:** água, luz, internet. A nota nasce sozinha uma semana antes do vencimento, e a despesa pode ser pausada ou excluída.
- **Compras parceladas:** as parcelas nascem sozinhas antes de cada vencimento. Dá para antecipar a próxima parcela para a semana aberta e cancelar o parcelamento inteiro.

### Fechamento da semana
- Saldo de cota da semana.
- Notas pagas entregues contra a cota, com bloqueio para a soma não passar dela.
- Retirada em espécie.
- Valor de Repasse calculado sozinho.
- Notas pagas e não entregues passam automaticamente para a semana seguinte.

### Ofertas e fundos
- **Ofertas com destino** (Orfanato, Missões, Construção): no domingo, o destino segue uma regra pelo domingo do mês. Na terça, o destino é escolhido. O fechamento soma as ofertas por destino.
- **Fundos** (bazar, cantina, campanhas): saldo próprio, conta bancária vinculada e comprovantes, com bloqueio para a mesma conta não ser ligada a dois fundos.
- **Extrato bancário:** importação em CSV, com escolha do banco.
- **Pix automático:** o Pix recebido entra no fundo sozinho, a partir do e-mail do banco (Google Apps Script), sem lançamento duplicado.

### Relatórios e auditoria
- **Relatório financeiro da semana** em PDF e Excel, no mesmo molde, com o resumo do fechamento, as ofertas e os fundos.
- **Relatório de fundos** em PDF e Excel, por período ou com o total.
- **Extrato da semana**, com todos os movimentos em ordem e o saldo, e **histórico** de todas as semanas.
- **Balanço da auditoria:** prestação de contas semana a semana (cota, entregue, resultado "confere" ou "diferença"), com gráfico do caixa e impressão em A4.

### Site de vendas e entrada de clientes
- Página de vendas com teste grátis de 30 dias e assinatura mensal.
- Os pedidos de acesso chegam para o Admin aprovar ou rejeitar.
- Na aprovação, a congregação é criada com Tesoureiro e Pastor. Senhas provisórias são exibidas uma única vez, e a troca é obrigatória no primeiro acesso.
- Quando o teste grátis termina, o login fica bloqueado, com o caminho para assinar.

### Administração
- Painel com os números gerais do sistema.
- Gestão de congregações: dados, plano (teste ou ativo) e exclusão.
- Gestão de usuários: ativar, desativar e gerar senha provisória, o que encerra as sessões abertas da pessoa.
- Criação de acesso direto, sem pedido.

### Aplicativo (PWA)
- Instalável no celular e no computador, com ícone próprio. Pensado primeiro para o celular (mobile-first).
- **Notificações push:**
  - O Tesoureiro recebe às 9h as notas que vencem no dia.
  - O Pastor recebe um aviso quando uma nota é paga.
  - O pedido de permissão é adaptado às regras do Android e do iOS.
  - Ao sair da conta, o aparelho deixa de receber avisos.
- **Retorno ao toque** proporcional ao tamanho de cada botão, que continua pressionado enquanto a próxima tela carrega.
- Moldura fixa igual em todas as telas e linha de carregamento na troca de tela.

## Desafios técnicos
- **Consistência do caixa:** corrigir uma semana fechada recalcula o saldo de todas as seguintes, e todo valor é calculado no servidor, nunca pela tela.
- **Idempotência:** um Pix recebido por e-mail nunca entra duas vezes e se liga ao lançamento manual, se ele já existir.
- **Regras de negócio com estados:** a mesma nota pode aparecer em duas semanas, na que foi paga e na que foi entregue contra a cota, sem contar duas vezes no caixa.
- **Arquivos:** comprovantes em armazenamento privado, entregues só por uma rota com login, com o tipo do arquivo conferido pelo conteúdo e não pelo nome.
- **Datas:** regras de vencimento e agendamentos no fuso horário de Brasília.
- **Relatórios sem biblioteca de gráficos:** PDF gerado a partir de HTML próprio e gráfico do caixa desenhado em SVG.

## Stack
- **Aplicação:** TypeScript, Next.js 16 (App Router, Server Actions, rotas de API, middleware), React 19
- **Dados:** Neon PostgreSQL, Drizzle ORM e Drizzle Kit
- **Infraestrutura:** Vercel (funções na região de São Paulo, Cron e Blob)
- **Interface:** Tailwind CSS, Radix UI, React Hook Form, date-fns (pt-BR), Lucide, Sonner
- **Relatórios:** ExcelJS, PDF a partir de HTML próprio, gráficos em SVG
- **Notificações:** Web Push (VAPID) com service worker próprio
- **Integrações:** Google Apps Script e Gmail; preparadas para Asaas (pagamento), Cloudflare Turnstile (anti-robô) e WhatsApp
- **Ferramentas:** Git, GitHub, ESLint, Vercel CLI, Claude Code

## Segurança (alto nível)
- **Senhas:** guardadas com bcrypt; senhas fracas ou comuns são recusadas.
- **Login:** limite de tentativas e bloqueio de conta; a mesma mensagem de erro para e-mail inexistente e senha errada.
- **Sessão:** assinada, deixa de valer quando a senha muda ou a conta é desativada.
- **Dados:** separação por papel e por congregação, conferida em toda ação do servidor.
- **Formulários públicos:** limite de envios e campo-isca contra robôs.
- **Arquivos e registros:** comprovantes privados e histórico interno de auditoria das ações sensíveis.

> Código de produção privado por segurança e LGPD. Capturas e demonstrações usam dados fictícios.
