<a id="topo"></a>

# Falha de inicialização (`NO BOOTABLE DEVICE`) e problemas de alimentação

<p align="center">
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp; <b><big><a href="troubleshooting-process.md">➡️ Processo de resolução</a></big></b>
</p>

## Visão geral

Notebook com problema de retenção na bateria passou a apresentar falha de inicialização que exigia alteração manual do modo de inicialização para `Legacy`, após permanecer desconectado da alimentação elétrica. Caso o ajuste não fosse realizado, ao inicializar apresentava a mensagem `NO BOOTABLE DEVICE`.

Durante a investigação, também foi registrada uma observação sobre a retenção das configurações do BIOS/UEFI e do relógio (RTC) quando a bateria principal está desconectada e o equipamento depende apenas da pilha CR2032[^1]. Essa observação não caracteriza um defeito confirmado e fica documentada apenas como referência para uma investigação a ser feita se ocorrer algo que esteja relacionado.

| CAMPO | DESCRIÇÃO |
|:---|:---|
| **CÓDIGO DO ARTIGO** | KB-HW-202607-01 |
| **CATEGORIA** | Hardware (`HW`) |
| **STATUS** | Publicado |
| **VERSÃO** | 2.2.0 |
| **CRIADO EM** | 2026-07-17 |
| **MODIFICADO EM** | 2026-12-05 |
| **AUTOR** | Breno Bergman |
| **RESPONSÁVEL PELA REVISÃO** | Breno Bergman |
| **NÍVEL DE SUPORTE** | Nível 1 / Nível 2 |
| **CLASSIFICAÇÃO DO PROBLEMA** | Hardware, alimentação e inicialização (BIOS/UEFI) |
| **SINTOMAS / DESCRIÇÃO DO PROBLEMA** | Notebook funciona apenas conectado à tomada e exige alterar o modo de inicialização para `Legacy` a cada inicialização após um tempo fora da tomada; sem o ajuste, exibe `NO BOOTABLE DEVICE`. |
| **AMBIENTE AFETADO** | Notebook com bateria principal esgotada e sistema operacional configurado em modo `Legacy`, enquanto o firmware retorna ao padrão `UEFI`. |
| **CAUSA RAIZ** | Bateria principal no fim da vida útil, não retendo carga e não contribuindo no circuito para preservação das configurações da BIOS/UEFI. |

## Escopo e Decisão Técnica

* **Ação executada:** Substituição da bateria principal.

* **Ação dispensada neste ciclo:** Conversão de partição `MBR` para `GPT` via `mbr2gpt` no disco mecânico atual, pois o equipamento tem planejamento de upgrade para SSD com instalação limpa em `UEFI` (`GPT`)[^2]. O procedimento completo permanece documentado abaixo para cenários no qual a conversão imediata seja necessária.

## Procedimento de Resolução: substituição da bateria principal

1. Realizar backup dos arquivos importantes e confirmar a integridade antes de iniciar qualquer intervenção física.  
2. Preparar bancada limpa, com superfície não abrasiva, proteção contra descarga eletrostática (`ESD`) — descalço (piso não acarpetado) segurar em objeto metálico por um tempo e outros processos e equipamentos se disponível — e organizador para parafusos.  
3. Desligar completamente o equipamento, desconectar o carregador e remover periféricos. Deixar o dispositivo sobre a bancada, fechado e na posição da tampa inferior voltada para cima. Remover os parafusos visíveis sobre ela, retirar o leitor de DVD puxando ele como uma gaveta, retirar os parafusos que estavam debaixo dele.
4. Começar a desprender, com auxílio de espátulas de plástico (ou outro objeto de mesma propriedade), sem forçar encaixes, pela lateral onde fica o leitor de DVD. Apenas desprender e não levantar a carcaça mais que 5 cm, com **atenção ao fio dos alto-falantes**.
5. Com toda a tampa desprendida, apoiar ela sobre o notebook de modo que o fio dos alto-falantes fique exposto na conexão com a placa e desconectar ele.  
7. Evitando encostar na placa, retirar o conector da bateria e removê-la. Verificar etiqueta e adquirir uma com o modelo (**AL15A32**), tensão (**14.8 V**), **formato e conexão** com a placa **iguais**, podendo variar o mAh.  
8. Posicionar a nova bateria sem comprimir, dobrar ou tensionar cabos, garantindo o fechamento livre da carcaça e conectá-la.  
9. Reconectar alto-falantes na carcaça, e voltá-la novamente no lugar começando pelo contrário da abertura, o que tem mais portas de entrada. Pressionar levemente até que fique visível que não há fendas entre a tampa inferior e a estrutura do notebook. Colocar os parafusos que ficam debaixo do leitor de DVD (**parafusando o suficiente para até ter uma leve resistência, sem exagerar**) e inserir ele novamente, observando qual o parafuso que o prende na tampa inferior e voltar este. Depois, voltar apenas os 4 parafusos dos cantos e um 1 ou 2 no meio.  
10. Conectar no carregador e deixar até que o led indicador de carga fique azul. Desconectar, ligar o equipamento e confirmar o reconhecimento da bateria no sistema e o carregamento ativo (porcentagem deve estar indicando pelo menos mais de 90%).  
11. Testar autonomia e estabilidade de funcionamento fora da tomada.
12. Se estável, até este ponto, voltar todos os parafusos. Caso apareça algo de anormal, checar encaixe dos conectores ou partir para possível outro problema.  
13. Executar calibração da bateria apenas se recomendado pelo fabricante ou então a porcentagem exibida estar errada (desligamento antes de chegar no nível crítico ou então mudança abrupta de porcentagem).

