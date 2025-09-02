# PercLI Flutter

Um projeto Flutter criado para executar em iOS e Android.

## Sobre

Este é um projeto Flutter básico com o nome `percli_flutter` que pode ser executado tanto em dispositivos iOS quanto Android.

## Pré-requisitos

- Flutter SDK (versão 3.8.1 ou superior)
- Dart SDK
- Para iOS: Xcode e iOS Simulator
- Para Android: Android Studio e Android SDK

## Como executar

### Verificar dispositivos disponíveis

```bash
flutter devices
```

### Executar no iOS Simulator

```bash
# Iniciar o iOS Simulator
flutter emulators --launch apple_ios_simulator

# Executar o app
flutter run -d ios
```

### Executar no Android Emulator

```bash
# Iniciar um emulador Android
flutter emulators --launch Large_Phone_API_36

# Executar o app
flutter run -d android
```

### Executar em qualquer dispositivo conectado

```bash
flutter run
```

## Estrutura do projeto

- `lib/main.dart` - Arquivo principal da aplicação
- `android/` - Configurações específicas do Android
- `ios/` - Configurações específicas do iOS
- `test/` - Testes da aplicação

## Comandos úteis

```bash
# Verificar emuladores disponíveis
flutter emulators

# Verificar configuração do Flutter
flutter doctor

# Instalar dependências
flutter pub get

# Executar testes
flutter test

# Build para Android
flutter build apk

# Build para iOS
flutter build ios
```

## Funcionalidades

O app inclui:

- Tela inicial com contador
- Botão para incrementar contador
- Interface Material Design
- Suporte completo para iOS e Android

## Desenvolvido por

Leonardo Perachi  
LinkedIn: [https://www.linkedin.com/in/leonardoperachi/](https://www.linkedin.com/in/leonardoperachi/)
