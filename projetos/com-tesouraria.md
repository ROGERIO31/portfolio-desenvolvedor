# Com-Tesouraria — estudo de caso

Sistema web de tesouraria semanal para congregações, com papéis de Tesoureiro, Pastor e Admin.

## Problema
Controlar o caixa semanal com prestação de contas, sem depender de planilhas soltas e sem misturar os dados de cada congregação.

## O que foi construído
- Fechamento semanal do caixa, com saldo anterior, reabertura e recálculo das semanas seguintes
- Notas com categoria e comprovante, despesas recorrentes e compras parceladas
- Ofertas com destino e fundos com saldo próprio
- Importação de extrato em CSV e lançamento automático de Pix recebido por e-mail
- Relatórios financeiros e de fundos em PDF e Excel, com auditoria
- PWA instalável, com notificações web-push para vencimentos e pagamentos

## Stack
Next.js 16, React 19 e Server Actions; Neon PostgreSQL com Drizzle ORM; Vercel e Vercel Blob; Tailwind CSS e Radix UI; relatórios com ExcelJS.

## Segurança (alto nível)
Limite de tentativas de login, bloqueio de conta, sessão assinada e separação de dados por papel e por congregação.

> Código de produção privado por segurança e LGPD. Capturas e demonstrações usam dados fictícios.
