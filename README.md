# samba-ad-ntp

Script para configurar o Chrony em um controlador de domínio Samba AD no Debian.

## Modos de execução

- **Sem argumentos**: configura apenas o NTP.
- **`--atualizar`**: inicia o fluxo separado de atualização do Debian. Esse modo requer Debian amd64 com systemd em uma máquina virtual ou servidor físico e pode reiniciar o sistema.

## Validação após a configuração

Execute no controlador de domínio:

```bash
systemctl status chrony --no-pager
chronyc tracking
chronyc sources -v
```

Verifique se o serviço está ativo, se existe uma fonte selecionada (marcada com `*` em `chronyc sources`) e se o estado de sincronização em `chronyc tracking` é normal. Uma fonte selecionada não garante, por si só, que os clientes do domínio estejam sincronizados.

Em uma estação Windows ingressada no domínio, execute `w32tm /query /source` e `w32tm /query /status` para verificar a origem e o estado da sincronização.

## Cuidados em produção

Antes de executar `--atualizar`, confirme a existência de um backup recuperável do domínio, programe uma janela de manutenção e verifique a disponibilidade dos demais controladores, quando houver. O modo de atualização pode reiniciar o servidor. Não execute simultaneamente em todos os controladores do domínio.
