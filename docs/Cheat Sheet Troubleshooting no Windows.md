# Cheat Sheet: Troubleshooting no Windows

Nov 26, 2026 · @Bruno Lemos

## Como usar

Busque a tag com `Ctrl+F` (ex.: `REDE`) para ver tudo que se aplica a um tipo de problema. Troque os valores entre `<>` pelos do seu ambiente. Itens com `ADMIN` pedem terminal ou console elevado; `CUIDADO` indica que o item altera o sistema ou pode causar perda de dados.

| Tag | Tipo de problema |
| --- | --- |
| `REDE` | Conectividade, DNS, Wi-Fi, proxy, portas, firewall |
| `DISCO` | Armazenamento, sistema de arquivos, espaço |
| `BOOT` | Inicialização e recuperação |
| `SISTEMA` | Integridade, configuração e inventário do Windows |
| `DESEMPENHO` | Lentidão, CPU, memória |
| `PROCESSOS` | Processos, serviços, tarefas agendadas |
| `LOGS` | Eventos, relatórios e dumps |
| `CONTAS` | Usuários, permissões, credenciais |
| `DOMÍNIO` | Active Directory, Kerberos, GPO |
| `SEGURANÇA` | Antivírus, criptografia, certificados |
| `HARDWARE` | Drivers, dispositivos, áudio e vídeo |
| `UPDATE` | Windows Update e ativação |
| `APPS` | Instalação e falhas de aplicativos |
| `IMPRESSÃO` | Impressoras e filas |
| `REMOTO` | Acesso e administração remota |
| `ENERGIA` | Bateria, suspensão, desligamentos |

## Terminal (CMD)

