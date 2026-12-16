Este guia explica, passo a passo, como montar e usar o rdesk: do servidor na nuvem até
acessar o computador de casa pelo notebook do trabalho. Não precisa saber programar. Siga
os passos na ordem e copie os comandos como estão.

O rdesk roda em **Windows**, **Mac** (Apple Silicon) e **Linux**. No **celular** (Android e iPhone) há um app que acessa os computadores (o celular não é acessado): veja [O app do celular](O-app-do-celular).

## Por onde começar

Responda às perguntas e vá direto ao capítulo certo.

**1. Você quer acessar computadores pela internet (de qualquer lugar)?**

- **Sim** → você precisa de um **servidor rdesk** (uma vez só, para todos os seus
  computadores). Comece por [Criar o servidor](Criar-o-servidor). Se alguém já tem um
  servidor e liberou o seu e-mail, pule para [Instalar o app](Instalar-o-app).
- **Não, só dentro de casa / do escritório** (mesma rede, ou pelo Tailscale) → não precisa
  de servidor. Vá para [Sem servidor](Cenários-de-uso#f-sem-servidor-rede-local-ou-tailscale).

**2. O que cada computador vai fazer?**

| Este computador vai… | Cenário |
|---|---|
| acessar outros **e** ser acessado (o seu PC, o seu notebook) | [A. Usar e ser acessado](Cenários-de-uso#a-usar-e-ser-acessado-cliente--host) |
| só acessar outros (o notebook do trabalho) | [B. Só acessar](Cenários-de-uso#b-só-acessar-outros-só-cliente) |
| só ser acessado, e você entra com a sua conta nele (o PC de casa) | [C. Só ser acessado, com a sua conta](Cenários-de-uso#c-só-ser-acessado-com-a-sua-conta) |
| só ser acessado, **sem** entrar com conta nele (o PC da vó, de um cliente) | [D. Só ser acessado, sem conta](Cenários-de-uso#d-só-ser-acessado-sem-conta-nele) |
| vários de uma vez, iguais (Raspberry Pi, máquinas de uma sala) | [E. Vários computadores de uma vez](Cenários-de-uso#e-vários-computadores-de-uma-vez-chave-de-cadastro) |
| conversar só na rede local, sem servidor | [F. Sem servidor](Cenários-de-uso#f-sem-servidor-rede-local-ou-tailscale) |
| ser acessado pelo servidor **e** direto na rede local | [G. Servidor e rede local juntos](Cenários-de-uso#g-servidor-e-rede-local-juntos-acesso-direto) |

## Capítulos

1. [Como o rdesk funciona](Como-o-rdesk-funciona): as peças (servidor, relay, app, host) em
   linguagem simples. Leia uma vez: o resto do guia fica bem mais fácil.
2. [Criar o servidor](Criar-o-servidor): a VPS, o domínio, o login com Google/GitHub, o
   primeiro acesso.
3. [Instalar o app](Instalar-o-app): Windows, Mac e Linux, e o primeiro login.
4. [Cenários de uso](Cenários-de-uso): a receita completa de cada caso da tabela acima.
5. [Usar no dia a dia](Usar-no-dia-a-dia): conectar, a janela da sessão, arquivos, terminal,
   teclas, qualidade, reconexão.
6. [Compartilhar](Compartilhar): quem pode acessar o quê, grupos, gestores,
   histórico, aprovar computadores.
7. [Segurança](Segurança): segundo fator, senha e chaves SSH próprias, cadeado extra,
   1Password.
8. [Administrar](Administrar): liberar e-mails, atualizações, backup do servidor.
9. [Linha de comando](Linha-de-comando): todos os comandos do `rdesk` e do
   `rdesk-server`.
10. [Problemas e soluções](Problemas-e-soluções): não conecta, tela preta, cliques que não
    funcionam, onde ficam os logs.
11. [Desinstalar](Desinstalar): tirar o app, o serviço e o servidor.
12. [O app do celular](O-app-do-celular): Android e iPhone, gestos, teclado e a chave do celular.
13. [Agentes de IA (MCP)](Agentes-de-IA-MCP): deixar um agente como o Claude Code rodar
    comandos, ler arquivos e usar a tela de computadores escolhidos, com segurança.

## Palavras que aparecem o tempo todo

| Palavra | O que é |
|---|---|
| **Servidor** | O programa `rdesk-server`, numa VPS sua. Guarda as contas e a lista de computadores, decide quem pode acessar o quê e serve de **relay**. |
| **Relay** | A "ponte" dentro do servidor. Ajuda dois computadores a se acharem e, quando a rede não deixa uma ligação direta, repassa os dados (sempre cifrados: o servidor não vê nada). |
| **App** | O programa `rdesk` que você instala em cada computador. Ele é ao mesmo tempo **cliente** e **host**. |
| **Cliente** | A parte do app que **acessa** outros computadores (abre a janela com a tela do outro). |
| **Host** | A parte do app que **deixa este computador ser acessado**. Liga e desliga em *Este computador*. |
| **ID do host** | O "endereço" único de cada computador (64 letras e números). Não muda, a não ser que você peça uma identidade nova. |
| **Cadastrar** | Registrar um computador no servidor. Cadastrado, ele aparece para quem tem acesso e fica acessível mesmo sem ninguém logado no app. |
| **Chave de cadastro** | Um código `rdk_…` que cadastra computadores na hora, sem aprovação. |
| **Acesso direto** | Entrar num computador com a senha ou chave SSH **dele**, sem o servidor, só da rede local ou do Tailscale. |
| **Cadeado extra** | Pedir também a senha ou chave do computador, além da permissão do servidor. |
| **Chave de agente** | Um código `rdagent_…` com que um agente de IA (pelo `rdesk mcp`) acessa os computadores que você escolheu, só onde os agentes estão ligados. |
| **Serviço do Windows** | O host rodando como serviço: o computador fica acessível antes de alguém entrar no Windows, na tela de bloqueio e nas janelas de administrador (UAC). |
