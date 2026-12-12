# Associação Android — Perdido

Este pacote é para o repositório **kwfroes.github.io**, separado do repositório **perdido**.
Não extrair sobre o jogo. O JSON original do PWABuilder é mantido integralmente.

1. Crie o repositório público kwfroes.github.io na conta kwfroes, se ele ainda não existir.
2. Na branch main, publique o arquivo vazio .nojekyll e .well-known/assetlinks.json.
3. Em Settings > Pages, selecione Deploy from a branch, main, / (root), e Save.
4. Aguarde a implantação e acesse https://kwfroes.github.io/.well-known/assetlinks.json.
   Deve responder com HTTP 200, Content-Type application/json, sem redirecionamento.
5. Feche e reabra o APK instalado, conectado à internet. A verificação pode demorar.

Se já existe um repositório do domínio, não sobrescreva outros assetlinks existentes:
mescle as declarações. Se usa Jekyll, inclua .well-known na configuração em vez de
desativá-lo com .nojekyll.

O JSON associa o APK io.github.kwfroes.twa ao certificado informado no pacote do
PWABuilder. Não é necessário gerar outro APK se essa for a assinatura instalada.
Não envie ou publique signing.keystore ou signing-key-info.txt.
Não limpe os dados do navegador ou do aplicativo, nem desinstale por enquanto.

A correção do sprite (404) permanece no patch Android1 do repositório perdido.
