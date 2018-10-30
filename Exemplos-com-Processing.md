Os resultados das diversas IAs nos dão dados que podem ser utilizados para manipularmos as imagens e criarmos novo objetos a partir delas. Esta página cobre como viabilizar essa manipulação utilizando o [modo Python do Processing](https://py.processing.org/).

## Preparação

1. Instale e ative o modo Python na IDE do Processing. Para fazer isso, [veja este vídeo](https://www.youtube.com/watch?v=bngDW7BA73E) com as instruções;
2. Depois de ativado, adicione uma nova aba (`ctrl + shift + n`) com o nome `bienal`;
3. Copie e cole o todo o conteúdo do [arquivo `bienal.py`](https://raw.githubusercontent.com/outra-bienal/bienal-cli/master/bienal.py) na aba criada;
4. Adicione o seguinte import ao seu sketch: `from bienal import BienalClient`
5. Utilize o client de seguindo a [documentação](https://github.com/outra-bienal/bienal-cli/wiki/Documenta%C3%A7%C3%A3o-do-Cliente);

O código para os dois exemplos a seguir estão no repositório [bienal-cli-examples](https://github.com/outra-bienal/bienal-cli-examples)

## Exemplo 1

Um dos dados que a [integração com a Google Vision API](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#google-vision-api) fornece é uma análise das propriedades da imagem. Uma dessas propriedades e a distribuição das cores dominantes. Utilizando esse dado randomicamente junto a uma curva vertical com [Perlin Noise](https://en.wikipedia.org/wiki/Perlin_noise), pode-se gerar a seguinte visualização:

![Exemplo 1](https://github.com/outra-bienal/bienal-cli-examples/raw/master/garoa/img_001.png)

Todo o código utilizado para gerar essa imagem está [nesta pasta](https://github.com/outra-bienal/bienal-cli-examples/tree/master/garoa).

## Exemplo 2

A integração com a [API de DenseCap da DeepAi](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#deepai) identifica objetos na imagem e gera textos que os descrevam. Criando linhas com as coordenadas desses objetos e apresentando os seus textos, pode-se gerar a seguinte visualização:

![Exemplo 2](https://github.com/outra-bienal/bienal-cli-examples/raw/master/garoa_2/img_002.png)


Todo o código utilizado para gerar essa imagem está [nesta pasta](https://github.com/outra-bienal/bienal-cli-examples/tree/master/garoa_2).

## Exemplo 3

Esse exemplo **não é em Processing**, mas sim usando Python com outras libs. A integração com a [API de faces da IBM Visual Recognition](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#ibm-visual-recognition) nos permitiu extrair todos os rostos de todas as nossas análises. O compilado com os rostos está [neste zip](https://github.com/outra-bienal/bienal-toolbox/raw/master/scripts/faces-extraction/faces.zip).

![Exemplo 3](https://s3.amazonaws.com/bienal-internal-transfer/faces.png)

Todo o código utilizado para fazer a extração está [nesta pasta](https://github.com/outra-bienal/bienal-toolbox/tree/master/scripts/faces-extraction).