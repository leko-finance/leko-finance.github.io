# Leko Finance PWA — versão 17

## Publicação
Envie o conteúdo desta pasta para a raiz do repositório GitHub Pages, substituindo os arquivos da versão anterior. Não envie a pasta externa como uma pasta aninhada: `index.html`, `app.js`, `sw.js` e `manifest.webmanifest` devem ficar na raiz publicada.

## Backup OneDrive
O armazenamento principal continua sendo local no aparelho. A integração opcional usa Microsoft Graph com permissão delegada `Files.ReadWrite.AppFolder`, gravando os backups na pasta de aplicativo do OneDrive (não acessa outras pastas do usuário).

Para ativar:
1. No Microsoft Entra admin center, registre um aplicativo como plataforma **Single-page application (SPA)**.
2. Adicione como URI de redirecionamento a URL publicada exata do PWA, por exemplo `https://SEU-USUARIO.github.io/` (ou o caminho completo se o site estiver em subpasta).
3. Em permissões de API, adicione Microsoft Graph → Delegated permissions → `Files.ReadWrite.AppFolder` e conceda consentimento, se solicitado.
4. Copie o **Application (client) ID** para o campo correspondente em Mais → Backup na nuvem · OneDrive e toque em Conectar OneDrive.

O app tenta fazer backup diário às 02:00, mantendo até 30 cópias, e também permite backup manual e restauração. Como PWA em navegador não tem execução garantida quando está totalmente fechado, a rotina diária só pode ser verificada enquanto o app está aberto; se o aparelho estiver offline ou o app fechado no horário, a verificação é repetida ao abrir o app, voltar ao primeiro plano ou recuperar a conexão.

A biblioteca MSAL e o PDF.js são carregados por CDN; recursos de nuvem e leitura de PDF precisam de internet. O uso normal dos dados locais permanece disponível offline após o carregamento inicial.
