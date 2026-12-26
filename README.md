# Parche de traducción al castellano de *Shiro to kuro no densetsu (la leyenda de la luz y la oscuridad) - Hyakki* (MSX)
Traducción completa no oficial al castellano del juego *Shiro to kuro no densetsu: Hyakki hen* (Soft Wing, 1985) de MSX, que salió en versión de cinta de casete y en una recopilación en disquete. En este caso se ha hecho a partir de la versión de disquete. Dicho juego es la primera entrega de la saga y es un *Adventure Game*, tal como se definía en la época.

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo. Se ha probado su funcionamiento en el emulador openMSX con un Sony HB-F500 (MSX2 japonés).

## Portadas
| | |
|---|---|
| ![Pantalla de título](capturas/cf_raw20190930-0008.webp) | ![Portada de la edición recopilatoria en formato disquete](capturas/shiro_soshu.png) |
| Portada del juego en la edición en cinta de cassete | Portada de la edición recopilatoria en formato disquete |

## Capturas
| | |
|---|---|
| ![Pantalla de título](capturas/captura_1.png) | ![Primera aparición de Hyakki](capturas/captura_2.png) |
| Pantalla de título | Primera aparición de Hyakki |
| ![Espacio en rojo](capturas/captura_3.png) | ![Belgarder](capturas/captura_4.png) |
| Espacio en rojo | Belgarder |

## Qué necesitas

El juego correspondiente a la recopilación de la saga en formato DSK, exactamente este:

| | Valor |
| --- | --- |
| Nombre habitual | `Legend of White and Black Compilation - Hyakki-Hen (1991)(Soft Studio WING).dsk` |
| Tamaño | 737 280 bytes |
| CRC32 | `962ffefe` |
| MD5 | `8628015bd2155e7b6f17b5c83497468b` |
| SHA-1 | `9ff194aa42cf4a5e5381a7ccae0153bfc51ebb38` |

El parche es [`releases/SKD_Hyakki_ES_v1.0.ips`](releases/SKD_Hyakki_ES_v1.0.ips), también disponible en la página de la release v1.0.

## Cómo aplicar el parche

Elige una de estas formas:


**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `7142002c` |
| MD5 | `617e8ff81543642f2f9f0a15177b8366` |
| SHA-1 | `152c013a8cbb4efaa21c25f4621356bb71568ee2` |

## Qué hay en el repositorio

- `releases/SKD_Hyakki_ES_v1.0.ips`: el parche.
- `docs/`: solución, notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F500 (emulador openMSX), aplicando la solución que se encuentra en el fichero de [solución](docs/solucion.pdf).

## Créditos

* **Juego original:** 白と黒の伝説 ～百鬼編～ (Shiro to kuro no densetsu: Hyakki), Soft Studio Wing, 1985.
* **Traducción inicial y corrección de bugs:** Claude.
* **Traducción final, revisión y edición:** randamhajile.
* **Imágenes de carátula:** Escaneos obtenidos con fines informativos y de preservación cultural a través de [Game Preservation Society (gamepres.org)](https://gamepres.org).
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
