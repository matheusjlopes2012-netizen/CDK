# CDK — Android TV

Projeto inicial de reprodutor para Android TV / TV Box. Configuração-alvo: Android 10 (API 29) ou superior.

## Recursos incluídos nesta versão
- Interface simples, escura e navegável por controle remoto.
- Atalho para carregar a lista M3U Brasil configurada pelo usuário: `https://github.com/iptv-com/iptv/raw/refs/heads/main/lists/brazil.m3u`.
- Campo para adicionar outra lista M3U HTTPS autorizada.
- Reprodução de URLs de mídia reconhecidas pelo ExoPlayer / Media3.

## Observações importantes
- A lista é externa e comunitária; o CDK não controla sua disponibilidade, conteúdo, direitos de transmissão ou funcionamento.
- Não há catálogo próprio de filmes/séries nesta versão.
- O app não desbloqueia serviços pagos nem fornece credenciais ou assinaturas.
- Esta entrega é código-fonte, não um APK compilado.

## Compilação
Abra a pasta `CDK` no Android Studio com JDK 17 e Android SDK instalado. Compile o módulo `app` para gerar o APK.

## Compilação automática pelo GitHub Actions
1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta para a branch `main`.
2. Abra a aba **Actions** do repositório.
3. Selecione **Build CDK APK** e clique em **Run workflow** (ou aguarde o build automático após enviar alterações).
4. Quando o fluxo terminar com sucesso, abra a execução e baixe o artefato **CDK-debug-apk** na seção **Artifacts**.
5. Extraia o ZIP baixado; dentro estará `app-debug.apk`.

O APK gerado é de depuração (debug), não assinado para distribuição na Play Store. O build em nuvem precisa ser executado no GitHub; adicionar este workflow ao projeto não significa que o APK já foi compilado.
