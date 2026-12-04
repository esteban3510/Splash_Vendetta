# Splash Vendetta · Diseño orientado a objetos de las mecánicas (Entrega 2)


## 1. Alcance y mecánicas elegidas

La guía pide diseñar, de forma individual, al menos tres objetos o mecánicas de la **primera escena** del videojuego. La primera escena es «El Refugio» (escena *El_Refugio* de Unity), el tutorial donde el jugador recoge la marcadora, dispara y elimina tres maniquíes.

El enemigo que patrulla y percibe al jugador (*EnemyFollow*, *EnemyCombat*) solo actúa en el Nivel 01: el propio código lo limita a la escena *Level_01*. Por eso no se cuenta entre las tres mecánicas; aparece únicamente como colaborador de *ProyectilPintura*, que le avisa de los disparos y le causa daño.


| Mecánica | Qué ocurre en el juego | Clases principales | Origen en el GDD |
|---|---|---|---|
| **1. Disparo de pintura** | El jugador apunta y dispara una bola de pintura que viaja, impacta y deja una mancha neón con luz | ControlDisparo, ProyectilPintura (colaboran GameManager, VidaJugador y MiraPersistente) | M3, M4 y sección 5 (objeto dinámico) |
| **2. Recoger la marcadora** | El jugador mira el arma sobre la mesa, pulsa E y la toma; desde ese momento puede disparar, incluso al cambiar de escena | RecogerArma, ControlDisparo, GameManager | M2 |
| **3. Eliminación de objetivos** | Tres maniquíes (algunos móviles) cuentan una sola vez al ser alcanzados; al completar el conteo se abre la salida | Objetivo, SistemaMision, ManiquiMovimiento, GameManager | M5 |

**Fuentes.** Los diagramas y el pseudocódigo se elaboraron leyendo directamente los 19 scripts de C# del proyecto (Anexo A) y parten del [GDD v1.1](https://github.com/esteban3510/Splash_Vendetta/blob/main/docs/GDD_Splash_Vendetta.md). Las clases, atributos y métodos que aparecen en los diagramas existen con esos nombres en el código del repositorio [https://github.com/esteban3510/Splash_Vendetta](https://github.com/esteban3510/Splash_Vendetta).


## 2. Razonamiento de la abstracción orientada a objetos


### 2.1 Del diseño del juego a las clases

Cada elemento del diseño se convirtió en una clase con una responsabilidad concreta. La pregunta guía fue: *¿qué cosa del juego tiene su propio estado y su propio comportamiento?*


| Elemento del diseño | Clase | Responsabilidad | Por qué es una clase aparte |
|---|---|---|---|
| La marcadora que dispara (M4) | ControlDisparo | Leer la entrada del jugador, apuntar con zoom, calcular la dirección y lanzar el proyectil | Separa *quién dispara* de *qué se dispara*: se puede cambiar el arma sin tocar el proyectil |
| La bola de pintura (objeto dinámico, sección 5 del GDD) | ProyectilPintura | Detectar el impacto, decidir qué golpeó, crear la mancha y la luz, y destruirse | Tiene ciclo de vida propio (nace, vuela, impacta, muere): es un objeto independiente creado desde un *prefab* |
| Lo que el juego recuerda entre escenas | GameManager | Guardar si el jugador tiene el arma, si el tutorial está completo y desde qué punto reaparece | Son datos que varias clases comparten y que deben sobrevivir al cambio de escena |
| Recoger la marcadora (M2) | RecogerArma | Detectar el arma, mostrar el aviso, recogerla y restaurar su estado al cargar una escena | Recoger y disparar evolucionan por separado; solo se comunican con *ActivarArma()* |
| El maniquí como blanco (M5) | Objetivo | Registrar que fue alcanzado, una sola vez | Encierra la regla «cuenta una sola vez» para que el proyectil no tenga que conocerla |
| La misión del tutorial (M5) | SistemaMision | Llevar el conteo, actualizar el texto, abrir la pared y marcar el tutorial como completado | Un único responsable del progreso, sin importar cuántos maniquíes existan |
| El movimiento del maniquí | ManiquiMovimiento | Desplazar el maniquí de lado a lado | Comportamiento independiente: se agrega solo a los maniquíes que deben moverse |


