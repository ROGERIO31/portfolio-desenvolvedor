# Com-Tesouraria — estudo de caso

![Tesouraria da Igreja no computador e no celular](imagens/com-tesouraria.png)

**Ver a plataforma:** https://com-tesouraria.vercel.app/conheca

*Telas ilustrativas, com dados fictícios.*

SaaS de tesouraria semanal para igrejas, em uso real e em produção. Atende várias congregações, cada uma com seus dados isolados das outras, com papéis de Tesoureiro, Pastor e Admin.

**Meu papel:** concepção, regras de negócio, design das telas e desenvolvimento de ponta a ponta, com apoio de ferramentas de IA e revisão das decisões de produto.

## Problema

Controlar o caixa semanal com prestação de contas, sem depender de planilhas soltas e sem misturar os dados de cada congregação.

## O que foi construído

- Ciclo semanal do caixa, com saldo anterior, fechamento, reabertura para correção e recálculo das semanas seguintes.
- Lançamentos de entradas e notas com categoria, situação de pagamento e comprovante.
- Despesas recorrentes e compras parceladas geradas automaticamente antes do vencimento.
- Ofertas com destino e fundos com saldo próprio.
- Importação de extrato bancário em CSV e lançamento automático de Pix recebido, com proteção contra duplicidade.
- Relatórios financeiros e de fundos em PDF e Excel, extrato da semana, histórico e balanço de auditoria para prestação de contas.
- Página de vendas com teste grátis de 30 dias, pedidos de acesso aprovados pelo Admin e assinatura mensal.
- Painel administrativo para congregações, usuários e planos.
- PWA instalável, pensado primeiro para o celular, com notificações push para vencimentos e pagamentos.

## Desafios técnicos

- **Consistência do caixa:** corrigir uma semana fechada recalcula o saldo das seguintes, com os valores calculados no servidor.
- **Idempotência:** um Pix recebido automaticamente nunca entra duas vezes.
- **Regras de negócio com estados:** uma nota pode aparecer na semana em que foi paga e na semana em que foi entregue, sem contar duas vezes no caixa.
- **Arquivos privados:** comprovantes armazenados de forma privada e entregues somente para usuários autorizados.
- **Datas e vencimentos:** regras e agendamentos no fuso horário de Brasília.
- **Relatórios:** PDF e gráfico do caixa gerados a partir de HTML e SVG próprios.

## Stack

TypeScript, Next.js 16 (App Router e Server Actions), React 19, Neon PostgreSQL, Drizzle ORM, Vercel, Tailwind CSS, Radix UI, ExcelJS e Web Push.

## Segurança (alto nível)

Senhas protegidas com bcrypt, limite de tentativas de login, bloqueio de conta, sessão assinada, separação de dados por papel e congregação conferida no servidor, proteção de formulários públicos contra robôs e histórico de auditoria das ações sensíveis.

> Código de produção privado por segurança e LGPD. Capturas e demonstrações usam dados fictícios.
