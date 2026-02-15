# Transformação de Dongle LTE 4G (MSM8916) em Dispositivo Linux

Este repositório documenta o processo de transformação de modems USB 4G genéricos (série Zhihe), baseados no chipset **Qualcomm MSM8916**, em computadores de uso geral rodando **postmarketOS** com kernel mainline. 

Com um custo aproximado de **R$ 30,00**, esses dispositivos se tornam uma das opções mais baratas para rodar Linux em arquitetura ARM64, dado que se trata de um chipset que já foi usado em dispositivos como o moto G3, moto G4 play, Xiaomi Redmi 2. Que possui specs de 4cpus 512mb de RAM, bluetooth, wifi 2.4Ghz e no nosso caso para os modem 4G vem em torno de 4GB de armazenamento , permitindo o uso como servidores leves, roteadores customizados ou dispositivos de automação.

## 📁 Arquivos Incluídos

*   `qhypstub-test-signed.mbn`: Substituta da firmware `hyp`. Permite rodar Linux em EL2 (necessário para KVM).
*   `tz.mbn`: TrustZone firmware necessária para o boot.
*   `emmc_appsboot-test-signed.mbn`: O bootloader `lk1st` (baseado no `lk2nd`), compilado e assinado para este hardware.
*   `generic-zhihe.img`: Imagem base do postmarketOS.
*   `persist.bin`: Imagem da partição persist (contém dados críticos como endereço MAC e calibração de Wi-Fi).
*   `zhihe_backup/`: **BACKUP ORIGINAL**. Contém todas as partições de fábrica. **Não delete estes arquivos.**

## 🛠 Pré-requisitos e Preparação

1.  **Sistema Operacional:** É altamente recomendável realizar este procedimento utilizando um computador com **Linux**.
2.  **Hardware:** Um dongle USB 4G com chipset MSM8916.
3.  **Entrando no Modo EDL (Emergency Download Mode):**
    *   Mantenha o botão de **reset** pressionado e plugue o dispositivo no USB.
    *   **Identificação:** Os LEDs do dongle devem permanecer **apagados**.
    *   **Verificação:** No terminal Linux, execute `lsusb`. O dispositivo deve aparecer como:
        `Bus XXX Device XXX: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)`
    *   **Sem botão?** Se o seu modelo não possuir botão de reset, você precisará abrir o dispositivo, localizar os **Test Points** e fazer um jumper (curto-circuito) neles enquanto pluga no USB. Consulte a Wiki do postmarketOS para fotos dos pontos de cada modelo.
4.  **Ferramenta EDL:** Certifique-se de ter o [edl](https://github.com/bkerler/edl) instalado e configurado.

---

## 🚀 Tutorial Passo a Passo

### 0. Backup do original
para guardar as informações por motivos de segurança é altamente recomendavel que faça um backup do sistema original de fabrica.
```bash 
edl rl zhihe_backup
```

### 1. Preparação e Flash Inicial (Modo EDL)

Primeiro, instalamos os bootloaders necessários para que o dispositivo aceite o kernel mainline e o postmarketOS.

```bash
# Grava os bootloaders e a imagem base
edl w hyp qhypstub-test-signed.mbn 
edl w tz tz.mbn
edl w aboot emmc_appsboot-test-signed.mbn
edl w userdata generic-zhihe.img

# Reinicia o dispositivo
edl reset
```

após a instalação já deve ser possivel usar o dispositivos porem o armazenamento será limitado a 2GB de memoria ROM. O arquivo em quetão neste repositorio o acesso deve ser feito via ssh ( usuario linux e senha password )

### 2. Configuração do Sistema (Modo Debug)

Após o reboot, o dispositivo deve ser reconhecido como uma interface de rede. Se ele entrar em modo de emergência ou shell de debug:

1.  Acesse via SSH (IP padrão geralmente `172.16.42.1`).
2.  Edite o arquivo de configuração do dispositivo:
    ```bash
    sudo vim /etc/deviceinfo
    ```
3.  Adicione/Garanta a seguinte linha no `deviceinfo_kernel_cmdline_append`:
    ```bash
    deviceinfo_kernel_cmdline_append="pmos.debug-shell PMOS_NOSPLASH"
    ```
4.  Atualize o initramfs e reinicie:
    ```bash
    sudo mkinitfs
    sudo reboot 
    ```

### 3. Reparticionamento do eMMC

Para aproveitar todo o espaço do dispositivo (normalmente 4GB ou 8GB), precisamos remover as partições inúteis do Android e redimensionar as do Linux.

1.  Acesse novamente via Telnet: `telnet 172.16.42.1`
2.  Abra o utilitário de partições:
    ```bash
    parted /dev/mmcblk0
    ```
3.  No `parted`:
    *   Remova as partições desnecessárias (exceto a de boot).
    *   Redimensione a partição de boot para o tamanho desejado (ex: até 3869MB).
    *   Crie a nova partição para o `persist`.
    ```bash
    resizepart <numero_do_boot> 3869
    mkpart persist ext4 3870M 100%
    quit
    ```

### 4. Finalização do Flash

De volta ao computador host, em modo EDL, gravamos a partição de persistência e garantimos que o boot esteja correto:

```bash
edl w persist persist.bin 
edl w boot generic-zhihe.img
edl reset
```

---

## 🆘 Recuperação (Caso algo dê errado)

Se o dispositivo parar de responder ou entrar em "brick", você pode restaurar a tabela de partições original e todos os dados de fábrica usando os arquivos da pasta `zhihe_backup`.

```bash
# Restaura a tabela de partições (GPT)
edl w gpt zhihe_backup/gpt_main0.bin

# Restaura todas as partições do backup
edl wl zhihe_backup/
```

## 🔗 Referências

*   [postmarketOS Wiki - Zhihe series LTE dongles](https://wiki.postmarketos.org/wiki/Zhihe_series_LTE_dongles_(generic-zhihe))
*   [qhypstub Project](https://github.com/msm8916-mainline/qhypstub)
*   [lk2nd Bootloader](https://github.com/msm8916-mainline/lk2nd)

---
*Manual esquematizado para uso futuro. Mantenha os arquivos .mbn e .img seguros neste diretório.*
