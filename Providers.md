
Bem vindo à documentação dos providers, consulte os dados abaixo para aprender como utilziar a api da maneira correta.

## O que são os Providers?

Providers são em resumo os provedores dos links que você acessa para assistir um anime, 
é a partir dos providers que conseguimos pegar os links e dinponibiliza-los na api, cada provider possui uma maneira diferente de enviar a requisição.

## Como consumo um Provider específico?

você pode utilziar um provider específico passando como parâmetro da rota o valor "provider" seguido do nome do provider que deseja específicar à resposta, por exemplo ```/episode/naruto/1/1?provider=anime-fire```, neste exemplo a api buscará apenas por links no provider "anime-fire"

## Quais são as propriedades de cada provider?

Consulte a tabela abaixo para visualizar as propriedades de cada Provider

| Propriedade | Descrição | Tipo |
|--|--|--|
| name | Indica o nome do provider | string |
| slug | Indica o nome do provider no formato slug. | string |
| has_ads | Indica se o provider exibe anúncios nos resultados de pesquisa | boolean |
| is_embed | Indica se o provedor fornece links para arquivos de vídeo ou se disnpoinibiliza o link para um player própio/especial | boolean |

## Quais são os providers?

Atualmente a API conta com alguns providers, sendo eles:

| Provider | Acesso | Convencional |
|--|--|--|
| SuperFlix | [https://superflixapi.dev/](https://superflixapi.dev/) | ❌ |
| AnimeFire | [https://animefire.plus/](https://animefire.plus/) | ✅ |
| AnimesOnlineCC | [https://animesonlinecc.to/](https://animesonlinecc.to/) | ✅ |

> Consulte a documentação para entender como consumir os providers não convencionais!

## Quais as Regras dos providers?

Para entender sobre a funcionalidade e regras dos providers que se diferem dos demais, consulte a tabela abaixo:

| Provider Não Convencial | Como Utilizar |
|:-|:-|
| SuperFlix | Este é o provedor com mais links online, sendo assim, é sempre mais provavél que você vá encontrar resultados nele, porém, a pesquisa neste provedor é feita de uma maneira diferente dos demais, ao consultar a rota de listagem de episódios, você deve substituir o slug do anime pelo id do mesmo no IMBD, por exemplo: ```/episode/:imbd-id/:temporada/:numero-episodio```, você pode obter o id no IMBD do anime apenas acessando a página do anime no IMDB. |