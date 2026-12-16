# Prameny české kuchyně

Cílem tohoto projektu je vytvoření textových verzí starých kuchařských knih
vydaných především v Českých zemích, bez ohledu na jejich jazyk. Primárním
sledovaným obdobím je první polovina 19. století. 

## Technologie 

Každá kniha se nachází v podsložce adresáře `books`. Základní souborová struktura každé knihy je následující:

```
rok_autor_nazev/
.. Makefile
.. config.yml
.. book.bib
.. pages/
.. .. nazev_001.md
```

Tuto strukturu vytvoříme příkazem [pck](https://github.com/prameny-ceske-kuchyne/pck-cli)

```bash 
$ pck init <url-knihy-v-cdk>
```

## Formát souboru pro jednotlivé strany

    ---
    url: <zdrojová strana v cdk>
    --- 
    # Název oddílu
    ## Název receptu
    
    ```cs
    Text receptu ve formátu cooklang v češtině
    ```

    Poznámky v češtině

    ```en
    Anglický překlad ve formátu cooklang
    ```

    Poznámky v angličtině

## Knihy ke zpracování:

- [Pražská kuchařka, aneb, Co strogiti dnes?](https://www.digitalniknihovna.cz/nkp/uuid/uuid:e4f91260-ffee-11dc-ab4f-000d606f5dc6) 
- [Wyborná Pražská kuchařská kniha](https://ceskadigitalniknihovna.cz/uuid/uuid:d0a14890-1b74-11dd-ad30-000d606f5dc6?source=nkp)
- [Nowá wýborná Knižka Kuchařská](https://www.digitalniknihovna.cz/mjh/uuid/uuid:eb9631e4-a93a-4882-a3d0-6df37f6e6fe0)

