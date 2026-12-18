# AsiCoffee

Cardápio de cafeteria em Flutter, feito para a entrega 3 da capacitação da Asimov Jr. A especificação está no `AsiCoffee.pdf`.

Essa é a segunda versão do app. Na [primeira](https://github.com/tasedavi-droid/AsiCOFFEE2.0) estava tudo num arquivo só; aqui separei em models, providers, screens e widgets e passei o estado para o Riverpod.

O cardápio tem cafés, chá, lanches e sobremesas. Dá para buscar pelo nome, filtrar só cafés ou só itens sem glúten, favoritar (os favoritos ficam numa aba separada) e abrir os detalhes de cada produto. Também dá para cadastrar um produto novo com foto da galeria (`image_picker`) e alternar entre tema claro e escuro.

## Rodando

```
flutter pub get
flutter run
```
