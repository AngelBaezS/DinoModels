# Guía Maestra de Animación Natural y Biomecánica en Blender (MCP) para Modelos de IA

Esta guía está diseñada para instruir a modelos de IA (especialmente modelos ligeros o rápidos) sobre cómo crear y refinar animaciones esqueléticas en Blender a través de MCP (`execute_blender_code` y `look`) que se vean **naturales, creíbles, con peso real y orgánicas**, evitando el aspecto robótico, falso o exagerado típico de las animaciones generadas por código.

---

## 1. Diagnóstico: ¿Por qué las animaciones de IA suelen verse "falsas y exageradas"?

Antes de escribir un solo keyframe, debes evitar estos **6 errores clásicos** que cometen los modelos ligeros:

1. **Asumir que la Pose de Reposo (`Rest Pose = 0.0`) es la pose neutral visual:**
   - **Error:** Asumir que `IK_Jaw.location = (0, 0, 0)` o `Jaw.rotation = (0, 0, 0)` significa "boca cerrada". En muchos modelos 3D (esculpidos con la boca abierta para facilitar el texturizado y el *weight painting*), `0.0` es **boca abierta**. Si le sumas valores negativos pensando que así la abres, desencajas la mandíbula o dejas al animal con la boca abierta permanentemente en *Idle* y *Caminar*.
   - **Solución:** Inspecciona siempre la geometría evaluada (`depsgraph`) y usa la herramienta visual `look` de cerca antes de animar.

2. **Amplitudes exageradas (Efecto "Caricatura / Muñeco de Goma"):**
   - **Error:** Rotar huesos del cuello, cabeza o columna `0.4` a `0.8` radianes ($25^\circ$ a $45^\circ$) en ciclos normales, o mover controles IK decenas de centímetros sin considerar la escala del modelo.
   - **Solución:** En animales pesados o cuadrúpedos (como *Euoplocephalus*, *Triceratops*, etc.), las rotaciones de columna y cabeza en reposo o marcha rara vez superan `0.01` a `0.03` rad ($0.5^\circ$ a $1.7^\circ$). La sutileza crea realismo.

3. **Sincronía perfecta (Efecto "Robot Mecánico"):**
   - **Error:** Poner keyframes en el mismo fotograma exacto (`frame 1, 20, 40, 60, 80`) para `Pelvis`, `Chest`, `Neck`, `Head` y `Tail`. Cuando todo el cuerpo llega al extremo al mismo tiempo, el personaje parece una estatua rígida inclinándose.
   - **Solución:** **Desfase temporal (*Phase Lag* / *Overlapping Action*)**. El movimiento nace en las caderas/pecho (`Pelvis`/`Chest`), pasa al cuello (`+2` a `+4` frames después) y llega a la cabeza (`+4` a `+7` frames después).

4. **Huesos completamente congelados (`0.0` constante):**
   - **Error:** Dejar la mandíbula, la pelvis o el pecho con valor `0.0` estático cuando "no participan" en la acción.
   - **Solución:** En un ser vivo nada está 100% congelado. Una boca cerrada sigue teniendo **micro-movimientos** (de `2 mm` a `8 mm` en el control IK) por la respiración, el pulso, la tensión muscular o la inercia al pisar.

5. **Frecuencia vertical incorrecta al caminar:**
   - **Error:** Hacer que el cuerpo suba y baje una sola vez por ciclo de marcha (`1 -> 40 -> 80`).
   - **Solución:** Un ciclo completo tiene **dos pasos** (izquierdo y derecho). Por lo tanto, la altura (`location.z`) de `Pelvis` y `Chest` debe oscilar al **doble de frecuencia** (bajando en cada apoyo: frames `1, 40, 80` y subiendo en el paso medio: frames `20, 60`), mientras que el balanceo lateral (`location.x`, `rotation.z`) oscila una vez por ciclo.

6. **Curvas horneadas frame-por-frame (`180 keyframes`) o interpolación lineal:**
   - **Error:** Generar un keyframe por cada fotograma mediante fórmulas matemáticas rígidas o dejar interpolación `LINEAR`, lo que produce cambios bruscos de velocidad o curvas imposibles de editar.
   - **Solución:** Usa **pocos keyframes clave** (poses extremas, pasos e impactos) con interpolación `BEZIER` y manejadores `AUTO_CLAMPED`.

---

## 2. Protocolo Obligatorio Paso a Paso antes de Animar

Sigue siempre este flujo en orden cuando uses el MCP de Blender:

### Paso 1: Inspeccionar el Rig, Ejes Locales y Restricciones (Constraints)
Nunca adivines cómo se mueve un hueso. Ejecuta un script para leer:
- Qué huesos tienen restricciones `IK` o `COPY_ROTATION`.
- Cuáles son los ejes locales (`matrix_local`) de cada hueso controlador.

