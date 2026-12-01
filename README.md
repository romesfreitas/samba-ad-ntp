# samba-ad-ntp

Script para configurar o Chrony em um controlador de domínio Samba AD no Debian.

## Modos de execução

- **Sem argumentos**: configura apenas o NTP.
- **`--atualizar`**: inicia o fluxo separado de atualização do Debian. Esse modo requer Debian amd64 com systemd em uma máquina virtual ou servidor físico e pode reiniciar o sistema.
