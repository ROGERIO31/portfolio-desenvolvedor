# Com-Tesouraria — Tesouraria da Igreja

**O caixa semanal da igreja, do primeiro culto ao fechamento, com prestação de contas para o pastor no celular.**

![Tesouraria da Igreja no computador e no celular](imagens/com-tesouraria.png)

**Ver a plataforma:** https://com-tesouraria.vercel.app/conheca

*Telas ilustrativas, com dados fictícios.*

## Em resumo

| Item | Descrição |
| --- | --- |
| O que é | SaaS de tesouraria semanal para igrejas, com várias congregações e dados isolados |
| Situação | Em uso real, em produção, com teste grátis de 30 dias |
| Quem usa | Tesoureiro lança e fecha a semana; Pastor acompanha sem alterar; Admin aprova acessos |
| Meu papel | Concepção, regras de negócio, design das telas e desenvolvimento de ponta a ponta, com apoio de ferramentas de IA |

## O problema

Na maioria das igrejas, o caixa da semana vive em caderno, planilha solta e grupo de WhatsApp. O tesoureiro refaz contas na mão, as notas se perdem e o pastor só sabe quanto há em caixa quando pergunta.

## O que foi construído

- Ciclo semanal do caixa, com saldo anterior, fechamento, reabertura para correção e recálculo das semanas seguintes.
- Lançamentos de entradas e notas com categoria, situação de pagamento e comprovante.
- Despesas recorrentes e compras parceladas geradas automaticamente antes do vencimento.
- Ofertas com destino e fundos com saldo próprio.
- Importação de extrato bancário em CSV e lançamento automático de Pix recebido, com proteção contra duplicidade.
- Relatórios financeiros e de fundos em PDF e Excel, extrato da semana, histórico e balanço de auditoria.
- Página de vendas com teste grátis, pedidos de acesso aprovados pelo Admin e assinatura mensal.
- Painel administrativo para congregações, usuários e planos.
- PWA instalável, pensado primeiro para o celular, com notificações push para vencimentos e pagamentos.

## Desafios técnicos

- **Consistência do caixa:** corrigir uma semana fechada recalcula o saldo das seguintes, com valores calculados no servidor.
- **Idempotência:** um Pix recebido automaticamente nunca entra duas vezes.
- **Regras com estados:** uma nota pode aparecer na semana em que foi paga e na semana em que foi entregue, sem contar duas vezes.
- **Arquivos privados:** comprovantes armazenados de forma privada e entregues somente a usuários autorizados.
- **Relatórios:** PDF e gráfico do caixa gerados a partir de HTML e SVG próprios.

## Stack

TypeScript, Next.js 16, React 19, Neon PostgreSQL, Drizzle ORM, Vercel, HTML5, CSS3, Tailwind CSS, Radix UI, ExcelJS e Web Push.

## Segurança (alto nível)

Senhas protegidas com bcrypt, limite de tentativas de login, bloqueio de conta, sessão assinada, separação de dados por papel e congregação conferida no servidor, proteção de formulários públicos contra robôs e histórico de auditoria.

> Código de produção privado por segurança e LGPD. Capturas e demonstrações usam dados fictícios.
