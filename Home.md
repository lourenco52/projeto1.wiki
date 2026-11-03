# A sintaxe básica do Markdown

[Ir para a página extra](extra)

[Ir para a página Wiki](wiki)

[Listas](#listas) | [Imagens](#imagens) | [Código](#bloco-de-código) |

## Parágrafos

Acima está um cabeçalho de nivel 2.
fiz ENTAR na linha acima...

para cirar um paragrafo é uma linha em branco

## Listas

Existem listas ordenadas e listas não-ordenadas

### Listas Ordenadas

1. batatas
2. cebolas
1. ola
2. teste
3. ola
4. sal

### Listas não Ordenadas

* Bases de Dados
* Matemática
* Estatítica

+ STI
+ ADC
+ LESTI
+ LEEC

- ISE
- ESGHT
- ESEC

## Marcação "em linha"

_texto em itálico_ entre _ OU entre *asterisco* (*)

__Texto em negrito__ entre 2 __ ou dois **asteriscos** (**)

texto ``monoespaçado`` (`código`) entre UM ou DOIS acentos graves

texto ~~rasurado~~ entre 2 tils ~~

## Ligações

Para criar um link é preciso indicar o texto que vai aparecer e o LINK de ligação, desta forma:
`[texto](link)`

* [UALG](http://ww.ualg.pt)
* [Google search][google]

[google]:https://google.com

## Imagens

Imagens uma imagem é através de um ponto de exclamação ! antes do link

![markdown](linkimagem)

## Bloco de códego

```python
def soma(lista):
s = sum(lista)
return s
```

## Citações

> The Markdown Guide is a free and
> open-source reference guide that explains
> how to use Markdown, the simple and
> easy-to-use markup language you can
> use to format virtually any document.