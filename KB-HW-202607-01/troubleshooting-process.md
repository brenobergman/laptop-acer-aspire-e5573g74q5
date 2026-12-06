<a id="topo"></a>
# 🛠️ Processo de resolução de problema em 8 passos aplicado a problema de inicialização e bateria de um notebook

<p align="center">
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp; <b><big><a href="knowledge-base.md">➡️ Base de Conhecimento Técnica</a></big></b>
</p>

## Resumo executivo

* **Objetivo:** Demonstrar a aplicação estruturada do ciclo de *troubleshooting* em 8 passos (*Cisco IT Customer Support Basics*) na resolução de um incidente real de hardware e firmware.
* **Cenário Avaliado:** Notebook Acer Aspire E5-573G-74Q5 apresentando perda de configurações da BIOS (reset de *Legacy* para *UEFI* com erro `No Bootable Device`) e falha de carregamento da bateria.
* **Abordagem:** Isolamento de causa raiz, inspeção visual, diagnóstico via CLI (`powercfg`), aferição elétrica com multímetro, protocolos ESD, matriz de testes e gestão de risco/escopo (*triage*).
* **Desfecho:** Identificação da degradação da bateria principal como causa raiz efetiva, substituição validada em testes de estabilidade e decisão para contenção segura de comportamento secundário no circuito RTC/CMOS.

