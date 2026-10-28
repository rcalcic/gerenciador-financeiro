# Requisitos do Gerenciador Financeiro

## Para usar o app

| Plataforma | Requisito | Pacote |
| --- | --- | --- |
| Windows | Windows 10 de 64 bits (1809 ou mais nova) ou Windows 11; Edge (já vem no Windows) ou Chrome | `Instalar-GerenciadorFinanceiro.exe` (menos de 50 MB) |
| macOS | macOS 11 ou mais novo, Apple Silicon ou Intel; Chrome ou Edge recomendados (sem eles, abre no Safari) | `GerenciadorFinanceiro-macOS.dmg` |
| Linux | Ubuntu 22.04+ ou Debian 12+, 64 bits (amd64); Chrome, Chromium ou Edge recomendados; `zenity` para escolher pastas | `gerenciador-financeiro_amd64.deb` |
| Android | Android 8 ou mais novo, 64 bits | `GerenciadorFinanceiro-Android.apk` |

| Item | Requisito |
| --- | --- |
| Memória | 4 GB (computador) |
| Disco | 200 MB para o programa, mais os backups (alguns MB). A IA local, se ativada, usa mais 1,1 GB |
| Permissão | Conta de usuário comum (o .deb usa o `apt`, que pede a senha do sistema) |
| Internet | Só para atualizações, dados do mercado e a IA local na primeira ativação (opcionais) |

### Primeira abertura fora do Windows

- **macOS**: o app não tem certificado pago da Apple. Na primeira vez, abra-o, depois vá em Ajustes do Sistema > Privacidade e Segurança e clique em **Abrir mesmo assim**.
- **Linux**: `sudo apt install ./gerenciador-financeiro_amd64.deb`. O app aparece no menu de aplicativos.
- **Android**: o APK é instalado fora da Play Store. Ao abrir o arquivo, permita a instalação de apps desta fonte. As atualizações são avisadas no próprio app.

## Por recurso (opcionais)

| Recurso | O que precisa |
| --- | --- |
| Arquivo na nuvem | Windows e macOS: a pasta do OneDrive ou do Google Drive para computador. Linux: uma pasta sincronizada (`rclone`, Insync ou Contas Online do GNOME para o Google Drive). Android: o app do OneDrive ou do Google Drive instalado (o arquivo é escolhido pelo seletor do sistema) |
| Backup na nuvem | Uma pasta sincronizada escolhida como pasta dos backups |
| Avisos de vencimento | Windows, com as notificações ligadas para o app |
| Dados do mercado | Internet. O programa consulta só a Selic e o IPCA no Banco Central (dados públicos); nenhuma informação do aplicativo é enviada |
| IA local | Windows, macOS ou Linux. Baixada ao ativar o Consultor (modelo Leve, cerca de 1,1 GB), conferida por SHA-256. Memória: 4 GB (8 GB recomendados). Depois funciona sem internet. Não disponível no Android |
| Placa de vídeo (opcional) | Windows com NVIDIA de 6 GB ou mais: acelera a IA local (download de ~600 MB) e permite o modelo Avançado. No Mac com Apple Silicon a aceleração é automática |
| Relatórios em PDF | Edge ou Chrome (computador) |

## Antivírus e EDR

O programa ainda não tem assinatura de código (certificado de editor). Em computadores com política de segurança
corporativa (EDR), pode ser preciso liberar `GerenciadorFinanceiro.exe` e `Instalar-GerenciadorFinanceiro.exe`.
As versões publicadas são conferidas por SHA-256 e assinatura Ed25519 antes de cada atualização automática; o arquivo
`SHA256SUMS.txt` de cada versão (assinado) traz o hash de todos os pacotes, inclusive o do Mac, do Linux e do Android.
