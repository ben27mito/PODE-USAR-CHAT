# AquaOS — Frutiger Aero Linux

Este repositório é dedicado ao **AquaOS 1.0**, uma distribuição Live baseada no Debian 13 (Trixie), com LXDE/Openbox, tema AquaGlass inspirado em Frutiger Aero e foco em máquinas virtuais com 2 GB de RAM.

## Gerar a ISO automaticamente

1. Abra a aba **Actions** deste repositório.
2. Selecione **Build AquaOS ISO**.
3. Clique em **Run workflow** (ou aguarde uma execução automática após um push).
4. Quando a execução terminar com sucesso, abra o job e baixe o artefato **AquaOS-1.0-ISO**.

O artefato contém:
- `AquaOS-1.0-amd64.iso`
- `AquaOS-1.0-amd64.iso.sha256`

## Código-fonte

O pacote completo está em [AquaOS-source-ci.tar.gz](AquaOS-source-ci.tar.gz). Ele contém o projeto `live-build`, tema, área de trabalho, Central de Controle, scripts de memória e documentação. O papel de parede Frutiger Aero é vetorial (SVG) e vira PNG durante a compilação.

## Máquina virtual de destino

- RAM: **2048 MB**
- CPU: **2 vCPUs** (ou 1 se o computador hospedeiro for muito limitado)
- Disco: **25 GB**
- Vídeo: **64–128 MB**
- Rede: **NAT**

A compilação baixa os pacotes oficiais do Debian. A ISO só deve ser considerada pronta depois de o workflow terminar com sucesso; inicialização e uso em VM ainda precisam ser verificados.
