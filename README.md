# Space Project

Galeria de fotos do espaço com Django e interface baseada no Alura Space. O projeto renderiza uma página inicial e uma página de imagem por meio de templates.

## Tecnologias

Python, Django 5.0.7, HTML, CSS e JavaScript. As dependências estão em requirements.txt.

## Estrutura

A pasta galeria contém as views e rotas; templates/galeria reúne os templates; static contém os recursos estáticos; setup concentra a configuração do Django. As views atualmente renderizam templates sem dados dinâmicos.

## Execução local

Crie um ambiente virtual Python e instale as dependências de `requirements.txt`. Defina `SECRET_KEY` no ambiente ou em um arquivo `.env` na raiz. Depois, execute `python manage.py runserver` a partir da raiz e acesse o endereço informado pelo servidor.
