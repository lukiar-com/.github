<!-- Abre el PR en borrador: su CI corre una vez, cuando el titular autoriza unir.
Unir un PR siempre lo decide el titular. Estas secciones le dan lo que necesita
para decidir; no cambies sus títulos, porque la cola de PR de la organización los lee. -->

## Qué cambia

<!-- ¿Qué cambia y por qué? 2–5 oraciones. Enfócate en el impacto, no en el diff línea a línea. -->

## Efecto al unir

<!-- Publica en producción (frontend) · el Deploy prod espera la aprobación del titular (backend) · sin deploy.
Agrega migraciones, orden entre repos o cambios visibles para los clientes. -->

## Depende de

<!-- PR que deben unirse antes (por ejemplo, lukiar-saas-backend#125) o «Nada». -->

## Falta

<!-- «Nada» si el PR está terminado y verificado. Si no, una línea por pendiente con qué falta,
quién lo resuelve y cómo se comprueba. -->

## Ticket / issue

- Ticket: <!-- enlace a Linear / GitHub Issue / etc. -->
- Tipo: <!-- feat | fix | chore | docs | refactor -->

## Cambios principales

-
-
-

## Cómo se verificó

<!-- Pruebas, comandos y recorridos hechos; lo que no se pudo probar. -->

### Checklist de QA (obligatorio)

#### Verificación local

- [ ] Probé el flujo afectado en el entorno de desarrollo del equipo
- [ ] No rompí contratos públicos ni integraciones entre servicios (si aplica)
- [ ] Revisé migraciones / seeds / variables de entorno tocadas (si aplica)

#### Calidad de código

- [ ] Lint pasa en el/los paquetes modificados
- [ ] Tests relevantes pasan (unitarios / integración según el repo)
- [ ] Tipado / build OK según el stack del repo

#### Revisión

- [ ] Diff acotado al ticket (sin refactors no solicitados)
- [ ] Commits siguen [Conventional Commits](./CONTRIBUTING.md#conventional-commits) en español
- [ ] Documentación actualizada si el cambio altera comportamiento o contratos
- [ ] Sin secretos, `.env` ni credenciales en el PR

## Plan de prueba (revisor)

1.
2.
3.

## Notas / riesgos

<!-- Breaking changes, deploy ordenado multi-repo, feature flags, rollback, etc. -->

## Capturas (si aplica UI)

<!-- Antes / después o enlace a Loom -->
