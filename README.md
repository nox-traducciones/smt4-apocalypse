# Shin Megami Tensei IV: Apocalypse en español

Traducción fan al español neutro de *Shin Megami Tensei IV: Apocalypse*, basada en la versión oficial en inglés, para Nintendo 3DS (versión europea).
Los textos integrados en las texturas permanecen en inglés.

> Proyecto de fans, sin relación con Atlus ni con Nintendo. **No incluye el juego**: el instalador arma la traducción a partir de tu propia copia.

## Instalar

<!-- loc:install -->
**Requisitos:**

- Copia propia de la versión europea (`EUR`) del juego. No sirve la versión USA ni JPN.
- Archivo `.3ds` o `.cxi` descifrado.

**Windows:**

1. Descarga `smt4a-esp-install.exe` de la [última versión](https://github.com/nox-traducciones/smt4-apocalypse/releases/latest).
2. Ábrelo con doble clic, arrastra tu `.3ds` a la ventana y pulsa **Enter**.
3. Abre la copia generada `NOMBRE (Español).3ds` en Azahar o Citra.

- No hace falta Python y tu copia original no se modifica.

<details>
<summary>Linux o macOS</summary>

1. Descarga el repositorio y abre una terminal en su carpeta.
2. Ejecuta el instalador e indica (o arrastra) la ruta de tu `.3ds`:

```sh
python3 install.py
```

- Se crea una copia traducida `NOMBRE (Español).3ds` junto a la original.

</details>

<details>
<summary>3DS con Luma3DS</summary>

1. Descarga el repositorio y ejecuta el comando de abajo para instalar la traducción como mod en tu tarjeta SD.
2. Enciende la consola manteniendo **SELECT** para abrir Luma3DS y activa **Enable game patching**.

```sh
python3 install.py --rom TU_JUEGO.3ds --target sd --folder RAÍZ_DE_LA_SD
```

- La raíz de la SD es la letra de unidad en Windows (`E:\`), `/media/TU_USUARIO/NOMBRE_SD` en Linux o `/Volumes/NOMBRE_SD` en macOS.

</details>
<!-- /loc:install -->

## Avance

<!-- loc:progress -->
| Sección | Líneas | Traducidas | Avance |
|---|---:|---:|---:|
| Interfaz | 688 | 688 | 100,0 % |
| Historia | 2.409 | 2.409 | 100,0 % |
| Secundarias | 1.085 | 1.085 | 100,0 % |

**Propio de este juego**

| Sección | Líneas | Traducidas | Avance |
|---|---:|---:|---:|
| Tablas | 6.757 | 6.757 | 100,0 % |
| Datos | 2.599 | 2.599 | 100,0 % |
| Negociaciones | 5.847 | 5.847 | 100,0 % |
| Demonios en combate | 1.973 | 1.973 | 100,0 % |
| Contenido descargable | 488 | 488 | 100,0 % |
| Ejecutable | 1.016 | 1.016 | 100,0 % |
<!-- /loc:progress -->

## Documentación

<!-- loc:docs -->
Localización: [Glosario](GLOSSARY.md) · [Personajes](characters/) · [Estilo](STYLE.md) · [Decisiones](DECISIONS.md)\
Desarrollo: [Plan](PLAN.md) · [Técnica](TECH.md) · [Herramientas](tools/README.md) · [Pendientes](PENDING.md)
<!-- /loc:docs -->
