# Propuesta de Sostenibilidad
 
> **Proyecto:** Aplicación de Gestión de Aulas — Mapa Interactivo  
> **Materia:** Proyecto de Software · UNSAM  
> **Fecha:** Abril 2026  
 
---
 
## 1. Contexto del Proyecto
 
La aplicación permite a alumnos y profesores visualizar en un mapa interactivo qué eventos o clases se dictan en cada aula de la facultad. Si bien el proyecto nace en el contexto académico, el objetivo es que pueda seguir funcionando y siendo útil para la comunidad de UNSAM una vez que el equipo de desarrollo se gradúe.
 
El problema de sostenibilidad tiene dos dimensiones que deben abordarse **desde el diseño**:
 
| Dimensión | Pregunta clave | Riesgo si no se atiende |
|---|---|---|
| **Datos** | ¿Quién carga y mantiene la info de aulas y eventos? | La app queda desactualizada y pierde utilidad. |
| **Infraestructura** | ¿Quién paga el hosting y mantiene el código? | El servicio se cae al no haber nadie responsable. |
 
---
 
## 2. Estrategias de Sostenibilidad
 
Se identificaron cuatro estrategias complementarias. Se recomienda combinar las estrategias 1, 2 y 3 como enfoque principal.
 
### ✅ Estrategia 1 — Transferencia formal a la Facultad (UNSAM)
 
> **Tipo:** Recomendada
 
- Donar el proyecto a la Dirección de Sistemas de UNSAM mediante un acuerdo formal.
- Entregar documentación técnica completa: arquitectura, API, base de datos y manual de operación.
- Construir un panel de administración simple para que el personal no técnico pueda operarlo.
- Establecer una reunión de traspaso con el equipo de sistemas antes de graduarse.
 
### ✅ Estrategia 2 — Integración con sistemas existentes (SIU Guaraní / Calendar)
 
> **Tipo:** Recomendada
 
- Conectar la app a los sistemas que UNSAM ya utiliza para gestionar horarios y aulas.
- Si la info se sincroniza automáticamente, no hay una persona que tenga que cargarla a mano.
- Reducir la deuda de mantenimiento de datos a prácticamente cero.
- Priorizar APIs oficiales: SIU Guaraní expone datos de cursadas por materia y comisión.
 
### ✅ Estrategia 3 — Modelo de autogestión con roles
 
> **Tipo:** Recomendada
 
- Implementar un sistema de roles: Admin, Bedel/Coordinador y Alumno.
- Los bedeles o jefes de departamento cargan y actualizan los eventos desde un panel web.
- La app no depende de los desarrolladores originales para mantenerse actualizada.
- Si un aula no tiene datos cargados, simplemente aparece vacía — no rompe el sistema.
 
### 🔷 Estrategia 4 — Proyecto open-source con continuidad estudiantil
 
> **Tipo:** Complementaria
 
- Publicar el código en GitHub con licencia abierta (MIT o Apache 2.0).
- Documentar el proyecto en el wiki para que futuros alumnos puedan tomarlo como base.
- Proponer a la cátedra que el proyecto sea adoptado como caso de estudio o continuación.
- Cada cohorte puede sumar features o mantener el código como proyecto integrador.
 
---
 
## 3. Recomendaciones Técnicas
 
Para maximizar las chances de que la aplicación sea adoptada y mantenida, se sugieren las siguientes decisiones técnicas desde el inicio del proyecto:
 
### 💸 Infraestructura de bajo costo
Utilizar plataformas como Railway, Supabase o Render en sus tiers gratuitos. Si el costo de hosting es $0, el problema de "quién paga" desaparece por completo.
 
### 📄 Documentación como entregable de primera clase
Tratar la documentación técnica (README, wiki, diagramas de arquitectura, Swagger/OpenAPI) con la misma seriedad que el código. Sin documentación, la transferencia es imposible.
 
### 🖥️ Panel de administración simple
Construir una interfaz web para que personal no técnico pueda gestionar aulas y eventos sin tocar código ni base de datos directamente.
 
### 🧩 Diseño desacoplado y modular
Separar claramente frontend, backend y base de datos. Cada capa debe poder ser reemplazada o mantenida de forma independiente por otra persona.
 
### 🔓 Evitar dependencias propietarias o de pago
Usar únicamente librerías y servicios open-source o con tiers gratuitos permanentes para no generar costos que nadie cubra a futuro.
 
---
 
## 4. Plan de Acción Sugerido
 
| Fase | Acción | Responsable |
|---|---|---|
| Diseño | Definir arquitectura desacoplada y modelo de roles. | Todo el equipo |
| Desarrollo | Integrar con SIU Guaraní o Google Calendar de la facultad. | Backend |
| Desarrollo | Construir panel de administración para bedeles. | Frontend + Backend |
| Cierre | Preparar documentación técnica completa y wiki. | Todo el equipo |
| Cierre | Reunión formal de traspaso con Dirección de Sistemas UNSAM. | Líder del proyecto |
| Post-cierre | Publicar repositorio en GitHub como proyecto open-source. | Todo el equipo |
 
---
 
> **Conclusión:** La sostenibilidad no es un problema que se resuelve al final — es una decisión de diseño. Adoptando estas estrategias desde el inicio del proyecto, el equipo garantiza que la aplicación siga siendo útil para la comunidad de UNSAM mucho más allá de la cursada.