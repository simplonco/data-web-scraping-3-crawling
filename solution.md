---
title: "Web Scraping 3 - Crawling - Solution"
description: "Apprends à crawler : récupère les liens d'une page, scrape chacune des pages liées et rassemble les résultats dans un DataFrame."
show_toc: true
parent: "Web Scraping 3 - Crawling"
---

Voici un exemple de solution au challenge. Ce n'est pas la seule possible : si tu obtiens un âge moyen proche, ton code est tout aussi valable ! Allociné modifie régulièrement ses pages : il faudra peut-être adapter les balises et les classes en inspectant les pages toi-même.

On suit les mêmes étapes que dans la ressource : récupérer les liens des fiches des acteurs, puis scraper chaque fiche.

## 1. Récupérer les liens vers les fiches des acteurs

La page du casting d'Interstellar liste les acteurs et actrices dans une section de classe `casting-actor`.

```python
from bs4 import BeautifulSoup
import requests
import pandas as pd
import re

navigator = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1)'

url = "https://www.allocine.fr/film/fichefilm-114782/casting/"
html = requests.get(url, headers={'User-Agent': navigator})
soup = BeautifulSoup(html.text, 'html.parser')
soup_actors = soup.find('section', {"class" : "section casting-actor"})
links = soup_actors.find_all('a')
print(links[0])
# <a class="meta-title-link" href="/personne/fichepersonne_gen_cpersonne=19334.html">Matthew McConaughey</a>
```

Contrairement aux liens des films, ces liens n'ont pas d'attribut `title` : le nom de l'acteur est le texte du lien, qu'on récupère avec `get_text()`.

```python
df = pd.DataFrame({"actor" : [i.get_text() for i in links],
                   "href" : [i["href"] for i in links]})
print(df.head())
```

Sortie :

```text
                 actor                                             href
0  Matthew McConaughey  /personne/fichepersonne_gen_cpersonne=19334.html
1        Anne Hathaway  /personne/fichepersonne_gen_cpersonne=65719.html
...
```

## 2. Trouver l'année de naissance sur une fiche

On teste d'abord sur la fiche de Matthew McConaughey. La date de naissance est dans le bloc de classe `meta-body`, sous la forme `4 novembre 1969` : un nombre, un mot, un nombre.

```python
url = "https://www.allocine.fr" + "/personne/fichepersonne_gen_cpersonne=19334.html"
html = requests.get(url, headers={'User-Agent': navigator})
soup = BeautifulSoup(html.text, 'html.parser')
detail = soup.find("div", {"class" : "meta-body"})

regex_output = re.findall(r"(\d+)( \w+ )(\d+)", str(detail))[0]
print(regex_output)
# ('4', ' novembre ', '1969')
print(int(regex_output[2]))
# 1969
```

Le troisième groupe de l'expression régulière est l'année.

## 3. Mettre tout cela dans une fonction

Comme dans la ressource, certaines fiches n'ont pas de date de naissance : on gère l'exception pour ne pas tout arrêter.

```python
def crawl(url_short):
    url = "https://www.allocine.fr" + url_short
    html = requests.get(url, headers={'User-Agent': navigator})
    soup = BeautifulSoup(html.text, 'html.parser')
    detail = soup.find("div", {"class" : "meta-body"})
    try:
        regex_output = re.findall(r"(\d+)( \w+ )(\d+)", str(detail))[0]
        return int(regex_output[2])
    except:
        pass

print(crawl("/personne/fichepersonne_gen_cpersonne=65719.html"))
# 1982
```

## 4. Calculer l'âge moyen en 2014

```python
df["birth"] = df["href"].apply(crawl)
print(2014 - df["birth"].mean())
```

Les acteurs sans date de naissance ont la valeur `None` : `mean()` les ignore. Au moment de l'écriture de cette ressource, on obtenait environ **44 ans** d'âge moyen à la sortie du film.

On calcule l'âge avec l'année de naissance seulement : selon le mois de naissance, l'âge réel peut avoir un an de moins. Pour une moyenne, cette approximation suffit.
{:.alert-info}