### 2.2 Decisiones de abstracción y su justificación

- **Una responsabilidad por clase (cohesión).** *ControlDisparo* apunta y lanza; *ProyectilPintura* impacta y deja huella; *SistemaMision* cuenta. Cuando una regla cambia (por ejemplo, el número de maniquíes), solo se toca una clase.
- **Encapsulamiento.** El estado delicado es privado: *yaImpacto*, *yaContado*, *objetivosCompletados*, *armaCercana*. Las demás clases solo ven operaciones: *Impacto()*, *ObjetivoCompletado()*, *ActivarArma()*. Los campos públicos son parámetros que se ajustan desde el Inspector de Unity (distancias, fuerza, colores, tiempos).
- **Composición de componentes en lugar de herencia profunda.** En Unity un objeto del juego se arma sumando componentes. El maniquí es un *GameObject* con *Objetivo* y *ManiquiMovimiento*; todas las clases extienden *MonoBehaviour* y no hay jerarquías propias.
- **Mensajes entre objetos («dile, no preguntes»).** El proyectil no sabe contar: le dice a *Objetivo* *Impacto()*, y este decide si cuenta. Lo mismo ocurre con *VidaEnemigo.RecibirDaño()*. Así cada objeto protege sus propias reglas.
- **Protección frente a repeticiones.** *yaImpacto* impide que un proyectil se procese dos veces y *yaContado* impide que un maniquí cuente dos veces; son el equivalente en el código de la regla de diseño «un mismo proyectil nunca cuenta dos veces».
- **Objeto dinámico creado desde un *prefab*.** *ControlDisparo* no conoce el comportamiento del impacto: solo instancia el prefab que lleva *ProyectilPintura*. Se puede cambiar el proyectil sin modificar al que dispara.
- **Estado compartido y persistente.** *GameManager* guarda *tieneArma*, *refugioCompletado* y *lastSpawnPoint* como datos estáticos y se marca como persistente entre escenas. *RecogerArma* y *SistemaMision* consultan ese estado al cargar una escena para restaurarse.
- **Reutilización.** *ProyectilPintura* trata igual a maniquíes y enemigos: busca el componente con *GetComponentInParent*. Por eso la misma bola de pintura sirve en «El Refugio» y en el Nivel 01.

## 3. Diagrama de clases UML

El diagrama muestra las siete clases de las tres mecánicas (azul) y los colaboradores cuyos miembros se usan (gris). Las clases del proyecto extienden *UnityEngine.MonoBehaviour*; esa generalización se indica con el estereotipo de cada cabecera. En la notación, **+** es público, **−** privado y el subrayado marca los miembros estáticos.


![Diagrama](img/diagrama_clases.png)

*Figura 1. Diagrama de clases UML de la primera escena (versión ampliable en docs/entrega2/img/diagrama_clases.png).*


### 3.1 Relaciones del diagrama y su evidencia en el código


