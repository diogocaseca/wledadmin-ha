# wledadmin-ha

[![Build](https://github.com/diogocaseca/wledadmin-ha/actions/workflows/build.yaml/badge.svg)](https://github.com/diogocaseca/wledadmin-ha/actions/workflows/build.yaml)

Repositório de **App** do Home Assistant para o
[wledadmin](https://github.com/diogocaseca/wledadmin), um painel para administrar vários
dispositivos WLED: descoberta, status, ações em massa, backup e restauração, e atualização
de firmware em lote.

Requer **Home Assistant OS** ou **Supervised** (as instalações Container e Core não têm
Apps; nesse caso, use o Docker descrito no repositório do wledadmin).

## Instalação

1. No Home Assistant: **Configurações → Apps → Loja de Apps**.
2. No menu **⋮** (canto superior direito), escolha **Repositórios** e adicione:
   `https://github.com/diogocaseca/wledadmin-ha`
3. Procure **WLED Admin** na loja, instale e inicie.
4. Abra pela barra lateral. Depois, troque a senha do acesso direto (porta 8000, login
   inicial `admin`/`admin`) em **Configurações → Conta de administrador**.

A imagem já vem pronta do GitHub (`ghcr.io/diogocaseca/wledadmin`), então instalar e
atualizar é só o download.

## Arquiteturas

`amd64` (PCs, NUC, máquinas virtuais) e `aarch64` (Raspberry Pi 4/5 com sistema 64 bits,
ODROID, Home Assistant Green/Yellow).

## Como funciona

| | |
|---|---|
| Rede | Rede do host, necessária para a descoberta mDNS dos dispositivos |
| Acesso | Barra lateral (Ingress, login do HA, porta própria escolhida pelo HA) e acesso direto (login do wledadmin, porta 8000 configurável na seção Rede, ou desligado) |
| Dados | Pasta de dados do app (`/data`), incluída nos backups do Home Assistant |
| Saúde | HEALTHCHECK no contêiner (a cada 60 s, na porta em uso); com a chave Watchdog ligada, o HA reinicia o app se ele cair ou parar de responder |
| Código | O Dockerfile baixa a versão marcada (tag) do wledadmin e instala as dependências travadas no `uv.lock` dela |

## Lançando uma versão nova

1. No repositório do wledadmin: suba a versão, crie a tag `vX.Y.Z` e faça o push.
2. Aqui: atualize `WLEDADMIN_VERSION` em `wledadmin/Dockerfile`, a `version` em
   `wledadmin/config.yaml` e o `wledadmin/CHANGELOG.md`.
3. Faça o push. O workflow **Build** monta, assina e publica as imagens `amd64` e `aarch64`
   (cerca de 3 minutos), e o Home Assistant mostra a atualização disponível. Se a atualização
   aparecer antes de a imagem ficar pronta e der erro, tente de novo depois.

Uma versão já publicada nunca é sobrescrita: para mudar a imagem, suba a `version` do
`config.yaml`, mesmo que o wledadmin continue o mesmo.

## Licença

[MIT](LICENSE)
