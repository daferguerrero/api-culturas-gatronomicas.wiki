# Postman
* [Cultura Gastronómica - E10](https://documenter.getpostman.com/view/620512/2sAXjF8aQf)

# Representación de Modelos
## Modelo

![consolidado corregido](https://github.com/user-attachments/assets/52e9f2d9-8be1-4f58-a06e-fea1cb593cc3)


## Cultura gastronómica
### Representación Básica
```
{
    "id": "48a9ab90-1276-11ed-861d-0242ac120002",
    "name": "Cultura Gastronómica Japonesa",
    "description": "La cocina japonesa es reconocida por su énfasis en ingredientes frescos, la estacionalidad de los alimentos y su preparación cuidadosa."
}
```

### Representación Detallada
```
{
    "id": "b7e8f430-23f7-11ee-be56-0242ac120002",
    "name": "Mediterranean Culture",
    "description": "The Mediterranean gastronomic culture is characterized by the use of fresh ingredients such as olive oil, fish, fruits, and vegetables, being one of the healthiest in the world.",
    "restaurants": [
        {
            "id": "a1c2d3f4-5678-90ab-cdef-1234567890ab",
            "name": "El Olivo",
            "stars": [
                {
                    "id": "12ab34cd-5678-90ef-ghij-1234567890kl",
                    "name": "Michelin Star",
                    "date": "2022-05-10"
                }
            ]
        }
    ],
    "countries": [
        {
            "id": "de9c8a70-4567-1234-bcde-9876543210ef",
            "name": "Spain"
        },
        {
            "id": "123f4e5d-6789-abcd-ef01-234567890ghi",
            "name": "Italy"
        }
    ],
    "products": [
        {
            "id": "1234abcd-5678-efgh-ijkl-1234567890mn",
            "name": "Olive Oil",
            "history": "Olive oil has been a staple in Mediterranean diets for thousands of years.",
            "description": "A key ingredient in Mediterranean cuisine, used in salads, cooking, and as a dressing.",
            "category": "cooking oils"
        },
        {
            "id": "5678ijkl-1234-mnop-qrst-1234567890uv",
            "name": "Feta Cheese",
            "history": "Feta cheese has been produced in Greece for centuries, often from sheep's milk.",
            "description": "A crumbly and tangy cheese commonly used in Greek salads.",
            "category": "cheeses"
        }
    ],
    "recipes": [
        {
            "id": "abcd1234-efgh-5678-ijkl-1234567890mn",
            "name": "Greek Salad",
            "description": "A traditional salad made with tomatoes, cucumbers, onions, olives, and feta cheese, dressed with olive oil.",
            "photo": "https://example.com/greek-salad.jpg",
            "preparation": "Chop the vegetables, mix them in a bowl, add olives and feta cheese, and drizzle with olive oil.",
            "video": "https://example.com/greek-salad-preparation.mp4"
        }
    ]
}
```


## Receta
### Representación Básica
```
{
    "id": "48a9ab90-1276-11ed-861d-0242ac120002",
    "name": "paella",
    "description": "Un plato tradicional español hecho a base de arroz, mariscos, pollo, conejo y azafrán, originario de Valencia.",
    "photo": "https://example.com/paella.jpg",
    "preparation": "Calienta aceite en una paellera, añade mariscos y carnes para dorar. Luego, agrega arroz, azafrán y caldo. Cocina a fuego lento hasta que el arroz absorba el caldo y se cocine por completo. Deja reposar antes de servir.",
    "video": "https://example.com/paella-preparacion.mp4"
}
```

### Receta Representación Detallada
```
{
    "id": "48b2cd30-1276-11ed-861d-0242ac120002",
    "name": "sushi",
    "description": "Plato japonés que consiste en arroz avinagrado acompañado de pescado crudo, vegetales o mariscos.",
    "photo": "https://example.com/sushi.jpg",
    "preparation": "Cocina el arroz para sushi y sazónalo con vinagre. Coloca una hoja de alga nori, agrega el arroz y el relleno de tu elección. Enrolla y corta en piezas.",
    "video": "https://example.com/sushi-preparacion.mp4",
    "culture": {
                "id": "b7e8f430-23f7-11ee-be56-0242ac120002",
                "name": "Asian Culture",
                "description": "Asian culture description."   
    }
}
```

## Producto
### Representación Básica
```
{
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Wasabi",
    "description": "Especia o condimento picante usado a menudo en sushi.",
    "history": "El wasabi ha sido parte esencial de la cocina japonesa durante siglos.",
    "categoryProduct": "5678e9b3-bf93-4f7f-8fd5-c3c11bc7c15a"
}
```
### Representación Detallada
```
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "Wasabi",
  "description": "El wasabi es una especia picante usada comúnmente en sushi y otros platos con pescado.",
  "history": "El wasabi ha sido un componente esencial de la cocina japonesa durante siglos, conocido por su sabor fuerte y picante.",
  "categoryProduct": {
    "id": "5678e9b3-bf93-4f7f-8fd5-c3c11bc7c15a",
    "name": "Condimentos"
  },
  "dateCreation": "2024-08-17T14:35:45Z",
  "gastronomicCulture": []
}
```


## Pais
### Representación Básica
```
{
    "id": "48a9ab90-1276-11ed-861d-0242ac120002",
    "name": "Colombia"
}
```
### Representación Detallada
```
{
        "id": "1234",
        "name": "Colombia",
        "cities": [
            {
                "id": "12343",
                "name": "Bogota"
            }
        ],
        "restaurants": [
            {
                "id": "48a9ab90-1276-11ed-861d-0242ac120002",
                "name": "KO",
                "michelinStars": 2,
                "achievementDate": "1900-01-01"
            }
        ],
        "gastronomicCultures": []
}
```

## Restaurante
### Representación Básica
```
{
    "id": "48a9ab90-1276-11ed-861d-0242ac120002",
    "name": "KO",
    "michelinStars": 2,
    "achievementDate": "1900-01-01"
}
```
### Representación Detallada
```
{
    "id": "144602ac-1278-11ed-861d-0242ac120002",
    "name": "KO",
    "michelinStars": 2,
    "achievementDate": "1900-01-01",
    "city": {
        "name": "Bogota"
    },
    "country": {
        "name": "Colombia"
    },
    "gastronomicCultures": []
}
```

## Ciudad
### Representación Básica
```
{
    "id": "144602ac-1278-11ed-861d-0242ac120002",
    "name": "Bogota"
}
```
### Representación Detallada
```
{
	"id": "144602ac-1278-11ed-861d-0242ac120002",
	"name": "Bogota",
	"country": {
		"name": "Colombia"
	},
	"restaurants": [
		{
			"id": "48a9ab90-1276-11ed-861d-0242ac120002",
			"name": "KO",
			"michelinStars": 2,
			"achievementDate": "1900-01-01"
		}
	],
	"gastronomicCultures": []
}
```