| Origen | Destino | Tipo de relación | Evidencia en el código |
|---|---|---|---|
| RecogerArma | ControlDisparo | Asociación (campo *controlDisparo*, 1 a 1) | Campo público; invoca *controlDisparo.ActivarArma()* |
| RecogerArma | GameManager | Dependencia «usa» | Lee y escribe *GameManager.tieneArma* (estático) |
| ControlDisparo | GameManager | Dependencia «usa» | *GameManager.tieneArma* en *Start*, *Update*, *ActualizarZoom* y *ActivarArma* |
| ControlDisparo | ProyectilPintura | Dependencia «crea» | *Instantiate(prefabProyectil, …)*; el prefab incluye el componente |
| ControlDisparo | VidaJugador | Asociación (campo *vidaJugador*, 1 a 1) | *GetComponent<VidaJugador>()*; lee *estaMuerto* |
| ControlDisparo | MiraPersistente | Dependencia «busca» | *FindFirstObjectByType<MiraPersistente>()* para obtener la mira |
| ProyectilPintura | Objetivo | Dependencia «usa» | *GetComponentInParent<Objetivo>()* y *Impacto()* |
| ProyectilPintura | VidaEnemigo | Dependencia «usa» | *RecibirDaño(25f)* |
| ProyectilPintura | EnemyFollow | Dependencia «avisa» | *EscucharDisparo(posicionImpacto)* a cada enemigo de la escena |
| Objetivo | SistemaMision | Dependencia «notifica» | *FindFirstObjectByType<SistemaMision>().ObjetivoCompletado()* |
| SistemaMision | GameManager | Dependencia «usa» | Lee y escribe *GameManager.refugioCompletado* |
| GameObject «Maniquí» | Objetivo y ManiquiMovimiento | Composición de componentes (nota UML) | Los dos scripts se adjuntan al mismo objeto del juego |


## 4. Especificación de las mecánicas en pseudocódigo

**Convenciones.** Las estructuras de control van en mayúsculas (SI, SINO, PARA CADA, MIENTRAS); la flecha ← indica asignación; los nombres de clases, atributos y métodos son exactamente los del diagrama de clases. Δt es el tiempo transcurrido entre dos cuadros.


### 4.1 Mecánica 1 · Disparo de pintura


```text
CLASE ControlDisparo
  MÉTODO Update()
    SI vidaJugador existe Y vidaJugador.estaMuerto ENTONCES RETORNAR
    bloquear y ocultar el cursor
    IntentarInicializarMira()
    SI GameManager.tieneArma Y NO armaInicializada ENTONCES
      ActivarArma(); armaInicializada ← verdadero
    ActualizarZoom()
    SI NO puedeDisparar ENTONCES RETORNAR
    SI el jugador pulsa el botón izquierdo del ratón ENTONCES DispararCapsula()

  MÉTODO ActualizarZoom()
    SI camara es nula ENTONCES RETORNAR
    estaApuntando ← GameManager.tieneArma Y botón derecho mantenido
    fovObjetivo ← (estaApuntando ? fovApuntando : fovNormal)
    camara.fieldOfView ← interpolar(camara.fieldOfView, fovObjetivo, velocidadZoom × Δt)

  MÉTODO DispararCapsula()
    SI falta prefabProyectil, puntoDisparo o camara ENTONCES advertir y RETORNAR
    rayo ← camara.ViewportPointToRay(centro de la pantalla)
    SI Physics.Raycast(rayo, 1000) golpea algo ENTONCES puntoObjetivo ← punto golpeado
    SINO puntoObjetivo ← rayo.origen + rayo.dirección × 1000
    dirección ← normalizar(puntoObjetivo − puntoDisparo.posición)
    SI la dirección es casi nula ENTONCES RETORNAR
    bala ← Instantiate(prefabProyectil, puntoDisparo.posición, mirarHacia(dirección))
    SI bala tiene Rigidbody ENTONCES
      anular su velocidad; AddForce(dirección × fuerzaDisparo, impulso)
    PARA CADA collider del jugador HACER IgnoreCollision(bala, collider)
    SI audioDisparo existe ENTONCES reproducir su sonido
    AnimarMira()

  MÉTODO AnimarMira()
    SI crosshair existe Y está activo ENTONCES
      tamaño de la mira ← 80; programar ResetCrosshair() dentro de 0,05 s
  MÉTODO ResetCrosshair(): tamaño de la mira ← 40

CLASE ProyectilPintura
  MÉTODO OnCollisionEnter(collision)
    SI yaImpacto ENTONCES RETORNAR
    SI collision es del Player O su nombre contiene "Arma" o "Disparo" ENTONCES RETORNAR
    yaImpacto ← verdadero
    SI no hay puntos de contacto ENTONCES DestruirProyectil(); RETORNAR
    puntoImpacto, normalImpacto ← primer punto de contacto
    vidaEnemigo ← collision.GetComponentInParent<VidaEnemigo>()
    SI vidaEnemigo existe ENTONCES
      vidaEnemigo.RecibirDaño(25)
      CrearImpactoVisual(puntoImpacto, normalImpacto)
      DestruirProyectil(); RETORNAR
    objetivo ← collision.GetComponentInParent<Objetivo>()
    SI objetivo existe ENTONCES objetivo.Impacto()
    AvisarEnemigosDelDisparo(puntoImpacto)
    CrearImpactoVisual(puntoImpacto, normalImpacto)
    DestruirProyectil()

  MÉTODO AvisarEnemigosDelDisparo(posicionImpacto)
    PARA CADA EnemyFollow de la escena HACER enemigo.EscucharDisparo(posicionImpacto)

  MÉTODO CrearImpactoVisual(puntoImpacto, normalImpacto)
    SI decalPrefab es nulo ENTONCES RETORNAR
    decal ← Instantiate(decalPrefab, puntoImpacto + normalImpacto × 0,05, mirarHacia(−normalImpacto))
    girar el decal un ángulo aleatorio sobre su eje de profundidad
    color ← verde neón o naranja neón, con igual probabilidad
    luz ← nueva luz puntual en puntoImpacto + normalImpacto × 0,8
          (color, intensidadLuz, rangoLuz, sin sombras), hija del decal
    Destroy(decal, tiempoVidaDecal)

  MÉTODO DestruirProyectil(): Destroy(este objeto)
```


