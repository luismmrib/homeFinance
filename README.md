# Home Finance

Aplicação mobile Android, preparada para evolução gradual para iOS através de Kotlin Multiplatform (KMP).

## Stack

- Kotlin 2.4.21 e Gradle Kotlin DSL
- Gradle 9.9.3
- Android Gradle Plugin 9.3.1
- Android UI com Jetpack Compose
- Kotlin Multiplatform para partilha de lógica entre Android e iOS
- GitHub Actions para integração contínua
- Identificador Android: `org.luismmribeiro.homeFinance`

## Estrutura

- `androidApp/`: aplicação Android e interface Jetpack Compose
- `shared/`: código Kotlin partilhado e targets Android/iOS
- `.github/workflows/`: automação CI

## Executar localmente

Requisitos: JDK 17, Android SDK (API 36), Gradle 9.9.3.

Na raiz do projeto:

```bash
gradle --version
gradle :shared:testAndroidHostTest :androidApp:testDebugUnitTest
gradle :androidApp:assembleDebug
```

O APK de debug será gerado em `androidApp/build/outputs/apk/debug/`.

## Compatibilidade

A migração utiliza o plugin Android-KMP oficial para o módulo `shared`, compatível com o modelo de plugins do AGP 9. O Kotlin Gradle Plugin 2.4.21 tem suporte oficialmente validado até Gradle 9.7.0; a utilização com Gradle 9.9.3 fica fora desse intervalo e deve ser confirmada por execução dos testes e do pipeline.

## Estado

Baseline inicial: aplicação Android mínima com texto “Olá Mundo” branco centrado num fundo preto. O módulo `shared` contém uma função comum e um teste unitário.
