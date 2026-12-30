<div align="center">

# Tesouraria da Igreja

**O caixa semanal da igreja, do primeiro culto ao fechamento, com prestação de contas para o pastor no celular.**

![Em produção](https://img.shields.io/badge/status-em_produção-08785e)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-4169e1?logo=postgresql&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Android_e_iOS-5a0fc8?logo=pwa&logoColor=white)

![Tesouraria da Igreja no computador e no celular](imagens/com-tesouraria.png)

**[Ver a plataforma](https://com-tesouraria.vercel.app/conheca)** · [Destaques](#destaques) · [Desafios técnicos](#desafios-técnicos) · [Stack](#stack)

<sub>Telas ilustrativas, com dados fictícios.</sub>

</div>

---

## Em resumo

| Projeto | Tesouraria da Igreja (Com-Tesouraria) |
|---|---|
| **O que é** | SaaS de tesouraria semanal para igrejas, com várias congregações e os dados de cada uma isolados das outras |
| **Situação** | Em uso real, em produção |
| **Quem usa** | **Tesoureiro** lança e fecha a semana · **Pastor** acompanha tudo, sem poder alterar · **Admin** aprova acessos e administra o sistema |
| **Onde roda** | Navegador e aplicativo instalável no celular (Android e iOS), pensado primeiro para o celular |
| **Meu papel** | Concepção, regras de negócio, design das telas e desenvolvimento de ponta a ponta |
| **IA** | Desenvolvido com apoio de IA (Claude Code), com revisão e decisões de produto minhas |

## O problema

Na maioria das igrejas, o caixa da semana vive em caderno, planilha solta e grupo de WhatsApp. O tesoureiro refaz contas na mão, as notas se perdem, e o pastor só sabe quanto há em caixa quando pergunta.

## A solução

Um sistema que acompanha a semana inteira num lugar só: entradas de cada culto, notas com o comprovante anexado, ofertas, fundos e o fechamento. O saldo passa de uma semana para a outra sozinho, e o pastor vê no celular o mesmo número que o tesoureiro vê.

## Destaques

- **Fechamento semanal com recálculo em cascata:** corrigir uma semana já fechada atualiza o saldo de todas as seguintes.
- **Pix que entra sozinho:** o Pix recebido é lido do e-mail do banco e lançado no fundo certo, sem nunca duplicar.
- **Notas que nascem sozinhas:** contas recorrentes e parcelas de compras aparecem antes do vencimento.
- **Notificações no celular:** o tesoureiro recebe às 9h as notas que vencem no dia, e o pastor é avisado quando uma nota é paga.
- **Prestação de contas pronta:** relatórios em PDF e Excel e um balanço semana a semana, com gráfico do caixa para imprimir.
- **Comprovantes guardados com segurança:** foto ou PDF da nota em armazenamento privado, aberto só por quem tem acesso.

## O que foi construído

<details>
<summary><b>Ciclo semanal do caixa</b></summary>

- Semana de segunda a domingo, com uma única semana aberta por vez. Ao fechar, a seguinte abre levando o caixa final como saldo anterior.
- Uma semana fechada pode ser reaberta para correção. Ao fechá-la de novo, o saldo de todas as semanas seguintes é recalculado em cascata.
- Uma nota com data da semana nova não é aceita enquanto a semana anterior não for fechada.
- **Auditoria de Abertura:** na primeira semana, registra o dinheiro em espécie e as notas que já existiam, para começar com o saldo certo.

</details>

<details>
<summary><b>Lançamentos</b></summary>

- Entradas separadas por culto: manhã e noite de cada dia.
- Notas com categoria, situação de pagamento e comprovante (foto ou PDF).
- Ciclo de vida da nota: não paga → paga → entregue, com o histórico da semana em que foi paga e da semana em que foi entregue.
- Uma nota paga pode ser dividida em duas, para caber na cota da semana.
- **Despesas recorrentes** (água, luz, internet): a nota nasce sozinha uma semana antes do vencimento, e a despesa pode ser pausada ou excluída.
- **Compras parceladas:** as parcelas nascem sozinhas antes de cada vencimento. Dá para antecipar a próxima parcela e cancelar o parcelamento inteiro.

</details>

<details>
<summary><b>Fechamento da semana</b></summary>

- Saldo de cota da semana.
- Notas pagas entregues contra a cota, com bloqueio para a soma não passar dela.
- Retirada em espécie.
- Valor de Repasse calculado sozinho.
- Notas pagas e não entregues passam automaticamente para a semana seguinte.

</details>

<details>
<summary><b>Ofertas e fundos</b></summary>

- **Ofertas com destino** (Orfanato, Missões, Construção): no domingo, o destino segue uma regra pelo domingo do mês; na terça, é escolhido. O fechamento soma as ofertas por destino.
- **Fundos** (bazar, cantina, campanhas): saldo próprio, conta bancária vinculada e comprovantes, com bloqueio para a mesma conta não ser ligada a dois fundos.
- **Extrato bancário:** importação em CSV, com escolha do banco.
- **Pix automático:** o Pix recebido entra no fundo sozinho, a partir do e-mail do banco (Google Apps Script), sem lançamento duplicado.

</details>

<details>
<summary><b>Relatórios e auditoria</b></summary>

- **Relatório financeiro da semana** em PDF e Excel, no mesmo molde, com o resumo do fechamento, as ofertas e os fundos.
- **Relatório de fundos** em PDF e Excel, por período ou com o total.
- **Extrato da semana**, com todos os movimentos em ordem e o saldo, e **histórico** de todas as semanas.
- **Balanço da auditoria:** prestação de contas semana a semana (cota, entregue, resultado "confere" ou "diferença"), com gráfico do caixa e impressão em A4.

</details>

<details>
<summary><b>Site de vendas e entrada de clientes</b></summary>

- Página de vendas com teste grátis de 30 dias e assinatura mensal.
- Os pedidos de acesso chegam para o Admin aprovar ou rejeitar.
- Na aprovação, a congregação é criada com Tesoureiro e Pastor. Senhas provisórias são exibidas uma única vez, e a troca é obrigatória no primeiro acesso.
- Quando o teste grátis termina, o login fica bloqueado, com o caminho para assinar.

</details>

<details>
<summary><b>Administração</b></summary>

- Painel com os números gerais do sistema.
- Gestão de congregações: dados, plano (teste ou ativo) e exclusão.
- Gestão de usuários: ativar, desativar e gerar senha provisória, o que encerra as sessões abertas da pessoa.
- Criação de acesso direto, sem pedido.

</details>

<details>
<summary><b>Aplicativo (PWA)</b></summary>

- Instalável no celular e no computador, com ícone próprio.
- **Notificações push:** o pedido de permissão segue as regras do Android e do iOS, e ao sair da conta o aparelho deixa de receber avisos.
- **Retorno ao toque** proporcional ao tamanho de cada botão, que continua pressionado enquanto a próxima tela carrega.
- Moldura fixa igual em todas as telas e linha de carregamento na troca de tela.

</details>

## Desafios técnicos

| Desafio | Como foi resolvido |
|---|---|
| **Consistência do caixa** | Corrigir uma semana fechada recalcula o saldo de todas as seguintes; todo valor é calculado no servidor, nunca pela tela |
| **Idempotência** | Um Pix recebido por e-mail nunca entra duas vezes e se liga ao lançamento manual, se ele já existir |
| **Regras com estados** | A mesma nota aparece na semana em que foi paga e na semana em que foi entregue contra a cota, sem contar duas vezes no caixa |
| **Arquivos** | Comprovantes em armazenamento privado, entregues só por uma rota com login, com o tipo do arquivo conferido pelo conteúdo e não pelo nome |
| **Datas** | Regras de vencimento e agendamentos no fuso horário de Brasília |
| **Relatórios sem biblioteca de gráficos** | PDF gerado a partir de HTML próprio e gráfico do caixa desenhado em SVG |

## Stack

| Área | Tecnologias |
|---|---|
| Aplicação | TypeScript, Next.js 16 (App Router, Server Actions, rotas de API, middleware), React 19 |
| Dados | Neon PostgreSQL, Drizzle ORM, Drizzle Kit |
| Infraestrutura | Vercel (funções na região de São Paulo, Cron e Blob) |
| Interface | Tailwind CSS, Radix UI, React Hook Form, date-fns (pt-BR), Lucide, Sonner |
| Relatórios | ExcelJS, PDF a partir de HTML próprio, gráficos em SVG |
| Notificações | Web Push (VAPID) com service worker próprio |
| Integrações | Google Apps Script e Gmail; preparadas para Asaas (pagamento), Cloudflare Turnstile (anti-robô) e WhatsApp |
| Ferramentas | Git, GitHub, ESLint, Vercel CLI, Claude Code |

## Segurança

- **Senhas:** guardadas com bcrypt; senhas fracas ou comuns são recusadas.
- **Login:** limite de tentativas e bloqueio de conta; a mesma mensagem de erro para e-mail inexistente e senha errada.
- **Sessão:** assinada; deixa de valer quando a senha muda ou a conta é desativada.
- **Dados:** separação por papel e por congregação, conferida em toda ação do servidor.
- **Formulários públicos:** limite de envios e campo-isca contra robôs.
- **Registros:** histórico interno de auditoria das ações sensíveis.

---

<sub>Código de produção privado por segurança e LGPD. As telas e demonstrações usam dados fictícios.</sub>
