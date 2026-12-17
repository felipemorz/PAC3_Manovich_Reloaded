# Manovich Reloaded: descobrint la hibridació digital

**Autor:** Felipe Mora    
**Assignatura:** Cultura Digital    
**Grau:** Multimèdia    
**Universitat:** Universitat Oberta de Catalunya (UOC)    
**Curs:** 2026-2027  

---

## Introducció

En aquesta PAC s'analitzen dos casos d'hibridació de mitjans digitals a partir dels conceptes desenvolupats per Lev Manovich a *El software toma el mando*. L'objectiu és comprendre com el programari permet fusionar tècniques i funcionalitats de diferents mitjans i generar noves formes de representació.

Els casos escollits són HueForge i Meshy AI, dos programes relacionats amb el modelatge tridimensional. A través d'aquests exemples, es pretén analitzar les possibilitats creatives que ofereixen aquestes tecnologies i reflexionar sobre el paper del creador, l'automatització i l'autoria artística.

## Cas 1. HueForge: de la imatge digital a la pintura amb filaments

HueForge és un programari desenvolupat per Horn & Rhode LLC i comercialitzat des del juny de 2023, que transforma la informació dels píxels d'una imatge digital en un model tridimensional, fet que permet reproduir-la físicament mitjançant la superposició de filaments de diferents colors i gruixos (Horn & Rhode, 2023).  He escollit aquest cas d'hibridació perquè fa relativament poc que m'he endinsat en el món de la impressió 3D i m'interessa descobrir les possibilitats creatives que ofereix aquesta tecnologia.

Mitjançant la superposició de capes de filament de diferents colors i la creació de relleus, HueForge aconsegueix obtenir una varietat de tonalitats gràcies al gruix de les capes i a la capacitat de cada filament de transmetre la llum. D'aquesta manera, es pot reproduir la imatge desitjada amb una quantitat limitada de colors. 

HueForge utilitza el volum, una propietat característica del modelatge tridimensional, per generar diferents tonalitats cromàtiques, pròpies de la representació d'imatges. Per tant, no es limita a combinar dos mitjans, sinó que fusiona les seves tècniques i funcionalitats. Aquesta transformació es pot relacionar amb el concepte d'hibridació de Manovich, que explica com les tècniques de diferents mitjans, un cop traslladades a un entorn de programari compartit, poden interactuar i generar híbrids (Manovich, 2013).

Manovich també afirma que “Los híbridos pueden combinar y reconfigurar formatos de medios conocidos e interfaces de medios para ofrecer nuevos tipos de representación híbridas” (Manovich, 2013, cap. 3, apartat “Estrategias de hibridación”). En el cas de HueForge, aquesta nova forma de representació sorgeix de la fusió entre la imatge digital i el modelatge tridimensional, en què el volum deixa de tenir una funció exclusivament geomètrica i passa a intervenir en la representació del color.

Per analitzar el funcionament d'aquesta tècnica, he importat el model Sakura Landscape Hueforge (CajunMeemaw, 2026), disponible a MakerWorld, al programa Anycubic Slicer Next. Abans de laminar-lo, es poden observar els diferents relleus que formen el quadre. Un cop laminat, la visualització progressiva de les capes permet apreciar com la seva superposició construeix les formes i distribueix els colors necessaris per generar els degradats de la imatge final. 

<p align="center">
  <img src="hueforge_model.png" width="300" alt="Model abans del laminatge">
  <img src="hueforge__capes.png" width="300" alt="Superposició de capes">
  <img src="hueforge_laminatge.png" width="300" alt="Resultat final">
</p>

<p align="center">
  <em>Figures 1, 2 i 3. Model original, superposició de capes i previsualització final, respectivament.</em>
</p>

**Font:** captures pròpies realitzades amb Anycubic Slicer Next a partir del model *Sakura Landscape Hueforge* (CajunMeemaw, 2026).

Des del meu punt de vista, HueForge ofereix una manera diferent de reproduir una imatge convencional, sigui una fotografia, un dibuix o una pintura. Tot i que representa una innovació tecnològica, no considero que hagi de ser necessàriament una nova disciplina artística. De la mateixa manera que la impressió fotogràfica permet reproduir una imatge sobre paper, HueForge permet fer-ho mitjançant filaments i relleus. La innovació es troba, doncs, en la tècnica de reproducció i no necessàriament en la creació artística. 

