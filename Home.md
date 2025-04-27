# 🎆 wichat_es1c Wiki

**¡Bienvenido a la wiki de wichat_es1c!**

En esta página podrás encontrar las diferentes actas de las reuniones realizadas por el equipo de desarrollo, así como las decisiones arquitectónicas realizadas a lo largo del proyecto.

## 📋 Actas
- [28 enero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-28%E2%80%9001%E2%80%902025) · Presencial en el aula
- [04 febrero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-04%E2%80%9002%E2%80%902025) · Presencial en el aula
- [11 febrero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-11%E2%80%9002%E2%80%902025) · Presencial en el aula
- [18 febrero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-18%E2%80%9002%E2%80%902025) · Presencial en el aula
- [24 febrero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-24%E2%80%9002%E2%80%902025) · Online
- [25 febrero 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-25%E2%80%9002%E2%80%902025) · Presencial en el aula
- [10 marzo 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-10%E2%80%9003%E2%80%902025) · Online
- [11 marzo 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-11%E2%80%9003%E2%80%902025) · Presencial en el aula
- [18 marzo 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-18%E2%80%9003%E2%80%902025) · Presencial en el aula
- [25 marzo 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-25%E2%80%9003%E2%80%902025) · Presencial en el aula
- [08 abril 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-08%E2%80%9004%E2%80%902025) · Presencial en el aula
- [22 abril 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-22%E2%80%9004%E2%80%902025) · Presencial en el aula
- [27 abril 2025](https://github.com/Arquisoft/wichat_es1c/wiki/%F0%9F%93%8B-Acta-27%E2%80%9004%E2%80%902025) · Online

## 📌 Decisiones tomadas
* **28-01-25** : Crear una rama `develop` en el repositorio, y una adicional por cada desarrollador.
* **11-02-25** : Emplear **JavaScript** como lenguaje de programación principal, en conjunto con **React** para el front-end y **node.js** para el back-end.
* **25-02-25** : Afrontar una **arquitectura de microservicios**, por comodidad y mantenibilidad.
* **10-03-25** : Delegar la generación de preguntas a un servicio automatizado que se ejecute en horas de inactividad, con el objetivo de reducir tiempos de espera.
* **10-03-25** : Cuando en el juego se está respondiendo a una pregunta, el backend debe de ir preparando la siguiente pregunta para cuando se haga el cambio de pregunta este la siguiente preparada y no se produzca delay.