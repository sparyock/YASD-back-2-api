# Semana 2 - Historias de Usuario

## Proyecto: Gestión de Citas Inteligente  
## Repositorio: YASD-back-2-api  
## Responsable: YASD  
## Área trabajada: Backend de turnos  

---

# HU-03 - Solicitar turno

## Historia de usuario

Como cliente, quiero solicitar un turno médico, para reservar una cita con un doctor según la especialidad requerida.

## Descripción

Esta historia permite que un usuario registrado pueda crear un turno médico dentro del sistema de Gestión de Citas Inteligente.

El turno queda asociado al usuario mediante su identificador y contiene información como doctor, especialidad, fecha y hora de la cita.

## Criterios de aceptación

- El sistema debe permitir crear un turno médico.
- El turno debe tener un usuario asociado mediante `idUsuario`.
- El turno debe tener doctor, especialidad y fecha/hora.
- La fecha del turno debe ser futura.
- El turno debe quedar almacenado en la base de datos correspondiente.
- El endpoint debe funcionar desde el microservicio `turnos-service`.
- El endpoint debe funcionar desde el `api-gateway`.
- La prueba debe realizarse usando Postman.

## Endpoints probados

### Directo del microservicio

```http
POST http://localhost:8082/turnos