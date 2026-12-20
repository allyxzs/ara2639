# ARA 2639 — Landscape Guide · Snow: detailed usage guide

## English

### What this agent is for
ARA 2639 is a local-first, trilingual (EN/PT/ES) earth & climate agent page themed on **Snow** and voiced as a **Landscape Guide**. A guide leading people through a snowy landscape answers practical questions at every stop: How cold will the group feel on that open plateau? Is the snowpack deep and wet enough to slow us, soak boots, or feed the stream we must cross? This page turns those judgements into shared numbers — wind chill for comfort and safety briefings, snow water equivalent for how much water the landscape is holding — so a group can decide together, in any of three languages. It runs entirely in your browser from a single `index.html`, with no account, tracking or network call, ready at a trailhead with no signal.

### Opening the page
Open the published GitHub Pages site, or download the repository and open `index.html` in any modern browser. No build step or install. Switch language (EN / PT / ES) in the header to match your group; the choice is stored locally and every label, hint and result is translated, so briefings can be given directly from the screen.

### The tools, one by one
1. **Wind chill estimator.** Enter air temperature (°C) and wind speed (km/h) expected at the most exposed point of the walk. The felt temperature and risk band set the briefing: who needs an extra layer before leaving the forest, where the group will stop for photos (shelter, not the summit), and how long exposed stops can last.
2. **Snow water equivalent (SWE).** Enter snow depth (cm) and density along the route. The millimetres of liquid water explain what feet feel: deep light powder is tiring but dry; shallower wet snow soaks boots, hides ice and swells crossings by afternoon.
3. **Guided checks.** Prompts walk the guide through group questions — anyone with cold hands already? Anyone in cotton? — turning calculator output into a headcount of real people before moving on.

### A recommended workflow
- **Evening before:** run the forecast wind and temperature for the highest point; message the group a clothing list based on felt temperature, not the village forecast.
- **Trailhead:** re-check with observed conditions; adjust route length if felt temperature dropped a band.
- **On route:** at each terrain change (forest to plateau, shade to sun), re-estimate and narrate what changed and why.
- **At crossings:** use SWE and the day's warming to judge whether a snow bridge or stream will be worse on the return; cross early or reroute.
- **Debrief:** ask the group which stop felt coldest and compare with the numbers; people remember landscapes they can explain.

### Guiding honestly
Numbers support judgement; they never replace it. Wind chill assumes exposed skin and a walking pace — a resting, tired or wet participant cools faster. SWE from one probe does not describe a whole slope. Always pair this page with an official forecast, local knowledge and your own training; it is not avalanche advice or a rescue tool.

### Your data
Inputs and language stay in local browser storage; nothing is uploaded, and no participant data is collected.

### Troubleshooting
- *Wind in m/s?* Multiply by 3.6 for km/h.
- *Group feels colder than the estimate:* check for wet clothing, fatigue and stops in wind — all raise real heat loss.
- *Felt temperature equals air temperature:* normal in calm or warm air.

### Verifying the project
Run `node tests/run.mjs` (Node 20); tests check trilingual strings, snow tools and the banner reference.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 2639 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), com tema **Neve** e voz de **Guia de Paisagens**. Um guia conduzindo pessoas por uma paisagem nevada responde perguntas práticas a cada parada: quanto frio o grupo sentirá naquele planalto aberto? O manto está profundo e úmido o bastante para nos atrasar, encharcar botas ou alimentar o riacho que precisamos cruzar? Esta página transforma esses julgamentos em números compartilhados — sensação térmica pelo vento para briefings de conforto e segurança, equivalente em água da neve para quanta água a paisagem guarda — para o grupo decidir junto, em qualquer um dos três idiomas. Roda inteiramente no navegador a partir de um único `index.html`, sem conta, rastreamento ou rede, pronto no início da trilha sem sinal.

### Abrindo a página
Abra o site publicado no GitHub Pages ou baixe o repositório e abra `index.html` em qualquer navegador moderno. Sem build ou instalação. Troque o idioma (EN / PT / ES) no cabeçalho para combinar com o grupo; a escolha fica guardada localmente e cada rótulo, dica e resultado é traduzido, para briefings direto da tela.

### As ferramentas, uma a uma
1. **Estimador de sensação térmica pelo vento.** Informe temperatura do ar (°C) e vento (km/h) esperados no ponto mais exposto da caminhada. A temperatura sentida e a faixa de risco definem o briefing: quem precisa de uma camada extra antes de sair da floresta, onde o grupo parará para fotos (abrigo, não o cume) e quanto podem durar paradas expostas.
2. **Equivalente em água da neve (SWE).** Informe profundidade (cm) e densidade ao longo da rota. Os milímetros de água líquida explicam o que os pés sentem: neve profunda e fofa cansa, mas é seca; neve rasa e úmida encharca botas, esconde gelo e engrossa travessias à tarde.
3. **Verificações guiadas.** Perguntas conduzem o guia pelo grupo — alguém já com as mãos frias? Alguém de algodão? — transformando a saída da calculadora numa contagem de pessoas reais antes de seguir.

