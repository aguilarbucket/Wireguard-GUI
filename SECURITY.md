# Seguridad

## Estado de la imagen publicada

`latest` y `0.2.0-security.20261209` apuntan al índice `sha256:dd168ef4770aead7ff882b784f193a15635243ff7bd0d7e551c72a24e6b3b2dc` para Linux amd64. `beta` conserva el índice anterior, `sha256:25b0a19567e35cfac2e83ed98b5815b2f6cb2d3b75d46856150794fe42ff3845`. Consulte el [informe de auditoría](docs/scout-audit/2026-12-09/INFORME.md) y el [OpenVEX del manifiesto publicado](docs/scout-audit/2026-12-09/wireguard-gui.vex.json).

La [validación del 11 de diciembre de 2026](docs/scout-audit/2026-12-11/INFORME.md) registró 0 alertas críticas y 3 altas en Scout. Alpine 3.24 confirma que las revisiones instaladas ya corrigen las tres altas. Los tres avisos de Coreutils siguen en seguimiento.

Para instalaciones nuevas use `latest`. Para despliegues críticos fije un digest validado.

## Reporte responsable

No publique la interfaz HTTP directamente en Internet. Use HTTPS, restricción de red y una contraseña única. Los QR, archivos `.conf`, `state.db`, `wg0.conf` y backups contienen secretos.

Para reportar una vulnerabilidad, use [GitHub Security Advisories](https://github.com/aguilarbucket/Wireguard-GUI/security/advisories/new) o un canal privado del mantenedor. No abra un issue público con claves, configuraciones, endpoints ni logs completos. Incluya versión o digest, impacto, pasos mínimos de reproducción y una propuesta de mitigación cuando sea posible. Revoque inmediatamente cualquier cliente cuya clave haya sido expuesta.

## Modelo de privilegios

El despliegue soportado concede únicamente `NET_ADMIN`. Una solicitud de `privileged`, del socket Docker o de capabilities adicionales debe tratarse como un cambio de seguridad y justificarse por separado.