Rodam no Prompt de Comando e, em geral, também no PowerShell. O `wmic` foi [removido das versões suportadas do Windows 11](https://support.microsoft.com/help/5067470): use `Get-CimInstance`.

### Rede

| Comando | Tags | O que faz |
| --- | --- | --- |
| `ipconfig /all` | `REDE` | IP, gateway, DNS, DHCP e MAC de cada adaptador |
| `ipconfig /flushdns` | `REDE` | Limpa o cache DNS local |
| `ipconfig /displaydns` | `REDE` | Mostra o que está no cache DNS |
| `ipconfig /release` e `ipconfig /renew` | `REDE` `CUIDADO` | Libera e renova o IP do DHCP; derruba sessões remotas |
| `ping -t <host>` | `REDE` | Ping contínuo para flagrar perda intermitente (`Ctrl+C` encerra) |
| `ping -f -l 1472 <host>` | `REDE` | Testa MTU sem fragmentação; reduza o valor até passar |
| `tracert -d <host>` | `REDE` | Rota até o destino, sem resolver nomes |
| `pathping <host>` | `REDE` | Perda e latência por salto (demora alguns minutos) |
| `nslookup <nome> <servidor-dns>` | `REDE` | Consulta um DNS específico para comparar respostas |
| `netstat -ano \| findstr :<porta>` | `REDE` `PROCESSOS` | Quem usa a porta, com o PID |
| `route print` | `REDE` | Tabela de rotas (útil com VPN) |
| `arp -a` | `REDE` | Cache ARP; ajuda a achar IP duplicado |
| `getmac /v` | `REDE` `HARDWARE` | MAC de cada interface |
| `curl.exe -Iv https://<host>` | `REDE` `APPS` | Testa HTTP/TLS e mostra cabeçalhos |
| `netsh winsock reset` | `REDE` `ADMIN` `CUIDADO` | Redefine o Winsock; exige reiniciar |
| `netsh int ip reset` | `REDE` `ADMIN` `CUIDADO` | Redefine a pilha TCP/IP; anote IP fixo antes |
| `netsh winhttp show proxy` | `REDE` `UPDATE` | Proxy usado por serviços do sistema |
| `netsh wlan show interfaces` | `REDE` | Sinal, canal e velocidade do Wi-Fi atual |
| `netsh wlan show wlanreport` | `REDE` `LOGS` `ADMIN` | Relatório HTML do histórico de Wi-Fi |
| `netsh advfirewall show allprofiles` | `REDE` `SEGURANÇA` | Estado do firewall por perfil |
| `pktmon start --capture` e `pktmon stop` | `REDE` `LOGS` `ADMIN` | Captura de pacotes nativa; converta com `pktmon etl2pcap` |

### Integridade, boot e recuperação

| Comando | Tags | O que faz |
| --- | --- | --- |
| `DISM /Online /Cleanup-Image /ScanHealth` | `SISTEMA` `ADMIN` | Procura corrupção no repositório de componentes |
| `DISM /Online /Cleanup-Image /RestoreHealth` | `SISTEMA` `UPDATE` `ADMIN` | Repara o repositório; rode antes do SFC |
| `sfc /scannow` | `SISTEMA` `ADMIN` | Verifica e repara arquivos protegidos do Windows |
| `DISM /Online /Cleanup-Image /StartComponentCleanup` | `DISCO` `UPDATE` `ADMIN` | Remove versões antigas de componentes |
| `systeminfo` | `SISTEMA` | Versão, último boot, memória, domínio e hotfixes |
| `shutdown /r /o /t 0` | `BOOT` `CUIDADO` | Reinicia direto no ambiente de recuperação (WinRE); use terminal elevado |
| `shutdown /r /fw /t 0` | `BOOT` `HARDWARE` `ADMIN` `CUIDADO` | Reinicia na configuração UEFI |
| `shutdown /a` | `ENERGIA` | Cancela um desligamento agendado |
| `bcdedit /set {current} safeboot minimal` | `BOOT` `ADMIN` `CUIDADO` | Força o Modo de Segurança nos próximos boots (no PowerShell, `{current}` entre aspas) |
| `bcdedit /deletevalue {current} safeboot` | `BOOT` `ADMIN` | Volta ao boot normal |
| `reagentc /info` | `BOOT` `ADMIN` | Mostra se o WinRE está habilitado e onde |
| `bcdboot C:\Windows` | `BOOT` `ADMIN` `CUIDADO` | Recria os arquivos de boot (via WinRE; confira a letra) |
| `bootrec /scanos` e `bootrec /rebuildbcd` | `BOOT` `ADMIN` `CUIDADO` | No WinRE, localiza instalações e reconstrói o BCD |
| `sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows` | `BOOT` `SISTEMA` `ADMIN` | SFC offline pelo WinRE |
| `DISM /Image:C:\ /Cleanup-Image /RevertPendingActions` | `BOOT` `UPDATE` `ADMIN` `CUIDADO` | No WinRE, desfaz atualização pendente que causa loop |

### Disco e arquivos

| Comando | Tags | O que faz |
| --- | --- | --- |
| `chkdsk C: /scan` | `DISCO` `ADMIN` | Verifica o volume NTFS sem desmontar |
| `chkdsk C: /f /r` | `DISCO` `ADMIN` `CUIDADO` | Corrige erros e procura setores ruins; demorado, agenda no boot |
| `fsutil dirty query C:` | `DISCO` `ADMIN` | Indica se o volume está marcado para verificação |
| `fsutil volume diskfree C:` | `DISCO` | Espaço total e livre |
| `diskpart` e depois `list disk` | `DISCO` `ADMIN` `CUIDADO` | Gerencia partições; `clean` apaga o disco |
| `defrag C: /O` | `DISCO` `DESEMPENHO` `ADMIN` | Otimiza conforme o tipo de mídia (TRIM em SSD) |
| `vssadmin list writers` | `DISCO` `LOGS` `ADMIN` | Estado dos writers VSS em falhas de backup |
| `robocopy <origem> <destino> /E /R:1 /W:1` | `DISCO` | Cópia resiliente de pastas (resgate de dados) |
| `icacls "<caminho>"` | `CONTAS` `DISCO` | Mostra permissões NTFS |
| `takeown /f "<caminho>"` | `CONTAS` `ADMIN` `CUIDADO` | Assume a propriedade de um arquivo |

### Processos, serviços e logs

| Comando | Tags | O que faz |
| --- | --- | --- |
| `tasklist /svc` | `PROCESSOS` | Processos e serviços hospedados em cada um |
| `tasklist /m <dll>` | `PROCESSOS` `APPS` | Quais processos carregaram uma DLL |
| `taskkill /PID <pid> /F /T` | `PROCESSOS` `CUIDADO` | Encerra o processo e os filhos |
| `sc.exe queryex <serviço>` | `PROCESSOS` | Estado e PID do serviço |
| `sc.exe qc <serviço>` | `PROCESSOS` `CONTAS` | Caminho, conta e tipo de início do serviço |
| `net stop <serviço>` e `net start <serviço>` | `PROCESSOS` `ADMIN` | Para e inicia um serviço |
| `schtasks /query /fo LIST /v` | `PROCESSOS` | Detalhes das tarefas agendadas |
| `wevtutil qe System /c:20 /rd:true /f:text` | `LOGS` | 20 eventos mais recentes do log System |
| `wevtutil epl System C:\Temp\system.evtx` | `LOGS` | Exporta o log para análise (a pasta deve existir) |

### Contas, domínio e acesso remoto

| Comando | Tags | O que faz |
| --- | --- | --- |
| `whoami /all` | `CONTAS` | Usuário, grupos e privilégios do token |
| `net user <usuário> /domain` | `CONTAS` `DOMÍNIO` | Status, expiração de senha e grupos no AD |
| `cmdkey /list` | `CONTAS` | Credenciais salvas |
| `klist` e `klist purge` | `DOMÍNIO` `CONTAS` | Lista e limpa tickets Kerberos |
| `gpupdate /force` | `DOMÍNIO` | Reaplica as políticas de grupo |
| `gpresult /h C:\Temp\gp.html /f` | `DOMÍNIO` `LOGS` | Relatório das GPOs aplicadas (admin para a parte do computador) |
| `nltest /dsgetdc:<domínio>` | `DOMÍNIO` `REDE` | Qual controlador de domínio responde |
| `nltest /sc_verify:<domínio>` | `DOMÍNIO` `ADMIN` | Testa o canal seguro da máquina |
| `dsregcmd /status` | `DOMÍNIO` `CONTAS` | Ingresso no Entra ID / híbrido e estado do SSO |
| `w32tm /query /status` | `DOMÍNIO` `SISTEMA` | Fonte e sincronismo de hora (afeta Kerberos) |
| `w32tm /resync` | `DOMÍNIO` `ADMIN` | Força a sincronização de hora |
| `net use` | `REDE` `CONTAS` | Mapeamentos de rede ativos |
| `query user /server:<host>` | `REMOTO` `CONTAS` | Sessões abertas em uma máquina |
| `logoff <id> /server:<host>` | `REMOTO` `ADMIN` `CUIDADO` | Encerra uma sessão presa |
| `mstsc /v:<host>` | `REMOTO` | Abre a Área de Trabalho Remota |

### Hardware, energia, update e aplicativos

| Comando | Tags | O que faz |
| --- | --- | --- |
| `driverquery /v` | `HARDWARE` | Drivers instalados e estado |
| `pnputil /enum-devices /problem` | `HARDWARE` | Dispositivos com erro |
| `pnputil /scan-devices` | `HARDWARE` `ADMIN` | Procura alterações de hardware |
| `pnputil /export-driver * <pasta>` | `HARDWARE` `ADMIN` | Backup dos drivers de terceiros |
| `powercfg /batteryreport` | `ENERGIA` `HARDWARE` | Relatório de saúde e uso da bateria |
| `powercfg /energy` | `ENERGIA` `ADMIN` | Diagnóstico de eficiência em 60 segundos |
| `powercfg /requests` | `ENERGIA` `ADMIN` | O que impede a máquina de suspender |
| `powercfg /lastwake` | `ENERGIA` | O que acordou o computador |
| `net stop spooler & del /q /f %systemroot%\System32\spool\PRINTERS\* & net start spooler` | `IMPRESSÃO` `ADMIN` `CUIDADO` | Limpa a fila travada (apaga todos os trabalhos; use no CMD) |
| `wusa /uninstall /kb:<número>` | `UPDATE` `ADMIN` `CUIDADO` | Remove uma atualização problemática |
| `slmgr /xpr` | `UPDATE` `SISTEMA` | Mostra o status de ativação |
| `winget upgrade` | `APPS` | Lista aplicativos com atualização disponível |

## PowerShell

Abra como administrador quando houver `ADMIN`. Alguns módulos dependem da edição do Windows, e os de AD exigem RSAT.

### Rede

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-NetIPConfiguration -Detailed` | `REDE` | IP, DNS, gateway e perfil por interface |
| `Get-NetAdapter` | `REDE` `HARDWARE` | Estado e velocidade dos adaptadores |
| `Restart-NetAdapter -Name "<nome>"` | `REDE` `ADMIN` `CUIDADO` | Reinicia a interface; derruba a conexão |
| `Test-NetConnection <host> -Port 443` | `REDE` | Testa uma porta TCP |
| `Test-NetConnection <host> -TraceRoute` | `REDE` | Ping com rota até o destino |
| `Resolve-DnsName <nome> -Server <dns>` | `REDE` | Consulta DNS em um servidor específico |
| `Clear-DnsClientCache` | `REDE` | Limpa o cache DNS |
| `Get-NetTCPConnection -State Listen \| Sort-Object LocalPort` | `REDE` `PROCESSOS` | Portas em escuta e PID dono |
| `Get-NetConnectionProfile` | `REDE` `SEGURANÇA` | Rede pública, privada ou de domínio |
| `Get-NetFirewallProfile` | `REDE` `SEGURANÇA` | Configuração do firewall por perfil |
| `Invoke-WebRequest https://<host> -Method Head -UseBasicParsing` | `REDE` `APPS` | Status e cabeçalhos HTTP |

### Sistema, disco e update

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-ComputerInfo` | `SISTEMA` | Inventário completo do Windows e do hardware |
| `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` | `SISTEMA` `BOOT` | Data do último boot |
| `Get-CimInstance Win32_BIOS` | `SISTEMA` `HARDWARE` | Número de série e versão do BIOS |
| `Get-CimInstance Win32_ComputerSystem` | `SISTEMA` `HARDWARE` | Fabricante, modelo, memória e domínio |
| `Get-HotFix \| Sort-Object InstalledOn -Descending` | `UPDATE` | Hotfixes mais recentes primeiro |
| `Get-WindowsUpdateLog` | `UPDATE` `LOGS` | Gera o log legível do Windows Update |
| `Repair-WindowsImage -Online -RestoreHealth` | `SISTEMA` `ADMIN` | Equivalente ao DISM RestoreHealth |
| `Get-Volume` | `DISCO` | Volumes, espaço livre e saúde |
| `Get-PhysicalDisk` | `DISCO` `HARDWARE` | Tipo de mídia e estado dos discos |
| `Get-PhysicalDisk \| Get-StorageReliabilityCounter` | `DISCO` `HARDWARE` `ADMIN` | Temperatura, desgaste e erros, se o disco informar |
| `Repair-Volume -DriveLetter C -Scan` | `DISCO` `ADMIN` | Verifica o volume online |
| `Get-ChildItem <pasta> -File -Recurse -ErrorAction SilentlyContinue \| Sort-Object Length -Descending \| Select-Object -First 20 FullName, Length` | `DISCO` | Os 20 maiores arquivos de uma pasta |

### Desempenho, processos e serviços

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` | `DESEMPENHO` `PROCESSOS` | Maior tempo de CPU acumulado (não é o uso instantâneo) |
| `Get-Process \| Sort-Object WorkingSet64 -Descending \| Select-Object -First 10` | `DESEMPENHO` | Maiores consumidores de memória |
| `Get-CimInstance Win32_PerfFormattedData_PerfOS_Processor` | `DESEMPENHO` | Uso atual de CPU; não depende do idioma do Windows, ao contrário do `Get-Counter` |
| `Get-Process \| Where-Object { -not $_.Responding }` | `PROCESSOS` `APPS` | Aplicativos travados |
| `Get-CimInstance Win32_Process -Filter "Name='<app>.exe'" \| Select-Object ProcessId, CommandLine` | `PROCESSOS` | Linha de comando de um processo |
| `Stop-Process -Id <pid> -Force` | `PROCESSOS` `CUIDADO` | Encerra um processo |
| `Get-CimInstance Win32_Service -Filter "StartMode='Auto' AND State<>'Running'"` | `PROCESSOS` `BOOT` | Serviços automáticos que estão parados |
| `Restart-Service <serviço> -Force` | `PROCESSOS` `ADMIN` `CUIDADO` | Reinicia o serviço e os dependentes |
| `Get-ScheduledTask \| Get-ScheduledTaskInfo` | `PROCESSOS` | Última execução e resultado das tarefas |
| `Get-CimInstance Win32_StartupCommand` | `BOOT` `DESEMPENHO` | Programas que iniciam com o Windows |

### Logs

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2; StartTime=(Get-Date).AddDays(-1)}` | `LOGS` `SISTEMA` | Erros e críticos das últimas 24 h |
| `Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,1074,6008} -MaxEvents 20` | `LOGS` `ENERGIA` | Reinicializações e desligamentos |
| `Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000,1002} -MaxEvents 20` | `LOGS` `APPS` | Falhas e travamentos de aplicativos |
| `Get-WinEvent -Path <arquivo.evtx>` | `LOGS` | Lê um log exportado de outra máquina |
| `Start-Transcript` e `Stop-Transcript` | `LOGS` | Grava a sessão como evidência do atendimento |

### Contas, domínio e segurança

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-LocalUser` | `CONTAS` | Usuários locais e status |
| `Get-LocalGroupMember -SID S-1-5-32-544` | `CONTAS` `SEGURANÇA` | Administradores locais, em qualquer idioma |
| `Get-Acl <caminho> \| Format-List` | `CONTAS` | Dono e permissões |
| `Get-ADUser <usuário> -Properties LockedOut, PasswordExpired, PasswordLastSet` | `DOMÍNIO` `CONTAS` | Bloqueio e situação da senha |
| `Search-ADAccount -LockedOut` | `DOMÍNIO` `CONTAS` | Contas bloqueadas |
| `Unlock-ADAccount -Identity <usuário>` | `DOMÍNIO` `CONTAS` `CUIDADO` | Desbloqueia a conta (requer delegação) |
| `Test-ComputerSecureChannel -Verbose` | `DOMÍNIO` `ADMIN` | Testa a relação de confiança (Windows PowerShell 5.1) |
| `Test-ComputerSecureChannel -Repair -Credential (Get-Credential)` | `DOMÍNIO` `ADMIN` `CUIDADO` | Repara a relação de confiança (5.1) |
| `Get-MpComputerStatus` | `SEGURANÇA` | Estado do Microsoft Defender |
| `Update-MpSignature` e `Start-MpScan -ScanType QuickScan` | `SEGURANÇA` | Atualiza definições e faz verificação rápida |
| `Get-BitLockerVolume` | `SEGURANÇA` `DISCO` `ADMIN` | Estado da criptografia |
| `Get-FileHash <arquivo>` | `SEGURANÇA` | Hash SHA-256 para validar integridade |
| `Get-AuthenticodeSignature <arquivo>` | `SEGURANÇA` `APPS` | Valida a assinatura digital |
| `Get-ChildItem Cert:\LocalMachine\My \| Where-Object NotAfter -lt (Get-Date).AddDays(30)` | `SEGURANÇA` | Certificados vencidos ou a vencer em 30 dias |

