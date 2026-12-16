# LK Launcher 1.0.13

**Windows 10/11 x64** · [Baixar instalador / Download installer](https://github.com/luquez/olimpia-launcher-releases/releases/download/lk-v1.0.13/LichKing-Launcher-Setup-1.0.13.exe) · [Notas da versão / Release notes](https://github.com/luquez/olimpia-launcher-releases/releases/tag/lk-v1.0.13)

O instalador já inclui Python e Node. Quem usa a Preview 0.8 precisa instalar a versão atual uma vez.

## Atualização automática

A partir da 1.0.0, o LK consulta o canal `lk-v*` ao abrir. Para receber a nova versão, aguarde a conclusão das tarefas e encerre as sessões de bot ativas. Você também pode usar **Verificar launcher**.

O atualizador verifica a assinatura do manifesto e os hashes dos arquivos antes de trocar a pasta do aplicativo. Se o teste de inicialização falhar, ele restaura a versão anterior. Jogos, perfis e preferências ficam fora dessa troca. Se o GitHub estiver indisponível, a versão instalada continua funcionando.

## Vision

A **1.0.13** aceita uma pasta vazia já criada. Por exemplo, se escolher `C:\new vision`, o LK cria e vincula `C:\new vision\Vision-LK`. Se digitar um caminho que ainda não existe, o LK usa esse caminho diretamente. Mantenha a cópia fora da instalação original.

**Adaptador e vBot incluídos desde a 1.0.11.** Você só precisa ter uma instalação original do Vision compatível. O launcher cria uma cópia separada para jogar e mantém o original intacto.

1. Atualize o Vision original pelo jogo.
2. Na aba **Vision**, selecione a pasta que contém `visionot.exe`. Na primeira instalação, mantenha o destino sugerido ou escolha uma pasta vazia. Clique em **Preparar Vision + vBot**.
3. Clique em **Abrir Vision**. Após entrar no jogo, pressione **Ctrl+Shift+B** e escolha **Vbot-General**. O perfil inclui CaveBot, Auto Loot e quatro botões de magia independentes.

Se já tiver uma cópia do LK, use **Atualizar Vision**. Se ela ainda não aparecer no launcher, selecione a pasta em **Cópia de trabalho** e clique em **Vincular cópia**.

O adaptador confere os arquivos locais antes de instalar. Se a versão do jogo for mais recente que as compatíveis, poderá ser preciso atualizar o LK. Em caso de falha, clique em **Abrir relatório**.

## BlackTalon

Com o jogo fechado, abra a aba **BlackTalon** e use **Atualizar BlackTalon**. Instale o bot na cópia de trabalho e use **Atualizar e jogar**. Dentro do jogo, **Ctrl+Shift+U** abre o bot. Selecione **LK-Bot** e escolha a classe.

O pacote inclui o LK-Bot estável 0.19.28. As versões do bot e do launcher são independentes. Para verificar atualizações dos scripts com o jogo aberto, desligue e ligue o LK-Bot. A troca dos arquivos do jogo ou do módulo do bot exige o jogo fechado.

## English

Use the installer above for a new Windows installation. Existing LK installations check for signed updates at startup. Allow pending tasks to finish and stop active bot sessions before updating.

**The Vision adapter and vBot are included.** Update your original game first. In the **Vision** tab, choose the folder containing `visionot.exe`. Keep the suggested destination or choose an empty folder outside the original installation. Select **Prepare Vision + vBot**, then **Launch Vision**. After logging in, press **Ctrl+Shift+B** and select **Vbot-General**.

LK **1.0.13** accepts an existing empty folder. For example, if you select `C:\new vision`, LK creates and links `C:\new vision\Vision-LK`. If you enter a new path, LK uses it directly.

Already have an LK working copy? Use **Update Vision**. The launcher checks your local game files. New game builds may require an LK update. The installer does not include the game itself.

## Olimpia

O launcher antigo do Olimpia continua no [canal legado](https://github.com/luquez/olimpia-launcher-releases/releases/latest). As versões `lk-v*` pertencem ao LK Launcher.
