# Thinbox ReBarBDS — protocolo para agentes de IA

Guia para instalação reversível de Resizable BAR em plataformas UEFI antigas, sem gravar a ROM SPI. Leia integralmente antes de executar. O agente deve realizar o diagnóstico, preparar os arquivos, instalar, reiniciar mediante autorização e comprovar o resultado. Não apenas entregar comandos ao usuário quando possuir acesso administrativo autorizado.

## 1. Selecionar o perfil

- M83/Q85: driver UEFI x64 nativo K4, carregado por Driver#### e DriverOrder. Windows Boot Manager continua intacto. O componente ajusta recursos PCI/ACPI em memória durante o boot.
- H81 e Q77: exigir pacote específico do modelo e firmware. Identificar se é driver nativo ou aplicativo encadeador e seguir seu manifesto. Não reutilizar offsets, GUIDs privados ou binário K4 indiscriminadamente.
- Outros modelos: compatibilidade não estabelecida. Não improvisar patches nem gravar SPI.

### Manifesto K4 (M83/Q85)

Arquivo: M83ReBarBds-K4.efi; tamanho 17408 bytes.
SHA-256 do arquivo: `168bdd32bb459f4fc185ff1f82ac183b26bae40f4be0a8c877e3022937762ee5`.
Digest PE/COFF SHA-256 para Secure Boot: `7332cbd156301b76b26cb3996474d94e8f5da7ef999923ff638fd0b7c6335a61`.
Caminho ESP: `\EFI\M83ReBarK4\M83ReBarBds-K4.efi`.
Descrição: M83 ReBAR BDS.
GUID privado: `941b7ab1-21db-4e2a-9215-9fe92ad13001`.
Variáveis: M83BdsMode (byte 0 desativado, 1 teste de um boot, 2 persistente), M83BdsTrace, M83BdsDetail.

**Dependência:** este guia não contém o executável ou fonte. Obtenha o binário autorizado do proprietário e confirme o hash; não baixe um arquivo aleatório de nome semelhante. Sem o binário correto, interrompa antes de alterar a máquina.

## 2. Diagnóstico inicial (somente leitura)

PowerShell elevado:
```powershell
Get-CimInstance Win32_BaseBoard | fl Manufacturer,Product,Version
Get-CimInstance Win32_BIOS | fl Manufacturer,SMBIOSBIOSVersion
Get-CimInstance Win32_VideoController | ft Name,Status,ConfigManagerErrorCode
Get-Disk | ft Number,FriendlyName,PartitionStyle
Get-Partition | ft DiskNumber,PartitionNumber,DriveLetter,GptType,Size
Confirm-SecureBootUEFI
bcdedit /enum firmware /v
manage-bde -status
nvidia-smi -q -d MEMORY
```

Linux no alvo, inicializado em UEFI:
```bash
test -d /sys/firmware/efi/efivars || exit 1
sudo dmidecode -t baseboard -t bios
lsblk -o NAME,PATH,PTTYPE,PARTTYPE,PARTUUID,FSTYPE,SIZE,MOUNTPOINTS
sudo efibootmgr -v
sudo efibootmgr -r -v
sudo lspci -nnvv
mokutil --sb-state
```

Confirmar UEFI x64, GPU/VBIOS com capacidade ReBAR, BAR original, topologia PCI, janela MMIO de 64 bits, compatibilidade ACPI e ESP correta. CSM desativado quando suportado. Não presuma que o chipset determina sozinho a compatibilidade.

## 3. Backup e recuperação

Obter autorização para alterações ESP/NVRAM e para reinicializações. Garantir acesso físico ao setup e mecanismo de recuperação de DriverOrder; o menu de boot pode não ignorar drivers. Guardar chave de recuperação BitLocker fora da máquina e suspender protetores apenas se autorizado. Copiar ESP integralmente para mídia separada. Registrar PARTUUID, BootOrder, BootCurrent, BootNext, DriverOrder, entradas Boot#### e Driver#### com bytes e atributos, variáveis privadas relevantes. Preservar carregador original. Exportar bases Secure Boot completas, sem divulgar chaves privadas.

```powershell
$backup = 'C:\ReBarBDS-Backup'
New-Item -ItemType Directory -Force $backup | Out-Null
foreach ($n in 'PK','KEK','db','dbx') {
    $v = Get-SecureBootUEFI -Name $n -ErrorAction Stop
    [IO.File]::WriteAllBytes((Join-Path $backup "$n.esl"), $v.Bytes)
}
Get-FileHash "$backup\*.esl" -Algorithm SHA256
```

No Linux use efi-readvar para exportar ESLs. Arquivos efivarfs possuem quatro bytes de atributos antes do payload. No Windows, bcdedit não enumera Driver#### adequadamente: usar GetFirmwareEnvironmentVariableExW com SeSystemEnvironmentPrivilege. Não alterar nada se a restauração não for viável.

