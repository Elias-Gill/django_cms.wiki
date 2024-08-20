# Flujo de Trabajo en Trunk-Based Development

**[ARTICULO](https://www.opsatscale.com/getting-started/Git-Trunk-based-development/)**

1. **Integración Continua:**
   - **Commits Frecuentes:** Los desarrolladores hacen commits frecuentes directamente al trunk
     (rama principal), preferiblemente varias veces al día.
     El objetivo es reducir la cantidad de código que se integra a la vez para minimizar
     conflictos y facilitar una integración continua y fluida.
   - **Sin Ramas Largas:** En lugar de trabajar en ramas largas para características o
     correcciones, los desarrolladores utilizan ramas de corta duración o incluso
     trabajan directamente en el trunk.
     Esto ayuda a mantener el trunk en un estado funcional y evita los problemas asociados con
     ramas largas y su integración tardía.

2. **Uso de Ramas Cortas:**
   - **Duración de las Ramas:** Si se utilizan ramas, deben ser de corta duración,
     normalmente no más de un día.
     Estas ramas deben ser fusionadas de nuevo al trunk tan pronto como sea posible para evitar
     la divergencia significativa del trunk.
   - **Flujo de Trabajo de Ramas:** Las ramas cortas se utilizan principalmente para trabajar
     en cambios que necesitan una colaboración rápida o para solucionar problemas
     específicos.
     Una vez que el cambio está listo, se fusiona de nuevo al trunk y se eliminan las ramas
     para mantener la simplicidad.

3. **Pruebas Automatizadas:**
   - **Pruebas Automatizadas:** La integración continua requiere una robusta suite de pruebas
     automatizadas que incluya pruebas unitarias, de integración y de aceptación.
     Las pruebas se ejecutan automáticamente en cada commit para asegurar que los cambios no
     rompan la funcionalidad existente.
   - **Calidad del Código:** La suite de pruebas también ayuda a mantener la calidad del
     código y a identificar problemas rápidamente.
     Esto es crucial para mantener la estabilidad del trunk.

4. **Despliegues Frecuentes:**
   - **Estado de Producción:** Con un trunk que siempre está en un estado listo para
     producción, el proceso de despliegue puede ser más frecuente.
     Los cambios se pueden desplegar rápidamente en producción porque el trunk se mantiene en
     un estado que se considera seguro para el lanzamiento.
   - **Despliegues Automatizados:** La automatización del proceso de despliegue es común en
     TBD para facilitar la entrega continua y minimizar la intervención manual.

5. **Revisión y Control de Calidad:**
   - **Revisión de Código:** Las revisiones de código son una parte integral del flujo de
     trabajo.
     Cada cambio que se integra al trunk debe ser revisado para asegurar que cumple con los
     estándares de calidad y no introduce errores.
   - **Control de Calidad:** Las herramientas de análisis estático y otros mecanismos de
     control de calidad se utilizan para garantizar que el código sea sólido y cumpla
     con las políticas del equipo.

6. **Fomentar la Colaboración:**
   - **Comunicación Continua:** TBD fomenta una alta colaboración entre los desarrolladores.
     La necesidad de integrar cambios frecuentemente y mantener el trunk estable requiere una
     comunicación continua sobre el estado del código y los cambios en curso.
   - **Resolución Rápida de Problemas:** Los conflictos y problemas se resuelven rápidamente
     debido a la frecuencia de integración, lo que evita que los problemas se acumulen.

7. **Gestión de Features Flags:**
   - **Activación de Características:** Para manejar nuevas características sin afectar la
     estabilidad del trunk, se utilizan técnicas como feature flags.
     Estos permiten activar o desactivar características de manera dinámica en el entorno de
     producción sin necesidad de cambios adicionales en el código.
   - **Despliegue Controlado:** Las feature flags permiten un despliegue más controlado y
     gradual de nuevas funcionalidades, facilitando la prueba en producción y el
     lanzamiento progresivo.

**Resumen del Workflow:**
- **Desarrolladores** hacen commits frecuentes al trunk.
- **Ramas cortas** se utilizan para cambios rápidos y se integran al trunk rápidamente.
- **Pruebas automatizadas** se ejecutan en cada commit para asegurar estabilidad.
- **Despliegues frecuentes** son posibles gracias a un trunk siempre listo para producción.
- **Revisiones de código** y control de calidad se realizan continuamente.
- **Colaboración constante** entre desarrolladores para mantener la calidad y estabilidad.
- **Features flags** se usan para gestionar el lanzamiento de nuevas características sin
  afectar el trunk.

Este enfoque busca simplificar el desarrollo, minimizar conflictos y asegurar que el software
esté siempre en un estado que pueda ser desplegado, lo que resulta en un proceso de desarrollo
más ágil y eficiente.
