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
```mermaid
graph TD
    A[El Ciclo Scrum]

    A --> A1[Roles Scrum]
    A --> A2[Eventos Scrum]
    A --> A3[Artefactos Scrum]

    %% Roles
    A1 --> B1[Scrum Master]
    A1 --> B2[Product Owner]
    A1 --> B3[Equipo de Desarrollo]

    B1 --> C1["Facilita el proceso Scrum"]
    B1 --> C2["Elimina impedimentos"]
    B1 --> C3["Promueve la mejora continua"]

    B2 --> C4["Gestiona el Product Backlog"]
    B2 --> C5["Maximiza el valor del producto"]
    B2 --> C6["Representa la voz del cliente"]

    B3 --> C7["Desarrolla el Incremento"]
    B3 --> C8["Autogestionado y multifuncional"]
    B3 --> C9["Colabora con el Product Owner y Scrum Master"]

    %% Eventos
    A2 --> D1[Sprint]
    A2 --> D2[Planificación del Sprint]
    A2 --> D3[Daily Scrum]
    A2 --> D4[Revisión del Sprint]
    A2 --> D5[Retrospectiva del Sprint]

    D1 --> E1["Contenedor de todo el trabajo"]
    D2 --> E2["Se define qué se va a entregar y cómo se hará"]
    D3 --> E3["Revisión diaria del progreso"]
    D4 --> E4["Se inspecciona el Incremento"]
    D5 --> E5["Se mejora el proceso"]

    %% Artefactos
    A3 --> F1[Product Backlog]
    A3 --> F2[Sprint Backlog]
    A3 --> F3[Incremento]

    F1 --> G1["Lista priorizada de necesidades del producto"]
    F2 --> G2["Tareas del Sprint actual"]
    F3 --> G3["Resultado potencialmente entregable"]

    F1 --> G4["Refinado continuamente"]
    F2 --> G5["Actualizado durante el Sprint"]
    F3 --> G6["Debe cumplir con la Definition of Done"]

    %% Relación entre elementos
    D2 --> F2
    D4 --> F3
    D1 --> F3
    B2 --> F1
    B3 --> F2
    B3 --> F3
```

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