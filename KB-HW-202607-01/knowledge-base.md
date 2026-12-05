<a id="topo"></a>

# Base de conhecimento técnica (Knowledge Base) — **KB-HW-202607-01**: falha de inicialização e bateria

<p align="center">
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp; <b><big><a href="troubleshooting-process.md">➡️ Processo de resolução</a></big></b>
</p>

Esta é a documentação que apresenta o incidente de uma forma concisa para rápida consulta.

## **CÓDIGO DO ARTIGO:** KB-HW-202607-01

## **TÍTULO:** Falha de inicialização com erro `NO BOOTABLE DEVICE` e problema de bateria

|   |   |
|:---|:---|
| **CATEGORIA** | Hardware (`HW`) |
| **STATUS** | Publicado |
| **VERSÃO** | 1.1 |
| **CRIADO EM** | 2026-07-17 |
| **MODIFICADO EM** | 2026-12-04 |
| **AUTOR** | Breno Bergman |
| **RESPONSÁVEL PELA REVISÃO** | Breno Bergman |
| **NÍVEL DE SUPORTE** | Nível 1 / Nível 2 |
| **CLASSIFICAÇÃO DO PROBLEMA** | Hardware, alimentação e inicialização (BIOS/UEFI) |
| **SINTOMAS / DESCRIÇÃO DO PROBLEMA** | Notebook funciona apenas conectado à tomada e exige alterar o modo de inicialização para `Legacy` a cada inicialização após um tempo fora da tomada; sem o ajuste, exibe `NO BOOTABLE DEVICE`. |
| **AMBIENTE AFETADO** | Notebook com bateria principal esgotada e sistema operacional configurado em modo `Legacy`, enquanto o firmware retorna ao padrão `UEFI`. |
| **CAUSA RAIZ** | Bateria principal no fim da vida útil, não retendo carga e não permitindo preservação das configurações da BIOS. |

## Escopo e Decisão Técnica

* **Ação executada neste chamado:** Substituição da bateria principal, testes de carga/autonomia e calibração inicial.
* **Ação dispensada neste ciclo:** Conversão de partição `MBR` para `GPT` via `mbr2gpt` no disco mecânico atual (`[^1]`), pois o equipamento tem planejamento de upgrade para SSD com instalação limpa em `UEFI` (`GPT`). O procedimento completo permanece documentado abaixo para cenários em que a conversão imediata seja necessária.

## Procedimento de Resolução

1. Substituição da bateria:
1.1. Realizar backup dos arquivos importantes e confirmar a integridade antes de iniciar qualquer intervenção física.  
1.2. Preparar bancada limpa, com superfície não abrasiva, proteção contra descarga eletrostática (`ESD`) e organizador para parafusos.  
1.3. Desligar completamente o equipamento, desconectar o carregador e remover periféricos. Remover os parafusos conforme o manual de serviço (incluindo os localizados sob o compartimento/leitor óptico, quando aplicável).  
1.4. Utilizar pulseira antiestática aterrada e seguir os cuidados de proteção `ESD`.  
1.5. Soltar as travas da carcaça com espátula plástica, sem forçar encaixes, e desconectar cabos internos (como alto-falante, se necessário) com segurança.  
1.6. Desconectar o conector da bateria principal da placa-mãe puxando pelo conector, nunca pelo cabo.  
1.7. Instalar bateria compatível com o modelo, conferindo *part number*, tensão nominal, capacidade (`Wh`) e conector.  
1.8. Posicionar e fixar a bateria sem comprimir, dobrar ou tensionar cabos, garantindo o fechamento livre da carcaça.  
1.9. Reconectar cabos internos, fechar o equipamento, conectar o carregador e realizar carga completa.  
1.10. Ligar o equipamento e confirmar o reconhecimento da bateria no sistema e o carregamento ativo.  
1.11. Testar autonomia e estabilidade de funcionamento fora da tomada.  
1.12. Executar calibração da bateria por 2 ciclos completos (ou conforme orientação do fabricante).  
*Verificação:* O notebook liga e opera fora da tomada sem `NO BOOTABLE DEVICE`, e o sistema reconhece a carga e o estado da bateria.

### Medidas preventivas: 

- ##### Conservação da bateria de íons de lítio

* Manter a carga preferencialmente entre 20% e 80%. 
 
* Evitar descargas profundas.

* Evitar permanência prolongada em 100%.

* Controlar a temperatura no uso do notebook (não obstruir entradas de ar, evitar superfícies que não permitem ventilação, como sobre o colo.).

* Evitar ciclos completos de carga e descarga.

* Armazenar com aproximadamente 50% de carga em ambiente fresco e seco.

- ##### Padronização para modo de inicialização em UEFI (não aplicada neste incidente[^1]) 

2. Convertendo o formato do disco:
  
2.1. Confirmar suporte a `UEFI`, realizar backup e, se o BitLocker estiver ativo, salvar a chave de recuperação e suspender temporariamente a proteção conforme a política interna.  
2.2. Abrir o PowerShell como administrador e executar `Get-Disk` para identificar o disco do sistema e confirmar se está em estilo `MBR`.  
2.3. Executar `mbr2gpt /validate /disk:0 /allowFullOS` (ajustando o índice do disco conforme o `Get-Disk`). Só avançar se a validação passar sem erros.  
2.4. Executar `mbr2gpt /convert /disk:0 /allowFullOS` e aguardar a conclusão sem interromper o processo.  
2.5. Reiniciar, entrar no BIOS/UEFI, alterar de `Legacy/CSM` para `UEFI` e priorizar o *Windows Boot Manager*.  
2.6. Executar `Get-Disk | Format-Table Number, PartitionStyle` no PowerShell para confirmar `GPT` e validar o boot normal.  
2.7. Reativar o BitLocker (se aplicável), validar com o usuário e registrar o número do disco, validação, conversão e testes realizados.  
*Verificação:* `Get-Disk` exibe `GPT` no disco do sistema e o equipamento inicializa diretamente em modo `UEFI`.

