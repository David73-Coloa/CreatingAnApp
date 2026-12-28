# MeuApp

Projeto de aplicativo Android desenvolvido utilizando **HTML, CSS e JavaScript**, com o **Capacitor** para integração com a plataforma Android.

O projeto permite desenvolver a interface utilizando tecnologias web e gerar um APK instalável sem precisar abrir o Android Studio.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Node.js
- npm
- Capacitor
- Android SDK
- Gradle
- Java 21

## Requisitos
- Node.js e npm
- Java JDK 21
- Android SDK
- Android Build Tools 36.0.0
- Android Platform 36

## Instalação

Instale as dependências:

```bash
sudo pacman -S --needed nodejs npm jdk21-openjdk android-tools
```

Configure o Java:

```bash
sudo archlinux-java set java-21-openjdk
```

Configure as variáveis do Android SDK:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export JAVA_HOME="/usr/lib/jvm/java-21-openjdk"
export PATH="$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/build-tools/36.0.0:$ANDROID_HOME/cmdline-tools/latest/bin"
```

## Estrutura do projeto

```text
MeuApp/
├── android/
│   ├── app/
│   ├── gradle/
│   ├── gradlew
│   └── local.properties
├── www/
│   └── index.html
├── package.json
└── README.md

```
## Inicialização do Capacitor

Depois de instalar as dependências do projeto, inicialize o Capacitor:

```bash
npx cap init MeuApp com.exemplo.meuapp --web-dir www
```

Adicione a plataforma Android:

```bash
npx cap add android
```

Esses comandos criam a configuração do Capacitor e a estrutura necessária para compilar o projeto como aplicativo Android.

## Desenvolvimento

Os arquivos HTML, CSS e JavaScript ficam dentro da pasta `www/`.

Após modificar o projeto, sincronize os arquivos com o Android:

```bash
npx cap sync android
```

## Gerar APK

Execute:

```bash
cd android
./gradlew assembleDebug
```

O APK será gerado em:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

## Instalar no dispositivo Android

Com o dispositivo conectado via USB e a depuração USB habilitada:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

**Desenvolvido com HTML, CSS, JavaScript e Capacitor.**
