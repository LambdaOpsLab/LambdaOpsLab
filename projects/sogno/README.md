# Sogno · Ordenador propio

**Estado: diseño v0.1.** El prototipo aún no está implementado ni probado.

## Visión

Un compañero de trabajo digital con un ordenador propio. Recibe un encargo desde el móvil, decide cómo avanzar dentro de sus permisos y conserva evidencia para retomar el trabajo aunque se cierre el chat o se reinicie el equipo. El ordenador personal del usuario no tiene que estar encendido si los insumos ya están en el equipo de Sogno.

Llamamos **independencia existencial** a esa continuidad operativa: herramienta, memoria de trabajo y estado de las misiones permanecen en su propio entorno. Las tareas locales podrían continuar sin internet si el modelo también es local. La mensajería y las apps externas seguirían dependiendo de su conexión.

## Cómo se reparte el trabajo

1. **Encargo:** el usuario fija el objetivo, los insumos y los permisos.
2. **Coordinación:** una bandeja indica qué está en manos del usuario, qué puede trabajar Sogno y qué espera una decisión. Solo se consulta el estado de ese trabajo compartido.
3. **Ejecución:** Sogno elige el orden de los pasos, opera con herramientas limitadas y registra entradas, resultados, evidencia y asuntos pendientes.
4. **Reanudación:** después de un reinicio, comprueba los resultados que ya existen antes de repetir un paso. Los registros de la misión no dependen del historial del chat.
5. **Entrega:** devuelve qué terminó, qué dejó pendiente y por qué. Los cambios fuera de alcance requieren aprobación; el piloto no modifica los originales.

## Base técnica candidata

- [OpenClaw](https://github.com/openclaw/openclaw) para el canal de entrada y las herramientas. Su [Task Flow](https://docs.openclaw.ai/es/automation/taskflow) ofrece estado persistente para flujos controlados; falta diseñar la coordinación y la verificación específicas de Sogno.
- SQLite como opción para registrar misiones, asignación de tandas y evidencias por archivo. El diario de misión debe distinguir un paso previsto de un resultado verificado.
- [Modelo local opcional](https://docs.openclaw.ai/es/gateway/local-models), sujeto a capacidad del equipo. No se necesita comprar hardware para probar la primera hipótesis: se puede usar un entorno aislado con copias sintéticas.
- Sogno y WATNEY son proyectos distintos: WATNEY estudia cómo decidir con recursos limitados en un simulador; Sogno se centra en encargos reales, sus límites y su continuidad.

## Primer piloto: diez archivos

Una réplica pequeña de una biblioteca, con diez archivos sintéticos. Dos quedan reservados para revisión humana. De los ocho asignados a Sogno, seis son válidos, uno es un duplicado exacto y uno es incompleto. La carpeta de entrada es de solo lectura y solo se puede escribir en la de salida. Se reinicia el servicio a mitad del lote, incluida una prueba de fallo entre copiar un archivo y registrar su resultado.

El piloto pasa si:

- Los dos archivos reservados y todos los originales quedan intactos.
- Los seis archivos válidos aparecen una sola vez, con huellas SHA-256 que coinciden con la entrada; el duplicado y el incompleto no se incorporan.
- El resultado final coincide con una ejecución sin interrupción y la bitácora da cuenta de los diez archivos.
- Tras el reinicio, no hace falta volver a dar el encargo. Si falta acceso o hay un conflicto de asignación, Sogno lo registra y no improvisa fuera de sus permisos.

**Siguiente hito:** implementar este piloto local y publicar resultados reproducibles con datos sintéticos. Quedan fuera del alcance inicial el acceso a cuentas personales, la vigilancia del equipo del usuario y la compra de hardware.