### 4.2 Mecánica 2 · Recoger la marcadora


```text
CLASE RecogerArma
  MÉTODO Start(): ComprobarEstadoArma()
  MÉTODO OnEnable(): suscribirse a SceneManager.sceneLoaded con AlCargarEscena
  MÉTODO OnDisable(): cancelar esa suscripción
  MÉTODO AlCargarEscena(escena, modo): ComprobarEstadoArma()

  MÉTODO ComprobarEstadoArma()
    SI GameManager.tieneArma ENTONCES
      armaMesa ← buscar el objeto "Mod_Arma_Mesa"; SI existe ENTONCES desactivarlo
      ActivarArmaVisual()
      SI textoRecoger existe ENTONCES ocultarlo
      SI controlDisparo existe ENTONCES controlDisparo.ActivarArma()

  MÉTODO Update()
    SI GameManager.tieneArma O textoRecoger es nulo ENTONCES RETORNAR
    DetectarArma()
    SI armaCercana existe ENTONCES
      mostrar textoRecoger
      SI el jugador pulsa E ENTONCES Recoger()
    SINO ocultar textoRecoger

  MÉTODO DetectarArma()
    SI Physics.Raycast(cámara.posición, cámara.adelante, distancia, capaArma) golpea ENTONCES
      armaCercana ← objeto golpeado
    SINO armaCercana ← nulo

  MÉTODO Recoger()
    GameManager.tieneArma ← verdadero
    SI armaEnMesa existe ENTONCES desactivarla SINO desactivar armaCercana
    ActivarArmaVisual()
    ocultar textoRecoger
    SI controlDisparo existe ENTONCES controlDisparo.ActivarArma()

  MÉTODO ActivarArmaVisual(): activar armaMano y manos (si existen)

CLASE ControlDisparo
  MÉTODO ActivarArma()
    GameManager.tieneArma ← verdadero; puedeDisparar ← verdadero; miraInicializada ← falso
    SI crosshair es nulo ENTONCES IntentarInicializarMira()
    SI crosshair existe ENTONCES activarlo y fijar su tamaño en 40 × 40

CLASE GameManager   (estado que sobrevive a los cambios de escena)
  ATRIBUTOS ESTÁTICOS: lastSpawnPoint ← ""; tieneArma ← falso; refugioCompletado ← falso
  MÉTODO Awake(): marcar este objeto como persistente entre escenas
```


### 4.3 Mecánica 3 · Eliminación de objetivos (maniquíes)


