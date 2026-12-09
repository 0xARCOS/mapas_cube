# mapas_cube

Colección de mapas `.cub` para probar **cub3D**, el raycaster estilo Wolfenstein 3D del cursus de 42.

![42](https://img.shields.io/badge/42-cub3D-000000?style=for-the-badge&logo=42&logoColor=white)
![Formato](https://img.shields.io/badge/formato-.cub-555555?style=for-the-badge)

## Descripción

Este repositorio solo contiene archivos de escena en el formato `.cub` que pide el subject de cub3D. Son laberintos
grandes y cerrados pensados para probar el parser, el raycasting y el movimiento del jugador en recorridos largos.

## Mapas incluidos

| Archivo    | Tamaño (filas x columnas) | Suelo (F)     | Techo (C)     | Orientación inicial |
|------------|---------------------------|---------------|---------------|---------------------|
| `map1.cub` | 35 x 35                   | `18,8,44`     | `101,31,87`   | `N`                 |
| `map2.cub` | 41 x 40                   | `255,0,127`   | `0,255,200`   | `N`                 |
| `map3.cub` | 40 x 44                   | `255,0,255`   | `0,255,255`   | `N`                 |

## Formato

Cada archivo empieza con los identificadores de texturas y colores, y después el mapa:

```
NO ./textures/north.xpm
SO ./textures/south.xpm
WE ./textures/west.xpm
EA ./textures/east.xpm
F 18,8,44
C 101,31,87
1111111...
1000000...
```

- `NO`, `SO`, `WE`, `EA`: ruta a la textura `.xpm` de cada orientación de pared.
- `F` / `C`: color RGB del suelo y del techo.
- Mapa: `1` es pared, `0` es espacio libre y `N`/`S`/`E`/`W` marca la posición y orientación inicial del jugador.
  Todos los mapas están cerrados por paredes.

## Uso

Las rutas de textura son relativas (`./textures/*.xpm`), así que hay que lanzar cub3D desde un directorio que tenga
la carpeta `textures/` con esos cuatro archivos (no se incluyen aquí):

```bash
git clone https://github.com/0xARCOS/mapas_cube.git
cp mapas_cube/*.cub ruta/a/cub3D/maps/
cd ruta/a/cub3D
./cub3D maps/map1.cub
```

## Notas

- En `map1.cub` la fila donde aparece el jugador tiene una columna menos que el resto (34 en lugar de 35). Sigue
  cerrada por un `1`, pero sirve también para comprobar que el parser acepta filas de longitud irregular.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
