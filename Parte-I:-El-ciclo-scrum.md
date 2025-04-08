# **Resumen de contenidos**
Esta parte del libro se enfoca en cómo aplicar de forma práctica el ciclo Scrum, incluyendo sus roles, eventos y artefactos clave. Se destacan tres roles fundamentales: el **Scrum Master**, quien facilita el proceso y elimina impedimentos; el **Product Owner**, encargado de gestionar el backlog y maximizar el valor del producto; y los **Developers**, que construyen el incremento en cada sprint.

Uno de los elementos centrales del ciclo es el **product backlog**, una lista dinámica de funcionalidades priorizadas. Su gestión requiere una continua refinación, asegurando que las historias de usuario estén claras, ordenadas y alineadas con los objetivos del negocio.

El sprint es el corazón del proceso: una iteración fija en la que se planifica, desarrolla y revisa un incremento del producto. Comienza con la **planificación del sprint**, donde el equipo acuerda qué trabajo se comprometerá a completar. A lo largo del sprint, se realiza el **Daily Scrum**, una reunión diaria breve para sincronizar avances y detectar bloqueos.

Al finalizar el sprint, se celebra la **Sprint Review**, donde se presenta el incremento a los stakeholders, fomentando el feedback temprano. Finalmente, aunque no está detallado en la lista de tareas, este ciclo suele concluir con una retrospectiva para identificar mejoras en el proceso.

En conjunto, esta épica proporciona una guía clara y estructurada para implementar Scrum de forma efectiva, promoviendo colaboración, transparencia y entrega continua de valor.

# **Glosario de términos**
## Scrum Master
Facilitador del equipo Scrum, responsable de asegurar que se sigan los principios y prácticas de Scrum. Elimina obstáculos y promueve la mejora continua.

## Product Owner (PO)
Responsable de definir y priorizar el trabajo en el product backlog. Representa los intereses del cliente y maximiza el valor del producto.

## Developers
Miembros del equipo encargados de transformar los elementos del backlog en incrementos funcionales durante el sprint.

## Product Backlog
Lista priorizada de requisitos o funcionalidades del producto. Es un documento vivo que evoluciona continuamente.

## Sprint Planning
Reunión inicial de cada sprint donde el equipo define qué trabajo realizará y cómo lo abordará.

## Daily Scrum
Reunión diaria de 15 minutos donde el equipo sincroniza esfuerzos, identifica bloqueos y planifica las siguientes 24 horas.

## Sprint Review
Evento al final del sprint donde el equipo presenta lo construido a los stakeholders y recoge feedback.

## Sprint Retrospective
Reunión interna posterior al Sprint Review, destinada a reflexionar sobre el proceso y mejorar en el siguiente ciclo.

## Incremento
Resultado del trabajo realizado durante un sprint. Debe ser funcional, usable y cumplir con la definición de "Hecho".

## Definition of Done (DoD)
Criterios acordados que determinan cuándo una tarea o historia está completamente terminada.

# **Diagrama conceptual**
graph TD
    A[Principios y Valores de Scrum]

    A1[Principios]
    A2[Valores]

    A --> A1
    A --> A2

    A1 --> B1[Transparencia]
    A1 --> B2[Inspección]
    A1 --> B3[Adaptación]

    B1 --> C1["Permite comprender el estado real del proyecto"]
    B2 --> C2["Impulsa la mejora continua"]
    B3 --> C3["Facilita la respuesta rápida a cambios"]

    A2 --> D1[Compromiso]
    A2 --> D2[Coraje]
    A2 --> D3[Respeto]
    A2 --> D4[Enfoque]
    A2 --> D5[Apertura]

    D1 --> E1["El equipo asume responsabilidad por los objetivos"]
    D2 --> E2["Se afrontan desafíos sin temor"]
    D3 --> E3["Se valoran ideas y aportes de todos"]
    D4 --> E4["Se prioriza lo más valioso para el cliente"]
    D5 --> E5["Se comparten problemas y se acepta la retroalimentación"]

    C1 --> F1["Base para una buena Inspección"]
    C2 --> F2["Detecta desviaciones a tiempo"]
    C3 --> F3["Minimiza desperdicio de tiempo y recursos"]

    subgraph Impacto de los Principios
        C1
        C2
        C3
        F1
        F2
        F3
    end

    subgraph Cultura Scrum
        E1
        E2
        E3
        E4
        E5
    end

# **Preguntas de comprensión**
## 1. ¿Cuál es el rol principal del Scrum Master dentro del equipo?
El Scrum Master facilita la correcta aplicación del marco Scrum, elimina impedimentos y ayuda al equipo a mejorar continuamente su proceso de trabajo.

## 2. ¿Qué función cumple el Product Owner en la gestión del backlog?
El Product Owner es responsable de priorizar y refinar los elementos del product backlog para maximizar el valor del producto, asegurando que el equipo trabaje en lo más valioso para el negocio.

## 3.¿Qué actividades se realizan durante la planificación del sprint (Sprint Planning)?
En la planificación del sprint, el equipo Scrum define qué elementos del backlog se compromete a completar y establece cómo los llevará a cabo durante el sprint.

## 4.¿Cuál es el propósito del Daily Scrum y cuánto debe durar?
El Daily Scrum es una reunión diaria de 15 minutos donde el equipo sincroniza el trabajo, identifica bloqueos y organiza el plan de acción para las siguientes 24 horas.

## 5.¿Por qué es importante la Sprint Review y qué se presenta en ella?
La Sprint Review permite al equipo mostrar el incremento del producto a los stakeholders, recoger feedback y ajustar el backlog según las nuevas necesidades o descubrimientos.

# **Enlaces de interés**
## [Roles en Scrum – Atlassian ](https://www.atlassian.com/agile/scrum/roles)
→ Descripción detallada de las responsabilidades del Scrum Master, Product Owner y Developers.

## [Eventos de Scrum – Mountain Goat Software ](https://www.mountaingoatsoftware.com/agile/scrum/scrum-meetings)
→ Explicación práctica y ejemplos reales de cada reunión Scrum, como Sprint Planning y Daily Scrum.