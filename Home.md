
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
| RF-01.1 | El sistema debe indicar visualmente en que estado se encuentra. | Alta | Alta | Alta - indicar visualmente el estado actual del sistema |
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
* Estado bajo (Input1)
* Estado medio (Input2)
* Estado alto (Input3)
2. Salidas definidas

*  vacio (Output1)
* bajo (Output2)
* medio o correcto (Output3)
* alto (Output4)
* error (Output5)



### Código
<img width="785" alt="image" src="https://github.com/user-attachments/assets/d622b774-f145-4519-abaa-7731ba4f0e5f" />
<img width="748" alt="image" src="https://github.com/user-attachments/assets/3cf308e4-d6f8-4e35-9cc1-ca73d6d795cd" />


### Interfaz HMI

<img width="653" alt="image" src="https://github.com/user-attachments/assets/709d6b73-fe54-4896-b24d-015408cc8e07" />


- **Panel de Entradas:** Entrada de los estados del sistema
- **Visualización:** Indicadores de proceso y sensores.


## Validación del Sistema

Durante las pruebas de simulación se validaron los siguientes aspectos:

* Secuencia de operación: Verificación del correcto orden de activación de las salidas
* Sistema de la lógica efectiva: El sistema responde correctamente a los estados dados

### Pruebas de Simulación

Se realizaron simulaciones en **CODESYS**, validando:

- **Nivel de liquido:** representación de la respuesta de los sensores de nivel.
- **Estados posibles o lógicos:** Revisar que los estados tengan sentido o sea posible su activación.
- **Visualización:** Conocer visualmente el estado del sistema.


### Implementación en OpenPLC

El sistema del control del tanque se realizo en OpenPLC utilizando el lenguaje Ladder. La lógica de control está basada en sensores para detectar el nivel del agua. y ser representados en diferentes salidas de tipo led.
### Variables del Sistema en OpenPLC. Se siguió utilizando las variables de la implementación de CODESYS

#### Código

<img width="428" alt="image" src="https://github.com/user-attachments/assets/f9e73196-08dc-413c-91c7-b2e02fd9a47d" />
<img width="377" alt="image" src="https://github.com/user-attachments/assets/1dc672b8-523a-492f-a9b0-c0571ee331ff" />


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

### All About Circuits
[All About Circuits](https://www.allaboutcircuits.com/technical-articles/) - Artículos técnicos sobre control industrial y circuitos.

### GitHub - OpenPLC Examples
[GitHub - OpenPLC Examples](https://github.com/thiagoralves/OpenPLC_v3) - Repositorio con ejemplos de implementación de OpenPLC.

