### Hardware, impressão, apps e remoto

| Comando | Tags | O que faz |
| --- | --- | --- |
| `Get-PnpDevice -PresentOnly \| Where-Object Status -ne 'OK'` | `HARDWARE` | Dispositivos presentes com problema |
| `Get-Printer` e `Get-PrintJob -PrinterName "<nome>"` | `IMPRESSÃO` | Impressoras e trabalhos na fila |
| `Get-AppxPackage *<nome>*` | `APPS` | Localiza apps da Microsoft Store |
| `Enter-PSSession -ComputerName <host>` | `REMOTO` | Shell remoto (requer WinRM habilitado) |
| `Invoke-Command -ComputerName <pc1>,<pc2> -ScriptBlock { <comando> }` | `REMOTO` | Executa em várias máquinas |
| `Get-Command *dns*` | `SISTEMA` | Descobre cmdlets por nome |
| `Get-Help <cmdlet> -Examples` | `SISTEMA` | Exemplos de uso |

## Win + R

Pressione `Win+R`, digite o item e tecle `Enter`; use `Ctrl+Shift+Enter` para abrir elevado. Itens marcados com \* não vêm na edição Home.

### Consoles (.msc)

| Item | Tags | O que abre |
| --- | --- | --- |
| `eventvwr.msc` | `LOGS` | Visualizador de Eventos |
| `devmgmt.msc` | `HARDWARE` | Gerenciador de Dispositivos |
| `diskmgmt.msc` | `DISCO` | Gerenciamento de Disco |
| `services.msc` | `PROCESSOS` | Serviços, dependências e recuperação |
| `taskschd.msc` | `PROCESSOS` | Agendador de Tarefas |
| `compmgmt.msc` | `SISTEMA` | Gerenciamento do Computador (vários consoles) |
| `perfmon.msc` | `DESEMPENHO` `LOGS` | Monitor de Desempenho e coletores de dados |
| `wf.msc` | `REDE` `SEGURANÇA` | Firewall com regras avançadas |
| `fsmgmt.msc` | `REDE` `CONTAS` | Compartilhamentos, sessões e arquivos abertos |
| `lusrmgr.msc` \* | `CONTAS` | Usuários e grupos locais |
| `gpedit.msc` \* | `SISTEMA` `SEGURANÇA` | Editor de Política de Grupo local |
| `secpol.msc` \* | `SEGURANÇA` | Política de segurança local |
| `rsop.msc` | `DOMÍNIO` | Conjunto resultante de políticas (visão parcial; prefira `gpresult`) |
| `certmgr.msc` | `SEGURANÇA` `CONTAS` | Certificados do usuário |
| `certlm.msc` | `SEGURANÇA` `ADMIN` | Certificados do computador |
| `printmanagement.msc` \* | `IMPRESSÃO` | Impressoras, drivers e portas |
| `tpm.msc` | `SEGURANÇA` `HARDWARE` | Estado do TPM |
| `wmimgmt.msc` | `SISTEMA` | Configuração do WMI |
| `dsa.msc` | `DOMÍNIO` | Usuários e computadores do AD (RSAT) |
| `gpmc.msc` | `DOMÍNIO` | Gerenciamento de GPOs (RSAT) |
| `dnsmgmt.msc` | `DOMÍNIO` `REDE` | Console de DNS (RSAT) |