## Resultado e Observações

* **Resultado obtido:** Equipamento inicializando normalmente sem necessidade de ajuste manual recorrente no modo de boot e operando com autonomia fora da tomada.
* **Observação sobre retenção CMOS/RTC:** Durante o diagnóstico, notou-se que a retenção das configurações do BIOS/UEFI e do relógio (`RTC`) quando a bateria principal está ausente e somente pela pilha CRR2032 exige verificação dedicada do circuito/pilha CMOS, registrada no backlog técnico do repositório para acompanhamento futuro.

## Informações Complementares

* **Tags de busca:** `notebook`, `inicializacao`, `no bootable device`, `mbr`, `gpt`, `bateria`, `uefi`, `legacy`, `acer aspire e5573g`
* **Histórico de revisões:**
  * `v1.0` (2026-07-17): Registro inicial do incidente e procedimento de resolução.


> [!NOTE]
> Os passos detalhados e mais explicativos demonstrando o processo de resolução recomendado no curso da Cisco Networking Academy, "IT Customer Support Basics", com pesquisa, hipóteses e testes, estão descritos em **Processo de resolução**. 

## REFERÊNCIAS E FONTES TÉCNICAS

### Inicialização e Particionamento
* [Acer Community — Erro "No Bootable Device"](https://community.acer.com/pt/kb/articles/94-mensagem-de-erro-nenhum-dispositivo-de-arranque)
* [Acer Community — BIOS, UEFI, MBR, GPT e inicialização múltipla](https://community.acer.com/en/discussion/271870/uefi-bios-mbr-gpt-disks-and-multi-boot)
* [Microsoft Q&A — UEFI ou Legacy no Windows 10](https://learn.microsoft.com/pt-br/answers/questions/4199903/uefi-ou-legacy-windows-10)
* [Microsoft Learn — Documentação oficial do MBR2GPT](https://learn.microsoft.com/pt-br/windows/deployment/mbr-to-gpt)
* [YouTube — Conversão de Legacy para UEFI (demonstração prática)](https://www.youtube.com/watch?v=qagvw8iRPJ4)

### BIOS, RTC e CMOS
* [Acer Community — Substituição da bateria CMOS](https://community.acer.com/pt/kb/articles/14725-substituicao-da-bateria-cmos)
* [YouTube — Estudo do circuito RTC (Real Time Clock)](https://www.youtube.com/watch?v=WaeN5INrzFE)
* [YouTube — Perda das configurações da BIOS (caso semelhante)](https://www.youtube.com/watch?v=xP1v34YLTew)
* [YouTube — Medição de carregador e bateria CMOS com multímetro](https://www.youtube.com/watch?v=ZKvkLKaF8tk)

### Bateria e Alimentação
* [Acer Community — Reset da bateria interna](https://community.acer.com/pt/kb/articles/75-reset-da-bateria-interna)
* [Microsoft Learn — Opções de linha de comando do Powercfg](https://learn.microsoft.com/pt-br/windows-hardware/design/device-experiences/powercfg-command-line-options)
* [YouTube — Relatório de bateria pelo Prompt de Comando](https://www.youtube.com/watch?v=zY4uOIsIQzw)
* [bringIT — Calibragem de bateria de notebook](https://suporte.bringit.com.br/hc/pt-br/articles/200970947-Como-calibrar-a-bateria-do-meu-notebook)
* [Battery University — Avaliação e reparo de baterias (BU-911)](https://www.batteryuniversity.com/article/bu-911-how-to-repair-a-laptop-battery)
* [Battery Swap Station — Diferença entre mAh e Wh](https://batteryswapstation.com/pt/mah-vs-wh/)
* [Battery University — Conservação de baterias de íons de lítio (BU-808)](https://www.batteryuniversity.com/article/bu-808-how-to-prolong-lithium-based-batteries)
* [Microsoft Support — Cuidados com a bateria no Windows](https://support.microsoft.com/pt-br/windows/experience/power-battery/caring-for-your-battery-in-windows)

### Segurança e Manutenção Física
* [ASUS Support — Cuidados contra descarga eletrostática (ESD)](https://www.asus.com/br/support/faq/1045590)
* [YouTube — Desmontagem do notebook (referência visual)](https://www.youtube.com/watch?v=iur6mcvka_4)

<p align="center">
  <b><big><a href="#topo">⬆️ Voltar ao Topo</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="troubleshooting-process.md">➡️ Processo de resolução</a></big></b>
</p>

<!-- 
=============================================
============= Notas de rodapé =============== 
=============================================
-->

[^1]: Optou-se por encerrar este ciclo de resolução apenas com a substituição da bateria principal, pois ela já supria a necessidade imediata de hardware e restaurava o funcionamento pleno do equipamento. Como há **planejamento futuro para instalar um SSD e realizar uma instalação limpa do sistema operacional em UEFI (padrão GPT), a conversão do HD atual foi dispensada**, já que a futura migração, registrada no Backlog, resolverá de forma definitiva o conflito entre BIOS Legacy e padrão UEFI.