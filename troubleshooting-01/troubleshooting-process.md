<a id="topo"></a>
# 🛠️ Processo de resolução de problema em 8 passos

<p align="center">
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp; <b><big><a href="knowledge-base.md">➡️ Base de Conhecimento Técnica</a></big></b>
</p>
 
> [!IMPORTANT]
>🚧  Escrita em andamento! Podem estar faltando partes ou a estrutura não estar adequada. 🚧 

> [!NOTE]
> **Vídeo do procedimento**
>
> [![YouTube](https://img.shields.io/badge/Assistir%20ao%20reparo-red?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=jOHRt1e4rxw) 
> * Procedimento resumido + dicas de uso/manutenção.

---

> [!IMPORTANT]
> Essa documentação, foi incluída a este incidente, **em específico**, para mostrar o processo de resolução recomendado no curso da Cisco Networking Academy: "IT Costumer Support Basics", que foi aplicado neste incidente e está resumido no vídeo.

Visualmente, o processo de resolução pode ser compreendido por meio do diagrama abaixo. O conceito mais importante do processo que fica visível com essa visualização é o passo 7, onde ocorre a **iteração** do processo enquanto este não é resolvido. Assim, justamente por isso, o processo de resolução é compreendido como um **ciclo**. 

```mermaid
flowchart TD
    P1["1. Definição do problema<br><i>(Identificar sintomas)</i>"] --> P2["2. Informações detalhadas<br><i>(Logs, testes, histórico)</i>"]
    P2 --> P3["3. Identificação da provável causa<br><i>(Formular hipóteses)</i>"]
    P3 --> P4["4. Plano para a resolução<br><i>(Como executar)<i>"]
    P4 --> P5["5. Implementar o plano<br><i>(Executar testes/trocas)</i>"]
    P5 --> P6["6. Observar Resultados & Verificar<br><i>(Testar funcionamento)</i>"]
    
    P7{"7. O problema foi resolvido?"}
    
    P6 --> P7@{:top}
    P7@{:right} -- "Não (Iterar)" --> P1@{:left}
    P7 -- "Sim" --> P8["8. Documentar os Resultados<br><i>(Base de Conhecimento / Ticket)</i>"]
```

> 📌 **Nota de Metodologia:** O diagrama acima é uma representação autoral baseada na metodologia apresentada no curso da Cisco Networking Academy.

---

## 📍 Sumário

* **[Passos da resolução](#passos)**
  * **[1. Definição do problema](#1-definicao-problema)**
  * **[2. Informações detalhadas](#2-informacoes-detalhadas)**
  * **[3. Identificação da provável causa](#identificacao-da-provavel-causa)**
  * **[4. Plano para a resolução](#plano-para-a-solucao)**
  * **[5. Implementar o plano](#implementar-plano)**
  * **[6. Observar Resultados & Verificar](#observar-resultados-verificar)**
  * **[7. O problema foi resolvido?](#problema-resolvido)**
* **[Referências](#referencias)**

---

<a id="1-definicao-problema"></a>

## 1. Definição do problema 

Na etapa inicial o problema deve ser definido claramente por seus sintomas e onde de fato ocorre. Isso a fim de definir o **escopo** e se concentrar em onde realmente uma alteração fará efeito, para uma resolução rápida.

O problema principal que incomodava o usuário é a inicialização, que ele tinha que intervir na maioria das vezes para iniciar. Ele ligava o notebook, a tela ligava junto com o cooler e a luz de energia, e então desligava tudo; isso duas ou três vezes. Então, na próxima vez que isso ocorria aparece o logo da Acer (Post) e logo após o aviso `NO BOOTABLE DEVICE`. O que o usuário fazia para contornar isso é alterar o modo de inicialização de UEFI (padrão do firmware) para Legacy, na BIOS, na maior parte das inicializações. 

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

Mas ocorria também a questão da bateria não reter carga, que já vinha um tempo assim; a bateria era original e de 2015, então o usuário já sabia que precisaria trocar, no entanto, como o notebook ainda estava funcionando mesmo com a bateria ruim (como um desktop) ele a deixou assim, mas o que realmente incomodava era a questão de ter que intervir a cada inicialização.

<div align="center">
  <br />
  <img
    src="images/03-porcentagem-bat.png"
    alt="Porcentagem em 0% informada pelo sistema operacional"
    width="500"
  />
  <br />
  <sub><i>Imagem 3 — A porcentagem informada pelo sistema operacional permanece em 0%.</i></sub>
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
> Cada modo utiliza um mecanismo diferente para localizar e executar os arquivos de inicialização nos dispositivos conectados, como HDDs, SSDs e pendrives. No caso, o sistema operacional havia sido instalado em um disco com particionamento MBR, utilizando o modo Legacy. Nesse modo, a inicialização ocorre por meio do código de boot localizado no MBR do disco.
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

Nesta etapa, mais informações são buscadas com base no problema definido. Ou seja, enquanto na etapa anterior era buscado O QUE ERA, agora se busca: "Desde quando isso ocorre", "algo que foi alterado antes do funcionamento normal", etc. Com estas informações o que se tinha do problema deixa apenas de ser uma definição dele para uma descrição mais completa dele, de seu "entorno" e de seu histórico. Essas informações a mais, unidas, ajudam a obter **pistas** sobre a provável causa.

Foi apurado se algo foi feito no dispositivo antes de começarem esses erros na inicialização, porque isso pode ser decorrente de alguma má configuração que o usuário fez ou por outros erros. E descobriu-se que começou a aproximadamente três anos em paralelo com desligamentos inesperados, pela porcentagem mostrada da bateria estar errada. Ademais, nos últimos tempos apareceram mais vezes o erro e, posteriormente a uma calibragem da bateria para correção da porcentagem, ela já não carregava mais e o dispositivo não ligava sem estar na tomada.

Um teste rápido realizado para coletar mais informações desse problema, pela informação anterior indicar que apareceu junto com a degradação da bateria, foi o de realizar a configuração da BIOS e então verificar se eram mantidas deixando conectado na tomado depois de desligar. O resultado foi que de fato as configurações foram preservadas, mas deixando desconectado, por um tempo, já são perdidas. Isso garantiu duas coisas: a energia flui do plugue que vem da fonte até o circuito responsável por manter as alterações na BIOS, assim como até o componente que preserva elas, e que a bateria desempenhava antes um papel no salvamento das alterações.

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

- Porcentagem da bateria estava indicando errada.
- Após calibração da bateria e ela não reteve mais carga, notebook ficou dependente de estar na tomada.
- Problema da inicialização predominou depois da calibragem da bateria.
- Se conectado à energia, despois de desligado, permanecem as configurações na próxima inicialização.

<a id="identificacao-da-provavel-causa"></a>

## 3. Identificação da provável causa 

Aqui é feita uma lista das causas possíveis, da mais simples e fácil a mais complexa e difícil de lidar. E uma delas é selecionada para seguir com o próximo passo, começando pelo início da lista. As causas menos prováveis devem ser descartadas justamente pelo que é apurado das informações se obteve até agora, isso já é o filtro do **isolamento de causas**.

Há a opção, para se ter mais certeza ou facilidade na resolução, de fazer pesquisa sobre o problema com as informações que se tem. Várias formas podem ser utilizadas como fonte, entre elas: IA (consciente de que ela pode errar), fóruns online, base de conhecimento, artigos de sites.

Neste problema, foi tentado obter ajuda dos artigos do suporte oficial da Acer, porque pode ter algo em específico que a empresa que produz o notebook pode trazer de informação, como ela é a detentora de todas as informações sobre ele. No entanto, consultando pelo SN (Serial Number), foi descoberto que já não constam informações sobre, porque é um dispositivo antigo e é comum das empresas descontinuarem a disposição das informações. Mas pela palavra-chave "No Bootable Device" na pesquisa geral pelos artigos foi encontrado um conteúdo, dentre muitos, relacionado com o problema que apenas falava sobre a alteração na BIOS do modo de inicialização. 

<div align="center">
  <br />
  <img
    src="images/05-suporte-acer.png"
    alt="Site de suporte da aacer aplicada a pesquisa com a palavra-chave 'nenhum dispositivo inicializáel'"
    width="500"
  />
  <br />
  <sub><i>Imagem 5 — Suporte da acer (https://www.acer.com/br-pt/search/search-support?search=nenhum%20dispositivo%20inicializ%C3%A1vel) após aplicar a pesquisa por palavra-chave.</i></sub>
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
  <sub><i>Imagem 6 — Intruções para pesquisa avançada com operadores fornecida do mecanismo de pesquisa Google (https://support.google.com/websearch/answer/2466433).</i></sub>
  <p>&nbsp;</p>
</div>

Por fim, para confirmar de forma mais rápida se de fato a bateria poderia estar relacionada e seguir em frente com o processo, como última alternativa às pesquisas malsucedidas, foi feito um prompt simples para a inteligência artificial Gemini, do Google, com a visão geral do problema. Porque com os dados que se tinha até então e por ter maior certeza de serem as baterias, a resposta da IA poderia ser mais um indicativo, caso confirmasse, ou traria outra observação que não foi percebida até então. isso considerando um retorno com menos erro possível, mas caso fosse algo muito discrepante seria rapidamente percebido pelo que foi estudado do problema. Em outras palavras, independente do retorno que o modelo fornecesse, seria uma tentativa a mais de pesquisa. O prompt utilizado e as partes principais de seu retorno estão apresentados nas imagens abaixo.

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

Diante do que foi obtido e o fato de a bateria ter relação no problema, ela aparece em todas as hipóteses. Além disso, visto que é necessária intervenção do usuário na BIOS muitas vezes, a bateria CMOS que desempenha um papel de garantir que tais configurações não sejam perdidas pode também ter sido desgastada junto, como apontado pela IA. Já que possivelmente o circuito ficou só dependente dela com a falta da contribuição da principal. Ou seja, ela acabou forçando com o tempo e degradou.

Contudo, pode ser outra a causa, por isso o caminho até a energia chegar e carregar a bateria pode ser uma causa, porque se ele estiver com falha, logicamente a bateria não irá ser carregada. Apesar da bateria ser antiga e provavelmente estar no fim da vida útil. No entanto, em ambas as hipóteses a CMOS entra na lista por ser algo comum de perder a capacidade com o tempo.

A hipótese da lista abaixo que foi selecionada para andamento do processo foi a que está em destaque.

> [!TIP]
> Problemas no circuito que preserva as configurações não foram listados por conta de na etapa 2 ser considerado que ele está passando energia. Isso foi importante para eliminar uma possibilidade.

### Lista de prováveis causas:

1. **Bateria principal e bateria CMOS do notebook no fim da vida útil**
2. Carregador do notebook não carregando a bateria principal e bateria CMOS no fim da vida útil.

<a id="plano-para-a-solucao"></a>

## 4. Plano para a resolução 

Agora, com o escopo do que tem que ser resolvido, com as pistas do que pode ser, é o momento de ter um roteiro de como trabalhar na resolução para que esta tenha êxito. Logo, um plano para como resolver é traçado a partir de uma hipótese do passo 3. Observe abaixo que ele pode ter alternativas dentro dele mesmo caso algo dê errado na própria hipótese selecionada, de acordo com o que for sendo obtido na resolução.

Para este problema e para muitos, é bom começar com o menos invasivo, para não correr o risco com alternativas que exigem desmontagem do equipamento. Isso é notado no plano quando se vem realizando testes e diagnósticos antes de realizar qualquer abertura do equipamento.

Do 1 ao 3 são feitas ações para garantir que é a bateria. Ao completar o passo 3 haverá informações suficientes para poder continuar com o descrito no passo 5 ou para desviar para outra causa, conforme o passo 6. Portanto, esse plano considera que ainda podem surgir informações no processo que influenciarão na decisão de qual é a causa raiz.

### Plano caso seja a bateria principal e a bateria CMOS

1. Realizar reset da bateria e testar se carrega.
2. Checar saúde da bateria pelo diagnóstico de gerenciamento de energia do Windows, estando atento a capacidade informada e aos avisos. 
3. Checar carregador:
    - 3.1. Inspecionar visualmente.
    - 3.2. Aferir tensão.
4. Se o carregador estiver ruim:
    - 4.1. Tentar carregar com outro.
5. Caso tudo continue indicando as baterias:
    - 5.1. Retirar a bateria principal.
    - 5.2. Verificar suas especificações.
    - 5.3. Substituir por uma nova e compatível e realizar teste de operação e salvamento de configurações da BIOS.
    - 5.4. Checar voltagem da bateria CMOS
    - 5.5. Se tensão abaixo do nominal: 
        - 5.5.1. Substituir a célula CMOS e verificar o salvamento de configurações.
    - 5.6. Se a bateria CMOS apresentar voltagem normal:
        - 5.6.1. Testar se configurações são preservadas com outra nova.
6. Caso não esteja indicando as baterias, mas o carregador ou outro componente:
    - 6.1. Voltar para o processo de identificação de causa provável.
    - 6.2. Caso não tenha uma causa listada que esteja próxima dos indicativos:
        - 6.2.1. Registrar novos sintomas/medições, pesquisar códigos ou comportamentos observados e abrir uma nova hipótese de falha.
    - 6.3. Seguir com outro plano a partir de uma causa provável listada.

<a id="implementar-plano"></a>

## 5. Implementar o plano 

Este é o passo onde ocorrem as intervenções apresentados no plano. Cada etapa é realizada por vez para garantir que de fato um passo resolve ou a sequência de passos está apresentando resultados.

### **🔍 Matriz de Testes**

Uma matriz de testes fornece de forma mais rápida e resumida os resultados dos testes. Isso é importante para saber se segue ou não com passos do plano que dependem dos resultados, como no 5, do plano. Ou seja, ela ajuda a tomar uma decisão racional conforme a especificidade de cada resultado possível. A cada resultado que for tendo, ela vai sendo construída e preenchida concomitantemente conforme os testes. Abaixo se tem a matriz utilizada neste incidente, com os resultados já previamente contidos nela, mais abaixo os testes que ela guarda as informações.

| Componente Analisado | Hipótese do Problema | Teste/Procedimento Executado | Resultado do Teste | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Bateria Principal** | Travamento ou falha temporária no controle de carga. | Reset de energia da bateria via reset hole. | Não carrega. | ❌ Falha |
| **Bateria Principal (via SO)** | Degradação química, perda de capacidade ou falha reportada. | Consultar diagnóstico/relatório de energia do Windows observando capacidade informada e avisos. |  Capacidade energética em 35%. | ❌ Falha |
| **Carregador** | Mau contato, avaria no isolamento ou rompimento dos fios, tensão fora do normal. | Inspeção visual, aferição da tensão com multímetro. | Visualmente íntegro e tensão normal. | ✅ OK |
| **Nova Bateria Principal** | Bateria antiga no fim da vida útil. | Retirar bateria principal, conferir especificações e substituir por unidade compatível. Verificar se operação com o notebook e salvamento de configurações da BIOS está normal. | Operação normal e salva configurações da BIOS. | ✅ OK |
| **Bateria CMOS** | Tensão baixa comprometendo o relógio/BIOS. | Medir tensão da bateria CMOS e substituir por célula nova se abaixo do valor nominal. | Tensão em 0 V. | ❌ Falha |
| **Nova Bateria CMOS** | Perda de retenção com tensão baixa. | Testar com outra célula CMOS nova. | Configurações da BIOS não preservadas. | ❌ Falha |

> [!IMPORTANT]
> Uma rápida análise na matriz já confirma que era a bateria principal mesmo e destaca para averiguar o porquê de a CMOS, mesmo nova, não manter as configurações. 

### 1. Reset da Bateria

Seguindo o plano, realizou-se o reset da bateria. Para tal procedimento, um objeto recomendado a ser introduzido é um clipe de papel (de preferência com o arame com uma ponta reta). O equipamento deve estar desconectado do adaptador de energia e totalmente desligado. O clipe deve ser inserido até alcançar o componente (que nesse caso não é um botão que dá para sentir "clique" ao pressionar) e pressionado (sem forçar) por 5 segundos. Depois, esperar mais alguns segundos, para dissipar energia, e então conectar a fonte ao notebook e ligá-lo.

>[!WARNING]
> Pressionar apenas um pouco. Pois o componente é tátil não um botão e apesar de não sentir o "clique", ele funciona sem pressão excessiva. Forçá-lo pode deformá-lo.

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

O processo de reset não teve efeito nenhum sobre o dispositivo. Logo, fora seguido com o próximo item do plano, a checagem por software do estado da bateria e seus registros.

### 2. Diagnóstico por sofware

Umas funções disponíveis por linha de comando do diagnóstico de gerenciamento de energia do Windows possibilitam ter em mãos informações úteis sobre a bateria. Isso é obtido pelos comandos `powercfg /batteryreport` e `powercfg /energy`. Ambos geram um arquivo no formato HTML que pode ser aberto no navegador, que nem um site. São complementares, como mostra a tabela abaixo.

| Característica | `energy`	| `batteryreport` |
| :---: | :--- | :--- | 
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
Tecla Windows > digitar "prompt de comando" > botão direito > "Executar como administrador" > "Sim" > Digitar "powercfg /batteryreport" > aguardar alguns segundos > Digitar "powercfg /energy" > Colar em uma nova aba "C:\Windows\System32\battery-report.html" e "C:\Windows\System32\energy-report.html" no navegador. 
```

> [!NOTE]
> `C:\Windows\System32` é o caminho onde se armazenam os arquivos gerados se for executado como administrador.

A imagem abaixo mostra o maior indicativo de que a bateria estava no fim da vida útil. A capacidade energética em mWh (miliwatt-hora) informada da última carga total apontava em cerca de 35% (12994 mWh) do total (37 mWh). Um desgaste de 24006 mWh (60%).

<div align="center">
  <bxr />
  <img
    src="images/12-result-software-gerenc-bat.png"
    alt="Destaque do diagnóstico do comando 'powercfg /energy' em que mostra 12994 mWh de capacidade energética retida na útima carga total."
    width="500"
  />
  <br />
  <sub><i>Imagem 12 — Evidência de problema na retenção de carga da bateria apresentada no arquivo gerado pelo "energy".</i></sub>
  <p>&nbsp;</p>
</div>

Além disso, no resultado do `batteryreport`, nem havia registro de capacidades recentes. Pode-se concluir que nem havia uma comunicação com o sistema da bateria; provavelmente não havia carga para isso ou estava bloqueado por segurança. 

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

O teste no carregador se concentrou em checar se ele realmente fornece 19 volts necessário um equipamento para fazer a leitura da grandeza elétrica Volt. Nesse caso, foi utilizado um multímetro.

> [!WARNING]
> - ⚠️ **Protocolo de segurança para medir a tensão da fonte:**
> - Trabalhar em superfície seca, estável e não condutora.
> - Inspecionar a fonte, o cabo e o conector P4; não utilizar se houver danos.
> - Configurar o multímetro em tensão contínua (V⎓), na escala superior a que será medida o mais próximo do valor, com ponta preta em COM e vermelha em V/Ω.
> - Confirmar a tensão nominal e a polaridade indicadas na etiqueta.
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
>   - Preferencialmente, ficar descalço para reduzir o acúmulo de carga eletrostática, especialmente em piso adequado (não carpetado).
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
>   - Utilizar manta de reparos para organizar objetos e não riscar o notebook, (ou o melhor espaço disponível).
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

Após retirar os parafusos visíveis deu-se o início do processo de alavancagem para desprender as travas plásticas da carcaça. No entanto, havia certa dificuldade. Até que se notou que neste modelo que tem um leitor de DVD, depois de retirar o parafuso que o prende, ele deve ser retirado puxando-o como uma gaveta para retirar os **3 parafusos debaixo dele** que prendem a carcaça. Isso foi simples de se descobrir e não causou nenhum dano por conta do olhar atento com a tensão das peças. Ou seja, houve cuidado e atenção para que não fosse forçada a carcaça. Caso contrário, isso poderia quebrar a carcaça.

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

Ainda com todos os parafusos retiradas, a tampa inferior estava esbarrando nas entradas USB e demais. Isso ocorreu porque foi tentado retirar levantando uniformemente, mas há um jeito correto de tirar que foi descoberto. Como de um lado ele tinha apenas uma USB e a entrada do plugue de energia, tentou-se encaixar completamente todo o lado oposto para levantar esse. Passou-se pela porta USB e pela entrada de energia e logo já se pôde levantar este lado e o outro, onde se tinha mais portas. Mas, como sempre, tendo o cuidado, e depois de ter consultado uma referência para a desmontagem diante das experiências anteriores, já se tinha noção de que logo que fosse levantada a carcaça teria de desconectar com **cuidado o conector do alto-falante**. Os dois alto-falantes ficam presos na tampa inferior e por um fio fino é conectado na placa. Por isso é sempre recomendado manusear com cuidado e calma, um movimento brusco poderia romper o fio e criaria outro problema.

#### 4.2 Troca da bateria principal

Uma vez tendo acesso à placa, depois de desconectar o fio dos alto-falantes, o primeiro passo deve ser desconectar a bateria. Com ela em mãos foi verificado:
- **tamanho, formato e conexão com a placa;**
- **modelo (AL15A32);**
- **tensão (14,8 V);**
- capacidade de carga elétrica (2500 mAh);
- capacidade energética (37 Wh);

Os em destaque acima são os que tem maior importância na escolha da nova ou que devem ser iguais ou mais próximos possíveis da original. Uma diferente fisicamente pode impedir o fechamento da tampa traseira ou nem conectar. A tensão diferente pode comprometer o circuito ou não funcionar corretamente, ou nem ligar, se abaixo da tensão original. O fabricante também pode fornecer uma tolerância do quanto acima ou abaixo de um valor é compatível.

> [!NOTE]
>
> O regra mais segura é adquirir uma nova o mais próximo possível da original. Mas não significa que "todos os números" devem ser exatamente iguais. Abaixo está uma tabela para se ter noção sobre algumas especificações.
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
> | Energia (Wh)	| Igual ou maior, desde que compatível |
> | Circuito de gerenciamento (BMS)	| Compatível |

> [!TIP]
>
> É preferível comparar baterias pela energia em Wh, pois essa unidade já considera a tensão (V) e a capacidade de carga (Ah), permitindo comparar diretamente a quantidade de energia armazenada sem precisar analisar essas duas grandezas separadamente.
>
> * **Wh = A * h * V**

> [!CAUTION]
> Wh facilita comparar a energia, mas não substitui a verificação de compatibilidade de tensão, química, formato e especificações elétricas. Duas baterias com os mesmos Wh não são necessariamente intercambiáveis.

A melhor encontrada na cotação, em relação a preço e a confiabilidade da marca, foi uma da bringIT de 500 mAh a menos. Esse _tradeoff_ em relação a comodidade e autonomia valeu a pena, pois antes o usuário não tinha nenhum dos dois, ou seja, mesmo com a capacidade um pouco menor (20%) será vantajoso não precisar estar todo momento na tomada e ainda com o risco de perder algum trabalho caso acabasse a energia da casa.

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

Dias depois, com a chegada da encomenda, foi averiguado, primeiramente o estado. Por inspeção visual, foi verificado se estava em boas condições, se havia sinal de curto, se fios e conexões estavam íntegros, se as especificações da etiqueta eram as do anúncio e principalmente, se encaixava. A única diferença notada da original era que essa nova tinha as cores diferentes nos fios do meio (provavelmente de comunicação), o que não significa incompatibilidade, mas sim apenas a padronização que o fabricante adota, e eram um pouco mais grossos, isso é até vantagem, se encaixa normal, porque significa menor resistência elétrica.

Posicionada a nova bateria seguindo como a original estava, com uma leve torcida na fiação, seguiu-se para os testes e a calibragem dela (recomendado pelo fabricante). 

> [!TIP]
> Filmar a abertura da encomenda pode agilizar a comprovação de problema com o produto no processo de devolução, caso precise.

#### 4.3 Teste com nova bateria

Fechada a tampa traseira, conectando os alto-falantes e voltando encaixando primeiramente um lado, que nem na abertura, deixou-se carregando por menos de uma hora e logo a luz indicadora de carga passou de laranja a azul, indicando carregado. Ligando o notebook, fora configurada a BIOS e então ele encontrou o SO. A porcentagem indicava mais de 90% e ele funcionava desconectado — bons indícios de não rejeição do novo componente. Mas nas próximas inicializações, uma vez já configurado, se estiver funcionando corretamente, não será necessário intervir mais.

> [!TIP]
> Economiza-se tempo se apenas os parafuso essenciais forem reposicionados, geralmente os das quinas da estrutura. Se não der certo, será fácil desmontar de novo.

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
> Neste caso foi pela recomendação do fabricante, provavelmente por ficar um tempo armazenado no estoque. 
> * A calibragem não recupera a capacidade química perdida pelo envelhecimento da bateria; seu objetivo é melhorar a precisão da estimativa de carga.
> * Não é recomendada quando há indícios de inconsistência na indicação de carga ou quando o fabricante orienta sua realização, não sendo necessária como rotina frequente de manutenção.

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
> Além disso, é preferível descargas e carregamentos contínuos. Logo, tem de estar configurado para nunca suspender e nunca hibernar se ficar ocioso e não interromper o carregamento.

**Procedimento realizado:**
1. Configurado para não suspender ou hibernar se ocioso.
2. A bateria foi carregada até 100%.
3. O notebook foi utilizado com alimentação pela bateria, sem nenhuma atividade pesada e sem obstruir as saídas de ventilação, permitindo sua descarga até o nível crítico, quando ocorreu a hibernação automática.
4. O carregador foi reconectado, e a bateria foi recarregada até 100%.
5. Após a conclusão do carregamento, o comportamento e a indicação de carga da bateria foram verificados.

Após o procedimento ele ligou normalmente e então voltou ao estado onde estava, antes de ligar, pois estava configurado para hibernar. A hibernação salva o estado atual em disco antes de desligar, e este estado é carregado ao inicializar. Então, foi desligado completamente, sem hibernação, e religado. **As configurações foram mantidas**, não houve necessidade de novamente configurar.

#### 4.4 Troca da bateria CMOS

Enquanto aguardando a nova bateria encomendada, foi trocada a pilha CMOS (CR2032), aqui na documentação chamada na maior parte das vezes de "bateria CMOS" para mais facilidade. Feita a aferição da tensão (mesma configuração do multímetro), apresentava 0 V, então foi substituída e realizou-se o teste de salvamento, somente com ela e sem a bateria principal, que não havia necessidade por ser um componente que estava ruim mesmo, mas por curiosidade e para confirmação se realizou o teste. O resultado foi que mesmo com a energia da célula circulando pela placa, não salvava o horário da BIOS.

Uma pesquisa foi feita para se ter uma resposta acerca disso, entender o porquê e se possível solucionar. Dois vídeos do canal "Disk Rekuperar - Rodrigo Lacerda" (https://www.youtube.com/watch?v=WaeN5INrzFE e https://www.youtube.com/watch?v=xP1v34YLTew) abordaram algumas possibilidades. Pode ser um diodo, o cristal de 32 kHz, dentre outras causas. 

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
  <sub><i>Imagem 19 — (Gemini) Possibilidade de ser o comportamento normal, o circuito dependendo da bateria para estabilidade do mesmo.</i></sub>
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
  <sub><i>Imagem 21 — (ChatGPT) Possibilidade de ser o comportamento normal, o circuito dependendo da bateria para estabilidade do mesmo.</i></sub>
  <br /><br /><br />
  <img
    src="images/22-2result-chatgpt.png"
    alt="Retorno da IA ChatGPT ressaltando que a bateria principal está encvolvida no circuito que preserva as configurações."
    width="500"
  />
  <br />
  <sub><i>Imagem 22 — (ChatGPT) Ressalva de que a bateria principal está envolvida.</i></sub>
  <p>&nbsp;</p>
</div>

Ambas as IAs introduziram que a bateria principal afeta o funcionamento do circuito mesmo com uma pilha CMOS nova. Porque o funcionamento normal depende do componente. Logo, o teste pode indicar o comportamento normal do projeto em uma circunstância, e não um problema.

No entanto, tem de ser considerado o seguinte: o teste foi realizado apenas sem a bateria principal. Não se realizou o teste com a bateria ruim conectada, ou seja, não se sabe se faz diferença uma bateria ruim estar ou não no circuito para o funcionamento normal dele no mantimento das configurações da BIOS com um pilha CR2032 saudável. 

Concluindo esta etapa neste ponto, optou-se por não aprofundar este possível problema secundário neste reparo, mas a pilha foi trocada. Seguir adiante com testes e resolução demandaria investigação técnica avançada **fora do escopo atual**, além de possível intervenção na placa (hipótese de problema no hardware, que exigiria **soldagem**). E o equipamento já operava normalmente após a resolução da falha principal (depois de chegar a bateria principal e certificar) e há a chance de ser algo normal. Portanto, para preservar a integridade do hardware e evitar intervenções indevidas, a **decisão da delimitação de escopo por análise de risco-benefício (triage / contenção segura) foi não intervir nesse possível problema secundário**.


> [!IMPORTANT]
> **Decisão Técnica — Não intervenção em defeito secundário:**  
> O possível defeito observado não afeta a estabilidade, a segurança nem o uso principal do dispositivo. Como poderia ser algo normal e se fosse de fato defeito sua correção demandaria provavelmente retrabalho invasivo com soldagem — fora do escopo seguro para este atendimento — priorizou-se a preservação da integridade da placa após a resolução da falha principal pela troca da bateria principal.

<a id="observar-resultados-verificar"></a>

## 6. Observar Resultados & Verificar

Passada toda a aplicação das alterações planejadas, é o momento de conferir a **estabilidade** da resolução. Deve ser garantido, por meio de teste minucioso, se o problema foi solucionado e também se outro problema não foi introduzido.

Após o reparo, foram realizadas verificações para validar a solução do problema original, o funcionamento do notebook em condições normais de uso e a integridade dos demais componentes após a desmontagem.

O dispositivo foi desligado e inicializado pelo menos duas vezes, com simulação de uso normal e atenção especial ao sistema de áudio, cuja desconexão foi necessária durante o procedimento. Embora a preservação das configurações já tivesse sido verificada na etapa anterior, o teste foi repetido para garantir sua integridade. Em todas as inicializações, o sistema operacional foi carregado normalmente, sem intercorrências.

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
> Constado que foi solucionado e não havendo mais nenhuma necessidade de abertura, todos os parafusos podem ser parafusados.
> É importante ter mantido eles organizados para evitar perda e confusão.

### Resultado pós mudanças:

Notebook inicializando normalmente sem nenhuma intervenção e sem nenhum outro problema.

<a id="problema-resolvido"></a>

## 7. O problema foi resolvido?

Esta é a parte onde se decide iterar ou não no processo. Como o notebook estava estável e sem apresentar nenhuma anomalia, não se iterou. Caso ainda persistisse o problema, teria de voltar ao passo 1, onde se define o problema. Porque poderia não ter percebido algo ou então alguma causa menos provável descartada que era a causa verdadeira.

### O problema persiste?

Problema não persistiu, podendo ser documentado.


> [!NOTE]
> ***O passo 8 é a própria documentação.** 
> Essencialmente, ela deve conter:
> * O problema original.
> * Os passos realizados para a resolução.
> * O resultado final.
>
> A documentação, em formato de base de conhecimento técnica, neste repositório está em: 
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

---

<a id="referencias"></a>

## 📚 Referências & links úteis

- Resposta da Acer sobre “No Bootable Device” na inicialização.: https://community.acer.com/pt/kb/articles/94-mensagem-de-erro-nenhum-dispositivo-de-arranque

- Instruções do Google para pesquisa avançada: https://support.google.com/websearch/answer/2466433

- Artigo na comunidade da Acer sobre BIOS e UEFI e seus formatos de arquivo: https://community.acer.com/en/discussion/271870/uefi-bios-mbr-gpt-disks-and-multi-boot 

- Comparação entre UEFI e Legacy (BIOS) da comunidade da Microsoft: https://learn.microsoft.com/pt-br/answers/questions/4199903/uefi-ou-legacy-windows-10 

- Resposta da Acer sobre como resetar a bateria do notebook: https://community.acer.com/pt/kb/articles/75-reset-da-bateria-interna 

- Documentação oficial da Microsoft sobre comandos com `powercfg`: https://learn.microsoft.com/pt-br/windows-hardware/design/device-experiences/powercfg-command-line-options

- Resposta da Acer sobre a troca da bateria CMOS: https://community.acer.com/pt/kb/articles/14725-substituicao-da-bateria-cmos 

- Estudo do circuito RTC (Real Time Clock): https://www.youtube.com/watch?v=WaeN5INrzFE 

- Problema parecido de não estar guardando as configurações da BIOS: https://www.youtube.com/watch?v=xP1v34YLTew 

- Vídeo sobre como verificar o cabo de alimentação e a bateria CMOS com multímetro: https://www.youtube.com/watch?v=ZKvkLKaF8tk 

- Vídeo sobre como gerar o relatório da bateria pelo prompt de comando: https://www.youtube.com/watch?v=zY4uOIsIQzw 

- Nota da Asus sobre descarga eletrostática na manutenção de dispositivos: https://www.asus.com/br/support/faq/1045590/ 

- Referência para desmontagem do notebook: https://www.youtube.com/watch?v=iur6mcvka_4 

- Processo de calibragem da nova bateria, pela bringIT: https://suporte.bringit.com.br/hc/pt-br/articles/200970947-Como-calibrar-a-bateria-do-meu-notebook 

- Artigo sobre conserto de baterias de notebook e sobre medição delas: https://www.batteryuniversity.com/article/bu-911-how-to-repair-a-laptop-battery 

- Como converter de legacy para UEFI: https://www.youtube.com/watch?v=qagvw8iRPJ4 

- mAh ou Wh para compra de bateria: https://batteryswapstation.com/pt/mah-vs-wh/

---

<p align="center">
  <b><big><a href="#topo">⬆️ Voltar ao Topo</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="../README.md">⬅️ Voltar ao Índice Geral do Repositório</a></big></b> &nbsp;|&nbsp;
  <b><big><a href="knowledge-base.md">➡️ Base de Conhecimento Técnica</a></big></b>
</p>