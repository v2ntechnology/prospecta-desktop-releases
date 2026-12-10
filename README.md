<p align="center">
  <img src="assets/logo-servioeste.svg" alt="Servioeste" width="440">
</p>

<h1 align="center">Prospecta</h1>

<p align="center">
  Prospecção de clientes da <b>Servioeste</b>, instalada no seu Windows.<br>
  Busque empresas no Google Maps e no CNES, veja tudo no mapa, organize o funil de contatos<br>
  e acompanhe retornos, propostas e contratos. Tudo fica salvo no seu computador.
</p>

<p align="center">
  <a href="https://github.com/v2ntechnology/prospecta-desktop-releases/releases/latest/download/Prospecta-Setup.exe"><img alt="Baixar o Prospecta" src="https://img.shields.io/github/v/release/v2ntechnology/prospecta-desktop-releases?label=baixar&style=for-the-badge&color=6ca33c&logo=windows&logoColor=white"></a>
  &nbsp;
  <img alt="Windows 10 e 11" src="https://img.shields.io/badge/Windows-10%20e%2011-6ca33c?style=for-the-badge">
</p>

<p align="center"><sub>Clique no botão verde e o instalador baixa na hora (sempre a versão mais recente).<br>
Este repositório guarda <b>só os instaladores</b>. Não tem código aqui.</sub></p>

---

## Sumário

