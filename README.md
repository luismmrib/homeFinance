# Home Finance

Aplicação mobile Android, preparada para evolução gradual para iOS através de Kotlin Multiplatform (KMP).

## Stack inicial

- Kotlin e Gradle Kotlin DSL
- Android UI com Jetpack Compose
- Kotlin Multiplatform para partilha de lógica entre Android e iOS
- GitHub Actions para integração contínua
- Identificador Android: `org.luismmribeiro.homeFinance`

## Estrutura

- `androidApp/`: aplicação Android e interface Jetpack Compose
- `shared/`: código Kotlin partilhado e targets Android/iOS
- `.github/workflows/`: automação CI

## Executar localmente

Requisitos: JDK 17, Android SDK (API 36) e Gradle 8.14.3.

Na raiz do projeto:

```bash
gradle :androidApp:assembleDebug
```

O APK de debug será gerado em `androidApp/build/outputs/apk/debug/`.

> O Gradle Wrapper será adicionado numa etapa seguinte. Até lá, a build local requer Gradle 8.14.3 instalado.

## Estado

Baseline inicial: aplicação Android mínima com texto “Olá Mundo” branco centrado num fundo preto. O módulo `shared` contém uma função comum e um teste unitário.
