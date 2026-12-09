# shopcash-updates

Fonte oficial das versões usadas pelo InstaladorSC e pelo monitor.

## ShopCash
1. Crie a release com a tag `a.b.c.d` (com ou sem `v`, ex.: `v12.2.30.6`) e anexe o `bin.zip`.
2. Atualize o `latest.json` (`version`, `major`, `minor`, `patch`, `build` e `assets.zip`).

O instalador lê a versão do banco da loja e escolhe sozinho a release compatível: 1º, 2º e 4º números iguais aos do banco, com o maior 3º número (patch). Por isso, toda release precisa ter o `bin.zip`.

## Monitor
1. Crie a release `monitor-X.Y.Z.W` e anexe o `monitor.zip`, que precisa trazer o `validar-versao.exe`.
2. Atualize o `latest-monitor.json`.

## ConnectSoft Remote (CSRemote)
1. Compile o `csremote.iss` e pegue o setup em `rustdesk\dist\`.
2. Crie a release `csremote-X.Y.Z`, anexe só o `CSRemote-X.Y.Z-setup.exe` e não a marque como latest.
3. Atualize o `latest-csremote.json` com a versão e o link do setup.

Não coloque arquivos do CSRemote em `dlls/`.

## DLLs e schemas
Os arquivos em `dlls/` e `schemas/` são baixados pelo instalador e copiados para todas as lojas novas. Basta fazer commit; não precisa de release.
