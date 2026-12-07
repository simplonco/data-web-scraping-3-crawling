---
title: "Web Scraping 3 - Crawling"
description: "Apprends à crawler : récupère les liens d'une page, scrape chacune des pages liées et rassemble les résultats dans un DataFrame."
show_toc: true
---

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Web Scraping 2 - Scraper plusieurs pages"](https://simplonco.github.io/data-web-scraping-2-scraper-plusieurs-pages/)

Pour bien comprendre, exécute dans un notebook l'ensemble des blocs de code de cette ressource.
{:.alert-info}

## Introduction : qu'est-ce que le crawling ?

Le crawling consiste à parcourir (en la "scrapant") une page web pour en recueillir les liens qu'elle contient, puis aller scraper l'ensemble de ces liens. Nous pourrions continuer ce crawling en allant ensuite dans l'ensemble des liens contenus dans les pages référencées, etc...

## Les grandes étapes

Le crawling s'effectue donc en deux étapes principales :

1. Tout d'abord il faut faire du scraping sur une première page, et stocker les liens (URL) qui nous intéressent ;
2. Ensuite, il faudra faire du scraping sur tous ces liens, et stocker les résultats.

La difficulté sera de bien stocker tous les éléments intermédiaires (comme les URL par exemple, et les différents codes HTML ou "soupes"). Il n'y a pas de règles officielles pour cela. Certains préféreront les dictionnaires imbriqués (le format JSON), d'autres une vision tabulaire (avec des DataFrames). Utilise la méthode avec laquelle tu es le plus à l'aise. Nous allons ici montrer un exemple en utilisant des DataFrames.

## Application technique

Prenons un exemple : nous souhaitons connaître la durée moyenne des films de Christopher Nolan. Pour cela nous allons récupérer [la liste des films de ce réalisateur](https://www.allocine.fr/personne/fichepersonne-30367/filmographie/), puis pour chacun des films nous irons sur la page correspondante pour obtenir la durée du film. À la fin, nous pourrons calculer la moyenne.

### Récupération des URL

Nous allons récupérer le code HTML de l'encadré correspondant aux films dont Christopher Nolan est réalisateur. Pour cela nous allons requêter la page Allociné, puis nous allons chercher le bloc correspondant à ces films. En effet nous voulons éviter de récupérer tous les autres liens présents dans cette page (qui pointent vers la page d'accueil, vers les contacts, etc...).

![](images/code-source-allocine.png)

```python
from bs4 import BeautifulSoup
import requests
import pandas as pd
url = "https://www.allocine.fr/personne/fichepersonne-30367/filmographie/"
html = requests.get(url)
soup = BeautifulSoup(html.text, 'html.parser')
# Nous filtrons maintenant uniquement sur les films dont l'artiste est le réalisateur :
soup_director = soup.find('div', {"class" : "gd-col-left"})
# Puis nous cherchons tous les liens contenus dans cet encadré :
links = soup_director.find_all('a')
```

