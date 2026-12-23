# Deuda técnica

Lo que **funciona pero está mal resuelto** o puede dar problemas. Los fallos van en [ERRORES.md](ERRORES.md). Al resolver una, se borra de aquí y se apunta en el [CHANGELOG](../CHANGELOG.md). Los ID no se reutilizan.

**Prioridad:** 🔴 alta · 🟠 media · 🟢 baja. **Esfuerzo:** S, M o L.

| ID | Qué | Área | Prioridad | Esfuerzo |
|---|---|---|---|---|
| DT-01 | `backend/` no tiene tests | Tests | 🟠 | M |
| DT-02 | `backend/` no tiene `package-lock.json`: cada instalación puede traer versiones distintas | Dependencias | 🟠 | S |