```text
CLASE Objetivo
  ATRIBUTO yaContado ← falso
  MÉTODO Impacto()
    SI yaContado ENTONCES RETORNAR
    yaContado ← verdadero
    sistema ← buscar el SistemaMision de la escena
    sistema.ObjetivoCompletado()

CLASE SistemaMision
  ATRIBUTOS objetivosTotales ← 3; objetivosCompletados ← 0
  MÉTODO Start()
    SI textoMision es nulo ENTONCES RETORNAR
    SI GameManager.refugioCompletado ENTONCES
      objetivosCompletados ← objetivosTotales
      ocultar textoMision
      SI paredBloqueo existe ENTONCES desactivarla
      RETORNAR
    ActualizarUI()

  MÉTODO ObjetivoCompletado()
    objetivosCompletados ← objetivosCompletados + 1
    ActualizarUI()
    SI objetivosCompletados ≥ objetivosTotales ENTONCES
      GameManager.refugioCompletado ← verdadero
      SI paredBloqueo existe ENTONCES desactivarla
      iniciar la corrutina MostrarMisionCompletada()

  MÉTODO ActualizarUI()
    SI textoMision es nulo ENTONCES RETORNAR
    textoMision.texto ← "BLANCOS ELIMINADOS:" + salto de línea + objetivosCompletados + " / " + objetivosTotales

  CORRUTINA MostrarMisionCompletada()
    SI textoMision es nulo ENTONCES terminar
    textoMision.texto ← "ENTRENAMIENTO COMPLETADO"
    esperar tiempoMostrarCompletado segundos
    SI textoMision sigue existiendo ENTONCES ocultarlo

  MÉTODO OnDestroy(): detener todas las corrutinas

CLASE ManiquiMovimiento
  MÉTODO Start(): posicionInicial ← posición actual del maniquí
  MÉTODO Update()   (en cada cuadro)
    desplazamiento ← seno(tiempo × velocidad) × distanciaMovimiento
    posición del maniquí ← posicionInicial + derecha del maniquí × desplazamiento

Disparo (desde la mecánica 1):
  ProyectilPintura.OnCollisionEnter → objetivo.Impacto()
```


## 5. Diagramas de secuencia

Cada diagrama sigue una mecánica completa, de izquierda a derecha por quien inicia la acción. Los participantes en gris son servicios del motor de Unity o clases del Nivel 01. Los marcos **alt**, **opt** y **loop** representan alternativas, acciones opcionales y repeticiones, y los números ordenan los mensajes.


### 5.1 Disparo de pintura

- **Mensajes 1 a 10:** el jugador hace clic izquierdo; *ControlDisparo* traza un rayo desde el centro de la pantalla, calcula la dirección, crea el proyectil, le aplica fuerza, evita que choque con el jugador, reproduce el sonido y anima la mira.
- **Mensajes 11 a 20:** cuando el motor detecta el choque, *ProyectilPintura* decide según lo que golpeó: lo ignora (jugador, arma), daña a un enemigo, o avisa a un *Objetivo* y a los enemigos. En todos los casos válidos crea la mancha con su luz y se destruye.

![Diagrama](img/secuencia_1_disparo.png)

*Figura 2. Diagrama de secuencia de la mecánica 1: disparo de pintura.*


### 5.2 Recoger la marcadora

- **Mensajes 1 a 13 (bucle de *Update*):** mientras no tenga el arma, *RecogerArma* lanza un rayo desde la cámara; si hay un arma cerca muestra el aviso y, al pulsar E, la recoge: actualiza *GameManager*, cambia el arma de la mesa por la de las manos y habilita el disparo en *ControlDisparo*.
- **Mensajes 14 a 19:** al cargar otra escena, *RecogerArma* consulta *GameManager* y, si el jugador ya tiene el arma, restaura su estado sin volver a recogerla.

![Diagrama](img/secuencia_2_recoger_arma.png)

*Figura 3. Diagrama de secuencia de la mecánica 2: recoger la marcadora.*


### 5.3 Eliminación de objetivos

