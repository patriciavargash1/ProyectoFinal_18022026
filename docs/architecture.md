## Diagrama de Componentes (Mermaid)
A continuación, se presenta la representación visual de la arquitectura del proyecto:

```mermaid
graph TD
  A[Cliente Web] --> B[API Gateway]
  B --> C[Servicio de Usuarios]
  B --> D[Servicio de Catálogo]
  C --> E[(Base de Datos SQL)]
  D --> F[(NoSQL Cache)]