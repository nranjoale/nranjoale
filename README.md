<h1 align="center">Alejandro Naranjo Gallego</h1>

<p align="center">
  Desarrollador Backend en formación · Java y Spring Boot · PostgreSQL
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alejandro-naranjo-gallego">LinkedIn</a> ·
  <a href="https://github.com/nranjoale">GitHub</a>
</p>

---

## Presentación

Soy técnico en Programación de Software del SENA y hoy estudio el tecnólogo en Análisis y Desarrollo de Software. Trabajo en soporte de una aplicación en producción, donde paso la mayor parte del tiempo en la base de datos, y estoy orientando mi carrera hacia el desarrollo Backend con Java y Spring Boot.

Me interesa entender cómo está hecho un sistema por dentro: cómo se modelan los datos, cómo se protegen y cómo se prueba que todo funcione antes de llegar a producción.

## Sobre mí

- Técnico en Programación de Software, SENA CEAI Salomia, Cali (2024).
- Aprendiz en sistemas en Massy Motors Premium (Mercedes-Benz), de enero a julio de 2025.
- Aprendiz SENA en Neex Corporation, en soporte de iAgree, su aplicación de cobranzas. Trabajo sobre todo con la base de datos y también reviso código y pruebas de la aplicación para resolver los casos en menos tiempo.
- Estudio el tecnólogo en Análisis y Desarrollo de Software en el SENA.
- Me interesan la arquitectura de software, las bases de datos y las buenas prácticas de desarrollo.

Java es el lenguaje en el que más me he enfocado. Además de DentalDent, sigo un plan de estudio propio de 14 semanas de Java y Spring Boot, con un laboratorio aparte donde practico pruebas, seguridad y diseño de APIs con las versiones actuales del lenguaje.

## Tecnologías

| Área | Herramientas |
|---|---|
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Bases de datos | PostgreSQL, SQL, Flyway |
| Pruebas | JUnit 5, Mockito |
| Herramientas | Git, GitHub |
| En aprendizaje | Docker, GitHub Actions |

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,git,github,docker" alt="Java, Spring, PostgreSQL, Git, GitHub y Docker" />
</p>

## Proyecto destacado: DentalDent

DentalDent es un sistema de gestión para clínicas odontológicas pequeñas. Lo construyo desde agosto de 2026 como mi proyecto individual del tecnólogo, para la clínica Smile Aesthetic Group. El código está en un repositorio privado por ahora.

**El problema.** Una clínica pequeña suele llevar la agenda, las historias clínicas y los pagos en papel, hojas de cálculo o mensajes sueltos. DentalDent reúne todo eso en un solo sistema para el personal y para los pacientes.

**Qué hace hoy**

- Agenda de citas con recordatorios por correo, WhatsApp y notificaciones al celular.
- Historia clínica con odontograma, planes de tratamiento y consentimiento firmado.
- Presupuestos, pagos registrados y saldo del paciente.
- Administración de la clínica: personal, servicios, horarios y reportes.
- Cinco roles con permisos distintos: administrador, odontólogo, recepcionista, auxiliar y paciente.

**Cómo está construido**

- Una API REST en Java 25 y Spring Boot, organizada en capas (controlador, servicio, repositorio). Una prueba de arquitectura con ArchUnit impide que esas capas se mezclen.
- PostgreSQL con migraciones versionadas en Flyway. El modelo de datos y cada decisión de diseño están documentados.
- Autenticación con JWT en cookie, con rotación de la clave, y permisos por rol en Spring Security.
- Tres clientes sobre la misma API: web en React, escritorio en Electron y app móvil en Flutter para Android.
- Más de 700 pruebas automatizadas de la API, además de las pruebas de la web, el escritorio y el móvil.
- Despliegue con Docker Compose y Caddy en una máquina virtual de pruebas.
- Integraciones con Resend para el correo, la API de WhatsApp Business y Firebase Cloud Messaging.

**Cómo trabajo en él.** Desarrollo DentalDent con agentes de IA siguiendo reglas escritas en el repositorio: cada cambio llega por pull request con sus pruebas, cada decisión queda registrada y la documentación se mantiene coherente con el código. Mi papel es definir qué se construye, revisar cada cambio, probarlo y decidir qué entra.

**En qué va.** Las funciones principales ya funcionan y probé con mi propio teléfono los recordatorios por WhatsApp, el correo y las notificaciones. Ahora trabajo en dejarlo listo para operar en la clínica: copias de seguridad fuera del servidor, un manual de continuidad y pruebas de carga.

## Formación

**Finalizada**

- Técnico en Programación de Software, SENA CEAI Salomia, Cali (2024).
- Inglés nivel B1, Centro Cultural Colombo Americano (2023 a 2025).

**En curso**

- Tecnólogo en Análisis y Desarrollo de Software, SENA.

## Actividad en GitHub

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=nranjoale&show_icons=true&hide_border=true&theme=default" alt="Estadísticas de GitHub" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nranjoale&layout=compact&hide_border=true" alt="Lenguajes más usados" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=nranjoale&hide_border=true" alt="Racha de contribuciones" />
</p>

## Contacto

- LinkedIn: [alejandro-naranjo-gallego](https://www.linkedin.com/in/alejandro-naranjo-gallego)
- GitHub: [nranjoale](https://github.com/nranjoale)