- **Mensaje 1:** de forma independiente, cada cuadro *ManiquiMovimiento* desplaza al maniquí con un movimiento oscilante.
- **Mensajes 2 a 12:** cuando una bola de pintura alcanza un maniquí, *Objetivo* comprueba que no estaba contado y avisa a *SistemaMision*, que actualiza el contador. Al llegar al total marca el tutorial como completado en *GameManager*, abre la pared y muestra «ENTRENAMIENTO COMPLETADO».

![Diagrama](img/secuencia_3_objetivos.png)

*Figura 4. Diagrama de secuencia de la mecánica 3: eliminación de objetivos.*


## 6. Relación entre diagramas, código y gameplay

La tabla indica qué se ve en el videojuego, en qué parte de los diagramas se explica y qué clase y método del código lo produce. Sirve de guía para el video de sustentación y para el gameplay.


| Mecánica | Qué se ve en el juego | Diagrama de secuencia | Código en C# |
|---|---|---|---|
| 1. Disparo | Clic derecho: la vista se acerca. Clic izquierdo: sale la bola de pintura, suena el disparo y la mira crece un instante | Mensajes 1 a 10 | ControlDisparo.ActualizarZoom, DispararCapsula, AnimarMira |
| 1. Disparo | La bola cae ligeramente y, al chocar, deja una mancha neón con luz y desaparece | Mensajes 11 a 20 | ProyectilPintura.OnCollisionEnter, CrearImpactoVisual, DestruirProyectil |
| 1. Disparo | Al disparar contra una pared o un maniquí no se oye ni se ve al jugador golpearse a sí mismo | Mensajes 8 y 12 | IgnoreCollision en ControlDisparo; filtro de Player y Arma en ProyectilPintura |
| 2. Recoger | Al mirar el arma aparece «[E] Recoger»; al pulsar E el arma desaparece de la mesa y aparece en las manos | Mensajes 1 a 9 | RecogerArma.DetectarArma, Recoger, ActivarArmaVisual |
| 2. Recoger | Aparece la mira y ya se puede disparar. Al cruzar la puerta, el arma sigue en las manos y no reaparece en la mesa | Mensajes 10 a 19 | ControlDisparo.ActivarArma, GameManager.tieneArma, RecogerArma.ComprobarEstadoArma |
| 3. Objetivos | Algunos maniquíes se mueven de lado a lado | Mensaje 1 | ManiquiMovimiento.Update |
| 3. Objetivos | El contador pasa de 0/3 a 3/3; un mismo maniquí no suma dos veces | Mensajes 2 a 7 y 12 | Objetivo.Impacto (yaContado), SistemaMision.ObjetivoCompletado y ActualizarUI |
| 3. Objetivos | Al llegar a 3/3 aparece «ENTRENAMIENTO COMPLETADO» y se abre la salida | Mensajes 8 a 11 | SistemaMision.MostrarMisionCompletada, paredBloqueo, GameManager.refugioCompletado |


## 7. Revisión de calidad y oportunidades de mejora

Al contrastar el diseño con el código se identificaron aspectos que funcionan en el prototipo pero que conviene mejorar en una siguiente iteración. Se documentan para decidir con criterio técnico qué cambiar y cuándo.


| Aspecto observado | Dónde | Riesgo | Mejora propuesta |
|---|---|---|---|
| Estado global estático | GameManager (tieneArma, refugioCompletado, lastSpawnPoint) | Cualquier clase puede modificarlo; es difícil de probar de forma aislada | Un objeto de datos persistente (ScriptableObject) o un servicio que se entregue a quien lo necesite |
| Búsquedas en tiempo de ejecución | Objetivo.Impacto, ProyectilPintura.AvisarEnemigosDelDisparo, RecogerArma (Find) | Son costosas y se rompen si cambia un nombre | Referencia asignada en el Inspector o un registro de enemigos y misión |
| Decisiones por nombre de objeto | ProyectilPintura (nombres que contienen «Arma» o «Disparo») | Un cambio de nombre altera el comportamiento | Usar capas (Layers) o etiquetas (Tags) |
| Valor fijo de daño | ProyectilPintura (25) | No se puede ajustar sin editar el código | Hacerlo un campo configurable del proyectil o del arma |
| Acoplamiento a tipos concretos | ProyectilPintura conoce Objetivo, VidaEnemigo y EnemyFollow | Cada nuevo tipo de blanco obliga a cambiar el proyectil | Una interfaz común (por ejemplo, IImpactable) que implemente cada blanco: polimorfismo |
| Diseño frente a código | Reducir la velocidad al apuntar (GDD, M3) | El diseño la describe y el código no la aplica | Que ControlCamara consulte si el jugador está apuntando; o actualizar el diseño |

