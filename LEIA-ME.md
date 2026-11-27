# Jogos do Croc — app Android

Este projeto transforma o Jogos do Croc num app Android (APK).
O GitHub monta o APK sozinho: não precisa instalar nada no computador.

## Como gerar o APK
1. Suba todos os arquivos desta pasta para um repositório no GitHub (branch `main`).
2. Cadastre os 4 Secrets da chave (veja o arquivo da chave, que fica FORA do projeto).
3. Vá na aba **Actions → Gerar APK → Run workflow**.
4. Quando terminar (bolinha verde), abra a execução e baixe **jogos-do-croc-apk** em *Artifacts*.
   Dentro do zip está o `jogos-do-croc.apk`.

Cada vez que algo for enviado para o `main`, um APK novo é gerado automaticamente,
com o número da versão subindo sozinho.

## Atualizar o conteúdo do app
O jogo inteiro fica em `app/src/main/assets/index.html`.
Para atualizar, troque esse arquivo pela versão nova e envie para o GitHub.

## Detalhes
- Nome do app: Jogos do Croc · pacote `com.jogosdocroc.app`
- Funciona no Android 7 ou mais novo, e sem internet.
- O botão "voltar" do celular usa a seta ← do jogo; na tela inicial, fecha o app.
- Quando o app vai para segundo plano, a música e os sons param.