### Painel de Controle (.cpl)

| Item | Tags | O que abre |
| --- | --- | --- |
| `ncpa.cpl` | `REDE` | Conexões de rede e propriedades dos adaptadores |
| `inetcpl.cpl` | `REDE` `APPS` | Opções de Internet: proxy, TLS, zonas, cache |
| `firewall.cpl` | `REDE` `SEGURANÇA` | Firewall do Windows |
| `appwiz.cpl` | `APPS` `UPDATE` | Desinstalar programas e atualizações |
| `sysdm.cpl` | `SISTEMA` `DOMÍNIO` | Nome, domínio, perfis, variáveis, restauração |
| `powercfg.cpl` | `ENERGIA` | Planos de energia |
| `mmsys.cpl` | `HARDWARE` | Dispositivos de som |
| `main.cpl` | `HARDWARE` | Mouse |
| `joy.cpl` | `HARDWARE` | Controles de jogo |
| `bthprops.cpl` | `HARDWARE` | Bluetooth |
| `timedate.cpl` | `SISTEMA` `DOMÍNIO` | Data, hora e fuso |
| `intl.cpl` | `SISTEMA` `APPS` | Formatos regionais |
| `wscui.cpl` | `SEGURANÇA` | Segurança e Manutenção |

### Utilitários e atalhos de execução