Ninguno de estos puntos impide que las mecánicas funcionen. Las dos primeras mejoras de la lista (interfaz común y capas) son las de mayor retorno y menor riesgo para un próximo sprint.


## Anexo A. Scripts del proyecto y su papel


| Script | Papel en el juego | Escena |
|---|---|---|
| ControlDisparo | **Mecánica 1.** Entrada, zoom, cálculo de dirección y lanzamiento del proyectil | Refugio y Nivel 01 |
| ProyectilPintura | **Mecánica 1.** Impacto, mancha, luz y avisos | Refugio y Nivel 01 |
| RecogerArma | **Mecánica 2.** Detectar y recoger la marcadora; restaurarla al cargar escena | Refugio |
| Objetivo | **Mecánica 3.** Blanco que cuenta una sola vez | Refugio |
| SistemaMision | **Mecánica 3.** Conteo, texto y apertura de la salida | Refugio |
| ManiquiMovimiento | **Mecánica 3.** Movimiento oscilante del maniquí | Refugio |
| GameManager | Estado global persistente entre escenas | Todas |
| VidaJugador | Vida del jugador, aviso de daño, derrota y reintentar | Todas |
| ControlCamara | Movimiento en primera persona, rotación con el ratón y agacharse | Todas |
| MiraPersistente | Mantiene la interfaz de la mira entre escenas | Todas |
| PlayerPersistente | Evita duplicar al jugador al cambiar de escena | Todas |
| PlayerSpawn | Coloca al jugador en el punto de aparición | Todas |
| Puerta | Cambio de escena al pulsar F cerca de la puerta | Todas |
| PantallaInicioUI | Panel de controles al iniciar (se cierra con Enter) | Refugio |
| EnemyFollow | Patrulla y percepción del enemigo (vista, pasos y disparos) | Nivel 01 |
| EnemyCombat | Combate a distancia del enemigo: apuntar, disparar y recargar | Nivel 01 |
| AtaqueEnemigo | Ataque cuerpo a cuerpo del enemigo | Nivel 01 |
| ProyectilEnemigo | Proyectil del enemigo y su daño al jugador | Nivel 01 |
| VidaEnemigo | Vida y muerte del enemigo | Nivel 01 |


## Referencias

Object Management Group. (2017). *Unified Modeling Language (UML), versión 2.5.1*. [https://www.omg.org/spec/UML/2.5.1/](https://www.omg.org/spec/UML/2.5.1/)

Unity Technologies. (s. f.). *MonoBehaviour* (Scripting API). [https://docs.unity3d.com/ScriptReference/MonoBehaviour.html](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)

Unity Technologies. (s. f.). *Instantiate* (Scripting API). [https://docs.unity3d.com/ScriptReference/Object.Instantiate.html](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html)

Benavides Arias, J. E. (2026). *Splash Vendetta · Biblia del juego (GDD) v1.1*. [https://github.com/esteban3510/Splash_Vendetta/blob/main/docs/GDD_Splash_Vendetta.md](https://github.com/esteban3510/Splash_Vendetta/blob/main/docs/GDD_Splash_Vendetta.md)

Servicio Nacional de Aprendizaje SENA. (2026). *Tarea Integradora 6: Definición de la estructura del código para el funcionamiento del videojuego* [Guía de aprendizaje].

