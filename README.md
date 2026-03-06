# Entornos de Desarrollo — Actividad 7.2


## Ejercicio 1 — Sistema de Iluminación Inteligente

```mermaid
graph LR
%% Definición del actor
Usuario((Usuario))

%% Límite del sistema
subgraph "Sistema de iluminación inteligente"
Encender([Encender luces])
Apagar([Apagar luces])
end

%% Relaciones de interacción
Usuario --- Encender
Usuario --- Apagar
```

---

## Ejercicio 2 — Gestión de Tienda Online

```mermaid
graph LR
%% Definición de actores
Cliente((Cliente))
Admin((Administrador))

%% Límite del sistema
subgraph "Sistema: tienda online"
CU1([Comprar Producto])  
CU2([Aplicar Cupón Descuento])
CU3([Gestionar Stock])

%% Relación extend (opcional)                
CU2 -.->|<<extend>>| CU1
end

%% Relaciones de los actores
Cliente --- CU1
Admin --- CU3
```

---

## Ejercicio 3 — Plataforma de Streaming

```mermaid
graph LR
%% Definición de actores
Espectador((Espectador))
Editor((Editor de Contenido))
Pago((Pasarela de Pagos))

%% Límite del sistema
subgraph "Sistema: plataforma streaming"
CU1([Reproducir Película])
CU2([Validar Suscripción])
CU3([Activar Subtítulos])
CU4([Subir Nuevo Video])
CU5([Renovar Suscripción])

%% Relación include (obligatoria)
CU1 -.->|<<include>>| CU2

%% Relación extend (opcional)
CU3 -.->|<<extend>>| CU1
end

%% Relaciones de los actores
Espectador --- CU1
Espectador --- CU5
Editor --- CU4
Pago --- CU5
```