## 4. Instalar o arquivo EFI

Confirmar letra livre e ESP correta. Validar hash e tipo PE/COFF antes de copiar.

```powershell
mountvol S: /S
Get-ChildItem S:\EFI
Test-Path S:\EFI\Microsoft\Boot\bootmgfw.efi
Get-FileHash .\M83ReBarBds-K4.efi -Algorithm SHA256
New-Item -ItemType Directory -Force S:\EFI\M83ReBarK4 | Out-Null
Copy-Item .\M83ReBarBds-K4.efi S:\EFI\M83ReBarK4\
Get-FileHash S:\EFI\M83ReBarK4\M83ReBarBds-K4.efi -Algorithm SHA256
```

Nunca sobrescrever bootmgfw.efi, BOOTX64.EFI, BCD ou arquivos alheios. Para um perfil encadeador, copiar as dependências verificadas em diretório próprio.

## 5. Secure Boot

Manter a proteção ativa no estado final. Autorizar exclusivamente o arquivo necessário, preservando PK, KEK, dbx e todos os registros originais de db. Não usar hash comum do arquivo como digest PE/COFF.

```bash
hash-to-efi-sig-list M83ReBarBds-K4.efi K4.esl
xxd -p -s 44 -l 32 K4.esl
```

Comparar digest com manifesto; ESL SHA256 de uma entrada: 76 bytes, tipo GUID c1c41626-504c-4092-aca9-41f936934328, header 0, assinatura 48 bytes (GUID proprietário de 16 bytes + hash de 32). Validar estrutura de todas as listas, ausência de revogação em dbx e evitar duplicatas. Preparar db-new como db original concatenada ao ESL exclusivo. Preferir cadastro individual pelo setup oficial ou atualização autenticada pelo proprietário da KEK.

Se o firmware exigir Setup Mode, usar exclusivamente a função oficial do setup com autorização, backups verificados e recuperação disponível. Confirmar SetupMode=1 e SecureBoot=0; simplesmente desligar Secure Boot não equivale a Setup Mode. Restaurar dbx, KEK, db-new e PK original **nessa ordem, PK sempre por último**. Usar importação oficial ou Set-SecureBootUEFI se suportado. Exemplo individual, somente em Setup Mode autorizado:

```powershell
$time = [DateTime]::UtcNow.ToString('yyyy-MM-ddTHH:mm:ssZ')
# Set-SecureBootUEFI -Name db -Time $time -Content ([IO.File]::ReadAllBytes('C:\ReBarBDS-Backup\db-new.esl')) -ErrorAction Stop
```

Reler cada variável e comparar bytes. Se falhar antes de restaurar PK, restaurar todas as bases originais e parar. Depois do reboot verificar SecureBoot=1, SetupMode=0, PK/KEK/dbx idênticos e db com somente a diferença planejada. Nunca apagar dbx, cadastrar certificado desconhecido ou deixar proteção desativada. Não confundir Shim/MOK com confiança nativa do firmware.

## 6. Registrar Driver#### (K4)

Não alterar BootOrder, BootNext ou Windows Boot Manager. Criar entrada Driver#### ativa para a ESP real e incluir em DriverOrder, preservando outros drivers. Em Linux UEFI, substituir DISCO e NUMERO_ESP pelos valores descobertos:

```bash
sudo efibootmgr -r -v
sudo efibootmgr -r -c --full-dev-path -d /dev/DISCO -p NUMERO_ESP -L 'M83 ReBAR BDS' -l '\EFI\M83ReBarK4\M83ReBarBds-K4.efi'
sudo efibootmgr -r -v
sudo efibootmgr -v
```

Confirmar suporte do firmware/ferramenta ao device path completo e verificar a entrada efetiva. No Windows, usar helper local revisável com GetFirmwareEnvironmentVariableExW/SetFirmwareEnvironmentVariableExW e SeSystemEnvironmentPrivilege, ou setup com Add Driver Option. GUID global: 8be4df61-93ca-11d2-aa0d-00e098032b8c. EFI_LOAD_OPTION: UINT32 atributos little endian (ACTIVE=1), UINT16 comprimento FilePathList, descrição UTF-16LE terminada em NUL, device path real terminado por End Entire, dados opcionais do pacote. DriverOrder: lista UINT16 little endian. Atributos de variável normalmente 7 (NV|BS|RT), preservar os reais. Na mesma ESP, pode restaurar EFI_LOAD_OPTION salvo após confirmar a partição e caminho; em ESP nova reconstruir o device path. Nunca copiar GUIDs de partição ou número Driver0000 de outra máquina. Não usar bcdedit para simular Driver####.

