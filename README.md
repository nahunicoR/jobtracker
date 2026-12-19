# JOBTRACKER
## Una aplicación para acompañar tu búsqueda laboral, desde el día 0, tu asesor personal.

JobTracker nació de la idea de poder ayudar a organizar la búsqueda laboral luego de tener éxito en los estudios Universitarios y poder aliviar la carga de insertarse en el mundo laboral IT.
El desarrollo se va realizando a medida que también busco trabajo IT y lo uso para organizar mis postulaciones, entrevistas y demás.

## Stack Tecnológico
- .NET 10
- ASP.NET Core
- EF Core
- SQL Server
- React + TypeScript **(próximamente)**. 

## Arquitectura y Capas
- **Domain:** Entidades y reglas de negocio, sin dependencias externas.
- **Infrastructure:** EF Core, el acceso a SQL Server y los servicios externos como *Telegram*.
- **Application:** Servicios que coordinan los casos de uso, por ejemplo: Registrar una postulación, seguimiento de postulación y demás.
- **Api:** Expone los endpoints de la aplicación.
- **Tests:** Tests automatizados con xUnit.


## Estado del Desarrollo
- [x] Estructura de la solución 
- [ ] Modelo de datos y migraciones

En desarrollo...

## Para correr el proyecto:

```bash 
cd backend
dotnet build    
```   