### Fluxo recomendado
- **Na véspera:** rode vento e temperatura previstos para o ponto mais alto; envie ao grupo uma lista de roupas baseada na temperatura sentida, não na previsão da vila.
- **Início da trilha:** confira com as condições observadas; ajuste a rota se a sensação térmica caiu de faixa.
- **Na rota:** a cada mudança de terreno (floresta para planalto, sombra para sol), reestime e narre o que mudou e por quê.
- **Nas travessias:** use o SWE e o aquecimento do dia para julgar se ponte de neve ou riacho piorará na volta; cruze cedo ou mude a rota.
- **Fechamento:** pergunte qual parada pareceu mais fria e compare com os números; pessoas lembram paisagens que conseguem explicar.

### Guiando com honestidade
Números apoiam o julgamento; nunca o substituem. O wind chill supõe pele exposta e ritmo de caminhada — participante parado, cansado ou molhado esfria mais rápido. SWE de uma sondagem não descreve uma encosta inteira. Combine sempre com previsão oficial, conhecimento local e seu treinamento; não é orientação sobre avalanches nem ferramenta de resgate.

### Seus dados
Entradas e idioma ficam no armazenamento local; nada é enviado e nenhum dado de participantes é coletado.

### Solução de problemas
- *Vento em m/s?* Multiplique por 3,6 para km/h.
- *Grupo sente mais frio que a estimativa:* confira roupa molhada, fadiga e paradas no vento — tudo aumenta a perda real de calor.
- *Temperatura sentida igual à do ar:* normal com calma ou calor.

### Verificando o projeto
Execute `node tests/run.mjs` (Node 20); os testes conferem strings trilíngues, ferramentas de neve e o banner.

---

## Español

### Para qué sirve este agente
ARA 2639 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), con tema **Nieve** y voz de **Guía de Paisajes**. Un guía que conduce personas por un paisaje nevado responde preguntas prácticas en cada parada: ¿cuánto frío sentirá el grupo en esa meseta abierta? ¿El manto está profundo y húmedo como para retrasarnos, empapar botas o alimentar el arroyo que debemos cruzar? Esta página convierte esos juicios en números compartidos — sensación térmica por viento para briefings de confort y seguridad, equivalente en agua de la nieve para cuánta agua guarda el paisaje — para que el grupo decida junto, en cualquiera de los tres idiomas. Funciona por completo en el navegador desde un único `index.html`, sin cuenta, rastreo ni red, listo al inicio del sendero sin señal.

### Abrir la página
Abre el sitio publicado en GitHub Pages o descarga el repositorio y abre `index.html` en cualquier navegador moderno. Sin compilación ni instalación. Cambia el idioma (EN / PT / ES) en el encabezado según tu grupo; la elección se guarda localmente y cada etiqueta, ayuda y resultado está traducido, para briefings directamente desde la pantalla.

### Las herramientas, una a una
1. **Estimador de sensación térmica por viento.** Ingresa temperatura del aire (°C) y viento (km/h) esperados en el punto más expuesto de la caminata. La temperatura sentida y la banda de riesgo definen el briefing: quién necesita una capa extra antes de salir del bosque, dónde parará el grupo para fotos (al abrigo, no en la cumbre) y cuánto pueden durar las paradas expuestas.
2. **Equivalente en agua de la nieve (SWE).** Ingresa profundidad (cm) y densidad a lo largo de la ruta. Los milímetros de agua líquida explican lo que sienten los pies: la nieve profunda y suelta cansa pero es seca; la nieve somera y húmeda empapa botas, esconde hielo e hincha los cruces por la tarde.
3. **Comprobaciones guiadas.** Preguntas conducen al guía por el grupo — ¿alguien ya con las manos frías? ¿Alguien con algodón? — convirtiendo la salida de la calculadora en un recuento de personas reales antes de seguir.

### Flujo recomendado
- **La víspera:** ejecuta viento y temperatura previstos para el punto más alto; envía al grupo una lista de ropa basada en la temperatura sentida, no en el pronóstico del pueblo.
- **Inicio del sendero:** revisa con las condiciones observadas; ajusta la ruta si la sensación térmica bajó de banda.
- **En ruta:** en cada cambio de terreno (bosque a meseta, sombra a sol), reestima y narra qué cambió y por qué.
- **En los cruces:** usa el SWE y el calentamiento del día para juzgar si un puente de nieve o arroyo empeorará al regreso; cruza temprano o cambia la ruta.
- **Cierre:** pregunta qué parada se sintió más fría y compárala con los números; la gente recuerda paisajes que puede explicar.

### Guiar con honestidad
Los números apoyan el juicio; nunca lo sustituyen. El wind chill supone piel expuesta y ritmo de caminata: un participante parado, cansado o mojado se enfría más rápido. El SWE de una sonda no describe una ladera entera. Combínalo siempre con pronóstico oficial, conocimiento local y tu formación; no es orientación sobre avalanchas ni herramienta de rescate.

### Tus datos
Las entradas y el idioma quedan en el almacenamiento local; nada se sube y no se recogen datos de participantes.

### Solución de problemas
- *¿Viento en m/s?* Multiplica por 3,6 para km/h.
- *El grupo siente más frío que la estimación:* revisa ropa mojada, fatiga y paradas al viento: todo aumenta la pérdida real de calor.
- *Temperatura sentida igual a la del aire:* normal con calma o calor.

### Verificar el proyecto
Ejecuta `node tests/run.mjs` (Node 20); las pruebas comprueban cadenas trilingües, herramientas de nieve y el banner.