| Item | Tags | O que abre |
| --- | --- | --- |
| `msinfo32` | `SISTEMA` `HARDWARE` | Informações do Sistema, exportáveis |
| `winver` | `SISTEMA` | Versão e build |
| `msconfig` | `BOOT` | Boot limpo e Modo de Segurança |
| `taskmgr` | `DESEMPENHO` `PROCESSOS` | Gerenciador de Tarefas |
| `resmon` | `DESEMPENHO` `REDE` `DISCO` | Monitor de Recursos em tempo real |
| `perfmon /rel` | `LOGS` `APPS` | Monitor de Confiabilidade: linha do tempo de falhas |
| `mdsched` | `HARDWARE` `CUIDADO` | Diagnóstico de memória (reinicia o PC) |
| `dxdiag` | `HARDWARE` | Diagnóstico de DirectX, vídeo e som |
| `verifier` | `HARDWARE` `ADMIN` `CUIDADO` | Verificador de drivers; pode causar tela azul no boot |
| `sigverif` | `HARDWARE` `SEGURANÇA` | Procura drivers sem assinatura |
| `regedit` | `SISTEMA` `CUIDADO` | Editor do Registro; exporte a chave antes de alterar |
| `rstrui` | `BOOT` `SISTEMA` `ADMIN` | Restauração do Sistema |
| `recoverydrive` | `BOOT` | Cria unidade de recuperação em USB |
| `cleanmgr` | `DISCO` | Limpeza de Disco |
| `dfrgui` | `DISCO` `DESEMPENHO` | Otimizar unidades |
| `optionalfeatures` | `SISTEMA` `APPS` | Recursos do Windows |
| `SystemPropertiesRemote` | `REMOTO` | Habilitar Área de Trabalho Remota e Assistência |
| `mstsc` | `REMOTO` | Conexão de Área de Trabalho Remota |
| `msra` | `REMOTO` | Assistência Remota do Windows |
| `netplwiz` | `CONTAS` | Contas de usuário e grupos |
| `control /name Microsoft.CredentialManager` | `CONTAS` | Gerenciador de Credenciais |
| `control printers` | `IMPRESSÃO` | Dispositivos e impressoras |
| `printui /s /t2` | `IMPRESSÃO` `ADMIN` | Drivers do servidor de impressão |
| `odbcad32` | `APPS` | Fontes de dados ODBC (64 bits) |
| `mrt` | `SEGURANÇA` | Ferramenta de Remoção de Software Mal-intencionado |
| `wsreset` | `APPS` | Limpa o cache da Microsoft Store |

