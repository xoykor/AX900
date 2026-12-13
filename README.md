> [!IMPORTANT]
> **Este repositório foi descontinuado e substituído por [`xoykor/aic8800-pcie`](https://github.com/xoykor/aic8800-pcie).**
>
> Todo o desenvolvimento ativo, correções para kernels modernos (Linux 6.x–7.x) e o pacote AUR ([`aic8800-pcie-dkms`](https://aur.archlinux.org/packages/aic8800-pcie-dkms)) agora estão lá.

# AX900 PCIe WiFi 6 + Bluetooth 5.x Linux Driver (`AIC8800D80` / `AIC8800M80P`) — FV-AX900Pro

<p align="center">
  <img src="docs/fv-ax900pro.png" alt="Placa PCIe FV-AX900Pro (AIC8800D80 / AIC8800M80P) WiFi 6 + Bluetooth" width="360">
</p>

Driver Linux completo (WiFi 6 + Bluetooth) para placas PCIe **AX900** baseadas no chipset **AICSemi AIC8800D80 / AIC8800M80P / AIC8800D80X2**, desenvolvido a partir da engenharia reversa do driver Windows funcional (`aicpciewifi_x64.sys` de 2025) e unificado com o SDK Linux para kernels modernos (**Linux 6.x e 7.x+**, GCC e Clang/LLVM + Full LTO).

---

## Arquitetura do Hardware (PCIe + Cabo USB Interno)

Esta placa AX900 utiliza **dois barramentos simultâneos**:
1. **Barramento PCIe (`a69c:8d80`, subsys `0000:0001` = `AIC8800M80P` 1-BAR, ou `a69c:8d90`)**:
   - Responsável pelo **WiFi 6 (802.11ax)** E pela **inicialização do Bluetooth**.
   - Em placas revisão **1-BAR (`AIC8800M80P`, BAR0 de 64 KB)**, o driver configura as janelas iATU na BAR0, faz upload via DMA dos firmwares `fw_adid_8800d80_u02.bin`, `fw_patch_8800d80_u02.bin`, `fw_patch_table_8800d80_u02.bin` (com `btmode=5` co-antena e `btport=1`), habilita o controlador USB interno (`0x40100020 = 0x3`), sobe o firmware combo `fmacfwbt_8800D80_pcie.bin` e inicializa a pilha IPC (`MM_SET_STACK_START_REQ`).
2. **Cabo USB Interno da Placa PCIe (`a69c:8d84` $\rightarrow$ `a69c:8d85`)**:
   - Antes do carregamento do driver PCIe, aparece no USB apenas em modo ROM bootloader (`a69c:8d84`, classe `0xff`).
   - Assim que `aic8800D80_fdrv` inicializa a placa via PCIe, a interface USB interna desconecta `a69c:8d84` e re-enumera automaticamente como **`a69c:8d85`** (controlador HCI Bluetooth USB padrão `0xe0/0x01/0x01`), gerenciado pelo módulo `aic_btusb` com quirks HCI compatíveis com Linux 6.x/7.x.

### Coexistência Segura com Dongles Bluetooth USB Externos
Diferente do instalador original da fabricante (que removia/renomeava `btusb.ko` e derrubava adaptadores Bluetooth externos), este repositório **nunca descarrega, bloqueia ou altera o driver `btusb` do kernel**:
- As regras em `udev/99-ax900-bt.rules` e `udev/ax900-bt-bind.sh` atuam **exclusivamente** sobre dispositivos com `idVendor == a69c` (`8d85` / `8d95` / `8d81`).
- Qualquer dongle USB Bluetooth externo plugado na placa-mãe (ex.: Realtek `0bda:a729`, Intel, CSR) permanece 100% intacto e conectado sem interrupções.

---

## Modos de Compilação conforme o Kernel

- **Kernels com `CONFIG_CFG80211` habilitado (`=m` ou `=y`)**:
  - `aic8800D80_fdrv.ko` compila a pilha completa **WiFi 6 (`wlan0`) + inicializador PCIe do Bluetooth**, junto ao `aic_btusb.ko` (`hciX`).
- **Kernels customizados sem `CONFIG_CFG80211` (`# CONFIG_CFG80211 is not set`)**:
  - O `Makefile` detecta automaticamente a ausência de `CONFIG_CFG80211` e compila `aic8800D80_fdrv.ko` em modo **PCIe Bluetooth Initializer (`aicwf_pcie_bt_only.c`)** + `aic_btusb.ko`, permitindo usar o Bluetooth da placa PCIe normalmente mesmo em kernels sem subsistema WiFi (e caso haja DKMS instalado, o módulo completo com WiFi 6 também já fica compilado para os demais kernels instalados que possuam `CONFIG_CFG80211=m`).

---

## Instalação Rápida

```bash
chmod +x install.sh uninstall.sh udev/ax900-bt-bind.sh
sudo ./install.sh
```

O script `install.sh`:
1. Copia os firmwares de `fw/aic8800D80` e `fw/aic8800D80X2` para `/lib/firmware/`.
2. Instala a regra udev isolada (`99-ax900-bt.rules`) para vincular apenas `a69c:8d85` ao `aic_btusb`.
3. Registra e compila os módulos via **DKMS** para todos os kernels instalados (ou via `make install` caso DKMS não esteja instalado).
4. Carrega `aic_btusb` e `aic8800D80_fdrv` imediatamente, sem reiniciar o serviço Bluetooth e sem afetar outros adaptadores USB.

### Verificação Pós-Instalação

```bash
lspci -nnk -d a69c:
lsusb -d a69c:
bluetoothctl list
```

Você verá:
- `06:00.0` (`a69c:8d80`) usando `Kernel driver in use: aic8800_pci_drv`
- USB interno da placa convertido de `a69c:8d84` para **`a69c:8d85`**
- O novo controlador Bluetooth listado em `bluetoothctl list` (preservando `hci0` caso você já tenha outro dongle USB conectado)

### Desinstalação

```bash
sudo ./uninstall.sh
```
