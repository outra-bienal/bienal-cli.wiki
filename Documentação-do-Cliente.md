Abaixo aparesentaremos como utilizar o cliente Python para a comunicação com todos os endpoints e resultados das análises da API [bienal-art-analyser](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API).

O cliente foi implementado em Python puro e, por conta disso, não possui nenhuma dependência externa e funciona com o Python 2 e o 3. Todo o código necessário está no arquivo [`bienal.py`](https://github.com/outra-bienal/bienal-cli/blob/master/bienal.py).

## Listando as coleções

Integração com o [endpoint `/api/collection/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#listando-as-cole%C3%A7%C3%B5es).

```python
bienal = BienalClient()
collections = bienal.get_all_collections()
print(len(collections))
```

## Recuperando uma coleção

Integração com o [endpoint `/api/collection/<collection_id>/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#acessando-uma-cole%C3%A7%C3%A3o).

```python
bienal = BienalClient()
collection = bienal.get_collection(11)
image = collection.images[0]
print(image['yolo_image'])  # URL for yolo image
```

## Recuperando resultado de uma imagem

Integração com o [endpoint `/api/collection/<collection_id>/image/<image_id>/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#acessando-uma-%C3%BAnica-imagem).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  
print(image['yolo_image'])  # URL for yolo image
print(image['image'])  # URL for original image
print(image.google)  # results from Google Vision API
```

Após recuperar uma imagem, podemos acessar aos resultados das diversas AIs utilizadas através de métodos do objeto. Os outros [atributos retornados pela API](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#entendendo-os-resultados-de-uma-imagem) podem ser acessados como chaves de um dicionário.

### AWS Recokgnition

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#aws-recokgnition).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.aws.faces)
print(image.aws.celebs)
print(image.aws.labels)
```

### IBM Visual Recognition

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#ibm-visual-recognition).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.ibm.faces)
print(image.ibm.main)
```

### Google Vision API

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#google-vision-api).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.google.web_detection)
print(image.google.text_annotations)
print(image.google.full_text_annotation)
print(image.google.label_annotation)
print(image.google.crop_hint_annotation)
print(image.google.safe_search_annotation)
print(image.google.image_properties_annotation)
```

### Azure Computer Vision

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#azure-computer-vision).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.azure.faces)
print(image.azure.tags)
print(image.azure.adult)
print(image.azure.color)
print(image.azure.categories)
print(image.azure.description)
```

### DeepAI

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#deepai).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.deep_ai.dense_cap)
```

**DISCLAIMER**: A API do DeepAi modifica as proporções da imagem internamente e retorna os dados de posição de acordo com a proporção que eles aplicam (máximo de 800 pixels para altura ou largura). Para manipular as captions respeitando os tamanhos originais da imagem, existe uma função auxiliar que pode ser usada da seguinte maneira:

```python
from bienal import get_deep_ai_caption_position

get_deep_ai_caption_position(img_width, img_height, caption)
```

### Clarifai

Indireção para manipulação dos dados como [documentado na API do art-decoder](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#clarifai).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  

print(image.clarifai.nsfw)
print(image.clarifai.general)
print(image.clarifai.moderation)
print(image.clarifai.celebrities)
print(image.clarifai.demographics)
```