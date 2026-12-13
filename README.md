# Controle Financeiro: download

Programa de controle financeiro pessoal para Windows: contas, categorias, lançamentos, orçamento e metas. Cada pessoa só vê os próprios dados, protegidos por login.

## Baixar

**[Baixar o instalador (Windows 10/11, 64 bits)](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases/latest/download/Controle-Financeiro-Setup-1.0.0.exe)**

Todas as versões ficam na página de [Releases](https://github.com/brunoborges17052004-commits/controle-financeiro-download/releases).

## Como instalar

1. Dê dois cliques no arquivo baixado.
2. Se o Windows mostrar "O Windows protegeu seu computador", clique em **Mais informações** e depois em **Executar assim mesmo**. O instalador ainda não tem assinatura digital paga, por isso o aviso aparece.
3. Escolha a pasta (ou deixe a padrão) e conclua. Um atalho é criado na área de trabalho.
4. Abra **Controle Financeiro** e crie sua conta ou entre.

Não precisa instalar mais nada. É preciso ter conexão com a internet, porque os dados ficam na nuvem.

## Conferir se o arquivo não foi alterado (opcional)

No PowerShell:

```powershell
Get-FileHash .\Controle-Financeiro-Setup-1.0.0.exe -Algorithm SHA256
```

O resultado deve ser:

```
2b858db7774e1c61c194c4baca0a6c8acddda4b8840a46e6de4bc421ec199046
```

## Desinstalar

Configurações do Windows > Aplicativos > Controle Financeiro > Desinstalar.

## Segurança

- O programa roda um servidor interno somente neste computador (`127.0.0.1`).
- Nenhuma senha ou chave secreta vem no instalador.
- Cada usuário só acessa os próprios dados.
- Em computadores compartilhados, clique em **Sair** ao terminar.