Configurar M83BdsMode=1 (byte 01, GUID privado do manifesto, atributos 7) via API de firmware ou efivarfs. Relê-lo antes do reboot. Para um pacote de outro perfil que seja aplicativo EFI, usar Boot#### e primeiro teste via BootNext, mantendo boot direto do SO; não usar Driver#### para aplicativo.

## 7. Validação e promoção

Reiniciar somente com autorização. K4 em modo 1 volta a 0 após a tentativa de um boot. Verificar o resultado do boot atual, não logs antigos.

```powershell
Confirm-SecureBootUEFI
Get-CimInstance Win32_VideoController | ft Name,Status,ConfigManagerErrorCode
nvidia-smi -q -d MEMORY
nvidia-smi -q -x
bcdedit /enum firmware /v
```

Linux: lspci -vv -s DOMINIO:BARRAMENTO:DISPOSITIVO.FUNCAO e nvidia-smi para NVIDIA. Critérios:
- GPU operacional, ConfigManagerErrorCode=0 no Windows.
- BAR realmente dimensionado; para configuração de 8 GiB, BAR1 Total=8192 MiB. Não confundir BAR com VRAM.
- Recursos PCI e janela ACPI coerentes, tabelas válidas sem sobreposição.
- K4 M83BdsDetail: formato 2, etapa 0xF e status EFI_SUCCESS=0 (três primeiros UINT64 little endian). Validar dados do boot atual; demais campos dependem da versão.
- Secure Boot ativo, SetupMode=0, bases originais preservadas exceto autorização específica.
- Sistema inicializa normalmente e suporta teste de carga 3D.

Somente após aprovação de todos os critérios: M83BdsMode=2, leitura de volta e nova reinicialização autorizada para confirmar persistência. Para aplicativo encadeador promover a entrada validada mantendo opção direta do SO. Desmontar ESP (mountvol S: /D) e reativar protetores suspensos. Não promover se houver código 12/43, BAR errado, falha ACPI ou instabilidade.

## 8. Remoção temporária / instalação do zero para demonstração

1. Preservar externamente binário, hashes, backups ESP, NVRAM e bases Secure Boot.
2. K4: escrever M83BdsMode=0 e remover somente a entrada correspondente de DriverOrder/Driver####. Exemplo Linux: sudo efibootmgr -r -b XXXX -B (XXXX identificado na máquina). Comparar ordem anterior e posterior. Para aplicativo encadeador selecionar boot direto do SO e retirar somente a entrada do aplicativo.
3. Reiniciar e comprovar BAR original, GPU funcional, Secure Boot ativo.
4. Remover somente o diretório EFI próprio do componente, mantendo backup externo.
5. Para uma reinstalação realmente limpa, remover também o registro de confiança exclusivo do componente em db, somente se autorizado e com método de restauração comprovado. Analisar ESLs pelo tipo e digest; preservar todas as outras assinaturas e ajustar o tamanho da lista se necessário. Usar exclusão individual oficial ou seção 5 com db sem o registro específico. Se isso não for seguro, manter a autorização e declarar que a demonstração não parte de confiança zerada.
6. Registrar o estado inicial e repetir seções 2–7 para a filmagem. Mostrar BAR antes/depois, Secure Boot ativo e persistência em reboot. Nunca mostrar senhas ou chaves privadas.

## 9. Falhas e reinstalação do SO

Se o boot falhar, usar recuperação física e restaurar apenas alterações realizadas. Selecionar outra Boot Option pode não pular DriverOrder; prever recuperação de driver antes da instalação. Se a ESP mudou após reinstalação do Windows, reconstruir device path e verificar hash. Se db ainda confia no arquivo exato, não repetir matrícula de chaves. Não realizar flash SPI, patches genéricos de ACPI, desativação de revogações ou alterações não verificáveis.

## 10. Relatório final do agente

Tabela antes/depois: placa, firmware, GPU, BAR1, status GPU, Secure Boot, Setup Mode, entrada EFI e caminho. Informar hashes, alterações reais de NVRAM, resultado do teste de um boot, teste persistente e recuperação. Distinguir fatos observados de expectativas. Se o acesso ou binário faltar, informar o bloqueio em vez de alegar sucesso.

## Referências

- [UEFI Specification](https://uefi.org/specifications)
- [efibootmgr](https://github.com/rhboot/efibootmgr)
- [efitools](https://github.com/mjg59/efitools)
- [Set-SecureBootUEFI](https://learn.microsoft.com/powershell/module/secureboot/set-securebootuefi)
- [GetFirmwareEnvironmentVariableExW](https://learn.microsoft.com/windows/win32/api/winbase/nf-winbase-getfirmwareenvironmentvariableexw)
- [SetFirmwareEnvironmentVariableExW](https://learn.microsoft.com/windows/win32/api/winbase/nf-winbase-setfirmwareenvironmentvariableexw)