Pel que fa a l'autoria, considero que existeix una diferència entre crear una imatge pròpia i reproduir-ne una d'existent mitjançant HueForge. En el segon cas, l'usuari actua com a intermediari en el procés de reproducció, però no com a autor de l'obra original. Podríem comparar-ho amb l'estampació d'una samarreta: la persona encarregada d'estampar un disseny que no ha creat aporta els seus coneixements tècnics i les eines necessàries per materialitzar-lo, però això no la converteix en l'autora del disseny. 


## Cas 2. Meshy AI: del llenguatge i la imatge al model tridimensional

Meshy AI és un programari d'intel·ligència artificial generativa, la primera versió del qual es va presentar l'octubre de 2023 (Hu, 2023). Permet crear models tridimensionals a partir d'imatges o descripcions textuals. He escollit aquest cas d'hibridació perquè m'interessa la possibilitat de generar figures personalitzades per imprimir en 3D sense necessitat de modelar-les manualment ni de tenir coneixements avançats de modelatge tridimensional. 

A partir d'una imatge bidimensional, Meshy AI interpreta les formes i les profunditats per generar els volums del model tridimensional. En el cas de les parts que no són visibles a la imatge original, la intel·ligència artificial genera automàticament una geometria que intenta mantenir la coherència amb la resta del model. Per tant, el resultat no és una reproducció exacta de la imatge, sinó una interpretació tridimensional. 

En un programa de modelatge tradicional com Blender, la imatge serveix com a referència visual i l'usuari té un control directe sobre la geometria que crea, tot i que el resultat depèn dels seus coneixements i habilitats. En canvi, amb Meshy AI, l'usuari delega gran part d'aquest procés a la intel·ligència artificial. La imatge deixa de ser una simple referència visual i es converteix en la informació a partir de la qual es genera automàticament la geometria tridimensional. Aquesta diferència es pot relacionar amb el concepte d'automatització de Manovich, que afirma que “En lugar de controlar cada detalle, el usuario especifica unos parámetros y unos controles y se limita a activar la herramienta” (Manovich, 2013, apartat “Adentrémonos en el Photoshop”). En el cas de Meshy AI, la hibridació es produeix quan la informació visual d'una imatge bidimensional es transforma automàticament en geometria tridimensional, integrant les funcionalitats de dos mitjans diferents. 

Per comprovar el funcionament de Meshy AI, he utilitzat una imatge d'una figura de Finn, Jake i BMO, personatges de la sèrie Hora d'aventures. El programari ha generat un model tridimensional en aproximadament un minut, amb un resultat força satisfactori i una bona fidelitat respecte a la imatge original. Tanmateix, la part posterior de la figura és una interpretació de la intel·ligència artificial, ja que només li he proporcionat una referència frontal. Finalment, no he pogut comprovar si el model és apte per a la impressió 3D, perquè la seva descàrrega requeria una subscripció de pagament. 

<p align="center">
  <img src="meshy_configuracio.png.png" width="300" alt="Configuració inicial de Meshy AI">
  <img src="meshy_resultat.png.png" width="300" alt="Vista frontal del model generat">
  <img src="meshy_posterior.png" width="300" alt="Vista posterior del model generat">
</p>

<p align="center">
  <em>Procés de generació del model tridimensional amb Meshy AI.
  Captures pròpies (2026). Imatge de referència publicada
  per JackRyuModels3D (s. d.) a Etsy.</em>
</p>

Des del meu punt de vista, Meshy AI és una arma de doble fil. D'una banda, facilita l'accés al modelatge tridimensional a persones que no disposen dels coneixements ni de les habilitats necessàries per crear els seus propis models. D'altra banda, aquesta facilitat implica delegar gran part del procés creatiu i tècnic a la intel·ligència artificial. A més, l'accés a determinades funcionalitats, com la descàrrega del model en el meu cas, està condicionat al pagament d'una subscripció. Considero que, en aquest cas concret, els recursos econòmics poden suplir la manca de talent o d'habilitats tècniques. 