Si Allociné te répond `<Response [403]>` (accès refusé), `soup_director` vaut `None` et la dernière ligne provoque une erreur. Identifie-toi alors comme un navigateur avec un `User-Agent`, comme dans la ressource [Web Scraping 1 - Introduction](https://simplonco.github.io/data-web-scraping-1-introduction/).
{:.alert-warning}

Prenons le premier lien :

```python
print(links[0])
```

Sortie :

```text
<a class="responsive-table-link blue-link" href="/film/fichefilm_gen_cfilm=296168.html" title="Oppenheimer">Oppenheimer</a>
```

Cela correspond bien au premier film. Les "soupes" peuvent être facilement appelées :

```python
print(links[0]["href"])
# /film/fichefilm_gen_cfilm=296168.html
print(links[0]["title"])
# Oppenheimer
```

Nous allons pouvoir les stocker dans un DataFrame :

```python
df_url = pd.DataFrame({"title" : [i["title"] for i in links],
              "href" : [i["href"] for i in links]})
print(df_url)
```

Sortie (extrait) :

| title | href |
| ----- | ---- |
| Oppenheimer | /film/fichefilm_gen_cfilm=296168.html |
| Tenet | /film/fichefilm_gen_cfilm=251315.html |
| Untitled Howard Hughes Biopic | /film/fichefilm_gen_cfilm=190437.html |

### Scraping de niveau 2 : durée pour un premier film

Nous allons maintenant devoir collecter les informations de chacun des liens du DataFrame.  
Nous nous apercevons que Allociné renseigne des liens "courts" : il n'y a pas le début de l'URL, nous devrons les compléter.

Essayons sur un seul film (le second : Tenet). Nous créons un script pour récupérer le contenu depuis un lien "court".

```python
url = "https://www.allocine.fr" + "/film/fichefilm_gen_cfilm=251315.html"
html = requests.get(url)
soup = BeautifulSoup(html.text, 'html.parser')
detail = soup.find("div", {"class" : "meta-body-item meta-body-info"})
print(detail)
```

Nous obtenons cela :

```text
<div class="meta-body-item meta-body-info">
<span class="ACrL2ZACrpbG0vYWdlbmRhL3NlbS0yMDIwLTA4LTI2Lw== date blue-link">
26 août 2020
</span>
<strong>
en salle
</strong>
<span class="spacer">/</span>
2h 30min
<span class="spacer">/</span>
<span class="ACrL2ZACrpbG1zL2dlbnJlLTEzMDI1Lw==">Action</span>,
<span class="ACrL2ZACrpbG1zL2dlbnJlLTEzMDIxLw==">Science fiction</span>
</div>
```

Nous avons un problème, la durée (2h 30min) n'est pas dans une balise spécifique. Nous allons passer par du RegEx pour l'extraire.

```python
import re
print(re.findall(r"(\d+)(h )(\d+)(min)", str(detail)))
# [('2', 'h ', '30', 'min')]
```

Écris toujours tes expressions régulières dans une chaîne brute, préfixée par `r` (`r"(\d+)"`). Sans le `r`, Python interprète lui-même les `\` et affiche un avertissement `SyntaxWarning: invalid escape sequence '\d'`.
{:.alert-warning}

Cela semble correct. Nous pouvons maintenant convertir en minutes la durée du film :

```python
regex_output = re.findall(r"(\d+)(h )(\d+)(min)", str(detail))
regex_output = regex_output[0]
print(int(regex_output[0]) * 60 + int(regex_output[2]))
# 150
```

Et enfin mettons tout cela dans une fonction :

```python
def crawl(url_short):
    url = "https://www.allocine.fr" + url_short
    html = requests.get(url)
    soup = BeautifulSoup(html.text, 'html.parser')
    detail = soup.find("div", {"class" : "meta-body-item meta-body-info"})
    regex_output = re.findall(r"(\d+)(h )(\d+)(min)", str(detail))[0]
    return int(regex_output[0]) * 60 + int(regex_output[2])
```

Utilisons cette fonction sur Tenet :

```python
print(crawl("/film/fichefilm_gen_cfilm=251315.html"))
# 150
```

Parfait, ça fonctionne !

Essayons sur le premier film :

```python
print(crawl("/film/fichefilm_gen_cfilm=244186.html"))
```

Aaaaaarg, une erreur ! En effet, ce film n'est pas encore sorti au cinéma, et n'a donc pas de "durée", le RegEx ne peut pas le trouver. Utilisons alors la gestion des exceptions.

```python
def crawl(url_short):
    url = "https://www.allocine.fr" + url_short
    html = requests.get(url)
    soup = BeautifulSoup(html.text, 'html.parser')
    detail = soup.find("div", {"class" : "meta-body-item meta-body-info"})
    try:
        regex_output = re.findall(r"(\d+)(h )(\d+)(min)", str(detail))[0]
        return int(regex_output[0]) * 60 + int(regex_output[2])
    except:
        pass
```

### Application à l'ensemble des films de la liste

Il n'y a plus qu'à appliquer avec `apply` puis de calculer la moyenne :

```python
df_url["duration_min"] = df_url["href"].apply(crawl)
print(df_url["duration_min"].mean())
# 136.9090909090909
```

Les films de Christopher Nolan font en moyenne 137 minutes, soit plus de 2h.

## Challenge

Essaye de calculer l'âge moyen des acteurs et actrices dans le film Interstellar.

Essaye d'abord de résoudre toi-même le challenge. Si tu es vraiment bloqué·e, ouvre les indices ci-dessous.

<details markdown="1">
<summary>Indice Regex</summary>

Sur les fiches acteurs, tu trouveras la date de naissance. Cette date de naissance s'affiche sous la forme `4 novembre 1969`. Pour l'isoler en RegEx, il faut donc trouver un pattern. Par exemple 1 ou 2 nombres, puis un mot (le mois) puis 4 nombres.

- Tu peux isoler les nombres grâce à `(\d+)`
- Tu peux isoler les mots grâce à `( \w+ )` (les espaces sont volontaires pour indiquer à RegEx qu'il y a des espaces)

</details>

<details markdown="1">
<summary>Indice Métier</summary>

Dans les fiches acteurs, tu as la date de naissance de l'acteur. Tu peux donc calculer l'âge qu'il a aujourd'hui. Mais évidemment, ça n'a pas d'intérêt. L'intérêt métier est de connaître l'âge moyen des acteurs au moment du film. Tu n'as pas d'information sur le tournage, mais tu as la date de sortie du film : 2014. Tu peux donc calculer leur âge en 2014.

Si on voulait être totalement automatisé, il faudrait faire du scraping sur la date de sortie. Mais ce n'est pas le but de cette ressource.

</details>

## Conclusion

Il est possible de faire beaucoup de choses avec le scraping et le crawling. Mais cela doit rester une méthode de "dépannage". La plupart des sites proposent des API afin de requêter la bonne information. Mais les API ne proposent pas forcément toutes les informations que nous souhaiterions. Le scraping prend alors tout son sens.

---

[Voir la solution](solution){:.alert-info}
