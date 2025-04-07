
# Documentación del Sistema de Automatización para un controlador de liquidos en un laboratorio


## Índice
1. [Introducción y Objetivos](#introducción-y-objetivos)
2. [Diseño del Sistema](#diseño-del-sistema)
   - [Requisitos del Sistema](#requisitos-del-sistema)
   - [Restricciones de Diseño](#restricciones-de-diseño)

3. [Desarrollo e Implementación](#desarrollo-e-implementación)
   - [Implementación en CODESYS](#implementación-en-CODESYS)
   - [Diagrama de Actividades](#diagrama-de-actividades)
   - [Variables del Sistema](#variables-del-sistema)
   - [Programación LADDER](#programación-ladder)
   - [Interfaz HMI](#interfaz-hmi)
   - [Implementación en OpenPLC](#implementación-en-OpenPLC)
4. [Validación del Sistema](#validación-del-sistema)
   - [Pruebas de Simulación](#pruebas-de-simulación)
5. [Distribución de Roles y Actividades](#distribución-de-roles-y-actividades)
6. [Conclusiones](#conclusiones)
7. [Referencias](#referencias)

## Introducción y Objetivos

Se busca crear un sensor que detecte el nivel de un tanque para controlar que su nivel este en el rango adecuado a traves de avisos visuales sobre su nivel



### Objetivos específicos
- Automatizar el proceso de detección del nivel.
- Implementar una interfaz HMI para controlar el proceso.
- Desarrollar un sistema de monitoreo en tiempo real de estados, sensores y actuadores.

## Diseño del Sistema

### Requisitos del Sistema

Los principales requisitos del sistema son:

- **Automatización con PLC:** Control de nivel del liquido actual.
- **Control de operación:** Botones para simular la detección del liquido, .
- **Interfaz HMI:** Visualización de estados, y salidas del sistema.

### Restricciones de Diseño

### Requisitos del tanque

## Requisitos Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RF-01 | Control de nivel del liquido | Alta | Alta | Alto - Funcionalidad central del sistema |
| RF-01.1 | El sistema debe indicar visualmente en que estado se encuentra. | Alta | Alta - indicar visualmente el estado actual del sistema |
| RF-02 | Detectar errores si los niveles de liquido son imposibles | Alta | Alta | Alto - ejemplo detectar un estado alto de liquido sin detectar un nivel medio |


## Requisitos No Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RNF-01 | Tiempos de operación | Alta | Alta | Alto - Afecta calidad del producto |


## Desarrollo e Implementación

### Implementación en CODESYS


Entradas digitales (Inputs):

```plaintext
Input0 (BOOL): Sensor bajo.
Input1 (BOOL): Sensor medio.
Input2 (BOOL): Sensor alto.
```

Salidas digitales (Outputs):

```plaintext
Output0 (BOOL): Nivel vacio.
Output1 (BOOL): Nivel bajo.
Output2 (BOOL): Nivel medio o correcto.
Output3 (BOOL): Nivel alto.
Output4 (BOOL): Error. 
```



### Programación LADDER

La programación LADDER del sistema está organizada en las siguientes secciones principales:

1. Sección de definición de estados
* Rung 1: 


2.  Sección de Dispensación de Café Molido (Rungs 4-5)

* Rung 4: Timer DT2_MV que controla la apertura de la válvula de café molido (OUTPUT1)
* Rung 5: Timer DT3_WV para dispensación de agua caliente (OUTPUT2)

3. Sección de Mezclado (Rung 6)

* Timer DT4_MIXER que controla el tiempo de funcionamiento del agitador (OUTPUT3)

4. Sección de Dispensación y Contabilización (Rungs 7-9)

* Rung 7: Timer DT5_Cup para controlar el dispensador de vasos (OUTPUT4)
* Rung 8: Timer DT6_Cont para la dispensación del café preparado (OUTPUT5)
* Rung 9: Timer DT7_Dispose para finalizar el ciclo

5. Sección de Finalización y Conteo (Rungs 10-12)

* Rung 10: Timer DT8_F para controlar la secuencia final
* Rung 11: Contador CTU_1 para registrar la cantidad de cafés dispensados
* Rung 12: Enclavamiento de seguridad mediante INPUT1 y verificación de sensores

### Código
![image](https://github.com/user-attachments/assets/693193f2-88ba-48ea-b7e1-0bc6cd6f5853)

![image](https://github.com/user-attachments/assets/faa5d25d-a0e2-449c-8bce-5730ff7b1fdf)

![image](https://github.com/user-attachments/assets/3524167e-48fa-4046-b880-8c837dd9c7c9)

![image](https://github.com/user-attachments/assets/cb8a059d-1885-448a-b37b-8e8fb6877bf9)

![image](https://github.com/user-attachments/assets/7dffc7e8-3bde-49d1-8d87-2b08370f347f)

![image](https://github.com/user-attachments/assets/67563199-9967-4729-a83c-01ec59873596)

![image](https://github.com/user-attachments/assets/61a89a6b-5ee5-42d9-8eae-16321c63fc61)


![image](https://github.com/user-attachments/assets/1fe97bc4-4daf-467e-b91f-bbbad6b3e664)

![image](https://github.com/user-attachments/assets/398597f6-b382-4909-9652-5c19a1c81ca0)

![image](https://github.com/user-attachments/assets/9fc90dbe-678d-4d70-9612-d8f7840b77ce)

![image](https://github.com/user-attachments/assets/943b9be5-b918-4592-9cd8-1c3f04ccef29)

## Descripción del Flujo del Proceso

### Paso 1: Validación de Parámetros para el Proceso
- Inicializa el sistema con controles de START y STOP 
- Acepta dos parámetros de entrada (INPUT1, INPUT2)
- Conectado a un bloque IR1
- Múltiples salidas (OUTPUT0-OUTPUT6) para control del sistema
- Conexión Input5 disponible para parámetros adicionales

### Paso 2: Dispensar Café para Medición
- Controlado por botón de STOP e IR1
- Utiliza bloque temporizador DISP_CV con tiempo predefinido
- Incluye activación de temporizador (PT) e indicadores de tiempo transcurrido (ET)
- Salida del temporizador conectada a OUTPUT1, IR1, IR2 y señal de inicio

### Paso 3: Medir el Café
- Controlado por botón de STOP e IR2
- Utiliza bloque temporizador DPL_CV con tiempo predefinido
- Conectado a INPUT3, IR3 e IR2 para control de flujo del proceso

### Paso 4: Cerrar Válvula de Café y Abrir Válvula de Agua
- Controlado por botón de STOP e IR3
- Utiliza bloque temporizador DTI_WV
- Conectado a múltiples salidas e Input4
- Controla IR3, IR4 y salidas adicionales del sistema

### Paso 5: Cerrar Válvula de Agua
- Controlado por botón de STOP e IR4
- Utiliza bloque temporizador DTI_WV
- Conectado a IR4, IR5, Output1 y Output2

### Paso 6: Iniciar Mezclador
- Controlado por botón de STOP e IR5
- Utiliza bloque temporizador DT4_1_MIXER con tiempo predefinido de 74ms
- Conectado a OUTPUT3, IR5, IR6 y entradas adicionales

### Paso 7: Extender Cilindro para Vaso
- Controlado por botón de STOP e IR6
- Utiliza bloque temporizador DT5_Cup
- Controla el mecanismo de extensión del cilindro
- Conectado a múltiples salidas e IR7

### Paso 8: Contraer Cilindro
- Controlado por botón de STOP e IR7
- Utiliza bloque temporizador DT6_Cont con tiempo predefinido de 74ms
- Conectado a OUTPUT4, IR7 e IR8

### Paso 9: Dispensar Café Listo / Dispensador Automático de Vasos
- Controlado por botón de STOP e IR8
- Utiliza bloque temporizador DTI_Dispose
- Conectado a múltiples salidas para mecanismos de dispensación
- Maneja INPUT4, IR8, IR9 y entradas adicionales

### Paso 10: Finalizar Proceso
- Controlado por botón de STOP e IR9
- Utiliza bloque temporizador DT8_F con tiempo predefinido de 74ms
- Conectado a OUTPUT4, IR10 y señales de finalización del proceso

### Paso 11: Control CPU
- Unidad de control final con funcionalidad CTU (Contador Ascendente)
- Incluye funcionalidad de RESET
- Conectado al indicador CV (valor actual)
- Maneja el parámetro QUOTA y controla la operación general del sistema

## Configuración de Temporizadores
- Todos los temporizadores están configurados a una duración de 74ms según lo indicado por los bloques temporizadores de color naranja
- Cada temporizador tiene conexiones PT (tiempo predefinido) y ET (tiempo transcurrido) para un control preciso del proceso

## Controles del Sistema
- El botón de START activa la secuencia del proceso
- El botón de STOP está disponible en cada paso para detener el proceso si es necesario
- Múltiples entradas y salidas proporcionan puntos de interfaz para sensores y actuadores

## Notas del Programa
1. Cada paso se activa secuencialmente basado en la finalización del paso anterior
2. El programa sigue un flujo lineal claro desde la dispensación de café hasta la entrega del vaso
3. Los controles de seguridad están integrados en cada paso a través del botón de STOP
4. El sistema utiliza contadores y temporizadores para asegurar tiempos de operación precisos


### Interfaz HMI

![image](https://github.com/user-attachments/assets/6a180bf2-87b4-4872-b719-62a8e97e3c01)

- **Panel de Controles:** Botones START/STOP, contador de cafés servidos.
- **Visualización:** Indicadores de proceso y sensores.
- **Animaciones:** Movimiento de los elementos del proceso en tiempo real.

## Validación del Sistema

Durante las pruebas de simulación se validaron los siguientes aspectos:

* Secuencia de operación: Verificación del correcto orden de activación de las salidas
* Tiempos de operación: Confirmación de los tiempos adecuados para cada etapa del proceso
* Contabilización: Comprobación del funcionamiento del contador de cafés dispensados
* Sistema de parada de emergencia: Validación de la respuesta inmediata al comando STOP

### Pruebas de Simulación

Se realizaron simulaciones en **CODESYS**, validando:

- **Nivel de liquido:** representación de la respuesta de los sensores de nivel.
- **Estados posibles o lógicos:** Revisar que los estados tengan sentido o sea posible su activación.
- **Visualización:** Conocer visualmente el estado del sistema.


### Implementación en OpenPLC

El sistema de automatización de la máquina de café fue implementado en OpenPLC utilizando el lenguaje Ladder. La lógica de control está basada en sensores para detectar la presencia de insumos y relés para activar los actuadores necesarios. Se emplearon dos temporizadores para la mezcla del café y el llenado del vaso, así como un contador que registra la cantidad de cafés dispensados, con un límite de 1000 antes de reiniciarse.
### Variables del Sistema en OpenPLC. Se siguio utilizando las variables de la implmentación de CODESYS

#### Código

![image](https://github.com/user-attachments/assets/eadefe1d-fc1e-46d3-befc-33a5323a3f5e)

#### Entradas Digitales (Inputs)
```plaintext
Input0 (BOOL): Sensor bajo.
Input1 (BOOL): Sensor medio.
Input2 (BOOL): Sensor alto.
```

#### Salidas Digitales (Outputs)
```plaintext
Output0 (BOOL): Nivel vacio.
Output1 (BOOL): Nivel bajo.
Output2 (BOOL): Nivel medio o correcto.
Output3 (BOOL): Nivel alto.
Output4 (BOOL): Error. 
```



El código Ladder sigue la lógica de control basada en:
- Detección del nivel.
- Secuencia automática sin necesidad de intervención adicional.

---



## Conclusiones

El sistema de automatización cumple con los requisitos establecidos, proporcionando:

1. Secuencia automatizada para la preparación de café.
2. Sistema de conteo de vasos dispensados.
3. Interfaz HMI intuitiva.
4. Indicadores de estado y seguridad.

## Referencias


## Recursos sobre PLC y Automatización

### PLC Open
[PLC Open](https://plcopen.org/) - Recursos oficiales sobre estándares de programación PLC y ejemplos de código LADDER.

### CODESYS Store
[CODESYS Store](https://store.codesys.com/) - Componentes, ejemplos y bibliotecas para desarrollo en CODESYS.

### OpenPLC Project
[OpenPLC Project](https://www.openplcproject.com/) - Documentación oficial, ejemplos y tutoriales para implementar OpenPLC.

### AutomationDirect Technical Library
[AutomationDirect Technical Library](https://library.automationdirect.com/) - Tutoriales y guías sobre programación de PLCs y automatización industrial.

### Control.com
[Control.com](https://control.com/) - Foro técnico con ejemplos y soluciones para problemas de automatización.

### Factory I/O
[Factory I/O](https://factoryio.com/docs/) - Documentación sobre simulación de entornos industriales, compatible con CODESYS.

### All About Circuits
[All About Circuits](https://www.allaboutcircuits.com/technical-articles/) - Artículos técnicos sobre control industrial y circuitos.

### GitHub - OpenPLC Examples
[GitHub - OpenPLC Examples](https://github.com/thiagoralves/OpenPLC_v3) - Repositorio con ejemplos de implementación de OpenPLC.

### Industrial Automation Insider
[Industrial Automation Insider](https://www.iainsider.co.uk/) - Información actualizada sobre tecnologías de automatización.

### Café & Coffee Machine Technical Hub
[Café & Coffee Machine Technical Hub](https://coffeemachineprofessionals.com/resources/) - Recursos específicos sobre máquinas de café y sus componentes.
