Pel que fa a l'autoria, no considero que una persona que genera un model mitjançant Meshy AI pugui considerar-se la creadora de la figura, ja que ha delegat el procés de modelatge a la intel·ligència artificial. Si posteriorment imprimeix i pinta la figura, la seva intervenció aporta un valor creatiu al resultat final. Tanmateix, des del meu punt de vista, aquesta persona actuaria més com a col·laboradora de l'obra final que no pas com a creadora del model tridimensional. 


## Conclusions

L'anàlisi de HueForge i Meshy AI permet observar com la hibridació de mitjans i l'automatització del programari transformen els processos creatius i el paper de l'usuari. Tot i compartir l'àmbit de la impressió 3D, ambdues eines ofereixen possibilitats diferents i requereixen graus d'intervenció humana també diferents.

Des del meu punt de vista, aquesta evolució presenta una contradicció. D'una banda, facilita l'accés a la creació a persones que no disposen de coneixements especialitzats. D'altra banda, pot afavorir situacions que considero properes a l'intrusisme professional, en què l'ús d'una eina substitueix els coneixements i les habilitats propis d'una disciplina. Tanmateix, aquesta democratització també permet que més persones materialitzin les seves idees, independentment de la qualitat dels resultats. En última instància, és l'espectador qui, segons el seu criteri, valora el resultat.

Finalment, considero que, per valorar una obra de manera justa, el criteri principal hauria de ser la qualitat del resultat final, independentment de les eines utilitzades per crear-la. Podríem comparar-ho amb un moble artesanal i un de prefabricat d'IKEA. El segon pot ser més econòmic i fins i tot més atractiu visualment, però no necessàriament ofereix la mateixa qualitat o durabilitat. De la mateixa manera, les eines digitals poden facilitar l'obtenció de resultats atractius sense requerir grans coneixements tècnics, però això no garanteix que la qualitat sigui equivalent a la d'un treball elaborat per un professional. 


## Bibliografia i webgrafia

- CajunMeemaw. (2026, 30 de març). *Sakura Landscape Hueforge* [Model tridimensional]. MakerWorld.
  https://makerworld.com/es/models/2593513-sakura-landscape-hueforge

- Horn & Rhode. (2023a, 16 de juny). *HueForge is available for Purchase*. HueForge Devlog.
  https://devlog.thehueforge.com/p/hueforge-is-available-for-purchase

- Horn & Rhode. (2023b, 29 d'agost). *What is HueForge?*. HueForge.
  https://shop.thehueforge.com/blogs/news/what-is-hueforge

- Hu, E. Y. (2023, 19 d'octubre). *Meshy-1: Generate 3D Models with AI in Just a Minute*. Meshy.
  https://www.meshy.ai/blog/meshy-1-generate-3d-models-with-ai-in-just-a-minute

- JackRyuModels3D. (s. d.). *Adventure Time Finn Jake STL Figure | Cartoon 3D Printable Statue (Digital Download)* [Imatge del model tridimensional]. Etsy.
  https://www.etsy.com/de-en/listing/4537544978/adventure-time-finn-jake-stl-figure

- Manovich, L. (2013). *El software toma el mando* (Y. Garcia Porres, trad.). Editorial UOC.

## Ús de la intel·ligència artificial

Durant l'elaboració d'aquesta PAC he utilitzat ChatGPT (OpenAI) com a eina de suport per a la selecció dels casos d'hibridació, l'organització del treball, la cerca de fonts i la revisió lingüística dels textos.

Les opinions personals i les reflexions crítiques parteixen del meu propi criteri i de l'experimentació realitzada.

També he utilitzat Meshy AI per generar un model tridimensional a partir d'una imatge de referència, com a part de l'experimentació pràctica del segon cas d'hibridació.

## Llicència

[![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/deed.ca)

© 2026 Felipe Mora.

Els continguts originals d'aquest treball es distribueixen sota la llicència [Creative Commons Reconeixement-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.ca).

Les imatges, els models tridimensionals i altres materials de tercers queden exclosos d'aquesta llicència i estan subjectes als seus drets i condicions d'ús originals.