- [O que você precisa](#o-que-você-precisa)
- [Instalar](#instalar)
- [Primeira vez que abre](#primeira-vez-que-abre)
- [Usando no dia a dia](#usando-no-dia-a-dia)
- [Atualizar para uma versão nova](#atualizar-para-uma-versão-nova)
- [Seus dados](#seus-dados)
- [Problemas comuns](#problemas-comuns)
- [Desinstalar](#desinstalar)

---

## O que você precisa

| | |
|---|---|
| **Sistema** | Windows 10 ou 11, 64 bits |
| **Espaço livre** | cerca de 1 GB (programa + navegador do motor de busca, baixado na primeira vez) |
| **Internet** | para buscar, ver o mapa, calcular rotas e consultar CNPJ |
| **Permissão** | não precisa ser administrador do computador |
| **Navegador** | o Prospecta abre no seu navegador de sempre (Chrome, Edge...) |

### Antes de instalar: Controle Inteligente de Aplicativos

No Windows 11, o **Controle Inteligente de Aplicativos** bloqueia o Prospecta com a mensagem
*"Uma política de Controle de Aplicativo bloqueou este arquivo"*. Ele precisa estar **desligado**:

1. Aperte `Win + R`, cole `windowsdefender://smartapp` e dê Enter.
2. Em **Controle Inteligente de Aplicativos**, escolha **Desativado**.

> [!WARNING]
> Em algumas versões do Windows 11, depois de desligado, ele só volta a ser ligado reinstalando o Windows. O antivírus
> (Microsoft Defender) continua funcionando normalmente. Se o computador é da empresa, fale antes com quem cuida da TI.

Em muitos computadores ele já vem desligado. No Windows 10, esse recurso não existe.

---

## Instalar

1. **[Clique aqui para baixar o instalador](https://github.com/v2ntechnology/prospecta-desktop-releases/releases/latest/download/Prospecta-Setup.exe)**: o download começa na hora e é sempre a versão mais recente.
2. Dê dois cliques no arquivo baixado.
3. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em
   **Executar assim mesmo**. O aviso aparece porque o programa não tem assinatura digital paga; não é vírus.
4. Escolha as opções e clique em **Avançar → Instalar → Concluir**:

   | Opção | O que faz |
   |---|---|
   | Criar um atalho na Área de Trabalho | ícone do Prospecta na Área de Trabalho |
   | Abrir o Prospecta quando o Windows ligar | o Prospecta já fica pronto (só o ícone ao lado do relógio, sem abrir o navegador) |

5. **Fixar na barra de tarefas** (recomendado): abra o menu Iniciar, clique com o botão direito em **Prospecta** e
   escolha **Fixar na barra de tarefas**.

O programa fica em `%LOCALAPPDATA%\Programs\Prospecta`.

---

## Primeira vez que abre

O Prospecta abre no navegador com uma tela de carregamento que mostra cada etapa.

Na **primeira vez**, ele baixa o navegador que o motor de busca usa (cerca de 300 MB). A tela mostra o progresso e
quanto tempo falta. Quando termina, entra sozinho no Prospecta. Nas próximas vezes, abre em poucos segundos.

---

## Usando no dia a dia

- **Abrir:** pelo atalho do Prospecta (menu Iniciar, barra de tarefas ou Área de Trabalho).
- **Enquanto está aberto**, aparece um ícone perto do relógio do Windows (talvez escondido na setinha `^`).
  Clique com o botão direito:

  | Menu | O que faz |
  |---|---|
  | Abrir Prospecta | abre de novo no navegador |
  | Pasta dos dados | abre a pasta onde ficam o banco, os backups e os registros |
  | Sair do Prospecta | fecha tudo |

- **Fechar a aba do navegador não fecha o Prospecta.** Para fechar de verdade, use **Sair do Prospecta** no ícone.

**Bom saber**

- As buscas no Google Maps saem da internet do seu computador. Faça **uma busca por vez** e com calma: muitas buscas
  seguidas fazem o Google limitar por um tempo.
- Avisos e buscas agendadas só acontecem com o Prospecta aberto (por isso a opção de abrir junto com o Windows).
- A **IA** (resumos, mensagens e o assistente Jarvis) só funciona com uma chave da Anthropic. Ela vai no arquivo
  `prospecta.env` (veja [Seus dados](#seus-dados)), na linha `ANTHROPIC_API_KEY=`. Feche e abra o Prospecta depois
  de colar a chave.

---

## Atualizar para uma versão nova

1. Baixe o instalador novo **[clicando aqui](https://github.com/v2ntechnology/prospecta-desktop-releases/releases/latest/download/Prospecta-Setup.exe)** (é sempre a versão mais recente).
2. Rode por cima, do mesmo jeito que na instalação.

O instalador **fecha o Prospecta se estiver aberto**, troca o programa e **mantém todos os seus dados**. Não precisa
desinstalar antes.

> Usava a versão antiga em **.zip**? É só instalar por cima: os dados continuam. Depois, a pasta antiga do .zip pode
> ser apagada.

---

## Seus dados

Tudo o que você salva fica **neste computador**, numa pasta separada do programa:

```
%LOCALAPPDATA%\Prospecta
```

Para abrir: cole esse endereço na barra do Explorador de Arquivos, ou use **Pasta dos dados** no ícone.

| Arquivo / pasta | O que é |
|---|---|
| `prospecta.db` | o banco com os seus locais, contatos, buscas e propostas |
| `backups\` | uma cópia automática por dia (as últimas 14) |
| `prospecta.env` | configuração: seu nome, seu e-mail e a chave da IA |
| `logs\` | registros, para o suporte |

> [!CAUTION]
> **Não apague a pasta `%LOCALAPPDATA%\Prospecta`.** É onde está tudo o que você salvou. Instalar uma versão nova ou
> desinstalar o Prospecta **não** apaga essa pasta.

### Exportar (cópia de segurança ou envio para o suporte)

Menu Iniciar → **Prospecta - Exportar dados**. Um arquivo `Prospecta-dados-....json` aparece na Área de Trabalho.

### Levar para outro computador

1. No computador antigo, exporte os dados (acima).
2. No computador novo, instale o Prospecta e feche-o (ícone perto do relógio → **Sair do Prospecta**).
3. Arraste o arquivo `Prospecta-dados-....json` para cima do `Prospecta.exe`, na pasta
   `%LOCALAPPDATA%\Programs\Prospecta`. Ele pergunta antes de continuar.

> [!IMPORTANT]
> Restaurar **substitui** os dados do computador novo pelos do arquivo. Uma cópia do que existia antes fica em
> `backups\`.

---

## Problemas comuns

| Mensagem ou situação | O que fazer |
|---|---|
| *"Uma política de Controle de Aplicativo bloqueou este arquivo"* | Desligue o Controle Inteligente de Aplicativos ([veja aqui](#antes-de-instalar-controle-inteligente-de-aplicativos)) |
| *"O Windows protegeu o computador"* | Clique em **Mais informações** → **Executar assim mesmo** |
| *"Faltam N arquivos do Prospecta"* | A instalação não terminou ou o antivírus bloqueou algum arquivo. Rode o instalador de novo e espere até o fim |
| *"A porta 8765 está em uso"* | O Prospecta já está aberto: use **Abrir Prospecta** no ícone perto do relógio. Se não estiver, reinicie o computador |
| Uma busca voltou com **0 locais** | Confira a internet. Se fez muitas buscas seguidas, espere um pouco e tente de novo |
| O Prospecta fechou com uma janela de erro | Tire um print da janela e mande para o suporte, junto com a pasta `logs\` |

Em qualquer outro problema, mande para o suporte um print da tela e, se pedirem, a pasta
`%LOCALAPPDATA%\Prospecta\logs`.

---

## Desinstalar

Configurações do Windows → **Aplicativos** → **Prospecta** → **Desinstalar**.

O programa sai, mas os seus dados ficam em `%LOCALAPPDATA%\Prospecta`. Para levá-los a outro computador, exporte
antes. Para apagar tudo de vez, apague essa pasta depois de desinstalar.

---

<sub>Servioeste · as versões e o que mudou em cada uma estão em <a href="../../releases">Releases</a>.</sub>
