<div align="center">

# 💰 Controle Financeiro

**Sistema de finanças pessoais completo: web, PWA instalável e programa para Windows.**
Contas, lançamentos, orçamento por categoria e metas, com login e dados isolados por usuário.

[![Baixar para Windows](https://img.shields.io/badge/Baixar-Windows%2010%2F11-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases/latest/download/Controle-Financeiro-Setup-1.0.0.exe)
[![Última versão](https://img.shields.io/github/v/release/brunoborges17052004-commits/controle-financeiro-download?style=for-the-badge&label=vers%C3%A3o)](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_RLS-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)

![Dashboard](docs/screenshots/dashboard-full.png)

</div>

---

## Sobre o projeto

Construí este sistema do zero, do banco de dados ao instalador, para resolver um problema real: saber para onde o dinheiro vai e se o mês fecha no azul. Além de funcionar bem, foi pensado como um projeto de portfólio com **boas práticas de engenharia**: tipagem estrita, validação em todas as entradas, segurança no banco e entrega em mais de uma plataforma.

> O código-fonte está em um repositório privado. Este repositório publica o instalador e a documentação do projeto. Posso apresentar o código e as decisões técnicas em uma conversa.

---

## O que o sistema faz

### Dashboard com visão do mês
Saldo total, receitas, despesas e quanto sobrou no mês. Os gastos são divididos em grupos (obrigatórias, contas, lazer, investimentos e outros), com a participação de cada um na renda. Há um gráfico por categoria e um comparativo de receitas e despesas dos últimos 6 meses.

![Dashboard](docs/screenshots/dashboard-full.png)

### Lançamentos com busca e filtros
Receitas e despesas com filtro por tipo, conta, categoria e grupo, busca por texto, ordenação por coluna e navegação mês a mês. Criar, editar e excluir passam por formulários validados.

![Lançamentos](docs/screenshots/lancamentos.png)

### Orçamento por categoria
Define um limite mensal por categoria e acompanha o consumo em tempo real. Ao passar de 80% do limite, o sistema avisa, tanto na tela de orçamento quanto no dashboard.

![Orçamento](docs/screenshots/orcamento.png)

### Metas de economia
Objetivos com valor-alvo, prazo e progresso. Cada aporte atualiza a barra da meta.

![Metas](docs/screenshots/metas.png)

### Contas
Conta corrente, poupança, carteira, cartão de crédito e investimentos, cada uma com saldo inicial. O saldo total do dashboard soma todas.

![Contas](docs/screenshots/contas.png)

### Detalhes de experiência de uso

| Tutorial guiado | Tema claro e escuro | Responsivo |
|---|---|---|
| ![Tutorial](docs/screenshots/tour.png) | ![Tema claro](docs/screenshots/dashboard-claro.png) | ![Mobile](docs/screenshots/mobile.png) |
| Passeio de 9 passos para quem usa pela primeira vez, que pode ser refeito pelo botão de ajuda. | Alterna no menu lateral e lembra a escolha. | O menu vira gaveta e os cartões empilham no celular. |

> Os dados exibidos nas imagens são **fictícios**, criados só para esta demonstração.

---

## Arquitetura e decisões técnicas

| Camada | Escolhas |
|---|---|
| **Front-end** | Next.js 16 (App Router) e React 19 em TypeScript. Server Components por padrão e Client Components só onde há interação. Tailwind CSS, shadcn/ui e Recharts para os gráficos. |
| **Formulários** | React Hook Form com validação Zod, a mesma validação rodando também no servidor. |
| **Dados** | Camada de acesso a dados separada da interface (`_data-access`) e Server Actions (`_actions`) para as escritas. Nenhuma query dentro de componente visual. |
| **Back-end** | Supabase: Auth, PostgreSQL, Storage (foto de perfil) e Edge Functions. |
| **Entrega** | Aplicação web, PWA instalável e instalador `.exe` para Windows com Electron. |
| **Qualidade** | Testes com Jest, ESLint e uma auditoria de segurança documentada com pendências rastreadas. |

### Segurança em primeiro lugar

Por ser um sistema financeiro, a proteção dos dados foi tratada como requisito, não como detalhe:

- **Row Level Security em todas as tabelas.** Cada usuário só lê e altera os próprios registros, e a regra vale no banco, não só na interface.
- **Chaves estrangeiras compostas com o dono do registro.** Não é possível, nem por chamada direta à API, ligar um lançamento seu a uma conta ou categoria de outra pessoa.
- **Constraints no banco**: valores positivos, tamanhos máximos, tipos e grupos permitidos.
- **8 migrations versionadas**, com endurecimento de permissões e funções (RPCs) revisadas.
- **Recuperação de senha em duas vias**: código por e-mail (Supabase Auth com SMTP) ou **palavra-chave** definida no cadastro. Só o hash PBKDF2 é guardado, numa tabela inacessível pela API. A conferência acontece numa Edge Function, a única que usa a chave de serviço, e **5 erros bloqueiam a conta por 15 minutos**.
- **Nenhum segredo no front-end nem no instalador.** O app usa apenas a chave pública (publishable) do Supabase.
- **Isolamento do desktop**: o servidor interno do programa para Windows escuta somente em `127.0.0.1`.

---

## Android

**[⬇️ Baixar o APK](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases/tag/v1.0.0-android)**

O app Android abre o Controle Financeiro, hospedado na Vercel, dentro de uma WebView nativa (Capacitor). Funciona em qualquer rede, com internet.

1. Baixe o APK no celular.
2. Ao instalar, permita "instalar apps desconhecidos" para o navegador ou gerenciador de arquivos usado.
3. Abra **Controle Financeiro** e entre ou crie sua conta.

O APK está assinado com a chave de depuração, não é uma versão de loja. SHA-256: `af2d312c80abb3d97ad0df6572a257a76a2ce73b97a65276b9d731739817c255`

---

## Baixar e instalar (Windows)

**[⬇️ Baixar o instalador (Windows 10/11, 64 bits)](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases/latest/download/Controle-Financeiro-Setup-1.0.0.exe)**

1. Dê dois cliques no arquivo baixado.
2. Se o Windows mostrar "O Windows protegeu seu computador", clique em **Mais informações** e depois em **Executar assim mesmo**. O instalador ainda não tem assinatura digital paga, por isso o aviso aparece.
3. Escolha a pasta (ou deixe a padrão) e conclua. Um atalho é criado na área de trabalho.
4. Abra **Controle Financeiro** e crie sua conta ou entre.

Não precisa instalar mais nada. É preciso ter conexão com a internet, porque os dados ficam na nuvem.

<details>
<summary>Conferir se o arquivo não foi alterado (opcional)</summary>

No PowerShell:

```powershell
Get-FileHash .\Controle-Financeiro-Setup-1.0.0.exe -Algorithm SHA256
```

O resultado deve ser:

```
2b858db7774e1c61c194c4baca0a6c8acddda4b8840a46e6de4bc421ec199046
```

</details>

**Desinstalar:** Configurações do Windows > Aplicativos > Controle Financeiro > Desinstalar.

Em computadores compartilhados, clique em **Sair** ao terminar.

---

## Sobre mim

Sou desenvolvedor de software. Este projeto mostra como eu trabalho: entendo o problema, modelo os dados com cuidado, protejo o que é sensível e entrego algo que as pessoas conseguem instalar e usar.

📫 Vamos conversar: [github.com/brunoborges17052004-commits](https://github.com/brunoborges17052004-commits)