```python
import bpy

arm = bpy.data.objects["Esqueleto_Euoplocephalus"]
for bname in ["Pelvis", "Chest", "Neck", "Head", "Jaw", "IK_Jaw", "IK_Tail_Club"]:
    b = arm.data.bones[bname]
    m = b.matrix_local.to_3x3()
    print(f"{bname:12s} | X={tuple(round(v,2) for v in m.col[0])} | Y={tuple(round(v,2) for v in m.col[1])} | Z={tuple(round(v,2) for v in m.col[2])}")
```

> [!IMPORTANT]
> En muchos rigs, el eje local `X` o `Z` puede estar invertido respecto al mundo. Verifica siempre con el `depsgraph` hacia dónde se desplaza un vértice real cuando cambias un valor.

### Paso 2: Calibrar la Pose Neutral Real (Ejemplo: Cerrar la Boca)
Si el modelo fue esculpido con la boca abierta en `Rest Pose`, encuentra el valor exacto donde los labios/pico superior e inferior hacen contacto sin intersectar la malla:

```python
import bpy

arm = bpy.data.objects["Esqueleto_Euoplocephalus"]
mesh = bpy.data.objects["Euoplocephalus"]
depsgraph = bpy.context.evaluated_depsgraph_get()

ik_jaw = arm.pose.bones["IK_Jaw"]
for dz in [0.0, 0.04, 0.08, 0.10, 0.112, 0.12]:
    ik_jaw.location = (0.0, 0.0, dz)
    bpy.context.view_layer.update()
    em = mesh.evaluated_get(depsgraph).to_mesh()
    # Compara el vértice de la punta inferior con el del pico superior
    print(f"dz={dz:.3f} -> z_inf={em.vertices[1625].co.z:.4f}, z_sup={em.vertices[1626].co.z:.4f}")
    mesh.evaluated_get(depsgraph).to_mesh_clear()
```

Después de medir con código, **confirma visualmente con `look`** acercando la cámara a la cabeza.
- En el *Euoplocephalus*, por ejemplo:
  - `IK_Jaw.location.z = 0.000` -> Boca **abierta** (pose de modelado).
  - `IK_Jaw.location.z = 0.112` -> Boca **naturalmente cerrada**.
  - `IK_Jaw.location.z = 0.102 .. 0.112` -> **Micro-movimiento natural** con la boca cerrada (respiración, inercia, olfateo).
  - `IK_Jaw.location.z = 0.015 .. 0.065` -> Boca **abierta para morder y masticar** (exclusivo de la animación de comer).

---

## 3. Reglas Biomecánicas de Oro (Valores de Referencia)

Usa esta tabla de magnitudes para criaturas cuadrúpedas pesadas (escala ~2 metros de largo):

| Parte del Cuerpo | Canal | Amplitud en *Idle* | Amplitud en *Caminar* | Amplitud en *Acción Fuerte* (Comer / Coletear) |
| :--- | :--- | :--- | :--- | :--- |
| **Pelvis / Pecho** | `location.z` (Altura) | `±0.002` a `±0.003 m` | `±0.005` a `±0.006 m` (2x frec.) | `-0.010` a `-0.022 m` (agacharse/apoyarse) |
| **Pelvis / Pecho** | `location.x` (Lateral) | `±0.002 m` | `±0.006` a `±0.008 m` | `±0.015` a `±0.038 m` (contrapeso) |
| **Pelvis / Pecho** | `rotation_euler.z` (Yaw) | `±0.005 rad` | `±0.012` a `±0.022 rad` | `±0.050` a `±0.085 rad` (torsión) |
| **Cuello (`Neck`)** | `rotation_euler.x` (Pitch) | `±0.010` a `±0.015 rad` | `±0.010` a `±0.018 rad` | `0.13` a `0.19 rad` (bajar al suelo) |
| **Cabeza (`Head`)** | `rotation_euler.x/z` | `±0.015` a `±0.030 rad` | `±0.015` a `±0.024 rad` | `0.15` a `0.22 rad` (bajar / girar) |
| **Mandíbula (`IK_Jaw`)** | `location.z` (Boca cerrada) | `0.104` a `0.112 m` | `0.104` a `0.112 m` (rebote) | `0.100` a `0.114 m` (tensión/olfateo) |
| **Mandíbula (`IK_Jaw`)** | `location.z` (Comer) | *No abrir* | *No abrir* | `0.015 m` (mordisco) y `0.052 <-> 0.113 m` (masticar) |