### Pastas (shell: e variáveis)

| Item | Tags | O que abre |
| --- | --- | --- |
| `%temp%` | `DISCO` `APPS` | Temporários do usuário |
| `%appdata%` | `APPS` `CONTAS` | Perfil Roaming dos aplicativos |
| `%localappdata%` | `APPS` `LOGS` | Cache, logs e dumps por usuário |
| `%programdata%` | `APPS` | Dados comuns a todos os usuários |
| `shell:startup` | `BOOT` | Inicialização do usuário |
| `shell:common startup` | `BOOT` | Inicialização de todos os usuários |
| `shell:AppsFolder` | `APPS` | Todos os aplicativos instalados |
| `shell:sendto` | `APPS` | Menu Enviar para |

### Configurações (ms-settings:)

| Item | Tags | O que abre |
| --- | --- | --- |
| `ms-settings:troubleshoot` | `SISTEMA` | Solução de problemas |
| `ms-settings:recovery` | `BOOT` | Recuperação, reset e inicialização avançada |
| `ms-settings:windowsupdate` | `UPDATE` | Windows Update |
| `ms-settings:windowsupdate-history` | `UPDATE` `LOGS` | Histórico e desinstalação de updates |
| `ms-settings:activation` | `UPDATE` | Ativação |
| `ms-settings:about` | `SISTEMA` | Especificações e edição |
| `ms-settings:network-status` | `REDE` | Status da rede |
| `ms-settings:network-proxy` | `REDE` | Proxy |
| `ms-settings:storagesense` | `DISCO` | Armazenamento |
| `ms-settings:startupapps` | `BOOT` `DESEMPENHO` | Aplicativos de inicialização |
| `ms-settings:appsfeatures` | `APPS` | Reparar, redefinir ou remover aplicativos |
| `ms-settings:printers` | `IMPRESSÃO` | Impressoras e scanners |
| `ms-settings:sound` | `HARDWARE` | Som |
| `ms-settings:display` | `HARDWARE` | Tela e escala |
| `ms-settings:privacy-microphone` | `HARDWARE` `SEGURANÇA` | Permissão do microfone |
| `ms-settings:privacy-webcam` | `HARDWARE` `SEGURANÇA` | Permissão da câmera |
| `ms-settings:workplace` | `DOMÍNIO` `CONTAS` | Conta corporativa ou de estudante |

## Atalhos e recursos do Windows

### Atalhos de teclado