**Verificação:** Ao desligar totalmente o notebook e ligá-lo, ele inicializa e opera fora da tomada sem `NO BOOTABLE DEVICE`, e o sistema reconhece a carga e o estado da bateria.

## Resultado e Observações

* **Resultado obtido:** Equipamento inicializando normalmente sem necessidade de ajuste manual recorrente no modo de boot e operando com autonomia fora da tomada.
* **Observação sobre troca da pilhar CR2032 do circuito CMOS/RTC**: Se caso estiver com mais de 3 anos ou com tensão abaixo da nominal, menos de 2,90 V, substituí-la.
* **Observação sobre retenção CMOS/RTC:** Durante o diagnóstico, notou-se que a retenção das configurações do BIOS/UEFI e do relógio (`RTC`) quando a bateria principal está ausente e somente pela pilha CR2032 exige verificação dedicada do circuito/pilha CMOS.

### Medidas preventivas: 

- **Conservação da bateria de íons de lítio**

  - Manter a carga preferencialmente entre 20% e 80%. 
  - Evitar descargas profundas.
  - Evitar permanência prolongada em 100%.
  - Controlar a temperatura no uso do notebook (não obstruir entradas de ar, evitar superfícies que não permitem ventilação, como sobre o colo.).
  - Evitar ciclos completos de carga e descarga.
  - Armazenar com aproximadamente 50% de carga em ambiente fresco e seco.

- **Conversão do formato do disco utilizando MBR2GPT, caso do Windows (não aplicada neste incidente[^2])**

1. Confirmar suporte a `UEFI`, realizar backup dos dados importantes e, se o BitLocker estiver ativo, salvar a chave de recuperação e suspender temporariamente a proteção conforme a política interna.
2. Abrir o PowerShell como administrador e executar `Get-Disk | Format-Table Number, FriendlyName, PartitionStyle, OperationalStatus -AutoSize` para identificar o disco do sistema operacional, confirmar o número (`Number`) correspondente ao disco de boot/sistema e verificar se o `PartitionStyle` atual é `MBR`. **Nunca assumir que o disco é `0` sem conferir a saída do comando.**
3. Substitua `<NÚMERO_DO_DISCO>` pelo índice exato obtido no passo anterior e executar `mbr2gpt /validate /disk:<NÚMERO_DO_DISCO> /allowFullOS` (ex.: se o disco do sistema for o `1`, use `/disk:1`). Só avance se a validação concluir sem erros.
4. Com o mesmo `<NÚMERO_DO_DISCO>` validado, executar `mbr2gpt /convert /disk:<NÚMERO_DO_DISCO> /allowFullOS` e aguardar a conclusão sem interromper o processo ou desligar o equipamento.
5. Reiniciar, entrar no BIOS/UEFI, alterar o modo de inicialização de `Legacy/CSM` para `UEFI` e colocar o *Windows Boot Manager* em primeiro na prioridade de *boot* (caso disponível).
6. Abrir o PowerShell e executar `Get-Disk | Format-Table Number, FriendlyName, PartitionStyle` para confirmar que o disco `<NÚMERO_DO_DISCO>` agora exibe `GPT` e validar a inicialização normal do sistema.
7. Reativar o BitLocker (se aplicável), validar o funcionamento com o usuário e registrar o número do disco utilizado, o resultado da validação, a conversão e os testes realizados.

**Verificação:** O disco `<NÚMERO_DO_DISCO>` aparece como `GPT` no `Get-Disk` e o sistema operacional carrega normalmente `UEFI`.

## Histórico de revisões

| Versão | Data | Alterações |
|:---|:---|:---|
| 1.0.0 | 17/07/2026 | Criação da estrutura do artigo. |
| 2.0.0 | 04/12/2026 | Refatoração da estrutura do artigo e correção da disposição |
| 2.1.0 | 04/12/2026 | Acrescentando processo de resolução, medidas preventivas e informações adicionais |
| 2.2.0 | 05/12/2026 | Organizando, filtrando e corrigindo informações nos procedimentos. |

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

[^1]: Ocorreu apenas o registro pela decisão por análise de risco-benefício (triage / contenção segura) constatar irrelevância de testes e possíveis procedimentos invasivos diante da solução pela troca da bateria principal.

[^2]: Optou-se por encerrar este ciclo de resolução apenas com a substituição da bateria principal, pois ela já supria a necessidade imediata de hardware e restaurava o funcionamento pleno do equipamento. Como há **planejamento futuro para instalar um SSD e realizar uma instalação limpa do sistema operacional em UEFI (padrão GPT), a conversão do HD atual foi dispensada**, já que a futura migração, registrada no Backlog, resolverá de forma definitiva o conflito entre BIOS Legacy e padrão UEFI.