<p align="center">
  <img src="docs/logo.png" alt="Mais Vida" height="96">
</p>

<h1 align="center">Servidor de impressões digitais do POS Mais Vida</h1>

<p align="center">
  <strong>Fingerprint Web Server</strong> · Mais Vida Companhia de Seguros de Saúde, SA.<br>
  <a href="https://github.com/MaisVidaSaude/fingerprintserver/releases/latest"><strong>⬇ Transferir o instalador</strong></a> ·
  <a href="https://pos.maisvidasaude.com/teste">Página de teste</a> ·
  <a href="https://pos.maisvidasaude.com">POS Mais Vida</a> ·
  <a href="https://www.maisvidasaude.com">www.maisvidasaude.com</a>
</p>

---

## O que é

O **POS da Mais Vida Seguradora** ([pos.maisvidasaude.com](https://pos.maisvidasaude.com)) usa a impressão
digital dos beneficiários para os identificar no atendimento. Como o browser não consegue comunicar
diretamente com um leitor USB, é preciso instalar no computador do POS o **Fingerprint Web Server**: uma
pequena aplicação que fica junto ao relógio do Windows e liga o POS ao leitor de impressões digitais.

```
 POS Mais Vida (browser)  ──  wss://localhost:21188  ──►  Fingerprint Web Server  ──►  Leitor USB
```

A aplicação só aceita ligações do próprio computador (`localhost`); não abre portas para a rede.

## Requisitos

| | |
|---|---|
| Sistema | Windows 10 ou 11 (32 ou 64 bits) |
| Leitor | Leitor de impressões digitais USB fornecido pela Mais Vida (FGTIT) |
| Browser | Google Chrome ou Microsoft Edge atualizados |
| Instalação | Conta com permissões de administrador |

O .NET Framework 4.8 necessário está incluído no instalador.

## Instalação

1. Transfira **`BioWebServer-Setup.exe`** da [última versão](https://github.com/MaisVidaSaude/fingerprintserver/releases/latest).
2. Execute-o e aceite o pedido de permissões de administrador.
3. Na primeira página escolha o idioma (🇲🇿 Português ou 🇬🇧 English) e siga o assistente.
4. No fim, deixe marcadas as opções para **iniciar o servidor** e **abrir a página de teste**.
5. Ligue o leitor a uma porta USB.

O instalador:

- instala o .NET Framework 4.8, se faltar (pode pedir para reiniciar o computador);
- instala a aplicação em `C:\Program Files (x86)\MaisVida\BioWebServer` (numa atualização mantém a pasta existente);
- cria o certificado local que permite a ligação segura (`wss://`);
- autoriza a aplicação no **Acesso controlado a pastas** do Windows Defender, para que o leitor não seja bloqueado.

A aplicação passa a arrancar com o Windows (pode desligar em **Ficheiro → Iniciar com o Windows**).
A desinstalação (Definições → Aplicações) remove também o certificado e a autorização do Defender.

## Verificar que funciona

Abra a **[página de teste](https://pos.maisvidasaude.com/teste)**. Deve ver:

- **Segura (wss)** e **Simples (ws)**: *Disponível*
- **Leitor**: *Pronto*

Depois carregue em **Registar impressão** e siga as instruções para confirmar que o leitor lê o dedo.

### Permissão do Chrome / Edge

Na primeira vez que o POS ou a página de teste tentarem ligar ao leitor, o browser pergunta se o site pode
aceder a **apps neste dispositivo** (*Apps on device*). Escolha **Permitir**.

Se carregou em *Bloquear* por engano: clique no ícone à esquerda do endereço → **Definições do site** →
**Apps on device** → **Permitir**, e recarregue a página.

## Utilização

A aplicação corre minimizada junto ao relógio, com o ícone da Mais Vida.

- **Clique** no ícone para abrir a janela de estado.
- **Botão direito** para: Mostrar janela · Abrir aplicação web · Reiniciar · Sair.

A janela de estado mostra:

| Indicador | Verde | Âmbar / vermelho |
|---|---|---|
| Leitor | Ligado e pronto | Ligado mas não aberto / não ligado |
| Porta ws 21187 | Aberta | Fechada |
| Porta wss 21188 | Aberta | Fechada |

Tem ainda os botões **Abrir aplicação web** (abre o POS), **Reiniciar** e **Ocultar**, o registo de
atividade com data e hora, e o menu **Idioma** (Português / English).

**Ocultar** (ou o **X** da janela) só esconde a janela: o servidor continua a correr junto ao relógio e o
POS continua a usar o leitor. Para fechar o servidor, use **Sair** no menu do ícone (botão direito) ou
**Ficheiro → Sair**.

## Resolução de problemas

| Problema | Solução |
|---|---|
| A página de teste mostra *Bloqueado pelo browser* | Permita **Apps on device** nas definições do site (ver acima). |
| *Falhou* em wss e ws | Confirme que a aplicação está a correr (ícone junto ao relógio). Se não estiver, abra **Fingerprint Web Server** no menu Iniciar. |
| *Falhou* só em wss | O certificado não é aceite: execute como administrador `BioWebServer.exe /generatecert` na pasta de instalação e reinicie o browser. |
| Leitor *Não ligado* | Ligue o leitor a outra porta USB e, na janela de estado, **Leitor → Reabrir leitor**. |
| Leitor *Fechado* | Na janela de estado, **Leitor → Reabrir leitor** (ou o botão *Reabrir leitor* na página de teste). |
| Windows Defender: *Acesso a memória protegida bloqueado* | Clique em **Permitir no dispositivo** e reabra o leitor. Em computadores geridos pela TI, peça para autorizar `C:\Program Files (x86)\MaisVida\BioWebServer\BioWebServer.exe`. |
| Portas *Fechadas* | Carregue em **Reiniciar** na janela de estado. |

## Instalação silenciosa (TI)

```
BioWebServer-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

Em computadores geridos, a permissão **Apps on device** para `https://pos.maisvidasaude.com` pode ser
concedida por política do Chrome/Edge, e a autorização no Acesso controlado a pastas pela política do
Defender (Intune/GPO).

## Versões

As versões publicadas e as respetivas notas estão em
[Releases](https://github.com/MaisVidaSaude/fingerprintserver/releases).
Este repositório contém apenas o instalador e a documentação para utilizadores.

## Sobre

Desenvolvido para a **Mais Vida Companhia de Seguros de Saúde, SA.** com base no Fingerprint Web Server
de código aberto [fingerprint-web-server](https://github.com/newton-cossa/fingerprint-web-server), que
inclui o SDK dos leitores FGTIT.

---

### English

**Fingerprint Web Server for the Mais Vida POS.** A small Windows tray application that lets the Mais Vida
POS web app ([pos.maisvidasaude.com](https://pos.maisvidasaude.com)) use a USB fingerprint reader on this
computer, over `wss://localhost:21188/fps` (and `ws://127.0.0.1:21187/fps`). Download
`BioWebServer-Setup.exe` from the [latest release](https://github.com/MaisVidaSaude/fingerprintserver/releases/latest),
run it as administrator (choose English on the first page), then open the
[test page](https://pos.maisvidasaude.com/teste). When Chrome/Edge asks whether the site may access
**apps on this device**, choose **Allow**. Requires Windows 10/11; .NET Framework 4.8 is included.
