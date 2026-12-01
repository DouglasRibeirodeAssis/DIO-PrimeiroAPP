# meu-primeiro-app-dio
Esse projeto tem o objetivo de realizar um desafio para os alunos do curso de Android na DIO

![Captura de Tela 2022-10-05 às 09 13 46](https://user-images.githubusercontent.com/5827265/194057951-ee31a6b9-fe7c-4408-89c7-6cd2cef91bd1.png)


## Solução do desafio

Aplicativo Android em Kotlin com internacionalização de textos via recursos XML.

- Português (idioma padrão): `res/values/strings.xml`.
- Inglês: `res/values-en/strings.xml`.
- Espanhol: `res/values-es/strings.xml`.
- O layout utiliza `@string/greeting` em vez de texto fixo.

## Como executar

Abra a pasta raiz no Android Studio, sincronize o Gradle e execute o app em um emulador ou dispositivo. O projeto original usa Gradle/AGP 7.3 e compileSdk 32; utilize JDK 11 e instale o SDK Android 32, se necessário.

Para conferir a internacionalização, altere o idioma do dispositivo para português, inglês ou espanhol e abra o aplicativo novamente.

| Idioma | Mensagem |
|---|---|
| Português | Olá, mundo! |
| Inglês | Hello, world! |
| Espanhol | ¡Hola, mundo! |
