# Planificación — Friendly Land (Hito 3)

**Equipo:** Socializers (Antonio López y Víctor Pérez)  
**Alcance funcional cubierto en EDT:** HU-02, HU-05, HU-06, HU-07, HU-08, HU-09 (prioridad *Must*) + tareas transversales.

```mermaid
gantt
    title Friendly Land - Planificación (Hito 3)
    dateFormat DD-MM-YYYY
    excludes weekends

    section Dependencias y avisos
    Aviso usuarios pruebas (T14)      :milestone, m_pruebas, 19-01-2027, 0d
    Solicitud entorno demo (T15)      :milestone, m_demo, 22-01-2027, 0d

    section Víctor Pérez (Backend / BD / Transversal)
    T01 Repo y entorno (Transversal)  :t01, 01-01-2027, 1d
    T02 Modelo y BD (HU-02,06,08)     :t02, after t01, 2d
    T04 Lógica login (HU-02)          :t04, after t02, 2d
    T06 Lógica perfil (HU-06)         :t06, after t04, 2d
    T09 Validación msg (HU-09)        :t09, after t06, 1d
    T10 Guardar/publicar (HU-08)      :t10, after t09, 2d
    T13 Integración (Transversal)     :t13, after t11, 2d
    T15 Despliegue demo (Transversal) :t15, after t14, 2d
    T16 Memoria (Transversal)         :t16, after t13, 3d

    section Antonio López (UI / Accesibilidad / Transversal)
    T03 Prototipo (HU-02,05-08)       :t03, after t01, 2d
    T05 Pantalla login (HU-02)        :t05, after t03, 1d
    T07 Pantallas perfil (HU-06)      :t07, after t05, 2d
    T12 Tamaño letra (HU-07)          :t12, after t07, 2d
    T11 Pantalla publicar (HU-08)     :t11, after t05, 2d
    T08 Consulta perfiles (HU-05)     :t08, after t12, 2d
    T14 Pruebas y fixes (Transversal) :t14, after t13, 5d
    T17 Manuales (Transversal)        :t17, after t14, 2d

    section Conjunta
    T18 Defensa (Transversal)         :t18, after t16, 2d
    Entrega                           :milestone, m_entrega, after t18, 0d