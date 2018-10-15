Abaixo aparesentaremos como utilizar o cliente Python para a comunicação com todos os endpoints e resultados das análises da API [bienal-art-analyser](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API).

O cliente foi implementado em Python puro e, por conta disso, não possui nenhuma dependência com 

### Listando as coleções

Integração com o [endpoint `/api/collection/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#listando-as-cole%C3%A7%C3%B5es).

```python
bienal = BienalClient()
collections = bienal.get_all_collections()
print(len(collections))
```

### Recuperando uma coleção

Integração com o [endpoint `/api/collection/<collection_id>/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#acessando-uma-cole%C3%A7%C3%A3o).

```python
bienal = BienalClient()
collection = bienal.get_collection(11)
image = collection.images[0]
print(image['yolo_image'])  # URL for yolo image
```

### Recuperando resultado de uma imagem

Integração com o [endpoint `/api/collection/<collection_id>/image/<image_id>/`](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#acessando-uma-%C3%BAnica-imagem).

```python
bienal = BienalClient()
image = bienal.get_collection_image(col_id=11, image_id=741)  
print(image['yolo_image'])  # URL for yolo image
print(image['image'])  # URL for original image
print(image.google)  # results from Google Vision API
```

Após recuperar uma imagem, podemos acessar aos resultados das diversas AIs utilizadas através de métodos do objeto. Os outros [atributos retornados pela API](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#entendendo-os-resultados-de-uma-imagem) podem ser acessados como chaves de um dicionário.