### Cómo aplicar "Vida" a una Mandíbula Cerrada
Cuando el requerimiento pide que **la boca esté cerrada y solo se abra para comer, pero con movimiento leve para que no se vea estática**:
1. Establece una línea base de cierre (`Z_CLOSED`, p. ej. `0.112`).
2. **En *Idle*:** Haz que la mandíbula baje apenas `4 mm` a `8 mm` (`0.108` - `0.104`) desfasada respecto a la exhalación del pecho, volviendo a `0.112`.
3. **En *Caminar*:** En el fotograma exacto después de que una pata delantera golpea el suelo (frames `8` y `48`), añade un micro-rebote por gravedad (`0.110 -> 0.104 -> 0.112`). La boca nunca llega a abrirse, pero se siente el peso de la mandíbula.
4. **En *Buscar Comida*:** Mientras olfatea a ras de suelo, añade pequeños pulsos rápidos (`0.112 -> 0.101 -> 0.110`) que simulan olfateo o tanteo con el pico sin abrir la boca.
5. **En *Coletear / Amenaza*:** Durante el esfuerzo máximo del coletazo, aprieta ligeramente la mandíbula (`0.114`) y relájala un instante al soltar el aire (`0.100`).
6. **En *Comer* (Única donde abre):**
   - **Anticipación:** Cierra ligeramente mientras baja la cabeza (`0.112 -> 0.106`).
   - **Mordisco amplio:** Abre rápido al llegar a la planta (`0.015`), mantiene un instante (`0.022`) y **cierra de golpe** (`0.114`) al atrapar el bocado.
   - **Tirón (*Tug*):** Mantiene la boca apretada (`0.112`) mientras el cuello tira hacia arriba para arrancar las hojas.
   - **Masticación rítmica:** 3 a 4 ciclos donde abre a media altura (`0.052` a `0.065`) y cierra (`0.113`), acompañados de una levísima oscilación lateral (`IK_Jaw.location.x = ±0.005`) que simula la molienda herbívora.
   - **Tragar:** Levanta ligeramente la cabeza y aprieta la mandíbula (`0.114`) antes de volver al reposo (`0.112`).

---

## 4. Plantilla de Código Limpio para Blender 5.0+ (Layered Actions)

En Blender 5.0+, las curvas de animación viven dentro de `act.layers[].strips[].channelbags[].fcurves`. Usa siempre esta función auxiliar para escribir curvas limpias con `AUTO_CLAMPED` y asegurar que el **primer y último frame sean idénticos** (ciclo perfecto sin saltos):

```python
import bpy

def get_bag(act):
    if hasattr(act, "layers") and act.layers:
        for layer in act.layers:
            for strip in layer.strips:
                if hasattr(strip, "channelbags") and strip.channelbags:
                    return strip.channelbags[0]
    return act

def set_curve(act, bone, prop, idx, kps, interp='BEZIER'):
    """
    Reemplaza o crea una F-Curve limpia.
    Verifica que kps[0][1] == kps[-1][1] para que el loop sea perfecto.
    """
    bag = get_bag(act)
    fcurves = bag.fcurves
    dp = f'pose.bones["{bone}"].{prop}'
    fc = next((f for f in fcurves if f.data_path == dp and f.array_index == idx), None)
    if fc is None:
        fc = fcurves.new(data_path=dp, index=idx)
    else:
        fc.keyframe_points.clear()

    fc.keyframe_points.add(len(kps))
    for i, (f, v) in enumerate(kps):
        kp = fc.keyframe_points[i]
        kp.co = (float(f), float(v))
        kp.interpolation = interp
        if interp == 'BEZIER':
            kp.handle_left_type = 'AUTO_CLAMPED'
            kp.handle_right_type = 'AUTO_CLAMPED'
    fc.update()
    return fc
```

---

## 5. Checklist de Verificación Visual Antes de Entregar

Un buen modelo animador **nunca entrega a ciegas**. Antes de guardar y exportar:

1. **Verifica con `look(mode="frames")`:** Toma una tira de 6 fotogramas clave de cada acción editada (ej. `[1, 18, 27, 39, 46, 88]` en *Comer*) enfocando de cerca la parte modificada.
2. **Comprueba la Continuidad de Ciclo (*Looping*):** Asegúrate de que el valor en el fotograma inicial (`frame 1`) sea **exactamente igual** al del fotograma final (`frame N`) en todos los huesos. En acciones como *Buscar Comida* o *Comer*, vuelve siempre a la pose base al final de la animación para que las transiciones en el motor de juego (VR / Godot / Unity) no den tirones.
3. **Guarda y Exporta:**
   - Ejecuta `bpy.ops.wm.save_mainfile()` para persistir los cambios en el archivo `.blend`.
   - Si el proyecto utiliza archivos `.glb`, exporta con `bpy.ops.export_scene.gltf(filepath=..., export_format='GLB', export_animations=True, export_animation_mode='ACTIONS', export_bake_animation=True)`.
