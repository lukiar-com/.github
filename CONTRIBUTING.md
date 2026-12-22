# Guía de contribución — Lukiar

Bienvenido/a al ecosistema Lukiar. Este documento es la **inducción rápida** de proceso para quien contribuye en los repositorios de la organización `lukiar-com`.

> Los repos de producto son **privados**. El detalle de stack, arquitectura y arranque local vive en la documentación interna de cada repo / workspace. Aquí solo fijamos gobernanza compartida.

---

## Principios

1. **Calidad sobre velocidad ciega** — un PR pequeño y revisable vale más que un megadiff.
2. **Un ticket, un objetivo** — no mezclar features no pedidas ni refactors colaterales.
3. **Repo correcto** — versiona el cambio en el repositorio dueño del componente.
4. **Idioma** — documentación, comentarios y commits en **español**; nombres de código (variables, tipos, archivos) en **inglés**.

---

## Conventional Commits

Formato: `tipo: descripción en español`

| Tipo | Uso |
| ---- | --- |
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de un bug |
| `chore` | Mantenimiento (deps, config, CI) |
| `docs` | Solo documentación |
| `refactor` | Cambio interno sin alterar comportamiento externo |

Ejemplos:

```text
feat: agregar filtro por categoría en el catálogo
fix: corregir validación de sesión en checkout
chore: actualizar dependencias de lint
```

Scope opcional: `feat(pos): …`, `fix(api): …`.

---

## Estrategia de ramas

Rama principal: **`main`**. Los PRs siempre apuntan a `main`.

| Prefijo | Uso |
| ------- | --- |
| `feature/<nombre-tarea>` | Nueva funcionalidad o mejora |
| `fix/<nombre-tarea>` | Corrección de bug |
| `chore/<nombre-tarea>` | Mantenimiento / tooling |
| `docs/<nombre-tarea>` | Solo docs |

```bash
git checkout main && git pull
git checkout -b feature/filtro-catalogo
# … trabajo …
git push -u origin feature/filtro-catalogo
# Abrir PR hacia main (usar plantilla de PR)
```

Reglas:

- Nombre en **kebab-case**, corto y ligado al ticket
- Evitar commits directos a `main` en modo equipo
- Si el cambio cruza varios repos, abre **un PR por repo** y coordina el orden de merge/deploy

---

## Entorno de desarrollo

El onboarding técnico (herramientas, bootstrap, migraciones y comandos de desarrollo) está documentado **dentro de los repositorios privados** a los que tengas acceso.

Si eres parte del equipo y aún no tienes acceso al workspace o a un repo concreto, escríbenos a [admin@lukiar.com](mailto:admin@lukiar.com).

---

## Antes de abrir un PR

1. Rama desde `main` actualizado
2. Commits con Conventional Commits
3. Todo lo que corre el `ci` del repo, probado en local: lint, tipos, pruebas y build
4. Completar la [plantilla de Pull Request](./PULL_REQUEST_TEMPLATE.md)
5. Enlazar el ticket de la tarea
6. Lo que sale junto en un repo va en un solo PR

## Ciclo de un PR

- **Siempre en borrador.** Sube la rama una vez, al terminar, y abre el PR en borrador.
  `## Falta` dice «Nada» si la tarea está terminada y verificada; si no, qué falta, quién lo
  resuelve y cómo se comprueba.
- **El CI corre una vez.** Un borrador no corre el CI. Corre cuando el titular autoriza unir y
  el PR pasa a listo. Si falla, se corrige en local y se relanza una sola vez.
- **Unir lo decide el titular.** Ningún PR se une sin su autorización explícita, también los de
  solo documentación. En los frontends, unir publica en producción.
- **Nada queda sin informar.** Quien abre un PR lo informa al titular con su efecto al unir y una
  recomendación (unir, esperar, completar o cerrar).
- **Vencidos.** Un PR con 14 días sin movimiento se revisa con el titular para retomarlo, unirlo
  o cerrarlo; al cerrarlo se deja un comentario con el motivo.

---

## Reportes y propuestas

- **Bugs:** plantilla [Bug report](./.github/ISSUE_TEMPLATE/bug_report.md)
- **Features:** plantilla [Feature request](./.github/ISSUE_TEMPLATE/feature_request.md)
- **Seguridad:** **no** uses issues públicos — sigue [SECURITY.md](./SECURITY.md) → `admin@lukiar.com`

---

## Código de conducta (resumen)

Trato profesional, feedback constructivo y foco en el producto. Discrepancias técnicas se resuelven con datos, no con ego.

---

## Contacto

- Ingeniería / admin: [admin@lukiar.com](mailto:admin@lukiar.com)
- Producto: [https://lukiar.com](https://lukiar.com)

¡Gracias por contribuir a Lukiar!
