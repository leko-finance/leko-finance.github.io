# Leko Finance v1.0
Aplicativo web progressivo (PWA) instalável no Android.

## Funcionalidades
- Clientes e dados de contato / PIX.
- Empréstimos semanais ou mensais.
- Taxa por período, cálculo automático de parcelas fixas (Price) ou valor manual.
- Cronograma de vencimentos, pagamentos parciais e totais.
- Painel de emprestado, previsto, recebido, saldo e atraso.
- Demonstrativo por empréstimo: abrir detalhes > PDF > Salvar como PDF na impressão do navegador.
- Backup e restauração em JSON.
- Cache offline após a primeira abertura.

## Instalar no Android
A publicação precisa estar em HTTPS. Hospede os arquivos em um serviço de hospedagem estática (por exemplo, GitHub Pages ou Netlify). No Chrome Android, abra a URL e escolha menu ⋮ > Instalar app / Adicionar à tela inicial.

Não abra apenas o index.html por file://: o Service Worker exige HTTPS ou localhost.

## Limitações da versão 1.0
Dados locais no navegador do aparelho; sem autenticação, criptografia, sincronização em nuvem ou envio automático pelo WhatsApp. Faça backups regulares. Não é APK nativo; é uma PWA instalável.
