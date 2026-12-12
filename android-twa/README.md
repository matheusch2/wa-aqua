# App Android (WA Aqua)

## Chave de assinatura

A chave de publicação **não fica no repositório**. A chave antiga foi descartada
e não deve ser usada. Antes de publicar na Play Store, crie uma chave nova.

### 1. Criar a chave (uma vez só)

Na pasta `android-twa`, rode:

```
keytool -genkeypair -v -keystore release.keystore -alias waaqua -keyalg RSA -keysize 2048 -validity 10000
```

O `keytool` vem junto com o Java. Ele pede uma senha e alguns dados seus.
Guarde o arquivo `release.keystore` e a senha num lugar seguro, fora do GitHub
(por exemplo, num gerenciador de senhas e numa cópia em pendrive). Se perder a
chave, não dá mais para atualizar o app na loja.

### 2. Build no seu computador

Copie `keystore.properties.example` para `keystore.properties` e preencha a
senha. Esse arquivo é ignorado pelo git. Depois rode `./gradlew assembleRelease`.
Sem ele, `./gradlew assembleDebug` continua funcionando normalmente.

### 3. Build no GitHub Actions

Em **Settings > Secrets and variables > Actions**, crie:

- `KEYSTORE_BASE64`: o conteúdo da chave em base64 (`base64 -w0 release.keystore`)
- `KEYSTORE_PASSWORD`: a senha da chave

Se usou outro alias ou uma senha diferente para a chave, crie também `KEY_ALIAS`
e `KEY_PASSWORD`.

Sem esses secrets, o workflow gera só um APK de teste (debug).

### 4. Atualizar a impressão digital da chave

O site usa a impressão digital (SHA-256) da chave para abrir o app em tela
cheia. Com a chave nova, veja a impressão digital com:

```
keytool -list -v -keystore release.keystore -alias waaqua
```

e troque o valor antigo em `public/.well-known/assetlinks.json` e em
`twa-manifest.json` (campo `fingerprints`).
