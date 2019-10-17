# Video prototype
This is what the simplest version looks like of the video prototype. How this works is with 
![](https://i.gyazo.com/a0709ab439210cd67698d4b670b485ab.gif)
![a0709ab439210cd67698d4b670b485ab](https://user-images.githubusercontent.com/8048514/67019070-62b58980-f0fc-11e9-82fc-b9b67feade4e.gif)


# Routing
![](https://i.gyazo.com/6844aa22954412ba7dd7b4b7d49175c5.gif)

# SPARQLY
- Title
- Place name
- Description
- Image source


```
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX dc: <http://purl.org/dc/elements/1.1/>
  PREFIX dct: <http://purl.org/dc/terms/>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX edm: <http://www.europeana.eu/schemas/edm/>
  PREFIX foaf: <http://xmlns.com/foaf/0.1/>
  SELECT ?cho ?title ?placeName ?description ?imageLink WHERE {
    <https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place . #Ind0
    ?place skos:prefLabel ?placeName .
      
    <https://hdl.handle.net/20.500.11840/termmaster16239> skos:narrower* ?cat . # Strijd en oorlog
    # ?cat skos:prefLabel ?catLabel .
    ?cho dct:spatial ?place ;
    dc:type ?type ;
    edm:isShownBy ?imageLink ;
    dc:description ?description ;
    dc:title ?title .
    # FILTER langMatches(lang(?title), "ned")
  }
  LIMIT 30
```