# BDO Tigela Brilhante — Releases

Aplicativo desktop para Windows x64 que ajuda a planejar a obtenção da **Tigela Brilhante de Atanis** no Black Desert Online.

Este repositório contém **somente os releases** (pacotes prontos para baixar). O código-fonte fica em um repositório privado no Bitbucket.

## Download

Acesse a página de releases: https://github.com/MegamiSyn/BDOTigelaBrilhante/releases/latest

Cada release publica dois arquivos:

- **`BDOTigelaBrilhante-win-x64.zip`** — pacote **completo** (Windows x64, self-contained, não precisa instalar o .NET). Extraia em qualquer pasta e execute `win-x64/BDOTigelaBrilhante.exe`.
- **`BDOTigelaBrilhante-update-win-x64.zip`** — **atualização** para quem já tem uma versão anterior. Extraia na mesma pasta onde está a pasta `win-x64` (a mesma onde você extraiu o pacote completo) e confirme a substituição dos arquivos. Favoritos, tema e configurações são mantidos.

## Observações

- O Zip Update contém apenas os arquivos novos ou alterados em relação ao release anterior; os arquivos inalterados não são baixados de novo.
- No primeiro release, o Zip Update contém todos os arquivos (equivale ao pacote completo).
- Se algum build remover arquivos antigos, eles não são apagados pelo Zip Update; a descrição do release lista os arquivos removidos para exclusão manual, se houver.
- Os dados do usuário (favoritos, tema, última receita/quantidade, cache online) ficam em `%LOCALAPPDATA%\BDOTigelaBrilhante\data.json`.
