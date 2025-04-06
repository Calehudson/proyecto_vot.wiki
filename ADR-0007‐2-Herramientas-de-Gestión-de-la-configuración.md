**Estado**: Aprobado  
**Próxima revisión**: Al finalizar el proyecto académico. 

-----

# Contexto
La gestión de configuración es fundamental para la organización y mantenimiento de proyectos asegurando la calidad del producto final, del sistema de votación para Operación Triunfo. Dado que el sistema de votación estará en producción por al menos diez años, es fundamental elegir herramientas que sean accesibles, que permitan administrar versiones, coordinar tareas y facilitar la comunicación en un equipo pequeño (4 personas).
Se evaluaron GitHub, GitLab y Jira para gestión técnica, y WhatsApp, Teams y Slack para comunicación.

## Decisión  
**Herramientas seleccionadas**:  
- **GitHub** (con GitHub Projects para Kanban).  
- **Microsoft Teams** (colaboración de archivos).  
- **WhatsApp** (coordinación ágil e informal).  

**Razones principales**:  
1. **Gratuidad**:  
   - GitHub y Microsoft Teams gratuitos para grupos pequeños.  
   - WhatsApp no requiere suscripción.  
2. **Adaptabilidad**:  
   - WhatsApp es de uso masivo en el equipo para respuestas rápidas.  
   - Teams se usa para reuniones programadas y documentos compartidos.  
3. **Minimizar complejidad**:  
   - GitHub Projects + WhatsApp cubren el 90% de las necesidades sin sobrecarga.  

---

## Factores de Decisión  
- **Costo económico**: $0$ en todas las herramientas.  
- **Accesibilidad**: WhatsApp ya es usado diariamente por el equipo.  
- **Flexibilidad**: Combinación de comunicación formal (Teams) e informal (WhatsApp).  
- **Curva de aprendizaje**: Herramientas ya dominadas por el equipo.  

---

## Consecuencias de la Decisión  
### ✅ **Positivas**  
- **Coordinación ágil**: WhatsApp permite resolver dudas en minutos.  
- **Documentación centralizada**: Teams para archivos y GitHub para código.  
- **$0$ de costos**: Todas las herramientas son gratuitas.  

### ❌ **Negativas**  
- **Fragmentación de la comunicación**: Algunos mensajes se pierden entre WhatsApp y Teams.  
- **Falta de integración**: No hay sincronización automática entre WhatsApp y GitHub.  

---

## Opciones Consideradas  
### 1. GitHub + Teams + WhatsApp  
✅ Cubre todos los frentes (código, documentación, comunicación rápida).  
✅ Aprovecha herramientas ya utilizadas por el equipo.  
❌ No centraliza la comunicación en una sola plataforma.  

### 2. Slack + GitHub  
✅ Integración nativa con GitHub.  
✅ Canales organizados por temas.  
❌ Requiere tiempo para adaptarse.  
❌ Límite de mensajes en la versión gratuita.  

### 3. Discord + GitLab  
✅ Comunidades técnicas activas en Discord.  
❌ GitLab menos familiar para el equipo.  
