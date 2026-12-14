# LK Launcher 1.0.10

**Windows 10/11 x64** · [Baixar instalador / Download installer](https://github.com/luquez/olimpia-launcher-releases/releases/download/lk-v1.0.10/LichKing-Launcher-Setup-1.0.10.exe) · [Notas da versão / Release notes](https://github.com/luquez/olimpia-launcher-releases/releases/tag/lk-v1.0.10)

O instalador já inclui Python e Node. Quem usa a Preview 0.8 precisa instalar a versão atual uma vez.

## Atualização automática

A partir da 1.0.0, o LK consulta o canal `lk-v*` ao abrir. Para receber a nova versão, aguarde a conclusão das tarefas e encerre as sessões de bot ativas. Você também pode usar **Verificar launcher**.

O atualizador verifica a assinatura do manifesto e os hashes dos arquivos antes de trocar a pasta do aplicativo. Se o teste de inicialização falhar, ele restaura a versão anterior. Jogos, perfis e preferências ficam fora dessa troca. Se o GitHub estiver indisponível, a versão instalada continua funcionando.

## Vision

1. Atualize o Vision original pelo jogo.
2. Na aba **Vision**, escolha a pasta original e a cópia de trabalho. Use **Vincular cópia** se já tiver uma cópia preparada pelo LK.
3. Use **Atualizar Vision** para sincronizar ou **Abrir Vision** para sincronizar e jogar. Em caso de falha, clique em **Abrir relatório**.

A primeira preparação e a sincronização de recursos alterados exigem um adaptador local compatível. O instalador não inclui esse adaptador nem arquivos do jogo. Esta edição pública usa integração por arquivos e não oferece injeção em processos.

## BlackTalon

Com o jogo fechado, abra a aba **BlackTalon** e use **Atualizar BlackTalon**. Instale o bot na cópia de trabalho e use **Atualizar e jogar**. Dentro do jogo, **Ctrl+Shift+U** abre o bot. Selecione **LK-Bot** e escolha a classe.

O pacote inclui o LK-Bot estável 0.19.28. As versões do bot e do launcher são independentes. Para verificar atualizações dos scripts com o jogo aberto, desligue e ligue o LK-Bot. A troca dos arquivos do jogo ou do módulo do bot exige o jogo fechado.

## English

Use the installer above for a new Windows installation. Existing LK installations check for signed updates at startup. Allow pending tasks to finish and stop active bot sessions before updating.

For Vision, update your original game first. Link your existing working copy in **Vision**, then use **Update Vision** or **Launch Vision**. A compatible local adapter is required for initial preparation and changed resources. The installer does not include the adapter. This public build uses file-based integration only.

## Olimpia

O launcher antigo do Olimpia continua no [canal legado](https://github.com/luquez/olimpia-launcher-releases/releases/latest). As versões `lk-v*` pertencem ao LK Launcher.
