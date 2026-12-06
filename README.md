<p align="center">
  <img src="icon.png" alt="Ícone do Huntera Dash" width="128" height="128">
</p>

<h1 align="center">Huntera Dash</h1>

<p align="center">
  Até 4 contas do <a href="https://huntera.com.br">Huntera</a> numa janela só, com estatísticas ao vivo e histórico das suas hunts.
</p>

<p align="center">
  <a href="https://github.com/huntera-dash/huntera-dash-releases/releases/latest"><strong>Baixar a versão mais recente</strong></a>
</p>

---

## O que é

O Huntera Dash é um app para Windows e Linux que reúne até 4 contas do Huntera numa janela. Cada conta roda na página oficial do jogo, e você joga normalmente. Ao lado das contas, o app mostra o que está acontecendo em cada uma e na party.

- **Até 4 contas lado a lado**, em quatro layouts: uma conta, duas lado a lado, quatro em 2×2 ou uma em destaque com três ao lado.
- **Estatísticas ao vivo** de cada conta: XP/h, kills/h, lucro/h (com premium), DPS e HPS, vida, mana, stamina e cap.
- **Party** com nível, vida, mana, DPS, HPS e stamina de cada membro, e a soma das contas.
- **Histórico** das hunts, por personagem e período, agrupado por hunt, dia ou semana, e exportação em CSV.
- **Alertas** de morte, stamina baixa, cap cheia, volta da hunt, bestiário, prey e desconexão, com notificação do sistema.
- **Modo ECO**, que fecha a view de uma conta para economizar memória.
- **Atualização automática** ao abrir o app.
- Interface em português, inglês e espanhol.

## Seguro para a sua conta

- **Só leitura.** O app nunca clica, digita ou age no jogo por você. O botão JOGAR e todas as decisões continuam com você.
- **Nada é injetado na página do jogo.** O app só lê o que o jogo já recebe.
- **Sem conexão extra** com o servidor do jogo. Cada conta usa a página oficial.
- **Seus dados ficam no seu computador.** Não há telemetria e nada é enviado para fora.
- **Sua senha não é guardada.** O login é feito na página oficial do Huntera.

## Requisitos

| Sistema | Arquivo |
|---|---|
| Windows 10 ou 11 (64 bits) | `huntera-dash-<versão>-x64.exe` |
| Ubuntu 24.04 ou mais novo (64 bits) | `huntera-dash-<versão>-amd64.deb` |

## Como instalar

Baixe o arquivo do seu sistema em [Releases](https://github.com/huntera-dash/huntera-dash-releases/releases/latest), na seção **Assets**.

### Windows

1. Abra o `huntera-dash-<versão>-x64.exe`.
2. O instalador ainda não é assinado, então o Windows pode mostrar "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Ao terminar, o Huntera Dash aparece no menu Iniciar e na área de trabalho.

### Ubuntu

No terminal, na pasta onde está o arquivo:

```bash
sudo apt install ./huntera-dash-<versão>-amd64.deb
```

O app aparece na lista de aplicativos. Ele também pode ser aberto pelo terminal com `huntera-dash`.

## Como usar

1. Abra o Huntera Dash e escolha o **layout** no topo da janela.
2. Em cada slot, entre na sua conta pela página do Huntera, com e-mail e senha.
3. Escolha o personagem e clique em **JOGAR**, como no navegador.
4. As estatísticas de cada conta aparecem na coluna da direita assim que você entra no jogo. A hunt é gravada no **Histórico** quando você volta dela.

Algumas dicas:

- No menu de cada slot (⋮) dá para escolher entre **Desktop** e **Mobile**. Em Desktop, o app reduz o zoom para o jogo manter o layout de computador mesmo em slots pequenos.
- Ao abrir, o app volta ao último layout e reabre as contas que já estavam logadas.

## Atualizações

O app procura uma versão nova sempre que é aberto e se atualiza antes de abrir as contas. No Ubuntu, o sistema pede a sua senha para instalar a atualização. Se não der para atualizar, por exemplo sem internet, o app mostra o motivo e você pode tentar de novo ou continuar na versão atual.

As novidades de cada versão ficam em **Ajuda > Novidades** e nas [notas de cada release](https://github.com/huntera-dash/huntera-dash-releases/releases).

## Como desinstalar

- **Windows:** Configurações > Aplicativos > Aplicativos instalados > Huntera Dash > Desinstalar.
- **Ubuntu:** `sudo apt remove huntera-dash`

As contas, o layout e o histórico ficam guardados em `%APPDATA%\huntera-dash` no Windows e em `~/.config/huntera-dash` no Ubuntu. Para apagar tudo, remova essa pasta depois de desinstalar.

## Aviso

O Huntera Dash é um projeto pessoal e independente, sem vínculo com o Huntera ou com a equipe do jogo. Ele segue as regras do jogo para ferramentas de apoio: no máximo 4 contas e nenhuma automação.
