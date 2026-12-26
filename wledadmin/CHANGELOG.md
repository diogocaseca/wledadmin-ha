# Changelog

## 0.8.2

- O Home Assistant passa a baixar a imagem pronta do app (`ghcr.io/diogocaseca/wledadmin`,
  `amd64` e `aarch64`), em vez de montá-la no próprio aparelho: instalar e atualizar fica
  mais rápido. Dados e configurações não mudam.
- wledadmin 0.8.1 (sem mudanças).

## 0.8.1

- Corrigido: aviso falso de que a trava de OTA não foi religada depois de atualizar o
  firmware.
- Corrigido: uma falha de leitura ao desligar a trava de OTA podia deixá-la desligada sem
  aviso. Agora nada é enviado e a trava é religada.
- Se o firmware foi atualizado e só a trava ficou em dúvida, o dispositivo aparece como
  **conferir**, e a atualização dos próximos continua.
- A tela de recuperação lê o estado real da trava e explica que restaurar não muda a versão
  do firmware.
- A página de cada dispositivo mostra se a **Trava de OTA** está ligada.
- wledadmin 0.8.1.

## 0.8.0

- Atualização de firmware: nova opção **Apagar as luzes durante a atualização**, marcada
  por padrão. Em algumas lâmpadas ESP8266, atualizar com a luz acesa faz o firmware novo
  ser descartado no reboot. No fim (inclusive se a atualização falhar), as luzes voltam
  como estavam: ligada/desligada, brilho e o preset ativo.
- wledadmin 0.8.0.

## 0.7.0

- Opção **ssl**: HTTPS na porta do acesso direto, com o certificado da pasta `/ssl` do
  Home Assistant (padrão `fullchain.pem`/`privkey.pem`, os nomes do App DuckDNS). O
  certificado renovado é aplicado sozinho, sem reiniciar. Se o certificado estiver ausente
  ou inválido, o acesso direto não sobe e o painel da barra lateral continua funcionando.
- O botão **Abrir interface web** usa https quando a opção estiver ligada.
- O app passa a encerrar com código 0 ao ser parado (antes saía com 143, e o Supervisor
  registrava um aviso).
- wledadmin 0.7.0.

## 0.6.1

- HEALTHCHECK no contêiner: com a chave **Watchdog** ligada, o Home Assistant reinicia o
  app também quando ele para de responder (não só quando cai). Funciona com qualquer
  porta configurada, inclusive com o acesso direto desligado.

## 0.6.0

- Porta do acesso direto configurável na seção **Rede** do app; apagar o número desliga o
  acesso direto.
- O painel da barra lateral passa a usar uma porta própria, escolhida pelo Home Assistant,
  que só aceita conexões do Home Assistant.
- Removida a verificação de saúde por URL (o Supervisor ainda reinicia o app se o
  processo parar, com a chave Watchdog ligada).
- wledadmin 0.6.0.

## 0.5.0

- Primeira versão do app, com o wledadmin 0.5.0: descoberta (mDNS, varredura, manual),
  painel e ações em massa, backup e restauração de `cfg.json`/`presets.json`, atualização
  de firmware em lote (com trava de OTA e recuperação após falha).
- Acesso pela barra lateral (Ingress, sem login extra), que pode ser desligado, e acesso
  direto pela porta 8000.
