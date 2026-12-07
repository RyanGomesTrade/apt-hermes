# Hermes Equity para Windows

Esta pasta traz o Hermes Equity para Windows. Depois de instalado, ele se atualiza sozinho a partir daqui.

- `equity-<versão>.zip`: o programa.
- `runtime-<versão>.zip`: as bibliotecas do GTK que ele usa. Só muda de vez em quando.
- `equity.json` e `equity.json.sig`: a versão atual e a assinatura GPG do Caduceu. O Equity recusa qualquer versão sem assinatura válida.

## Instalar numa máquina nova

1. Baixe o `equity-<versão>.zip` e o `runtime-<versão>.zip` indicados no `equity.json`.
2. Extraia o `equity-<versão>.zip` numa pasta e deixe o `runtime-<versão>.zip` ao lado dela.
3. Clique com o botão direito em `instalar.ps1` e escolha **Executar com o PowerShell**. Não precisa de administrador.
4. Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador". Escolha **Mais informações** e depois **Executar assim mesmo**.

O atalho "Hermes Equity" aparece no menu Iniciar. A tarefa "Hermes Equity - atualizar" atualiza os dados todo dia e procura versão nova.