> [!NOTE]
> **Vídeo do procedimento**
>
> [![YouTube](https://img.shields.io/badge/Assistir%20ao%20reparo-red?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=jOHRt1e4rxw) 
> * Procedimento resumido + dicas de uso/manutenção.

---
> [!IMPORTANT]
> Essa documentação foi incluída neste incidente **em específico** para mostrar o processo de resolução recomendado no curso da Cisco Networking Academy, *"IT Customer Support Basics"*, aplicado neste caso e resumido no vídeo.

Visualmente, o processo de resolução pode ser compreendido no diagrama abaixo. O ponto central evidenciado por essa visualização é o passo 7, onde ocorre a **iteração** enquanto o problema não é resolvido — caracterizando o processo como um **ciclo**. Ou então, no passo 7, se decide o escalonamento do problema, que não está sendo considerado nesse diagrama.

```mermaid
flowchart TD
    P1["1. Definição do problema<br><i>(Identificar sintomas)</i>"] --> P2["2. Informações detalhadas<br><i>(Logs, testes, histórico)</i>"]
    P2 --> P3["3. Identificação da provável causa<br><i>(Formular hipóteses)</i>"]
    P3 --> P4["4. Plano para a resolução<br><i>(Como executar)</i>"]
    P4 --> P5["5. Implementar o plano<br><i>(Executar testes/trocas)</i>"]
    P5 --> P6["6. Observar Resultados & Verificar<br><i>(Testar funcionamento)</i>"]
    P6 --> P7{"7. O problema foi resolvido?"}
    P7 -- "Não (Iterar)" --> P1
    P7 -- "Sim" --> P8["8. Documentar os Resultados<br><i>(Base de Conhecimento / Ticket)</i>"]
```

> 📌 **Nota de Metodologia:** O diagrama acima é uma representação autoral baseada na metodologia apresentada no curso da Cisco Networking Academy.

---

## 📍 Sumário

* **[1. Definição do problema](#1-definicao-problema)**
* **[2. Informações detalhadas](#2-informacoes-detalhadas)**
* **[3. Identificação da provável causa](#identificacao-da-provavel-causa)**
* **[4. Plano para a resolução](#plano-para-a-solucao)**
* **[5. Implementar o plano](#implementar-plano)**
* **[6. Observar resultados & verificar](#observar-resultados-verificar)**
* **[7. O problema foi resolvido?](#problema-resolvido)**
* **[8. Documentar os resultados](#documentar)**
* **[Conclusão](#conclusao)**
* **[Referências](#referencias)**

---

<a id="1-definicao-problema"></a>

## 1. Definição do problema 

Na etapa inicial o problema deve ser definido claramente por seus sintomas e onde de fato ocorre. Isso a fim de definir o **escopo** e se concentrar em onde realmente uma alteração fará efeito para uma resolução rápida.

O problema principal que incomodava o usuário é a inicialização, que ele tinha que intervir na maioria das vezes para iniciar. Ele ligava o notebook, a tela ligava junto com o cooler e a luz de energia, e então desligava tudo; isso duas ou três vezes. Então, na próxima vez que isso ocorria aparece o logo da Acer (Post) e logo após o aviso `NO BOOTABLE DEVICE`. O que o usuário fazia para contornar isso é alterar o modo de inicialização de UEFI (padrão do firmware) para Legacy, na BIOS. Porém, isso era necessário, nos últimos tempos, em todas as inicializações. 

<div align="center">
  <br />
  <img
    src="images/01-erro-inicializacao.png"
    alt="Tela com o erro da inicialização: 'No Bootable Device'"
    width="500"
  />
  <br />
  <sub><i>Imagem 1 — Erro "No Bootable Device" ao inicializar.</i></sub>
  <br /><br /><br />
  <img
    src="images/02-mudança-de-boot.png"
    alt="Tela da BIOS alterando o modo de inicialização de UEFI para Legacy"
    width="500"
  />
  <br />
  <sub><i>Imagem 2 — Alterando o modo de inicialização na BIOS, de UEFI para Legacy.</i></sub>
  <p>&nbsp;</p>
</div>

Mas ocorria também a questão da bateria não reter carga, que já vinha um tempo assim. Conforme relato, por mais que se deixasse por horas a fio, a porcentagem não alterava de 0%. E somente ligava conectado à energia e, se desconectado do cabo de alimentação, o aparelho desligava.

A bateria era original e de 2015, então o usuário já sabia que precisaria trocar, no entanto, como o notebook ainda estava funcionando mesmo com a bateria ruim (como um desktop) ele a deixou assim. Mas o que realmente incomodava era a questão de ter que intervir a cada inicialização.

<div align="center">
  <br />
  <img
    src="images/03-porcentagem-bat.png"
    alt="Porcentagem em 0% informada pelo sistema operacional"
    width="500"
  />
  <br />
  <sub><i>Imagem 3 — A porcentagem de carga informada pelo sistema operacional sem mudança.</i></sub>
  <p>&nbsp;</p>
</div>

Portanto, eram dois problemas, um de inicialização e outro de bateria, que poderia estar relacionado. Por isso é importante adquirir mais detalhes com o passo 2.

### Problema:

**Notebook não inicializa normalmente e não carrega a bateria.** 

### Sintomas:  

- Não liga sem estar conectado na tomada.
- Mesmo carregando por horas a bateria não muda de 0%.
- Depois de até três tentativas ele inicializa, aparece a logo da Acer, mas logo aparece `No Bootable Device`.
- Para inicializar é alterado o modo de inicialização de UEFI (padrão da BIOS) para Legacy.

> [!NOTE]
>
> ## Por que não inicializa no modo de inicialização UEFI, padrão do firmware nesse caso?
>
> Cada modo utiliza um mecanismo e formato de particionamento diferente para localizar e executar os arquivos de inicialização nos dispositivos conectados, como HDDs, SSDs e pendrives. No caso, o sistema operacional havia sido instalado em um disco com particionamento MBR, utilizando o modo Legacy. Nesse modo, a inicialização ocorre por meio do código de boot localizado no MBR do disco.
>
>Já no modo UEFI, o firmware procura um carregador de inicialização no formato EFI (`.efi`), normalmente armazenado em uma partição específica chamada EFI System Partition (ESP), geralmente formatada em FAT32. Em instalações convencionais do Windows, essa configuração exige que o disco do sistema utilize o particionamento GPT.
>
>Portanto, como o sistema havia sido instalado em MBR no modo Legacy, ele não possuía a estrutura de inicialização UEFI necessária para iniciar diretamente nesse modo. Para inicializá-lo, seria necessário utilizar o modo Legacy (ou CSM, caso disponível) ou converter o disco para GPT e configurar os arquivos de inicialização UEFI.
>
> Tabela comparativa entre os formatos de particionamento MBR e GPT:
>
> | MBR — Master Boot Record | GPT — GUID Partition Table |
> | :--- | :--- |
> | Tradicionalmente utilizado com BIOS Legacy. | Projetado para funcionar com UEFI. |
> | Suporta até 4 partições primárias, sem considerar partições estendidas. | Suporta muitas partições, conforme o sistema operacional e a implementação. |
> | Tem limite aproximado de 2 TB para discos com setores lógicos de 512 bytes. | Permite utilizar discos maiores que 2 TB. |
> | Armazena informações de inicialização no início do disco. | Mantém cópias redundantes das estruturas de particionamento e mecanismos de verificação de integridade. |

<a id="2-informacoes-detalhadas"></a>

## 2. Informações detalhadas

Nesta etapa, mais informações são buscadas com base no problema definido. Ou seja, enquanto na etapa anterior era buscado O QUE ERA, agora se busca: desde quando ocorre, algo alterado antes do funcionamento normal, etc. Com estas informações o que se tinha do problema deixa apenas de ser uma definição dele para uma descrição mais completa dele, de seu "entorno" e de seu histórico. Essas informações a mais, unidas, ajudam a obter **pistas** sobre a provável causa.

Foi apurado se algo havia sido alterado no dispositivo antes do surgimento das falhas na inicialização, já que configurações incorretas ou outros eventos podem provocar o sintoma. O histórico indicou que os erros começaram há cerca de três anos, em paralelo a desligamentos inesperados causados por leitura incorreta da porcentagem da bateria. Mais recentemente, as falhas se tornaram mais frequentes e após uma calibração feita para corrigir a indicação de carga (processo de descarregar completamente e carregar novamente, que pode corrigir erro de registro de porcentagem, mas pode gerar desgaste), a bateria parou de carregar, o notebook passou a funcionar apenas conectado à tomada e a necessidade de intervenção na inicialização predominou.

Com base nisso, um teste rápido foi realizado para validar a relação com a degradação da bateria: alterar uma configuração na BIOS, desligar o notebook mantendo-o na tomada e verificar se o ajuste permanecia salvo. As configurações foram mantidas com o carregador conectado, mas se perderam após algum tempo fora da tomada. Isso indicou que a energia da fonte chega ao circuito de alimentação e à memória de configuração, e que a bateria auxiliava na retenção quando o equipamento ficava desconectado.

Outra informação percebida enquanto se analisava o processo de carregamento, foi que o led, que indica que o equipamento está carregando, pisca a cada 20 segundos. Foi questionado se quando o notebook carregava normalmente isso acontecia, mas o usuário informou que nunca prestou atenção nisso. Esse comportamento do led pode indicar alguma falha no processo de comunicação com a bateria, rejeição do componente ao sistema ou até o bloqueio da mesma, se estiver no fim da vida útil, pelo BMS (Battery Management System). Contudo, nesse momento, ainda eram apenas hipóteses e não se tinha a certeza de que era um comportamento anormal.

> [!NOTE]
> Foi constatado que era pela bateria esse comportamento do led, pois com o procedimento da troca dela, isso não ocorreu mais. Aqui ele entrou mais como uma observação a parte e não como um detalhe a mais. Porque não se tinha a certeza, durante a etapa 2, de ser um comportamento advindo da degradação da bateria, só foi confirmado com a troca na etapa 5.

<div align="center">
  <br />
  <img
    src="images/04-na-energia.png"
    alt="Notebook ligando normalmente se deixado conectado à energia"
    width="500"
  />
  <br />
  <sub><i>Imagem 4 — Inicialização normal pela preservação das configurações pela energia da tomada.</i></sub>
  <p>&nbsp;</p>
</div>

Então, principalmente pela inicialização apresentar mais vezes o erro em sequência de um procedimento que acarretou também com perda da capacidade da bateria de armazenar a carga, esse processo de encontrar detalhes levou a uma pista importante, a bateria como uma possível causa.

### Detalhes:

- Após tentativa de calibração o notebook passou a depender da tomada, sem retenção de carga.
- Falhas de inicialização se predominaram após a tentativa de calibração.
- Quando conectado à energia após desligado, as configurações são mantidas na inicialização seguinte.

<a id="identificacao-da-provavel-causa"></a>

## 3. Identificação da provável causa 

Aqui é feita uma lista das causas possíveis, da mais simples e fácil a mais complexa e difícil de lidar. E uma delas é selecionada para seguir com o próximo passo, começando pelo início da lista. As causas menos prováveis devem ser descartadas pelo que é apurado das informações que se obteve dos passos anteriores. Isso já é o filtro do **isolamento de causas**.

Há a opção, para se ter mais certeza ou facilidade na resolução, de fazer pesquisa sobre o problema com as informações que se tem. Algumas formas de fazer a pesquisa incluem: consultar uma IA (consciente de que ela pode errar), ler fóruns online ou perguntar neles, consultar base de conhecimento de problemas conhecidos, ler artigos de sites.

Neste problema, foi tentado obter ajuda dos artigos do suporte oficial da Acer, porque pode ter algo em específico que o fabricante do notebook pode trazer de informação, como ela é a detentora das informações sobre ele. No entanto, consultando pelo SN (Serial Number), foi descoberto que já não constam informações sobre o modelo. Como é um dispositivo antigo, é comum a descontinuidade da disposição das informações. Mas pela palavra-chave "No Bootable Device" na pesquisa geral pelos artigos foi encontrado um conteúdo, dentre muitos, relacionado com o problema. Porém, apenas falava sobre a alteração na BIOS do modo de inicialização. 

<div align="center">
  <br />
  <img
    src="images/05-suporte-acer.png"
    alt="Site de suporte da Acer aplicada a pesquisa com a palavra-chave 'nenhum dispositivo inicializáel'"
    width="500"
  />
  <br />
  <sub><i>Imagem 5 — <a href="https://www.acer.com/br-pt/search/search-support?search=nenhum%20dispositivo%20inicializ%C3%A1vel">Suporte oficial da Acer</a> após busca por palavra-chave.</i></sub>
  <p>&nbsp;</p>
</div>

Partiu-se para uma busca geral pelo navegador por `"E5-573G-74Q5" "no bootable device"`, porque utilizando o mecanismo de busca Google isso filtra a busca por exatamente estas palavras no conteúdo web, pelo uso dos operadores aspas. Unindo esses dois o conteúdo focará no modelo exato do notebook e na mensagem exata do erro. Mesmo valendo-se dessa técnica de pesquisa avançada os conteúdos que pareceram eram genéricos, sem especificidade com o problema enfrentado.

<div align="center">
  <br />
  <img
    src="images/06-pesquisa-avancada.png"
    alt="Instruções que o Google fornece para pesquisa avançada, usando operadores"
    width="500"
  />
  <br />
  <sub><i>Imagem 6 — <a href="https://support.google.com/websearch/answer/2466433">Instruções de pesquisa avançada com operadores do Google</a>.</i></sub>
  <p>&nbsp;</p>
</div>

Por fim, como alternativa rápida após as buscas anteriores, foi enviado um prompt direto a IA Gemini, do Google, com o resumo do caso. O objetivo era obter mais um indicativo sobre o papel da bateria ou identificar algum ponto ainda não observado, mantendo senso crítico para validar qualquer sugestão frente ao comportamento já levantado. O prompt e os principais trechos da resposta aparecem nas imagens a seguir.

<div align="center">
  <img
    src="images/07-prompt-gemini.png"
    alt="Prompt utilizado no Gemini descrevendo o problema."
    width="400"
  />
  <br />
  <sub><i>Imagem 7 — Prompt feito para a inteligência artificial Gemini.</i></sub>
  <br /><br /><br />
  <img
    src="images/08-1resultado-gemini.png"
    alt="IA explicando que o problema pode ser decorrente da bateria principal e CMOS"
    width="500"
  />
  <br />
  <sub><i>Imagem 8 — Parte 1 da resposta da IA.</i></sub>
  <br /><br /><br />
  <img
    src="images/09-2resultado-gemini.png"
    alt="IA explicando os modos de inicialização, o fato de não inicializar no padrão do firware e o fato de a porcentagem da bateria não alterar de 0%"
    width="500"
  />
  <br />
  <sub><i>Imagem 9 — Parte 2 da resposta da IA.</i></sub>
  <p>&nbsp;</p>
</div>

Diante do que foi obtido e o fato de a bateria ter relação no problema, ela aparece já na primeira hipótese. Além disso, visto que é necessária intervenção do usuário na BIOS muitas vezes, a bateria CMOS que desempenha um papel de garantir que tais configurações não sejam perdidas pode também ter sido desgastada junto, como apontado pela IA, e também entra na hipótese. Já que possivelmente o circuito ficou só dependente dela com a falta da contribuição da principal.

Contudo, pode ser outra a causa. Por isso, o caminho até a energia chegar e carregar a bateria pode ser uma causa, porque se ele estiver com falha logicamente a bateria não irá ser carregada, apesar da bateria ser antiga e provavelmente estar no fim da vida útil. Por isso se tem mais uma hipótese. Ademais, em ambas as hipóteses a CMOS entra na lista por ser algo comum de perder a capacidade com o tempo.

A hipótese da lista abaixo que foi selecionada para andamento do processo foi a que está em destaque.

> [!TIP]
> Problemas no circuito que preserva as configurações não foram listados por conta de na etapa 2, com o teste de configurar e deixar conectado à fonte, ser constatado que ele está recebendo energia, já que preservou as configurações. Isso foi importante para eliminar uma possibilidade.

### Lista de prováveis causas:

1. **Bateria principal e bateria CMOS do notebook no fim da vida útil**
2. Carregador do notebook não carregando a bateria principal e bateria CMOS no fim da vida útil.

<a id="plano-para-a-solucao"></a>

## 4. Plano para a resolução 

Agora, com o escopo do que tem que ser resolvido, com as pistas do que pode ser e uma hipótese, é o momento de ter um roteiro de como trabalhar na resolução para que esta tenha êxito. Logo, um plano para como resolver é traçado a partir de uma hipótese do passo 3. Observe abaixo que ele pode ter alternativas dentro dele mesmo caso algo dê errado na própria hipótese selecionada, conforme o que for sendo obtido na resolução.

> [!NOTE]
> Como o sistema operacional era Windows 10 o plano, obviamente, deve contar com as ferramentas que este SO tem e não com outras exclusivas de outros SOs. Ou seja, o contexto interfere no plano e consequentemente na resolução.

Para este problema e para muitos, é bom começar com o menos invasivo, para não correr o risco com alternativas que exigem desmontagem do equipamento. Isso é notado no plano quando se vem realizando testes e diagnósticos antes de realizar qualquer abertura do equipamento.

Do 1 ao 3 são feitas ações para garantir que é a bateria. Ao completar o passo 3 haverá informações suficientes para poder continuar com o descrito no passo 5 ou para desviar para outra causa, conforme o passo 6. Portanto, esse plano considera que ainda podem surgir informações no processo que influenciarão na decisão de qual é a causa raiz.

### Plano caso seja a bateria principal e a bateria CMOS

1. Realizar reset da bateria e testar se volta a carregar (critério de aprovação: LED de carga ativo e incremento de percentual no SO).
2. Checar saúde da bateria pelo diagnóstico de gerenciamento de energia do Windows (`powercfg`), avaliando comunicação com o controlador e desgaste (critério de aprovação: comunicação normal e capacidade retida acima de 50% da original).
3. Checar carregador:
    - 3.1. Inspecionar visualmente cabo, conector P4 e carcaça (critério de aprovação: isolamento íntegro e sem nenhum sinal de curto, rompimento ou barulho anormal ao carregar).
    - 3.2. Aferir tensão de saída com multímetro (critério de aprovação: dentro de ±5% dos 19 V nominais, ou seja, entre 18,05 V e 19,95 V).
4. Se o carregador estiver fora da especificação:
    - 4.1. Testar o carregamento com outra fonte compatível (critério de aprovação: LED de carga ativo e incremento de percentual no SO).
5. Caso os testes confirmem falha nas baterias:
    - 5.1. Desmontar o equipamento seguindo protocolo ESD e desconectar a bateria principal.
    - 5.2. Verificar especificações da bateria original (modelo, tensão e conector).
    - 5.3. Medir tensão da pilha CMOS (critério de aprovação: próxima à tensão nominal de 3 V) e substituí-la caso esteja descarregada.
    - 5.4. Instalar nova bateria principal compatível, reconfigurar o modo de boot (`Legacy`) na BIOS e testar operação e retenção das configurações após desligamento completo sem tomada.
    - 5.5. Caso as configurações da BIOS ainda não sejam preservadas mesmo com ambas as baterias novas:
        - 5.5.1. Avaliar se a falha compromete o uso principal após a instalação da bateria principal ou se exige intervenção invasiva na placa-mãe para decidir entre contenção segura ou escalonamento.
6. Caso os testes iniciais descartem as baterias e apontem outro componente:
    - 6.1. Retornar à etapa de identificação de causa provável (Passo 3).
    - 6.2. Registrar novos sintomas/medições e abrir uma nova hipótese de falha.

<a id="implementar-plano"></a>

## 5. Implementar o plano 

Este é o passo onde ocorrem as intervenções apresentados no plano. Cada etapa é realizada por vez para garantir que de fato um passo resolve ou a sequência de passos está apresentando resultados.

### **🔍 Matriz de Testes**

Uma matriz de testes fornece de forma mais rápida e resumida os resultados dos testes. Isso é importante para saber se segue ou não com passos do plano que dependem dos resultados, como no 5, do plano. Ou seja, ela ajuda a decidir racionalmente conforme a especificidade de cada resultado possível. A cada resultado que for tendo, ela vai sendo construída e preenchida concomitantemente conforme os testes. Abaixo se tem a matriz utilizada neste incidente, com os resultados já previamente contidos nela, mais abaixo os testes que ela faz referência.

| Componente Analisado | Hipótese do Problema | Teste/Procedimento Executado | Resultado do Teste | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Bateria Principal** | Travamento ou falha temporária no circuito de controle de carga. | Reset de energia da bateria via *reset hole* e teste de carga na tomada. | Led indicando carregamento, mas sem alteração na porcentagem de carga (permanece em 0%). | ❌ Falha |
| **Bateria Principal (via SO)** | Degradação química severa ou perda de comunicação com o BMS. | Consultar relatórios `batteryreport` e `energy` do Windows. | Sem registros recentes no `batteryreport` e capacidade retida em apenas 35% no último carregamento total no `energy`. | ❌ Falha |
| **Carregador** | Mau contato, rompimento interno ou tensão fora da tolerância (±5%). | Inspeção visual e aferição da tensão DC com multímetro. | Visualmente íntegro; tensão aferida de 19,49 V (dentro da faixa de 18,05 V a 19,95 V). | ✅ OK |
| **Pilha CMOS (Original)** | Célula descarregada comprometendo a retenção da BIOS. | Medir tensão da pilha CR2032 com multímetro. | Tensão em 0 V (totalmente descarregada). | ❌ Falha |
| **Nova Pilha CMOS (Isolada)** | Falha no caminho do circuito da pilha para retenção das configurações. | Substituir por célula CR2032 nova (~3 V) e testar retenção da BIOS **sem** a bateria principal conectada. | Configurações da BIOS não preservadas sem a bateria principal. | ⚠️ Atenção (Exige diagnóstico técnico no circuito) |
| **Nova Bateria Principal** | Bateria original no fim da vida útil impedindo operação autônoma e estabilidade do circuito. | Instalar unidade compatível, configurar boot `Legacy` na BIOS e testar desligamento completo fora da tomada. | Operação normal sem tomada e configurações da BIOS preservadas. | ✅ OK |

> [!IMPORTANT]
> Uma rápida análise na matriz já confirma que era a bateria principal mesmo e destaca para averiguar o porquê de a CMOS, mesmo nova, não manter as configurações. 

### 1. Reset da bateria

Seguindo o plano, realizou-se o reset da bateria. Para tal procedimento, um objeto recomendado a ser introduzido é um clipe de papel (de preferência com o arame com uma ponta reta). O equipamento deve estar desconectado do adaptador de energia e totalmente desligado. O clipe deve ser inserido até alcançar o componente e pressionado (sem forçar) por 5 segundos. Depois, esperar mais alguns segundos, para dissipar energia, e então conectar a fonte ao notebook e ligá-lo.

> [!WARNING]
> Pressionar apenas levemente. Nesse modelo, a micro chave (*micro-switch*) interna não oferece retorno tátil ("clique" mecânico) perceptível ao toque, mas aciona sem necessidade de força. Pressionar em excesso pode danificar.

<div align="center">
  <br />
  <img
    src="images/10-reset-bat.jpg"
    alt="Parte inferior do notebook em que se encontra o orifício para realizar o reset da bateria."
    width="500"
  />
  <br />
  <sub><i>Imagem 10 — Reset hole (orifício de reset) do Acer E5-573G-74Q5.</i></sub>
  <p>&nbsp;</p>
</div>

O processo de reset não teve efeito nenhum sobre o dispositivo. Deixou-se carregando por mais de uma hora e a porcentagem permaneceu em 0%, apesar de o led indicador de carga estar aceso. Além de se desconectado do cabo de alimentação o equipamento desligava. Logo, fora seguido com o próximo item do plano, a checagem por software do estado da bateria e seus registros.

### 2. Diagnóstico por sofware

Umas funções disponíveis por linha de comando do diagnóstico de gerenciamento de energia do Windows possibilitam ter em mãos informações úteis sobre a bateria. Isso é obtido pelos comandos `powercfg /batteryreport` e `powercfg /energy`. Ambos geram um arquivo no formato HTML que pode ser aberto no navegador, que nem um site. São complementares, como mostra a tabela abaixo.

| Característica | `energy`	| `batteryreport` |
| :--- | :--- | :--- | 
| Objetivo	| Diagnosticar eficiência energética	| Avaliar bateria e histórico |
| Foco	| Windows, drivers, dispositivos e configurações | Bateria, capacidade e utilização |
| Detecta desgaste físico da bateria? |	Não diretamente |	Ajuda a estimar |
| Detecta problemas de software que consomem energia? |	Sim, identifica problemas potenciais	| Não é o foco |
| Precisa estar ocioso? |	Recomendado |	Não |

<div align="center">
  <br />
  <img
    src="images/11-software-gerenc-bat.png"
    alt="Tela do prompt de comando do Windows com a explicação dos comandos utilizados em destaque"
    width="500"
  />
  <br />
  <sub><i>Imagem 11  — Explicação dos comandos utilizados pela ajuda integrada do prompt de comando do Windows.</i></sub>
  <p>&nbsp;</p>
</div>

> [!WARNING]
> Por serem comandos que acessam informações e configurações protegidas do sistema, é necessário a elevação de UAC, executar como administrador

É melhor realizar primeiro o `batteryreport` e depois deixar o dispositivo ocioso por um tempo e sem nenhuma aplicação aberta além do interpretador de comandos para utilizar o `energy`. Abaixo o passo a passo:

```
Tecla Windows > digitar "prompt de comando" > botão direito sobre a aplicação "Prompt de Comando" > "Executar como administrador" > "Sim" > Digitar "powercfg /batteryreport" > aguardar alguns segundos > Digitar "powercfg /energy" > colar em uma nova aba do navegador "C:\Windows\System32\battery-report.html" e em outra "C:\Windows\System32\energy-report.html". 
```

> [!NOTE]
> `C:\Windows\System32` é o caminho onde se armazenam os arquivos gerados se for executado como administrador.

A imagem abaixo mostra o maior indicativo de que a bateria estava no fim da vida útil. A capacidade energética informada da última carga total apontava 12.994 mWh frente aos 37.000 mWh (37 Wh) originais — cerca de 35% da capacidade projetada, representando um desgaste de 24.006 mWh (aproximadamente 65%).

<div align="center">
  <br />
  <img
    src="images/12-result-software-gerenc-bat.png"
    alt="Destaque do diagnóstico do comando 'powercfg /energy' mostrando 12994 mWh de capacidade energética retida na última carga total."
    width="500"
  />
  <br />
  <sub><i>Imagem 12 — Evidência de perda de capacidade da bateria no relatório gerado pelo <code>powercfg /energy</code>.</i></sub>
  <p>&nbsp;</p>
</div>

Além disso, no `batteryreport`, não havia registros recentes de histórico de ciclos de carga e descarga, o que é coerente com o fato de a bateria permanecer estagnada em 0%. Enquanto o `powercfg /energy` ainda conseguia ler os parâmetros estáticos do controlador da bateria (BMS), a ausência de variação de carga impedia o registro de histórico ativo de uso.

> [!IMPORTANT]
> **Cálculo da capacidade restante:**
>
> ( [Capacidade atual] ÷ [Capacidade original] ) × 100 = [**Capacidade restante em %**]
>
> **Cálculo do desgaste estimado:**
> 
> 100% − [Capacidade restante em %] = [**Desgaste estimado em %**]

### 3. Teste do carregador

Antes de tudo, conferir minuciosamente se não há avaria, visualmente, é uma boa prática. O cabo e os pontos de conexão, bem como os contatos, devem ser analisados para certificar se estão isolados, não há sinais de queima e se estão brilhantes e limpos (no caso dos contatos). Apesar de simples, com isso é possível identificar riscos e problemas sem nenhum equipamento.

<div align="center">
  <br />
  <img
    src="images/13-diagnostico-carregador.png"
    alt="Cabo do adaptador de energia no ponto de alívio de tensão na junção com o plugue de alimentação sem nenhuma rachadura ou corte."
    width="500"
  />
  <br />
  <sub><i>Imagem 13 — Ponto de alívio de tensão (strain relief) íntegro durante checagem.</i></sub>
  <p>&nbsp;</p>
</div>

Como não apresentava rachaduras e nenhum outro sinal de atenção, seguiu-se para o teste da tensão com o multímetro. 

> [!CAUTION]
> Risco de choque elétrico ou danos ao equipamento de medição se protocolos de segurança não forem seguidos.

O teste no carregador se concentrou em checar se ele realmente fornece 19 volts nominais da etiqueta. Um equipamento para fazer a leitura dessa grandeza elétrica utilizado foi o multímetro.

> [!WARNING]
> ⚠️ **Protocolo de segurança para medir a tensão da fonte:**
> - Trabalhar em superfície seca, estável e não condutora.
> - Inspecionar a fonte, o cabo e o conector P4; não utilizar se houver danos.
> - Configurar o multímetro em tensão contínua (V⎓), na escala superior a que será medida o mais próximo do valor (se abaixo do que será medido, por exemplo, 2 V para medir 19 V, pode estragar o equipamento — estando acima não há problema), com ponta preta em COM e vermelha em V/Ω.
> - Confirmar a tensão nominal e a polaridade indicadas na etiqueta.
> - Não alterar a escala de medição durante a aferição.
> - Evitar encostar simultaneamente os contatos positivo e negativo, prevenindo curto-circuito.
> - Manipular as pontas de prova somente pelas partes isoladas.
> - Não abrir a fonte nem tocar em seus componentes internos.
> - Interromper a medição em caso de faísca, aquecimento, cheiro de queimado ou instabilidade.

Conforme especificado na fonte o positivo é no centro do plugue, então deve ser inserida a ponteira vermelha nele e a preta no lado externo. Neste modelo o polo positivo do plugue é mais difícil de alcançar. E a tensão nominal informada é 19 V.

Por fim, constatou-se que a tensão está íntegra. Considerando uma taxa de 5% de tolerância (18,05 V a 19,95 V), o resultado aferido, de no máximo 19,49 V, está dentro do normal.

<div align="center">
  <br />
  <img
    src="images/14-result-multimetro.png"
    alt="Multímetro apresentando 19,49 V ao encostar a ponteira vermelha no centro e a preta no metal externo do plugue de conexão com o notebook, com a escala de tensão contínua de 20 V, com a fonte conectada na tomada."
    width="500"
  />
  <br />
  <sub><i>Imagem 14 — Resultado da aferição da tensão em escala de tensão contínua de 20 V.</i></sub>
  <p>&nbsp;</p>
</div>

O teste do carregador serviu como mais uma garantia e um diagnóstico preventivo.

### 4. Desmontagem e troca das baterias

Diante dos testes e dá análise do que se tinha até então na matriz ficou claro que a causa apontava para as baterias ainda. Portanto, o passo 5 e seus subitens foram seguidos.

Antes de qualquer intervenção de desmontagem do notebook, devem ser seguidos cuidados básicos para garantir o êxito da operação. O essencial para este procedimento foi o que está descrito abaixo. Dependendo do procedimento ou da gravidade do estado do equipamento, muitas outras boas práticas e protocolos devem ser seguidos.

> [!CAUTION]
> Não tomar medidas antiestáticas pode levar a queima de componentes eletrônicos e consequentemente sua inutilização.

> [!WARNING]
>
> **🛡️ Segurança e Preparação da Bancada 🛡️** 
>
> - ⚠️ **Protocolo de Segurança Eletrostática (ESD):** 
>   - Desligar completamente o notebook.
>   - Desconectar o carregador, periféricos e demais cabos.
>   - Trabalhar em uma superfície rígida, limpa e seca, evitando carpete ou tapete.
>   - Evitar roupas que acumulem eletricidade estática, como lã e tecidos sintéticos.
>   - Se disponível, utilizar pulseira, manta e luvas antiestática (ESD).
>   - Preferencialmente, ficar descalço para reduzir o acúmulo de carga eletrostática, especialmente em piso adequado (não acarpetado).
>   - Antes de tocar nos componentes internos, descarregar a eletricidade estática do corpo segurando em um objeto metálico devidamente aterrado por um tempo.
>   - Evitar movimentos desnecessários, atrito com roupas e deslocamentos durante o procedimento.
>   - Desconectar a bateria interna da placa-mãe antes de iniciar sua remoção.
>   - Manusear baterias e componentes eletrônicos pelas bordas, evitando tocar nos contatos elétricos.
>   - Não apoiar componentes eletrônicos diretamente sobre plástico comum, tecidos ou superfícies que acumulem estática.
>   - Evitar ferramentas metálicas soltas sobre a placa-mãe, prevenindo curtos-circuitos.
>
>- **🪛 Ferramentas:** 
>   - jogo de chaves de precisão;
>   - espátulas plásticas (ou cartão plástico);
>   - pinças (opcional).
>
>- **🚧 Organização da bancada:**
>   - Limpar a bancada antes de iniciar o reparo.
>   - Manter líquidos, alimentos e objetos desnecessários afastados.
>   - Utilizar iluminação adequada para facilitar a visualização.
>   - Separar ferramentas por categoria e frequência de uso.
>   - Fotografar cada etapa da desmontagem para facilitar a remontagem.
>   - Utilizar manta de reparos para organizar objetos e não riscar o notebook, (ou o melhor espaço e compartimentos disponíveis).
>   - Separar componentes por tamanho, tipo e etapa de desmontagem.
>   - Separar peças removidas das peças novas ou de reposição.
>   - Recolocar ferramentas e componentes nos locais definidos após o uso.
>   - Organizar os parafusos na ordem de desmontagem e separar parafusos por:
>       - tamanho (comprimento e diâmetro);
>       - tipo de cabeça (Phillips, Torx, Allen etc.);
>       - tipo de rosca.
>   - Agrupar parafusos semelhantes, mas de posições diferentes, em compartimentos distintos.

#### 4.1 Desmontagem

Realizado o procedimento de ficar descalço e segurar em um objeto metálico aterrado, como não havia nenhum equipamento ESD até então, realizou-se o início da abertura do aparelho adotando juntamente todas as outras medidas essenciais. O notebook foi colocado em cima da manta para não riscar então foram sendo retirados os parafusos (mais de 10) e colocados no compartimento próprio da manta para que não fossem perdidos.

<div align="center">
  <br />
  <img
    src="images/15-organizacao-parafusos.png"
    alt="Notebook sobre a manta de reparo sendo realizada a retirada de um parafuso com os parafusos sendo guardaddos no compartimento da manta."
    width="500"
  />
  <br />
  <sub><i>Imagem 15  — Organização dos parafusos durante desmontagem.</i></sub>
  <p>&nbsp;</p>
</div>

Após retirar os parafusos visíveis deu-se o início do processo de alavancagem para desprender as travas plásticas da carcaça. No entanto, havia certa dificuldade. Até que se notou que neste modelo que tem um leitor de DVD, depois de retirar o parafuso que o prende, ele deve ser retirado puxando-o como uma gaveta para retirar os **3 parafusos debaixo dele** que prendem a carcaça. Isso foi simples de se descobrir e não causou nenhum dano por conta do olhar atento com a tensão das peças. Ou seja, houve cuidado e atenção para que não fosse forçada a carcaça. Caso contrário, poderia quebrar.

> [!IMPORTANT]
> O processo de alavancagem com as espátulas plásticas deve ser feito com cuidado e sem forte tensão. Além disso, as espátulas não suportam tanta pressão. 

<div align="center">
  <br />
  <img
    src="images/16-espatulas-abertura.png"
    alt="Espátulas em mãos sendo demostrada a sua propriedade de se quebrarem para não danificar o aparelho."
    width="500"
  />
  <br />
  <sub><i>Imagem 16  — Espátulas utilizadas. Elas se quebram, mas não danificam a carcaça durante abertura, se utilizadas corretamente.</i></sub>
  <p>&nbsp;</p>
</div>

Ainda com todos os parafusos retirados, a tampa inferior esbarrava nas portas USB e demais conectores ao tentar removê-la uniformemente. A solução foi encaixar/apoiar o lado oposto, passar pelas portas da lateral correspondente, que tem menos entradas, e soltar os encaixes com calma. Ou seja, levantar apenas o lado com menos portas de entrada. Ao levantar a carcaça, é fundamental desconectar com **cuidado o conector dos alto-falantes**, que ficam fixados na tampa inferior e ligados à placa por fios finos, evitando rompimento.

#### 4.2 Troca da bateria principal

Uma vez tendo acesso à placa, depois de desconectar o fio dos alto-falantes, o primeiro passo deve ser desconectar a bateria. Com ela em mãos foi verificado:
- **tamanho, formato e conexão com a placa;**
- **modelo (AL15A32);**
- **tensão (14,8 V);**
- capacidade de carga elétrica (2500 mAh);
- capacidade energética (37 Wh);

Os em destaque acima são os que tem maior importância na escolha da nova ou que devem ser iguais ou mais próximos possíveis da original. Uma diferente fisicamente pode impedir o fechamento da tampa traseira ou nem conectar. A tensão diferente pode comprometer o circuito ou não funcionar corretamente, ou nem ligar, se abaixo da tensão original. O fabricante também pode fornecer uma tolerância do quanto acima ou abaixo de um valor é compatível.

> [!NOTE]
> Depois de retirada a bateria antiga, foi feita a tentativa de medição nos terminais externos, mas não apresentou leitura. Como o procedimento não foi realizado com documentação técnica específica da pinagem e do circuito de proteção, o resultado foi considerado inconclusivo e não utilizado como evidência principal do diagnóstico. **Há um processo correto**, ela pode estar bloqueada e então não indicar nada. O site https://www.batteryuniversity.com/article/bu-911-how-to-repair-a-laptop-battery fornece um detalhamento melhor sobre o assunto. Mas as melhores comprovações de problema na bateria foram as registradas nesse processo.

> [!NOTE]
> A regra mais segura é adquirir uma bateria o mais próxima possível da original, o que não exige que todos os valores numéricos sejam idênticos. A tabela abaixo resume as principais especificações:
>
> | Característica | Recomendação |
> | :--- | :--- |
> | Modelo / part number |	Igual ou explicitamente compatível |
> | Química |	Preferencialmente igual |
> | Tensão nominal (V) |	Igual |
> | Tensão máxima de carga |	Compatível |
> | Conector e pinagem |	Iguais e compatíveis |
> | Dimensões físicas |	Iguais ou compatíveis com o compartimento |
> | Capacidade (mAh)	| Igual ou diferente, desde que homologada/compatível |
> | Energia (Wh)	| Igual ou diferente, desde que compatível |
> | Circuito de gerenciamento (BMS)	| Compatível |

> [!TIP]
>
> É preferível comparar baterias pela energia em Wh, pois essa unidade já considera a tensão (V) e a capacidade de carga (Ah), permitindo comparar diretamente a quantidade de energia armazenada sem precisar analisar essas duas grandezas separadamente.
>
> * **Wh = A * h * V**

> [!CAUTION]
> Wh facilita comparar a energia, mas não substitui a verificação de compatibilidade de tensão, química, formato e especificações elétricas. Duas baterias com os mesmos Wh não são necessariamente intercambiáveis.

A melhor encontrada na cotação, em relação a preço e a confiabilidade da marca, foi uma da bringIT de 500 mAh a menos. Esse _tradeoff_ em relação à comodidade e autonomia foi irrelevante, pois antes o usuário não tinha nenhum dos dois, ou seja, mesmo com a capacidade um pouco menor (20%) será vantajoso não precisar estar todo momento na tomada e ainda com o risco de perder algum trabalho caso acabasse a energia da casa.

<div align="center">
  <br />
  <img
    src="images/17-baterias.png"
    alt="Bateria antiga e nova bateria com suas especificações em destaque, mostrando que a única diferença é no mAh e consequentemente no Wh."
    width="500"
  />
  <br />
  <sub><i>Imagem 17 — Comparativo das especificações da antiga bateria e da sua substituta.</i></sub>
  <p>&nbsp;</p>
</div>

Dias depois, com a chegada da encomenda, foi averiguado primeiramente o estado físico do componente. Por inspeção visual, verificou-se a integridade da carcaça, ausência de sinais de curto, firmeza dos fios e do conector, conformidade das especificações da etiqueta com o anúncio e encaixe mecânico. A única diferença visual em relação à original era a cor dos fios centrais (linhas de comunicação/termistor) e o isolamento ligeiramente mais espesso, o que reflete apenas a padronização construtiva do fabricante e não implica incompatibilidade elétrica.

Posicionada a nova bateria seguindo como a original estava, com uma leve torcida na fiação, seguiu-se para os testes e a calibragem dela (recomendado pelo fabricante). 

> [!TIP]
> Filmar a abertura da encomenda pode agilizar a comprovação de problema com o produto no processo de devolução, caso precise.

#### 4.3 Teste com nova bateria

Fechada a tampa traseira, conectando os alto-falantes e voltando encaixando primeiramente um lado, que nem na abertura, deixou-se carregando por menos de uma hora e logo a luz indicadora de carga passou de laranja a azul, indicando carregado. Ligando o notebook, fora configurada a BIOS e então ele encontrou o SO. A porcentagem indicava mais de 90% e ele funcionava desconectado — bons indícios de não rejeição do novo componente. Mas nas próximas inicializações, uma vez já configurado, se estiver funcionando corretamente, não será necessário intervir mais.

Nesse momento se confirmou que o led estar piscando a cada 20 segundo durante a carga indica erro. Pois com a nova bateria, a luz permanece estável, sem nenhuma varição até o momento em que fica azul, que indica carregado.

> [!TIP]
> Economiza-se tempo reposicionando apenas os parafusos essenciais (geralmente os das extremidades da carcaça) durante os testes iniciais; se for necessário reabrir, o acesso será mais rápido.

Seguindo a recomendação do fabricante (acompanhada na embalagem do produto) se realizou o processo de calibragem da bateria. Isso é um procedimento destinado a corrigir possíveis imprecisões na estimativa do nível de carga apresentada pelo sistema. O processo consiste em realizar uma carga completa, seguida de uma descarga controlada até o limite crítico de operação do notebook e, posteriormente, uma nova carga completa. Esse procedimento permite que o sistema de gerenciamento da bateria ajuste suas referências de carga e descarga, melhorando potencialmente a precisão da indicação de carga restante.

> [!NOTE]
> Recomenda-se considerar a calibragem quando:
>
> | Situação	| Recomendação |
> | :--- | :--- |
> | Percentual de carga inconsistente	| Calibragem pode ajudar |
> | Notebook desliga antes de chegar ao percentual crítico esperado	| Calibragem pode ajudar |
> | Bateria permaneceu muito tempo sem ser utilizada	| Pode ser recomendável |
> | Notebook passou longos períodos conectado à tomada	| Pode ser recomendável, se houver imprecisão |
> | Bateria recém-substituída	| Não é necessariamente exigida; verificar recomendação do fabricante | 
> | Bateria apresenta desgaste elevado |	Calibragem pode corrigir estimativa, mas não o desgaste |
> | Bateria estufada, superaquecendo ou danificada | Não calibrar; interromper o uso e providenciar avaliação/substituição |
>
> Neste caso, o procedimento seguiu a orientação do fabricante, possivelmente devido ao tempo de armazenamento em estoque.
> * A calibração não recupera a capacidade química perdida pelo envelhecimento da bateria; seu objetivo é melhorar a precisão da estimativa de carga.
> * Não deve ser executada como rotina frequente, nem em baterias com sinais de falha física ou quando o fabricante não recomenda.

> [!WARNING]
> Cada tipo de química de bateria tem suas especificidades, podendo este procedimento ser até dispensável ou perigoso. Logo, tem de ser verificada a química e o que o fabricante recomenda fazer.
> Neste caso é da bringIT e de química íons de lítio recarregável.
> **Cuidados durante o procedimento:**
> - Priorizar indicações do fabricante.
> - Os arquivos e trabalhos em andamento devem ser salvos antes de iniciar a descarga.
> - A bateria deve ser previamente inspecionada quanto a danos físicos, deformações ou aquecimento anormal.
> - Deve-se evitar a descarga profunda forçada e tentativas repetidas de ligar o notebook após o desligamento por bateria baixa.
> - O procedimento deve ser realizado em ambiente ventilado, evitando temperaturas elevadas.
> - A descarga não deve ser forçada com atividades pesadas.
> - A descarga, de preferência, deve ser realizada com o uso normal do equipamento ou com ele ocioso.

> [!WARNING] 
> Além disso, é preferível descargas e carregamentos contínuos. Logo, tem de estar configurado para nunca desligar a tela, nunca suspender e nunca hibernar se ficar ocioso e não interromper o carregamento.

**Procedimento realizado:**
1. Configurado para não desligar a tela, suspender ou hibernar se ocioso.
2. A bateria foi carregada até 100%.
3. O notebook foi utilizado com alimentação pela bateria, sem nenhuma atividade pesada e sem obstruir as saídas de ventilação, permitindo sua descarga até o nível crítico, quando ocorreu a hibernação automática.
4. O carregador foi reconectado, e a bateria foi recarregada até 100%.
5. Após a conclusão do carregamento, o comportamento e a indicação de carga da bateria foram verificados.

Após o procedimento, o notebook ligou e retomou a sessão hibernada (a ação configurada quando atinge o nível crítico de carga). Como a hibernação salva o estado da memória em disco, o teste decisivo foi desligar completamente o sistema (sem hibernar) e ligar novamente. **As configurações foram mantidas**, sem necessidade de reajustá-las, o notebook inicializou o Windows 10 sem nenhuma intervenção necessária.

#### 4.4 Troca da bateria CMOS

> [!NOTE]
> **Desvio controlado na ordem de execução:** Embora o plano previsse a validação conjunta após a chegada da bateria principal, a pilha CMOS (CR2032) foi medida e substituída antecipadamente durante o período de espera pela entrega da bateria principal, aproveitando que o notebook já estava desmontado.

Feita a aferição da tensão da pilha CR2032 original fora do soquete (com o multímetro na escala de tensão contínua), constatou-se 0 V. Ela foi substituída por uma célula nova (~3 V) e realizou-se um teste parcial de salvamento da BIOS apenas com a nova pilha CMOS instalada (**sem a bateria principal conectada**). O resultado foi que, mesmo com uma célula nova instalada no soquete, o horário e as configurações da BIOS não eram mantidos após remover a fonte.

Uma pesquisa foi feita para se ter uma resposta acerca disso, entender o porquê e se possível solucionar. Dois vídeos do canal "Disk Rekuperar - Rodrigo Lacerda" (https://www.youtube.com/watch?v=WaeN5INrzFE e https://www.youtube.com/watch?v=xP1v34YLTew) abordaram algumas possibilidades, dentre elas: um diodo, um cristal de 32 kHz. 

<div align="center">
  <br />
  <img
    src="images/18-circuito-cmos-rtc.jpg"
    alt="Região da placa do notebook onde fica alojada a pilha CR2032"
    width="500"
  />
  <br />
  <sub><i>Imagem 18 — Circuito RTC (Real-Time Clock) / Circuito CMOS.</i></sub>
  <p>&nbsp;</p>
</div>

Como uma segundo opinião, consultou-se duas IAs, Gemini (do Google) e ChatGPT (da OpenAI). Passando a informação que se tinha do problema e que apenas com uma bateria CMOS nova, sem bateria principal, não realizava salvamento. As respostas foram as seguintes:

<div align="center">
  <br />
  <img
    src="images/19-3result-gemini.png"
    alt="Retorno da IA Gemini explicando que a bateria CMOS depende da bateria principal para seu funcionamento."
    width="500"
  />
  <br />
  <sub><i>Imagem 19 — (Gemini) Possibilidade de ser o comportamento normal, o circuito dependendo da bateria principal para estabilidade.</i></sub>
  <br /><br /><br />
  <img
    src="images/20-4result-gemini.png"
    alt="Retorno da IA Gemini explicando que pode ser por problema em um componente chamada 'diodo duplo'"
    width="500"
  />
  <br />
  <sub><i>Imagem 20 — (Gemini) Possibilidade de ser o diodo duplo com defeito.</i></sub>
  <br /><br /><br />
  <img
    src="images/21-1result-chatgpt.png"
    alt="Retorno da IA ChatGPT explicando que a bateria CMOS depende da bateria principal para seu funcionamento."
    width="500"
  />
  <br />
  <sub><i>Imagem 21 — (ChatGPT) Possibilidade de ser o comportamento normal, o circuito dependendo da bateria principal para estabilidade.</i></sub>
  <br /><br /><br />
  <img
    src="images/22-2result-chatgpt.png"
    alt="Retorno da IA ChatGPT ressaltando que a bateria principal está encvolvida no circuito que preserva as configurações."
    width="500"
  />
  <br />
  <sub><i>Imagem 22 — (ChatGPT) Ressalva de que a bateria principal está envolvida no circuito de retenção de configurações.</i></sub>
  <p>&nbsp;</p>
</div>

Ambas as IAs apontaram que a bateria principal pode influenciar o comportamento do circuito mesmo com uma pilha CMOS nova, dependendo do projeto da placa. Portanto, o resultado observado pode refletir o funcionamento esperado naquela condição específica, e não necessariamente um defeito.

Ainda assim, há uma ressalva importante: o teste ocorreu apenas sem a bateria principal conectada, sem comparar com a bateria antiga conectada. Assim, não é possível afirmar se a presença de uma bateria degradada alteraria o comportamento da retenção com uma pilha CR2032 nova.

Ao final dessa etapa, optou-se por não aprofundar essa investigação secundária neste reparo, embora a pilha CR2032 tenha sido substituída. Avançar nesse ponto exigiria diagnóstico avançado **fora do escopo atual** e possível intervenção na placa-mãe (como **soldagem**). Como o equipamento voltou a operar normalmente sapós a troca da bateria principal, o sintoma residual não comprometia o uso principal e a possibilidade de ser o esperado no projeto do circuito, a **decisão por análise de risco-benefício (triage / contenção segura) foi não intervir nesse ponto secundário**.

> [!IMPORTANT]
> **Decisão Técnica — Não intervenção em comportamento secundário:**  
> O que foi observado não afeta a estabilidade, a segurança nem o uso principal do dispositivo. Portanto, testes e possível intervenção não compensam devido à **irrelevância** do caso observado frente a solução já encontrada.

Importante destacar que enquanto a bateria principal não chegou e não se tinha a confirmação da solução por meio dela, ainda assim, não foi tomado esse problema secundário como causa raiz principal. Isso porque fora constatado o fim da vida útil da bateria em paralelo com o surgimento do problema, ou seja, a forte relação da bateria nele.

<a id="observar-resultados-verificar"></a>

## 6. Observar resultados & verificar

Passada toda a aplicação das alterações planejadas, é o momento de conferir a **estabilidade** da resolução. Deve ser garantido, por meio de teste minucioso, se o problema foi solucionado e também se outro problema não foi introduzido.

Após o reparo, foram realizadas verificações para validar a solução do problema original, o funcionamento do notebook em condições normais de uso e a integridade dos demais componentes após a desmontagem.

O dispositivo foi desligado e inicializado pelo menos duas vezes, com simulação de uso normal e atenção especial ao sistema de áudio, cuja desconexão foi necessária durante o procedimento. Embora a preservação das configurações já tivesse sido verificada na etapa anterior, o teste foi repetido para garantir sua integridade. Em todas as inicializações, o sistema operacional foi carregado normalmente.

Também foi verificado o funcionamento da bateria, sem evidências de desligamentos inesperados, superaquecimento ou comportamentos anormais. Por fim, não foram identificadas falhas no sistema de áudio nem anomalias nos demais componentes avaliados.

<div align="center">
  <br />
  <img
    src="images/23-porcentagem-normal.png"
    alt="Tela do notebook com a porcentagem da bateria indicando 95%."
    width="500"
  />
  <br />
  <sub><i>Imagem 23 — Notebook depois de confirmada a estabilidade da solução.</i></sub>
  <p>&nbsp;</p>
</div>

> [!NOTE]
> Constatado que o problema foi resolvido e não havendo mais necessidade de abrir o equipamento, todos os parafusos restantes podem ser recolocados. Manter a organização durante a desmontagem evita perdas e trocas.

### Resultado pós-mudanças:

**Notebook inicializando normalmente, sem necessidade de intervenção, e operando normalmente por meio da bateria principal, sem depender de conexão à rede elétrica.**

<a id="problema-resolvido"></a>

## 7. O problema foi resolvido?

Esta é a parte onde se decide iterar ou não no processo. Como o notebook estava estável e sem apresentar nenhuma anomalia, não se iterou. Caso ainda persistisse o problema, teria de voltar ao passo 1, onde se define o problema. Porque poderia não ter percebido algo ou então alguma causa menos provável descartada que era a causa verdadeira.

### O problema persiste?

Problema não persistiu, podendo ser documentado.

<a id="documentar"></a>

## 8. Documentar os resultados

O passo 8 é a documentação do problema, das informações importantes dele e o desfecho.

Essencialmente, uma documentação deve conter:
* O **problema** original.
* Os **passos** realizados para a resolução.
* O **resultado**.

> [!NOTE]
> A documentação em formato de base de conhecimento técnica neste repositório está em:
> <a href="knowledge-base.md"><strong>➡️ Base de Conhecimento Técnica</strong></a>

> [!NOTE]
> **Importância da documentação de troubleshooting em suporte de TI**
>
> - **Rastreabilidade:** Mantém o histórico dos problemas, procedimentos e soluções aplicadas.
> - **Reutilização do conhecimento:** Facilita a resolução de problemas semelhantes no futuro.
> - **Eficiência:** Reduz retrabalho, testes desnecessários e tempo de diagnóstico.
> - **Padronização:** Promove consistência nos procedimentos técnicos.
> - **Continuidade do suporte:** Facilita a transferência de informações entre profissionais.
> - **Validação:** Registra evidências de que a solução foi eficaz e o equipamento está funcionando adequadamente.
> - **Desenvolvimento profissional:** Demonstra capacidade de investigação, raciocínio lógico, organização e comunicação técnica.

<a id="conclusao"></a>

## Conclusão

O efeito, advindo com o tempo, de aparecer a mensagem de `No Bootable Device` foi decorrente do fim da vida útil da bateria principal do notebook. Por isso que ele se apresentou mais intensivamente nos últimos tempos em que a bateria já não estava com suas células retendo energia e predominou quando ela já nem tinha uma resposta ao carregamento (porcentagem sem mudança de 0% e desligamento do notebook se desconectado da alimentação). 

Porém, a bateria principal pode não ser o componente-chave no circuito que preserva as configurações do BIOS/UEFI, mas **"fornece a condição de alimentação necessária para que o sistema do E5-573G preserve corretamente o estado/configuração durante determinados estados de desligamento"**[^1].

Os testes comprovaram a integridade de outros componentes que poderiam ser possíveis causas e então a substituição foi pautada nesse resultado. Isso foi importante para garantir a validade da troca do componente antes de o realizar. Após a substituição, confirmou todo o diagnóstico pela estabilidade do aparelho.

No entanto, sobre um comportamento secundário foi optado por não seguir em frente com testes/intervenções, por enquanto. As configurações do BIOS/UEFI e relógio (RTC) não foram mantidas somente conectada uma pilha CR2032 saudável, quando a bateria principal desconectada. Mas por se tratar de uma situação irrelevante diante da estabilidade comprovada da nova bateria, foi decidido fazer a contenção segura de não aprofundar nesse ponto, apenas a tomada de nota acerca disto.

### Recomendação preventiva 1: conservação da bateria de íons de lítio

Com a troca da bateria por uma nova é importante seguir as recomendações para que ela dure um tempo considerável e o investimento valha a pena.

> [!WARNING]
> Cada química de bateria tem sua especificidade. Portanto, essas recomendações valem para esta química mencionada, mas pode não valer para outra.

Para prolongar a vida útil da bateria recarregável de **íons de lítio** recomenda-se adotar os seguintes cuidados:

1. **Manter a carga preferencialmente entre 20% e 80%:** conectar o carregador quando a carga estiver próxima de 20%–30% e interromper o carregamento **manualmente** ao atingir aproximadamente 80%.

> [!NOTE]
> Uma vez que este modelo não possui configuração de limite automático de carga, a operação de manter dentro desse limite é feita manualmente. 

2. **Evitar descargas profundas:** não aguardar o esgotamento completo da bateria para iniciar o carregamento. Descargas frequentes até níveis muito baixos aceleram seu desgaste.

3. **Evitar permanência prolongada em 100%:** quando possível, não manter a bateria completamente carregada por períodos prolongados, especialmente em ambientes quentes.

4. **Controlar a temperatura:** utilizar o notebook em superfícies que permitam ventilação adequada, manter as saídas de ar desobstruídas e evitar exposição ao sol ou a fontes de calor.

5. **Evitar ciclos completos desnecessários:** não realizar descargas completas periódicas para prolongar a vida útil. A calibração deve ser considerada somente quando houver problemas de precisão na indicação do nível de carga.

6. **Armazenamento prolongado:** caso o notebook permaneça sem utilização por um período extenso, deixar a bateria com aproximadamente 50% de carga, desligar o equipamento e armazená-lo em local fresco e seco.

> [!NOTE]
> Resumo recomendações de percentual de carga:
>
> **Observação:** as recomendações de percentual de carga são referências para reduzir o desgaste químico, não limites obrigatórios. A bateria possui envelhecimento natural mesmo quando não utilizada, e sua capacidade diminui gradualmente ao longo do tempo.
>
> | Nível de carga	| Orientação |
> | :--- | :--- |
> | 0%–10%	| Evitar. Descargas muito profundas aumentam o desgaste. |
> | 10%–20% |	Procurar conectar o carregador. |
> | 20%–80% |	Faixa recomendada. Boa faixa para uso cotidiano.
> | 80%–90% |	Aceitável quando necessário. |
> | 90%–100% |	Reservar preferencialmente para situações em que seja necessária maior autonomia. |

### Recomendação preventiva 2: padronização para boot UEFI

> [!IMPORTANT]
> **Nota Preventiva (Opcional — Não Aplicado):**  
>
> Embora a substituição da bateria principal resolva o problema de preservação das configurações da BIOS, outra medida preventiva é manter o disco no padrão de particionamento compatível com a inicialização UEFI nativa, mediante conversão de MBR para GPT com o `MBR2GPT` (no caso do Windows), caso o equipamento ofereça suporte. Dessa forma, mesmo que a bateria defeituosa provoque a restauração das configurações do firmware a cada perda de energia, o disco já estará no formato esperado para a inicialização UEFI, evitando a necessidade de reconfigurar o modo de inicialização a cada ocorrência. Antes de realizar a conversão, faça um backup dos dados e valide a compatibilidade do equipamento e da estrutura do disco.
>
>Optou-se por encerrar este ciclo de resolução apenas com a substituição da bateria principal, pois ela já supria a necessidade imediata de hardware e restaurava o funcionamento pleno do equipamento. Como há **planejamento futuro para instalar um SSD e realizar uma instalação limpa do sistema operacional em UEFI (padrão GPT), a conversão do HD atual foi dispensada**, já que a futura migração resolverá de forma definitiva o conflito entre BIOS Legacy e padrão UEFI.
>
> Abaixo estão os requisitos para o uso do MBR2GPT 
>
> | Requisito | Condição |
> |---|---|
> | Sistema operacional | Windows 10 versão 1703 ou posterior, ou Windows 11 |
> | Disco | Básico, não dinâmico |
> | Disco do sistema | Deve conter o sistema operacional a ser convertido |
> | Particionamento | MBR |
> | Partições primárias | No máximo 3 |
> | Partição estendida/lógica | Não pode existir |
> | Partição ativa | Uma partição deve estar marcada como ativa e ser reconhecida como partição do sistema |
> | Espaço para GPT | Espaço não particionado suficiente no início e no final do disco |
> | BCD | Deve conter uma entrada padrão de sistema operacional apontando para uma partição do Windows |
> | Identificação dos volumes | Os identificadores dos volumes com letras de unidade devem ser recuperáveis |
> | Tipos de partição | Devem ser reconhecidos pelo Windows ou possuir mapeamento definido com `/map` |
> | Partição EFI | Deve ser possível reutilizar uma partição existente ou criar uma nova |
> | BitLocker | A proteção deve estar suspensa, caso esteja habilitado |
> | Firmware | Deve oferecer suporte à inicialização UEFI |
> | Inicialização após conversão | O firmware deve ser configurado para inicializar em UEFI |

---

<a id="referencias"></a>

## 📚 Referências & links úteis

### Inicialização

* Erro "No Bootable Device" — Acer: orientação do fabricante sobre a mensagem de erro durante a inicialização. ----> https://community.acer.com/pt/kb/articles/94-mensagem-de-erro-nenhum-dispositivo-de-arranque

* BIOS, UEFI, MBR, GPT e inicialização múltipla — Acer Community: discussão sobre os conceitos e formatos relacionados à inicialização. ----> https://community.acer.com/en/discussion/271870/uefi-bios-mbr-gpt-disks-and-multi-boot

* UEFI ou Legacy — Microsoft Q&A: discussão sobre os modos de inicialização. ----> https://learn.microsoft.com/pt-br/answers/questions/4199903/uefi-ou-legacy-windows-10

* MBR2GPT — Microsoft: documentação oficial da ferramenta de conversão de discos MBR para GPT. ----> https://learn.microsoft.com/pt-br/windows/deployment/mbr-to-gpt

* Conversão de Legacy para UEFI: demonstração em vídeo do procedimento. ----> https://www.youtube.com/watch?v=qagvw8iRPJ4

### BIOS, RTC e CMOS

* Substituição da bateria CMOS — Acer: orientação do fabricante para substituição da bateria. ----> https://community.acer.com/pt/kb/articles/14725-substituicao-da-bateria-cmos

* Estudo do circuito RTC (Real Time Clock): material em vídeo sobre o funcionamento do circuito. ----> https://www.youtube.com/watch?v=WaeN5INrzFE

* Problema de perda das configurações da BIOS: exemplo de ocorrência semelhante. ----> https://www.youtube.com/watch?v=xP1v34YLTew

* Verificação por multímetro do carregador e da bateria CMOS: demonstração de procedimentos de medição. ----> https://www.youtube.com/watch?v=ZKvkLKaF8tk

### Bateria e alimentação

* Reset da bateria interna — Acer: procedimento recomendado pelo fabricante. ---> https://community.acer.com/pt/kb/articles/75-reset-da-bateria-interna

* Powercfg — Microsoft: documentação oficial dos parâmetros e comandos da ferramenta de gerenciamento de energia. ----> https://learn.microsoft.com/pt-br/windows-hardware/design/device-experiences/powercfg-command-line-options

* Relatório de bateria pelo Windows: demonstração de como gerar o relatório utilizando o Prompt de Comando. ----> https://www.youtube.com/watch?v=zY4uOIsIQzw

* Calibragem de bateria de notebook — bringIT: orientações sobre o processo de calibragem. ----> https://suporte.bringit.com.br/hc/pt-br/articles/200970947-Como-calibrar-a-bateria-do-meu-notebook

* Como reparar baterias de notebook — Battery University: artigo técnico sobre baterias de notebooks e seus métodos de avaliação. ----> https://www.batteryuniversity.com/article/bu-911-how-to-repair-a-laptop-battery

* mAh ou Wh na escolha de uma bateria: explicação sobre as unidades de capacidade energética. ----> https://batteryswapstation.com/pt/mah-vs-wh/

* Prolongamento da vida útil de baterias de íons de lítio — Battery University: material sobre conservação e degradação de baterias. ----> https://www.batteryuniversity.com/article/bu-808-how-to-prolong-lithium-based-batteries

* Cuidados com a bateria no Windows — Microsoft: recomendações para prolongar a vida útil da bateria. ----> https://support.microsoft.com/pt-br/windows/experience/power-battery/caring-for-your-battery-in-windows

### Desmontagem e segurança

* Descarga eletrostática (ESD) — ASUS: recomendações de segurança durante a manutenção de dispositivos eletrônicos. ----> https://www.asus.com/br/support/faq/1045590

* Desmontagem do notebook: referência em vídeo para o procedimento de desmontagem do equipamento. ----> https://www.youtube.com/watch?v=iur6mcvka_4

### Pesquisa técnica

* Pesquisa avançada do Google: documentação sobre operadores e recursos de pesquisa para encontrar informações mais específicas. ----> https://support.google.com/websearch/answer/2466433

---

<p align="center">
  <b><big><a href="#topo">⬆️ Voltar ao Topo</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="knowledge-base.md">➡️ Base de Conhecimento Técnica</a></big></b>
</p>


<!-- 
=============================================
============= Notas de rodapé =============== 
=============================================
-->

[^1]: Resposta da IA ChatGPT concluindo sobre a atuação da bateria principal no mantimento das configurações. Ver imagem 21 na seção 5. Implementar o plano > 4. Desmontagem e troca das baterias > 4.4 Troca da bateria CMOS.
