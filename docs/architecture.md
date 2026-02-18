graph TD
  A[Cliente Web] --> B[API Gateway]
  B --> C[Servicio de Usuarios]
  B --> D[Servicio de Catálogo]
  C --> E[(Base de Datos SQL)]
  D --> F[(NoSQL Cache)]