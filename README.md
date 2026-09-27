# Pós-formatação

Este repositório contém os arquivos de configuração essenciais e o guia passo a passo para restaurar o ambiente de desenvolvimento e garantir a estabilidade elétrica da APU AMD Radeon após uma formatação limpa no CachyOS.

Siga estes passos exatamente na ordem descrita após reinstalar o sistema operacional.

1. Copia o perfil de energia e gerenciamento do driver amdgpu
```bash
sudo cp system/amdgpu.conf /etc/modprobe.d/
```

2. Copia a regra do udev que força o Dynamic Power Management em 'low' no boot
```bash
sudo cp system/30-amdgpu-low-power.rules /etc/udev/rules.d/
```

3. Copia a configuração do mkinitcpio para garantir o Early KMS (carregamento precoce do driver)
```bash
sudo cp system/mkinitcpio.conf /etc/
```

4. Para que o Kernel reconheça o driver de vídeo integrado embutido logo no coração do boot, recrie as imagens de inicialização
```bash
sudo mkinitcpio -P
```

5. Substitua os arquivos de layout do desktop para trazer de volta a barra superior estilo GNOME e a Dock flutuante inferior adaptada ao tema
```bash
cp -r interface/* ~/.config/
```

6. Após concluir todos os comandos acima reinicie
```bash
systemctl reboot -i
```
