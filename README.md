# Quiz Projeto

Aplicativo de quiz em Flutter: tela inicial, perguntas com alternativas e tela de resultado com a pontuação.

> O projeto Flutter fica dentro da subpasta `Projeto Quiz/` deste repositório. É lá que estão o `pubspec.yaml`, a pasta `lib/` e as pastas de plataforma (android, ios, web, windows, linux, macos).

## Tecnologias

- Flutter e Dart (SDK ^3.7.2)
- `google_fonts` para a tipografia

## Estrutura (`Projeto Quiz/lib/`)

- `main.dart` — ponto de entrada do app
- `Tela_inicio.dart` — tela inicial
- `Tela_quiz.dart` — tela das perguntas e alternativas
- `Tela_resultado.dart` — tela de resultado/pontuação
- `Questoes.dart` — modelo da questão (pergunta, opções, índice da resposta correta e imagem)
- `assets/` — imagens usadas nas perguntas

## Como rodar

Pré-requisito: Flutter instalado. Entre na subpasta do projeto e rode:

```bash
cd "Projeto Quiz"
flutter pub get
flutter run
```

## Testes

Há um teste de widget em `Projeto Quiz/test/widget_test.dart`:

```bash
cd "Projeto Quiz"
flutter test
```
