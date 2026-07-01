# Festival Food App 1.6.0-rc1

Release Candidate para validação interna/preview da Festival Food App.

## Artefactos

### Local Windows Release Candidate

Ficheiro:

`FestivalFoodApp_Setup_v1.6.0-rc1.exe`

Destinado a instalação local/on-site em Windows para operação real, sujeito a licença válida.

SHA256:

`1760253C4A73DE34BD5C4482637B3290EAB3E40BEF64F35B858C30D2F09F6F1E`

### Windows Demo Release Candidate

Ficheiro:

`FestivalFoodApp_Demo_Setup_v1.6.0-rc1-demo.exe`

Destinado a avaliação/teste da Festival Food App. Não é destinado a operação real completa.

Inclui limites de demonstração.

SHA256:

`0B40BDA1B861CDB013901BCCFB294C8B83F59171F2FC23603345C93119EE5D9B`

## Notas importantes

Esta versão inclui:

- criação do primeiro Administrador durante a instalação;
- `/setup` fechado por defeito;
- melhorias no fluxo de Caixa;
- criação manual de pedidos;
- QR Menu e pré-pedidos melhorados;
- impressão/tickets;
- dashboards operacionais;
- melhorias de UX para tablet;
- melhorias de segurança para bootstrap inicial.

## Validação

- Build PyInstaller validado.
- CLI empacotado `check-admin`/`create-admin` validado.
- Installers Windows compilados com Inno Setup.
- Instalação limpa validada em VM.
- Reinstalação mantendo dados validada em VM.
- Reinstalação após remoção de dados validada em VM.
- Demo Windows validada em VM.
- Auditoria preliminar do staging demo sem DB real, logs, `.env`, chaves privadas ou ficheiros sensíveis.

## Aviso

Esta é uma release candidate. Usar com validação prévia em ambiente controlado.