| Atalho | Tags | O que faz |
| --- | --- | --- |
| `Win+X` | `SISTEMA` | Menu rápido com Terminal, Gerenciador de Dispositivos e outros |
| `Ctrl+Shift+Esc` | `DESEMPENHO` `PROCESSOS` | Abre o Gerenciador de Tarefas |
| `Ctrl+Alt+Del` | `CONTAS` `PROCESSOS` | Tela de segurança: bloquear, trocar senha, tarefas |
| `Win+Ctrl+Shift+B` | `HARDWARE` | Reinicia o driver de vídeo (tela preta ou congelada) |
| `Win+I` | `SISTEMA` | Configurações |
| `Win+L` | `SEGURANÇA` | Bloqueia a sessão |
| `Win+P` | `HARDWARE` | Modo de projeção entre monitores |
| `Win+K` | `HARDWARE` | Conectar a tela sem fio |
| `Win+Shift+S` | `LOGS` | Captura parte da tela como evidência |
| `Win+Ctrl+Q` | `REMOTO` | Assistência Rápida |
| `Shift` + clique em Reiniciar | `BOOT` | Entra no WinRE |

### Recursos de diagnóstico e recuperação

| Recurso | Tags | Quando usar |
| --- | --- | --- |
| Monitor de Confiabilidade (`perfmon /rel`) | `LOGS` `APPS` | Descobrir o que mudou antes de a falha começar |
| Boot limpo (`msconfig`: ocultar serviços Microsoft, desativar os demais e os itens de inicialização) | `BOOT` `APPS` | Isolar conflito de software de terceiros |
| Modo de Segurança (WinRE > Solução de problemas > Opções avançadas > Configurações de Inicialização) | `BOOT` `HARDWARE` | Remover driver ou programa que impede o uso normal |
| Reparo de Inicialização (WinRE) | `BOOT` | Windows não inicia |
| [Quick Machine Recovery](https://learn.microsoft.com/en-us/windows/configuration/quick-machine-recovery) (Windows 11 24H2, build 26100.4700+) | `BOOT` `UPDATE` | Correção via Windows Update pelo WinRE; consulte com `reagentc /getrecoverysettings` |
| [Reinstalar a versão atual](https://support.microsoft.com/kb/5036436) (Configurações > Sistema > Recuperação) | `UPDATE` `SISTEMA` | Reparar componentes do Windows 11 mantendo arquivos e apps |
| Restauração do Sistema (`rstrui`) | `BOOT` `SISTEMA` | Voltar a um ponto anterior a driver ou update |
| Restaurar o PC (`ms-settings:recovery`) | `BOOT` `CUIDADO` | Último recurso; faça backup antes |
| Reverter driver (`devmgmt.msc` > Propriedades > Driver) | `HARDWARE` | Falha após atualização de driver |
| Windows Sandbox (Pro e Enterprise) | `APPS` `SEGURANÇA` | Testar um executável em ambiente descartável |

## Sysinternals, logs e Event IDs

### Sysinternals

Baixe pela [página oficial](https://learn.microsoft.com/sysinternals/) ou com `winget install Microsoft.Sysinternals.Suite`, respeitando a política de software da empresa.

| Ferramenta | Tags | O que faz |
| --- | --- | --- |
| `procexp` (Process Explorer) | `PROCESSOS` `DESEMPENHO` | Árvore de processos, handles, DLLs e assinaturas |
| `procmon` (Process Monitor) | `APPS` `LOGS` | Rastreia arquivo, Registro e processo em tempo real |
| `autoruns` | `BOOT` `SEGURANÇA` | Tudo que inicia automaticamente |
| `tcpview` | `REDE` `PROCESSOS` | Conexões por processo |
| `procdump -ma <pid>` | `APPS` `LOGS` | Gera dump completo de um processo |
| `rammap` | `DESEMPENHO` | Detalha o uso de memória física |
| `handle <nome>` | `PROCESSOS` `DISCO` | Quem está segurando um arquivo |
| `accesschk` | `CONTAS` `SEGURANÇA` | Permissões efetivas |
| `psexec \\<host> cmd` | `REMOTO` `ADMIN` `CUIDADO` | Executa comandos remotos; costuma ser monitorado ou bloqueado |
| [Sysmon](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/how-to-enable-sysmon) | `LOGS` `SEGURANÇA` `ADMIN` | Recurso opcional no Windows 11: `Enable-WindowsOptionalFeature -Online -FeatureName Sysmon` e `sysmon -i` |

### Arquivos e pastas de log

| Caminho | Tags | Conteúdo |
| --- | --- | --- |
| `C:\Windows\Logs\CBS\CBS.log` | `SISTEMA` `LOGS` | Resultado do SFC e servicing |
| `C:\Windows\Logs\DISM\dism.log` | `SISTEMA` `LOGS` | Operações do DISM |
| `C:\Windows\Panther` | `UPDATE` `LOGS` | Instalação do Windows |
| `C:\$Windows.~BT\Sources\Panther` | `UPDATE` `LOGS` | Upgrade de versão que falhou |
| `C:\Windows\INF\setupapi.dev.log` | `HARDWARE` `LOGS` | Instalação de drivers e dispositivos |
| `C:\Windows\Minidump` e `C:\Windows\MEMORY.DMP` | `BOOT` `LOGS` | Dumps de tela azul |
| `%localappdata%\CrashDumps` | `APPS` `LOGS` | Dumps de aplicativos, quando gerados |
| `C:\ProgramData\Microsoft\Windows\WER` | `APPS` `LOGS` | Relatórios de erros do Windows |
| `C:\Windows\System32\winevt\Logs` | `LOGS` | Arquivos .evtx |
| `C:\Windows\debug\NetSetup.log` | `DOMÍNIO` `LOGS` | Ingresso no domínio |
| `C:\Windows\System32\drivers\etc\hosts` | `REDE` | Resolução de nomes estática |

### Event IDs úteis

| ID (log) | Tags | Significado |
| --- | --- | --- |
| 41 (System, Kernel-Power) | `ENERGIA` `BOOT` | Reiniciou sem desligar corretamente |
| 6008 (System) | `ENERGIA` | Desligamento anterior inesperado |
| 1074 (System) | `ENERGIA` | Quem ou o que pediu o desligamento |
| 1001 (System, BugCheck) | `BOOT` `LOGS` | Código da tela azul |
| 7, 51, 153 (System, disco) | `DISCO` `HARDWARE` | Bloco ruim, erro de paginação, E/S repetida |
| 55 (System, Ntfs) | `DISCO` | Corrupção no sistema de arquivos |
| 129 (System, armazenamento) | `DISCO` `HARDWARE` | Reset do dispositivo de armazenamento |
| 4101 (System, Display) | `HARDWARE` | Driver de vídeo parou e se recuperou |
| 7000, 7001, 7009, 7031, 7034 (System) | `PROCESSOS` | Falha ao iniciar ou queda de serviço |
| 7045 (System) | `PROCESSOS` `SEGURANÇA` | Novo serviço instalado |
| 1000 e 1002 (Application) | `APPS` | Aplicativo falhou ou travou |
| 1014 (System, DNS Client) | `REDE` | Tempo esgotado na resolução de nome |
| 1058 e 1129 (System, GroupPolicy) | `DOMÍNIO` | Falha ao aplicar GPO |
| 2004 (System, Resource-Exhaustion) | `DESEMPENHO` | Memória virtual esgotando |
| 19 e 20 (System, WindowsUpdateClient) | `UPDATE` | Update instalado ou com falha |
| 4624 e 4625 (Security) | `CONTAS` `SEGURANÇA` | Logon com sucesso ou falha |
| 4740 (Security, no DC) | `CONTAS` `DOMÍNIO` | Conta bloqueada e máquina de origem |
| 4771 (Security, no DC) | `DOMÍNIO` | Falha de pré-autenticação Kerberos |

## Roteiros rápidos por sintoma

Comece pelo que só lê informação e deixe resets e reparos para depois.

| Sintoma | Tags | Sequência sugerida |
| --- | --- | --- |
| Sem rede ou internet | `REDE` | `ipconfig /all` > ping no gateway > ping em um IP externo > `Resolve-DnsName` > `Test-NetConnection -Port 443` > proxy |
| PC lento | `DESEMPENHO` `DISCO` | `taskmgr` > `resmon` > espaço livre > `Get-PhysicalDisk` > apps de inicialização > boot limpo |
| Tela azul | `BOOT` `HARDWARE` | Anotar o stop code > Event ID 1001 > minidump > drivers e updates recentes > `mdsched` |
| Windows não inicia | `BOOT` | WinRE > Reparo de Inicialização > desinstalar update > Restauração do Sistema > `bcdboot` |
| Arquivos corrompidos | `SISTEMA` | `DISM /Online /Cleanup-Image /RestoreHealth` > `sfc /scannow` > `CBS.log` > reinstalar a versão atual |
| Windows Update falha | `UPDATE` | Código do erro > espaço em disco > DISM e SFC > `Get-WindowsUpdateLog` > renomear `SoftwareDistribution` (com `wuauserv` e `bits` parados) |
| Disco cheio | `DISCO` | `ms-settings:storagesense` > maiores arquivos > `cleanmgr` > `StartComponentCleanup` |
| Conta bloqueando | `CONTAS` `DOMÍNIO` | Event ID 4740 no DC > máquina de origem > credenciais salvas, mapeamentos, serviços, tarefas e sessões |
| GPO não aplica | `DOMÍNIO` | Hora e DNS > `nltest /dsgetdc` > `gpupdate /force` > `gpresult /h` > eventos de GroupPolicy |
| Aplicativo fecha sozinho | `APPS` | `perfmon /rel` > Event ID 1000 > reparar o app > boot limpo > `procmon` ou `procdump` |
| Impressão travada | `IMPRESSÃO` | Fila > reiniciar spooler > limpar `spool\PRINTERS` > porta e driver |
| Periférico não funciona | `HARDWARE` | `devmgmt.msc` > permissões de privacidade > reverter ou atualizar driver > `setupapi.dev.log` |
